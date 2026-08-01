# Architecture Guide

This document explains how ice_cube's classes collaborate to turn recurrence rules into concrete time occurrences. It is written for contributors; for usage, see the [README](README.md) and the [wiki](https://github.com/ice-cube-ruby/ice_cube/wiki).

Recurrence semantics follow [RFC 5545 §3.3.10 — Recurrence Rule](https://datatracker.ietf.org/doc/html/rfc5545#section-3.3.10), which is the reference for the `BYxxx` behavior described below.

## The big picture

A user builds a **Schedule** by attaching one or more **Rules** to it. When asked for occurrences, the Schedule drives an iteration loop: it asks each Rule for its next candidate time, picks the earliest, checks it against exception rules, and wraps the result in an **Occurrence** (a Time with duration). Rules don't know about each other — the Schedule coordinates them.

```
User API                    Core Engine                    Output
────────                    ───────────                    ──────
Schedule                    ValidatedRule                  Occurrence
  ├─ rrule(Rule.daily...)   ├─ @validations hash           (start_time + end_time)
  ├─ exrule(...)            ├─ next_time()
  ├─ rtime(time)            │   └─ find_acceptable_time_before()
  └─ extime(time)           │       └─ each validation:
                            │           validate(time, start_time)
                            │           → nil/0 = accept
                            │           → N = "shift forward N units"
                            └─ VALIDATION_ORDER determines check sequence
```

## Schedule: the coordinator

`Schedule` (`lib/ice_cube/schedule.rb`) holds two parallel lists:

- `@all_recurrence_rules` — rules that produce times (including `SingleOccurrenceRule` wrappers for explicit `rtime` additions)
- `@all_exception_rules` — rules that exclude times (including `SingleOccurrenceRule` wrappers for explicit `extime` additions)

### The occurrence loop

The core loop lives in two private methods:

**`enumerate_occurrences(opening_time, closing_time)`** — Returns a lazy `Enumerator` that repeatedly calls `next_time` and yields `Occurrence` objects. It normalizes `opening_time` into `start_time`'s zone and sub-second offset, handles the `spans:` option (for duration-aware queries), and decides whether to start from `start_time` or from `opening_time`. That decision is `full_required?`: if any recurrence *or* exception rule has a `count`, the walk must begin at `start_time` so the count is consumed correctly; otherwise it skips ahead to `opening_time`.

**`next_time(time, closing_time)`** — The inner loop that resolves the next occurrence across all rules:

1. Probes every recurrence rule with `increment: false` (doesn't consume the count budget). A rule that raises `StopIteration` — i.e. hit its `count`/`until` — is skipped, and the remaining rules keep going
2. Collects candidates and picks the minimum time
3. Charges `increment_uses` only to rules whose candidate matches the minimum (so COUNT is correctly tracked per-rule)
4. Checks the minimum against exception rules via `exception_time?`
5. If excluded, advances past it and loops; otherwise returns an `Occurrence`

This two-phase probe-then-charge pattern is critical for schedules with multiple rules that have independent `count` limits.

One wrinkle: when a schedule has *no* recurrence rules (only `rtime`s, or nothing at all), `recurrence_rules_with_implicit_start_occurrence` prepends a throwaway `SingleOccurrenceRule` for `start_time`, so a bare schedule still yields its start time. As soon as a real recurrence rule is added, that implicit occurrence disappears — the rule is expected to produce `start_time` itself.

## Rule hierarchy

```
Rule (abstract base)
├── SingleOccurrenceRule        — wraps a single Time (used for rtime/extime)
└── ValidatedRule               — the engine for recurring rules
    ├── SecondlyRule
    ├── MinutelyRule
    ├── HourlyRule
    ├── DailyRule
    ├── WeeklyRule
    ├── MonthlyRule
    └── YearlyRule
```

**`Rule`** (`lib/ice_cube/rule.rb`) provides:
- Factory methods: `Rule.daily(2)`, `Rule.monthly`, etc. Note `Rule.weekly(interval, week_start)` — the second argument is WKST (the day the interval week starts on, default `:sunday`), *not* a day selector. Days come from `.day(:monday)`
- `from_hash` / `from_ical` deserialization that reconstructs a concrete rule from stored data
- `on?(time, start_time)` — tests if a rule produces an occurrence at a specific time (used by exception rules). It probes with `increment: false` so it never consumes a `count`
- `terminating?` — whether the rule has a `count` or `until` bound

**`SingleOccurrenceRule`** is trivial: its `next_time` returns its stored time if that time is at or after the requested time (and not past `closing_time`), else nil. It accepts the same `increment:` keyword as `ValidatedRule` purely to satisfy the interface, and it's always terminating.

## ValidatedRule: the recurrence engine

`ValidatedRule` (`lib/ice_cube/validated_rule.rb`) is where the real work happens. It holds a `@validations` hash mapping type symbols to arrays of validation objects, and iterates through them in a defined order to find the next valid time.

### How `next_time` works

```ruby
def next_time(time, start_time, closing_time, increment: true)
  @time = time
  @start_time ||= realign(time, start_time)
  @time = @start_time if @time < @start_time

  return nil unless find_acceptable_time_before(closing_time)

  @uses += 1 if @time && increment
  @time
end
```

**`find_acceptable_time_before`** loops calling **`finds_acceptable_time?`**, which iterates over validations in `VALIDATION_ORDER`. For each validation type, it calls `validate(time, start_time)`:

- Returns `nil` or `0` → this validation accepts the current time
- Returns a positive integer `N` → the time must shift forward by `N` units of this validation's type

When a validation rejects, the engine shifts the time forward by the minimum offset and clears all smaller time units (via `TimeWrapper`), then starts the validation loop over. This means validations are checked from largest to smallest interval, and a rejection at a large unit (e.g., month) efficiently skips ahead without checking smaller units.

`shift_time_by_validation` has a guard for the case where the shift lands on or before the current time — which happens at the end of DST, when a wall-clock hour repeats. It re-wraps without DST adjustment and nudges forward in 10-minute steps until the time strictly advances, guaranteeing forward progress rather than an infinite loop.

### VALIDATION_ORDER

```ruby
VALIDATION_ORDER = [
  :year, :month, :day, :wday, :hour, :min, :sec,     # same-unit expansions
  :count, :until,                                     # terminators
  :base_sec, :base_min, :base_day, :base_hour,       # schedule locks
  :base_month, :base_wday,
  :day_of_year, :second_of_minute, :minute_of_hour,  # user-specified locks
  :day_of_month, :hour_of_day, :month_of_year, :day_of_week,
  :interval,                                          # interval multiplier
  :by_set_pos                                         # BYSETPOS always last
]
```

Only keys actually present in `@validations` are checked (via set intersection with `@validations.keys`), so the list is a priority ordering rather than a checklist.

The first row is keyed by *time unit*, matching `base_interval_validation.type` — this is the slot `other_interval_validations` reads when an interval validation needs to know about same-unit expansions (`WeeklyRule#wday_offset` is the one caller today). In practice only `:day` is ever populated, by `Validations::Day` (BYDAY, via `.day(:monday)`); the other six are reserved slots. Note the asymmetry: `Day` validations are *stored* under `:day` but report `type == :wday`.

The rest of the ordering is by cardinality — coarse units first, so a rejection skips as much of the timeline as possible per pass — with `:interval` applied after the locks and `:by_set_pos` strictly last, since BYSETPOS selects from the set the other `BYxxx` parts produce.

## Validation types

Every validation is a small object with these methods:

| Method | Purpose |
|--------|---------|
| `validate(time, start_time)` | Accept (`nil`/`0`) or reject-with-offset (`N`) |
| `type` | The time unit symbol (`:day`, `:hour`, `:min`, etc.) |
| `dst_adjust?` | Whether `TimeWrapper` should adjust for DST when shifting |
| `build_s(builder)` | Serialize to human string |
| `build_hash(builder)` | Serialize to Hash |
| `build_ical(builder)` | Serialize to iCal |

Not every validation implements all six — `ScheduleLock::Validation`'s three `build_*` methods are deliberate no-ops, because schedule locks are derived from `start_time` and must not be serialized.

### Four categories

**1. Interval validations** (e.g., `DailyInterval::Validation`)

Control the base frequency. `DailyInterval` computes `days_between % interval` — if that remainder is nonzero the time is off-cycle, and the validation returns `interval - remainder`, i.e. the distance forward to the next on-cycle day. Each rule type has exactly one interval validation, stored under the `:interval` key; setting it also clobbers the base locks it supersedes (`DailyInterval#interval` clobbers `:base_wday` and `:base_day`).

**2. Fixed-value validations** (inherit from `FixedValue`)

Lock a specific time unit to a value. These come in two flavors:

- **Schedule locks** (`ScheduleLock::Validation`) — created by the rule constructor (e.g., `DailyRule` calls `schedule_lock(:hour, :min, :sec)` to preserve the start_time's hour/minute/second). These are stored under `:base_hour`, `:base_min`, etc. and are *clobberable*: calling `.hour_of_day(9)` removes the `:base_hour` lock.

- **User-specified locks** (e.g., `HourOfDay::Validation`) — created by the chainable DSL methods. Calling `.hour_of_day(9, 17)` stores two validations under `:hour_of_day`. Each checks if `time.hour` matches its value; if not, it returns how many hours to shift.

The `FixedValue` base class handles the core comparison math, with special cases for day-of-month overflow and DST hour shifts.

**3. Terminators** (`Count::Validation`, `Until::Validation`)

Unlike other validations these don't return an offset — they raise. `CountExceeded` and `UntilExceeded` both subclass `StopIteration`, which does double duty: the Schedule's probe loop rescues it so one exhausted rule is skipped while the others keep producing, and any bare `loop`/`Enumerator` wrapping the schedule terminates cleanly rather than blowing up. `Count` compares against `@uses`, which only `increment_uses` advances — see the probe-then-charge loop above.

**4. BYSETPOS validations** (e.g., `MonthlyBySetPos::Validation`)

These run last. They build a temporary schedule *without* BYSETPOS/COUNT/UNTIL, expand all occurrences within the current interval (month, week, year, etc.), then check whether the current time's position in that set matches any requested position — matching both the positive index and the negative (from-the-end) index. Returns `0` (accept) or `1` (skip to next candidate).

Their `type` is computed dynamically rather than fixed: it resolves to the smallest unit the rule expands (`:sec`, `:min`, `:hour`, else `:day`), so rejecting a candidate steps by that unit instead of skipping a whole day's worth of intra-day candidates.

The `BySetPosHelper` module handles the two hard parts. `interval_bounds` builds the interval window in the schedule's own zone, keeping DST and WKST correct. `build_filtered_schedule` decides where the temporary schedule starts: per RFC 5545 the set begins at the interval boundary, but only for units the rule actually expands — units left implicit keep their value from `DTSTART`. This is why it inspects `rule.validations` for `:day`/`:day_of_month`/`:day_of_week`/`:day_of_year`, `:month_of_year`, and the hour/minute/second locks before choosing an anchor, with a special case for `WeeklyRule` (where day expansion means weekdays within the week) and for `YearlyRule` + BYMONTH.

## How a concrete rule is assembled

Each rule class mixes in the validations it supports and configures its defaults:

```ruby
class DailyRule < ValidatedRule
  include Validations::HourOfDay       # enables .hour_of_day()
  include Validations::MinuteOfHour    # enables .minute_of_hour()
  include Validations::SecondOfMinute  # enables .second_of_minute()
  include Validations::DayOfMonth      # enables .day_of_month()
  include Validations::DayOfWeek       # enables .day_of_week()
  include Validations::Day             # enables .day()
  include Validations::MonthOfYear     # enables .month_of_year()
  include Validations::DailyInterval   # enables .interval(), provides DailyInterval::Validation
  include Validations::DailyBySetPos   # enables .by_set_pos()

  def initialize(interval = 1)
    super
    interval(interval)                   # stores the interval validation
    schedule_lock(:hour, :min, :sec)     # locks h/m/s to start_time (clobberable)
    reset
  end
end
```

Each `include` adds a DSL method (like `hour_of_day`) that creates validation objects and stores them in `@validations`. The `clobber_base_validations` mechanism lets user-specified validations replace the default schedule locks — for example, `.hour_of_day(9)` removes the `:base_hour` lock so the hour is no longer pinned to start_time.

### `realign`

`realign(opening_time, start_time)` is a hook on `ValidatedRule` — a no-op by default — that lets a rule move its *effective* start time before iteration begins. `next_time` calls it lazily via `@start_time ||=`, so it runs once per iteration run and is re-armed by `reset`. Two things override it:

- **`WeeklyRule`** handles a subtle edge case: when the schedule starts on Wednesday but the rule says `.day(:monday)` with `weekly(2)`, the effective start must shift to the correct Monday in the right interval week. Without this, the 7-day jump in the interval validation would land on Wednesday of the next interval, missing Monday entirely.
- **`Validations::HourOfDay`** does the analogous thing for hours, pulling the effective start back to the earliest requested hour (and, for `hourly(n)` rules with `n > 1`, offsetting by the interval so the cycle stays aligned).

Both call `super`, so on a `WeeklyRule` (which includes `HourOfDay`) the two adjustments compose through the ancestor chain: the class's own `realign` runs first, then the module's, then the base no-op.

### InputAlignment

`InputAlignment` (`lib/ice_cube/input_alignment.rb`) checks that user-specified values are compatible with the rule's interval, catching configuration errors at rule-build time rather than producing silently wrong results. The DSL methods invoke it through `verify_alignment`, and it raises `ArgumentError`:

```ruby
Rule.daily(2).day(2, 4)
# => ArgumentError: day can only be used with multiples of interval(7)

Rule.minutely(10).minute_of_hour(3, 6)
# => ArgumentError: intervals in minute_of_hour(3, 6) must be multiples of interval(10)
```

It runs on `interval()` as well as on the value setters, so changing the interval after the fact is checked too — `Rule.minutely(3).minute_of_hour(3, 6).interval(5)` raises from the `interval` call.

## TimeUtil and TimeWrapper

`TimeUtil` (`lib/ice_cube/time_util.rb`) is the time arithmetic toolkit:

- **Zone matching**: `match_zone` / `build_in_zone` ensure times are created in the same zone as `start_time`, supporting plain Ruby `Time`, UTC, and `ActiveSupport::TimeWithZone`
- **Date/Time coercion**: `ensure_time` converts `Date` and (deprecated) `DateTime` to `Time`
- **Calendar math**: `days_in_month`, `days_in_n_months`, `days_in_n_years`, `day_of_month` (handles negative values for end-of-month)
- **DST detection**: `dst_change` detects DST transitions to adjust hour locks

**`TimeWrapper`** is the DST-safe arithmetic engine. When constructed with `dst_adjust = true` (the default) it copies the wall-clock components into a UTC time, does the arithmetic there, then rebuilds in the original zone. This prevents DST transitions from corrupting the time — adding 1 day always means "same wall-clock time tomorrow," not "24 hours from now." With `dst_adjust = false` it operates on the time directly, which is what each validation's `dst_adjust?` selects between (`:sec` and `:min` locks don't want the adjustment; day/hour/month ones do).

The `clear_below` method zeros out smaller units after a shift (e.g., shifting by a month clears day/hour/min/sec), which is what makes the coarse-to-fine validation order work.

## Serialization

Three parallel builder/parser pairs handle round-tripping:

```
Rule/Schedule  ──build──►  Builder  ──►  External format
Rule/Schedule  ◄──parse──  Parser   ◄──  External format
```

**Builders** (`lib/ice_cube/builders/`):
- `HashBuilder` — collects `:rule_type`, `:interval`, `:count` and a nested `:validations` Hash
- `IcalBuilder` — collects `FREQ=DAILY;INTERVAL=2;BYDAY=MO,TU` strings
- `StringBuilder` — collects human-readable fragments, joined with locale-aware connectors. Validations that need more than a plain list register a formatter with `StringBuilder.register_formatter(:hour_of_day) { |segments| ... }`, keyed by the same symbol they pass to `builder.piece`

Each validation's `build_hash` / `build_ical` / `build_s` method writes its data into the appropriate builder. The rule's `to_hash` / `to_ical` / `to_s` iterates over all validations and delegates.

**Parsers** (`lib/ice_cube/parsers/`):
- `HashParser` — reconstructs a Schedule from a Hash (handles deprecated key names)
- `IcalParser` — parses iCal `RRULE` / `DTSTART` / `RDATE` / `EXDATE` lines
- `YamlParser` — wraps YAML deserialization (with Ruby version-specific `safe_load` handling)

Parsing uses `Rule.from_hash` which reads `:rule_type` to determine the concrete class, creates it via the factory method, then replays each validation by calling the DSL methods (`.day()`, `.hour_of_day()`, etc.). Because it replays through the public DSL, `InputAlignment` runs on deserialization too, and `apply_validation` rejects any key not in `VALIDATION_ORDER`.

One asymmetry worth knowing: `Schedule#to_ical` emits `EXRULE` lines, but `IcalParser` doesn't consume them, so exception *rules* don't survive an iCal round trip (exception *times* — `EXDATE` — do). `EXRULE` was deprecated in RFC 5545, but the emit/parse mismatch is a real gap rather than a deliberate choice.

## Occurrence

`Occurrence` (`lib/ice_cube/occurrence.rb`) is a `SimpleDelegator` wrapping `start_time`. It's constructed with an explicit `end_time` — `Schedule` passes `start_time + duration`, and it defaults to `start_time` for zero-length occurrences — with `#duration` derived back out as `end_time - start_time`. On top of that it adds range/intersection methods and pretends to be a `Time`: `is_a?(Time)` returns true and `self.name` returns `"Time"`. This lets occurrences be used wherever Times are expected, while still carrying duration information for `occurring_at?` queries.

The delegation isn't perfect, and the class comment says so: without ActiveSupport loaded, `Time.now - occurrence` goes through `#to_i` and returns a Time rather than a difference, so callers need `.to_time` first.

## Backwards compatibility

`IceCube.compatibility` (an integer, e.g., `12` for 0.12.0) controls serialization behavior. It defaults to the current `VERSION`'s major/minor joined together. When set to `<= 11`, `to_hash` emits both `:start_time` and the old `:start_date` key. Parsers always accept both: `HashParser` maps the legacy keys forward (`:start_date` → `:start_time`, `:rdates` → `:rtimes`, `:exdates` → `:extimes`) with a deprecation warning, and `FlexibleHash` makes lookups work against either string or symbol keys without symbolizing untrusted input. The `Deprecated` module provides `deprecated_alias` for method renames (`start_date` → `start_time`, `rdate` → `rtime`, and friends); old methods emit a warning and delegate to the new ones.

See [UPGRADING.md](UPGRADING.md) for the user-facing side of this.

## i18n

`IceCube::I18n` (`lib/ice_cube/i18n.rb`) wraps the `i18n` gem if available, falling back to `NullI18n` (English-only) when the gem isn't installed — `i18n` is not a runtime dependency. Locale YAML files in `config/locales/` currently cover 11 languages. `StringBuilder` uses registered formatters keyed by validation type to produce locale-aware descriptions.

## Adding a new validation

The common shape of a contribution here, using `hour_of_day` as the model:

1. Add `lib/ice_cube/validations/<name>.rb` defining a `Validations::<Name>` module with the chainable DSL method, and a nested `Validation` class (inherit `Validations::FixedValue` if it locks a time unit).
2. In the DSL method, call `verify_alignment` if the value can conflict with the interval, push into `validations_for(:<key>)`, call `clobber_base_validations(:<unit>)` for any schedule lock it supersedes, and return `self`.
3. On the `Validation` class implement `type`, `dst_adjust?`, `validate`, and the three `build_*` methods. Register a `StringBuilder` formatter if the default list rendering doesn't read well.
4. Add `:<key>` to `VALIDATION_ORDER` in the right position — this is also the allowlist `Rule.from_hash` checks, so serialization will reject the key until you do.
5. `include` the module in each rule class in `lib/ice_cube/rules/` that should support it (the convention is a commented-out `include` with `# n/a` for the ones that shouldn't).
6. Add translations to every file in `config/locales/`, and specs under `spec/rules/`.

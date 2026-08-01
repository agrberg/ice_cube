# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

ice_cube is a Ruby gem for handling recurring events (schedules) based on the iCalendar RFC 5545 standard. It provides a chainable DSL for defining complex recurrence rules with support for multiple serialization formats (YAML, Hash, iCal) and 11 locales.

See [ARCHITECTURE.md](ARCHITECTURE.md) for how the pieces fit together.

Supports Ruby 2.6–4.0 and Rails/ActiveSupport 6.1–8.1.

## Commands

```bash
bundle exec rake              # Default: runs RSpec tests
bundle exec rspec             # Tests only
bundle exec rspec spec/examples/schedule_spec.rb:42  # Single test by line
bundle exec standardrb        # Lint (StandardRB)
bundle exec standardrb --fix  # Lint with autofix
RAILS_VERSION=7.2 bundle exec rspec  # Test against specific Rails version
```

CI enforces: changelog updated, StandardRB lint passes (Ruby 3.4), then tests across a Ruby x Rails matrix.

## Architecture

### Core classes

- **`Schedule`** (`lib/ice_cube/schedule.rb`) — Central class. Holds recurrence rules (`rrule`), exception rules (`exrule`), specific times (`rtime`), and exception times (`extime`). Computes occurrences, checks membership, handles serialization.
- **`Rule`** (`lib/ice_cube/rule.rb`) — Base class with factory methods (`Rule.daily`, `Rule.weekly`, etc.) and chainable modifiers (`.day`, `.month_of_year`, `.count`, `.until`).
- **`ValidatedRule`** (`lib/ice_cube/validated_rule.rb`) — Extends Rule with validation composition. Defines `VALIDATION_ORDER` which controls the sequence validations are checked (largest intervals first, BYSETPOS last per RFC 5545).
- **`Occurrence`** (`lib/ice_cube/occurrence.rb`) — Wraps a time with duration; delegates to `start_time`.

### Validation system (the core engine)

Rules are composed of **validation modules** mixed in via `include`. Each rule type includes the validations it supports:

```ruby
class DailyRule < ValidatedRule
  include Validations::HourOfDay
  include Validations::DailyInterval
  include Validations::DailyBySetPos
  # ...
end
```

Validations live in `lib/ice_cube/validations/`:
- **Interval validations** (7) — control base frequency (e.g., every 2 days)
- **Time unit locks** (8) — fix specific components (`Day`, `DayOfMonth`, `DayOfWeek`, `DayOfYear`, `HourOfDay`, `MinuteOfHour`, `MonthOfYear`, `SecondOfMinute`)
- **BYSETPOS validations** (7) — select nth occurrence within a period (RFC 5545)
- **Terminators** (2) — `Count` and `Until`
- **Shared infrastructure** — `FixedValue` (base class for the locks), `ScheduleLock` (start_time-derived locks), `BySetPosHelper`

Each validation implements: `validate(time, start_time)` returning nil/0 (accept) or an offset (reject+shift), plus `build_hash`, `build_ical`, `build_s` for serialization.

### Serialization

Three parallel builder/parser pairs in `lib/ice_cube/builders/` and `lib/ice_cube/parsers/`:
- **Hash** — `to_hash` / `from_hash`
- **iCal** — `to_ical` / `from_ical`
- **YAML** — `to_yaml` / `from_yaml` (YAML safe_load with version-specific handling)
- **String** — `to_s` (builder only, human-readable output)

### Time handling

`TimeUtil` (`lib/ice_cube/time_util.rb`) handles Date/DateTime/Time coercion, timezone matching, DST transitions, and calendar math. `TimeUtil::TimeWrapper` is used internally for safe time arithmetic across DST boundaries.

### Backwards compatibility

`IceCube.compatibility` (integer, e.g., 12 for 0.12.0) controls how old serialized schedules are read. Tests set `IceCube.compatibility = 12`.

## Testing conventions

- Tests in `spec/examples/` (integration) and `spec/rules/` (per-rule-type)
- Specs can use `Schedule` and `Rule` directly (without `IceCube::` prefix) via `const_missing` hook
- RSpec metadata flags: `requires_active_support: true`, `locale: :es`, `system_time_zone: "US/Eastern"`, `expect_warnings: true`, `timeout: 5`
- Default per-test timeout is 1 second
- `DAY` and `WEDNESDAY` constants available as base times

## Linting

StandardRB (not RuboCop directly). Known `Security/YAMLLoad` exceptions listed in `.standard_todo.yml` for YAML serialization code.

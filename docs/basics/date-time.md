# Date and Time

Working with dates and times in JavaScript has historically been error-prone. This chapter covers the native `Date` object, the `date-fns` library for manipulation, and the emerging Temporal API for a modern, immutable API.

## Overview

JavaScript's `Date` is mutable and has quirks (0-indexed months, UTC vs local confusion). `date-fns` provides immutable helpers and clear function names. The **Temporal API** (Stage 3) will eventually replace `Date` with a better design—we preview it here.

## What You Will Learn

- **Date object** — Creation, formatting, and pitfalls
- **date-fns** — Parsing, formatting, and manipulation
- **Temporal API** — Preview of the future standard

## Prerequisites

You should understand JavaScript objects and methods. Familiarity with ISO 8601 strings (e.g. `2024-01-15T10:30:00Z`) is helpful.

---

## The Date Object

### Concept (The "What")

`Date` represents a moment in time. Create with `new Date()`, `new Date(timestamp)`, or `new Date(year, month, day, ...)`. Months are 0-indexed (0 = January). Methods like `getFullYear()`, `getMonth()`, `toISOString()` extract or format.

### Context (The "Why")

`Date` is the only built-in option. It works but is easy to misuse. Always use UTC methods (`getUTCFullYear`, `toISOString`) when exchanging data to avoid timezone bugs.

=== "The Code"

    ```typescript
    // date-basics.ts
    const now = new Date();
    const epoch = new Date(0);
    const specific = new Date(2024, 0, 15, 10, 30, 0);
    const fromString = new Date("2024-01-15T10:30:00Z");

    console.log("Now:", now.toISOString());
    console.log("Epoch:", epoch.toISOString());
    console.log("Specific (local):", specific.toString());
    console.log("From ISO:", fromString.toISOString());

    console.log("Year:", now.getFullYear());
    console.log("Month (0-indexed):", now.getMonth());
    console.log("UTC hours:", now.getUTCHours());

    const diff = now.getTime() - fromString.getTime();
    console.log("Diff ms:", diff);
    ```

=== "The Explanation"

    - **`new Date(2024, 0, 15)`** — January 15, 2024 (month 0). Local timezone.
    - **`toISOString()`** — Always UTC; format `YYYY-MM-DDTHH:mm:ss.sssZ`.
    - **`getTime()`** — Milliseconds since epoch; use for arithmetic.
    - **`getMonth()`** — 0–11; add 1 for display.

=== "The Terminal Output"

    ```bash
    Now: 2024-02-25T12:00:00.000Z
    Epoch: 1970-01-01T00:00:00.000Z
    Specific (local): Mon Jan 15 2024 10:30:00 GMT+0000
    From ISO: 2024-01-15T10:30:00.000Z
    Year: 2024
    Month (0-indexed): 1
    UTC hours: 12
    Diff ms: 3542400000
    ```

---

## date-fns

### Concept (The "What")

**date-fns** provides pure functions for parsing, formatting, and manipulating dates. It is immutable—functions return new dates. Use `format`, `parseISO`, `addDays`, `differenceInDays`, etc.

### Context (The "Why")

`Date` methods are verbose and mutable. date-fns offers clear names and composability. Tree-shakeable: import only what you need.

=== "The Code"

    ```typescript
    // date-fns-demo.ts
    import { format, parseISO, addDays, subMonths, differenceInDays } from "date-fns";

    const now = new Date();
    console.log("Formatted:", format(now, "yyyy-MM-dd HH:mm"));
    console.log("Friendly:", format(now, "MMMM d, yyyy"));

    const parsed = parseISO("2024-01-15");
    console.log("Parsed:", format(parsed, "MMM d"));

    const nextWeek = addDays(now, 7);
    const lastMonth = subMonths(now, 1);
    console.log("Next week:", format(nextWeek, "yyyy-MM-dd"));
    console.log("Last month:", format(lastMonth, "yyyy-MM-dd"));

    const daysBetween = differenceInDays(parseISO("2024-02-01"), parseISO("2024-01-15"));
    console.log("Days between:", daysBetween);
    ```

=== "The Explanation"

    - **`format(date, pattern)`** — `yyyy` year, `MM` month, `dd` day, `HH` hour, `mm` minute.
    - **`parseISO`** — Parses ISO 8601 strings. Safer than `new Date(string)`.
    - **`addDays`, `subMonths`** — Return new Date; original unchanged.
    - **`differenceInDays`** — Integer difference; also `differenceInHours`, etc.

=== "The Terminal Output"

    ```bash
    Formatted: 2024-02-25 12:00
    Friendly: February 25, 2024
    Parsed: Jan 15
    Next week: 2024-03-04
    Last month: 2024-01-25
    Days between: 17
    ```

---

## date-fns: Timezone and Relative Time

### Concept (The "What")

`date-fns-tz` adds timezone support. `formatInTimeZone` formats in a specific zone. `formatDistanceToNow` gives "2 hours ago" style output.

### Context (The "Why")

Users are in different timezones. Store UTC; display in user's zone. Relative time ("5 minutes ago") improves UX.

=== "The Code"

    ```typescript
    // date-fns-relative.ts
    import { formatDistanceToNow, formatRelative } from "date-fns";

    const past = new Date(Date.now() - 1000 * 60 * 45);
    console.log("Relative:", formatDistanceToNow(past, { addSuffix: true }));

    const yesterday = new Date(Date.now() - 1000 * 60 * 60 * 24);
    console.log("Format relative:", formatRelative(yesterday, new Date()));
    ```

=== "The Explanation"

    - **`formatDistanceToNow`** — "45 minutes ago" with `addSuffix: true`.
    - **`formatRelative`** — "yesterday at 12:00 PM" for recent dates.
    - **`date-fns-tz`** — For `formatInTimeZone`, install separately: `npm install date-fns-tz`.

=== "The Terminal Output"

    ```bash
    Relative: 45 minutes ago
    Format relative: yesterday at 12:00 PM
    ```

---

## Temporal API Preview

### Concept (The "What")

The **Temporal API** is a proposed replacement for `Date`. It provides `Temporal.Instant` (UTC moment), `Temporal.ZonedDateTime` (with timezone), `Temporal.PlainDate` (date without time), and immutable operations.

### Context (The "Why")

`Date` has design flaws. Temporal separates "instant in time" from "local date/time" and uses immutable APIs. It is in Stage 3; polyfills exist for experimentation.

=== "The Code"

    ```typescript
    // date-temporal.ts
    // Requires: npm install @js-temporal/temporal
    // Or use in environments with Temporal support
    import { Temporal } from "@js-temporal/temporal-polyfill";

    const now = Temporal.Now.instant();
    console.log("Instant:", now.toString());

    const zoned = Temporal.Now.zonedDateTimeISO();
    console.log("Zoned:", zoned.toString());

    const plainDate = Temporal.PlainDate.from("2024-01-15");
    const nextWeek = plainDate.add({ days: 7 });
    console.log("Plain date:", plainDate.toString());
    console.log("Next week:", nextWeek.toString());

    const duration = plainDate.until(nextWeek);
    console.log("Duration days:", duration.days);
    ```

=== "The Explanation"

    - **`Temporal.Now.instant()`** — Current moment in UTC.
    - **`Temporal.PlainDate.from`** — Date without time; no timezone confusion.
    - **`.add({ days: 7 })`** — Immutable; returns new value.
    - **`until`** — Computes duration between two values.

=== "The Terminal Output"

    ```bash
    Instant: 2024-02-25T12:00:00Z
    Zoned: 2024-02-25T12:00:00+00:00[UTC]
    Plain date: 2024-01-15
    Next week: 2024-01-22
    Duration days: 7
    ```

---

## Summary

| Tool | Use Case |
|------|----------|
| Date | Built-in; basic operations |
| date-fns | Formatting, parsing, manipulation |
| date-fns-tz | Timezone-aware formatting |
| Temporal | Future standard; immutable, clearer model |

!!! note "Store UTC, Display Local"
    Store timestamps in UTC (e.g. `toISOString()`). Convert to user timezone only for display.

!!! abstract "Temporal Status"
    Temporal is Stage 3. Use the polyfill `@js-temporal/temporal-polyfill` for experimentation. Native support is coming to runtimes.

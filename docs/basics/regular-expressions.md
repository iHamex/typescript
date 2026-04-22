# Regular Expressions

Regular expressions match and extract patterns in strings. TypeScript uses JavaScript's `RegExp` with full type support. This chapter covers RegExp basics, common patterns, validation, and the `RegExp` API.

## Overview

A regular expression is a pattern describing a set of strings. Use for validation (email, phone), extraction (parse logs), and replacement. JavaScript's `RegExp` supports flags (`g`, `i`, `m`), capturing groups, and Unicode.

## What You Will Learn

- **RegExp basics** — Literals, constructor, flags
- **Common patterns** — Email, URL, numbers, whitespace
- **Validation** — `test`, `match`, `exec`
- **Replacement** — `replace` with capture groups

## Prerequisites

You should understand strings and basic pattern matching. Familiarity with regex syntax (character classes, quantifiers) is helpful.

---

## RegExp Basics

### Concept (The "What")

Create a regex with a literal `/pattern/flags` or `new RegExp("pattern", "flags")`. Flags: `g` (global), `i` (ignore case), `m` (multiline), `s` (dotall). The literal is compiled at parse time; the constructor allows dynamic patterns.

### Context (The "Why")

Literals are concise for static patterns. The constructor is needed when the pattern is built from variables. Flags change behavior: `g` for all matches, `i` for case-insensitive.

=== "The Code"

    ```typescript
    // regex-basics.ts
    const literal = /hello/i;
    const dynamic = new RegExp("hello", "i");
    const fromVar = new RegExp("\\d+", "g");

    console.log(literal.test("Hello world"));
    console.log(dynamic.test("HELLO"));
    console.log("a1b2c3".match(fromVar));

    const multiline = /^line/m;
    const str = "line one\nline two";
    console.log(str.match(multiline));
    ```

=== "The Explanation"

    - **`/hello/i`** — Case-insensitive; matches "Hello", "HELLO".
    - **`new RegExp("\\d+", "g")`** — Escape backslash in string; `\d+` = one or more digits.
    - **`test`** — Returns boolean; faster when you only need yes/no.
    - **`match`** — Returns array of matches or null. With `g`, returns all matches without groups.

=== "The Terminal Output"

    ```bash
    true
    true
    [ '1', '2', '3' ]
    [ 'line', index: 0, input: 'line one\nline two', groups: undefined ]
    ```

---

## Capturing Groups and exec

### Concept (The "What")

Parentheses `()` create capturing groups. `exec` returns full match plus each group. Use `match` without `g` for a single match with groups, or `exec` in a loop with `g` for iterative matching.

### Context (The "Why")

Extract parts of a match: parse "2024-01-15" into year, month, day. Named groups `(?<name>...)` (ES2018) give semantic names to captures.

=== "The Code"

    ```typescript
    // regex-groups.ts
    const dateRe = /(\d{4})-(\d{2})-(\d{2})/;
    const match = "2024-01-15".match(dateRe);
    if (match) {
      const [, year, month, day] = match;
      console.log("Year:", year, "Month:", month, "Day:", day);
    }

    const namedRe = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
    const named = "2024-01-15".match(namedRe);
    if (named?.groups) {
      console.log("Named:", named.groups.year, named.groups.month);
    }

    const tagRe = /<(\w+)>([^<]*)<\/\1>/;
    const tagMatch = "<div>content</div>".match(tagRe);
    console.log("Tag:", tagMatch?.[1], tagMatch?.[2]);
    ```

=== "The Explanation"

    - **`(\d{4})`** — Capturing group; four digits.
    - **`[, year, month, day]`** — Destructure; skip index 0 (full match).
    - **`(?<year>...)`** — Named group; access via `groups.year`.
    - **`\1`** — Backreference; matches same text as first group (e.g. `div`).

=== "The Terminal Output"

    ```bash
    Year: 2024 Month: 01 Day: 15
    Named: 2024 01
    Tag: div content
    ```

---

## Common Validation Patterns

### Concept (The "What")

Validation patterns for email, URL, phone, etc. are widely used. No regex is perfect for all edge cases (e.g. email has many valid forms). Use as a first pass; consider libraries for strict validation.

### Context (The "Why")

Client-side validation improves UX. Server must always validate. Regex catches obvious invalid input quickly.

=== "The Code"

    ```typescript
    // regex-validation.ts
    const patterns = {
      email: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
      url: /^https?:\/\/[^\s]+$/,
      phone: /^\+?[\d\s-]{10,}$/,
      integer: /^-?\d+$/,
      decimal: /^-?\d+\.?\d*$/,
      slug: /^[a-z0-9]+(?:-[a-z0-9]+)*$/,
    };

    function validate(value: string, pattern: RegExp): boolean {
      return pattern.test(value);
    }

    console.log("Email:", validate("user@example.com", patterns.email));
    console.log("Email bad:", validate("invalid", patterns.email));
    console.log("URL:", validate("https://example.com", patterns.url));
    console.log("Integer:", validate("42", patterns.integer));
    console.log("Slug:", validate("my-blog-post", patterns.slug));
    ```

=== "The Explanation"

    - **`^` and `$`** — Anchor to start and end; full string must match.
    - **`[^\s@]+`** — One or more non-whitespace, non-@ characters.
    - **`https?`** — `s` optional; matches http and https.
    - **`slug`** — Lowercase, digits, hyphens; no leading/trailing hyphen.

=== "The Terminal Output"

    ```bash
    Email: true
    Email bad: false
    URL: true
    Integer: true
    Slug: true
    ```

---

## replace and Replacements

### Concept (The "What")

`str.replace(regex, replacement)` replaces matches. Use `$1`, `$2` for capture groups; `$&` for full match. Replacement can be a function receiving `(match, ...groups) => string`.

### Context (The "Why")

Formatting (phone numbers, dates), sanitization (escape HTML), and templating. Function replacement enables dynamic output.

=== "The Code"

    ```typescript
    // regex-replace.ts
    const phone = "1234567890";
    const formatted = phone.replace(/(\d{3})(\d{3})(\d{4})/, "($1) $2-$3");
    console.log("Phone:", formatted);

    const text = "Hello WORLD";
    const reversed = text.replace(/([a-z]+)([A-Z]+)/g, "$2 $1");
    console.log("Reversed groups:", reversed);

    const html = "<script>alert('x')</script>";
    const escaped = html.replace(/[<>&"']/g, (c) => ({
      "<": "&lt;",
      ">": "&gt;",
      "&": "&amp;",
      '"': "&quot;",
      "'": "&#39;",
    }[c] ?? c));
    console.log("Escaped:", escaped);
    ```

=== "The Explanation"

    - **`$1`, `$2`** — Insert capture group values in replacement string.
    - **Function replacement** — `(match, g1, g2, ...) => string` for dynamic output (see escaped example).
    - **`g` flag** — Replace all matches; without it, only first.
    - **Escape map** — Prevent XSS by escaping HTML special chars.

=== "The Terminal Output"

    ```bash
    Phone: (123) 456-7890
    Reversed groups: WORLD Hello
    Escaped: &lt;script&gt;alert(&#39;x&#39;)&lt;/script&gt;
    ```

---

## Summary

| Method | Use Case |
|--------|----------|
| `test` | Boolean match check |
| `match` | Get matches; groups without `g` |
| `exec` | Iterative matching with `g` |
| `replace` | Substitute; use `$1` or function |

!!! note "Regex Performance"
    Avoid catastrophic backtracking. Prefer atomic groups and avoid nested quantifiers on ambiguous patterns. Test with long strings.

!!! abstract "Validation Libraries"
    For email, URL, etc., consider validator.js or Zod. Regex is a tool; use the right one for strict specs.

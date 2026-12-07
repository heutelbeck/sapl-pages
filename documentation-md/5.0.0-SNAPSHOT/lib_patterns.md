---
layout: default
title: patterns
parent: Functions
nav_order: 119
---
# patterns

Pattern matching with glob patterns and regular expressions for authorization policies.

# Pattern Matching in Authorization Policies

This library provides two complementary approaches for pattern matching in access control decisions.

## Glob Patterns

Glob patterns provide hierarchical wildcard matching that respects segment boundaries. Use them when:
- Matching file paths, domain names, or other hierarchical identifiers
- Segment boundaries matter for your matching logic
- Non-technical users need to write or understand patterns

Glob patterns support:
- `*` - Matches zero or more characters within a segment
- `**` - Matches across segment boundaries
- `?` - Matches exactly one character
- `[abc]` or `[a-z]` - Character sets and ranges
- `[!abc]` - Negated character sets
- `{cat,dog,bird}` - Alternatives
- `\` - Escape character for literal matching

Delimiters define segment boundaries. Pass an empty array to use `.` as the delimiter.

## Regular Expressions

Regular expressions provide full pattern matching power in the syntax of the Rust regex crate
(https://docs.rs/regex/1.13.2/regex/#syntax), the same syntax as the `=~` operator. Use them when:
- Glob patterns cannot express the required matching logic
- Complex validation rules require regex capabilities

Regular expressions are matched in time linear in the length of the input and never backtrack.
Look-around, backreferences and atomic groups do not exist in this syntax and make a pattern invalid.
The classes `\d`, `\w`, `\s` and `\b` follow Unicode. Use `(?-u:\d)`, `(?-u:\w)` or explicit
classes such as `[0-9]` to restrict them to ASCII. A text longer than 64 KiB in UTF-8 makes a
function return an error.

In the replacement of `replaceAll`, `$1` or `${1}` insert a group by number, `$name` or `${name}` by
name, and `$$` inserts `$`. Every other character, the backslash included, stands for itself.

## When to Use Simple String Operations

For literal prefix, suffix, or substring checks, use the string library instead. Functions like
`string.startsWith` or `string.contains` are faster and clearer for these common cases.

## Security

Regular expressions never backtrack, so no pattern, not even one with nested quantifiers like `(a+)+`,
can make matching take time exponential in the length of the input. Glob patterns are translated to
regular expressions and are matched the same way.

## Limits

To bound memory and computation on untrusted input, the following limits apply:

- The pattern or template argument may be at most 1000 UTF-16 code units. This applies to glob
  patterns, regular expressions, and templates.
- The regular expression passed to the compiler may be at most 1024 UTF-8 bytes, including
  expressions translated from globs and templates.
- The input value being matched, searched, replaced, or split may be at most 64 KiB long in UTF-8.
- Match-returning functions return at most 10000 matches. This caps `findMatches`, `findMatchesLimited`,
  `findAllSubmatch`, and `findAllSubmatchLimited`, and it caps the number of segments produced by `split`.
  A larger explicit limit is reduced to 10000.
- Glob patterns may nest alternative groups at most 50 levels deep. Each converted level may contain
  at most 30 outer alternative groups.
- A regular expression may compile to at most 256 KiB and nest at most 64 levels deep. Bounded
  repetitions can expand the compiled program. Its size depends on the target platform, so a
  pattern can fit on one platform and exceed the budget on another. Use an ASCII class such as
  `[A-Za-z0-9_]{1,64}` for a bounded repetition, or `\w+` without a bound.
- The replacement of `replaceAll` and its result may be at most 64 KiB long in UTF-8, like every text
  a regular expression is matched against.

These limits apply because this input may originate from the authorization subscription or from policy
information points, which are not vetted to the same degree as the policies and variables shipped with the
PDP configuration.


---

## replaceAll

```replaceAll(TEXT value, TEXT pattern, TEXT replacement)```: Replaces all regex matches with
replacement text.

In the replacement, `$1` and `${1}` insert a group by number, `$name` and `${name}` insert a group by
name, and `$$` inserts `$`. A group that does not exist or did not take part in the match inserts
nothing. A name takes all following letters, digits and `_`, so write `${1}a` for group 1 followed
by `a`. Every other character, the backslash included, stands for itself.

**Examples**:
```sapl
policy "redact_emails"
permit
  var redacted = patterns.replaceAll(resource.text, "[a-z0-9._%+-]+@[a-z0-9.-]+\\.[a-z]{2,}", "[REDACTED]");
  resource.publicText == redacted;
```

```sapl
policy "normalize_paths"
permit
  var normalized = patterns.replaceAll(resource.path, "/+", "/");
  string.startsWith(normalized, "/api");
```

```sapl
policy "swap_format"
permit
  var swapped = patterns.replaceAll(resource.date, "(\\d{2})/(\\d{2})/(\\d{4})", "$3-$1-$2");
  swapped == resource.expectedFormat;
```


---

## split

```split(TEXT pattern, TEXT value)```: Splits text by a regex pattern into array segments.

Each match of the pattern becomes a boundary where the string is divided. Empty segments are kept,
also at the start and the end: `patterns.split(",", ",a,")` is `["", "a", ""]`. Once 10000
segments are reached, the last one holds the rest of the text.

**Examples**:
```sapl
policy "parse_csv"
permit
  var fields = patterns.split(",", resource.csvLine);
  standard.length(fields) == 5;
```

```sapl
policy "split_whitespace"
permit
  var tokens = patterns.split("\\s+", resource.input);
  subject.requiredTokens all in tokens;
```

```sapl
policy "split_delimiters"
permit
  var parts = patterns.split("[;,|]", resource.delimitedData);
  standard.length(parts) > 0;
```


---

## matchGlob

```matchGlob(TEXT pattern, TEXT value, ARRAY delimiters)```: Matches text against a glob pattern.

Performs hierarchical wildcard matching where wildcards respect segment boundaries defined by
delimiters. Use this for file paths, domain names, or structured identifiers where hierarchical
structure matters.

**When to Use**:
- File paths: `/api/*/documents` matches `/api/v1/documents` but not `/api/v1/admin/documents`
- Domain names: `*.example.com` matches `api.example.com` but not `foo.api.example.com`
- Hierarchical permissions: `user:*:read` matches `user:profile:read` within segments

**Default Delimiter**: Pass an empty array as the third argument to use `.` as the delimiter.

**Examples**:
```sapl
policy "api_paths"
permit
  patterns.matchGlob("/api/*/users/*", resource.path, ["/"]);
```

```sapl
policy "domain_matching"
permit
  patterns.matchGlob("*.company.com", resource.host, ["."]);
```

```sapl
policy "permission_hierarchy"
permit
  patterns.matchGlob("document:*:read", subject.permission, [":"]);
```

```sapl
policy "file_extensions"
permit
  patterns.matchGlob("report.{pdf,docx,xlsx}", resource.filename, ["."]);
```

```sapl
policy "cross_segment"
permit
  patterns.matchGlob("/api/**/admin", resource.path, ["/"]);
```


---

## matchGlobWithoutDelimiters

```matchGlobWithoutDelimiters(TEXT pattern, TEXT value)```: Matches text against a glob pattern
without segment boundaries.

Performs flat wildcard matching where all wildcards match any characters without restriction.
Both `*` and `**` behave identically. Use this for simple filename matching or flat strings without
hierarchical structure.

**Examples**:
```sapl
policy "filename_only"
permit
  patterns.matchGlobWithoutDelimiters("report_*.pdf", resource.filename);
```

```sapl
policy "simple_wildcard"
permit
  patterns.matchGlobWithoutDelimiters("user_*_token", subject.sessionToken);
```

```sapl
policy "alternatives"
permit
  patterns.matchGlobWithoutDelimiters("status_{active,pending}", resource.status);
```


---

## escapeGlob

```escapeGlob(TEXT text)```: Escapes all glob metacharacters to treat input as literal text.

Prepends backslash to glob special characters. Essential for safely incorporating untrusted
input into glob patterns to prevent pattern injection where malicious input could match
unintended values.

**Examples**:
```sapl
policy "safe_user_input"
permit
  var safeUsername = patterns.escapeGlob(subject.username);
  var pattern = string.concat("/users/", safeUsername, "/*");
  patterns.matchGlob(pattern, resource.path, ["/"]);
```

```sapl
policy "literal_match"
permit
  var escaped = patterns.escapeGlob(resource.tag);
  patterns.matchGlobWithoutDelimiters(escaped, "literal*text");
```


---

## isValidRegex

```isValidRegex(TEXT pattern)```: Checks if text is a valid regular expression.

Returns true if the pattern is syntactically valid and within length limits, false otherwise.

**Examples**:
```sapl
policy "validate_pattern"
permit
  patterns.isValidRegex(resource.customPattern);
```

```sapl
policy "check_before_use"
permit
  var pattern = resource.filterPattern;
  patterns.isValidRegex(pattern) && patterns.findMatches(pattern, resource.text) != [];
```


---

## findMatches

```findMatches(TEXT pattern, TEXT value)```: Finds all matches of a regex pattern.

Returns all non-overlapping matches. Maximum 10,000 matches returned. An invalid pattern returns
an error.

**Examples**:
```sapl
policy "extract_emails"
permit
  var emails = patterns.findMatches("[a-z0-9._%+-]+@[a-z0-9.-]+\\.[a-z]{2,}", resource.text);
  standard.length(emails) > 0;
```

```sapl
policy "find_tags"
permit
  var tags = patterns.findMatches("#[a-zA-Z0-9]+", resource.content);
  subject.allowedTags all in tags;
```

```sapl
policy "extract_numbers"
permit
  var numbers = patterns.findMatches("\\d+", resource.input);
  standard.length(numbers) <= 10;
```


---

## findMatchesLimited

```findMatchesLimited(TEXT pattern, TEXT value, INT limit)```: Finds up to limit matches of a
regex pattern.

Stops searching after finding the specified number of matches. Limit is capped at 10,000.

**Examples**:
```sapl
policy "first_ten_matches"
permit
  var matches = patterns.findMatchesLimited("\\b\\w+\\b", resource.text, 10);
  standard.length(matches) == 10;
```

```sapl
policy "limited_extraction"
permit
  var urls = patterns.findMatchesLimited("https://[^\\s]+", resource.document, 5);
  standard.length(urls) <= 5;
```


---

## findAllSubmatch

```findAllSubmatch(TEXT pattern, TEXT value)```: Finds all regex matches with their capturing groups.

Each match returns an array where index 0 is the full match and subsequent indices are captured
groups from parentheses in the pattern.

**Examples**:
```sapl
policy "parse_permissions"
permit
  var matches = patterns.findAllSubmatch("(\\w+):(\\w+):(\\w+)", subject.permissions);
  standard.length(matches) > 0;
```

```sapl
policy "extract_structured"
permit
  var data = patterns.findAllSubmatch("user=([^,]+),role=([^,]+)", resource.metadata);
  var firstMatch = data[0];
  firstMatch[2] == "admin";
```


---

## findAllSubmatchLimited

```findAllSubmatchLimited(TEXT pattern, TEXT value, INT limit)```: Finds up to limit matches with
capturing groups.

Each match array contains the full match at index 0 and captured groups at subsequent indices.

**Examples**:
```sapl
policy "limited_parsing"
permit
  var matches = patterns.findAllSubmatchLimited("(\\d{4})-(\\d{2})-(\\d{2})", resource.dates, 3);
  standard.length(matches) <= 3;
```


---

## matchTemplate

```matchTemplate(TEXT template, TEXT value, TEXT delimiterStart, TEXT delimiterEnd)```: Matches text
against a template with embedded regex patterns.

Combines literal text matching with embedded regular expressions. Text outside delimiters is
matched literally with backslash escapes. Text inside delimiters is treated as regex patterns.

**When to Use**:
- Mix literal text with dynamic patterns
- Build patterns from configuration without escaping entire strings
- Separate static structure from variable matching logic

**Template Syntax**:
- Literal portions: Text outside delimiters, use `\` to escape special characters
- Pattern portions: Text between `delimiterStart` and `delimiterEnd`
- Escape sequences: `\*` becomes literal `*`, `\\` becomes literal `\`

**Examples**:
```sapl
policy "api_version"
permit
  patterns.matchTemplate("/api/{{v[12]}}/users", resource.path, "{{", "}}");
```

```sapl
policy "structured_id"
permit
  patterns.matchTemplate("tenant:{{\\d+}}:resource", resource.id, "{{", "}}");
```

```sapl
policy "mixed_format"
permit
  var template = "user-{{[a-z]+}}-{{\\d{4}}}";
  patterns.matchTemplate(template, resource.userId, "{{", "}}");
```

```sapl
policy "escaped_literals"
permit
  patterns.matchTemplate("file\\*{{\\d+}}\\.txt", resource.filename, "{{", "}}");
```


---


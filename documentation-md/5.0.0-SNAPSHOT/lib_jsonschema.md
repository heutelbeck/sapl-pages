---
layout: default
title: jsonschema
parent: Functions
nav_order: 112
---
# jsonschema

This library contains the functions for testing the compliance of a value with a JSON schema.

# JSON Schema Validation

Test values against schemas of the
[SAPL profile of JSON Schema 2020-12](https://sapl.io/schemas/5.0.0/sapl-schema-profile.schema.json).
`isCompliant` answers with a Boolean, `validate` with a report that locates
every error. Both take an optional object of variable schemas that the schema
references.

| Need                                  | Function                                  | Returns |
|---------------------------------------|-------------------------------------------|---------|
| Pass or fail                          | `isCompliant(value, schema)`              | Boolean |
| Pass or fail with variable schemas    | `isCompliant(value, schema, schemas)`     | Boolean |
| Errors with locations                 | `validate(value, schema)`                 | object  |
| Errors with locations and variables   | `validate(value, schema, schemas)`        | object  |

## Simple Validation

```sapl
policy "validate request body"
permit
    action == "api:create";
    var bodySchema = {
        "type": "object",
        "required": ["name"],
        "properties": {
            "name": { "type": "string", "minLength": 1 },
            "age":  { "type": "integer", "minimum": 0 }
        }
    };
    jsonschema.isCompliant(resource.body, bodySchema);
```

`{"name": "Alice", "age": 30}` is compliant, `{"age": 30}` is not.

## Variable Schemas

A schema references another schema by the name it has in the object of
variable schemas: `sapl:variable:address` names the schema stored under
`address`, and `sapl:variable:address#/$defs/zip` one of its root
definitions.

```sapl
policy "validate with shared schemas"
permit
    var addressSchema = {
        "type": "object",
        "required": ["city", "zip"],
        "properties": {
            "city": { "type": "string" },
            "zip":  { "type": "string", "pattern": "^[0-9]{5}$" }
        }
    };
    var orderSchema = {
        "type": "object",
        "properties": { "shipping": { "$ref": "sapl:variable:address" } }
    };
    jsonschema.isCompliant(resource.order, orderSchema, { "address": addressSchema });
```

## Validation Reports

`validate` returns `{"valid": ..., "truncated": ..., "errors": [...]}`. Each
error has `valuePointer`, a JSON Pointer into the value, `schemaPointer`, a
JSON Pointer to the violated keyword, and `reason`, the name of the violated
rule, such as `TYPE`, `REQUIRED`, `PATTERN` or `FALSE_SCHEMA`. An error
in a variable schema also has `variable`, the name of the variable schema
that `schemaPointer` points into, and `referencePointer`, the JSON Pointer of
the first reference in the schema that leads to it. A report holds at most
100 errors. `truncated` is `true` if it leaves errors out.

```sapl
policy "reject with details"
deny
    action == "submit";
    var result = jsonschema.validate(resource.form, resource.formSchema);
    !result.valid;
obligation
    { "type": "validationError", "errors": result.errors }
```

`{"zip": "ABC"}` against a schema whose `zip` has the pattern `^[0-9]{5}$`
gives the error `{"valuePointer": "/zip", "schemaPointer":
"/properties/zip/pattern", "reason": "PATTERN"}`.

An undefined value is not compliant. Its report has one error with the
reason `NON_JSON`. An error as the value is the result of both functions.

## Errors

A schema outside the profile is an error of the call, whatever the value,
and so is a variable schema it references. The same holds for a reference
to a variable schema that is not given.

A value that cannot be checked is an error, never a value that
is not compliant, so that a negated check cannot let it through. That is a
value nested deeper than 256 levels, a text longer than 65536 bytes of UTF-8
that a pattern would search, and a text that is no well-formed Unicode text,
such as one with an unpaired surrogate, that a pattern would search.

## The Profile

A schema follows JSON Schema 2020-12 with a closed vocabulary. The checks of
the profile happen before the value is looked at, so a schema that is
accepted for one value is accepted for every value.

Vocabulary:

* `true` and `{}` allow every value, `false` none.
* `$schema`, only at the root and only `https://json-schema.org/draft/2020-12/schema`.
  `$id` only at the root. `$defs`, `$comment`, `$ref` and `allOf`.
* `type` with a name or a nonempty array of names among `object`, `array`,
  `string`, `number`, `integer`, `boolean` and `null`. Every number with zero
  fractional part is an integer. `const` and `enum`.
* `properties`, `required`, `additionalProperties`, `minProperties` and
  `maxProperties`.
* `prefixItems`, `items`, `minItems` and `maxItems`.
* `minLength` and `maxLength`, counted in Unicode code points, `pattern` and
  `format`.
* `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum` and `multipleOf`.
* `anyOf` and `oneOf`.
* The annotations `title`, `description`, `examples`, `default`, `deprecated`,
  `readOnly` and `writeOnly`.

Any other keyword is refused. In particular there is no `not`, `if`, `then`,
`else`, `patternProperties`, `propertyNames`, `dependentSchemas`,
`dependentRequired`, `unevaluatedProperties`, `unevaluatedItems`, `contains`,
`minContains`, `maxContains`, `uniqueItems`, `$anchor`, `$dynamicRef`,
`$dynamicAnchor` and `$vocabulary`. Drafts other than 2020-12 are refused.

Three rules restrict the schemas:

1. A keyword of one kind of value needs the matching `type` in the same schema
   object: `{"type": "string", "minLength": 1}` and not `{"minLength": 1}`.
2. The members of a type array, `anyOf` or `oneOf` allow disjoint kinds of
   values, so the kind of a value selects the member. `integer` and `number`
   are one kind. Several members may allow objects if each requires the same
   tag field and gives it a different `const`. Then `anyOf` and `oneOf` give
   the same answer.
3. Every recursion enters a field or an array element:
   `{"type": "array", "items": {"$ref": "#"}}` is accepted, a reference that
   leads back to its own schema without entering the value is not.

References take four forms: `#`, `#/$defs/name`, `sapl:variable:name` and
`sapl:variable:name#/$defs/name`. No other reference is resolved, and nothing
is loaded from a file or the network. `$id` and every reference are URI
references of RFC 3986, as JSON Schema 2020-12 requires, so they hold ASCII
characters only. A definition whose name has other characters is referenced
with the percent escapes of their UTF-8 bytes, such as `#/$defs/caf%C3%A9`.

`format` is an assertion on strings and names one of `date-time`, `date`,
`time`, `uuid`, `ipv4` and `ipv6`. The formats of dates and times accept what
the `time` functions read. Any other format is refused.

## Patterns

`pattern` uses the syntax of the Rust regex crate
(https://docs.rs/regex/1.13.2/regex/#syntax), as the operator `=~` does, and
searches in time linear in the length of the text. A pattern matches if it
matches any part of the text. Anchor it with `^` and `$` to match the whole
text. Look-around and backreferences do not exist, `\d` and `\w` follow
Unicode. A schema with a pattern the regex engine refuses is an error, even if
the value never reaches the pattern. A rule written with look-ahead is
written as several patterns under `allOf` instead:
`{"type": "string", "minLength": 12, "allOf": [{"type": "string", "pattern": "[0-9]"}, {"type": "string", "pattern": "[A-Z]"}]}`.

## Limits

| Limit                                                  | Value   | Beyond it          |
|--------------------------------------------------------|---------|--------------------|
| Depth of a value                                       | 256     | Error of the call  |
| Schema objects, references and definitions             | 10000   | Error of the call  |
| JSON values of the schema and its variable schemas     | 100000  | Error of the call  |
| Errors in a report                                     | 100     | `truncated`        |
| Length of a pattern in UTF-8 bytes                     | 1024    | Error of the call  |
| Length of a searched text in UTF-8 bytes               | 65536   | Error of the call  |


---

## validate

```validate(value, schema, OBJECT schemas)```: Validates the `value` against the
`schema` with the variable schemas in `schemas` and returns a report. An error in a
variable schema also has `variable` and `referencePointer`.

**Example:**
```sapl
policy "example"
permit
  var report = jsonschema.validate({ "owner": 1 },
      { "type": "object", "properties": { "owner": { "$ref": "sapl:variable:id" } } },
      { "id": { "type": "string" } });
  report.errors[0].variable == "id";
```


---

## validate

```validate(value, schema)```: Validates the `value` against the `schema` and
returns a report: `{"valid": Boolean, "truncated": Boolean, "errors": [...]}`.
Each error has `valuePointer`, `schemaPointer` and `reason`. A schema outside the
profile, and a value that cannot be checked, are errors.

**Example:**
```sapl
policy "example"
permit
  var report = jsonschema.validate({ "name": "" },
      { "type": "object", "properties": { "name": { "type": "string", "minLength": 1 } } });
  report.errors[0].reason == "MIN_LENGTH";
```


---

## isCompliant

```isCompliant(value, schema, OBJECT schemas)```: Tests whether the `value` is
compliant with the `schema`. A reference `sapl:variable:name` in the schema names
the schema stored under `name` in `schemas`. Returns `true` or `false`.

**Example:**
```sapl
policy "example"
permit
  var schemas = { "id": { "type": "string", "format": "uuid" } };
  jsonschema.isCompliant(
      { "owner": "0b3e7a52-3f2c-4c1e-9a4f-6f0d1b2c3d4e" },
      { "type": "object", "properties": { "owner": { "$ref": "sapl:variable:id" } } },
      schemas) == true;
```


---

## isCompliant

```isCompliant(value, schema)```: Tests whether the `value` is compliant with the
`schema`, a schema of the
[SAPL profile of JSON Schema 2020-12](https://sapl.io/schemas/5.0.0/sapl-schema-profile.schema.json). Returns `true` or
`false`. An undefined value is not compliant. A schema outside the profile, and a
value that cannot be checked, are errors.

**Example:**
```sapl
policy "example"
permit
  jsonschema.isCompliant(true, { "type": "boolean" }) == true;
  jsonschema.isCompliant(123, { "type": "boolean" }) == false;
```


---


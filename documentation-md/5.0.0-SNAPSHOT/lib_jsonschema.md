---
layout: default
title: jsonschema
parent: Functions
nav_order: 112
---
# jsonschema

This library contains the functions for testing the compliance of a value with a JSON schema.

# JSON Schema Validation

Validate data structures against JSON Schema 2020-12 specifications. Two
modes: simple boolean checks and detailed validation results with errors.

## Function Selection

| Need                    | Function                         | Returns  |
|-------------------------|----------------------------------|----------|
| Pass/fail check         | `isCompliant`                    | boolean  |
| Pass/fail with $ref     | `isCompliantWithExternalSchemas` | boolean  |
| Detailed errors         | `validate`                       | object   |
| Detailed with $ref      | `validateWithExternalSchemas`    | object   |

## Simple Validation

Check if input matches expected structure:

```sapl
policy "validate request body"
permit
    action == "api:create";
    var bodySchema = {
        "type": "object",
        "properties": {
            "name": { "type": "string", "minLength": 1 },
            "age":  { "type": "integer", "minimum": 0 }
        },
        "required": ["name"]
    };
    jsonschema.isCompliant(resource.body, bodySchema);
```

Example: `resource.body = {"name": "Alice", "age": 30}`. Schema requires
object with string "name" (min 1 char) and optional integer "age" (min 0).
Returns true.

## Using $ref for Schema Composition

When schemas reference other schemas via `$ref`, pass referenced schemas
in the `externalSchemas` array. Each external schema must have an `$id`
field matching the `$ref` URI.

```sapl
policy "validate with shared schemas"
permit
    var addressSchema = {
        "$id": "https://example.com/address",
        "type": "object",
        "properties": {
            "city": { "type": "string" },
            "zip":  { "type": "string", "pattern": "^[0-9]{5}$" }
        },
        "required": ["city", "zip"]
    };
    var orderSchema = {
        "type": "object",
        "properties": {
            "shipping": { "$ref": "https://example.com/address" }
        }
    };
    jsonschema.isCompliantWithExternalSchemas(
        resource.order, orderSchema, [addressSchema]
    );
```

Example: `resource.order = {"shipping": {"city": "Berlin", "zip": "10115"}}`.
The orderSchema references addressSchema via `$ref`. The validator resolves
`$ref` by matching the URI to the `$id` in externalSchemas. Returns true.

## Detailed Error Information

Use `validate` functions to get error locations and messages:

```sapl
policy "reject with details"
deny
    action == "submit";
    var result = jsonschema.validate(resource.form, resource.formSchema);
    !result.valid;
obligation
    { "type": "validationError", "errors": result.errors }
```

Example: If `resource.form = {"zip": "ABC"}` fails pattern validation,
`result.errors` contains: `[{"path": "/zip", "message": "does not match
pattern ^[0-9]{5}$", "type": "pattern", "schemaPath": "/properties/zip"}]`.

## Schemas

A schema is a JSON Schema of the dialect its `$schema` names, or of draft 2020-12
without one. A schema that does not comply with its dialect is an error of the call
and no finding about the value, and so is a provided schema that does not. A
reference names a provided schema by its `$id` or a meta-schema of JSON Schema of
draft 4, 6, 7, 2019-09 or 2020-12, under `http://json-schema.org/` or
`https://json-schema.org/`. No other schema is loaded: no file and nothing from
the network.

## Patterns

The `pattern` and `patternProperties` keywords use the syntax of the Rust
regex crate (https://docs.rs/regex/1.13.2/regex/#syntax), the same syntax as
the `=~` operator, and are matched in time linear in the length of the text. A
pattern matches if it matches any part of the text, and `$` matches at
the end of the text only. Look-around, backreferences and atomic groups do
not exist in this syntax. A schema with a pattern the regex engine refuses is
an error, even if the subject never reaches the pattern. A rule written with
look-ahead is written as several `pattern` keywords under `allOf` instead:
`{"type": "string", "minLength": 12, "allOf": [{"pattern": "[0-9]"}, {"pattern": "[A-Z]"}]}`.

A text longer than the text limit that a pattern would search makes the
validation an error, and so does a property name longer than the text limit
anywhere in the subject.

The Java engine and the Rust engine differ for a schema of draft 6 or draft 7
with one of these assertions in a key of `patternProperties`: an ASCII word
boundary (`(?-u:\b)`, `(?-u:\B)`, `(?-u:\b{start})`, `(?-u:\b{end})`), a half
word boundary (`\b{start-half}`, `\b{end-half}`) or a line anchor of the mode
`(?mR)`. The Java engine reads such a key like any other pattern. The Rust
engine refuses the schema: its schema validator checks the keys of these two
drafts as ECMA-262 expressions, and ECMA-262 cannot state these assertions.


---

## validate

```validate(validationSubject, OBJECT schema)```:
This function validates the `validationSubject` against the provided JSON schema `schema` and returns
a detailed validation result.

The result contains a `valid` boolean field and an `errors` array with detailed information about any
validation failures. Each error includes the location in the subject (`path`), a human-readable message,
the validation keyword that failed (`type`), and the schema location (`schemaPath`).

The schema itself cannot be validated and improper schema definitions may lead to unexpected results.

*Note:* The schema is expected to comply with: [JSON Schema 2020-12](https://json-schema.org/draft/2020-12)

**Example:**
```sapl
policy "validate_document_metadata"
permit action == "upload:document";
  var metadataSchema = {
    "type": "object",
    "properties": {
      "classification": { "enum": ["public", "internal", "confidential", "secret"] },
      "owner": { "type": "string", "minLength": 1 },
      "createdAt": { "type": "string", "format": "date-time" }
    },
    "required": ["classification", "owner"]
  };
  var result = jsonschema.validate(resource.metadata, metadataSchema);
  result.valid;
```


---

## validateWithExternalSchemas

```validateWithExternalSchemas(validationSubject, OBJECT jsonSchema, ARRAY externalSchemas)```:
This function validates the ```validationSubject``` against the provided JSON schema `schema` and returns
a detailed validation result including error details.

The result contains a `valid` boolean field and an `errors` array with detailed information about any
validation failures. Each error includes the location in the subject (`path`), a human-readable message,
the validation keyword that failed (`type`), and the schema location (`schemaPath`).

The schema itself cannot be validated and improper schema definitions may lead to unexpected results.
If the ```jsonSchema``` contains external references to other ```schemas```, the validation function
looks up the schemas in ```externalSchemas``` based on explicitly defined ```$id``` field in the schemas.
If no $id field is provided, the schema will not be detectable.

*Note:* The schema is expected to comply with: [JSON Schema 2020-12](https://json-schema.org/draft/2020-12)

**Example:**
```sapl
policy "validate_api_request_with_shared_schemas"
permit action == "api:call";
  var addressSchema = {
    "$id": "https://schemas.company.com/address",
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "properties": {
      "street": { "type": "string" },
      "city": { "type": "string" },
      "country": { "type": "string", "minLength": 2, "maxLength": 2 }
    },
    "required": ["street", "city", "country"]
  };
  var userSchema = {
    "$id": "https://schemas.company.com/user",
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "properties": {
      "userId": { "type": "string", "format": "uuid" },
      "email": { "type": "string", "format": "email" },
      "role": { "enum": ["user", "admin", "auditor"] },
      "address": { "$ref": "https://schemas.company.com/address" }
    },
    "required": ["userId", "email", "role"]
  };
  var result = jsonschema.validateWithExternalSchemas(
    resource.userData,
    userSchema,
    [addressSchema]
  );
  result.valid || result.errors[0].type == "required";
```


---

## isCompliant

```isCompliant(validationSubject, OBJECT schema)```:
This function tests the `validationSubject` for compliance with the with the provided JSON schema `schema`.

The schema itself cannot be validated and improper schema definitions may lead to unexpected results.
If ```validationSubject``` is compliant with the ```schema```, the function returns ```true```,
else it returns ```false```.

*Note:* The schema is expected to comply with: [JSON Schema 2020-12](https://json-schema.org/draft/2020-12)

**Example:**
```sapl
policy "example"
permit
  var jsonSchema = {
                     "type": "boolean"
                   };
  jsonschema.isCompliant(true, jsonSchema) == true;
  jsonschema.isCompliant(123, jsonSchema) == false;
```


---

## isCompliantWithExternalSchemas

```isCompliantWithExternalSchemas(validationSubject, OBJECT jsonSchema, ARRAY externalSchemas)```:
This function tests the ```validationSubject``` for compliance with the with the provided JSON
schema `schema`.

The schema itself cannot be validated and improper schema definitions may lead to unexcpected results.
If ```validationSubject``` is compliant with the ```schema```, the function returns ```true```,
else it returns ```false```.
If the ```jsonSchema``` contains external references to other ```schemas```, the validation function
looks up the schemas in ```externalSchemas``` based on explicitly defined ```$id``` field in the schemas.
If no $id field is provided, the schema will not be detectable.

*Note:* The schema is expected to comply with: [JSON Schema 2020-12](https://json-schema.org/draft/2020-12)

**Example:**
```sapl
policy "example"
permit
  var externals = {
        "$id": "https://example.com/coordinates",
        "$schema": "https://json-schema.org/draft/2020-12/schema",
        "title": "Coordinates",
        "type": "object",
        "properties" : {
            "x": { "type": "integer" },
            "y": { "type": "integer" },
            "z": { "type": "integer" }
        }
    };
  var triangleSchema = {
        "$id": "https://example.com/triangle.schema.json",
        "$schema": "https://json-schema.org/draft/2020-12/schema",
        "title": "Triangle",
        "type": "object",
        "properties": {
            "A": { "$ref": "https://example.com/coordinates" },
            "B": { "$ref": "https://example.com/coordinates" },
            "C": { "$ref": "https://example.com/coordinates" }
        }
    };
  var valid = {
           "A" : { "x" : 1, "y" : 2, "z" : 3 },
           "B" : { "x" : 1, "y" : 2, "z" : 3 },
           "C" : { "x" : 1, "y" : 2, "z" : 3 }
        };
  jsonschema.isCompliantWithExternalSchemas(valid, triangleSchema, [externals]) == true;
  var invalid = {
           "A" : { "x" : "I AM NOT A NUMBER I AM A FREE MAN", "y" : 2, "z" : 3 },
           "B" : { "x" : 1, "y" : 2, "z" : 3 },
           "C" : { "x" : 1, "y" : 2, "z" : 3 }
        };
  jsonschema.isCompliantWithExternalSchemas(invalid, triangleSchema, [externals]) == false;
```


---


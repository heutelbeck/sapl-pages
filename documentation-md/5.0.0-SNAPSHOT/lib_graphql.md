---
layout: default
title: graphql
parent: Functions
nav_order: 110
---
# graphql

GraphQL query parsing and analysis for authorization policies.

# GraphQL Function Library for SAPL

Parses GraphQL queries and extracts security metrics for authorization policy decisions.

## Basic Usage

```sapl
var gql = graphql.validateQuery(resource.query, resource["schema"]);

// Access properties directly
gql.valid;                  // boolean: query validity
gql.fields;                 // array: all field names
gql.depth;                  // integer: maximum nesting depth
gql.operation;              // string: operation type (query/mutation/subscription)
gql.complexity;             // integer: complexity score

// Security metrics
gql.security.aliasCount;             // integer: aliased field count
gql.security.batchingScore;          // integer: batching attack indicator
gql.security.maxPaginationLimit;     // integer: highest pagination limit
gql.security.hasCircularFragments;   // boolean: circular fragment detection
gql.security.isIntrospection;        // boolean: introspection query
gql.security.directiveCount;         // integer: directive count
gql.security.directivesPerField;     // number: average directives per field

// AST details
gql.ast.operationName;      // string: operation name
gql.ast.types;              // array: types used
gql.ast.variables;          // object: variable definitions
gql.ast.arguments;          // object: field arguments
gql.ast.fragments;          // object: fragment definitions
gql.ast.directives;         // array: directive details
```

## Functions

### validateQuery

```
graphql.validateQuery(TEXT query, TEXT schema) -> OBJECT
```

Parses and validates a GraphQL query against a schema. Returns object with all security metrics.

**Example:**
```sapl
policy "validate-graphql-query"
permit action == "execute";
  var gql = graphql.validateQuery(resource.query, resource["schema"]);
  gql.valid && gql.depth <= 5 && !("ssn" in gql.fields);
```

### analyzeQuery

```
graphql.analyzeQuery(TEXT query) -> OBJECT
```

Parses a GraphQL query without schema validation. Returns the same metrics as `validateQuery()`.

**Example:**
```sapl
policy "analyze-query-structure"
permit action == "execute";
  var gql = graphql.analyzeQuery(resource.query);
  gql.depth <= 5 && gql.security.aliasCount <= 10;
```

### complexity

```
graphql.complexity(OBJECT parsed, OBJECT fieldWeights) -> NUMBER
```

Calculates weighted complexity using custom field weights. Unweighted fields default to 1.

**Example:**
```sapl
var gql = graphql.validateQuery(resource.query, resource["schema"]);
var weights = {"posts": 5, "comments": 3, "user": 1};
graphql.complexity(gql, weights) <= 200;
```

### parseSchema

```
graphql.parseSchema(TEXT schema) -> OBJECT
```

Parses and validates a GraphQL schema definition.

## Common Use Cases

### Field-Level Access Control

```sapl
policy "restrict-pii-fields"
deny action == "execute";
  var gql = graphql.validateQuery(resource.query, resource["schema"]);
  var piiFields = ["ssn", "creditCard", "taxId"];
  piiFields any in gql.fields;
```

### Depth and Complexity Limiting

```sapl
policy "enforce-limits"
permit action == "execute";
  var gql = graphql.validateQuery(resource.query, resource["schema"]);
  gql.valid && gql.depth <= 5 && gql.complexity <= 100;
```

### Operation Type Control

```sapl
policy "mutations-require-admin"
permit action == "execute";
  var gql = graphql.validateQuery(resource.query, resource["schema"]);
  gql.valid && (gql.operation != "mutation" || subject.role == "admin");
```

### Batching Attack Prevention

```sapl
policy "prevent-batching"
deny action == "execute";
  var gql = graphql.validateQuery(resource.query, resource["schema"]);
  gql.security.aliasCount > 10 || gql.security.batchingScore > 50;
```

### Comprehensive Security

```sapl
policy "comprehensive-security"
permit action == "execute";
  var gql = graphql.validateQuery(resource.query, resource["schema"]);
  gql.valid &&
  gql.depth <= 5 &&
  gql.fieldCount <= 50 &&
  gql.security.aliasCount <= 10 &&
  gql.security.maxPaginationLimit <= 100 &&
  !gql.security.hasCircularFragments &&
  !gql.security.isIntrospection &&
  !("ssn" in gql.fields);
```

## Named fragments

Both `analyzeQuery` and `validateQuery` count a named fragment's selections wherever an operation spreads it,
including through other fragments. A spread adds no depth of its own. Fields keep their order and repetitions.
For example, `{ ...F ...F } fragment F on Query { ssn }` gives `fields = ["ssn", "ssn"]` and `depth = 1`.
The same rule applies to aliases, directives, arguments, pagination, introspection and complexity.
`ast.fragments` lists the original definitions without expanding their spreads.

If an operation reaches an unknown fragment or a cycle, `valid` is false. Check `valid` before using the metrics.

## Multiple operations

The server selects an operation by name at request time. These functions do not receive that name.
If a document mixes queries, mutations or subscriptions, both functions return `valid=false`.
Check `valid` before using `operation` or the metrics.

When all operations have the same kind, `operation` gives that kind. The metrics include fields from
every operation, the maximum depth and pagination limit, and any introspection or circular fragments.
Only `ast.operationName` and `ast.variables` describe the first operation in source order.

## Error Handling

Invalid queries set `valid` to false with errors in `errors` array. Check `valid` before using other metrics.

## Limits

To bound memory and computation on untrusted input, the following limits apply:

- Reported query depth is capped at 100. The `depth` metric never exceeds this value regardless of how
  deeply the query or its operations nest, so depth comparisons in policies saturate at 100.
- A query passed to `validateQuery` or `analyzeQuery` may be at most 512 KB (524288 bytes). A larger query
  is rejected with an error before GraphQL parsing.
- Across all operations, expanded fragments may total at most 512 KiB (524288 bytes). Each spread counts
  the UTF-8 bytes of its compact selection set, including braces. Nested spreads count their bodies again.
  Exceeding the limit sets `valid` to false.
- A schema passed to `validateQuery` or `parseSchema` may be at most 512 KB (524288 bytes). A larger schema
  is rejected with an error.

These limits apply because this input may originate from the authorization subscription or from policy
information points, which are not vetted to the same degree as the policies and variables shipped with the
PDP configuration.


---

## complexity

```
graphql.complexity(OBJECT parsed, OBJECT fieldWeights) -> NUMBER
```

Adds the weight of each field occurrence and twice the query depth. A field without a numeric
weight counts as 1. Numeric weights and depth must be non-negative integers. The function returns
an error for a negative or fractional cost or if the exact total is outside the SAPL number range.

**Example:**
```sapl
var gql = graphql.validateQuery(resource.query, resource["schema"]);
var weights = {"posts": 5, "comments": 3};
graphql.complexity(gql, weights) <= 200;
```


---

## validateQuery

```
graphql.validateQuery(TEXT query, TEXT schema) -> OBJECT
```

Parses and validates a GraphQL query against a schema.

Returns comprehensive security analysis including validation, field extraction,
complexity metrics, and potential security concerns. The metrics include every use of a named fragment.

**Example:**
```sapl
var gql = graphql.validateQuery(resource.query, resource["schema"]);
gql.valid && gql.depth <= 5 && !("ssn" in gql.fields);
```


---

## analyzeQuery

```
graphql.analyzeQuery(TEXT query) -> OBJECT
```

Parses a GraphQL query without schema validation. The metrics include every use of a named fragment.

**Example:**
```sapl
var gql = graphql.analyzeQuery(resource.query);
gql.depth <= 5 && gql.security.aliasCount <= 10;
```


---

## parseSchema

```
graphql.parseSchema(TEXT schema) -> OBJECT
```

Parses and validates a GraphQL schema definition.

**Example:**
```sapl
var schemaResult = graphql.parseSchema(resource["schema"]);
schemaResult.valid;
```


---


---
layout: default
title: graphql
parent: Functions
nav_order: 110
---
# graphql

Inspect GraphQL requests and schemas without execution.

Use `graphql.isExecutable(query)` to check syntax and
`graphql.validateQuery(query, schema)` to validate the whole document.
Both return a Boolean. Pass the query and the service schema as text in
GraphQL syntax and Schema Definition Language (SDL), respectively.

For a report, use `graphql.analyzeQuery(query, schema)` or omit the schema
for checks that need only the query. Static inspection includes every
operation and every reachable fragment spread. To authorize one operation
with its variables, use `graphql.analyzeOperation`. No function executes
the request or fetches a schema.

Check `isValid` before using a report. For a cost limit, also require
`bounded` before comparing `nodes`. For example, this policy limits the
selected operation to 1000 field occurrences with unit weights.

```sapl
policy "limit selected GraphQL operation"
permit
    var report = graphql.analyzeOperation(resource.query, resource.operationName,
        resource.variables, resource["schema"]);
    report.isValid;
    report.bounded;
    report.nodes <= 1000;
```

The report keys `valid`, `operation`, `ast`, `security` and `complexity`
are gone. Read `operations`, `selections`, `directives` and the top-level
metrics instead. Use `graphql.complexity(query, schema, weights)` for a
weighted count across all operations.

Custom input scalars accept any literal and compatible variables statically.
Nullability still applies. Only the service can check scalar coercion.

Each document allows 524288 UTF-8 bytes, 16384 tokens, 256 bytes per name and
100 per number. Numeric conversion allows exponents from -900 to 900.
Selection sets and input values allow 32 levels, list types 16.
Expansion allows 4096 selections and 32 levels across all operations. Input
checks allow 64 levels. Reports allow 1048576 units, counting 16 per value
plus UTF-8 bytes of keys, strings and normalized plain numbers.
A call shares 200000 work units across parsing, expansion, schema and request
checks, field comparisons and cost. Unsupported constructs and exhausted
limits give false for predicates and `isValid: false` for reports. Only a
wrong argument type gives a SAPL error for a report. A policy should test
`isValid` first. The `errors` array lists distinct message texts in discovery
order. A failed check can prevent dependent checks from running.
SDL may declare built-in directives explicitly. Repeated locations in a
definition count once. Directive names must be unique. Built-in scalar and
introspection type names are reserved.


---

## isExecutable

`graphql.isExecutable(query)`

Checks executable syntax only. Unsupported syntax and exhausted budgets return false.


---

## analyzeQuery

`graphql.analyzeQuery(query, schema)`

Returns an object with Boolean `isValid` and an `errors` array of message
texts, empty when valid. Test `isValid` first. It requires valid SDL and
successful static validation of every operation, as in `validateQuery`.
An unreadable or invalid schema leaves the query metrics available.

A parsed query retains all metrics even when validation fails. A query syntax
error or an exhausted limit leaves only `isValid: false` and `errors`.

`operations` lists all operations in source order. `fields`, `paths` and
`selections` describe every reachable field occurrence. `rootFields` lists
the top level occurrences. `directives` records each application. Each spread
visits every matching definition in order. Missing targets and a name already
on the current path add no fields. An ambiguous `variables` or `arguments`
map is absent from its entry when duplicate keys would overwrite a value.

`fieldCount`, `rootFieldCount`, `aliasCount` and `depth` count fields, roots,
aliases and the longest field path. `introspection` tests actual field names.
`maxPaginationLimit` is the largest explicit nonnegative pagination integer,
zero if none occurs and null if any pagination value is unresolved.

For example, `graphql.analyzeQuery("{x}", "type Query{x:Int}")` has
`isValid: true`, `errors: []`, `fields: ["x"]` and `fieldCount: 1`.
Replacing the query with `"{missing}"` gives `isValid: false` and a field
error. The result still has `fields: ["missing"]` and `fieldCount: 1`.


---

## analyzeQuery

`graphql.analyzeQuery(query)`

Returns an object with Boolean `isValid` and an `errors` array of message
texts, empty when valid. Test `isValid` first. Without SDL it covers syntax,
operation names and anonymity, unique keys, fragment use and cycles, variable
definitions and uses, and subscription root restrictions. At least one
operation is required. Field existence and type checks require SDL.

A parsed query retains all metrics even when validation fails. A query syntax
error or an exhausted limit leaves only `isValid: false` and `errors`.

`operations` lists all operations in source order. `fields`, `paths` and
`selections` describe every reachable field occurrence. `rootFields` lists
the top level occurrences. `directives` records each application. Each spread
visits every matching definition in order. Missing targets and a name already
on the current path add no fields. An ambiguous `variables` or `arguments`
map is absent from its entry when duplicate keys would overwrite a value.

`fieldCount`, `rootFieldCount`, `aliasCount` and `depth` count fields, roots,
aliases and the longest field path. `introspection` tests actual field names.
`maxPaginationLimit` is the largest explicit nonnegative pagination integer,
zero if none occurs and null if any pagination value is unresolved.

For example, `graphql.analyzeQuery("{x}")` has `isValid: true`, `errors: []`
and `fieldCount: 1`. For `"{x} fragment F on Query{y}"` the fragment is unused.
The result has `isValid: false`, a fragment error and the same one field `x`.


---

## analyzeOperation

`graphql.analyzeOperation(query, operationName, variables, schema)`

Returns an object with Boolean `isValid` and an `errors` array of message
texts, empty when valid. Test `isValid` first. The whole document and SDL
must validate. Supply a name, or null or undefined for a single operation.
Supply variables as an object keyed by name without the dollar sign.
Extra keys count against the limits and are ignored during coercion.
Defaults apply only to missing values. Custom scalar values pass through
for the service to check. Any failure leaves only `isValid: false` and
`errors`. There are no partial metrics or cost fields.

The `analyzeQuery` metrics cover just the chosen operation. Its variable
declarations remain visible. Field and directive arguments substitute
coerced variables. Skip and include conditions filter selections before
collection. Equal response keys merge within a concrete type scope.
For abstract results all possible branches count, with distinct sets of
possible objects counted separately. No fields are executed.

`nodes` and `bounded` use the rules of `complexity` with unit weights.
Pagination variables use their coerced values. An unknown size gives
`bounded: false` and `nodes: null`.

For example, with `type Query{x:Int}`, selecting `Q` in `query Q{x x}`
with `{}` gives `isValid: true`, `errors: []`, `fields: ["x"]` and
`nodes: 1`. Selecting `Z` gives `isValid: false` and an operation error.


---

## validateQuery

`graphql.validateQuery(query, schema)`

Checks all operations against SDL. Invalid or unsupported input and exhausted budgets return false.
Custom scalar literals and variables of the declared type pass statically. The service checks coercion.


---

## parseSchema

`graphql.parseSchema(schema)`

Returns an object with Boolean `isValid` and an `errors` array of message
texts, empty when valid. Test `isValid` first. It means the SDL parses and
passes static type system checks with all extensions applied. Unreadable SDL
or an exhausted limit leaves only `isValid: false` and `errors`.

Readable SDL retains each unambiguous declaration map even if validation fails.
`roots` maps operation kinds to declared or conventional type names. It is
absent for multiple schema definitions or duplicate root mappings.
`types` describes fields, inputs, enum values and members. It is absent for
conflicting declaration keys or an extension without a matching type.
`directives` lists explicit directive definitions and is absent for conflicting
directive or argument definitions. `applications` lists directives by schema
coordinate. It is absent if a type or directive map is ambiguous, an extension
cannot be attached or an application contains duplicate argument keys.

For example, `type Query{x:Int}` is valid. In `type Query{x:Missing}` the
unknown type makes `isValid` false. The declared type of `Query.x` is still
available as `types.Query.fields.x.type` with the value `"Missing"`.


---

## complexity

`graphql.complexity(query, schema, weights)`

Returns an object with Boolean `isValid` and an `errors` array of message
texts, empty when valid. Test `isValid` first. It requires a valid query,
schema and weights within the budgets. On failure both `nodes` and `bounded`
are absent. A size, product or running total above 1000000000000 fails even
when another branch is unbounded.

When valid, test `bounded` before using `nodes`, the weighted upper bound on
response field occurrences across all operations. The schema identifies list
fields. The bound assumes resolvers enforce the supplied sizes. It does not
bound response bytes, scalar list items or runtime.

Each selection contributes its field weight times the product of the sizes
of all enclosing list fields. A list multiplies its children only. Count aliases,
repeated fragments and conditional selections separately. Use actual field
names as keys in `weights`. Missing weights default to 1. Supply at most 4096
weights, each an integer from 0 through 2147483647.

For every list, use the largest explicit integer among `first`, `last`, `limit`
and `take` on that field, ignoring ASCII case. Zero is allowed. A size is unknown
if no such argument occurs or any matching argument is a variable, has a minus
sign or is not an integer literal. A list of lists has no bound for its inner
lists. Defaults, `skip` and `offset` never supply a size. An unknown size gives
`{"isValid":true,"errors":[],"bounded":false,"nodes":null}`.

For example, let `users` and `posts` return lists. With `{"title":2}` as weights,
`{users(first:2){id posts(limit:3){title}}}` counts 1 for users, 2 for id,
2 for posts and 2 times 3 times 2 for title. The result is
`{"isValid":true,"errors":[],"nodes":17,"bounded":true}`. With empty weights
it is 11 nodes. If `first` expects an Int, `{users(first:1.5){id}}` gives
`isValid: false` and an input error, with neither cost field present.


---


---
layout: default
title: graph
parent: Functions
nav_order: 109
---
# graph

Graph functions: reachability, transitive closure, and shortest paths.

# Graph Function Library (name: graph)

Functions for working with graphs represented as JSON objects.

## Graph formats

**Adjacency list:** ``{ "admin": ["manager", "auditor"], "manager": ["viewer"] }``

**Entity graph:** ``{ "admin": { "children": ["manager"], "attributes": { "permissions": ["approve"] } } }``

## Performance

When the graph is a PDP configuration variable, a transitive-closure call is a constant
expression, so the compiler evaluates it once at compile time and reuses the result for
every decision instead of recomputing it per request. For a large graph, or a graph
supplied at runtime, use `reachable` (single-source) or `isReachable` (single-pair),
which do not materialize a closure.

## Closure order

Closures list the graph's keys in their input order, followed by nodes that occur only
as neighbors in the order they are first mentioned. Projections collect attributes in
this order and preserve the order of elements in each attribute array.

## Limits

The transitive closure functions are capped at 1000000 output entries and return an error
value above that. `transitiveClosureProjection` additionally caps flattened projected
attribute values at 1000000 across the whole returned object. These limits apply because
the input may originate from the authorization subscription or from policy information points,
which are not vetted to the same degree as the policies and variables shipped with the PDP
configuration.


---

## reachable

```graph.reachable(OBJECT graph, STRING|ARRAY initial)```: Single-source BFS reachability.
Returns array of reachable node IDs in BFS discovery order. O(V + E).


---

## isReachable

```graph.isReachable(OBJECT graph, STRING|ARRAY from, STRING to)```: Single-pair reachability.
Returns true if `to` is reachable from `from`, where a node reaches itself. The search stops
as soon as the target is found. O(V + E) worst case with constant output, and constant memory
beyond the visited set. Prefer this for a ReBAC check on a large graph instead of materializing
a full transitive closure.

```sapl
graph.isReachable(rolesHierarchy, subject.role, "viewer");
```


---

## reachablePaths

```graph.reachablePaths(OBJECT graph, STRING|ARRAY initial)```: Single-source shortest
paths via BFS. O(V + E). Returns array of paths (each an array of node IDs). The total
emitted path steps are capped at 1000000 and an error value is returned above that, since
paths can grow to O(V^2) on a large or runtime-supplied graph.


---

## transitiveClosure

```graph.transitiveClosure(OBJECT graph)```: All-pairs transitive closure via Tarjan's SCC
decomposition. Each array lists reachable nodes in graph order. Traversal is iterative.
The total number of entries can grow quadratically with the number of nodes.

```sapl
var closed = graph.transitiveClosure(rolesHierarchy);
"viewer" in closed[(subject.role)];
```


---

## transitiveClosure

```graph.transitiveClosure(OBJECT entityGraph, STRING edgeKey)```: All-pairs transitive
closure of the entity graph. Each array lists reachable nodes in graph order.

```sapl
var closed = graph.transitiveClosure(roleEntities, "children");
"viewer" in closed[(subject.role)];
```


---

## transitiveClosureSet

```graph.transitiveClosureSet(OBJECT entityGraph, STRING edgeKey)```: Transitive closure of
entity graph with O(1) key lookup. Each set lists its keys in graph order.

```sapl
var closed = graph.transitiveClosureSet(roleEntities, "children");
closed[(subject.role)]["viewer"] != undefined;
```


---

## transitiveClosureSet

```graph.transitiveClosureSet(OBJECT graph)```: Transitive closure with O(1) key lookup.
Each set lists its keys in graph order.

```sapl
var closed = graph.transitiveClosureSet(rolesHierarchy);
closed[(subject.role)]["viewer"] != undefined;
```


---

## transitiveClosureProjection

```graph.transitiveClosureProjection(OBJECT entityGraph, STRING edgeKey, STRING attrKey)```:
Collects a named attribute from each reachable node in graph order. Array attributes
retain their element order and duplicates when flattened.

```sapl
var perms = graph.transitiveClosureProjection(roleEntities, "children", "permissions");
{ "action": action, "type": resource.type } in perms[(subject.role)];
```


---

## reachable_paths

Deprecated alias for `graph.reachablePaths`. Returns the same shortest paths.

---


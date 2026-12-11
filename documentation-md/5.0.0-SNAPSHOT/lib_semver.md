---
layout: default
title: semver
parent: Functions
nav_order: 124
---
# semver

Functions for semantic version comparison and validation in authorization policies.

# Semantic Versioning in Authorization Policies

This library provides functions for working with semantic versions in SAPL policies, following the Semantic Versioning 2.0.0 specification. Use these functions to implement version-based access control, check API compatibility between services, and gate features based on client versions.

## Understanding Version Format

Semantic versions follow the format `MAJOR.MINOR.PATCH[-PRERELEASE][+BUILDMETADATA]`. Each component serves a specific purpose:

- MAJOR: Incremented for incompatible API changes (e.g., `2.0.0`)
- MINOR: Incremented when adding backwards-compatible functionality (e.g., `1.5.0`)
- PATCH: Incremented for backwards-compatible bug fixes (e.g., `1.0.3`)
- PRERELEASE: Optional pre-release identifier with dot-separated alphanumeric parts (e.g., `alpha`, `beta.1`, `rc.2`)
- BUILDMETADATA: Optional build metadata with dot-separated alphanumeric parts (e.g., `build.123`, `sha.5114f85`)

Valid examples include `1.0.0`, `2.3.5-alpha`, and `1.0.0-beta.2+build.456`. Whitespace is not trimmed. Major, minor and patch are at most 9007199254740991. Numeric prerelease and build identifiers have no digit limit. Numeric version components and numeric pre-release identifiers cannot have leading zeros. Build identifiers may have leading zeros. Identifiers contain only ASCII letters, digits and hyphens. There is no fixed version length limit.

The library accepts a lowercase `v` prefix for compatibility with Git tags (e.g., `v1.0.0`). However, uppercase `V` is not supported. While the strict SemVer 2.0.0 specification excludes any prefix, lowercase `v` is widely adopted in version control systems.

## How Version Comparison Works

Version precedence follows semantic versioning rules. Major, minor, and patch numbers are compared numerically. Pre-release versions always come before their corresponding normal versions (e.g., `1.0.0-alpha` is lower than `1.0.0`). Numeric pre-release identifiers compare numerically and precede other identifiers. Other identifiers compare lexically in ASCII order. A longer list of otherwise equal identifiers has higher precedence. Build metadata never affects version precedence.

## Expressing Version Ranges

The library supports the node-semver range grammar for flexible version matching:

- **Operators**: `>=1.0.0`, `>1.0.0`, `<=2.0.0`, `<2.0.0`, `=1.0.0`
- **Hyphen ranges**: `1.2.3 - 2.3.4` (both ends inclusive)
- **X-ranges**: `1.2.x`, `1.x`, `*` (wildcards for matching any value)
- **Tilde**: `~1.2.3` (allows patch-level changes: `>=1.2.3 <1.3.0`)
- **Caret**: `^1.2.3` (allows minor-level changes: `>=1.2.3 <2.0.0`)
- **OR**: `>=1.0.0 || >=2.0.0`
- **AND**: `>=1.0.0 <2.0.0` (space-separated conditions)

A missing component is a wildcard. Caret ranges follow the first nonzero component, with `^0.x` expanding to `>=0.0.0 <1.0.0-0` and `^0.0.x` to `>=0.0.0 <0.1.0-0`. Tilde also accepts `~>`. Empty ranges and empty alternatives match all releases. Range whitespace is ASCII whitespace. A pre-release satisfies a comparator set only if that set names a pre-release with the same major, minor and patch. Invalid versions and any invalid range token produce errors. Ivy ranges, `latest`, and `+` wildcards are refused.

`isPreRelease` tests for pre-release identifiers, including in major zero. `isStable` requires a positive major and no pre-release identifiers. `isCompatibleWith` uses the second version as the required API, requiring matching major and minor when its major is zero and matching major otherwise. `diff` ignores build metadata. Version selection validates the range first and refuses every invalid array entry with its zero based index. Equal precedence preserves the first matching entry. Coercion extracts the first version shaped sequence of at most sixteen digits per component, fills missing components with zero, and discards pre-release and build suffixes. An invalid first sequence is an error.

## Common Authorization Scenarios

Version-based access control is essential for managing API lifecycle and ensuring security. For instance, you might need to block clients using deprecated API versions to force security updates. Here's how to enforce a minimum client version:

```sapl
policy "enforce_minimum_secure_version"
deny
  semver.isLower(subject.clientVersion, "2.5.0");
```

Feature gating lets you enable advanced functionality only for clients meeting version requirements. This prevents older clients from attempting to use features they don't support:

```sapl
policy "advanced_analytics_feature"
permit action.name == "useAdvancedAnalytics";
  semver.isHigherOrEqual(subject.appVersion, "3.2.0");
```

API compatibility checking ensures services can communicate properly. When services depend on each other, you need to verify they speak compatible API versions:

```sapl
policy "service_compatibility"
permit action.name == "invokeService";
  semver.isCompatibleWith(subject.serviceVersion, resource.requiredApiVersion);
```

Restricting pre-release versions to specific roles prevents unstable builds from reaching production environments. Development and staging teams might use pre-release versions, but production systems should only run stable releases:

```sapl
policy "production_stable_only"
deny action.name == "deployToProduction";
  semver.isPreRelease(resource.version);
  subject.role != "release-manager";
```

Compatibility windows help manage gradual rollouts. When migrating between major versions, you often need to support a range of client versions temporarily:

```sapl
policy "migration_compatibility_window"
permit
  semver.isBetween(subject.clientVersion, "2.0.0", "3.5.0");
```


---

## equals

```equals(TEXT version1, TEXT version2)```: Checks version equality.

Returns true if versions are semantically equal. Build metadata ignored.

```sapl
policy "exact_version_required"
permit
  semver.equals(resource.apiVersion, "2.1.0");
```


---

## compare

```compare(TEXT version1, TEXT version2)```: Compares two semantic versions.

Returns -1 if version1 < version2, 0 if equal, 1 if version1 > version2.
Build metadata ignored per specification.

```sapl
policy "minimum_version"
permit
  semver.compare(resource.version, "2.0.0") >= 0;
```


---

## parse

```parse(TEXT versionString)```: Parses a semantic version string into components.

Returns an object with version parts. Accepts versions with or without lowercase `v` prefix.
Returns error if string is not valid.

Result fields:
- `version`: Complete version without v-prefix
- `major`, `minor`, `patch`: Version numbers
- `isStable`: Boolean indicating a positive major and no pre-release identifiers
- `isPreRelease`: Boolean indicating pre-release
- `preRelease`: Array of pre-release identifiers
- `buildMetadata`: Array of build metadata identifiers

```sapl
policy "require_stable_major_2"
permit
  var parsed = semver.parse(subject.clientVersion);
  parsed.major >= 2;
  parsed.isStable;
```


---

## isCompatibleWith

```isCompatibleWith(TEXT version1, TEXT version2)```: Tests API compatibility.

Returns true if versions are API-compatible per semantic versioning:
- Major 0 (0.y.z): Only exact major.minor match is compatible
- Major 1+: Same major version indicates compatibility

```sapl
policy "api_compatibility"
permit
  semver.isCompatibleWith(subject.clientVersion, resource.apiVersion);
```


---

## diff

```diff(TEXT version1, TEXT version2)```: Determines version change type.

Returns "major", "minor", "patch", "prerelease", or "none" for equal versions.
Determines if version change requires approval or special handling.

```sapl
policy "breaking_change_approval"
permit action.name == "deploy";
  var changeType = semver.diff(resource.currentVersion, resource.newVersion);
  changeType != "major" || subject.role == "architect";
```


---

## isValid

```isValid(TEXT versionString)```: Validates semantic version format.

Returns true if string conforms to Semantic Versioning 2.0.0. Accepts lowercase `v` prefix.

```sapl
policy "require_valid_version"
deny
  !semver.isValid(resource.serviceVersion);
```


---

## isLower

```isLower(TEXT version1, TEXT version2)```: Tests if version1 < version2.

```sapl
policy "block_outdated_clients"
deny
  semver.isLower(subject.clientVersion, "2.0.0");
```


---

## isStable

```isStable(TEXT version)```: Tests if version is stable release.

Returns true if the major is positive and no pre-release identifiers exist.

```sapl
policy "production_ready"
permit
  semver.isStable(resource.version);
  action.name == "production";
```


---

## isPreRelease

```isPreRelease(TEXT version)```: Tests if version is pre-release.

Returns true if pre-release identifiers exist, including for major zero.

```sapl
policy "block_unstable"
deny
  semver.isPreRelease(resource.version);
```


---

## coerce

```coerce(TEXT value)```: Coerces string to valid semantic version.

Extracts the first version shaped sequence with one to sixteen digits per component.
Missing components become zero. Pre-release and build suffixes are discarded.
The first sequence must have no leading zeros and all components must be at most 9007199254740991.

```sapl
policy "normalize_version"
permit
  var normalized = semver.coerce(resource.version);
  semver.isHigherOrEqual(normalized, "2.0.0");
```


---

## isHigher

```isHigher(TEXT version1, TEXT version2)```: Tests if version1 > version2.

```sapl
policy "early_access_features"
permit
  semver.isHigher(subject.clientVersion, "3.0.0");
```


---

## isLowerOrEqual

```isLowerOrEqual(TEXT version1, TEXT version2)```: Tests if version1 <= version2.

```sapl
policy "version_ceiling"
permit
  semver.isLowerOrEqual(resource.apiVersion, "3.5.0");
```


---

## isHigherOrEqual

```isHigherOrEqual(TEXT version1, TEXT version2)```: Tests if version1 >= version2.

```sapl
policy "feature_gate"
permit
  action.name == "advancedFeature";
  semver.isHigherOrEqual(resource.version, "2.5.0");
```


---

## haveSameMajor

```haveSameMajor(TEXT version1, TEXT version2)```: Tests for matching major version.

```sapl
policy "api_v2_only"
permit
  semver.haveSameMajor(resource.apiVersion, "2.0.0");
```


---

## haveSameMinor

```haveSameMinor(TEXT version1, TEXT version2)```: Tests for matching major and minor version.

```sapl
policy "minor_version_match"
permit
  semver.haveSameMinor(resource.version, "2.3.0");
```


---

## haveSamePatch

```haveSamePatch(TEXT version1, TEXT version2)```: Tests for matching major, minor, and patch version.

```sapl
policy "exact_patch_match"
permit
  semver.haveSamePatch(resource.version, "2.3.5");
```


---

## isBetween

```isBetween(TEXT version, TEXT minimum, TEXT maximum)```: Tests if version is in range.

Returns true if minimum <= version <= maximum. Both bounds inclusive.

```sapl
policy "compatibility_window"
permit
  semver.isBetween(subject.clientVersion, resource.minVersion, resource.maxVersion);
```


---

## getMajor

```getMajor(TEXT version)```: Extracts major version number.

```sapl
policy "api_v3_only"
permit
  semver.getMajor(subject.apiVersion) == 3;
```


---

## getMinor

```getMinor(TEXT version)```: Extracts minor version number.

```sapl
policy "feature_availability"
permit
  semver.getMajor(resource.version) == 2;
  semver.getMinor(resource.version) >= 3;
```


---

## getPatch

```getPatch(TEXT version)```: Extracts patch version number.

```sapl
policy "specific_patch"
permit
  semver.getMajor(resource.version) == 1;
  semver.getMinor(resource.version) == 0;
  semver.getPatch(resource.version) >= 5;
```


---

## satisfies

```satisfies(TEXT version, TEXT range)```: Tests if version satisfies range expression.

Returns true if version satisfies NPM-style range. Supports operators (>=, >, <=, <, =),
hyphen ranges (1.2.3 - 2.3.4), X-ranges (1.2.x, 1.x, *), tilde (~1.2.3 allows patch),
caret (^1.2.3 allows minor), and logical operators (||, space-separated AND).
Uses the node-semver grammar and excludes pre-releases unless the matching comparator set
names a pre-release of the same numeric core. Invalid versions or range tokens are errors.

```sapl
policy "version_range"
permit
  semver.satisfies(subject.clientVersion, ">=2.0.0 <3.0.0");
```


---

## maxSatisfying

```maxSatisfying(ARRAY versions, TEXT range)```: Finds highest version matching range.

Returns highest version from array satisfying range, or null if none match.
Validates the range first, even for an empty array. Every element must be a valid version text.
An invalid element is an error naming its zero based index. Equal precedence preserves the first match.

```sapl
policy "use_latest_compatible"
permit
  var compatible = semver.maxSatisfying(resource.availableVersions, "^2.0.0");
  compatible != null;
```


---

## minSatisfying

```minSatisfying(ARRAY versions, TEXT range)```: Finds lowest version matching range.

Returns lowest version from array satisfying range, or null if none match.
Validates the range first, even for an empty array. Every element must be a valid version text.
An invalid element is an error naming its zero based index. Equal precedence preserves the first match.

```sapl
policy "require_minimum"
permit
  var minimum = semver.minSatisfying(resource.supportedVersions, ">=1.0.0");
  semver.isHigherOrEqual(subject.clientVersion, minimum);
```


---


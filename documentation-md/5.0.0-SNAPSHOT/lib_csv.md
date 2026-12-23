---
layout: default
title: csv
parent: Functions
nav_order: 104
---
# csv

CSV parsing and generation for authorization policies.

# CSV Operations

Parse CSV documents into SAPL data structures for authorization decisions based on
tabular data. Convert SAPL arrays into CSV format for audit logs and reports.
Process user lists, permission matrices, and configuration tables stored as CSV.

## Core Principles

CSV parsing treats the first row as column headers. Each subsequent row becomes an
object with properties named after the headers. All values are parsed as strings -
type conversion must be done explicitly in policies. Names and fields are taken as
written, spaces included. Empty lines are skipped and a leading byte order mark is
removed. A record with fewer fields omits the missing names, a record with more
fields than the header is an error. Written records end with CRLF. CSV generation takes an array
of objects and uses the first object's keys as column headers. Empty arrays produce
empty CSV output.

## Access Control Patterns

Parse allowlists from CSV files to check if users or resources are permitted.
Compare incoming requests against lists maintained in external systems.

```sapl
policy "check_allowlist"
permit action == "access_resource";
    var allowlistCsv = resource.config.allowedUsers;
    var allowlist = csv.csvToVal(allowlistCsv);
    allowlist[?(@.username == subject.username)] != [];
```

Parse permission matrices that define which roles can perform which actions on
which resource types. Match the current request against the matrix.

```sapl
policy "permission_matrix"
permit
    var matrixCsv = environment.permissionMatrix;
    var matrix = csv.csvToVal(matrixCsv);
    var matches = matrix[?(@.role == subject.role &&
                          @.action == action.name &&
                          @.resourceType == resource.type)];
    matches != [];
```

Validate bulk operations by parsing uploaded CSV files and checking each row
against authorization rules before processing.

```sapl
policy "bulk_import"
permit action == "import_users";
    var uploadedCsv = resource.fileContent;
    var users = csv.csvToVal(uploadedCsv);
    var invalidUsers = users[?(!(@.domain in subject.allowedDomains))];
    invalidUsers == [];
```

Generate audit logs as CSV for compliance reporting. Convert policy evaluation
results into tabular format for analysis.

```sapl
policy "audit_access"
permit
obligation
    {
        "type": "audit",
        "format": "csv",
        "data": csv.valToCsv([{
            "user": subject.username,
            "action": action.name,
            "resource": resource.id,
            "timestamp": environment.currentDateTime
        }])
    }
```

Parse department hierarchies or organizational structures from CSV to determine
authorization scope based on reporting relationships.

```sapl
policy "hierarchical_access"
permit action == "view_employee_data";
    var orgStructure = csv.csvToVal(environment.organizationCsv);
    orgStructure[?(@.managerId == subject.employeeId &&
                   @.employeeId == resource.employeeId)] != [];
```

Parse configuration tables that map resource types to required permissions.
Look up the required permissions for the requested resource type.

```sapl
policy "resource_permissions"
permit
    var configCsv = environment.resourcePermissionConfig;
    var config = csv.csvToVal(configCsv);
    var matches = config[?(@.resourceType == resource.type)];
    matches != [];
    matches[0].permissions in subject.permissions;
```

## Limits

To bound memory and computation on untrusted input, the following limits apply:

- The input is limited to 1 MB.
- Parsing is bounded to a maximum nesting depth of 500 and a maximum number length of 1000 characters.
- Serialization output is limited to 10000000 characters.

These limits apply because this input may originate from the authorization subscription or from policy information points, which are not vetted to the same degree as the policies and variables shipped with the PDP configuration.


---

## csvToVal

```csv.csvToVal(TEXT csv)```

Parses a CSV document with headers into a SAPL array of objects. The first row is
treated as column headers, and each subsequent row becomes an object with properties
named after those headers. All values are parsed as strings. Duplicate headers are
rejected.

Input longer than 1 MB (1048576 characters) is rejected with an error, so a hostile
attribute value cannot exhaust the evaluation thread.

Parameters:
- csv: CSV text with headers in first row

Returns: Array of objects, one per data row

Example: Parse user allowlist
```sapl
policy "example"
permit
    var csvText = "username,department\nalice,engineering\nbob,sales";
    var users = csv.csvToVal(csvText);
    users[?(@.username == subject.username)] != [];
```


---

## valToCsv

```csv.valToCsv(ARRAY array)```

Converts a SAPL array of objects into a CSV string with headers. The keys of the
first object determine the column headers. Subsequent objects should have the same
keys for consistent output. Returns an empty string for empty arrays. Cells must be text,
numbers, booleans or null. If two distinct field names in any object become the same
header after formula escaping, the entire export is rejected.

To prevent CSV formula injection, a cell whose text begins with =, +, -, @, a tab,
or a carriage return is prefixed with a single quote, so a spreadsheet that opens
the output treats it as text rather than a formula.

Parameters:
- array: Array of objects to convert

Returns: CSV string with headers

Example: Generate audit log
```sapl
policy "example"
permit
obligation
    {
        "type": "audit",
        "log": csv.valToCsv([{
            "user": subject.username,
            "action": action.name,
            "resource": resource.id
        }])
    }
```


---


---
layout: default
title: yaml
parent: Functions
nav_order: 134
---
# yaml

Function library for YAML marshalling and unmarshalling operations.

# YAML Function Library

Enables YAML processing in SAPL policies for configuration-based authorization systems
and cloud-native environments. Parse YAML configurations into SAPL values for policy
evaluation, or serialize authorization decisions into YAML format for integration with
infrastructure-as-code and configuration management systems.

## Reading

A text must hold exactly one document. It is read by the YAML 1.2 Core schema:
`null`, `~` and the empty scalar are null, `true` and `false` are Booleans, and
decimal, `0o` octal and `0x` hexadecimal integers and decimals are exact numbers.
Every other plain scalar, such as `yes`, `on` or `2001-12-14`, and every quoted scalar
is text. Infinity and NaN are errors. The tags `!!str`, `!!null`, `!!bool`, `!!int`,
`!!float`, `!!map` and `!!seq` are supported. Aliases resolve to their anchored values.
Keys are the text as read, so `1: a` has the key `"1"`, and a duplicate key keeps the
last value. Any failure makes the whole call an error.

## Writing

A value is written as block YAML with two spaces of indentation and a line feed after
every line. Every text is written in double quotes, so no text can be read as a number,
a Boolean or null. A key is written plain when it is an identifier of letters, digits
and underscores and no word YAML reads as a Boolean or null, and in double quotes
otherwise. An empty array is `[]` and an empty object is `{}`. A number is written as
SAPL writes it as JSON.

## Limits

To bound memory and computation on untrusted input, the following limits apply:

- The input is limited to 1 MB.
- Parsing is bounded to a maximum nesting depth of 500 and a maximum number length of 1000 characters.
- At most 50 aliases may refer to collections. Recursive aliases are rejected.
- Serialization output is limited to 10000000 characters.

These limits apply because this input may originate from the authorization subscription or from policy information points, which are not vetted to the same degree as the policies and variables shipped with the PDP configuration.


---

## valToYaml

```valToYaml(value)```: Converts a SAPL value into block YAML. Every text is written
in double quotes.

**Example:**
```sapl
policy "export_audit_log"
permit
   var auditEntry = {"user":"bob","action":"READ","resource":"/api/data","timestamp":"2025-01-15T10:30:00Z"};
   var auditYaml = yaml.valToYaml(auditEntry);
   // auditYaml is "user: \"bob\"\naction: \"READ\"\n..."
```


---

## yamlToVal

```yamlToVal(TEXT yaml)```: Converts a well-formed YAML document into a SAPL value
representing the content of the YAML document.

Input longer than 1 MB (1048576 characters) is rejected with an error, and nesting
depth is bounded, so a hostile attribute value cannot exhaust the evaluation thread.

**Example:**
```sapl
policy "permit_resource_owner"
permit
   var resourceConfig = "owner: alice\nclassification: CONFIDENTIAL\naccessLevel: 3";
   var parsedResource = yaml.yamlToVal(resourceConfig);
   parsedResource.owner == subject.name;
```


---


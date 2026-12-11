---
layout: default
title: http
parent: Attribute Finders
nav_order: 201
---
# http

This Policy Information Point gets and monitors HTTP based information.

This Policy Information Point provides means to source attribute data by consuming
HTTP-based APIs and WebSockets.

## Attribute Invocation

Attributes are named after the HTTP verb: `get`, `post`, `put`, `patch`, `delete`,
and `websocket`. Each is available as an environment attribute or as an attribute of
a resource URL.

| Policy syntax | Meaning |
|---|---|
| `<http.get(request)>` | Environment attribute, HTTP GET with request settings. |
| `"https://api.example.com".<http.get>` | Entity attribute, HTTP GET with default settings. |
| `"https://api.example.com".<http.get(request)>` | Entity attribute, URL used as `baseUrl`, custom settings. |
| `<http.post(request)>` | Environment attribute, HTTP POST. |
| `<http.websocket(request)>` | Environment attribute, WebSocket connection. |

## Request Settings

All attributes take a `requestSettings` object parameter with the following fields:

| Field | Type | Default | Description |
|---|---|---|---|
| `baseUrl` | text | (required) | The base URL for the HTTP request. |
| `path` | text | `""` | Path appended to the base URL. |
| `urlParameters` | object | `{}` | Key-value pairs for HTTP query parameters. The values are texts, numbers and booleans. |
| `headers` | object | `{}` | Key-value pairs for HTTP request headers. Headers that frame or route the request, such as `Host`, `Content-Length` and `Transfer-Encoding`, are refused. |
| `body` | any | (none) | The request body. For a WebSocket it is a text, a number or a boolean and is sent as the first message. |
| `accept` | text | `"application/json"` | Accepted response media type. |
| `contentType` | text | `"application/json"` | Media type of the request body. |
| `maxResponseBytes` | number | `1048576` | Maximum response body, SSE event, or WebSocket message size in bytes. An oversized payload fails closed to an error value. |
| `secretsKey` | text | (none) | Selects a named credential set from the secrets of the PDP (see below). |
| `subscriptionSecretsKey` | text | (none) | Selects a named credential set from the secrets of the subscription (see below). |

The `secretsKey` and `subscriptionSecretsKey` fields are request metadata and are
stripped before the HTTP request is sent.

A request names the engine as its user agent with the header `User-Agent: SAPL/<version>`,
unless `headers` sets a `User-Agent` itself.

Polling cadence is not a request setting. Each call issues one request and emits one
value. The engine re-evaluates the attribute on its own schedule via the
`pollIntervalMs` attribute option (see Functions and Attributes), uniformly with every
streaming attribute.

## Secrets Configuration

HTTP credentials (API keys, bearer tokens, custom headers) are sourced from the
`secrets` section in `pdp.json` and/or from subscription secrets. They are never
embedded directly in policies.

Every credential is a **named** entry that declares both its headers and the
destinations it may be sent to. A policy selects an entry of the `secrets` section in
`pdp.json` with `secretsKey`, and an entry of the subscription secrets with
`subscriptionSecretsKey`. It can never supply the credential itself, and the entry can
never be sent to a URL outside its `allowedBaseUrls`. There is no unnamed default
credential, and secrets that the policy does not name are not used.

### Named Credentials

Each entry lives at `secrets.http.<name>` and has two fields:

| Field | Description |
|---|---|
| `headers` | The credential headers to attach. |
| `allowedBaseUrls` | The destinations the entry may be sent to. Required. An entry that declares none permits nothing. |

For a request with `"secretsKey": "weather-api"`, the PDP resolves
`secrets.http.weather-api` from the `secrets` section in `pdp.json`, checks the request
URL, which is the `baseUrl` followed by the `path`, against that entry's
`allowedBaseUrls`, and attaches its `headers` only if the destination is permitted.
`secretsKey` never reads the subscription secrets.

An `allowedBaseUrls` prefix matches by scheme, host, and port, then by path prefix at
a segment boundary. It is a structural match, not a string prefix, so
`https://api.example.com` does not match `https://api.example.com.attacker.com`. The
scheme is part of the match, so plaintext transport is permitted only when the operator
lists an `http`/`ws` prefix explicitly. A request URL with a path segment `.` or `..`,
also in percent-encoding, matches nothing, because a server may resolve such a segment
to a path outside the prefix.

### Header Precedence

Header precedence (highest to lowest):
1. **pdpSecrets**: headers of the entry that `secretsKey` names
2. **Policy headers**: non-credential headers specified in the `requestSettings` object
3. **subscriptionSecrets**: headers of the entry that `subscriptionSecretsKey` names

When a secret and the policy use the same header name, the higher-priority source
overwrites the lower-priority value. A header that both named entries set is a
misconfiguration. The request is refused with an error and nothing is sent. Each entry
authorizes the destination through its own `allowedBaseUrls`, so a credential can only
reach a host its source bound it to.

### Multi-Service Secrets Example

```json
{
  "variables": { },
  "secrets": {
    "http": {
      "weather-api": {
        "allowedBaseUrls": [ "https://api.weather.example" ],
        "headers": { "X-API-Key": "abc123" }
      },
      "internal-api": {
        "allowedBaseUrls": [ "https://api.internal.corp" ],
        "headers": { "Authorization": "Bearer infra-token" }
      }
    }
  }
}
```

With this configuration:
* `{ "secretsKey": "weather-api", "baseUrl": "https://api.weather.example/v1" }` gets
  header `X-API-Key: abc123`.
* `{ "secretsKey": "internal-api", "baseUrl": "https://attacker.example.com" }` is
  rejected. The secret does not permit that host.
* `{ "secretsKey": "internal-api", "baseUrl": "http://api.internal.corp" }` is
  rejected. The allowlist pins `https`.

### Subscription Secrets

Subscription secrets follow the same named structure and can be supplied per
authorization subscription. A policy selects one of their entries with
`subscriptionSecretsKey`, which never reads the `secrets` section in `pdp.json`. A
request can name an entry of each source:

```json
{
  "baseUrl": "https://api.weather.example/v1",
  "secretsKey": "weather-api",
  "subscriptionSecretsKey": "caller-token"
}
```

Headers of the subscription secrets have the lowest priority and are overridden by
policy headers.

## Security

Credentials never travel in policy text, and a secret only travels to a destination the
operator bound it to. Both rules are enforced fail closed, so a violating request
returns an error instead of leaking the secret.

* A `requestSettings.headers` object that carries a credential header
  (`Authorization` or `Proxy-Authorization`) is rejected. Supply credentials through
  the `secrets` channels instead and select them with `secretsKey` or
  `subscriptionSecretsKey`. Both fields are non-sensitive metadata and are safe to use
  in policies.
* A named secret is attached only when the request URL, which is the `baseUrl` followed
  by the `path`, matches that secret's `allowedBaseUrls`. This is the URL the request is
  sent to. A secret with no matching entry, including one that declares none, is never
  sent. Because the match includes the scheme, cleartext transport is an
  explicit operator choice per destination, not a policy decision.

### Allowed Destinations

Without further configuration a policy can request every destination the PDP can
reach, also loopback and private addresses. The operator limits the destinations with
`allowedBaseUrls` in the variable `http` of `pdp.json`:

```json
{
  "variables": {
    "http": {
      "allowedBaseUrls": [ "https://api.example.com/v1", "wss://events.example.com" ]
    }
  }
}
```

If the list is set, every request and every WebSocket must go to a URL within one of
its prefixes. The scheme, the host and the port must be equal, and the path must be the
path of the prefix or continue it at a segment boundary. A URL with a segment `.` or
`..` is within no prefix. Any other request returns an error and nothing is sent. An
empty list allows no destination.

With this configuration:
* `{ "baseUrl": "https://api.example.com/v1/users" }` is requested.
* `{ "baseUrl": "http://127.0.0.1:8080/admin" }` is rejected.
* `{ "baseUrl": "https://api.example.com.evil.org" }` is rejected.

The list does not replace the `allowedBaseUrls` of a secret. A secret travels only to
a destination that the list and its own entry both permit.

## Media Type Handling

* `application/json`: Response body is parsed and mapped to a SAPL value.
* `text/event-stream`: The PIP subscribes to server-sent events (SSEs) instead
  of polling.
* Other types: Response body is returned as a text value.

## Timeouts

Connection timeout is 10 seconds, read timeout is 30 seconds. The read timeout bounds
the whole answer to a request including its body. For server-sent events it bounds the
time until the response headers arrive, and for a WebSocket the handshake. A stream of
server-sent events and an open WebSocket are not bounded in time. Unresponsive
endpoints result in an error value.


---

## put

```(TEXT resourceUrl).<put>``` is an attribute of the resource identified by the ```resourceUrl```.
Performs an HTTP PUT request with default settings.


---

## put

```(TEXT resourceUrl).<put(OBJECT requestSettings)>``` is an attribute of the resource identified by
the ```resourceUrl```.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP PUT
request.

Example:
```sapl
policy "http example"
permit
  "https://example.com/resources/123".<http.put({ "body": "\"test\"" })>.status == "OK";
```


---

## put

```<put(OBJECT requestSettings)>``` is an environment attribute stream and takes no left-hand arguments.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP PUT request.

Example:
```sapl
policy "http example"
permit
  var request = {
                    "baseUrl": "https://example.com",
                    "path": "/status",
                    "body": { "action": "turnOff", "resource": "heater" }
                };
  <http.put(request)>.status == "off";
```


---

## get

```(TEXT resourceUrl).<get(OBJECT requestSettings)>``` is an attribute of the resource identified by
the ```resourceUrl```.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP GET
request.

Example:
```sapl
policy "http example"
permit
  "https://example.com/resources/123".<http.get({ })>.status == "HEALTHY";
```


---

## get

```<get(OBJECT requestSettings)>``` is an environment attribute stream and takes no left-hand arguments.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP GET request.

Example:
```sapl
policy "http example"
permit
  var request = {
                    "baseUrl": "https://example.com",
                    "path": "/status"
                };
  <http.get(request)[{pollIntervalMs: 1000}]>.status == "OK";
```
The `[{pollIntervalMs: 1000}]` attribute option sets how often the engine
re-evaluates the attribute (re-issues the request). It is optional and
defaults to the engine-wide attribute poll interval.


---

## get

```(TEXT resourceUrl).<get>``` is an attribute of the resource identified by the ```resourceUrl```.
Performs an HTTP GET request with default settings.

Example:
```sapl
policy "http example"
permit
  "https://example.com/resources/123".<http.get>.status == "HEALTHY";
```


---

## delete

```<delete(OBJECT requestSettings)>``` is an environment attribute stream and takes no left-hand arguments.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP DELETE
request.

Example:
```sapl
policy "http example"
permit
  var request = {
                    "baseUrl": "https://example.com",
                    "path": "/status"
                };
  <http.delete(request)> != undefined;
```


---

## delete

```(TEXT resourceUrl).<delete>``` is an attribute of the resource identified by the ```resourceUrl```.
Performs an HTTP DELETE request with default settings.


---

## delete

```(TEXT resourceUrl).<delete(OBJECT requestSettings)>``` is an attribute of the resource identified by
the ```resourceUrl```.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP DELETE
request.

Example:
```sapl
policy "http example"
permit
  "https://example.com/resources/123".<http.delete({})> != undefined;
```


---

## patch

```(TEXT resourceUrl).<patch(OBJECT requestSettings)>``` is an attribute of the resource identified by
the ```resourceUrl```.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP PATCH
request.

Example:
```sapl
policy "http example"
permit
  "https://example.com/resources/123".<http.patch({ "body": "\"test\"" })>.status == "OK";
```


---

## patch

```(TEXT resourceUrl).<patch>``` is an attribute of the resource identified by the ```resourceUrl```.
Performs an HTTP PATCH request with default settings.


---

## patch

```<patch(OBJECT requestSettings)>``` is an environment attribute stream and takes no left-hand arguments.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP PATCH request.

Example:
```sapl
policy "http example"
permit
  var request = {
                    "baseUrl": "https://example.com",
                    "path": "/status",
                    "body": { "action": "turnOff", "resource": "heater" }
                };
  <http.patch(request)>.status == "off";
```


---

## post

```(TEXT resourceUrl).<post>``` is an attribute of the resource identified by the ```resourceUrl```.
Performs an HTTP POST request with default settings.


---

## post

```(TEXT resourceUrl).<post(OBJECT requestSettings)>``` is an attribute of the resource identified by
the ```resourceUrl```.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP POST
request.

Example:
```sapl
policy "http example"
permit
  "https://example.com/resources/123".<http.post({ "body": "\"test\"" })>.status == "OK";
```


---

## post

```<post(OBJECT requestSettings)>``` is an environment attribute stream and takes no left-hand arguments.
This attribute takes a ```requestSettings``` object as a parameter and performs the matching HTTP POST request.

Example:
```sapl
policy "http example"
permit
  var request = {
                    "baseUrl": "https://example.com",
                    "path": "/status",
                    "body": { "action": "turnOff", "resource": "heater" }
                };
  <http.post(request)>.status == "off";
```


---

## websocket

```<websocket(OBJECT requestSettings)>``` is an environment attribute stream and takes no left-hand arguments.
This attribute takes a ```requestSettings``` object as a parameter and connects to a Websocket and emits events
as sent by the server. Upon connection, the ```body``` of the settings is sent to the server.

Example:
```sapl
policy "http example"
permit
  var request = {
                    "baseUrl": "wss://example.com",
                    "path": "/status",
                    "body": "message"
                };
  <http.websocket(request)>.health == "GOOD";
```


---

## websocket

```(TEXT resourceUrl).<websocket>``` is an attribute of the resource identified by the ```resourceUrl```.
Connects to a WebSocket with default settings.


---

## websocket

```(TEXT resourceUrl).<websocket(OBJECT requestSettings)>``` is an attribute of the resource identified by
the ```resourceUrl```.
This attribute takes a ```requestSettings``` object as a parameter and connects to a Websocket and emits events
as sent by the server. Upon connection, the ```body``` of the settings is sent to the server.

Example:
```sapl
policy "http example"
permit
  var request = { "body": "message" };
  "wss://example.com/status".<http.websocket(request)>.health == "GOOD";
```


---


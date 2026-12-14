---
layout: default
title: traccar
parent: Attribute Finders
nav_order: 205
---
# traccar

This policy information point can fetch device positions and geofences from a traccar server.

 This policy information point fetches device positions, geofences, and server
 metadata from operator-defined [Traccar](https://www.traccar.org/) GPS tracking
 servers.

 By integrating with the geographical function library (`geo`), this allows for
 policies that enforce geographical access control and geofencing. The library
 provides both Traccar-native data (positions, geofences in Traccar schema) and
 GeoJSON-converted data for use with the `geo` function library operators.

 ## Available Attributes

 Environment attributes (no left-hand operand):

 | Attribute | Description |
 |---|---|
 | `<traccar.server>` | Traccar server metadata |
 | `<traccar.devices>` | List of all devices |
 | `<traccar.geofences>` | List of all geofences |

 Left-hand operand attributes (entity ID on the left):

 | Attribute | Description |
 |---|---|
 | `deviceId.<traccar.device>` | Single device metadata |
 | `deviceId.<traccar.traccarPosition>` | Most recent position (Traccar schema) |
 | `deviceId.<traccar.position>` | Most recent position (GeoJSON) |
 | `geofenceId.<traccar.traccarGeofence>` | Single geofence metadata (Traccar schema) |
 | `geofenceId.<traccar.geofenceGeometry>` | Single geofence geometry (any GeoJSON geometry) |

 The identifier of a device or geofence is a whole number greater than zero in decimal
 digits, as Traccar assigns it. For any other text the attribute returns an error without
 asking the server.

 Every attribute has two variations:
 * Without parameter: uses the operator's default server from `traccar`.
 * With `serverName` parameter: selects the named operator server from `traccar`.

 A policy selects a server only by name. It can never supply a `baseUrl` or any
 connection object. The destination host, transport policy, and credentials are
 bound by the operator per server.

 ## Server Configuration

 The Traccar server configuration is a JSON object provided via the `traccar`
 environment variable in `pdp.json`. It holds an operator-defined dictionary of
 named servers and never contains credentials.

 Named servers:
 ```json
 {
   "variables": {
     "traccar": {
       "defaultServerName": "prod",
       "servers": [
         { "name": "prod", "baseUrl": "https://traccar.example.com" },
         { "name": "lab",  "baseUrl": "http://localhost:8082", "allowInsecureTransport": true }
       ]
     }
   }
 }
 ```

 Per-server fields:
 * `name` (required): server identifier used for selection and secrets matching.
 * `baseUrl` (required): the base URL of that Traccar server.
 * `allowInsecureTransport` (optional, default `false`): when the `baseUrl` scheme is not
   `https`, the attribute returns an error unless this is `true` for that server.

 A single server, which is the implicit default server:
 ```json
 {
   "variables": {
     "traccar": { "baseUrl": "https://traccar.example.com" }
   }
 }
 ```

 Refresh cadence is not a configuration field. Like every streaming attribute, the
 engine re-evaluates this attribute on its own schedule via the `pollIntervalMs`
 attribute option (see Functions and Attributes).

 ## Secrets Configuration

 Credentials are sourced exclusively from the `secrets` section in `pdp.json`. They
 are never read from `traccar` or any policy-visible source.

 The server `name` is the join key. For a server named `prod`, the PDP looks up
 `secrets.traccar.prod`. A flat `secrets.traccar` (no per-server nesting) holds the
 credentials of the default server.

 Two authentication methods are supported per server:

 **API token authentication (recommended for Traccar 6.x):**
 The token is sent in an `Authorization: Bearer ...` header with every API request.
 ```json
 { "secrets": { "traccar": { "prod": { "token": "YOUR_API_TOKEN" } } } }
 ```

 **Basic authentication with email and password:**
 An `Authorization: Basic ...` header is added to every API request.
 ```json
 { "secrets": { "traccar": { "prod": { "username": "email@address.org", "password": "password" } } } }
 ```

 Per-server credential resolution:
 1. If `secrets.traccar.<name>.token` is present, use token authentication.
 2. Otherwise, if `secrets.traccar.<name>.username` is present, use basic authentication.
 3. If the server has no entry of its own and is the default server, fall back to flat `secrets.traccar`.
 4. If neither is present, the attribute returns an error.

 If both `token` and `username`/`password` are present, token authentication takes
 precedence.

 ## Attribute Invocation and Resolution

 **Without parameter** (uses the default server from `traccar`):
 ```sapl
 policy "check_server"
 permit
   <traccar.server>.version == "6.7";
 ```

 **With server name** (selects a named operator server):
 ```sapl
 policy "check_position"
 permit
   subject.device.<traccar.position("lab")[{pollIntervalMs: 250}]>;
 ```
 Resolution: looks up the `lab` server in `traccar.servers`, reads credentials
 from `secrets.traccar.lab`, makes the API call. The `[{pollIntervalMs: 250}]`
 attribute option sets how often the engine re-evaluates the attribute and is optional.

 ## Complete pdp.json Example

 ```json
 {
   "variables": {
     "traccar": {
       "defaultServerName": "prod",
       "servers": [
         { "name": "prod", "baseUrl": "https://traccar.example.com" }
       ]
     }
   },
   "secrets": {
     "traccar": { "prod": { "token": "YOUR_API_TOKEN" } }
   }
 }
 ```

 With this configuration:
 * `<traccar.devices>` fetches devices from `traccar.example.com` using the `prod` token.
 * `"42".<traccar.position>` fetches the position of device 42 from the same server.
 * `"42".<traccar.position("prod")>` selects the `prod` server explicitly.

 ## Geofencing Example

 ```sapl
 policy "geofence_check"
 permit
   var position = subject.device.<traccar.position>;
   var fence    = subject.geofence.<traccar.geofenceGeometry>;
   geo.covers(fence, position);
 ```

 `geo.covers` counts a position on the edge of the fence as inside.

 ## Valid and Outdated Positions

 Traccar reports the last known position of a device, whatever its age. In a position in
 the form of Traccar, `valid` is `false` if the device had no valid fix, and `outdated` is
 `true` if the device sent no new position and the coordinates are those of an earlier one.
 `fixTime` is the time of the fix, for a limit of the age. The GeoJSON of `<traccar.position>` does not have these
 fields. A policy that depends on where a device is now checks them:

 ```sapl
 policy "geofence_check_of_a_current_position"
 permit
   var position = subject.device.<traccar.traccarPosition>;
   position.valid;
   !position.outdated;
   var fence = subject.geofence.<traccar.geofenceGeometry>;
   geo.covers(fence, traccar.traccarPositionToGeoJSON(position));
 ```

 A geofence that is a circle in Traccar is a polygon whose corners are on the
 circle. A geofence that is a line stays a line. Positions near it are tested with
 `geo.isWithinGeodesicDistance` and `traccar.traccarGeofenceDistance`.


---

## position

```deviceEntityId.<traccar.position>``` is an attribute that converts the most recent position of a specific device
from the Traccar server into GeoJSON format. This method uses the environment variable `traccar`
to retrieve the server connection configuration.

**Parameters:**
- `deviceEntityId` *(Text)*: The identifier of the device in the Traccar system.

**Example:**

```
"12345".<traccar.position>
```

This may return a value like:
```json
{
    "type": "Point",
    "coordinates": [102.0, 0.5]
}
```


---

## position

```deviceEntityId.<traccar.position(serverName)>``` is an attribute that converts the most recent position of a
specific device from the Traccar server into GeoJSON format.
It selects the named operator server from the `traccar` environment variable.

**Parameters:**
- `deviceEntityId` *(Text)*: The identifier of the device in the Traccar system.
- `serverName` *(Text)*: The name of the operator-configured Traccar server.

**Example:**

```
"12345".<traccar.position("prod")>
```

This may return a value like:
```json
{
    "type": "Point",
    "coordinates": [102.0, 0.5]
}
```


---

## server

```<traccar.server>``` is an environment attribute that retrieves server metadata from the
[Traccar server endpoint](https://www.traccar.org/api-reference/#tag/Server/paths/~1server/get).
It uses the value of the environment variable `traccar` to connect to the server.

**Example:**

```
<traccar.server>
```

This may return a value like:

```json
{
  "id": 0,
  "registration": true,
  "readonly": true,
  "deviceReadonly": true,
  "limitCommands": true,
  "map": "string",
  "bingKey": "string",
  "mapUrl": "string",
  "poiLayer": "string",
  "latitude": 0,
  "longitude": 0,
  "zoom": 0,
  "version": "string",
  "forceSettings": true,
  "coordinateFormat": "string",
  "openIdEnabled": true,
  "openIdForce": true,
  "attributes": {}
}
```


---

## server

```<traccar.server(serverName)>``` is an environment attribute that retrieves server metadata from the
[Traccar server endpoint](https://www.traccar.org/api-reference/#tag/Server/paths/~1server/get).
It selects the named operator server from the `traccar` environment variable.

 **Parameters:**

- `serverName` *(Text)*: The name of the operator-configured Traccar server.

**Example:**

```
<traccar.server("prod")>
```

This attribute may return a value like:

```json
{
  "id": 0,
  "registration": true,
  "readonly": true,
  "deviceReadonly": true,
  "limitCommands": true,
  "map": "string",
  "bingKey": "string",
  "mapUrl": "string",
  "poiLayer": "string",
  "latitude": 0,
  "longitude": 0,
  "zoom": 0,
  "version": "string",
  "forceSettings": true,
  "coordinateFormat": "string",
  "openIdEnabled": true,
  "openIdForce": true,
  "attributes": {}
}
```


---

## traccarGeofence

```geofenceEntityId.<traccar.traccarGeofence>``` is an attribute that retrieves metadata for a specific geofence from
the Traccar server using the provided geofence identifier. This method uses the environment variable
`traccar` to retrieve the server connection configuration.

**Parameters:**
- `geofenceEntityId` *(Text)*: The identifier of the geofence in the Traccar system.

**Example:**

```
"12345".<traccar.traccarGeofence>
```

This may return a value like:
```json
{
    "id": 12345,
    "name": "Geofence A",
    "area": "Polygon",
    "attributes": {}
}
```


---

## traccarGeofence

```geofenceEntityId.<traccar.traccarGeofence(serverName)>``` is an attribute that retrieves metadata for a specific
geofence from the Traccar server using the provided geofence identifier.
It selects the named operator server from the `traccar` environment variable.

**Parameters:**
- `geofenceEntityId` *(Text)*: The identifier of the geofence in the Traccar system.
- `serverName` *(Text)*: The name of the operator-configured Traccar server.

**Example:**

```
"12345".<traccar.traccarGeofence("prod")>
```

This may return a value like:
```json
{
    "id": 12345,
    "name": "Geofence A",
    "area": "Polygon",
    "attributes": {}
}
```


---

## geofenceGeometry

```geofenceEntityId.<traccar.geofenceGeometry(serverName)>``` is an attribute that converts geofence metadata into
GeoJSON format for geometric representation. A circle becomes a polygon, a line stays a line, and any other area keeps its kind of geometry.
It selects the named operator server from the `traccar` environment variable.

**Parameters:**

- `geofenceEntityId` *(Text)*: The identifier of the geofence in the Traccar system.
- `serverName` *(Text)*: The name of the operator-configured Traccar server.

**Example:**

```
"12345".<traccar.geofenceGeometry("prod")>
```

This may return a value like:
```json
{
    "type": "Polygon",
    "coordinates": [
        [
            [102.0, 2.0],
            [103.0, 2.0],
            [103.0, 3.0],
            [102.0, 3.0],
            [102.0, 2.0]
        ]
    ]
}
```


---

## geofenceGeometry

```geofenceEntityId.<traccar.geofenceGeometry>``` is an attribute that converts geofence metadata into GeoJSON format
for geometric representation. A circle becomes a polygon, a line stays a line, and any other area keeps its kind of geometry. This method uses the environment variable `traccar` to retrieve the
server connection configuration.

**Parameters:**
- `geofenceEntityId` *(Text)*: The identifier of the geofence in the Traccar system.

**Example:**

```
"12345".<traccar.geofenceGeometry>
```

This may return a value like:
```json
{
    "type": "Polygon",
    "coordinates": [
        [
            [102.0, 2.0],
            [103.0, 2.0],
            [103.0, 3.0],
            [102.0, 3.0],
            [102.0, 2.0]
        ]
    ]
}
```


---

## traccarPosition

```deviceEntityId.<traccar.traccarPosition(serverName)>``` is an attribute that retrieves the most recent position of
a specific device from the Traccar server.
It selects the named operator server from the `traccar` environment variable.

**Parameters:**

- `deviceEntityId` *(Text)*: The identifier of the device in the Traccar system.
- `serverName` *(Text)*: The name of the operator-configured Traccar server.

**Example:**

```
"12345".<traccar.traccarPosition("prod")>
```

This may return a value like:
```json
{
    "id": 0,
    "protocol": "string",
    "deviceId": 12345,
    "serverTime": "2019-08-24T14:15:22Z",
    "deviceTime": "2019-08-24T14:15:22Z",
    "fixTime": "2019-08-24T14:15:22Z",
    "valid": true,
    "latitude": 0,
    "longitude": 0,
    "altitude": 0,
    "speed": 0,
    "course": 0,
    "address": "string",
    "attributes": {}
}
```


---

## traccarPosition

```deviceEntityId.<traccar.traccarPosition>``` is an attribute that retrieves the most recent position of a specific
device from the Traccar server. This method uses the environment variable `traccar` to retrieve the
server connection configuration.

**Parameters:**
- `deviceEntityId` *(Text)*: The identifier of the device in the Traccar system.

**Example:**

```
"12345".<traccar.traccarPosition>
```

This may return a value like:
```json
{
    "id": 0,
    "protocol": "string",
    "deviceId": 12345,
    "serverTime": "2019-08-24T14:15:22Z",
    "deviceTime": "2019-08-24T14:15:22Z",
    "fixTime": "2019-08-24T14:15:22Z",
    "valid": true,
    "latitude": 0,
    "longitude": 0,
    "altitude": 0,
    "speed": 0,
    "course": 0,
    "address": "string",
    "attributes": {}
}
```


---

## devices

```<traccar.devices>``` is an environment attribute that retrieves a list of devices from the
[Traccar server endpoint](https://www.traccar.org/api-reference/#tag/Devices/paths/~1devices/get).
It uses the value of the environment variable `traccar` to connect to the server.

 **Example:**

```
<traccar.devices>
```

This attribute may return a value like:
```json
[
  {
    "id": 0,
    "name": "string",
    "uniqueId": "string",
    "status": "string",
    "disabled": true,
    "lastUpdate": "2019-08-24T14:15:22Z",
    "positionId": 0,
    "groupId": 0,
    "phone": "string",
    "model": "string",
    "contact": "string",
    "category": "string",
    "attributes": {}
  }
]
```


---

## devices

```<traccar.devices(serverName)>``` is an environment attribute that retrieves a list of devices from the
[Traccar server endpoint](https://www.traccar.org/api-reference/#tag/Devices/paths/~1devices/get).
It selects the named operator server from the `traccar` environment variable.

**Parameters:**

 - `serverName` *(Text)*: The name of the operator-configured Traccar server.

**Example:**

```
<traccar.devices("prod")>
```

This attribute may return a value like:
```json
[
  {
    "id": 0,
    "name": "string",
    "uniqueId": "string",
    "status": "string",
    "disabled": true,
    "lastUpdate": "2019-08-24T14:15:22Z",
    "positionId": 0,
    "groupId": 0,
    "phone": "string",
    "model": "string",
    "contact": "string",
    "category": "string",
    "attributes": {}
  }
]
```


---

## geofences

```<traccar.geofences>``` is an environment attribute that retrieves a list of all geofences from the Traccar server.
It uses the value of the environment variable `traccar` to connect to the server.

**Example:**

```
<traccar.geofences>
```

This may return a value like:
```json
[
    {
        "id": 0,
        "name": "string",
        "description": "string",
        "area": "string",
        "attributes": {}
    }
]
```


---

## geofences

```<traccar.geofences(serverName)>``` is an environment attribute that retrieves a list of all geofences from
the Traccar server. It selects the named operator server from the `traccar` environment variable.

**Parameters:**

- `serverName` *(Text)*: The name of the operator-configured Traccar server.

**Example:**

```
<traccar.geofences("prod")>
```

This may return a value like:
```json
[
    {
        "id": 0,
        "name": "string",
        "description": "string",
        "area": "string",
        "attributes": {}
    }
]
```


---

## device

```deviceEntityId.<traccar.device>``` is an attribute that fetches detailed metadata for a specific device from
the Traccar server.
The device is identified using the `deviceEntityId` parameter, which is the identifier of the device in Traccar,
not the device's `uniqueId` in the database.
This method uses the environment variable `traccar` to retrieve the server connection configuration.

 **Parameters:**
 - `deviceEntityId` *(Text)*: The identifier of the device in the Traccar system.

**Example:**

```
"12345".<traccar.device>
```

This may return a value like:
```json
{
    "id": 0,
    "name": "string",
    "uniqueId": "string",
    "status": "string",
    "disabled": true,
    "lastUpdate": "2019-08-24T14:15:22Z",
    "positionId": 0,
    "groupId": 0,
    "phone": "string",
    "model": "string",
    "contact": "string",
    "category": "string",
    "attributes": {}
}
```


---

## device

```deviceEntityId.<traccar.device(serverName)>``` is an attribute that fetches detailed metadata for a specific device from
the Traccar server.
The device is identified using the `deviceEntityId` parameter, which is the identifier of the device in Traccar,
not the device's `uniqueId` in the database.
It selects the named operator server from the `traccar` environment variable.

 **Parameters:**
 - `deviceEntityId` *(Text)*: The identifier of the device in the Traccar system.
 - `serverName` *(Text)*: The name of the operator-configured Traccar server.

**Example:**

```
"12345".<traccar.device("prod")>
```

This may return a value like:
```json
{
    "id": 0,
    "name": "string",
    "uniqueId": "string",
    "status": "string",
    "disabled": true,
    "lastUpdate": "2019-08-24T14:15:22Z",
    "positionId": 0,
    "groupId": 0,
    "phone": "string",
    "model": "string",
    "contact": "string",
    "category": "string",
    "attributes": {}
}
```


---


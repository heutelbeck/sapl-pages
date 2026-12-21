---
layout: default
title: Command Line
parent: SAPL Node
nav_order: 709
---

# Command Line

SAPL Node PDP server and policy CLI.

## Commands

- [`sapl`](#sapl) -- SAPL Node PDP server and policy CLI.
  - [`sapl server`](#sapl-server) -- Start the PDP server (default when no subcommand is given).
  - [`sapl bundle`](#sapl-bundle) -- Manage policy bundles for deployment.
    - [`sapl bundle create`](#sapl-bundle-create) -- Create a policy bundle from a directory.
    - [`sapl bundle unpack`](#sapl-bundle-unpack) -- Unpack a policy bundle into a directory.
    - [`sapl bundle seal`](#sapl-bundle-seal) -- Seal a policy directory's secrets to a recipient.
    - [`sapl bundle unseal`](#sapl-bundle-unseal) -- Unseal a policy directory's secrets with the recipient key.
    - [`sapl bundle reseal`](#sapl-bundle-reseal) -- Reseal a policy directory's secrets from one recipient to another.
    - [`sapl bundle sign`](#sapl-bundle-sign) -- Sign a policy bundle with an Ed25519 private key.
    - [`sapl bundle verify`](#sapl-bundle-verify) -- Verify a signed policy bundle against an Ed25519 public key.
    - [`sapl bundle inspect`](#sapl-bundle-inspect) -- Show bundle contents and metadata.
    - [`sapl bundle keygen`](#sapl-bundle-keygen) -- Generate an Ed25519 keypair for bundle signing.
    - [`sapl bundle keygen-secrets`](#sapl-bundle-keygen-secrets) -- Generate an X25519 keypair for sealing bundle secrets.
  - [`sapl secrets`](#sapl-secrets) -- Seal the secrets of authorization subscriptions.
    - [`sapl secrets seal`](#sapl-secrets-seal) -- Seal the secrets of a subscription to the key of a PDP.
  - [`sapl check`](#sapl-check) -- Evaluate authorization and exit with a decision code.
  - [`sapl decide`](#sapl-decide) -- Stream authorization decisions as NDJSON.
  - [`sapl decide-once`](#sapl-decide-once) -- Evaluate a single authorization decision and print the result as JSON.
  - [`sapl generate`](#sapl-generate) -- Generate authentication credentials for PDP server clients.
    - [`sapl generate basic`](#sapl-generate-basic) -- Generate HTTP Basic Auth credentials with Argon2id-encoded password.
    - [`sapl generate apikey`](#sapl-generate-apikey) -- Generate a Bearer token API key with Argon2id-encoded hash.
  - [`sapl test`](#sapl-test) -- Run SAPL tests and generate coverage reports.
  - [`sapl benchmark`](#sapl-benchmark) -- Benchmark embedded PDP evaluation performance.
  - [`sapl loadtest`](#sapl-loadtest) -- Load test a running SAPL PDP server.
  - [`sapl attributes`](#sapl-attributes) -- Read, write, delete, list and count attribute values.
    - [`sapl attributes read`](#sapl-attributes-read)
    - [`sapl attributes write`](#sapl-attributes-write)
    - [`sapl attributes delete`](#sapl-attributes-delete)
    - [`sapl attributes list`](#sapl-attributes-list)
    - [`sapl attributes count`](#sapl-attributes-count)

## sapl server

Start the PDP server (default when no subcommand is given).

Launches the SAPL Policy Decision Point as an HTTP server. Clients
send authorization subscriptions via the HTTP API and receive
decisions as JSON responses or Server-Sent Event streams.

A high-performance RSocket endpoint with binary payloads is
enabled by default on port 7000 for lower-latency authorization.
Disable it explicitly with --io.sapl.node.rsocket.enabled=false when
only the HTTP transport is needed.

The server is configured via `application.yml`. Place it in a config/
subdirectory of the working directory, or specify a custom location
with --spring.config.location=file:/path/to/application.yml.

Any Spring Boot property can be overridden on the command line:
  --server.port=9090
  --io.sapl.node.rsocket.enabled=false
  --io.sapl.node.rsocket.port=7000

Shortcuts:
  `--no-auth`           accept unauthenticated requests
                      (alias for --io.sapl.node.allowNoAuth=true)
  `--no-pdp-api`        answer no authorization subscriptions: turns off
                      the SAPL HTTP API, the OpenID Authorization API
                      and RSocket
                      (alias for --io.sapl.node.pdpApi.enabled=false)
  `--no-attribute-api`  turn off the Attribute API at /api/attributes
                      (alias for --io.sapl.node.attributeApi.enabled=false)

Both APIs are on by default. The configuration of the PDPs is loaded
in any case, so a node with only the Attribute API is administered
with the same bundles and extensions as one that decides.

Key configuration areas: policy source type (DIRECTORY, BUNDLES),
authentication (no-auth, basic, API key, OAuth2), TLS, RSocket,
and observability (health endpoints, Prometheus metrics).


**Synopsis**

```
sapl server [-hV]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Clean shutdown |
| 1 | Startup or runtime error |

**Examples**

```shell
# Start with default settings
sapl server

# Local development without authentication
sapl server --no-auth

# Only administer attribute values, decide nothing
sapl server --no-pdp-api

# Start on a custom port
sapl server --server.port=9090

# Use a custom configuration file
sapl server --spring.config.location=file:/etc/sapl/application.yml
```

See Also: [sapl generate basic](#sapl-generate-basic), [sapl generate apikey](#sapl-generate-apikey)

## sapl bundle

Manage policy bundles for deployment.

Bundles package SAPL policies, PDP configuration, secrets, and
extension data into a single `.saplbundle` file. They can be
cryptographically signed with Ed25519 keys for integrity
verification at load time, and their secrets can be sealed to an
X25519 recipient so no cleartext credentials travel with the
bundle.

A secrets file carries its sealing state in its name: secrets.json
and ext-<name>-secrets.json are cleartext, secrets.sealed.json and
ext-<name>-secrets.sealed.json are sealed. A bundle or directory
never mixes both states.

The commands compose into a full maintenance loop:
keygen / keygen-secrets, then seal, create, verify, inspect, and
for editing an existing bundle: unpack, unseal, edit, seal,
create, sign.

Key option convention: `-k` always takes an Ed25519 signing or
verification key (PEM). Sealing keys are X25519 JWKs and always
use `--seal-to` (public key) or `--unseal-with` (private key).


**Synopsis**

```
sapl bundle [-hV] [COMMAND]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

### sapl bundle create

Create a policy bundle from a directory.

Packages all `.sapl` policy files and `pdp.json` from the input
directory into a `.saplbundle` file. Policies are validated for
correct SAPL syntax during creation. Extension data
(ext-<name>.json), extension secrets and PDP secrets are packaged too.
Required extension names are declared in `pdp.json`.

Secrets are handled by file name. A plaintext folder
(secrets.json, ext-<name>-secrets.json) requires `--seal-to`: the
files are sealed to the given X25519 recipient public key and
written as secrets.sealed.json and
ext-<name>-secrets.sealed.json. A pre-sealed folder (only
*.sealed.json secrets, for example from 'sapl bundle seal' or a
verbatim unpack) is bundled as-is and needs no key, and
`--seal-to` is rejected. A folder that mixes plaintext and sealed
secrets is rejected. Plaintext secrets are never written into a
bundle. Generate the recipient keypair with
'sapl bundle keygen-secrets'.

Every bundle carries a .sapl-manifest.json recording the
configurationId of the publication. Set it explicitly with
`--configuration-id`, or a content-derived id of the form
bundle@<hash16> is recorded. The resulting configuration id is
printed on success for CI or agent capture.

Optionally signs the bundle when a private key is provided.
This is equivalent to creating then running 'sapl bundle sign'.


**Synopsis**

```
sapl bundle create [-hV] [--force]
                          [--configuration-id=<configurationId>] -i=<inputDir>
                          [-k=<keyFile>] [--key-id=<keyId>] -o=<outputFile>
                          [--seal-to=<sealToFile>]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --input <inputDir>` | Input directory containing policies |  |
| `--configuration-id <configurationId>` | Configuration id recorded in the bundle manifest (defaults to a content-derived id) |  |
| `-k, --key <keyFile>` | Ed25519 private key file (PEM format) for signing |  |
| `--key-id <keyId>` | Key identifier for rotation support | `default` |
| `-o, --output <outputFile>` | Output bundle file path |  |
| `--seal-to <sealToFile>` | X25519 recipient public key (JWK file) that plaintext secrets are sealed to |  |
| `--force` | Overwrite an existing output file |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Bundle created successfully |
| 1 | Error (invalid input, no policies found, mixed or unsealed secrets, or I/O error) |
| 2 | Invalid command line |

**Examples**

```shell
# Create an unsigned bundle
sapl bundle create -i ./policies -o policies.saplbundle

# Create and sign in one step
sapl bundle create -i ./policies -o policies.saplbundle -k signing.pem --key-id prod-2026

# Create a bundle, sealing plaintext secrets to a recipient
sapl bundle create -i ./policies -o policies.saplbundle --seal-to recipient.pub.jwk

# Create from a pre-sealed folder (no key needed)
sapl bundle create -i ./sealed-policies -o policies.saplbundle
```

See Also: [sapl bundle sign](#sapl-bundle-sign), [sapl bundle seal](#sapl-bundle-seal), [sapl bundle unpack](#sapl-bundle-unpack), [sapl bundle keygen secrets](#sapl-bundle-keygen-secrets)

### sapl bundle unpack

Unpack a policy bundle into a directory.

Extracts every file from a `.saplbundle` into the output directory:
`pdp.json`, `.sapl` policies, secrets files and extension files.
The manifest is not written, so the
directory can be edited and repackaged with 'sapl bundle create'.
The manifest's configuration id is printed. The unpacked sources
carry none.

With `-k` the signature is verified before unpacking and a mismatch
aborts. With `--unseal-with`, secrets.sealed.json and every
ext-<name>-secrets.sealed.json are unsealed with the X25519
recipient private key and written under their plaintext names
(secrets.json, ext-<name>-secrets.json), producing a valid
plaintext directory. Without it, sealed files are written
verbatim, which allows repackaging without the key.


**Synopsis**

```
sapl bundle unpack [-hV] [--force] -b=<bundleFile> [-k=<keyFile>]
                          -o=<outputDir> [--unseal-with=<unsealKeyFile>]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-b, --bundle <bundleFile>` | Bundle file to unpack |  |
| `-o, --output <outputDir>` | Output directory |  |
| `-k, --key <keyFile>` | Ed25519 public key (PEM) to verify the signature before unpacking |  |
| `--unseal-with <unsealKeyFile>` | X25519 recipient private key (JWK) to unseal secrets to cleartext |  |
| `--force` | Overwrite existing files in the output directory |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Bundle unpacked successfully |
| 1 | Error (bundle or key not found, verification failed, or I/O error) |
| 2 | Invalid command line |

**Examples**

```shell
# Unpack verbatim (sealed secrets stay sealed)
sapl bundle unpack -b policies.saplbundle -o ./policies

# Verify then unpack
sapl bundle unpack -b policies.saplbundle -o ./policies -k signing.pub

# Unpack and unseal secrets to cleartext
sapl bundle unpack -b policies.saplbundle -o ./policies --unseal-with recipient.jwk
```

See Also: [sapl bundle create](#sapl-bundle-create), [sapl bundle seal](#sapl-bundle-seal), [sapl bundle unseal](#sapl-bundle-unseal), [sapl bundle verify](#sapl-bundle-verify)

### sapl bundle seal

Seal a policy directory's secrets to a recipient.

Seals every plaintext secrets file in the directory to the given
X25519 recipient public key: secrets.json becomes
secrets.sealed.json and each ext-<name>-secrets.json becomes
ext-<name>-secrets.sealed.json. The plaintext files are deleted, so
the directory holds no cleartext secrets afterwards.


**Synopsis**

```
sapl bundle seal [-hV] -i=<inputDir> --seal-to=<recipientFile>
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --input <inputDir>` | Directory whose secrets are sealed |  |
| `--seal-to <recipientFile>` | X25519 recipient public key (JWK file) |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Secrets sealed (or none found) |
| 1 | Error (directory or key not found, sealed target exists, or I/O error) |
| 2 | Invalid command line |

**Examples**

```shell
sapl bundle seal -i ./policies --seal-to recipient.pub.jwk
```

See Also: [sapl bundle unseal](#sapl-bundle-unseal), [sapl bundle reseal](#sapl-bundle-reseal), [sapl bundle keygen secrets](#sapl-bundle-keygen-secrets)

### sapl bundle unseal

Unseal a policy directory's secrets with the recipient key.

Unseals every sealed secrets file in the directory with the given
X25519 recipient private key: secrets.sealed.json becomes
secrets.json and each ext-<name>-secrets.sealed.json becomes
ext-<name>-secrets.json. The sealed files are deleted. The
resulting plaintext directory can be edited and resealed with
'sapl bundle seal'.


**Synopsis**

```
sapl bundle unseal [-hV] -i=<inputDir> --unseal-with=<recipientFile>
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --input <inputDir>` | Directory whose secrets are unsealed |  |
| `--unseal-with <recipientFile>` | X25519 recipient private key (JWK file) |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Secrets unsealed (or none found) |
| 1 | Error (directory or key not found, plaintext target exists, or I/O error) |
| 2 | Invalid command line |

**Examples**

```shell
sapl bundle unseal -i ./policies --unseal-with recipient.jwk
```

See Also: [sapl bundle seal](#sapl-bundle-seal), [sapl bundle reseal](#sapl-bundle-reseal), [sapl bundle keygen secrets](#sapl-bundle-keygen-secrets)

### sapl bundle reseal

Reseal a policy directory's secrets from one recipient to another.

Rekeys every sealed secrets file in the directory from a source
X25519 recipient private key to a target X25519 recipient public
key, in place and under the same names: secrets.sealed.json stays
secrets.sealed.json and each ext-<name>-secrets.sealed.json keeps
its name, while their sealed leaves are decrypted with the source
key and re-encrypted to the target key. The plaintext exists only
transiently in memory. No cleartext is ever written.

A single source key rekeys a uniformly sealed folder: every sealed
leaf must have been sealed to the source key's id. A folder whose
leaves are sealed under mixed key ids is out of scope for this
command and fails closed. Plaintext secrets are rejected. Seal the
folder first. A folder mixing sealed and plaintext secrets is
rejected. A sealed secrets file that actually holds cleartext leaves
is rejected rather than passed through as a false success.

Because the sealed files are rewritten where they already exist,
`--force` is required to confirm overwriting them.


**Synopsis**

```
sapl bundle reseal [-hV] [--force] -i=<inputDir> --seal-to=<sealToFile>
                          --unseal-with=<unsealWithFile>
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --input <inputDir>` | Directory whose sealed secrets are resealed |  |
| `--unseal-with <unsealWithFile>` | X25519 source recipient private key (JWK file) the secrets are currently sealed to |  |
| `--seal-to <sealToFile>` | X25519 target recipient public key (JWK file) to reseal the secrets to |  |
| `--force` | Overwrite the existing sealed secrets files in place |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Secrets resealed (or none found) |
| 1 | Error (directory or key not found, sealed files present without --force, plaintext or mixed secrets, wrong source key, or I/O error) |
| 2 | Invalid command line |

**Examples**

```shell
sapl bundle reseal -i ./policies --unseal-with old.jwk --seal-to new.pub.jwk --force
```

See Also: [sapl bundle seal](#sapl-bundle-seal), [sapl bundle unseal](#sapl-bundle-unseal), [sapl bundle keygen secrets](#sapl-bundle-keygen-secrets)

### sapl bundle sign

Sign a policy bundle with an Ed25519 private key.

Creates a manifest containing SHA-256 hashes of all files in
the bundle and signs it with the provided Ed25519 private key.
All files are preserved: `pdp.json`, policies, sealed secrets,
extension files. The signature
enables the PDP server to verify bundle integrity and
authenticity at load time.

A bundle containing plaintext secrets is refused. Unpack it,
seal the directory, and re-create it before signing.

When the input bundle carries a manifest, its configurationId,
attribution, and audience are carried over into the signed
bundle. The creation timestamp and engine version are re-minted
because re-signing is a build event.

By default, the input bundle is overwritten with the signed
version. Use `-o` to write to a different file.


**Synopsis**

```
sapl bundle sign [-hV] -b=<bundleFile> -k=<keyFile> [--key-id=<keyId>]
                        [-o=<outputFile>]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-b, --bundle <bundleFile>` | Bundle file to sign |  |
| `-k, --key <keyFile>` | Ed25519 private key file (PEM format) |  |
| `--key-id <keyId>` | Key identifier for rotation support | `default` |
| `-o, --output <outputFile>` | Output file (default: overwrites input) |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Bundle signed successfully |
| 1 | Error (bundle or key not found, plaintext secrets, or signing failed) |
| 2 | Invalid command line |

**Examples**

```shell
# Sign a bundle (overwrites the original)
sapl bundle sign -b policies.saplbundle -k signing.pem

# Sign and write to a new file
sapl bundle sign -b policies.saplbundle -k signing.pem -o signed.saplbundle --key-id prod-2026
```

See Also: [sapl bundle keygen](#sapl-bundle-keygen), [sapl bundle verify](#sapl-bundle-verify), [sapl bundle seal](#sapl-bundle-seal)

### sapl bundle verify

Verify a signed policy bundle against an Ed25519 public key.

Validates the bundle's Ed25519 signature and checks SHA-256
hashes of all files against the manifest. Reports the key ID,
creation timestamp, and number of verified files on success.


**Synopsis**

```
sapl bundle verify [-hV] -b=<bundleFile> -k=<keyFile>
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-b, --bundle <bundleFile>` | Bundle file to verify |  |
| `-k, --key <keyFile>` | Ed25519 public key file (PEM format) |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Verification successful |
| 1 | Verification failed, bundle not signed, or error |
| 2 | Invalid command line |

**Examples**

```shell
# Verify a signed bundle
sapl bundle verify -b policies.saplbundle -k signing.pub
```

See Also: [sapl bundle sign](#sapl-bundle-sign), [sapl bundle inspect](#sapl-bundle-inspect)

### sapl bundle inspect

Show bundle contents and metadata.

Displays the signature status, the manifest metadata
(configuration id and attribution), PDP configuration
(pdp.json), all policies with their sizes, the secrets files
with their sealing state, and the extensions with their
payloads and required markers. Secret values are never
printed, only file names and sizes. Useful for auditing
bundles before deployment.

The Integrity line is always explicit. With `-k` the signature
and all file hashes are checked and reported as VERIFIED or
FAILED, and a failure also sets the exit code. Without `-k` the
line reads NOT CHECKED, so an unverified bundle can never be
mistaken for a verified one.


**Synopsis**

```
sapl bundle inspect [-hV] -b=<bundleFile> [-k=<keyFile>]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-b, --bundle <bundleFile>` | Bundle file to inspect |  |
| `-k, --key <keyFile>` | Ed25519 public key (PEM) to verify the signature and file hashes |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Inspection completed (and integrity verified, when -k was given) |
| 1 | Error reading bundle, or integrity check failed |
| 2 | Invalid command line |

**Examples**

```shell
# Show bundle contents and signature status
sapl bundle inspect -b policies.saplbundle

# Inspect and verify integrity in one step
sapl bundle inspect -b policies.saplbundle -k signing.pub
```

See Also: [sapl bundle verify](#sapl-bundle-verify)

### sapl bundle keygen

Generate an Ed25519 keypair for bundle signing.

Creates a PKCS#8 PEM-encoded private key (<prefix>.pem) and
an X.509 PEM-encoded public key (<prefix>.pub). The private
key is used with 'sapl bundle sign' or 'sapl bundle create
-k'. The public key is configured on the PDP server to verify
bundle signatures.


**Synopsis**

```
sapl bundle keygen [-hV] [--force] -o=<outputPrefix>
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-o, --output <outputPrefix>` | Output file prefix (creates <prefix>.pem and <prefix>.pub) |  |
| `--force` | Overwrite existing files |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Keypair generated |
| 1 | Error (file exists without --force, or generation failed) |
| 2 | Invalid command line |

**Examples**

```shell
# Generate a new signing keypair
sapl bundle keygen -o signing-key

# Overwrite existing key files
sapl bundle keygen -o signing-key --force
```

See Also: [sapl bundle sign](#sapl-bundle-sign), [sapl bundle create](#sapl-bundle-create)

### sapl bundle keygen-secrets

Generate an X25519 keypair for sealing bundle secrets.

Generates an X25519 recipient keypair as JWK files: <prefix>.jwk
(private) and <prefix>.pub.jwk (public). Seal secrets to the
public key with 'sapl bundle seal `--seal-to` <prefix>.pub.jwk' or
'sapl bundle create `--seal-to` <prefix>.pub.jwk'. The PDP unseals
them with the matching private key. Keep the private key secret
and distribute it only to the recipient (or cluster).


**Synopsis**

```
sapl bundle keygen-secrets [-hV] [--force] -o=<outputPrefix>
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-o, --output <outputPrefix>` | Output file prefix (creates <prefix>.jwk and <prefix>.pub.jwk) |  |
| `--force` | Overwrite existing files |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Keypair generated |
| 1 | Error (file exists without --force, or generation failed) |
| 2 | Invalid command line |

**Examples**

```shell
sapl bundle keygen-secrets -o recipient
sapl bundle create -i ./policies -o policies.saplbundle --seal-to recipient.pub.jwk
```

## sapl secrets

Seal the secrets of authorization subscriptions.

The secrets of an authorization subscription are credentials that
policy information points use on behalf of the client. Sealed to the
X25519 key of the PDP, only the PDP can read them. Their names and
nesting stay readable, every value becomes an ENC[...] token.

Sealing protects the secrets from being read, also on the way to the
PDP. It does not protect the decisions from being forged: that needs
TLS up to the PDP.


**Synopsis**

```
sapl secrets [-hV] [COMMAND]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

### sapl secrets seal

Seal the secrets of a subscription to the key of a PDP.

Reads the secrets of an authorization subscription as a JSON
object from standard input and prints them sealed to the given
X25519 public key of the PDP, as one line of JSON. The result is
the value of the secrets of a subscription, for example in the
body of a request with curl.

The key is the public key that also seals the secrets of bundles
for this PDP (sapl bundle keygen-secrets).


**Synopsis**

```
sapl secrets seal [-hV] --seal-to=<recipientFile>
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `--seal-to <recipientFile>` | X25519 public key of the PDP (JWK file) |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Secrets sealed |
| 1 | Error (key not found or unusable, secrets no JSON object) |
| 2 | Invalid command line |

**Examples**

```shell
sapl secrets seal --seal-to pdp.pub.jwk < secrets.json
```

See Also: [sapl bundle keygen secrets](#sapl-bundle-keygen-secrets), [sapl bundle seal](#sapl-bundle-seal)

## sapl check

Evaluate authorization and exit with a decision code.

Evaluates a single authorization subscription against policies and
exits with a code that encodes the decision. No output is written
to stdout, making this command ideal for shell scripts and CI/CD
pipelines.

By default, policies are loaded from ~/.sapl/. Use
`--dir` for a different directory, `--bundle` for a bundle file, or
`--remote` to query a running PDP server.


**Synopsis**

```
sapl check [-hV] [--json-report] [--text-report] [--trace]
                  [--secrets-key=<secretsKey>] [--remote [--url=<url>]
                  [--host=<rsocketHost>] [--port=<rsocketPort>] [--[no-]
                  rsocket-tls] [--seal-to=<sealTo>]
                  [--use-plaintext-subscription-secrets] [--insecure] [--json |
                  --rsocket | --protobuf | --binary] [--basic-auth=<basicAuth>
                  | --token=<token>]] [--dir=<dir> | --bundle=<bundle>]
                  [--public-key=<publicKey> | --no-verify] [-f=<file> |
                  [-s=<subject> -a=<action> -r=<resource> [-e=<environment>]
                  [--secrets=<secrets>]]]
```

**Options**


*Remote Connection:*

| Option | Description | Default |
|--------|-------------|---------|
| `--remote` | Connect to a remote PDP server instead of evaluating locally |  |
| `--url <url>` | Remote PDP URL for HTTP (default: https://localhost:8443, env: SAPL_URL). Not with `--rsocket`, `--protobuf` or `--binary` |  |
| `--host <rsocketHost>` | RSocket host (default: localhost). Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--port <rsocketPort>` | RSocket port (default: 7000). Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--rsocket-tls` | Use TLS for the RSocket transport (default: on). `--no-rsocket-tls` turns it off and needs --insecure. Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--seal-to <sealTo>` | X25519 public key of the remote PDP (JWK file). Seals the secrets of the subscription before they are sent |  |
| `--use-plaintext-subscription-secrets` | Send subscription secrets unchanged. Cannot be combined with --seal-to. Without either option, the client refuses subscriptions with secrets. |  |
| `--insecure` | Accept a connection without TLS and skip TLS certificate verification. Development only |  |
| `--json` | Use HTTP with JSON payloads (the default) |  |
| `--rsocket` | Use RSocket instead of HTTP, with SAPL binary payloads and a fallback to protobuf for a server that does not speak the binary format |  |
| `--protobuf` | Use RSocket with protobuf payloads only |  |
| `--binary` | Use RSocket with SAPL binary payloads only, without the fallback to protobuf |  |
| `--basic-auth <basicAuth>` | HTTP Basic credentials as user:password (env: SAPL_BASIC_AUTH) |  |
| `--token <token>` | Bearer token for API key or JWT (env: SAPL_BEARER_TOKEN) |  |

*Policy Source:*

| Option | Description | Default |
|--------|-------------|---------|
| `--dir <dir>` | Directory containing `.sapl` policy files and `pdp.json` |  |
| `--bundle <bundle>` | Policy bundle file (.saplbundle) |  |

*Bundle Verification:*

| Option | Description | Default |
|--------|-------------|---------|
| `--public-key <publicKey>` | Ed25519 public key file (PEM) for bundle signature verification |  |
| `--no-verify` | Skip bundle signature verification (development only) |  |

*Subscription Input:*

| Option | Description | Default |
|--------|-------------|---------|
| `-f, --file <file>` | Read authorization subscription from a JSON file. Use - for stdin. |  |
| `-s, --subject <subject>` | Subject as a JSON value (string, number, object, or array) |  |
| `-a, --action <action>` | Action as a JSON value (string, number, object, or array) |  |
| `-r, --resource <resource>` | Resource as a JSON value (string, number, object, or array) |  |
| `-e, --environment <environment>` | Environment as a JSON value (optional context for policy evaluation) |  |
| `--secrets <secrets>` | Secrets as a JSON object, in clear text or sealed with sapl secrets seal. Only PIPs receive them, policies cannot read them. |  |
| `--secrets-key <secretsKey>` | X25519 private key of the PDP (JWK file) that unseals the sealed secrets of the policies and of the subscription |  |
| `--trace` | Print the full policy evaluation trace to stderr |  |
| `--json-report` | Print a machine-readable JSON evaluation report to stderr |  |
| `--text-report` | Print a human-readable text evaluation report to stderr |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | PERMIT without obligations or resource transformation |
| 1 | Error during evaluation |
| 2 | Invalid command line |
| 3 | DENY |
| 4 | NOT_APPLICABLE (no matching policy) |
| 5 | INDETERMINATE, or PERMIT with obligations/resource transformation |
| 6 | SUSPEND |

**Examples**

```shell
# Check using local policies
sapl check --dir ./policies -s '"alice"' -a '"read"' -r '"doc"'

# Use as a CI/CD gate (exit 0 means PERMIT)
if sapl check --bundle policies.saplbundle -s '"ci"' -a '"deploy"' -r '"prod"'; then echo "Permitted"; fi

# Read subscription from stdin
echo '{"subject":"alice","action":"read","resource":"doc"}' | sapl check -f -

# Query a remote PDP server
sapl check --remote --url https://pdp.example.com --token $SAPL_BEARER_TOKEN -s '"alice"' -a '"read"' -r '"doc"'
```

See Also: [sapl decide once](#sapl-decide-once), [sapl decide](#sapl-decide)

## sapl decide

Stream authorization decisions as NDJSON.

Subscribes to the policy decision point and prints each decision as
a JSON line to stdout (Newline Delimited JSON). When policies change,
attributes update, or the subscription context evolves, a new
decision line is emitted automatically. Each decision is one compact
line; `--pretty` indents them for reading but breaks the NDJSON format.

Runs until interrupted (Ctrl+C) or the decision stream completes.

By default, policies are loaded from ~/.sapl/. Use
`--dir` for a different directory, `--bundle` for a bundle file, or
`--remote` to query a running PDP server.


**Synopsis**

```
sapl decide [-hV] [--json-report] [--pretty] [--text-report] [--trace]
                   [--secrets-key=<secretsKey>] [--remote [--url=<url>]
                   [--host=<rsocketHost>] [--port=<rsocketPort>] [--[no-]
                   rsocket-tls] [--seal-to=<sealTo>]
                   [--use-plaintext-subscription-secrets] [--insecure] [--json
                   | --rsocket | --protobuf | --binary]
                   [--basic-auth=<basicAuth> | --token=<token>]] [--dir=<dir> |
                   --bundle=<bundle>] [--public-key=<publicKey> | --no-verify]
                   [-f=<file> | [-s=<subject> -a=<action> -r=<resource>
                   [-e=<environment>] [--secrets=<secrets>]]]
```

**Options**


*Remote Connection:*

| Option | Description | Default |
|--------|-------------|---------|
| `--remote` | Connect to a remote PDP server instead of evaluating locally |  |
| `--url <url>` | Remote PDP URL for HTTP (default: https://localhost:8443, env: SAPL_URL). Not with `--rsocket`, `--protobuf` or `--binary` |  |
| `--host <rsocketHost>` | RSocket host (default: localhost). Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--port <rsocketPort>` | RSocket port (default: 7000). Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--rsocket-tls` | Use TLS for the RSocket transport (default: on). `--no-rsocket-tls` turns it off and needs --insecure. Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--seal-to <sealTo>` | X25519 public key of the remote PDP (JWK file). Seals the secrets of the subscription before they are sent |  |
| `--use-plaintext-subscription-secrets` | Send subscription secrets unchanged. Cannot be combined with --seal-to. Without either option, the client refuses subscriptions with secrets. |  |
| `--insecure` | Accept a connection without TLS and skip TLS certificate verification. Development only |  |
| `--json` | Use HTTP with JSON payloads (the default) |  |
| `--rsocket` | Use RSocket instead of HTTP, with SAPL binary payloads and a fallback to protobuf for a server that does not speak the binary format |  |
| `--protobuf` | Use RSocket with protobuf payloads only |  |
| `--binary` | Use RSocket with SAPL binary payloads only, without the fallback to protobuf |  |
| `--basic-auth <basicAuth>` | HTTP Basic credentials as user:password (env: SAPL_BASIC_AUTH) |  |
| `--token <token>` | Bearer token for API key or JWT (env: SAPL_BEARER_TOKEN) |  |

*Policy Source:*

| Option | Description | Default |
|--------|-------------|---------|
| `--dir <dir>` | Directory containing `.sapl` policy files and `pdp.json` |  |
| `--bundle <bundle>` | Policy bundle file (.saplbundle) |  |

*Bundle Verification:*

| Option | Description | Default |
|--------|-------------|---------|
| `--public-key <publicKey>` | Ed25519 public key file (PEM) for bundle signature verification |  |
| `--no-verify` | Skip bundle signature verification (development only) |  |

*Subscription Input:*

| Option | Description | Default |
|--------|-------------|---------|
| `-f, --file <file>` | Read authorization subscription from a JSON file. Use - for stdin. |  |
| `-s, --subject <subject>` | Subject as a JSON value (string, number, object, or array) |  |
| `-a, --action <action>` | Action as a JSON value (string, number, object, or array) |  |
| `-r, --resource <resource>` | Resource as a JSON value (string, number, object, or array) |  |
| `-e, --environment <environment>` | Environment as a JSON value (optional context for policy evaluation) |  |
| `--secrets <secrets>` | Secrets as a JSON object, in clear text or sealed with sapl secrets seal. Only PIPs receive them, policies cannot read them. |  |
| `--secrets-key <secretsKey>` | X25519 private key of the PDP (JWK file) that unseals the sealed secrets of the policies and of the subscription |  |
| `--trace` | Print the full policy evaluation trace to stderr |  |
| `--json-report` | Print a machine-readable JSON evaluation report to stderr |  |
| `--text-report` | Print a human-readable text evaluation report to stderr |  |
| `--pretty` | Indent each decision for readability. This breaks the NDJSON one-decision-per-line format. |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Clean shutdown (stream completed or interrupted) |
| 1 | Error during evaluation |
| 2 | Invalid command line |

**Examples**

```shell
# Stream decisions using local policies (Ctrl+C to stop)
sapl decide --dir ./policies -s '"alice"' -a '"read"' -r '"doc"'

# Stream from a remote PDP server
sapl decide --remote --url https://pdp.example.com --token $SAPL_BEARER_TOKEN -s '"alice"' -a '"read"' -r '"doc"'

# Read subscription from a JSON file
sapl decide -f request.json --bundle policies.saplbundle
```

See Also: [sapl decide once](#sapl-decide-once), [sapl check](#sapl-check)

## sapl decide-once

Evaluate a single authorization decision and print the result as JSON.

Evaluates the authorization subscription against policies once and
prints the full decision to stdout as a JSON object containing the
decision (PERMIT, DENY, SUSPEND, NOT_APPLICABLE, INDETERMINATE), any
obligations, advice, and resource transformations. The JSON is compact
by default; pass `--pretty` for an indented, human-readable form.

By default, policies are loaded from ~/.sapl/. Use
`--dir` for a different directory, `--bundle` for a bundle file, or
`--remote` to query a running PDP server.


**Synopsis**

```
sapl decide-once [-hV] [--json-report] [--pretty] [--text-report]
                        [--trace] [--secrets-key=<secretsKey>] [--remote
                        [--url=<url>] [--host=<rsocketHost>]
                        [--port=<rsocketPort>] [--[no-]rsocket-tls]
                        [--seal-to=<sealTo>]
                        [--use-plaintext-subscription-secrets] [--insecure]
                        [--json | --rsocket | --protobuf | --binary]
                        [--basic-auth=<basicAuth> | --token=<token>]]
                        [--dir=<dir> | --bundle=<bundle>]
                        [--public-key=<publicKey> | --no-verify] [-f=<file> |
                        [-s=<subject> -a=<action> -r=<resource>
                        [-e=<environment>] [--secrets=<secrets>]]]
```

**Options**


*Remote Connection:*

| Option | Description | Default |
|--------|-------------|---------|
| `--remote` | Connect to a remote PDP server instead of evaluating locally |  |
| `--url <url>` | Remote PDP URL for HTTP (default: https://localhost:8443, env: SAPL_URL). Not with `--rsocket`, `--protobuf` or `--binary` |  |
| `--host <rsocketHost>` | RSocket host (default: localhost). Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--port <rsocketPort>` | RSocket port (default: 7000). Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--rsocket-tls` | Use TLS for the RSocket transport (default: on). `--no-rsocket-tls` turns it off and needs --insecure. Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--seal-to <sealTo>` | X25519 public key of the remote PDP (JWK file). Seals the secrets of the subscription before they are sent |  |
| `--use-plaintext-subscription-secrets` | Send subscription secrets unchanged. Cannot be combined with --seal-to. Without either option, the client refuses subscriptions with secrets. |  |
| `--insecure` | Accept a connection without TLS and skip TLS certificate verification. Development only |  |
| `--json` | Use HTTP with JSON payloads (the default) |  |
| `--rsocket` | Use RSocket instead of HTTP, with SAPL binary payloads and a fallback to protobuf for a server that does not speak the binary format |  |
| `--protobuf` | Use RSocket with protobuf payloads only |  |
| `--binary` | Use RSocket with SAPL binary payloads only, without the fallback to protobuf |  |
| `--basic-auth <basicAuth>` | HTTP Basic credentials as user:password (env: SAPL_BASIC_AUTH) |  |
| `--token <token>` | Bearer token for API key or JWT (env: SAPL_BEARER_TOKEN) |  |

*Policy Source:*

| Option | Description | Default |
|--------|-------------|---------|
| `--dir <dir>` | Directory containing `.sapl` policy files and `pdp.json` |  |
| `--bundle <bundle>` | Policy bundle file (.saplbundle) |  |

*Bundle Verification:*

| Option | Description | Default |
|--------|-------------|---------|
| `--public-key <publicKey>` | Ed25519 public key file (PEM) for bundle signature verification |  |
| `--no-verify` | Skip bundle signature verification (development only) |  |

*Subscription Input:*

| Option | Description | Default |
|--------|-------------|---------|
| `-f, --file <file>` | Read authorization subscription from a JSON file. Use - for stdin. |  |
| `-s, --subject <subject>` | Subject as a JSON value (string, number, object, or array) |  |
| `-a, --action <action>` | Action as a JSON value (string, number, object, or array) |  |
| `-r, --resource <resource>` | Resource as a JSON value (string, number, object, or array) |  |
| `-e, --environment <environment>` | Environment as a JSON value (optional context for policy evaluation) |  |
| `--secrets <secrets>` | Secrets as a JSON object, in clear text or sealed with sapl secrets seal. Only PIPs receive them, policies cannot read them. |  |
| `--secrets-key <secretsKey>` | X25519 private key of the PDP (JWK file) that unseals the sealed secrets of the policies and of the subscription |  |
| `--trace` | Print the full policy evaluation trace to stderr |  |
| `--json-report` | Print a machine-readable JSON evaluation report to stderr |  |
| `--text-report` | Print a human-readable text evaluation report to stderr |  |
| `--pretty` | Indent the decision JSON for readability instead of compact single-line output. |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Decision printed successfully |
| 1 | Error during evaluation |
| 2 | Invalid command line |

**Examples**

```shell
# Evaluate using local policies
sapl decide-once --dir ./policies -s '"alice"' -a '"read"' -r '"doc"'

# Read subscription from a JSON file
sapl decide-once -f request.json --bundle policies.saplbundle

# Read subscription from stdin
echo '{"subject":"alice","action":"read","resource":"doc"}' | sapl decide-once -f -

# Query a remote PDP server with a complex subject
sapl decide-once --remote --url https://pdp.example.com --token $SAPL_BEARER_TOKEN -s '{"role":"admin"}' -a '"write"' -r '"config"'
```

See Also: [sapl check](#sapl-check), [sapl decide](#sapl-decide)

## sapl generate

Generate authentication credentials for PDP server clients.

Creates credentials with Argon2id-encoded hashes and outputs
ready-to-use configuration snippets for `application.yml`.
Credentials can use HTTP Basic Auth or API key (Bearer token).


**Synopsis**

```
sapl generate [-hV] [COMMAND]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

### sapl generate basic

Generate HTTP Basic Auth credentials with Argon2id-encoded password.

Creates a random username and password, encodes the password
with Argon2id, and prints the credentials along with an
`application.yml` configuration snippet and ready-to-paste curl
usage examples for the common shells (bash and PowerShell).

Store the plaintext password securely. Only the Argon2id hash
goes into server configuration.


**Synopsis**

```
sapl generate basic [-hV] [-i=<userId>] [-p=<pdpId>]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --id <userId>` | User ID (default: generated) |  |
| `-p, --pdp-id <pdpId>` | PDP ID for routing (default: 'default') | `default` |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Credentials generated successfully |
| 1 | Error during generation |
| 2 | Invalid command line |

**Examples**

```shell
# Generate random credentials
sapl generate basic

# Generate with custom ID and PDP routing
sapl generate basic --id service-a --pdp-id production
```

See Also: [sapl generate apikey](#sapl-generate-apikey), [sapl server](#sapl-server)

### sapl generate apikey

Generate a Bearer token API key with Argon2id-encoded hash.

Creates an API key with the format sapl_<id>_<secret> and encodes
it with Argon2id. Prints the key along with an `application.yml`
configuration snippet and a curl usage example.

The API key is used as a Bearer token in the Authorization
header.


**Synopsis**

```
sapl generate apikey [-hV] [-i=<userId>] [-p=<pdpId>]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --id <userId>` | User ID (default: generated) |  |
| `-p, --pdp-id <pdpId>` | PDP ID for routing (default: 'default') | `default` |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | API key generated successfully |
| 1 | Error during generation |
| 2 | Invalid command line |

**Examples**

```shell
# Generate a random API key
sapl generate apikey

# Generate with custom ID and PDP routing
sapl generate apikey --id my-service --pdp-id production
```

See Also: [sapl generate basic](#sapl-generate-basic), [sapl server](#sapl-server)

## sapl test

Run SAPL tests and generate coverage reports.

Discovers `.sapl` policy files and .sapltest test files from a directory,
executes all test scenarios, and generates coverage reports. Policies
and tests are matched by the document names referenced in the test
files.

Policies are discovered from --dir. Tests are discovered from `--testdir`
if specified, otherwise from --dir.

Coverage data is written to the output directory as coverage.ndjson.
HTML and SonarQube reports can be generated from this data.

Quality gate thresholds can be configured to fail the command when
coverage ratios are below the required percentages.


**Synopsis**

```
sapl test [-hV] [--[no-]html] [--[no-]sonar]
                 [--branch-coverage-ratio=<branchCoverageRatio>]
                 [--condition-coverage-ratio=<conditionCoverageRatio>]
                 [--dir=<dir>] [--document-hit-ratio=<documentHitRatio>]
                 [--for-expression-coverage-ratio=<forExpressionCoverageRatio>]
                 [--output=<output>]
                 [--overall-coverage-ratio=<overallCoverageRatio>]
                 [--policy-coverage-ratio=<policyCoverageRatio>]
                 [--policy-set-coverage-ratio=<policySetCoverageRatio>]
                 [--schema-coverage-ratio=<schemaCoverageRatio>]
                 [--testdir=<testdir>]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `--dir <dir>` | Directory containing `.sapl` policy files | `.` |
| `--testdir <testdir>` | Directory containing .sapltest test files (default: same as --dir) |  |
| `--output <output>` | Output directory for coverage data and reports | `./sapl-coverage` |
| `--html` | Generate HTML coverage report | `true` |
| `--sonar` | Generate SonarQube coverage report | `false` |
| `--document-hit-ratio <documentHitRatio>` | Required document hit ratio, 0-100 (0 = disabled) | `0` |
| `--overall-coverage-ratio <overallCoverageRatio>` | Required overall coverage ratio, 0-100 (0 = disabled) | `0` |
| `--schema-coverage-ratio <schemaCoverageRatio>` | Required schema coverage ratio, 0-100 (0 = disabled) | `0` |
| `--condition-coverage-ratio <conditionCoverageRatio>` | Required condition coverage ratio, 0-100 (0 = disabled) | `0` |
| `--for-expression-coverage-ratio <forExpressionCoverageRatio>` | Required for-expression coverage ratio, 0-100 (0 = disabled) | `0` |
| `--policy-coverage-ratio <policyCoverageRatio>` | Required policy coverage ratio, 0-100 (0 = disabled) | `0` |
| `--policy-set-coverage-ratio <policySetCoverageRatio>` | Required policy set coverage ratio, 0-100 (0 = disabled) | `0` |
| `--branch-coverage-ratio <branchCoverageRatio>` | Required branch coverage ratio, 0-100 (0 = disabled) | `0` |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | All tests passed (and quality gate met, if configured) |
| 1 | Error during test execution (I/O, parse errors) |
| 2 | Invalid command line |
| 3 | One or more tests failed |
| 4 | Quality gate not met (tests passed but coverage below threshold) |

**Examples**

```shell
# Run tests from current directory
sapl test

# Run tests from a specific directory
sapl test --dir ./my-policies

# Policies in one directory, tests in another
sapl test --dir ./policies --testdir ./tests

# Generate only SonarQube report (no HTML)
sapl test --no-html --sonar

# Custom output directory
sapl test --output ./reports/sapl-coverage

# Enforce coverage thresholds
sapl test --document-hit-ratio 80 --overall-coverage-ratio 70
```

See Also: [sapl check](#sapl-check), [sapl decide](#sapl-decide)

## sapl benchmark

Benchmark embedded PDP evaluation performance.

Quick assessment of policy evaluation throughput and latency for
an embedded PDP using a built-in timing harness.

Use `--rbac` for a self-contained benchmark without policy files,
or provide a policy directory (--dir) or bundle (--bundle).

When `--output` is specified, produces Markdown and CSV reports
with timestamped filenames.

For rigorous benchmarks with proper JIT isolation,
use the sapl-benchmark-sapl4 module instead.

For remote server load testing (HTTP or RSocket), use
'sapl loadtest' instead.


**Synopsis**

```
sapl benchmark [-hV] [--latency] [--machine-readable] [--rbac]
                      [-b=<benchmark>]
                      [--measurement-iterations=<measurementIterations>]
                      [--measurement-time=<measurementTimeSeconds>]
                      [-o=<output>] [--output-prefix=<outputPrefix>]
                      [-t=<threads>] [--warmup-iterations=<warmupIterations>]
                      [--warmup-time=<warmupTimeSeconds>] [--dir=<dir> |
                      --bundle=<bundle>] [--public-key=<publicKey> |
                      --no-verify] [-f=<file> | [-s=<subject> -a=<action>
                      -r=<resource> [-e=<environment>] [--secrets=<secrets>]]]
```

**Options**


*Policy Source:*

| Option | Description | Default |
|--------|-------------|---------|
| `--dir <dir>` | Directory containing `.sapl` policy files and `pdp.json` |  |
| `--bundle <bundle>` | Policy bundle file (.saplbundle) |  |

*Bundle Verification:*

| Option | Description | Default |
|--------|-------------|---------|
| `--public-key <publicKey>` | Ed25519 public key file (PEM) for bundle signature verification |  |
| `--no-verify` | Skip bundle signature verification (development only) |  |

*Subscription Input:*

| Option | Description | Default |
|--------|-------------|---------|
| `-f, --file <file>` | Read authorization subscription from a JSON file. Use - for stdin. |  |
| `-s, --subject <subject>` | Subject as a JSON value (string, number, object, or array) |  |
| `-a, --action <action>` | Action as a JSON value (string, number, object, or array) |  |
| `-r, --resource <resource>` | Resource as a JSON value (string, number, object, or array) |  |
| `-e, --environment <environment>` | Environment as a JSON value (optional context for policy evaluation) |  |
| `--secrets <secrets>` | Secrets as a JSON object, in clear text or sealed with sapl secrets seal. Only PIPs receive them, policies cannot read them. |  |
| `--rbac` | Use built-in RBAC benchmark (no policy files or subscription needed). |  |
| `--warmup-iterations <warmupIterations>` | Number of warmup iterations before measurement | `3` |
| `--warmup-time <warmupTimeSeconds>` | Duration of each warmup iteration in seconds | `45` |
| `--measurement-iterations <measurementIterations>` | Number of measurement iterations | `5` |
| `--measurement-time <measurementTimeSeconds>` | Duration of each measurement iteration in seconds | `45` |
| `-t, --threads <threads>` | Number of concurrent benchmark threads | `1` |
| `--latency` | Run a separate latency measurement pass after throughput | `true` |
| `-o, --output <output>` | Output directory for benchmark results (JSON, Markdown, CSV) |  |
| `--machine-readable` | Output single-line parseable results for script integration | `false` |
| `--output-prefix <outputPrefix>` | Filename prefix for output files (e.g., scenario_indexing) |  |
| `-b, --benchmark <benchmark>` | Benchmark method to run (decideOnceBlocking, decideStreamFirst) | `decideOnceBlocking` |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Benchmark completed successfully |
| 1 | Error during benchmark |
| 2 | Invalid command line |

**Examples**

```shell
# Built-in RBAC benchmark (no files needed)
sapl benchmark --rbac -o ./results

# Quick benchmark with local policies
sapl benchmark --dir ./policies -s '"alice"' -a '"read"' -r '"doc"'

# Multi-threaded benchmark
sapl benchmark --rbac --threads 4 -o ./results
```

See Also: [sapl loadtest](#sapl-loadtest), [sapl check](#sapl-check), [sapl decide once](#sapl-decide-once)

## sapl loadtest

Load test a running SAPL PDP server.

Measures server throughput and per-request latency distribution
under controlled concurrency. Supports saturation mode (as fast
as possible) and paced mode (--rate) with coordinated omission
correction for accurate latency measurement under controlled load.

Both HTTP and RSocket modes use reactive request pipelines and
pre-serialize the request payload to eliminate client-side
overhead from the measurement.

HTTP sends JSON (--json, the default). RSocket sends the SAPL
binary format (--rsocket or --binary) or protobuf (--protobuf).
The load test does not fall back to the other format. If the
server refuses the chosen format, the load test ends with an
error.

For embedded PDP benchmarking, use 'sapl benchmark' instead.


**Synopsis**

```
sapl loadtest [-hV] [--insecure] [--machine-readable]
                     [--concurrency=<concurrency>]
                     [--connections=<connections>] [--host=<host>]
                     [--label=<label>] [--measurement-seconds=<measureSeconds>]
                     [-o=<output>] [--port=<port>] [--rate=<rate>]
                     [--socket-path=<socketPath>] [--url=<url>]
                     [--vt-per-connection=<vtPerConnection>] [--json |
                     --rsocket | --protobuf | --binary]
                     [--warmup-seconds=<seconds> | --warmup-until-converged]
                     [-f=<file> | [-s=<subject> -a=<action> -r=<resource>
                     [-e=<environment>] [--secrets=<secrets>]]]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `--json` | Use HTTP with JSON payloads (the default) |  |
| `--rsocket` | Use RSocket instead of HTTP, with SAPL binary payloads and a fallback to protobuf for a server that does not speak the binary format |  |
| `--protobuf` | Use RSocket with protobuf payloads only |  |
| `--binary` | Use RSocket with SAPL binary payloads only, without the fallback to protobuf |  |
| `--warmup-seconds <seconds>` | Warmup duration in seconds (default: 5, zero skips warmup). |  |
| `--warmup-until-converged` | Warm up until throughput stabilizes, for at most 15 intervals of 3 seconds. |  |

*Subscription Input:*

| Option | Description | Default |
|--------|-------------|---------|
| `-f, --file <file>` | Read authorization subscription from a JSON file. Use - for stdin. |  |
| `-s, --subject <subject>` | Subject as a JSON value (string, number, object, or array) |  |
| `-a, --action <action>` | Action as a JSON value (string, number, object, or array) |  |
| `-r, --resource <resource>` | Resource as a JSON value (string, number, object, or array) |  |
| `-e, --environment <environment>` | Environment as a JSON value (optional context for policy evaluation) |  |
| `--secrets <secrets>` | Secrets as a JSON object, in clear text or sealed with sapl secrets seal. Only PIPs receive them, policies cannot read them. |  |
| `--url <url>` | HTTP server URL (default: http://localhost:8080). Not with `--rsocket`, `--protobuf` or `--binary` |  |
| `--host <host>` | RSocket server host (default: localhost). Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--port <port>` | RSocket server port (default: 7000). Requires `--rsocket`, `--protobuf` or `--binary` |  |
| `--socket-path <socketPath>` | Unix domain socket path for RSocket (alternative to host/port) |  |
| `--insecure` | Skip TLS certificate verification (development only) |  |
| `--concurrency <concurrency>` | Concurrent in-flight requests for HTTP (default: 64) | `64` |
| `--connections <connections>` | Number of TCP connections for RSocket (default: 8) | `8` |
| `--vt-per-connection <vtPerConnection>` | Virtual threads per RSocket connection (default: 512) | `512` |
| `--rate <rate>` | Target request rate in req/s (0 = saturation, default: 0) | `0` |
| `--measurement-seconds <measureSeconds>` | Measurement duration in seconds (default: 10) | `10` |
| `-o, --output <output>` | Output directory for results (Markdown, CSV) |  |
| `--label <label>` | Label for the report (e.g., 'Server pinned to CPUs 0-7') |  |
| `--machine-readable` | Output single-line parseable results for script integration | `false` |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | Load test completed successfully |
| 1 | Error during load test |
| 2 | Invalid command line |

**Examples**

```shell
# HTTP load test against a running server
sapl loadtest --url http://localhost:8080 -s '{"role":"admin"}' -a '"read"' -r '"doc"'

# RSocket load test
sapl loadtest --rsocket --host localhost --port 7000 -s '{"role":"admin"}' -a '"read"' -r '"doc"'

# With custom concurrency and output
sapl loadtest --url http://localhost:8080 --concurrency 128 --measurement-seconds 30 -o ./results -s '"alice"' -a '"read"' -r '"doc"'

# RSocket with connection tuning
sapl loadtest --rsocket --connections 8 --vt-per-connection 512 -s '"alice"' -a '"read"' -r '"doc"'
```

See Also: [sapl benchmark](#sapl-benchmark)

## sapl attributes

Read, write, delete, list and count attribute values.

 Reads, writes, deletes, lists and counts the attribute values of a running SAPL node through its Attribute API.
 Every option that takes JSON must be exactly one JSON value. Write a text in quotes, e.g. `--entity` '"alice"'.
 Run sapl attributes <command> `--help` for the options of a command.

**Synopsis**

```
sapl attributes [-hV] [COMMAND]
 Reads, writes, deletes, lists and counts the attribute values of a running
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

### sapl attributes read

Reads the value at an address in the Attribute API of a running SAPL node.

**Synopsis**

```
sapl attributes read [-hV] [--insecure]
                            --attribute-repository=<attributeRepository>
                            [--output=<file>] [--url=<url>]
                            [--basic-auth=<basicAuth> | --token=<token>]
                            ([--entity=<entity>] --name=<name>
                            [--arguments=<arguments>])
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `--basic-auth <basicAuth>` | HTTP Basic credentials as user:password (env: SAPL_BASIC_AUTH) |  |
| `--token <token>` | Bearer token for API key or JWT (env: SAPL_BEARER_TOKEN) |  |
| `--entity <entity>` | The entity as JSON, e.g. '"alice"' or '{"id":7}'. Omit it for an environment attribute. |  |
| `--name <name>` | The fully qualified attribute name, a library and a name, e.g. user.role. |  |
| `--arguments <arguments>` | The arguments as a JSON array, e.g. '[42, "eu"]'. Omit it for an attribute without arguments. |  |
| `--url <url>` | The URL of the node. Defaults to `SAPL_URL`, else to https://localhost:8443. |  |
| `--attribute-repository <attributeRepository>` | The name of the attribute repository instance of the node, such as volatile. |  |
| `--insecure` | Accept a connection without TLS and skip TLS certificate verification. Development only |  |
| `--output <file>` | Writes the answer to this file instead of the console. |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | The request succeeded. |
| 1 | A file could not be read, the node could not be reached, or the Attribute API rejected the request or found no value. |
| 2 | The command line is invalid. |

**Examples**

```shell
sapl attributes read --attribute-repository volatile --entity '"alice"' --name user.role
sapl attributes read --attribute-repository volatile --name site.mode --arguments '[42, "eu"]'
```

### sapl attributes write

Writes and deletes values in one transaction in the Attribute API of a running SAPL node.

**Synopsis**

```
sapl attributes write [-hV] [--insecure]
                             --attribute-repository=<attributeRepository>
                             [-f=<file>] [--url=<url>]
                             [--basic-auth=<basicAuth> | --token=<token>]
                             [--value=<value> [--ttl=<ttl>]
                             ([--entity=<entity>] --name=<name>
                             [--arguments=<arguments>])]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `--basic-auth <basicAuth>` | HTTP Basic credentials as user:password (env: SAPL_BASIC_AUTH) |  |
| `--token <token>` | Bearer token for API key or JWT (env: SAPL_BEARER_TOKEN) |  |
| `--value <value>` | The value as JSON, e.g. 42, true, '"admin"' or '{"level":3}'. |  |
| `--ttl <ttl>` | The time to live as a whole number of seconds, at least 1. Omit it for a value that stays until it is deleted. |  |
| `--entity <entity>` | The entity as JSON, e.g. '"alice"' or '{"id":7}'. Omit it for an environment attribute. |  |
| `--name <name>` | The fully qualified attribute name, a library and a name, e.g. user.role. |  |
| `--arguments <arguments>` | The arguments as a JSON array, e.g. '[42, "eu"]'. Omit it for an attribute without arguments. |  |
| `--url <url>` | The URL of the node. Defaults to `SAPL_URL`, else to https://localhost:8443. |  |
| `--attribute-repository <attributeRepository>` | The name of the attribute repository instance of the node, such as volatile. |  |
| `--insecure` | Accept a connection without TLS and skip TLS certificate verification. Development only |  |
| `-f, --file <file>` | A JSON file with the operations, as the Attribute API takes them in /api/attributes/write. Use - for stdin. |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | The request succeeded. |
| 1 | A file could not be read, the node could not be reached, or the Attribute API rejected the request or found no value. |
| 2 | The command line is invalid. |

**Examples**

```shell
sapl attributes write --attribute-repository volatile --entity '"alice"' --name user.role --value '"admin"'
sapl attributes write --attribute-repository volatile --name site.mode --value '"maintenance"' --ttl 600
sapl attributes write --attribute-repository volatile -f operations.json

operations.json:
{"operations": [{"entity": "alice", "name": "user.role", "value": "admin"},
{"op": "delete", "name": "site.mode"}]}
```

### sapl attributes delete

Deletes the value at an address in the Attribute API of a running SAPL node. Deleting where there is no value is no error.

**Synopsis**

```
sapl attributes delete [-hV] [--insecure]
                              --attribute-repository=<attributeRepository>
                              [--url=<url>] [--basic-auth=<basicAuth> |
                              --token=<token>] ([--entity=<entity>]
                              --name=<name> [--arguments=<arguments>])
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `--basic-auth <basicAuth>` | HTTP Basic credentials as user:password (env: SAPL_BASIC_AUTH) |  |
| `--token <token>` | Bearer token for API key or JWT (env: SAPL_BEARER_TOKEN) |  |
| `--entity <entity>` | The entity as JSON, e.g. '"alice"' or '{"id":7}'. Omit it for an environment attribute. |  |
| `--name <name>` | The fully qualified attribute name, a library and a name, e.g. user.role. |  |
| `--arguments <arguments>` | The arguments as a JSON array, e.g. '[42, "eu"]'. Omit it for an attribute without arguments. |  |
| `--url <url>` | The URL of the node. Defaults to `SAPL_URL`, else to https://localhost:8443. |  |
| `--attribute-repository <attributeRepository>` | The name of the attribute repository instance of the node, such as volatile. |  |
| `--insecure` | Accept a connection without TLS and skip TLS certificate verification. Development only |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | The request succeeded. |
| 1 | A file could not be read, the node could not be reached, or the Attribute API rejected the request or found no value. |
| 2 | The command line is invalid. |

**Examples**

```shell
sapl attributes delete --attribute-repository volatile --entity '"alice"' --name user.role
```

### sapl attributes list

Lists the values a filter selects in the Attribute API of a running SAPL node.

**Synopsis**

```
sapl attributes list [-hV] [--insecure]
                            --attribute-repository=<attributeRepository>
                            [--filter=<filter>] [--limit=<limit>]
                            [--offset=<offset>] [--output=<file>] [--url=<url>]
                            [--basic-auth=<basicAuth> | --token=<token>]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `--basic-auth <basicAuth>` | HTTP Basic credentials as user:password (env: SAPL_BASIC_AUTH) |  |
| `--token <token>` | Bearer token for API key or JWT (env: SAPL_BEARER_TOKEN) |  |
| `--url <url>` | The URL of the node. Defaults to `SAPL_URL`, else to https://localhost:8443. |  |
| `--attribute-repository <attributeRepository>` | The name of the attribute repository instance of the node, such as volatile. |  |
| `--insecure` | Accept a connection without TLS and skip TLS certificate verification. Development only |  |
| `--filter <filter>` | The filter as a JSON object. Its members are name, library, entity, environment, arguments and argumentCount, see the examples. Omit it for all values. |  |
| `--limit <limit>` | How many values to list at most, from 1 to the limit of the node. Without it, as many as the node allows. |  |
| `--offset <offset>` | How many values to skip. Without it, none. |  |
| `--output <file>` | Writes the answer to this file instead of the console. |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | The request succeeded. |
| 1 | A file could not be read, the node could not be reached, or the Attribute API rejected the request or found no value. |
| 2 | The command line is invalid. |

**Examples**

```shell
sapl attributes list --attribute-repository volatile --limit 10 --offset 20
sapl attributes list --attribute-repository volatile --filter '{"library":"user"}'
sapl attributes list --attribute-repository volatile --filter '{"name":"user.role","entity":"alice"}'
sapl attributes list --attribute-repository volatile --filter '{"environment":true}'
sapl attributes list --attribute-repository volatile --filter '{"arguments":{"0":42},"argumentCount":2}'
```

### sapl attributes count

Counts the values a filter selects in the Attribute API of a running SAPL node.

**Synopsis**

```
sapl attributes count [-hV] [--insecure]
                             --attribute-repository=<attributeRepository>
                             [--filter=<filter>] [--output=<file>]
                             [--url=<url>] [--basic-auth=<basicAuth> |
                             --token=<token>]
```

**Options**

| Option | Description | Default |
|--------|-------------|---------|
| `--basic-auth <basicAuth>` | HTTP Basic credentials as user:password (env: SAPL_BASIC_AUTH) |  |
| `--token <token>` | Bearer token for API key or JWT (env: SAPL_BEARER_TOKEN) |  |
| `--url <url>` | The URL of the node. Defaults to `SAPL_URL`, else to https://localhost:8443. |  |
| `--attribute-repository <attributeRepository>` | The name of the attribute repository instance of the node, such as volatile. |  |
| `--insecure` | Accept a connection without TLS and skip TLS certificate verification. Development only |  |
| `--filter <filter>` | The filter as a JSON object. Its members are name, library, entity, environment, arguments and argumentCount, see the examples. Omit it for all values. |  |
| `--output <file>` | Writes the answer to this file instead of the console. |  |
| `-h, --help` | Show this help message and exit. |  |
| `-V, --version` | Print version information and exit. |  |

**Exit Codes**

| Code | Description |
|------|-------------|
| 0 | The request succeeded. |
| 1 | A file could not be read, the node could not be reached, or the Attribute API rejected the request or found no value. |
| 2 | The command line is invalid. |

**Examples**

```shell
sapl attributes count --attribute-repository volatile
sapl attributes count --attribute-repository volatile --filter '{"library":"user"}'
```


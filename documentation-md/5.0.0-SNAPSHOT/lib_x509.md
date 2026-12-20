---
layout: default
title: x509
parent: Functions
nav_order: 132
---
# x509

Functions for certificate-based access control in mTLS and PKI scenarios.

# X.509 Certificate Functions

Functions for certificate-based access control in mutual TLS (mTLS) and PKI
scenarios. All functions accept PEM or DER encoded certificates.

## Function Categories

| Category       | Functions                                            |
|----------------|-----------------------------------------------------|
| Parsing        | `parseCertificate`                                   |
| Identity       | `extractSubjectDn`, `extractIssuerDn`, `extractCommonName` |
| Metadata       | `extractSerialNumber`, `extractNotBefore`, `extractNotAfter` |
| Fingerprinting | `extractFingerprint`, `matchesFingerprint`           |
| SAN checks     | `extractSubjectAltNames`, `hasDnsName`, `hasIpAddress` |
| Validity       | `isValidAt`                                          |

## mTLS Client Authorization

Authorize API clients based on their certificate properties:

```sapl
policy "allow trusted partners"
permit
    action == "api:call";
    var cert = x509.parseCertificate(subject.clientCertificate);
    cert.subject =~ "O=Trusted Partners";
    subject.clientCertificate.<x509.isCurrentlyValid>;
```

Example: `subject.clientCertificate` contains a PEM string. `parseCertificate`
returns `{"subject": "CN=api-client,O=Trusted Partners,C=US", ...}`. The
regex matches "O=Trusted Partners" in the subject. The `x509.isCurrentlyValid`
attribute reactively monitors certificate validity. Policy permits while the
certificate is within its validity period.

For reactive certificate validity monitoring, use the X509 Policy Information
Point attributes: `<x509.isCurrentlyValid>` and `<x509.isExpired>`.

## Certificate Pinning

Pin specific certificates for critical services:

```sapl
policy "pin payment gateway cert"
permit
    action == "payment";
    x509.matchesFingerprint(
        resource.serverCertificate,
        "a4b2c8d1e5f6789012345678901234567890abcdef1234567890abcdef123456",
        "SHA-256"
    );
```

Example: `resource.serverCertificate` is the payment gateway's cert.
`matchesFingerprint` computes SHA-256 of the cert and compares to the
expected hex fingerprint. Returns true only for exact match.

## Limits

To bound memory and computation on untrusted input, the following limits apply:

- The certificate input is limited to 256 KB (262144 characters), whether PEM-encoded or Base64 DER.

These limits apply because this input may originate from the authorization subscription or from policy information points, which are not vetted to the same degree as the policies and variables shipped with the PDP configuration.

## Validity Before 1970

The Java engine and the Rust engine of SAPL differ for a certificate whose notBefore
or notAfter is before `1970-01-01T00:00:00Z`. The Java engine reads such a certificate.
In the Rust engine it is an error for every function and attribute of `x509`, because
the ASN.1 library of that engine counts time from 1970. Policies meant for both
engines must not rely on such certificates.


---

## parseCertificate

```parseCertificate(TEXT certPem)```: Parses an X.509 certificate and returns its structure.

Accepts certificates in PEM or DER format and returns a JSON object containing all
certificate fields including subject, issuer, validity dates, serial number, and
public key information. Use this when multiple certificate properties are needed
in a single policy.
The Rust engine refuses a certificate whose notBefore or notAfter is before 1970. See the library documentation.

Example: Validate multiple certificate properties for mTLS
```sapl
policy "require valid partner certificate"
permit action == "api.call";
  var cert = x509.parseCertificate(subject.clientCertificate);
  cert.subject =~ "O=Trusted Partners Inc";
  cert.issuer =~ "CN=Internal CA";
  cert.serialNumber in resource.allowedSerials;
```


---

## extractNotAfter

```extractNotAfter(TEXT certPem)```: Extracts the certificate validity end date.

Returns the date in ISO 8601 format. Use this to implement proactive certificate
renewal warnings or temporary access grants.
The Rust engine refuses a certificate whose notBefore or notAfter is before 1970. See the library documentation.

Example: Warn about expiring certificates
```sapl
policy "certificate expiring soon"
permit
  var notAfter = x509.extractNotAfter(subject.clientCertificate);
  time.before(notAfter, time.plusDays(<time.now>, 30));
advice
  "certificate-renewal-warning"
```


---

## extractFingerprint

```extractFingerprint(TEXT certPem, TEXT algorithm)```: Computes the certificate fingerprint.

Computes the hash of the entire certificate using the specified algorithm (SHA-1,
SHA-256, or SHA-512). Returns the fingerprint as a hexadecimal string. Use this for
certificate pinning to ensure the exact certificate is being used.

Example: Certificate pinning for critical services
```sapl
policy "pin database certificate"
permit action == "query" && resource.type == "production-db";
  var fingerprint = x509.extractFingerprint(subject.clientCertificate, "SHA-256");
  x509.matchesFingerprint(subject.clientCertificate, resource.expectedFingerprint, "SHA-256");
```


---

## matchesFingerprint

```matchesFingerprint(TEXT certPem, TEXT expectedFingerprint, TEXT algorithm)```: Checks if certificate matches expected fingerprint.

Computes the certificate fingerprint using the specified algorithm and compares it
to the expected value. This implements certificate pinning to ensure the exact
certificate is being used, preventing man-in-the-middle attacks.
The expected fingerprint is hexadecimal in either case, with or without a colon
between the bytes.

Example: Pin production service certificates
```sapl
policy "verify pinned certificate"
permit action == "connect" && resource.type == "payment-gateway";
  x509.matchesFingerprint(
    subject.clientCertificate,
    "a1b2c3d4e5f6...",
    "SHA-256"
  );
```


---

## extractSubjectAltNames

```extractSubjectAltNames(TEXT certPem)```: Extracts Subject Alternative Names.

Returns an array of SANs, which can include DNS names, IP addresses, email addresses,
and URIs. Each entry is an object with type and value fields. Use this when the
certificate subject doesn't match the accessed resource name. An IPv4 address is
written in dotted decimal, an IPv6 address in the compressed lowercase form of RFC 5952.

Example: Check SAN for virtual hosts
```sapl
policy "allow san-based routing"
permit action == "route";
  var sans = x509.extractSubjectAltNames(subject.clientCertificate);
  resource.hostname in sans[*].value;
```


---

## hasDnsName

```hasDnsName(TEXT certPem, TEXT dnsName)```: Checks if certificate contains a specific DNS name.

Checks the dNSName Subject Alternative Names for the specified DNS name. The subject
Common Name is deliberately not consulted, since RFC 9525 deprecates CN-based hostname
matching. This is simpler than extracting SANs and checking manually, and handles
wildcard certificates correctly. A wildcard stands for exactly one label at the left
end. A name with a final dot matches nothing.

Example: Verify certificate is valid for accessed domain
```sapl
policy "validate domain match"
permit action == "connect";
  x509.hasDnsName(resource.serverCertificate, resource.domain);
```


---

## hasIpAddress

```hasIpAddress(TEXT certPem, TEXT ipAddress)```: Checks if certificate contains a specific IP address.

Checks Subject Alternative Names for the specified IP address. Use this when
authorizing connections from IP-identified clients rather than DNS-named hosts.

Example: Authorize by client IP
```sapl
policy "allow specific ips"
permit action == "connect";
  x509.hasIpAddress(subject.clientCertificate, environment.sourceIp);
```


---

## isValidAt

```isValidAt(TEXT certPem, TEXT isoTimestamp)```: Checks if certificate is valid at a specific time.

Returns true if the given timestamp falls within the certificate's validity period
(between notBefore and notAfter). Use this for time-based access or historical
audit validation. The timestamp has seconds, an offset, and a year of four digits without a sign.
A date alone is not accepted.
The Rust engine refuses a certificate whose notBefore or notAfter is before 1970. See the library documentation.

Example: Check validity during maintenance window
```sapl
policy "maintenance window access"
permit action == "admin" && resource.type == "production";
  var maintenanceStart = "2025-06-15T02:00:00Z";
  x509.isValidAt(subject.adminCertificate, maintenanceStart);
```


---

## extractSubjectDn

```extractSubjectDn(TEXT certPem)```: Extracts the Subject Distinguished Name.

Returns the full DN string in RFC 2253 format. Use this for matching against
specific organizations or organizational units in certificate-based access control.

Example: Restrict access to specific department
```sapl
policy "allow hr department only"
permit action == "read" && resource.type == "personnel-records";
  var subjectDn = x509.extractSubjectDn(subject.clientCertificate);
  subjectDn =~ "OU=Human Resources,O=Acme Corp";
```


---

## extractIssuerDn

```extractIssuerDn(TEXT certPem)```: Extracts the Issuer Distinguished Name.

Returns the full issuer DN string in RFC 2253 format. Use this to verify
certificates were issued by trusted CAs.

Example: Require certificates from internal CA
```sapl
policy "internal ca only"
permit
  var issuerDn = x509.extractIssuerDn(subject.clientCertificate);
  issuerDn =~ "CN=Acme Internal CA,O=Acme Corp";
```


---

## extractCommonName

```extractCommonName(TEXT certPem)```: Extracts the Common Name from the subject.

Returns just the CN field from the certificate subject, which typically contains
the hostname or entity name. If several relative names contain a CN, the most
specific one is returned, last in encoding order. This is simpler than parsing
the full DN when only the CN is needed.

Example: Verify service identity in mTLS
```sapl
policy "service-to-service auth"
permit action == "invoke";
  var serviceName = x509.extractCommonName(subject.clientCertificate);
  serviceName in resource.allowedServices;
```


---

## extractSerialNumber

```extractSerialNumber(TEXT certPem)```: Extracts the certificate serial number.

Returns the serial number as a decimal string. Use this for certificate revocation
checking or tracking specific certificates in audit logs.

Example: Block revoked certificates
```sapl
policy "check revocation list"
deny
  var serial = x509.extractSerialNumber(subject.clientCertificate);
  serial in data.revokedSerials;
```


---

## extractNotBefore

```extractNotBefore(TEXT certPem)```: Extracts the certificate validity start date.

Returns the date in ISO 8601 format. Use this to implement time-based access
restrictions or maintenance windows.
The Rust engine refuses a certificate whose notBefore or notAfter is before 1970. See the library documentation.

Example: Enforce staged certificate rollout
```sapl
policy "new certificates only after cutover"
permit
  var notBefore = x509.extractNotBefore(subject.clientCertificate);
  !time.before(notBefore, "2025-01-01T00:00:00Z");
```


---


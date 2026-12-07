---
layout: default
title: mac
parent: Functions
nav_order: 114
---
# mac

Message Authentication Code functions for verifying message integrity and authenticity using HMAC algorithms.

# Message Authentication Code Library

Verify message integrity and authenticity using HMAC algorithms with secret keys.
Use MACs when authorization decisions depend on cryptographic verification of
external data like webhook signatures, API tokens, or signed messages.

## When to Use

Verify webhook signatures from external services:
```sapl
policy "verify-github-webhook"
permit action == "process_webhook";
  var payload = resource.body;
  var receivedSignature = resource.headers["X-Hub-Signature-256"];
  var secret = environment.webhookSecret;
  mac.isValidHmac(payload, receivedSignature, secret, "HmacSHA256");
```

Generate and verify signatures for API authentication:
```sapl
policy "verify-api-request"
permit action == "api_call";
  var requestData = resource.method + resource.path + resource.body;
  var expectedMac = mac.hmacSha256(requestData, subject.apiSecret);
  var receivedMac = resource.headers["X-Signature"];
  mac.timingSafeEquals(receivedMac, expectedMac);
```

Validate signed resource identifiers to ensure integrity:
```sapl
policy "verify-signed-resource-id"
permit action == "access_resource";
  var resourceData = resource.id + "|" + resource.permissions;
  var expectedMac = mac.hmacSha256(resourceData, environment.signingKey);
  mac.timingSafeEquals(resource.signature, expectedMac);
```

## Security Considerations

Always use timing-safe comparison when verifying MACs. The timingSafeEquals
and isValidHmac functions use constant-time comparison to prevent timing attacks
where an attacker could determine the correct MAC by measuring comparison time.

Never use string equality or standard comparison operators to verify MACs in
authorization decisions.

## Limits

To bound memory and computation on untrusted input, the following limits apply:

- The message and the key are each capped at 10000000 characters (10 MB). This applies to the HMAC functions hmacSha256, hmacSha384, hmacSha512, and to isValidHmac, which computes an HMAC internally. A function returns an error when either the message or the key exceeds this length.

These limits apply because this input may originate from the authorization subscription or from policy information points, which are not vetted to the same degree as the policies and variables shipped with the PDP configuration.


---

## timingSafeEquals

```timingSafeEquals(TEXT mac1, TEXT mac2)```: Compares two MACs using constant-time comparison.

Performs a timing-safe comparison of two hexadecimal MAC strings. This prevents
timing attacks where an attacker could determine the correct MAC by measuring
comparison time. Always use this function when verifying MACs.

The comparison is case-insensitive for hexadecimal strings.

**Examples:**
```sapl
policy "verify webhook"
permit
  var receivedMac = "abc123";
  var computedMac = "abc123";
  mac.timingSafeEquals(receivedMac, computedMac);
```


---

## hmacSha256

```hmacSha256(TEXT message, TEXT key)```: Computes HMAC-SHA256 authentication code.

Generates a keyed-hash message authentication code using SHA-256. The key should
be provided as a hexadecimal or Base64 string. Returns the MAC as a lowercase
hexadecimal string.

Commonly used for webhook signatures (GitHub, Stripe) and API authentication.

**Examples:**
```sapl
policy "example"
permit
  var message = "hello world";
  var key = "secret";
  var mac = mac.hmacSha256(message, key);
  mac == "734cc62f32841568f45715aeb9f4d7891324e6d948e4c6c60c0621cdac48623a";
```


---

## hmacSha384

```hmacSha384(TEXT message, TEXT key)```: Computes HMAC-SHA384 authentication code.

Generates a keyed-hash message authentication code using SHA-384. Provides
stronger security than HMAC-SHA256. Returns the MAC as a lowercase hexadecimal
string.

**Examples:**
```sapl
policy "example"
permit
  var message = "hello world";
  var key = "secret";
  var mac = mac.hmacSha384(message, key);
  mac == "2da3bb177b92aae98c3ab22727d7f60c905be1baff71fb4b00a6e410923e6558376590c1faf922ff51ec49be77409ac6";
```


---

## hmacSha512

```hmacSha512(TEXT message, TEXT key)```: Computes HMAC-SHA512 authentication code.

Generates a keyed-hash message authentication code using SHA-512. Provides
the strongest security in the HMAC-SHA2 family. Returns the MAC as a lowercase
hexadecimal string.

**Examples:**
```sapl
policy "example"
permit
  var message = "hello world";
  var key = "secret";
  var mac = mac.hmacSha512(message, key);
  mac == "6d32239b01dd1750557211629313d95e4f4fcb8ee517e443990ac1afc7562bfd74ffa6118387efd9e168ff86d1da5cef4a55edc63cc4ba289c4c3a8b4f7bdfc2";
```


---

## isValidHmac

```isValidHmac(TEXT message, TEXT expectedMac, TEXT key, TEXT algorithm)```: Verifies an HMAC signature.

Computes the HMAC of the message using the provided key and algorithm, then
performs a timing-safe comparison with the expected MAC. Returns true if they match.

Supported algorithms: "HmacSHA256", "HmacSHA384", "HmacSHA512"

**Examples:**
```sapl
policy "verify webhook signature"
permit
  var payload = "webhook payload";
  var signature = "expected_signature_from_header";
  var secret = "webhook_secret";
  mac.isValidHmac(payload, signature, secret, "HmacSHA256");
```


---


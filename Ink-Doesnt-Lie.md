# Ink Doesn't Lie — Cache Analysis and Keyring Investigation

## 1. Challenge Overview

**Challenge Category:** Digital Forensics / Cache Analysis

**Challenge Name:** Ink Doesn't Lie

Ink Doesn't Lie was a digital investigation challenge that involved examining a provided cache export containing multiple key-value entries and session-related information.

The challenge required analysing the structure of the cached data, identifying unusual session values and investigating entries that appeared to be associated with cryptographic operations.

During the investigation, particular attention was given to values beginning with `seal:v1:` and two interesting keyring entries:

- `keyring:jwt-hs256`
- `keyring:seal`

These observations provided important clues about the organisation of the cached information and the possible relationship between session data and cryptographic mechanisms.

---

## 2. Objective

The main objectives of the investigation were:

- Extract and examine the provided cache export.
- Understand its key-value structure.
- Identify unusual session-related values.
- Investigate entries beginning with `seal:v1:`.
- Locate and examine keyring-related entries.
- Understand the possible relationship between session data and cryptographic mechanisms.
- Analyse the available information to identify the required result.

---

## 3. Tools and Techniques

| Tool / Technique | Purpose |
|---|---|
| Cache Export Analysis | Examining stored key-value information |
| Text Inspection | Identifying interesting entries |
| Pattern Recognition | Finding repeated value structures |
| Session Data Analysis | Understanding stored session information |
| Keyring Investigation | Examining cryptographic key-related entries |
| Python | Useful for structured data inspection |

---

## 4. Initial Cache Examination

I started by extracting and examining the provided cache export file.

The file contained multiple key-value entries with different session values.

A cache is a storage mechanism used by applications to temporarily retain information so that it can be accessed efficiently when required.

Depending on the application, cached information may include:

- Session-related data.
- Application state.
- Configuration values.
- Temporary records.
- Authentication-related information.

The initial objective was to understand how the exported information was organised and identify entries that appeared unusual.

---

## 5. Identifying Unusual Session Values

While examining the cache export, I noticed that many session values began with the following prefix:

`seal:v1:`

This repeated structure attracted attention because it suggested that the stored values followed a particular application-specific format.

The presence of a version-like identifier and a sealing-related prefix indicated that the values might be associated with an application mechanism for protecting or representing stored data.

Rather than assuming the exact format, I focused on identifying other entries that could provide additional context.

---

## 6. Investigating Keyring Entries

During the investigation, I searched through the cache entries and identified two particularly interesting keys:

### 6.1 keyring:jwt-hs256

The name suggested a relationship with JWT signing using the HS256 algorithm.

JWT stands for JSON Web Token.

A JSON Web Token is a compact format commonly used to represent claims exchanged between applications.

HS256 refers to HMAC using SHA-256.

HMAC is a keyed message authentication mechanism that uses a shared secret and a cryptographic hash function.

The presence of this keyring entry suggested that the application maintained information associated with JWT signing.

### 6.2 keyring:seal

The second interesting entry was:

`keyring:seal`

Its name suggested a relationship with the application's data-sealing mechanism.

Sealing mechanisms are commonly used to protect stored information from unauthorised access or modification.

The presence of this entry alongside the `seal:v1:` session-value prefix made it particularly relevant to the investigation.

**Important:** The exact key material, algorithm configuration and implementation details were not established in the documented investigation.

---

## 7. Understanding JWT and HS256

Understanding the terminology associated with the keyring entries helped provide context for the investigation.

### 7.1 JSON Web Tokens

A JSON Web Token is a token format used to transmit information between parties.

A typical JWT contains three sections:

1. Header
2. Payload
3. Signature

These sections are separated by periods.

The header describes the token type and signing algorithm.

The payload contains claims or information associated with the token.

The signature helps verify the token's integrity and authenticity.

### 7.2 Understanding HS256

HS256 uses HMAC with SHA-256 to generate a message authentication code.

It uses a shared secret rather than a public/private key pair.

The verification process requires the appropriate secret to validate the token's signature.

This is important because the integrity of an HS256-signed token depends on the secure handling of the shared secret.

---

## 8. Understanding Data Sealing

Data sealing generally refers to protecting information using a cryptographic mechanism.

Applications may use sealing mechanisms to protect stored values and ensure that they cannot be easily read or modified without the appropriate cryptographic material.

In the context of this challenge, the repeated `seal:v1:` prefix and the `keyring:seal` entry were important observations.

They suggested a possible relationship between the stored session values and the application's sealing mechanism.

However, the exact sealing format and cryptographic implementation were not established from the documented investigation alone.

---

## 9. Comparing Cache Entries

Another important part of the investigation involved comparing different session entries.

Rather than examining each value independently, I looked at their common structure and the repeated prefixes.

This helped identify similarities between stored values and understand how the cache data was organised.

The comparison focused on:

- Repeated prefixes.
- Key names.
- Session-value structures.
- Keyring-related entries.
- Possible relationships between stored values.

This process helped narrow down the relevant information within the cache export.

---

## 10. Investigation Workflow

The documented investigation process can be summarised as follows:

1. Extract the provided cache export file.
2. Examine its key-value entries.
3. Identify session-related values.
4. Notice the repeated `seal:v1:` prefix.
5. Search for relevant keyring entries.
6. Identify `keyring:jwt-hs256` and `keyring:seal`.
7. Compare the different session entries.
8. Examine the relationship between the keyring entries and sealed session data.
9. Analyse the available information to identify the required result.
10. Validate the recovered result through the challenge platform.

---

## 11. Security Observations

This challenge highlighted several important security considerations.

### Secure Session Storage

Session information should be protected against unauthorised access and modification.

### Cryptographic Key Management

Cryptographic keys must be stored securely and should never be exposed through publicly accessible repositories or logs.

### JWT Security

Applications using JWTs must validate their signatures correctly and protect the associated signing secrets.

### Cache Security

Cached application data may contain sensitive information and should be handled carefully during forensic investigations.

### Data Protection

Encoded or sealed values should not automatically be assumed to be secure without understanding the underlying protection mechanism.

---

## 12. Key Learnings

**Cache Analysis:** Understanding how to examine exported key-value data.

**Session Investigation:** Recognising patterns in session-related values.

**JWT Fundamentals:** Understanding the structure and purpose of JSON Web Tokens.

**HMAC and HS256:** Learning the role of shared-secret message authentication.

**Key Management:** Understanding why cryptographic key storage is important.

**Data Sealing:** Exploring the concept of protecting stored application information.

**Pattern Recognition:** Identifying useful clues through repeated structures and key names.

---

## 13. Conclusion

Ink Doesn't Lie was an interesting exercise in cache analysis and investigating cryptographic-related application data.

The challenge demonstrated how examining key-value entries, identifying repeated session prefixes and investigating keyring-related information can provide useful context during a digital investigation.

The most important takeaway was understanding that cached application data can reveal information about the internal organisation of an application and its security mechanisms.

It also reinforced the importance of secure session management and cryptographic key protection.

---

**Documentation Note:** This write-up distinguishes the observations recorded during the challenge from general explanations of JWT, HS256 and data sealing. The exact extraction procedure and cryptographic implementation were not established in the original report.

**Disclaimer:** Original competition flags, private cryptographic material, restricted challenge artefacts and sensitive session information are intentionally excluded.

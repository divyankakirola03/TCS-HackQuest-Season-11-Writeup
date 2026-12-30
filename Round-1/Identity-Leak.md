# Identity Leak — Certificate Analysis and Hidden Data Extraction

## 1. Challenge Overview

**Challenge Category:** Digital Forensics / Certificate Analysis

**Challenge Name:** Identity Leak

Identity Leak was a certificate-analysis challenge that involved investigating a provided set of PEM files to identify hidden information embedded within an X.509 certificate.

The challenge required examining certificate metadata, understanding certificate extensions and identifying unusual data that did not appear to be part of the certificate's ordinary descriptive information.

During the investigation, an unexpected Base64-encoded value was discovered inside the Netscape Comment extension.

The objective was to extract and decode this value to understand the hidden information.

---

## 2. Objective

The primary objectives of this investigation were:

- Examine the provided certificate and private-key files.
- Understand the structure and contents of PEM-encoded files.
- Inspect the X.509 certificate using OpenSSL.
- Analyse certificate extensions for unusual or unexpected information.
- Identify Base64-encoded data within the Netscape Comment extension.
- Decode the extracted value and interpret the resulting information.

---

## 3. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| OpenSSL | Inspecting and analysing the certificate |
| PEM | Understanding the certificate and key file format |
| X.509 | Analysing the digital certificate structure |
| Base64 | Decoding the hidden encoded information |
| Command Line | Performing certificate inspection |

---

## 4. Understanding the Provided Files

The investigation began by extracting the provided ZIP archive.

It contained two PEM files:

1. An X.509 certificate file.
2. A private-key file.

### 4.1 What is a PEM File?

PEM stands for Privacy-Enhanced Mail.

It is a text-based encoding format commonly used to store cryptographic certificates, public keys and private keys.

PEM files generally contain Base64-encoded data surrounded by descriptive header and footer lines.

For example, an X.509 certificate commonly uses the following structure:

`-----BEGIN CERTIFICATE-----`

`[Base64-encoded certificate data]`

`-----END CERTIFICATE-----`

Similarly, a private-key PEM file contains cryptographic key material.

### 4.2 Understanding X.509 Certificates

X.509 is a widely used standard for digital certificates.

An X.509 certificate contains information that helps identify the certificate holder and establish trust in a public-key infrastructure.

Some important certificate fields include:

- **Subject:** Identifies the entity associated with the certificate.
- **Issuer:** Identifies the authority that issued the certificate.
- **Validity Period:** Specifies when the certificate becomes valid and when it expires.
- **Public Key:** Contains the public key associated with the certificate.
- **Extensions:** Provide additional information and constraints related to certificate usage.

Understanding these fields was important before investigating the unusual certificate data.

---

## 5. Certificate Inspection Using OpenSSL

After extracting the files, I opened the certificate and analysed its contents using OpenSSL.

The first step was to inspect the certificate's readable information.

The following command can be used for this purpose:

```bash
openssl x509 -in certificate.pem -text -noout
```

### Command Explanation

- `openssl`: Invokes the OpenSSL command-line utility.
- `x509`: Specifies the X.509 certificate processing command.
- `-in`: Specifies the input certificate file.
- `-text`: Displays the certificate information in a readable format.
- `-noout`: Prevents the encoded certificate itself from being printed.

The output provides information about the certificate, including:

- Version
- Serial Number
- Signature Algorithm
- Issuer
- Validity
- Subject
- Subject Public Key Information
- Certificate Extensions

During this inspection, particular attention was given to the certificate extensions.

---

## 6. Investigating Certificate Extensions

Certificate extensions provide additional information about the certificate and its intended usage.

They can contain information related to certificate constraints, subject identification and key usage.

While inspecting the available extensions, I noticed an unusual field named:

**Netscape Comment**

This field attracted attention because it contained an encoded value rather than ordinary descriptive certificate information.

The presence of an unexpected encoded string suggested that the extension might contain additional hidden information.

Instead of treating the extension as irrelevant metadata, I decided to investigate its contents further.

---

## 7. Understanding the Netscape Comment Extension

The Netscape Comment extension is a legacy certificate extension associated with the Netscape certificate ecosystem.

Historically, it provided a mechanism for including a textual comment within a certificate.

Although it is not commonly used in modern certificate configurations, it can still appear in certificate data.

In this challenge, the extension contained a Base64-encoded string.

The important observation was that the value did not appear to be ordinary readable text.

This led to the next stage of the investigation: identifying and decoding the encoded data.

---

## 8. Understanding Base64 Encoding

Base64 is an encoding mechanism that represents binary data using a limited set of printable ASCII characters.

It is commonly used when binary information needs to be represented in text-based formats.

The Base64 character set includes:

- Uppercase letters: A–Z
- Lowercase letters: a–z
- Digits: 0–9
- Special characters: + and /
- Padding character: =

### 8.1 Encoding vs Encryption

An important distinction during this investigation was understanding that Base64 is an encoding mechanism, not an encryption algorithm.

Encoding changes how information is represented.

It does not provide confidentiality or require a secret key for decoding.

This means that Base64-encoded information can be recovered by applying the corresponding decoding operation.

---

## 9. Extracting and Decoding the Encoded Value

After identifying the unusual value inside the Netscape Comment extension, I extracted the encoded string for further examination.

The next step was to determine whether the value followed the Base64 encoding format.

Once identified, the encoded data could be decoded using standard Base64 decoding functionality.

### Python Demonstration

The following example demonstrates how Base64 decoding works using an illustrative value.

```python
import base64

# Illustrative Base64-encoded text
encoded_data = "SGVsbG8gV29ybGQ="

# Decode the Base64 data
decoded_data = base64.b64decode(encoded_data)

# Convert the resulting bytes into text
result = decoded_data.decode("utf-8")

print("Decoded Information:", result)
```

### Expected Output

```text
Decoded Information: Hello World
```

### Code Explanation

1. Import the built-in `base64` module.
2. Store the encoded string in a variable.
3. Use `base64.b64decode()` to decode the input.
4. Convert the resulting bytes into readable UTF-8 text.
5. Display the decoded information.

This example demonstrates the decoding technique without exposing the original challenge-specific encoded value.

---

## 10. Investigation Workflow

The overall methodology followed during the challenge can be summarised as follows:

1. Extract the provided ZIP archive.
2. Identify the certificate and private-key PEM files.
3. Open the certificate using OpenSSL.
4. Examine the certificate's issuer, subject, validity and extensions.
5. Identify the unusual Netscape Comment extension.
6. Extract the Base64-encoded value.
7. Recognise the encoding format.
8. Decode the extracted value.
9. Examine the resulting information.
10. Validate the recovered result through the challenge's authorised validation mechanism.

---

## 11. Security Observations

This challenge demonstrated an important security lesson: certificate metadata should not automatically be assumed to contain only harmless or descriptive information.

Unexpected information embedded within certificate extensions can reveal additional details about the system or the person who generated the certificate.

Some important observations include:

- Certificate extensions should be inspected during forensic investigations.
- Unexpected encoded data may require additional analysis.
- Base64 encoding does not protect sensitive information.
- Private-key files must be handled securely.
- Sensitive information should never be exposed through publicly accessible certificate metadata.

A private key should never be uploaded to a public repository or included in a public write-up.

---

## 12. Key Learnings

This challenge provided practical exposure to several important concepts:

**Certificate Analysis:** Understanding X.509 certificate structure and its extensions.

**OpenSSL:** Learning how to inspect certificate metadata through command-line tools.

**PEM Format:** Understanding how certificates and cryptographic keys are represented in text-based formats.

**Base64 Decoding:** Identifying and recovering information stored in encoded form.

**Digital Forensics:** Investigating unusual data embedded within files and examining metadata carefully.

**Security Awareness:** Understanding why sensitive information should not be stored in publicly accessible certificate fields.

---

## 13. Conclusion

Identity Leak was an interesting exercise in certificate analysis and digital forensic investigation.

The challenge demonstrated how information can be embedded within certificate extensions and how careful inspection of metadata can reveal details that might otherwise remain unnoticed.

By analysing the X.509 certificate using OpenSSL, identifying the unusual Netscape Comment extension and investigating its Base64-encoded contents, I gained practical experience in certificate inspection and encoded-data analysis.

The most important takeaway was learning to examine certificate structures beyond their basic issuer and subject information, as extensions can also provide valuable clues during a security investigation.

---

**Disclaimer:** This write-up documents the educational concepts and investigation methodology explored during the challenge. Original competition flags, encoded challenge values, private keys and restricted challenge artefacts are intentionally excluded.

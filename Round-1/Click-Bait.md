# Click Bait — Fake Verification Page and PowerShell Payload Analysis

## 1. Challenge Overview

**Challenge Category:** Malware Analysis / Web Security / Script Analysis

**Challenge Name:** Click Bait

Click Bait was a cybersecurity investigation challenge involving a suspicious webpage designed to imitate a Cloudflare human-verification interface.

The challenge required examining the webpage's HTML, CSS and JavaScript files, understanding its interaction mechanism and investigating a PowerShell script associated with the page.

During the investigation, I discovered that interacting with the verification checkbox silently copied a PowerShell command to the system clipboard.

Further analysis revealed that the command downloaded another PowerShell script named `Verification_Tool.ps1`.

Instead of executing the suspicious script, I examined its contents statically and investigated the encoded and encrypted data contained within it.

The investigation eventually revealed a layered data-transformation mechanism involving Base64 encoding and repeating-key XOR decryption.

---

## 2. Objective

The primary objectives of this investigation were:

- Examine the files provided in the challenge archive.
- Identify suspicious behaviour within the fake verification webpage.
- Investigate JavaScript responsible for clipboard manipulation.
- Understand the PowerShell command copied by the webpage.
- Analyse the downloaded PowerShell script without executing it.
- Identify the encoded data and custom decoding function.
- Reconstruct the XOR key from the available information.
- Understand the repeating-key XOR decryption process.
- Recover the information required by the challenge.

---

## 3. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Browser Developer Tools | Inspecting webpage behaviour |
| HTML | Examining webpage structure |
| CSS | Investigating hidden or unusual comments |
| JavaScript | Analysing clipboard-related functionality |
| PowerShell | Inspecting suspicious script contents |
| Base64 | Decoding encoded values |
| Python | Understanding repeating-key XOR |
| Static Analysis | Investigating scripts without executing them |

---

## 4. Initial File Examination

I started by extracting the provided ZIP archive and examining its contents.

The archive contained multiple files associated with the webpage and its verification mechanism.

The important files included:

- An HTML file.
- A CSS file.
- A PowerShell script.
- An analyst note.

The first objective was to understand how these files interacted with one another.

Rather than immediately opening or executing the PowerShell script, I began by examining the webpage files to understand the behaviour presented to the user.

This helped establish the connection between the fake verification interface and the suspicious script.

---

## 5. Analysing the Fake Verification Page

### 5.1 Examining index.html

I opened `index.html` and examined its structure.

The webpage was designed to imitate a Cloudflare human-verification screen.

Cloudflare verification interfaces are commonly associated with checking whether a visitor is a legitimate user rather than an automated bot.

However, the presence of a familiar verification interface does not automatically establish that a webpage is legitimate.

During the investigation, I focused on understanding what happened when the user interacted with the verification checkbox.

### 5.2 Identifying Suspicious JavaScript Behaviour

While examining the page, I discovered that clicking the verification checkbox triggered JavaScript functionality that silently copied a PowerShell command to the clipboard.

This was an important observation because a legitimate verification process should not unexpectedly place an unrelated command into a user's clipboard.

The behaviour indicated a potential social-engineering technique in which the webpage attempted to persuade the user to perform an action involving a command that had been copied without their informed consent.

### 5.3 Understanding Clipboard Manipulation

JavaScript provides clipboard-related functionality that can be used to copy text.

For example, modern browsers support the Clipboard API:

```javascript
navigator.clipboard.writeText("Example text");
```

This illustrative example demonstrates how webpage content can request that text be copied to the clipboard.

In a suspicious webpage, clipboard manipulation can be used to place commands or other content where users may unknowingly paste them into a terminal.

This makes unexpected clipboard changes an important indicator during webpage investigation.

---

## 6. Investigating the PowerShell Command

After identifying the clipboard-related behaviour, I examined the PowerShell command that the webpage attempted to copy.

Further inspection revealed that the command downloaded and executed another script named:

`Verification_Tool.ps1`

This was a particularly important finding.

The verification interface was not simply checking whether the visitor was human. Its JavaScript was associated with a command that could retrieve and execute an additional script.

### Security Observation

Downloading and executing remote scripts without verifying their source and contents can expose a system to significant security risks.

For this reason, I did not execute the suspicious command.

Instead, I focused on understanding the downloaded script through static analysis.

---

## 7. Static Analysis of Verification_Tool.ps1

Static analysis involves examining a file's contents without executing it.

This approach is especially useful when investigating potentially malicious scripts.

I opened `Verification_Tool.ps1` as text and examined its variables and functions.

During this examination, I identified two particularly interesting components:

- An encrypted variable named `$encData`.
- A function named `b7_x`.

These components provided clues about the script's data-processing mechanism.

The function appeared to handle the decoding of Base64 data and the application of XOR-based decryption.

This suggested that the script contained an encoded or encrypted payload that required additional analysis.

---

## 8. Investigating the b7_x Function

The function `b7_x` was responsible for processing the encoded information.

Its behaviour involved two important operations:

1. Base64 decoding.
2. XOR-based decryption.

Understanding these operations was necessary to determine how the encrypted information could be reconstructed.

### 8.1 Base64 Decoding

Base64 is an encoding mechanism used to represent binary information using printable characters.

It is important to distinguish encoding from encryption.

Base64 does not provide confidentiality because its contents can be decoded without a secret key.

During this investigation, Base64 encoding was used to represent intermediate values involved in the script's data-processing mechanism.

### 8.2 XOR Decryption

XOR is a bitwise operation that can be reversed by applying the same key again.

Its important mathematical property is:

`(A XOR K) XOR K = A`

Where:

- `A` represents the original data.
- `K` represents the XOR key.

The script used a repeating-key XOR mechanism, meaning that the key was applied repeatedly across the encrypted data.

Understanding this operation was essential to analysing the encrypted variable.

---

## 9. Extracting the XOR Key

One of the most important discoveries during the investigation involved identifying two Base64-encoded values.

### 9.1 Value Extracted from the CSS

While examining the CSS file, I identified a comment containing the following field:

`x-content-hash`

The associated Base64 value was:

`YTc2NQ==`

After decoding, the resulting value was:

`a765`

### 9.2 Value Found in the PowerShell Script

Another Base64-encoded value was identified within the PowerShell script:

`NGNlYw==`

Decoding this value produced:

`4cec`

### 9.3 Reconstructing the Key

The two decoded values were combined in the same order used by the script.

The resulting hexadecimal XOR key was:

`4ceca765`

This was an important step because it established the key required to understand the repeating-key XOR transformation.

The investigation demonstrated why examining multiple files together can be useful when analysing a suspicious application.

Information that initially appears unrelated may form part of a larger decoding mechanism.

---

## 10. Understanding Repeating-Key XOR

Repeating-key XOR is a simple symmetric transformation in which the bytes of a key are repeatedly applied to the bytes of the input data.

For example, if the key contains four bytes:

`K0 K1 K2 K3`

The key is reused when processing additional data:

`K0 K1 K2 K3 K0 K1 K2 K3 ...`

Each input byte is XORed with the corresponding key byte.

The encryption operation can be represented as:

`C[i] = P[i] XOR K[i mod n]`

Where:

- `C[i]` = Encrypted byte.
- `P[i]` = Original byte.
- `K` = XOR key.
- `n` = Length of the key.
- `i` = Current byte position.

Since XOR is reversible, the same operation can be used to recover the original data:

`P[i] = C[i] XOR K[i mod n]`

This property makes repeating-key XOR straightforward to implement and analyse.

---

## 11. Python Demonstration of Repeating-Key XOR

The following example demonstrates the repeating-key XOR operation independently.

It uses illustrative data and does not contain the original challenge payload.

```python
def repeating_xor(data, key):

    if not key:
        raise ValueError("Key cannot be empty")

    result = bytearray()

    for i, byte in enumerate(data):
        key_byte = key[i % len(key)]
        result.append(byte ^ key_byte)

    return bytes(result)


# Illustrative input
sample_data = b"Hello World"

# Example key
sample_key = bytes.fromhex("4ceca765")

# Apply XOR transformation
encrypted = repeating_xor(sample_data, sample_key)

# Apply XOR again to recover original data
recovered = repeating_xor(encrypted, sample_key)

print("Original:", sample_data)
print("Recovered:", recovered)

assert recovered == sample_data
```

### Code Explanation

1. The function accepts the input data and XOR key.
2. It checks that the key is not empty.
3. Each input byte is processed individually.
4. The modulo operator repeats the key when necessary.
5. XOR is applied between the data byte and the corresponding key byte.
6. The transformed bytes are returned.

Applying the same operation with the same key restores the original input.

The demonstration illustrates the mathematical property used in repeating-key XOR analysis.

---

## 12. Analysing the Encrypted Payload

After understanding the key-generation process, I examined the encrypted variable named `$encData`.

The script stored the encrypted information in a Base64-encoded representation.

The investigation involved understanding the sequence of transformations required to recover the underlying data.

The documented process was:

1. Identify the encrypted variable.
2. Understand the decoding function.
3. Decode the Base64 representation.
4. Reconstruct the XOR key from the two decoded values.
5. Apply the repeating-key XOR operation.
6. Examine the resulting data as part of static analysis.

The decrypted output contained the information required by the challenge.

The original payload and competition flag are intentionally not reproduced in this write-up.

---

## 13. Complete Investigation Workflow

The overall investigation can be summarised through the following sequence:

1. Extract the provided ZIP archive.
2. Examine the HTML, CSS, PowerShell script and analyst note.
3. Open `index.html`.
4. Identify the fake Cloudflare verification interface.
5. Inspect the JavaScript associated with the verification checkbox.
6. Discover the clipboard-based PowerShell command.
7. Examine the command and identify `Verification_Tool.ps1

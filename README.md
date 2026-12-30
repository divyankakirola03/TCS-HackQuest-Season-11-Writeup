<p align="center">
  <img src="assets/hackquest-banner.png"
       alt="TCS HackQuest Season 11 Round 1 Write-ups"
       width="100%">
</p>
# TCS HackQuest Season 11 — Round 1 Write-ups

**Cybersecurity | Digital Forensics | Reverse Engineering | Web Security | Cryptographic Analysis**

A technical documentation repository showcasing my problem-solving approach, cybersecurity investigations and technical learnings from **TCS HackQuest Season 11 — Round 1**.

---

## About the Repository

This repository documents my participation in TCS HackQuest Season 11, a cybersecurity competition that challenges participants to apply their technical knowledge and analytical skills to practical security problems.

During Round 1, I worked on nine challenges covering different areas of cybersecurity, including digital forensics, cryptographic analysis, reverse engineering, web security, JavaScript investigation and suspicious script analysis.

Rather than documenting only the final outcomes, I have structured these write-ups around the investigation process, technical concepts, tools used, observations and lessons learned.

The purpose of this repository is to:

- Document my cybersecurity problem-solving journey.
- Explain the technical concepts involved in different challenges.
- Share investigation methodologies and practical learnings.
- Build a reference for students and cybersecurity enthusiasts.
- Maintain a structured record of my competition experience.

---

## Competition Overview

| Detail | Information |
|---|---|
| Competition | TCS HackQuest Season 11 |
| Round | Round 1 |
| Qualification Status | Qualified for Round 2 |
| Challenges Solved | 9 |
| Total Score | 1900 |
| Documentation | 9 Technical Write-ups |

---

## Challenge Index

Each challenge has its own dedicated Markdown document containing its investigation methodology and relevant technical explanations.

### 01. Identity Leak

**Domain:** Digital Forensics | Certificate Analysis

Investigating an X.509 certificate to identify unusual information embedded within certificate extensions.

**Concepts explored:**
- PEM file structure
- X.509 certificates
- OpenSSL certificate inspection
- Netscape Comment extension
- Base64 decoding

[Read Identity Leak Write-up →](Round-1/Identity-Leak.md)

### 02. Blank Signature

**Domain:** Web Security | Signature Validation

Exploring signature-validation mechanisms and understanding the security implications of improperly handled empty or missing signature values.

**Concepts explored:**
- Digital signatures
- Public-key cryptography
- Signature verification
- Input validation
- Secure application development

[Read Blank Signature Write-up →](Round-1/Blank-Signature.md)

### 03. Spin Your Luck

**Domain:** Web Security | JavaScript Analysis

Investigating an interactive web application through browser Developer Tools and examining its client-side behaviour.

**Concepts explored:**
- JavaScript debugging
- Browser Developer Tools
- Application variables and functions
- Cookies
- Local Storage and Session Storage
- Client-side application logic

[Read Spin Your Luck Write-up →](Round-1/Spin-Your-Luck.md)

### 04. Murphy's Echoes

**Domain:** Digital Investigation | Evidence Analysis

Exploring structured investigation techniques, examining available clues and understanding how information can be correlated during a digital investigation.

**Concepts explored:**
- Evidence examination
- Pattern recognition
- Information correlation
- Analytical reasoning
- Investigation methodology

[Read Murphy's Echoes Write-up →](Round-1/Murphys-Echoes.md)

### 05. The Forgotten Agent

**Domain:** Information Analysis | Digital Investigation

Investigating available information and understanding the role of identifiers and structured data in reconstructing relevant findings.

**Concepts explored:**
- Identifier analysis
- Structured data
- Information correlation
- Pattern identification
- Evidence-based investigation

[Read The Forgotten Agent Write-up →](Round-1/The-Forgotten-Agent.md)

### 06. Ink Doesn't Lie

**Domain:** Digital Forensics | Cache Analysis

Examining exported cache information, identifying unusual session-value patterns and investigating keyring-related entries.

**Concepts explored:**
- Cache examination
- Session-related data
- JWT fundamentals
- HMAC and HS256
- Cryptographic key management
- Data sealing

[Read Ink Doesn't Lie Write-up →](Round-1/Ink-Doesnt-Lie.md)

### 07. Cipher Spice

**Domain:** Cryptography | Reverse Engineering

Investigating cryptographic transformations and understanding how encoded or transformed information can be analysed.

**Concepts explored:**
- Cryptographic analysis
- Encoding and decoding
- XOR transformations
- Bitwise operations
- Reverse engineering

[Read Cipher Spice Write-up →](Round-1/Cipher-Spice.md)

### 08. Click Bait

**Domain:** Malware Analysis | Web Security

Investigating a suspicious verification webpage, examining clipboard-related JavaScript behaviour and analysing a PowerShell script through static analysis.

**Concepts explored:**
- HTML and CSS inspection
- JavaScript clipboard manipulation
- PowerShell static analysis
- Base64 decoding
- Repeating-key XOR
- Suspicious script investigation

[Read Click Bait Write-up →](Round-1/Click-Bait.md)

### 09. Built Different

**Domain:** Digital Forensics | Image Analysis

Examining a JPG image and exploring how metadata and steganographic techniques can be relevant during image-based forensic investigations.

**Concepts explored:**
- Image forensics
- EXIF metadata
- Image file structure
- Steganography fundamentals
- Metadata examination

[Read Built Different Write-up →](Round-1/Built-Different.md)

---

## Technical Skills and Concepts

The competition provided practical exposure to several cybersecurity areas.

### Digital Forensics
- X.509 certificate examination
- PEM file inspection
- Image metadata analysis
- EXIF information
- Cache investigation
- Evidence examination

### Cryptography
- Base64 encoding and decoding
- XOR-based transformations
- Repeating-key XOR
- HMAC
- HS256 fundamentals
- Digital signature verification

### Web Application Security
- JavaScript analysis
- Browser Developer Tools
- Client-side logic investigation
- Input validation
- Clipboard manipulation analysis
- Browser storage mechanisms

### Malware and Script Analysis
- PowerShell script inspection
- Static malware analysis
- Suspicious webpage investigation
- Encoded payload analysis
- Script behaviour examination

### Reverse Engineering
- Binary inspection
- Function analysis
- Disassembly concepts
- Bitwise operations
- Understanding custom data transformations

---

## Tools and Technologies

| Tool / Technology | Application |
|---|---|
| Python | Scripting and data analysis |
| OpenSSL | Certificate inspection |
| JavaScript | Client-side application analysis |
| PowerShell | Script investigation |
| Browser Developer Tools | Web application debugging |
| Base64 | Encoded-data analysis |
| Git & GitHub | Version control and documentation |

---

## Investigation Methodology

Across the documented challenges, I followed a structured problem-solving approach:

1. **Initial Examination:** Understand the challenge description and available artefacts.
2. **Information Collection:** Identify relevant files, application components and clues.
3. **Technical Analysis:** Examine the underlying data, scripts, metadata or application behaviour.
4. **Pattern Identification:** Look for unusual values, structures and relationships.
5. **Investigation:** Apply relevant technical concepts and tools to analyse the findings.
6. **Validation:** Verify conclusions using the authorised competition environment.
7. **Documentation:** Record the methodology, observations and technical learnings.

This approach helped me focus on understanding why a particular technique worked instead of relying only on trial and error.

---

## Key Takeaways

Participating in TCS HackQuest Season 11 strengthened my understanding of:

- Analysing unfamiliar digital artefacts.
- Investigating suspicious application behaviour.
- Understanding cryptographic transformations.
- Examining certificates, metadata and structured information.
- Performing static analysis of suspicious scripts.
- Identifying potential weaknesses in application logic.
- Applying systematic problem-solving techniques.
- Communicating technical findings through structured documentation.

---

## Repository Structure

```text
TCS-HackQuest-Season-11-Writeup/
│
├── README.md
│
└── Round-1/
    ├── Identity-Leak.md
    ├── Blank-Signature.md
    ├── Spin-Your-Luck.md
    ├── Murphys-Echoes.md
    ├── The-Forgotten-Agent.md
    ├── Ink-Doesnt-Lie.md
    ├── Cipher-Spice.md
    ├── Click-Bait.md
    └── Built-Different.md
```

---

## Author

**Divyanka Kirola**

B.Tech — Computer Science & Engineering (Cyber Security)

- GitHub: [@divyankakirola03](https://github.com/divyankakirola03)

---

## Disclaimer

This repository is intended for educational and knowledge-sharing purposes.

The write-ups focus on cybersecurity concepts, investigation methodologies and technical learnings. Original competition flags, private keys, sensitive session information and restricted challenge artefacts are intentionally excluded.

All security testing and demonstrations should be performed only in authorised environments.

---

**Learning through challenges. Understanding through investigation. Growing through cybersecurity.**

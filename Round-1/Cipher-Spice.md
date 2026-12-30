# Cipher Spice — Reverse Engineering a Custom Byte Transformation

## 1. Challenge Overview

**Challenge Category:** Reverse Engineering / Binary Analysis

**Challenge Name:** Cipher Spice

**Difficulty:** Not specified

Cipher Spice was a reverse-engineering challenge that required analysing a provided executable to understand its internal input-validation mechanism.

The program implemented a custom transformation algorithm that modified input characters using bitwise operations before comparing the transformed data against a predefined byte sequence.

Rather than relying on random inputs or attempting to guess the expected value, the objective was to reverse-engineer the underlying transformation logic and understand how the original input could be reconstructed.

The investigation focused on identifying important functions, examining the executable's disassembled instructions, understanding the byte-level transformations and reversing the operations.

---

## 2. Objective

The primary objectives of this challenge were:

- Examine the provided executable and understand its input-processing mechanism.
- Identify the functions responsible for transforming input characters.
- Understand the custom XOR and bitwise rotation operations.
- Locate the predefined transformed byte sequence.
- Reverse the transformation algorithm to understand how the original input could be recovered.

---

## 3. Tools and Techniques Used

The following techniques were used during the investigation:

| Tool / Technique | Purpose |
|---|---|
| Binary Analysis | Examining the executable's structure and contents |
| Static Analysis | Investigating program behaviour without executing unknown code unnecessarily |
| Disassembly | Understanding the instructions and transformation logic |
| String Analysis | Identifying interesting strings and symbols |
| XOR Analysis | Understanding the bitwise transformation |
| Bitwise Rotation | Analysing the custom byte manipulation |
| Reverse Engineering | Reconstructing the original transformation process |

---

## 4. Initial Binary Analysis

I started by examining the provided executable to understand how the program accepted input and performed its validation process.

The initial investigation focused on identifying:

- Interesting strings and symbols.
- Functions related to input processing.
- Possible transformation or encryption routines.
- Data structures containing predefined comparison values.

During this process, two particularly interesting function names were identified:

1. `rotate_left`
2. `spice_cipher`

These functions provided important clues about the program's internal transformation mechanism.

The function names suggested that the executable was using bitwise rotation and a custom cipher-like operation to modify the input before validation.

---

## 5. Understanding the Transformation Mechanism

Further examination of the disassembled code revealed that the program applied two operations to each input character.

### 5.1 XOR Operation

The first operation involved XORing each input character with the hexadecimal constant `0x19`.

XOR stands for Exclusive OR. It is a bitwise logical operation that compares two binary values.

Its output follows these rules:

| Input A | Input B | Output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

The important property of XOR is that applying the same value twice restores the original value.

Mathematically:

`(P XOR K) XOR K = P`

Where:

- `P` represents the original input byte.
- `K` represents the XOR key.
- `0x19` is the hexadecimal XOR constant used in this challenge.

This property becomes useful when reversing the transformation.

### 5.2 Left Bitwise Rotation

After the XOR operation, the resulting byte was rotated left by three positions.

A bitwise rotation differs from a normal bitwise shift.

In a left rotation, the bits that move beyond the most significant position are reintroduced at the least significant positions.

For an 8-bit value, the operation can be represented as:

`ROL8(x, 3)`

Where:

- `x` is the byte being transformed.
- `ROL8` represents an 8-bit left rotation.
- `3` represents the number of rotation positions.

**Illustrative example:**

Original byte:

`10110010`

After rotating left by 3 positions:

`10010101`

This operation preserves all eight bits while changing their positions.

---

## 6. Mathematical Representation of the Algorithm

After analysing the transformation logic, the forward operation could be represented as:

`C = ROL8(P XOR 0x19, 3)`

Where:

- `P` = Original input byte.
- `C` = Transformed output byte.
- `ROL8` = 8-bit left rotation by three positions.
- `XOR` = Bitwise Exclusive OR operation.

The program applied this transformation to the input characters before comparing the result against its predefined target data.

### 6.1 Understanding the Inverse Transformation

The most important part of the investigation was understanding how to reverse the operations.

The forward transformation consisted of two operations:

1. XOR the original byte with `0x19`.
2. Rotate the resulting byte left by three positions.

To reverse this process, the operations must be applied in the opposite order.

Therefore:

**Step 1: Reverse the rotation**

Apply a right rotation by three positions.

`X = ROR8(C, 3)`

**Step 2: Reverse the XOR operation**

XOR the resulting byte with the same constant.

`P = X XOR 0x19`

Combining both operations gives:

`P = ROR8(C, 3) XOR 0x19`

This is the inverse transformation used to understand how the original input could be reconstructed from the transformed bytes.

---

## 7. Python Implementation of the Transformation

The following Python example demonstrates the forward and inverse operations independently.

```python
def rol8(value, shift):
    """Perform an 8-bit left rotation."""
    value &= 0xFF
    shift %= 8

    return (
        (value << shift) |
        (value >> (8 - shift))
    ) & 0xFF

def ror8(value, shift):
    """Perform an 8-bit right rotation."""
    value &= 0xFF
    shift %= 8

    return (
        (value >> shift) |
        (value << (8 - shift))
    ) & 0xFF

def encrypt_byte(value):
    """Apply the forward transformation."""
    value ^= 0x19
    value = rol8(value, 3)

    return value

def decrypt_byte(value):
    """Reverse the transformation."""
    value = ror8(value, 3)
    value ^= 0x19

    return value

# Demonstration using an arbitrary byte
original = 0x41

encrypted = encrypt_byte(original)
recovered = decrypt_byte(encrypted)

print("Original:", hex(original))
print("Transformed:", hex(encrypted))
print("Recovered:", hex(recovered))

assert recovered == original
```

### Code Explanation

- `rol8()` performs an 8-bit circular left rotation.
- `ror8()` performs an 8-bit circular right rotation.
- `encrypt_byte()` applies XOR followed by left rotation.
- `decrypt_byte()` reverses the operations in the correct order.
- The assertion checks whether the original byte is successfully recovered.

**Note:** This is a standalone demonstration of the transformation described in the investigation. It does not contain the original challenge's target bytes or reproduce the complete challenge solution.

---

## 8. Identifying the Target Data

During the binary investigation, another important component was identified:

`TARGET_BYTES`

This array contained the transformed bytes used by the executable during its input-validation process.

The existence of this array helped establish the relationship between the input transformation mechanism and the program's comparison logic.

Instead of treating the executable as a black box, analysing the transformation functions and target data provided a clearer understanding of the validation process.

The combination of function analysis and byte-level transformation analysis was essential to understanding the challenge.

---

## 9. Reverse Engineering Approach

The overall investigation can be summarised through the following workflow:

1. Examine the provided executable.
2. Identify interesting strings, symbols and functions.
3. Locate `rotate_left` and `spice_cipher`.
4. Inspect the disassembled instructions.
5. Identify the XOR constant `0x19`.
6. Determine the 3-bit left rotation.
7. Locate the `TARGET_BYTES` array.
8. Derive the inverse transformation.
9. Understand how the original characters can be reconstructed.
10. Validate the mathematical transformation using an independent Python implementation.

This systematic approach helped avoid unnecessary guessing and focused the investigation on understanding the actual program logic.

---

## 10. Challenges and Observations

Some important observations during the investigation included:

- Function names provided useful initial clues about the transformation mechanism.
- Understanding the difference between bitwise shifting and bitwise rotation was important.
- XOR is reversible when the same key is applied again.
- Inverse operations must be performed in the reverse order of the original transformation.
- Analysing the target byte array helped explain how transformed input was compared during validation.

---

## 11. Key Learnings

This challenge provided practical exposure to several important reverse-engineering concepts.

**Binary Analysis:** Understanding how to inspect executable files and identify interesting functions.

**Bitwise Operations:** Understanding XOR, hexadecimal constants and byte-level manipulation.

**Circular Rotation:** Learning how bits can be rotated without losing information.

**Algorithm Reversal:** Understanding how to derive inverse operations from a custom transformation.

**Python Programming:** Implementing bitwise operations and verifying their reversibility through a standalone example.

**Analytical Problem Solving:** Using program behaviour and disassembled logic instead of relying on random input attempts.

---

## 12. Conclusion

Cipher Spice was an interesting exercise in understanding custom byte transformations through reverse engineering.

The challenge demonstrated how a relatively simple combination of XOR and circular bit rotation can be used to create a custom input-validation mechanism.

By identifying the important functions, examining the disassembled instructions and deriving the inverse transformation, I developed a better understanding of how compiled programs process and validate input.

The most valuable takeaway was learning to approach reverse-engineering problems systematically: understand the underlying logic first, derive the mathematical operations, and then verify the results through independent implementation.

---

**Disclaimer:** This write-up documents the technical concepts and investigation methodology learned during the challenge. Original competition flags, challenge-specific target values and restricted materials are intentionally excluded.

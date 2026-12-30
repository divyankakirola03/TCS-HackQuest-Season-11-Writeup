# Cipher Spice

## Challenge Overview

Cipher Spice was a reverse-engineering challenge
that involved analysing an executable to understand
its custom character transformation mechanism.

## Objective

The objective was to understand the transformation
applied to the input and reverse the operations
to reconstruct the original data.

## Tools and Techniques

- Static Binary Analysis
- Disassembly
- XOR Operations
- Bitwise Rotation
- Reverse Engineering

## Investigation Process

### 1. Initial Binary Analysis

I started by examining the provided executable
to understand how the program processed input
and performed validation.

### 2. Identifying Important Functions

During binary analysis, I identified two
interesting functions:

- `rotate_left`
- `spice_cipher`

These functions indicated that the program
used a custom transformation mechanism.

### 3. Understanding the Encryption Logic

Further examination of the disassembled code
revealed two operations:

- XOR with the hexadecimal constant `0x19`
- Left rotation by 3 bits

### 4. Identifying the Target Data

I located an array named `TARGET_BYTES`
containing the transformed bytes used by
the application for comparison.

### 5. Reversing the Transformation

Instead of guessing the original input,
I analysed the inverse operations.

The reverse process involved:

1. Applying a right rotation by 3 bits.
2. Applying XOR with `0x19`.
3. Reconstructing the original characters.

## Algorithm Explanation

The forward transformation can be represented as:

C = ROL8(P XOR 0x19, 3)

Where:

- P = Original input byte
- C = Transformed byte
- ROL8 = 8-bit left rotation
- XOR = Bitwise exclusive OR

The reverse transformation is:

P = ROR8(C, 3) XOR 0x19

Where ROR8 represents an 8-bit right rotation.

## Key Learnings

- Understanding custom binary transformations.
- Analysing executable functions.
- Working with XOR and bitwise operations.
- Applying inverse operations in reverse engineering.
- Understanding how compiled programs validate input.

## Conclusion

This challenge provided practical exposure
to binary analysis and reverse engineering.

It demonstrated how understanding the underlying
transformation logic can help reverse custom
encryption and validation mechanisms.

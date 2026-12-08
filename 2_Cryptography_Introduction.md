\clearpage
# Cryptography Introduction

## Overview

Alice and Bob want to communicate. Eve is a passive attacker who can eavesdrop. Mallory is an active attacker who tries to hamper communication, modify messages, or impersonate Alice or Bob.

## Definitions

- **Cryptology**: The study of both cryptography and cryptanalysis.
- **Cryptography**: The study of mathematical techniques to enforce security properties (Confidentiality, Integrity, Authenticity).
- **Cryptanalysis**: 

    - The study of how to break cryptographic systems.
    - Relies on the nature of the algorithm and some known information about the plaintext/ciphertext.
- **Brute-Force Attack**: Try every possible key on the ciphertext until a legible plaintext is obtained.


### Cryptographic Concepts

**Key**: A secret value that helps secure messages.

In symmetric key cryptography, both parties use the same key, so an external observer cannot distinguish who sent the message by examining the key alone (both Alice and Bob add their authentication using the same key).

**MACs (Message Authentication Codes)**: Provide integrity and authenticity. Alice uses the shared secret to generate the MAC, and Bob uses the same key to verify the MAC.

In asymmetric key scenarios, digital signatures are used. Alice signs her message with a private key, and Bob can verify it with her public key. Asymmetric keys are generated in pairs.

### Historical Context

**Caesar Cipher**: Shift every letter by n letters.

**Enigma**: Used in World War II.

- British acquired a working Enigma machine
- Polish mathematicians helped with cryptanalysis
- Sheer human determination helped break the machine

### Kerckhoff's Principle

Assume that the attacker knows everything about the system and all its flaws and source code. Therefore, we assume that Eve and Mallory know both the encryption and decryption algorithms.

## Threat Models

1. **Known Ciphertext Attack**: Eve intercepted a single message and wants to decrypt it.

2. **Known Plaintext Attack**: Eve partially knows the plaintext and has captured the corresponding ciphertext.

3. **Replay Attack**: Eve captures an encrypted message (e.g., one that sends money from Alice to Bob), then replays that message multiple times without knowing its content.

4. **Chosen Plaintext Attack**: Eve provides an arbitrary plaintext to the encryption system (to Alice) and intercepts the output. She now knows the corresponding ciphertext. Later, when Alice sends something to Bob, Eve can intercept it and analyze what the intended plaintext would be.

5. **Chosen Ciphertext Attack**: Eve can trick Bob to decrypt some ciphertexts. With this information, Eve tries to figure out the decryption process and decrypt other ciphertexts sent to Bob by Alice.

6. **Chosen Plaintext/Ciphertext Model**: Eve can trick Alice to encrypt given plaintexts and trick Bob to decrypt other ciphertexts to analyze the encryption and decryption processes. Using this information, Eve can decrypt other ciphertexts that Alice sent to Bob. This is nontrivial because Eve cannot trick Alice to send the ciphertext of a given plaintext to Bob.

**Note**: 

- The Chosen Plaintext/Ciphertext (CP/C) attack is the most serious threat model.
- Any deterministic encryption algorithm is vulnerable to CPA attack. Hence we use Nonce and IVs.

## Security Properties

### Unconditional Security

An encryption scheme is unconditionally secure if the ciphertext reveals no information to uniquely determine the corresponding plaintext, regardless of the length of ciphertext available.

### Computational Security

Encryption algorithms should meet at least one of the following criteria:

1. The cost of breaking the ciphertext exceeds the value of the encrypted information.
2. The time taken to decrypt the ciphertext exceeds the lifetime of the information.

If at least one criterion is met, the encryption scheme is called computationally secure.

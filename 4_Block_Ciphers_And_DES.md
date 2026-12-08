\clearpage
# Block Ciphers and DES

## Stream Ciphers

A stream cipher encrypts data one bit at a time.

**Features**:

- Employs XOR and initialization vectors
- Susceptible to key reuse attack:
  
  If $C_1 = M_1 \oplus K$ and $C_2 = M_2 \oplus K$, then $C_1 \oplus C_2 = M_1 \oplus M_2$ reveals interesting information. Using a known plaintext attack, we can compute $C_2 \oplus M_2 = K$.
  
  To prevent this, use an IV (initialization vector) with the key.

- Susceptible to bit flip attack:
  
  If the adversary knows part of a message, that part can be flipped.
  
  If $C_i = P_i \oplus K_i$ and $P_i' = P_i \oplus A_i$, then:
  
  $$C_i' = P_i' \oplus K_i = P_i \oplus A_i \oplus K_i = C_i \oplus A_i$$

## Block Ciphers

A block cipher treats a block of plaintext as a whole and produces a cipher block of equal length.

In a block cipher, a plaintext of $n$ bits is used with a key to produce an output block of $n$ bits. This process must be reversible (for decryption) and produce unique outputs.

There are $2^n$ possible plaintext blocks and $2^n$ possible ciphertexts. Since the process must be reversible, the total number of possible transformations is $2^n !$ (all bijections between these sets).

This is an ideal block cipher.

### Practical Considerations

For small $n \leq 5$, a block cipher is equivalent to a substitution cipher. Given many ciphertexts, the mapping is easily determined.

For very large $n$, the mapping becomes impractical to store. The mapping would be the key, stored as concatenation of all entries:

```
00 -> 10
01 -> 01
10 -> 11
11 -> 00
```

Key: `10011100` (requires $2 \times 2^2$ bits)

For an n-bit block, the key size would be $n \times 2^n$, which is prohibitively large; even for a 64-bit block.

### Solution: Product Ciphers

We can achieve good security by chaining two or more smaller ciphers (called a product cipher) rather than using one large cipher.

We use a k-bit key and an n-bit block length, allowing $2^k$ possible transformations.

The keys do not store the permutation; instead, they parametrize an algorithm that computes the permutation.

Thus, we have a function 
$$E_k : \{0,1\}^n \rightarrow \{0,1\}^n$$.

### Confusion and Diffusion

Block ciphers combine two operations:

1. **Substitution**: Each plaintext element is replaced by a ciphertext element.
2. **Permutation**: A sequence of plaintext elements is replaced by a permutation of that sequence.

These operations provide:

- **Diffusion**: Each plaintext bit affects many ciphertext bits. Equivalently, each ciphertext bit is computed from many plaintext bits.

    Note: Permutation alone is not diffusion, as the statistical properties of text do not change with permutation.

- **Confusion**: The relationship between ciphertext and key is as complicated as possible. Changing one bit of the key should affect many bits in the ciphertext. Ciphertext statistics should not allow the attacker to determine the key. This is achieved through complex substitutions.

## Feistel Cipher

The Feistel cipher structure provides an efficient way to design block ciphers.

**Input**: Plaintext of length $2w$ bits and key $K$

The plaintext block is divided into two halves, $L_0$ and $R_0$:

$$P = L_0 R_0$$

**Number of rounds**: $n$

### Encryption

For round $i$, the input is $L_{i-1}$, $R_{i-1}$, and subkey $K_i$ (derived from $K$). The subkeys $K_i$ are different from each other and from $K$.

Each round performs:

- On the left half: substitution via XOR with the output of the round function $F_{K_i}$ applied to the right half
- Swap the two halves (permutation)

$$R_i = F_{K_i}(R_{i-1}) \oplus L_{i-1}$$

$$L_i = R_{i-1}$$

After $n$ rounds, set $L_{n+1} = R_n$ and $R_{n+1} = L_n$:

$$C = L_{n+1} R_{n+1}$$

### Decryption

Apply the same process, but use keys in reverse order: $K_n, K_{n-1}, \ldots, K_1$.

The input is the ciphertext and the output is the plaintext.

This also, does not require the round function $F$ to be reversible.

### Invariant

The output of the $i$-th encryption round is the same as the output of the $(n-i)$-th decryption round.

### Features

1. **Larger block size**: More secure (ceteris paribus), but reduced encryption/decryption speed. Security increases due to diffusion.
2. **Larger key size**: More security, but decreased encryption/decryption speed. Increased confusion and reduced brute-force attack risk.
3. **More rounds**: More secure. More time.
4. **Complex subkey and round function**: Stronger cipher.

## Data Encryption Standard/Algorithm (DES/A)

**Key size**: 64 bits (8 bits are parity or arbitrarily set; only 56 bits are actually used)

**Block size**: 64 bits

**Structure**: 16-round Feistel cipher

### Encryption

1. Input goes through an initial permutation. The 64-bit block is split into two 32-bit halves: $L_0$ and $R_0$.

2. **16 Feistel Rounds**:
   
   For round $i$ from 1 to 16:
   
   $$L_i = R_{i-1}$$
   
   $$R_i = L_{i-1} \oplus F(R_{i-1}, K_i)$$
   
   After round 16, the halves are swapped to get: $R_{16}, L_{16}$

3. Inverse permutation is applied to obtain the ciphertext.

### Subkey Generation

- Involves left circular shifts depending on the round number and compression permutations
- Result: 16 different 48-bit subkeys $K_i$

### Round Function $F(R, K_i)$

1. **E box**: Expand 32 bits to 48 bits
2. **XOR with subkey**: $E(R) \oplus K_i$
3. **S box**: Non-linear step (divide into 8 groups of 6 bits. Each group goes into a different S-box, which outputs 4 bits). Result: 32 bits.
4. **P box**: Permute these 32 bits. This is the output.

### Decryption

Pass the ciphertext and apply keys in reverse order.

### Strength

With 56-bit keys, there are $2^{56}$ possible keys. However, DES has been brute-forced.

## Multiple DES

### Double DES

Let $C = E_{K_1}(E_{K_2}(P))$ with two different keys. Then $P = D_{K_2}(D_{K_1}(C))$, resulting in a key length of 112 bits.

Double DES is not equivalent to single DES. If it were, then for all $K_1, K_2$, there would exist a key $K$ such that $E_{K_1}(E_{K_2}(P)) = E_K(P)$. However, the DES function is not closed under composition (proven).

#### Meet-in-the-Middle Attack

This technique works for any block cipher and is a known plaintext attack.

Given a known pair $(P, C)$:

1. Encrypt $P$ for all $2^{56}$ possible $K_2$ values
2. Decrypt $C$ for all $2^{56}$ possible $K_1$ values
3. Find a match: If $E(K_2, P) = D(K_1, C)$, then $C = E(K_1, E(K_2, P))$
4. Test this $(K_1, K_2)$ pair against another $(P', C')$ pair. If it works, both keys are found.

### Triple DES

Three keys can be used with triple encryption, or two keys can be used with encrypt-decrypt-encrypt.

**Option 1** (three keys):
$$C = E_{K_1}(E_{K_2}(E_{K_3}(P)))$$

**Option 2** (two keys):
$$C = E_{K_1}(D_{K_2}(E_{K_1}(P)))$$

Three keys use a 168-bit key, which is too long. With two keys (112 bits), the meet-in-the-middle attack would require $2^{112}$ operations, which is computationally infeasible.

## Advanced Encryption Standard (AES)

- **Original name**: Rijndael
- **Type**: Substitution-Permutation network; Not a Feistel cipher.
- **Key sizes**: 128, 192, 256 bits
- **Block size**: 128 bits
- **Rounds**: Depends on the number of bits in the key.

## Modes of Operation

When plaintext size exceeds block size $b$, the plaintext is broken into $b$-bit blocks.

To encrypt these blocks, we use the following modes:

### ECB: Electronic Codebook

Each block of 128 bits is encoded using the same key. If two plaintexts are the same, their ciphertexts are also the same.

Since blocks are independent, an attacker can reorder them. This is susceptible to CPA. Here, both encryption and decryption are parallel.


**Characteristics**:

- No authenticity, no integrity
- Both encryption and decryption can be parallelized

### CBC: Ciphertext Block Chaining

Ciphertext from previous blocks is used to add randomness to the next block.

**Encryption** (serial):
$$C_j = E(K, [C_{j-1} \oplus P_j])$$

**Decryption** (parallel):
$$P_j = C_{j-1} \oplus D(K, C_j)$$

$C_0$ is a random value called the IV (initialization vector).

**Note**: The IV can be sent as plaintext; it must be known to both sender and receiver but should be random.

## Padding Method **PKCS#7 Padding**

Pad with the character that indicates the number of bytes needed to pad.

Example: `0000000010111333` - Read the last character as `3`, meaning 3 bytes of padding are present.

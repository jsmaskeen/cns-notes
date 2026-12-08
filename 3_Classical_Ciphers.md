\clearpage
# Classical Ciphers

## Caesar Cipher

The Caesar cipher shifts every letter by n positions:

$$E(k, p) = (p + k) \mod 26$$

$$D(k, c) = (c - k) \mod 26$$

## Monoalphabetic Ciphers

Instead of a shift (which allows 25 keys) as in the Caesar cipher, we can generate a permutation of the character space. This allows $26!$ possible keys.

However, monoalphabetic ciphers are prone to frequency analysis attacks, which exploit the frequency of bigrams, trigrams, and words in text for a specific language.

## Polyalphabetic Ciphers

Polyalphabetic ciphers use different monoalphabetic ciphers as we proceed through the plaintext.

Rules:

1. Some rules are the same as monoalphabetic ciphers.
2. A key determines the order in which substitutions occur.

### Vigenère Cipher

The Vigenère cipher uses a Vigenère table with rows and columns labeled A-Z.

Let plaintext $P = p_0 p_1 p_2 \dots p_{n-1}$ and key $K = k_0 k_1 \dots k_{m-1}$, where $m < n$.

The ciphertext $C = c_0, c_1, \dots c_{n-1}$ is calculated as:

$$C = E(K, P) = c_0, c_1, c_2, \dots c_{n-1}$$

where

$$c_i = (p_i + k_{i \bmod m}) \bmod 26$$

To decrypt and get plaintext P from ciphertext C:

$$p_i = (c_i - k_{i \bmod m}) \bmod 26$$

If the ciphertext is long enough, repetitions appear and the key can be determined. To prevent this:

1. Use a non-repeating key that is as long as the message (OTP).
2. Use an autokey system where after the key ends, the plaintext itself is appended as the key.

### Vernam Cipher

The Vernam cipher uses a key as long as the plaintext. The key is a binary string with no statistical relationship to the plaintext.

$$c_i = p_i \oplus k_i$$

However, if there is enough ciphertext, the structure of data can be determined by XORing the ciphertexts.

## One-Time Pad

The one-time pad uses a new random key for each message in the Vernam cipher. The key is as long as the message, so each message has a (probabilistically) unique key.

For a given ciphertext, two or more keys might result in actual plaintext, but the attacker cannot determine which is the correct plaintext.

**Issues**:

1. Obtaining large random keys
2. How to send and protect the key, since it changes with each message

The one-time pad exhibits perfect secrecy.

## Transposition Ciphers

Transposition ciphers perform some form of permutation over the plaintext.

### Scytale Cipher

Used by Spartans. A strip of parchment was wrapped around a rod; the message was written across the rod and read when unwrapped. This gives us the ciphertext. To decode, the receiver should also have the same rod, around which the parchment will be wrapped and read. Here the rod acts as the key.

### Rail Fence Cipher

The text is written in a zigzag pattern with the depth being the key, then read row by row.

**Example**:

- Plaintext: `MEETMEAFTERTHEYOGAPARTY`
- Depth = 2

```
m e m a t r h y g p r y
 e t e f e t e o a a t
```

Ciphertext: `MEMATRHYGPRYETEFETEOAAT`

### Columnar Transposition Cipher

Write the message in a rectangle row by row. Permute the order of columns using the alphabetical position of a key or a numeric key, then read off column by column.

**Example**:

- Plaintext = `MEETMEAFTERTHEYOGAPARTY`
- Key = `alice`

```
a l i c e
          
M E E T M
E A F T E
R T H E Y
O G A P A
R T Y    
```
Permute columns according to the key:

```
a c e i l   
             
M T M E E   
E T E F A   
R E Y H T   
O P A A G   
R     Y T   
```

Ciphertext: `MERORTTEPMEYAEFHAYEATGT`

**Note**: If the rectangle is not perfect, padding can be added or left for the user to figure out.

**Decryption**:

For example, if length = 23 = 5 × 4 + 3, two column will have one character less at the end. Write it out and figure out which column that is. The one that allows readable plaintext is correct.

Example with paddings (extra E and !):

- Ciphertext = `MMEYAEFHAYTTEP!EATGTEEROR`
- Key = `alice`

```
a c e i l
          
M E T E E
M F T A E
E H E T R
Y A P G O
A Y ! T R
```

Rearrange according to key:

```
a l i c e  
            
M E E E T  
M E A F T  
E R T H E  
Y O G A P  
A R T Y !  
```

Plaintext: `MEEETMEAFTERTHEYOGAPARTY!`

**Analysis**: It is easy to break a pure transposition cipher because it has the same character frequencies as the plaintext. Double transposition ciphers have the same frequency but are more difficult to reconstruct.

## Rotor Machines

Rotor machines implement multistage encryption.

A rotor is a cylinder with 26 input and 26 output pins. Each input pin is connected to some output pin, defining the initial configuration. After each keystroke, the cylinder outputs a value and then rotates, defining a new monoalphabetic cipher. After 26 letters of plaintext, the rotor resets. Thus, there are 26 monoalphabetic ciphers in one rotor.

If three rotors are chained such that they rotate like an odometer:

- When the first rotor rotates 26 times, the middle rotor rotates once
- When the middle rotor rotates 26 times, the right rotor rotates once

This means the substitution repeats after $26 \times 26 \times 26 = 17,576$ letters of plaintext.

Rotor machines are a precursor to DES.

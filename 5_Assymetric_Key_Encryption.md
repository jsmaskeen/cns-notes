\clearpage
# Asymmetric Key Encryption

## Number Theory

- An integer $p > 1$ is prime if its only divisors are $\pm 1$ and $\pm p$.
- Any integer $a > 1$ has a unique prime factorization.
- Fermat's Little Theorem: If $p$ is prime and $a$ is a positive integer not divisible by $p$, then:
$$a^{p-1} \equiv 1 \pmod{p}$$
Equivalently:
$$a^p \equiv a \pmod{p}$$
- Two numbers are relatively prime if their GCD is 1.
- Euler's Totient Function: $\phi(n)$ = number of positive integers less than $n$ that are relatively prime to $n$. $\phi(1) = 1$. $\phi(p) = p-1$ for prime $p$.
- For any $n = pq$ where $p$ and $q$ are distinct primes, $\phi(n) = \phi(p) \cdot \phi(q) = (p-1) \times (q-1)$.
- Euler's Theorem: For all $a$ and $n$ which are relatively prime, $a^{\phi(n)} \equiv 1 \pmod{n}$.
- Discrete Logarithm Problem (DLP): Given $y = g^x \pmod{p}$, where $y$, $g$ (with $g < p-1$), and $p$ (prime) are known, it is computationally hard to find $x$. This hardness is the foundation of many asymmetric algorithms.

## Public Key Cryptography

- **MISCONCEPTION:** Public key crypto is *not* inherently more secure than symmetric key crypto with respect to cryptanalysis.
- Security depends on the mathematical hardness of the algorithm and the length of the key.
- Public key crypto is primarily used to share a symmetric key, because there is too much computational overhead for bulk encryption.

## Why Public Key Crypto / Basics

- For symmetric key crypto to work, we need one of the following:
    - Key Distribution Center (KDC); it defeats the decentralized idea of cryptography.
    - Two parties already share a key which they somehow distribute to each other securely.
- Moreover, with symmetric key crypto, a third person cannot know who sent the messages if they see the decrypted messages, because both parties use the same key. Hence there was a need for digital signatures, so that each message can be identified to its sender.
- Asymmetric key encryption relies on:
    - Computational infeasibility to find the decryption key given the encryption key and the details of the algorithm (DLP or Prime Factorization).
    - [RSA] Either of the two keys can be used for encryption, and the other for decryption.
- Applications include: sending small messages, key exchange, and digital signatures (sign the message with private key; the public key can verify it).
- Private key should not be derivable from public key.
- Messages encrypted by Alice's public key should only be decrypted by Alice's private key.


## Diffie-Hellman Key Exchange

This protocol helps two parties exchange a random secret by using ephemeral keys (which are discarded after one use), and Eve cannot figure out what the secret will be.

This relies on a **one-way function**: A function $F(x) = y$ where, given $x$, we can compute $y$, but given $y$, we cannot get $x$ easily. Example: the Discrete Logarithm Problem.

### Algorithm

0. $p$, a very large prime number (2048 bits), and $g$, (2 <= g <= p-2) are public values, either alice or bob could have sent it.
1. Alice generates a secret number $x$
2. Bob generates a secret number $y$
3. Alice sends $x' = g^x \text{ mod } p$ to Bob.
4. Bob sends $y' = g^y \text{ mod } p$ to Alice.
5. Alice now computes $s = (y')^x \text{ mod } p = g^{yx} \text{ mod } p$.
6. Bob now computes $s = (x')^y \text{ mod } p = g^{xy} \text{ mod } p$.

Both Alice and Bob now have a shared secret.

### Analogy: Color Mixing

- **One-way function:** It is easier to mix colors than to separate them.
- Alice chooses secret color **blue** ($b$).
- Bob chooses secret color **red** ($r$).
- Public color: **green** ($g$).
- Bob sends $g + r = e$.
- Alice sends $g + b = f$.
- Bob computes $f + r = g + b + r$.
- Alice computes $e + b = g + r + b$.

Both now have the same secret key. Eve cannot figure it out because she never knows $r$ or $b$.

- DH Key Exchange's hardness relies on the difficulty of the **Discrete Logarithm Problem**.

### Man-in-the-Middle (MitM) Attack

- DH key exchange is secure only against passive attackers. But if Mallory comes between them, she can establish a connection with Alice and with Bob separately. So there will be a secret key $s_1$ between Alice and Mallory, and a secret key $s_2$ between Mallory and Bob.
- Mallory can decrypt messages from either end, read them, modify them, and re-encrypt before sending to the destination. Alice and Bob will never know that their messages are being tampered with.
- DH key exchange does **not** provide integrity or authenticity.

## RSA Public Key Encryption

- Allows encryption and authentication.

### Key Generation

1. Choose two very large prime numbers $p$ and $q$, where $p \ne q$.
2. Compute $n = pq$. Messages sent to Bob will be numbers modulo $n$.
3. Choose $e$, relatively prime to $\phi(n) = (p-1)(q-1)$, for the modular inverse to exist.
4. The **public key** for Bob is: $(n, e)$. This can be seen by everyone.
5. $d$ is the modular inverse of $e \pmod{(p-1)(q-1)}$. i.e., $d$ is a number such that $ed \equiv 1 \pmod{(p-1)(q-1)}$.
6. $(n, d)$ is the **private key** for Bob.

### Encryption

Plaintext $x$ must satisfy $x < n$.
$$
E_{n,e}(x) = x^{e} \pmod{n}
$$

### Decryption

$$
D_{n,d}(y) = y^{d} \pmod{n}
$$

### Why It Works

$$
D_{n,d}(E_{n,e}(x)) = x^{ed} \pmod{n}
$$

By construction, $ed = 1 + k \times (p-1)(q-1)$ for some integer $k$.

So, $ed = 1 + \alpha \times (p-1)$ and $ed = 1 + \beta \times (q-1)$ for some integers $\alpha, \beta$.

Using Fermat's Little Theorem:

$$
x^{ed} \equiv x \pmod{p}
$$

$$
x^{ed} \equiv x \pmod{q}
$$

Hence, by the Chinese Remainder Theorem:
$$
x^{ed} \equiv x \pmod{pq}
$$

### More Details

- Size of $n$ is often 1024 or 2048 bits.
- RSA encrypts plaintext in blocks in the range $[0, n-1]$.
- Security of RSA relies on the fact that **prime factorization is computationally hard**.

### Attacks on RSA

- **Bleichenbacher Attack:**

    - Exploits weaknesses in padding; encryption with small $e$ can be decrypted more easily.
    - $m^e \equiv m^e \pmod{n}$
- **Hastad's Broadcast Attack (Coppersmith's Attack):**

    - A single message $m$ is broadcast to multiple recipients, and the recipients' public keys share the same small exponent $e$, but different $n$.
    - So, $c_i = m^e \pmod{n_i}$. This can lead us to figure out $m$ by the Chinese Remainder Theorem.

        - **Chinese Remainder Theorem:** If divisors ($n_i$) are pairwise coprime, and given the remainders ($c_i$), then we can uniquely determine the remainder of the dividend ($m^e$) modulo the product of divisors ($\prod n_i$).
        - Hence we can get $m^e \pmod{\prod n_i} = m^e$ if we have enough $n_i$s (at least $e$ recipients).
- **Semantic Insecurity (CPA):** RSA is a deterministic encryption algorithm. The same plaintext yields the same ciphertext. Hence, an attacker can encrypt guesses using the public key and compare against the ciphertext. **Solution:** Use padding (e.g., OAEP).
- **Vulnerable to CCA:** RSA is malleable: $E(M_1) \cdot E(M_2) = E(M_1 \cdot M_2) \pmod{n}$.

    - Suppose we have $c = m^e \pmod{n}$. We choose a value $r$ and compute $c' = c \times r^e \pmod{n}$.
    - We send $c'$ to decryption oracle, and we get $m' = mr \pmod{n}$.
    - We can get $m = m' \cdot r^{-1} \pmod{n}$.
- **Side-Channel Attacks:** We can measure time taken/power consumed to deduce the operations involved.
- RSA without padding is insecure, it has no integrity. Even with padding it fails to provide integrity as the attacker can send the malformed ciphertext using the above attacks.

## Digital Signatures

- Provide **integrity, authenticity, and non-repudiation**.
- Same as RSA, but we sign with private key and the message is verifiable (decrypts) with the public key.

    - $\text{signature} = m^d \pmod{n}$ [signing]
    - $m = \text{signature}^e \pmod{n}$ [verifying]

- Often messages are sent as: $E_{n_{\text{bob}}, e_{\text{bob}}}(D_{n_{\text{alice}}, d_{\text{alice}}}(\text{message}))$

    - This allows only Bob to decrypt Alice's message and verify with Alice's public key that the message has been signed by her.
    - Provides confidentiality and integrity (assuming RSA with padding is used).
    - But signing the entire message is computationally intensive, and the message must be smaller than the length of $n_{\text{alice}}$.
    - Hence, we compute a **hash** of the message, sign the hash, and send it along with the message.
- Digital signatures provide authenticity and message origin authenticity.
- Digital certificates provide entity authenticity.

### Forgery Types (Weakest to Strongest)

1. **Existential Forgery:** Attacker manages to produce one valid (message, signature) pair, but the attacker has no control over the message. It may be gibberish, but (message, signature) is verifiable by the public key. [This is a chosen message attack.]
2. **Selective Forgery:** Attacker chooses a **specific** message $m$ and is able to forge a valid signature for that message. Here the message is meaningful.
3. **Universal Forgery:** Attacker can generate valid signatures for **every** possible message of their choice without knowing the signing key.


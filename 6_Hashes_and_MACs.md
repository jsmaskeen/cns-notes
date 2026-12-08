\clearpage
# Hashes and Message Authentication Codes (MACs)

## Cryptographic Hashes

- A cryptographic hash is a function $H$ that, when applied on a message $M$, results in a unique fixed-length fingerprint of the message. Any change to the message will result in a change in many bits of the hash.
- Objective is to provide **integrity**.
- Function $H$ should be a deterministic one-way function.
- For cryptographic hash functions, it should be computationally infeasible to find:

    1. The preimage (the input) of the hash function's output.
    2. Two input objects such that they both have the same hash (collision).
- Hash functions are **unkeyed**.
- However, MACs (Message Authentication Codes) are **keyed** hash functions.
- **Collision resistance:**

    - **Strong (Collision Resistance):** It is computationally infeasible to find any $x, x'$; $x \ne x'$ such that $H(x) = H(x')$.
    - **Weak (Second Pre-image Resistance):** Given $x$, it is computationally infeasible to find $x'$ such that $H(x) = H(x')$.

### Birthday Paradox and Hash Length

- Finding a collision in a uniform distribution from $0$ to $N-1$ with probability $> 0.5$ requires approximately $\sqrt{N}$ tries.
- So, a collision in an $n$-bit hash function will require only $2^{n/2}$ tries.
- Therefore, an attacker can simply create $2^{n/2}$ variations of a message, and with probability $> 0.5$, one of them will have the same hash.

## Merkle-Damgård Construction

Most classic hash functions (MD5, SHA-1, SHA-2) use this iterative structure.

1. Given an input message, partition it into $L$ fixed-sized blocks of $b$ bits each. If needed, the final block is padded to $b$ bits. The last few bits in the final block include the total length of input to the hash function.
2. The compression function $f$ takes 2 inputs: $n$-bit output from the previous compression function (for block 1 it is the IV), and the $b$-bit block. It outputs an $n$-bit number for the next compression function.
3. The output from the last compression function is the $n$-bit hash.

$$
CV_0 = IV
$$
$$
CV_i = f(CV_{i-1},M_{i-1} ) \text{ where } 1\le i \le L
$$
$$
H(M) = CV_L
$$

If the compression function ($f$) is collision-resistant and appropriate padding is used, then the resulting hash function will also be collision-resistant.

## MD5 (Message Digest 5)

- Gives a 128-bit digest for any input.
- Similar construction to Merkle-Damgård.
- **Status: BROKEN**: collision resistance is compromised.
- The block size in MD5 is 512 bits ($b = 512$).
- The $CV_i$ (chaining values) are 128 bits in length.
- Uses similar features as CBC.

### Padding

- Padding starts with a '1' followed by '0's until 64 bits remain in that block.
- These 64 bits encode the length of the message modulo $2^{64}$.

### Internal Working

- Each 512-bit block $B_i$ is interpreted as sixteen 32-bit words: $m_0, \dots, m_{15}$.
- The internal state (128-bit digest) is stored in four 32-bit registers: **A, B, C, D**.
- The IV is fixed with specific values: A0, B0, C0, D0.
- Each block updates the four registers A, B, C, D and outputs their values.
- Every block goes through **four rounds**, with 16 steps each round.
- These four rounds use different non-linear functions (**F, G, H, I**), and there are rotations and additions after each step.

## Length Extension Attack

Merkle-Damgård-like hash functions are susceptible to this because their output reflects their internal state.

- **The Attack:** Given $H(M)$ and the length of $M$, an attacker can use $H(M)$ as the starting digest for the next stage to compute $H(M \parallel \text{padding} \parallel M')$ for any arbitrary message $M'$ without knowing $M$. Of course, padding has to be fixed.
- **Susceptible:** MD5, SHA-1, SHA-2.

## Message Authentication Codes (MACs)

- A keyed checksum of a message which can be sent along with the message.
- Based on symmetric cipher primitive, so both Alice and Bob know a secret key beforehand.
- Provides **integrity and authenticity** of data origin, **not confidentiality**.


### Formally

- **Key:** $K$ (e.g., 128 bits)
- **Tag:** $T$ (e.g., 128 bits)
- **Message:** $M$

- MAC of a message, or the tag, $T = F(K, M)$, where $F$ is an efficient one-way function.
- Alice will send $\langle M, T \rangle$ to Bob, who can compute $F(K, M)$ and verify if $T$ is the same.

### Security Properties

- We need to ensure that $F(K, M) \ne F(K, M')$ for any $M \ne M'$.
- Vulnerable to **replay attacks**.
- It provides security against CPA/CCA attacks: an attacker can query the oracle to verify if $(M, T)$ is valid or ask the oracle to compute $T$ for a specific $M$. But with this, they would not be able to figure out $K$, which is used for generating the MAC.

## HMAC (Hash-based Message Authentication Code)

- Provides **authenticity and integrity**.
- **Trivial MAC:** $H(\text{Key} \parallel \text{Message})$ is susceptible to length extension attack (for SHA-2, Merkle-Damgård structures).
- So, HMAC avoids these attacks.
- We give a key $K$; HMAC simulates two unrelated keys from this key: $K_1$ and $K_2$.
- If $K$ is longer than the hash output size, it is hashed to the output size before use. If it is shorter, it is zero-padded.
- Two different constant pads (ipad/opad) are used to XOR with $K$, to produce $K_1$ and $K_2$.
- **Formula:** $\text{HMAC}(M, K) = H(K_1 \parallel H(K_2 \parallel M))$
- This nested structure ensures that the final digest does not directly reveal the internal state of the inner hash.

## Randomness in Cryptography

- Cryptography requires randomness. E.g., IVs, Nonces, Keys.
- "Random" means it has to be both random and **unpredictable**.
- Unpredictability is defined by **entropy**. Higher the entropy, more unpredictable a system is.
- Uniform distribution has the highest entropy.
- Unbiased randomness is computationally expensive to generate.
- **True randomness** comes from physical processes, e.g., random noise signals, or when a user presses a key (time difference).
- Sources could also be biased and unpredictable.

### PRNGs (Pseudo-Random Number Generators)

- PRNGs use a small truly random seed to generate a long sequence of pseudorandom bits.
- This algorithm is **deterministic**: anyone with the same seed can get the same output sequence.
- It will appear random for an attacker who doesn't know the algorithm or the seed.
- PRNGs have an internal state, so that next time the function is called, we get the next pseudorandom number in the sequence.
- An attacker can figure out all possible $n$-bit seeds, run the PRNG, and match the sequence of outputs, given enough time and small $n$.
- **CSPRNG (Cryptographically Secure PRNG):** Must be unpredictable even if previous outputs are known.

## Authenticated Encryption

- A scheme which **guarantees confidentiality and integrity** of data.
- We can combine schemes which give confidentiality with one that provides authenticity.

Let Enc provide confidentiality against CPA, and MAC is unforgeable. Then we have two orderings for their combination:

1. **Encrypt-then-MAC (EtM):**
    We send $\langle \text{Enc}(M, K_1), \text{MAC}(K_2, \text{Enc}(M, K_1)) \rangle$. This guarantees **ciphertext integrity**.
2. **MAC-then-Encrypt (MtE):**
    We just send $\text{Enc}(M \parallel \text{MAC}(K_2, M), K_1)$. This guarantees the integrity of the message, but does **not** have ciphertext integrity. So, tampering will be detected only after we decrypt it.
    - Vulnerable to side-channel attacks, as we always decrypt ciphertexts sent by the attacker (e.g., padding oracle attacks).


### AEAD (Authenticated Encryption with Additional Data)

- Or we can use a scheme that provides both: **AEAD**.
- With this, we can send an encrypted message along with some non-encrypted additional data such as routing information or "from Alice to Bob".
- So, the additional data will not be confidential, but it will be authenticated and have integrity.
- This additional data can be headers made visible for simplicity.
- **Example:** AES-GCM.

## Public Key Infrastructure (PKI)

- There is a **Certificate Authority (CA)** which issues certificates and endorses the public key of the participant / binds the name of the participant to the public key.
- Software, while locating keys, asks a peer and checks the signature chain back to a locally trusted root. Only then does it use the public key for crypto purposes.
- **Trust root nodes:** Application vendors often ship a list of hardcoded trusted CAs in their products.

### Trust Anchors

- A root entity whose public key we accept without any proof.
- A trust anchor can be:

    1. A single centrally trusted CA, whose certificate is known to everyone (a single point of failure).
    2. A central CA + regional authority (RA) who can sign on CA's behalf.
    3. Multiple trusted CAs.

### Web of Trust

- Rather than a single CA, the Web of Trust allows individuals to sign one another's keys. Trust is discovered by finding a path from people we trust to the target person's key.
- This is **decentralized** and doesn't rely on a single CA. However, trust is **not transitive**: A may trust B for some task, and B may trust C for some other task. That doesn't imply A trusts C for either of those tasks.
- Trust is a scoped concept.

### Certificate Revocation
Two mechanisms to revoke certificates:

1. **Validity/Expiry:** Every certificate should have an expiry date, so that misuse is prevented in case an employee leaves or the certificate is leaked.
2. **Revocation Lists (CRL):** CA publishes a list of revoked certificates, and the client checks if the certificate is on it. This is vulnerable to DoS attack if the CA service is down.
3. **OCSP (Online Certificate Status Protocol):** Real-time query to check a certificate's status.

### Building a Cryptosystem (Summary)

1. **Define trust model:** Central CA, hierarchical CA + RAs, or a decentralized Web of Trust.
2. **Decide on trust anchors:** Who will be the trust anchors and why; how to update trust anchors.
3. **Certificate revocation:** Signed lists (CRL/OCSP) or expiry/validity.
4. **Issuance scope:** Who can issue certificates and what will be the scope of those certificates.
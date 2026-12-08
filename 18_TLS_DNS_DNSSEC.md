\clearpage
# TLS

- Transport Layer Security.
- Provides end to end encrypted channel between two hosts.
- TLS assumes:

    1. No packet loss
    2. in order delivery
    3. no duplication
    4. continuous stream of bytes
- Any protocol that ensures above and is reliable, can be used under TLS.
- e2e encryption guarantees that even one part of the communication chain is compromised (malicious AS, on path attacker), then no one except from the sender and receiver would be able to read/modify the data.
- it is between L4 and L5
- HTTP + TLS = HTTPS, VPN use TLS
- Note: $K_{A}$ = public key of A, $K^{-1}_{A}$ = private key of A

## Steps:

1. It's built on top of TCP, so TLS handshake starts with TCP handshake.
2. Then After tcp handshake, the client sends a `ClientHello`, and presents a random number $R_C$ and a list of protocols it supports.
3. Server replies with its own random number, $R_S$, selected encryption protocol, and server's certificate (which has the signed copy of server's public key) in the `ServerHello` message.

    - if the client trusts the CA it can verify the public key using the signature.
    - if not client doesn't trust the CA then it needs to verify through chain of certificates until it reaches a trusted entity in the PKI. and then verifies the public key.

- The client right now still cannot trust that the server is genuine, as an attacker can give their own signed key and certiifate, trying to impersonate the server.

4. Now we have to generate a Premaster secret (PS), that only the client and the server know. It should be generated in a way that no eavesdropper can determine PS based on the data shared through the connection.
5. One way is to use RSA.

    - client sends $E(PS, K_{server})$
    - only the server can decrypt it and all will be good.
6. Other way is to use DHE (Diffie hellman).

    - server sends signed value, $E(g^a \pmod{p}, K^{-1}_{server})$.
    - client sends plaintext $g^b \pmod{p}$, and decrypts server's response using server's public key.
    - shared PS is $g^{ab} \pmod{p}$

## DHE or RSA ?

- DHE provides forward secrecy.
- with RSA, the issue is suppose, an attacker records a lot of TLS communication.
- And in future gets access to the server's private key.
- Then the attacker cna decrypt the old communications as well.
- This is not possible in DH, as PS value of old connections cannot be determines. as the secrets required to generate PS, cannot be discovered by seeing the handshake data.

## Sending messages 

1. Both client and server, using R_C, R_S, and PS, generate four random values: Encryption  key, E_C, integrity key I_C, for client, and E_S and I_S for the server.

> until now all messages were in plain text, so in path attacker can act as MITM.
> TLS is insecure against MITM

2. Now, both client and server maintain a running hash of all messages in the handshake so fat. they then MAC their running hash using their own integrity key and send it to each other. 
3. Both sides can verify that the MAC is correct, and this ensures no tampering during the handshake.
4. Now to to send $M$ from client to the server, the client sends, $E([M, MAC(M,I_C)], E_C)$.
5. Server can decrypt and verify the MAC, as it knows the value sof $E_C$ and $I_C$.

## Attacks:

- How do we know attacker isn't replaying messages form an old communication?

    - $R_C$ and $R_S$ defend against this.
    - Suppose $R_C$ = $R_S$ = 0, and we use RSA. Then the PS will not change, and since $R_C$ and $R_S$ are not changing, the four generated keys will be the same.
    - now the attacker can replay messages easily from an old connection.
    - Hence new and random $R_S$ and $R_C$ help defend against replay from old connection.
- How do we know attacker isn't replaying messages from the current connection? 

    - Messages include a counter/timestamp.
    - The numbers are also encrypted so attacker cannot modify it.
    - Server will only accept the message whose counter value it expects.

- Does not provide anonymity.
- Does not guarantee availability.


# DNS: Domain Name System

- Used to translate a domain name to its ip address
- Nameservers store such mapping. But there is no single name server that resolves all the urls.
- DNS uses a collection of name servers.
- name servers are responsible for their zones, and the zones are defined by the suffix of the domain.
- domain name of the nameserver does not dictate the zone it serves for.
- DNS is usually resolved by going through a hierarchy of name servers
- First query goes to one of the 13 root servers
- Then they redirect the query to the TLD server
- that then redirects to authoritative name servers.
- which finally give the result.
- DNS resolution can be iterative or recursive.
- It uses UDP.
- DNS packet has an 16 bit id field, that is same in the query packet and the response packet.

## Attacks and Prevention:

- DNS is insecure against a malicious name server. The malicious name server can provide malicious IPs for the legitimate url.
- Cache Poisoning attack: attackers can spoof the DNS UDP response and in the additional section, add in legitimate urls with their IP addresses which are malicious. Eg, resolve for iitgn.ac.in and ac.in authoritative server, provides a record for google.com in additional section, and poisons the cache.
- To prevent this, resolvers implement **bailiwick checking**. WIth this check, a nameserver is only allowed to provide records for the domains in its zone, so .ac.in nameserver can only provide records for *.ac.in, and not for google.com.

### On path attacker

- DNS is insecure, all messages are in plaintext.
- If the TTL (in seconds) is very high for DNS packet, then cache will be poisoned for a very long time.

### Off path attacker

- Has to guess the id number field (1/2^16) chance.
- Hence it was believed to be secure against an off path attacker

With both on path and off path attacker, they have to race the legitimate response. hence only a few tries per week because of caching of the records.

### Kaminsky attack

- Idea is to poison the cache with fake records.
- So, the attacker forces the victim to make DNS request for a non existent domain, say balhblah.iitgn.ac.in (by putting them in a HTML `img` tag).
- Now, in the legitimate response, status will be NXDOMAIN, so nothing is cached. 
- However, the attacker can race this, with their crafted payload, that gives NOERROR as status, but ANSWER=0, and provides the additional record to a legitimate url, but spoof the IP.
- So, the payload for balhblah.iitgn.ac.in, will have an additional record for iitgn.ac.in with IP address spoofed.
- Now this will cause resolver to cache the additional record!
- This passes bailiwick checking, as the nameserver is providing records for its own zone.
- Here attacker can try as many times, because no caching on the legitimate response.

    - Allows on path attackers to race the legitimate response
    - allows off path attackers to guess the id, and race the legitimate response.
- There is no prevention, but modern dns randomizes the source port.
- With tha source port randomization, now off path attacker has a chance of success 1/2^32 .

# DNSSEC

- Extension of DNS to provide integrity and authentication over all DNS messages.

## Using signatures

- Name server generates a Public/private key pair, and signs all its responses using the private key. [Digital signature]
- Resolver uses the public key to verify the signature.
- Due to signatures, no in/off/on path attacker can modify the data.
- Resolver will cache the signatures, and the public key to verify again in future.
- However nameserver can be malicious and this will still work.

## How to prevent against malicious nameserver?

- Establish a trust anchor -> Root servers are assumed to be trusted.
- Now root server can endorse other trusted entities nameservers/entities.
- This is the delegation of trust.
- Each nameserver signs the public key of all its trusted children nameservers
- Now, we query root, the root returns the ip addr of the name server, along with its signed public key, and its own public key.
- This means that if we trust root then we have to trust the child.
- Now the child nameserver does the same until the domain name is resolved.

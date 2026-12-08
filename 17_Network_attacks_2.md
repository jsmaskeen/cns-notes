\clearpage
# UDP Protocol

- UDP = User Datagram Protocol.
- Sends/receives discrete datagrams.
- No guarantees for delivery, ordering, or retransmission.

UDP header:

```
16-bit source port | 16-bit destination port
16-bit length      | 16-bit checksum
```

- UDP header size is 8 bytes.

# TCP Protocol

- TCP = Transmission Control Protocol.
- Provides reliable, ordered byte-stream delivery.
- Establishes connection with handshake.
- Retransmits lost packets and uses ACKs.
- Uses sequence and acknowledgment numbers (32-bit fields).
- Important flags: `SYN`, `ACK`, `FIN`, `RST`.

Connection identification:

- 5-tuple: `(src_ip, dst_ip, src_port, dst_port, protocol)`.

- TCP connections have two bytestreams of data, one from client to server. other from server to client.
- Data (Each byte) is indexed using sequence numbers. 
- Each TCP connection has two sets of sequence numbers.
- the sequence number field in the header is set to the index of the first byte sent in that packet.
- hosts can use sequence number to reorder the packets if they arrive out of order.
- To ensure successful delivery, when one side receives a packet, it must send an acknowledgement back, (ACK=1), with the acknowledgement number set ot the next byte it is expecting.
- sending separate ACK is wasteful. hence we can send the datapacket along with acknowledgement of the previous packet.
- Sequence number: index in sender's bytestream
- Ack number: index in receiver's bytestream

Three-way handshake:

1. Client sends `SYN` with `ISN_A`.
2. Server replies `SYN-ACK` with `ISN_B`, `ack = ISN_A + 1`.
3. Client replies `ACK` with `ack = ISN_B + 1`.

- To terminate the connection, one side sends a FIN packet, other replies with ACK. This means that the side that sent FIN will not send any more data, but will continue to receive. 
- This is a half closed state. here one side has stopped sending data, but will still receive and acknowledge the received data.
- When the other side is also done, it sends its own FIN, which is then acknowledged.
- Connections can be unilaterally closed if one side sends a RST flag, with the proper seq num.
- This tells that the one who sent the RST packet wont receive any data nor send any data.
- These are NOT ACKNOWLEDGED. RST indicates something went wrong, or some error occurred.

## TCP vs UDP tradeoff

- TCP: more overhead, stronger reliability guarantees.
- UDP: lower overhead, useful for latency-sensitive apps (gaming, voice/video).

## Injection attacks on TCP

- TCP data injection: attacker forges packet with plausible headers/sequence.
- RST injection: attacker forges packet with `RST` to tear down connection.
- Comcast used to abruptly terminate bittorent connections 

### Off-path attacker

- Must guess tuple values and acceptable sequence number window.
- Randomized ISNs/ports make attack harder.
- They also need to guess ephemeral client port if unknown.

### On-path attacker

- Can observe packets and race/inject spoofed segments.
- Without cryptographic protection, receiver cannot distinguish spoofed data from real data purely via TCP.

### In-path attacker (MITM)

- Can read, modify, inject, or drop packets deterministically.
- There are no race conditions involved here. the attacker will always succeed. as he can block one of the messages and send his own message to either side.

## Defense

- Against off-path: random ISNs, ephemeral ports.
- Against stronger attackers: use upper-layer cryptography (TLS, SSH, VPN).

## DoS-style attack: SYN flood

- Client sends SYN, server responds with SYN-ACK, client does not reply.
- In this case server will wait for a timeout, and then deallocate resources it kept for the connection (expecting that it would succeed)
- Attacker sends a large number of SYN requests, then ignores the replies. It also spoofs the source IP addresses.
- So the server's memory filles up with large ISNs, which it keeps for each connection. Since the ACK from client never comes, until then the memory is reserved.
- With this the legitimate client would not be able to connect, as server doesn't have enough memory to have a new connection and store the ISN.

## Defense:

- One way is to over-provision the resources, so that memory isn't exhausted but that is too expensive.
- Use SYN Cookies. These will filter out all packets to ensure only legitimate connections exist.

    - Server generates state of the connection, and computes ISN on that.
    - It encrypts that with a secret of its own, and sends it as a syn cookie [the server's ISN], along with syn ack
    - Now if the client responds with an ack, the server will recompute the connection state just like before, encode it and check that it matches with the (ACK NUM -1 ) in the client's ACK.
    - Only then it will allocate resources.
- Cookie = Hash(SrcIP,DstIP,SrcPort,DstPort) not good, attacker can figure out the syn cookie, and just send the ack to server without even sending the first syn.. this makes it even worse.
- Cookie = Hash(SrcIP,DstIP,SrcPort,DstPort,secret_key) good. 
- syn cookies are sent from the server to the client as the ISN of the server.
- However using syn cookies, we lose the TCP options.

    - Use a tiered defense
    - syn cache for moderate/normal load , shift to syn cookies under extreme load

- store the incomplete connection states in a hash table. This allows to store the TCP options etc.
- so compute the cookie [Hash(SrcIP,DstIP,SrcPort,DstPort,secret_key)] and use that to index the hash table (Hash % 1024 or something). Each entry is a linked list of maximum finite length.
- Why limit the max length?

    - To prevent unbounded growth, and to keep fast lookups.
- Why the secret key?

    - Because if the attacker knows the hashing algorithm, he can craft packets to target that hash bucket, and it will slow down lookups.
    - This is called a hash dos attack.

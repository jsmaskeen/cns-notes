\clearpage
# Basics of Networking

- Goal of the Internet: move data from one host to another.

## Building blocks

- **LAN (Local Area Network)**:

    - Connects nearby machines in same local network.
    - Hosts in same LAN can communicate directly at link layer.
- **Router**:

    - Connects multiple LANs/networks.
    - For off-LAN destination, host sends packet to router (gateway).
- **WAN (Wide Area Network)**:

    - Large interconnection of many LANs and routers.

## Internet layers (5-layer model)

- OSI has 7 layers historically. The simplified TCP/IP-style 5-layer view is as follows.

| Layer | Name | Description |
|---|---|---|
| 5 | Application | App data and protocols (HTTP, DNS, etc.). |
| 4 | Transport | End-to-end transport (TCP/UDP). |
| 3 | Network | IP packet forwarding across networks. |
| 2 | Data Link | Frames over a local link (Ethernet/Wi-Fi). |
| 1 | Physical | Bits/signals on medium. |

- Layering gives modularity: lower-layer changes need not break upper layers.
- Information gets richer as we move up the stack toward application semantics.
- Application payload remains logically the same end-to-end while lower layers add/remove transport metadata.

## Protocols and headers

- Each layer defines protocol semantics and packet format.
- Protocols define the sequence, semantics and the timing of messages.
- Sender encapsulates data by adding headers layer by layer.
- Receiver decapsulates in reverse order.
- Typical direction: app data (L5) -> add L4 header -> add L3 header -> add L2 header/trailer -> transmit on L1.

## Addressing: MAC, IP, port

- Different layers use different identifiers.

### Layer 2 (MAC)

- 48-bit hardware address on LAN.
- Format: `aa:bb:cc:dd:ee:ff`.
- Broadcast MAC: `ff:ff:ff:ff:ff:ff`.

### Layer 3 (IP)

- IPV4: four integers between 0 to 255 spearated by `.` Eg. `100.102.212.123`
- IPv6: 128-bit address (for example `cafe:f00d:d00d:1401:2414:1248:1281:8712`).
- IP identifies hosts/interfaces across networks.

### Layer 4 (port)

- 16-bit number identifying process/service endpoint.
- Together with IP and protocol, identifies communication endpoint.

## Packets and connections

- L1,L2,L3, (L4 udp) do not know at all about any connection between two machines.
- A router (or switch) only sees individual packets and forwards it to the destination
- L4 TCP is the one which that maintains the connection. Again it's a logical connection.
- Checksum at lower layers -> DOES NOT guarantee integrity, because, these are not cryptographic, these can be recomputed.

## Network adversary models

1. On-path: can observe packets (and may influence timing/drop depending on position) [Read but not modify packets].
2. Off-path: cannot observe traffic directly but can send spoofed packets [Cannot read or modify packets].
3. In-path (MITM): can read, modify, inject, and block packets.

- All adversary types can inject their own packets and may spoof source headers.

## LAN Implementation: Ethernet

- It started as a broadcast only network.
- Each node on LAN could see messages for every other node because they were on the wire (or network hub, which is a repeater that takes every packet and broadcasts it).
- The idea was to ignore all the packets which are not destined for our machine.
- This is only enforced in the software.
- Most ethernet devices could enter promiscuous mode, where they can see all the packets on the LAN, and `sniff` them.
- Adversary on the same LAN network: On path adversary.

## NAT: Network Address Translation

- There are more computers than IPv4 addresses.
- DHCP supports NAT, that allows multiple computers on a Local network to share the same IP address.
- When a LAN's computer requests a configuration, DHCP replies with a invalid public (or a private IP).
- When the computer makes an request to the internet, it first goes through the router, where it switches the private IP with a public IP, and the source port, to a custom chosen port. It maintains a `soruce_port-private_IP` mapping.
- Any response that comes back, is then edited to  reflect the correct port and IP and is sent to the client.

## Subnets

- When we send a packet to a remote IP, the packet has to go through many hops, across many local networks.
- IP routing happens by subnets. These are groups of addresses with the same prefix.
- Eg. 123.32/16 contains all IP addresses, which match their first 16 bits with 123.32. This group consists 2^16 ip addresses.
- 128.32.131/24 has 2^8 ip addresses.
- Subnet: `127.0.0/24` is local host. These are used to create network connection to our own system.
- 255.255.255.255 is the address for broadcast.
- All devices on a LAN have the same subnet mask.
- To send a packet to a computer in same LAN, the sender checks the IP address of the receiver and figures out using the subnet mask whether it is on the same LAN. If yes, it uses the ARP, to translate IP to MAC and sends the packet to that mac address.
- Otherwise, it sends the packet to the gateway router.
- After gateway, the packet goes through many AS (Autonomous systems), each can be identified using ASN (autonomous system number).
- Each AS consist of many LANs managed by ISPs, schools etc.
- When a packet comes into AS, it checks using the subnet, if the destination is within this AS. If yes, it will route directly. Otherwise it will forward the packet to the AS which is closer to the destination address.

## Ports

- Used to distinguish multiple processes on the same machine.
- `<IP,port>` can identify each process on every machine.
- each process is arbitrarily assigned a port number.
- Server machines, used static port numbers so that clients know whom to connect to.
- HTTP: 80, HTTPS: 443 [<1024 port numbers are reserved]
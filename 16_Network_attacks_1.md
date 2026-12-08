\clearpage
# ARP

## Protocol

- ARP = Address Resolution Protocol.
- It maps Layer-3 IP address to Layer-2 MAC address on a local network.

Steps (Alice wants to send to Bob at `1.1.1.1`):

1. Alice broadcasts: "Who has `1.1.1.1`?"
2. Bob replies with his MAC address.
3. Alice caches IP-MAC mapping and sends frames.

- If destination is not in same LAN, host resolves MAC of gateway router.
- ARP replies are cached.

## Attack: ARP spoofing

- There is no way to verify that the response was actually from bob.
- ARP responses are not authenticated.
- Mallory can send forged ARP reply before legitimate one.
- Victim caches wrong mapping and sends traffic to Mallory.
- Mallory becomes MITM (in-path adversary).

## Defenses

- Monitor ARP table changes (`arpwatch`). Track IP to MAC mapping across the LAN and prevents anything suspicious..
- Modern Ethernet networks use `switches`, rather than hubs.
- Switches have a IP-MAC cache, and if a packet's IP has a known map in cache it routes it though
- Otherwise it broadcasts the packet to everyone [smart switches can prevent broadcasting every request to everyone].
- Better switches use VLAN (virtual local area network), which break the network into smaller VLANs 

# DHCP

## Protocol

- DHCP = Dynamic Host Configuration Protocol.
- Responsible for setting up configuration when a computer first joins the local network.
- Application-layer protocol over UDP (`67` server, `68` client).
- Provides:

  - IP address
  - Default gateway
  - DNS server

- Steps: DORA

    1. Discover [Broadcat]: The client requests for a configuration
    2. Offer [Broadcast]: Any DHCP server (usually one) that is not full offers configuration details.
    3. Request [Broadcast]: Client tells the configuration it wants to choose.
    4. Acknowledge [Brodcast]: The DHCP server acknowledges the client's choice.

- The configuration has a timeout. Once it expires, client is supposed to renew it.

## Attack: Rouge DHCP

- Attacker races legitimate DHCP Offer.
- Victim accepts malicious config.
- Attacker can set self as gateway (traffic interception) or DNS (name hijacking).
- Now the attacker is the MITM, In path.

## Defenses

- Accept it and live on.
- Hope that higher layers can defend it.

# BGP

## Protocol

- BGP: Border Gateway Protocol
- It is used by AS to route packet amongst themselves.
- Each AS advertises which networks it is responsible for to the neighboring ASs. 
- Then the neighboring ASs advertise the packets which it can process, along with the AS path needed to be followed.
- This continues until all ASs are connected using a graph.
- Now to send, AS usually choose the shortest path to the destination AS.

## Attack: BGP hijack

- BGP operates on trust, assuming all ASs are honest.
- An AS can lie about what networks it is responsible for, hence all traffic to those hosts will be redirected through this.
- The lying AS can act as a full MITM.
- This can cause no delivery to the destination.
- Checksums do not prevent against a malicious AS, as they can be recomputed because they are not cryptographic.

## Defenses

- Hope 
- Rely on upper layers.


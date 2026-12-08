\clearpage
# Denial of Service (DoS)

- Network and system resources are finite: bandwidth, CPU, memory, file descriptors, connection slots.
- DoS attack tries to exhaust these resources so legitimate users cannot be served.
- These attacks do not want any response from the server, so they spoof the source IP
- This is done so that server doesn't notice many requests coming from the same IP and blacklist that IP.

Common targets:

- Link bandwidth.
- TCP connection tables.
- Application threads/workers.
- Memory/disk I/O.

Application-level DoS examples:

- Repeated expensive API calls.
- Triggering heavy DB queries.
- Exhausting RAM via repeated allocations.


Defense ideas:

- Identification: distinguish clients (auth [might be vulnerable to DOS], reputation, fingerprinting).
- Isolation: per-tenant/process isolation so one client cannot starve all.
- Quotas/rate limits: per-IP/user/token budgets.
- Backpressure and graceful degradation.
- Use CAPTCHA where appropriate.
- CDN/scrubbing providers for traffic filtering.
- Cloudflare :)

Goal: make attack expensive and service resilient.

# DDoS

- DOS is impractical to execute from a single machine.
- Distributed DoS uses many compromised machines (botnet).
- Harder to block because traffic is geographically and topologically distributed.
- Attack toolkits are widely available, there are rootkits (which allow backdoor access, hide the attack code, restart the attacks.)

## Defenses

- No perfect prevention; focus on mitigation and resilience.
- Traffic analysis and filtering at scale.
- Ingress filtering at ISP/edge routers to reduce spoofed-source traffic. Routers will drop packets which didn't originate from the subnet they have been sent from.
- Egress filtering at source networks to prevent spoofed packets leaving network. Useless cause firewall can be targeted
- Traceback/telemetry helps incident response. Routers embed some info in the packets, that can be used to identify the path hence the source of attack.

# Firewall

- Firewalls are devices designed to block access to network services that are running on internal machines. 
- Firewall controls traffic between networks based on policy.
- Acts as choke point for inbound/outbound access control.
- This ensures complete mediation

Definitions:

- Inbound: external -> internal service.
- Outbound: internal -> external service.

## Security policy

- It means which network services should be made visible to the outside world and which should be blocked
- example: allow outbound connections and allow inbound responses

    - This will prevent anyone outside to connect to our internal machines.
    -  cant have our mailserver, public webserver etc.
- Security policy is a form of access control. Suppose we have two subjects: trusted internal user, unknown external user. We define our object set to be the number of services running in our network. So if we have 100 machines and 5 services per machine, out object set has 500 elements.
- For each (subject,element) we can define whether subject or the element should be able to access each other or not.
- Firewall: insiders are permitted to connect to anything outside but outsiders are limited to only a few services they can connect to.
- To determine the security policy we have these options:

    - Default-allow or blacklist: every network service is permitted unless it is blacklisted.
    - Default-deny or whitelist: every network service is denied except the ones whitelisted.
    - former is simpler, but not that safe, latter is difficult to configure but much more safe.
- system failing open is bad
- system failing close is good.
- from a firewall's perspective each incoming connection can be identified by (src_ip,src_port,protocol) and these will be added in the allow list.
- Outbound Policy: defines what traffic can exit the network.
- Inbound Policy: defines what traffic can enter the network.
- Packet filters: see each packet and decide whether to allow it or deny it in either direction using the access policy.
- Inbound/outbound rules typically match tuple fields (src/dst IP, port, protocol).
- access control policy is a list of rules, and the first matching rule is enforced, so we can have lax rules at the end, they need not be too specific.

### Stateful packet filter

- Tracks connection state.
- Allows packets that belong to established/related flows.
- Better than stateless for TCP semantics.
- Eg: `allow tcp *:* -> 1.2.3.4:25`
- This allows anyone to open a tcp connection on port 25 on the machine 1.2.3.4
- These policies can inspect the data, and enforce stricter rules such as deny login to anyone with username `root`

### Stateless packet filter

- Inspects each packet independently.
- Harder to reason about request/response relationship (especially UDP).

TCP heuristic in stateless setups:

- Allow inbound packets with `ACK` set.
- Deny inbound packets without `ACK`.
- End host with no matching connection may ignore packet or send `RST`.

## Firewall limitations and evasion

- Insider threat: trusted internal host can be compromised externally.

    - Eg: take laptop to hotel, connect to insecure wifi, get infected, come to work, connect to secure company wifi, infect the company!
- Suppose rule says to deny the body that contains `root`

    - split the word across packets, send them out of order. No single packet has the word `root`, so not detected by the firewall
    - construct packets with different TTLs, so that, the ones which are non malicious are dropped at firewall. This will automatically assemble the malicious packets in order beyond the firewall.
- VPN: Virtual Private Network

    - allow direct access to internal network via an external connection
    - creates an encrypted tunnel through the firewall (VPN packets are encrypted so scanning them doesn't give anything)
    - The firewall allows VPN traffic.
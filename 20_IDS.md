\clearpage
# Intrusion Detection Systems (IDS)

- Not all attacks can be prevented; detection is also essential.
- Broad categories:

    1. Network-based IDS (NIDS)
    2. Host-based IDS (HIDS)
    3. Logging/monitoring pipelines

## NIDS
- Installed between the router and the internal network. So all requests from the internet must pass through the NIDS.
- Simple packet-by-packet matching is weak because traffic may be fragmented/reordered.
- Stronger NIDS reorder packets, reassembles protocol data, and analyzes higher-layer content.
- However TCP reconstruction at NIDS might not match the one at the end host, because of TTL attacks.
- So, NIDS should also reason about the packets that could not reach the end host.
- Must model endpoint interpretation to resist evasion attacks.
- Maintains per-connection state tables.

### NIDS bypasses/challenges

- Evasion encoding:

    - Payload `%65%74%63/%70%61%73%73%77%64` may decode to `/etc/passwd` at endpoint.
- Ambiguous packet handling:

    - TTL/fragment/reassembly differences between NIDS and host can hide payload.
- Encrypted traffic:

    - TLS limits payload visibility unless traffic is decrypted at inspection point.

## HIDS

- Runs on end host (for example, EDR/antivirus/host sensor).
- Can inspect post-decryption behavior directly on host.
- Better context of file/process/system-call activity.
- Operational cost is higher (deployment and management on many hosts).

### HIDS bypasses/challenges

- Evasion and obfuscation still possible.
- Path traversal attacks (for example, traversal like `../../etc/passwd`) if detector and OS resolve paths differently.

## Logging

- Collects network/system/application events for later analysis.
- Good for forensics and trend detection.
- Not sufficient alone for real-time blocking.
- Logs must be protected (tamper-resistant storage/forwarding).
- Logging is cheap to deploy, but attackers may try to alter logs on compromised hosts.

## Detection approaches

### Signature-based detection

- Blacklist model: match known bad patterns.
- We maintain a list of patterns that are not allowed, and detect if something matches those patterns.
- Example: garbage bytes + memory address + shellcode = buffer overflow attack. So detector can search for these strings and match.
- Pros: high precision for known attacks; easy to operationalize, Antiviruses do this.
- Cons: misses unknown/novel attacks and heavily obfuscated variants.

### Anomaly-based detection

- Can be thought of whitelisting.
- **Develop a model** of what normal activity is by analyzing historical logs. Flag anything that deviates from it.
- Pros: can detect previously unseen attacks.
- Cons: Defining normal behavior is difficult, need to curate normal activity carefully, might report normal activity as attack or attacks as normal. FPR is high. if we try to reduce FPR, FNR might increase.

### Specification-based detection

- Also whitelisting
- **Manually define** what normal activity looks like. Keep a list of allowed patterns. Flag anything that deviates.
- Pros: can catch unknown attacks with good specifications.
- Cons: expensive to design/maintain for complex systems.

### Behavioral (post-exploit) detection

- Does not search for attack modesl in the input, instead it looks for malicious behavior that an attacker might perform.
- We look for result of exploit, not the exploit itself.
- Example: unexpected process spawn (`exec`) from service that should never do that.
- Pros: can detect new exploit techniques via common malicious behavior. If the behavior during attack is very rare, then FPR can be made very low, cheap to implement.
- Cons: often detects after compromise attempt has started.
 
 
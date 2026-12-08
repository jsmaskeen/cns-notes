\clearpage
# Security Fundamentals

## Introduction

### Security Attacks

Security attacks are classified into two types:

- **Passive Attacks**: The attacker reads private messages or files, or analyzes traffic between two entities without modifying anything. These are hard to detect.
- **Active Attacks**: The attacker can modify messages/files or deny service. Examples include masquerading (disguising as an authorized individual) and replay attacks (retransmitting captured data to gain unauthorized access).

### Security Mechanisms

A security mechanism is any process designed to detect, prevent, or recover from security attacks. Examples include encryption algorithms and authentication protocols.


### Cryptographic Algorithms

- **Symmetric Encryption**: Conceals streams or blocks of data of any size.
- **Asymmetric Encryption**: Conceals small data, such as symmetric encryption keys and hash function values (used in digital signatures).
- **Data Integrity Algorithms**: Prevent data from being modified or detect if data has been modified.
- **Authentication Protocols**: Schemes based on cryptographic algorithms to authenticate the identity of entities.

## Computer Security

Computer security is the protection offered by a process or hardware to ensure confidentiality, integrity, and availability of the protected resource.

### Security Properties

The main security properties are:

- Authentication
- Data confidentiality
- Data integrity
- Non-repudiation
- Availability

### The CIA Triad

**Confidentiality**:

- **Data Confidentiality**: Private information is not made available to any unauthorized entity.
- **Privacy**: Assures that individuals have control over what information is collected or stored about them, by whom, for how long, and who can access it.

**Integrity**:

- **Data Integrity**: Information and programs can only be changed by an authorized entity.
- **System Integrity**: Assures that the system behaves correctly even with attempts to deliberately break or manipulate it by unauthorized entities.

**Availability**: Assures that systems work properly, access is not denied, and information is made available to authorized users in a reasonable timeframe.

### Loss of Security Properties

- Loss of Confidentiality: Unauthorized disclosure of information.
- Loss of Integrity: Unauthorized modification or destruction of data.
- Loss of Availability: Disruption of data access to authorized individuals.

### Additional Security Concepts

**Authenticity**:

- Verifying that users are who they claim to be (users are verified and trusted).
- Each message comes from a trusted source.

**Authorization**:

- This happens after authentication.
- Once we authenticate ourselves, only then we are authorized to access a particular resource.

**Accountability**:

- Also called Non Repudiation. One cannot deny their actions.
- Actions of an entity can be traced uniquely to that entity.
- Related properties: fault isolation, intrusion detection, deterrence, and prevention.

**Anonymity**: Concealing the identity of a participant.

**Access Control**: Only privileged users can access a resource. Resources are restricted to authorized users (allowlist model).

**Certification**: Endorsement of information by a trusted authority.

**Revocation**: Retraction of a certificate or authorization.

### Availability 

The more critical a component is, the higher the availability required. For example, authentication services are crucial and should not go down, as their failure denies access to many users at once.

## Concepts in Security

### System Design Considerations

When developing secure systems, we must consider potential attacks. Secure systems often require keys for access, which themselves must be secured. The creation, deletion, and distribution of keys must be carefully managed.

### Roles in Security

- **Attacker**: Needs to find a single weakness.
- **Administrator**: Must identify all potential weaknesses before the attacker and fix them.
- **Users**: Often do not perceive the value of security investment until something happens to them.

### Vulnerability, Threat, and Attack

- **Vulnerability**: A flaw, gap, or weakness in the system.
- **Threat**: A possible danger that might exploit a vulnerability.
- **Attack**: An assault on the system by an intelligent threat (capable of evading security policies and bypassing detection).

### Types of Security Attacks

**Passive Attacks**:

- Examples: Gathering data, analyzing word frequency in messages (even encrypted ones), using cribs (common short phrases like "Heil Hitler" in Enigma).
- No processes on the attacked entity are modified; everything is observed.
- These are hard to detect.

**Active Attacks**:

- Examples: Masquerading (attacker disguises as authorized individual), replaying captured authentication sequences, modifying, delaying, or reordering messages.
- More difficult to prevent; systems are designed to detect and recover from them.

## Security Principles

### 1. Know the Threat Model

Know who the attacker could be and what resources they have. Understand why they would attack you and what information they would want if you are attacked.

When building this model, consider that the attacker has infinite time and resources, each device is being attacked in any order, and the attacker has an oracle who knows all vulnerabilities, the OS, and all properties of the system.

### 2. Consider Human Factors

Humans can and will always make mistakes. Users value convenience, so the system should be user-friendly and welcoming. Social engineering attacks can be exploited to harm other people for personal gain.

### 3. Economics of Security

No system is 100% secure. We need to consider up to what level of threat our system can face. More security costs more money. Security budget should be proportional to the cost of attack. Additionally, the cost of defense should not exceed the cost of the item protected. A corollary is that we must secure the weakest link, a system is only as secure as its weakest link.

### 4. Detect if You Cannot Prevent

Prevention means stopping the attack from taking place. If prevention is not possible, then detect and respond to the attack.

### 5. Defense in Depth

Rather than one very strong defense, layer multiple economical defenses, even if individually not that strong. This approach has diminishing returns with respect to cost. Every new wall added is costly but provides diminishing security benefits.

- **Detectors in parallel**: False alarm rate increases but false negatives decrease.
- **Detectors in series**: False alarm rate decreases but false negatives increase.

### 6. Least Privilege

Give a program access to the minimum permissions needed to legitimately do its intended job. This reduces the expected cost of failure, even though it does not reduce the probability of failure.

In UNIX, every program gets all the privileges of the user who invokes it; this is not recommended.

### 7. Separation of Responsibilities

No one person should have complete power. More than one authorization should be required before granting access. This prevents insider fraud. For example, in a movie theater: ticket purchase at the window, verification by another employee 10 feet inside, and ticket tear-off by a third employee further inside. Power is split across three individuals, reducing the possibility of insider collusion.

### 8. Ensure Complete Mediation

While enforcing access control policies, check every access point of every resource. Secure all points of access to a particular resource. For example, in airports, all people inside can only enter through the security checkpoint and nowhere else.

This is called a **reference monitor**; a single access point through which all access must occur.

### 9. Shannon's Maxim

Security through obscurity is not sufficient. Do not rely on obscurity (keeping source code secret, claiming only 10 people know how the system works) as part of security. Assume that the attacker has all knowledge of the system, including the source code.

### 10. Use Failsafe Defaults

When secure systems fault or go down, default to secure behavior, not insecure behavior. Tell the user as little as possible. Block accesses. (Exception: in emergencies like hotel fires, we need to open all doors to evacuate, but this creates other security issues.) For example, if a firewall fails, no packets pass through it; the firewall fails safely. We do not want fail-open behavior.

### 11. Design from the Start

Security is often incorporated after significant portions of project design and implementation are complete. Security should be considered from the beginning of system design.

### 12. Trusted Computing Base (TCB)

The TCB is the portion of the system that must operate correctly to ensure the system's security goals are met. TCB should be as small as possible, and every component in it must work correctly. Anything compromised outside the TCB will not compromise the system.

TCB includes the SSH daemon, OS, and CPU.

#### Principles for Designing TCB

- **Unbypassable (Completeness)**: There must be no way to bypass the TCB.
- **Tamper Resistant (Secure)**: Parts outside TCB should not be able to modify parts inside TCB.
- **Verifiable (Correctness)**: Should be easy to verify its functioning. Hence it should be as small and simple as possible.
- **KISS Principle**: Keep It Simple, Stupid.

## Time-Of-Check To Time-Of-Use (TOCTTOU) Vulnerability

TOCTTOU is a race condition vulnerability that occurs when there is a gap between checking a condition and using the result.

### Example: ATM Withdrawal

```c
procedure withdraw(amount w) {
    // Step 1: Check balance from server
    let b := balance
    if b < w, abort
    
    // Step 2: Deduct from balance
    set balance := b - w
    // Give w dollars to user
}
```

An attacker can exploit this by:

1. Initiating withdrawal from ATM 1 and pausing after the balance check.
2. Simultaneously initiating withdrawal from ATM 2 (which also passes the same balance check).
3. Resuming ATM 1, which also withdraws successfully.

Both withdrawals succeed despite insufficient funds. 

Solution: Ensure atomicity of the check-and-update operation.

## What Can Go Wrong

- **Policy Flaws**: Logically sound rules that allow unintended consequences (e.g., airline ticket transfer loops).
- **Invalid Assumptions**:

    - reCAPTCHA assumes human users, but bot farms can solve CAPTCHAs cheaply.
    - Hardware cannot be assumed trustworthy.
- **Bugs**: Implementation errors like missing rate limits (Apple iCloud) or missing access control checks (Citigroup).

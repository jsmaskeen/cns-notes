\clearpage
# Access Control

- Resources need to be protected and shared.

1. Reference Monitor has full communication with the Resource/Object.
2. Principal (the subject) requests the Reference Monitor for access.
3. The Reference Monitor may grand or deny the access to the Object to the Principal.

Principle: 

- Authentication
- Checks if the principle is who they claim to be.

Reference Monitor:

- It checks Authorization
- Which principles are allowed to access which objects.

This prevents the following:

- unauthorized release of (Confidential) information
- unauthorized modification of (Confidential) information
- unauthorized denial of use.

### Access Control policy 

- It specifies `who/what` can access `what`, `when`, `where`.

### Access Control Approaches:

- Role based: all policy is specific via roles
- Mandatory: Central Adm decides who can access what
- Discretionary: $\rightarrow$ Users can give access

- AC mechanisms allow to enforce AC policies.

    - Firewalls,
    - ACLs, access ctrl bits in unix filesystems.

### AC principles

- Economy of mechanism. (KISS: Keep it stupid simple)
- Fail safe defaults
- Complete mediation
- Open design
- Separation of privilege
- Least privilege
- Least common mechanisms
- Psychological acceptability

### AC policies

1. Complete isolation: 

    - partition the memory, Each user get their filesystem access.
    - Users are in a sandbox virtualized memory.
2. No access control
3. Controlled sharing

    - specify who can share what
4. Protected subsystems
5. Access aggregate data


- Trusted Computing Base: should be as small as possible.
- Access control Matrix: it is a tuple, (User $\times$ resource $\times$ access permissions)

    - eg (Jaskirat, run.sh, rwx)
    - (Jaskirat, run2.sh, rw-)


### ACLs (Access Control Lists)

    - grouped by access type to decrease the length of the list.
    - owner $\rightarrow$ rwx , group $\rightarrow$ rw, others r.
    - ACL is 9 bits; rwx for (owner, group, others)
    - It may have more bits if a 'dir' or 'symlinks'.

### Special UNIX Permissions

- `-rwxr-xr-x`
    - The first `-` specifies if it's a directory or not.
    - Next 3 bits are for owner permissions.
    - Next 3 bits are for group permissions.
    - The last three bits are for user permissions.
    
- `suid` (set user id) $\rightarrow$ always execute as user
eg - r w ⓢ r - x r - x $\rightarrow$ will execute as $\underline{\text{file owner}}$

sgid $\rightarrow$ on executables
set group id   program runs c̅ group permission, not $\underline{\text{user}}$.
$\hookrightarrow$ on directories.
Files created inherit the directory's group, not the user's group
eg = d r w x r w ⓢ - - -
$\Rightarrow$ Any file created gets the same $\underline{\text{group}}$.

Capabilities.
$\hookrightarrow$ Each user has a list of programs it can access and how
$\hookrightarrow$ list must be unforgeable
$\hookrightarrow$ Trusted party signs a ticket permitting access to resources
$\hookrightarrow$ user presents the ticket to reference mon.

Multilevel Security (Bell - LaPadula Model)
clearance $\rightarrow$ level of permission needed to view the info.

[Box]
Top secret
secret
Confidential
Unclassified
[/Box]
$\swarrow$ prevents info leaks

(1) Simple security property
$\rightarrow$ No read up.
(2) * - property ($\star$ - property)
$\rightarrow$ No write down.
strong star property
$\hookrightarrow$ No write up

Challenges $\rightarrow$ how to declassify data?
$\hookrightarrow$ changes in clearance levels
$\hookrightarrow$ does not prevent side channel leaks


Here is the transcription of the handwritten notes from the images:

**Image 1**

Security properties
$\hookrightarrow$ Non interference
    $\hookrightarrow$ secret data shall not flow to public channels
    $\hookrightarrow$ Too restrictive.
        No matter the secret inputs, public output must not change.
$\hookrightarrow$ Non deducibility
    $\hookrightarrow$ given possible values of secret inputs, & observing output,
        adversaries cannot rule out certain inputs.

Integrity
$\hookrightarrow$ BLP focus on confidentiality
for integrity, we use the Biba Model

[Box: Low integrity] $\uparrow$
High integrity
(1) Each subject has a integrity level.
(2) Each object has a integrity level.
(3) integrity levels ~~are~~ have a lattice structured.

This is the dual of the confidentiality model
$\hookrightarrow$ High integrity data can affect low integrity data, but not vice versa..

**Chinese Wall policy :**
$\rightarrow$ prevent conflicts of interest. (insider trading)

Suppose $\rightarrow$ S $\rightarrow$ banker ; C $\rightarrow$ customer
X(C) $\rightarrow$ competitors of C
Y(C) $\rightarrow$ within C's company..

Simple Security policy $\rightarrow$ read policy.
S can read C if and only if for any C' that S can read, either
Y(C') = Y(C) or Y(C') is not in X(C).
$\star$ property $\rightarrow$ write policy $\rightarrow$ (1) S can write to C only if S can read C and only if S cannot read any C' for which X(C') is not empty and Y(C) $\neq$ Y(C')

---

**Image 2**

(6)

S $\rightarrow$ subject (Banker)
C $\rightarrow$ some company's data
X(C) $\rightarrow$ competitors
Y(C) $\rightarrow$ which company the data belongs to.

Simple Security policy :
Either ~~you~~ subject has never read a competitor before.
OR
data belongs to the same company ~~we already accessed~~
$\Rightarrow$ (1) First access $\rightarrow$ anything is fine
$\hookrightarrow$ (2) ~~[scribble]~~ Next $\rightarrow$ only that, not its competitors

$\star$ property:
(1) We can write data only if we can read it.
AND
(2) We do not mix data from different ~~competitors~~ competing companies.

$\Rightarrow$ We can write to company A's file ~~only~~ if only confidential information you have ever read belongs to company A.
so if you write to A, you can never read ~~[scribble]~~ any other company ~~data/file~~, but you can read companies $\overline{c}$ [with] have no competitors (public data)
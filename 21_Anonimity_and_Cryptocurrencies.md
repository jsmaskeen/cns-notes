\clearpage
# Anonymity

- Anonymity is a methodology that enables us to conceal our identity.
- Public Networks do not provide anonymity.

    - headers $\rightarrow$ can identify src, dst ports
    - routes $\rightarrow$ packet routes are traceable.
- SSL/TLS provides encryption, (CI and Authenticity) but does not provide Anonymity.
- Encryption does not hide the routing info
- Needed for journalists / insider trading / whistle blowers in censorship resistant countries.
- Abuse survivors, people with illness who wish to protect their privacy; Voting, Anonymous tips etc.

## Anonymity $\neq$ Confidentiality

- Anonymity hides identities of parties who are communicating
- Confidentiality hides content of information

## Anonymity preserves privacy.

- (don't want ISP to know what websites I browse)
- Browsing habits $\rightarrow$ gold mine for harvesting private info, advertisements

## Anonymity from whom?

- Sender remains anonymous to the recipient
- Recipient remains anonymous to the sender.
- Both are anonymous to the observer of the network from outside, the network infrastructure.

## How to provide anonymity in communication?

- Mixnets
- sender $\rightarrow$ [mixes] $\rightarrow$ receiver.
- Proxies
- usually browse to subvert local blocked sites (*proxies act on behalf of the user)

## MixNet

1. Seal message using receiver's public key,
2. seal it again using Mixer's public key
3. send to mixer, mixer decodes, checks recipient
4. send to the intended recipient.

### Chaum mix -> One mixer

- Only the mixer knows the sender and the recipient.
- But due to side channels like Alice -> Mixer at t=1s and Mixer -> Bob at t=2s, then external party can guess that msg was sent from Alice -> Bob.

But with many participants in the mixer

1.  Mix reorders the messages in lexicographic order & then send.
2.  Only the Mixer knows who is talking to whom.
3.  Mixer can also be the sender, as in Alice -> $Mix_1$ -> $Mix_2$ -> Bob.

### Challenges 

- Time attacks (side channel leak)
- Malicious Mix.

### Good things

- One honest server is needed to preserve anonymity.
- can be fully distributed
- P2P architecture

### Drawbacks

- introduced for email & high latency operations
- Each layer of message (dependent on number of mixers) relies on heavy public key crypto.
- Not good for low latency applications.

## Proxies

- 3rd party services that relay our internet traffic.

Alice $\xrightarrow[TLS]{(M, Bob)}$ proxy $\xrightarrow{TLS}^{M}$ Bob

Bob does not know who sent the message

### Advantage
- simple
- focuses on lot of traffic
- good for anonymity
- No complex encryption needed
- good for web

### Drawbacks
- single point of failure
- Vulnerable to attacks
- limited in scale.

## TOR

Onion route -> provides anonymity (Traffic analysis resistant).
                           
- combines Mixnets & proxies.

1. Establish circuit using PKI (like mixnets)
2. use symmetric key crypto to send message (like TLS proxy)

1. Tor network -> network of many tor relays for forwarding packets.
2. Directory server -> lists all the Tor relays and their public keys.
3. Tor Browser -> web browser configured to connect to Tor.
4. Tor onion service -> servers $\subseteq$ can only be reached through tor network.
5. Tor bridges -> These relays hide the fact that user is connecting to the Tor network (eg. hide traffic as video stream)


### Limitation:

- Timing attacks:  a adversary with full global view can learn that Alice & Bob are communicating [THese global adversaries are not supported by TOR]. 
- observe when Alice sends & Bob receives & link them.
- to prevent add delays to messages but violates performance.

Here is the transcription of the handwritten notes from the images:


### Collusion 

- If all nodes in circuit collide, anonymity breaks.
- at least *one* node is *honest*, then anonymity is *there*.
- more nodes $\Rightarrow$ more chance of no collusion.

- Tor does not hide the fact that we are using tor.
- A local adversary wil always know that we are using tor, if we are the only one who is using tor.
- Tor bridges help hide this.

# Cryptocurrencies

- Crypto token used for trading
- Based on a "$\underline{\text{blockchain}}$" or a public ledger.
- Blockchain is an append only data structure (hash-chain). 

### Private blockchain 

- Permissioned
- Only authorized users are allowed to append.

### Public blockchain 
- Permissionless
- Anyone can append to the ledger
- No central authority.

1. [Txn start] 
2. broadcast to P2P network (nodes)
3. (validates the txn} [Validated txn]
4. multiple such txns form a block
5. Appended to an appendable public ledger (blockchain)
6. [Txn Verified]

## Bitcoin 

- P2P digital payment system.
- irreversible transactions.
- decentralized. No minting, not backed by any physical commodity
- No central bank to verify.
    - Verification is needed to prevent duplicate spending by copying bits.
- Predictable and capped currency supply.
- Coin production and verification is done by a network consensus.
-No coin, but one time use physical wallets are there.
- exchanged from wallet to wallet.
- wallets are represented by an address (it is the public key of the wallet)

### BTC txn

Suppose Alice $\xrightarrow{\text{1 BTC}}$ Bob

then the txn is broadcasted as:

```
Input: Txn that Alice got 1 BTC
Amount: 1 BTC
Output: 1 BTC to Bob's Address.
```

### Coin production

- Coin production happens through verification.
- Verifiers ($\underline{\text{Miners}}$) verify a batch of txn at once.
- in exchange of this they generate a few BTC for themselves.
- There is a proof of work scheme to ensure, txns have:

    1. Proper timestamp.
    2. currency production is rate limited

- There exists a txn fee also that miners can get.
- Leftover change is for miners to grab (Voluntarily left behind)

### 51% Attacks
- By a group of miners controlling $> 50\%$ of network's mining rate.
- They can prevent txns from being verified, hence halt the txn.
- reverse some txns while in network (before appending)
- This allows for double spending

## Escrow

- Dark web markets provide $\underline{\text{escrow services}}$.
- For buyers, they have to pay a registration fee
- For sellers they have to pay a modest account fee, that is reimbursed after a number of successful txns.
- Escrow acts as a trusted middleman.

### Steps:

1. Buyer requests the item from the seller.
2. Seller offers with price
3. Buyer sends BTC to escrow service.
4. escrow tells the seller that funds have been received.
5. Seller ships the item to the buyer.
6. Buyer confirms reception of the item to the escrow
7. Sscrow service transfers the amount to seller, keeping a fee for itself.

## Anonymity + BTC ??

- Wallets are Public/Private Key. Create as many as $\underline{\text{needed}}$
- No central authority
- Anonymity here is $\underline{\text{unlinkability of transactions}}$
- Ledger is $\underline{\text{public}}$, available forever
- transaction chains can be reconstructed.
- Adding dummy wallets still can give out source, destination pairs as a graph

If family of wallets can be pooled together as belonging to the same user, then no $\underline{\text{anonymity}}$.

Hence it is better to use Mixer services as they provide anonymity, but might charge a $\underline{\text{fee}}$

## Ethereum

- similarities with BTC:

    - public wallet
    - Each block $\rightarrow$ several txns
    - Proof of work.
- different in the sense:

    - Transactions include turing complete program with run when  blocks are processed
    - (Solidity programming language)
    - helps devs build decentralized applications

- These are called smart contracts
- These can be triggered at a set date/event happens etc.


### Ethereum Txn & Contracts:

- There are two types of accounts 
    - Externally Owned accounts (like BTC wallets)
    - Contract accounts (for smart contracts)

- send ether to contracts.
- send money from contracts to externally owned accounts.

### Smart Contracts

- programs that run on Eth blockchain.
- collection of code and data
- have balance and can send transactions over the network.
- User accounts send txn to the contract & c executes a function on the contract.
- To prevent $\infty$ running contracts it stops when gas runs out.

- Gas is the fuel for executing txn and contracts.
- Submitting txn and contracts to blockchain has an associated "gas" cost to be paid in ether, based on the complexity of operations.
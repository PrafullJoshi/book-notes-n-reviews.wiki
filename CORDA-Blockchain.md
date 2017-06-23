# Understanding Corda Blockchain
## Basic Key Concepts

1. Network

2. Ledger

3. States
- Represents a Fact on ledger
- Its immutable
- Evolves by making old state as Historic and creating new out of it
- Historic states are vaulted on store present on node

4. Contracts

5. Transactions

6. Flows
- Point to point (peer to peer) communication
- Built in Flows for Automation of common tasks
- No global broadcasts unlike other blockchains who does global broadcast of Transactions happened
- A flow (can be considered as a business workflow) is installed onto a Node in the CorDapp
- Node owner can trigger this flow using RPC
- No inside sandbox execution of flow (so open to use all JVM capabilities)
- Node registers its Flows, so that other Node can send a message to that flow
- SubFlow - a process under process of Parent flow. Parent flow will wait for Sub Flow to get executed.
- There is in built Library of Flows provided for CORDA to reuse for. 
- Many flows can be processed by Node concurrently and they survive Node Restarts, Upgrades as well (as they work on serialization of data)

7. Consensus
- Checking validity of the proposed transaction
- Validity Consensus - Signature validity 
- Uniqueness Consensus - Double spending validity, checked only by Notary service

8. Notaries
- Prevents Double Spends
- Optionally validates the transactions
- Network can have multiple Notaries running diff Consensus Algo
- notary is appointed
- Structure - Notary could be Single Node, Mutually Trusting Cluster, mutually distrusting cluster
- Consensus Algo - RAFT (high speed, high trust), BFT (low speed, low trust)
- While validating the transaction (and all previous transactions producing input to current one) Notary service should be same and that is why there is Notary Change options

9. Time Window
- Committing a transaction by a notary in given time frame..
- Time frame can be open in either end

10. Oracles
- Transaction contains a fact
- Oracle Service signs the Transaction if fact is true
- Uses Merkel Root hash calculations for verification

11. Nodes
- A JVM runtime instance running Corda Software on it
- Node has 2 interfaces 
   - Network Layer - For interacting with other nodes
   - RPC for node's owner

12. tradeoffs
- Permissioned Network
-- No anonymous parties involved
-- Facility to make use of off-ledger resolutions to deal with existing legal systems.
-- Sybil attacks are prevented without POW

- Point to Point 
-- No Broadcasts
-- Data privacy
-- Need to know basis data sharing (what to share, to whom and the order can be controlled)
-- Notary Services to replace Proof of work
-- Fresh key pairs for each transaction

- Corda uses UTXO model
- Legal system, backed by legal document
- Re uses JVM, SQL DB, Message Queues

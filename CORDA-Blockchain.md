# Understanding Corda Blockchain
## Basic Key Concepts

1. Network

2. Ledger

3. States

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

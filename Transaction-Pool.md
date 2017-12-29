## Introduction

Transaction pool is a core component that handles all the transactions in memory and stores them into different queue lists. 

Provides a public API to add, delete and query by transactions or queue.

Setup jobs to expire and process transactions.

Is responsible to broadcast transactions to other peers.

## Main Functionalities

* Verify transaction.
* Process transaction.

## Components

The queues that compound the transaction pool process flow are:
* **Bundled**: entry point for transactions
* **Queued**: 
* **Multisignature**: when transaction is multisignature and pending signatures.
* **Unconfirmed**: block creation will include these transactions.

Transactions can be added to the pool only through API (public and peer).

[[https://github.com/LucasIsasmendi/wiki-core-lisk-1.0.0/blob/master/images/wiki/tx-pool/queues_100p.png]]

### Jobs
Jobs are schedule based on config parameters.
* `transactionPoolNextBundle`: runs `processBundled` every broadcasts.broadcastInterval period, which gets transactions from **bundled** and after verify, validate and broadcast, move them to **queued** or **multisignature** list based on transaction type.
* `transactionPoolNextExpiry`: runs `expireTransactions` every 30000 seconds, which discard all expired transactions from **unconfirmed**, **queued** and **multisignature**. Transaction time out is based on transaction type.

### Methods

* **Add**:
  - queueTransaction
  -
  -
* **Delete**:
  - removeUnconfirmedTransaction
  -
  - expireTransactions
* **Query**:
  By id
  - transactionInPool
  - getUnconfirmedTransaction
  - getQueuedTransaction
  - getMultisignatureTransaction
  By list
  - getUnconfirmedTransactionList
  - getQueuedTransactionList
  - getMultisignatureTransactionList
  -
* **Process**:
  - processUnconfirmedTransaction
  - getMergedTransactionList
  -

## Use Cases

...

## Class

...
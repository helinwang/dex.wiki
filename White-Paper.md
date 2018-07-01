**Contents**
- Consensus Protocol
  - Why Dfinity Protocol
  - High-Level Overview
  - Open Participation
- Blockchain State
  - Account vs. UTXO
  - Matching Engine
- Future Directions
  - Validation Sharding
  - Light Client
  - Fast Sync
  - Discard Finalized Blocks

# Consensus Protocol

DEX implemented the Dfinity consensus protocol from scratch, feel free to refer to the [paper](https://dfinity.org/pdf-viewer/library/dfinity-consensus.pdf) for more details.

## Why Dfinity Consensus Protocol

Fast block time and quick time to finalization are crucial for the exchange's user experience. Binance's "block time" and "time to finalization" are instant - the result of sound engineering and centralized service. How can a decentralized exchange match the high expectation set by the centralized exchanges?

The slow block time comes from the fact that there are too many block producers, the block time cannot be reduced to very low. Otherwise, there will be too many forks. A simple approach is to select a very few numbers of block producers collectively run a consensus protocol. In my opinion, this introduces severe centralization risks. In comparison, Dfinity contains a decentralized random beacon, generating a stream of outputs over time. Everyone can participate in the block producing, but at each round, only a subset of nodes are selected by the random beacon to produce the block.

Finalization of the traditional blockchain system such as Bitcoin is likelihood based - there is always a small probability for reorganization however deep is the block buried. In the Dfinity consensus protocol, a transaction is finalized after three confirmations under normal operation. Normal operation is a likely event that happens when there is only one notarized block produced in the round. Near instance finalization is very important for the user experience - the user would not want to execute an order and only to find out the next day that the order execution was reverted.

There are more advantages especially well suited for exchange such as:

- prefer consistency over availability
- more predictable block time than PoW systems
- eliminates selfish mining and nothing-at-stake attack

For details, please refer to the Dfinity consensus paper.

## High-Level Overview
TODO

# Blockchain State
TODO

# Future Directions

## Validation Sharding

Signature verification is very slow, according to my [benchmark](https://github.com/helinwang/dex/issues/11), Ethereum's signature verification implementation can process 8200 verifications per second on a high-end CPU. Two orders of magnitudes slower than Binance's 1.4 million transactions per second. We will come nowhere close if there is no sharding involved.

In the same time, sharding order matching is not easy, different trading pairs share state: the user could want to trade on the ETH_BTC pair after traded on BTC on the BTC_USDT pair. Given the complexity and [matching orders are extremely fast](https://github.com/helinwang/dex/issues/11), we might not need to shard the order matching. However, updating account state is slow, that is a challenge.

One powerful tool the Dfinity consensus notarization provides is once one notarized block is received, one has great confidence on the validity of the block. Otherwise, 400 (the group size) frozen deposits could be taken away as a punishment. We can actually all the transaction in the notarized block is valid - a fraction of the nodes can verify and report the notarized block if any of the transaction is invalid.

## Light Client

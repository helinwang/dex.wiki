**Contents**
- Consensus Protocol
  - Why Dfinity Protocol
  - High-Level Overview
  - Block Time and Time to Finalization
  - Open Participation
- Blockchain State
  - Account vs. UTXO
  - Matching Engine
- Light Client
- Future Directions
  - Fast Sync
  - Discard Finalized Blocks
  - Networking and Authentication Sharding

# Consensus Protocol

DEX implemented the Dfinity consensus protocol from scratch, feel free to refer to the [paper](https://dfinity.org/pdf-viewer/library/dfinity-consensus.pdf) for more details.

## Why Dfinity Consensus Protocol

Fast block time and quick time to finalization are crucial for the exchange's user experience. Binance's "block time" and "time to finalization" are instant - the result of sound engineering and centralized service. How can a decentralized exchange match the high expectation set by centralized exchanges?

The slow block time comes from the fact that there are too many block producers, reducing the block time means increasing the chance of forming a fork. In my opinion, cutting the number of block producers by delegating block producing role to a few authorities introduces severe centralization risks. In comparison, Dfinity contains a decentralized random beacon, generating a stream of outputs over time. Everyone can participate in the block producing, but at each round, only a subset of nodes are selected to produce the block.
Author: SeongChan Lee <[sclee@codechain.io](mailto:sclee@codechain.io)>

Created: 2019-10-08

# 1. Motivation

The current CodeChain 2.0 implementation requires new nodes to replay the entire history of the blockchain from the genesis and synchronize with the best chain’s state. This initial sync process uses a large amount of resources. As the blockchain grows constantly, the required resources will grow constantly as well.

We introduce snapshot sync in CodeChain to reduce the resources used during the initial block synchronization process such as time, CPU, network bandwidth, disk space, and disk I/O usage.

# 2. Design

## 2.1. Non-goal

This proposal doesn’t attempt to solve the nothing-at-stake long range attack with the fabricated snapshot/history, which is an inherent vulnerability in a PoS network. Unlike Bitcoin, most PoS consensus algorithms are not fork-agnostic, so we assume that a fresh node has trusted bootstrap full nodes.

## 2.2. Overall sync process

1. A fresh node knows the `snapshot_block_header`, which is a header that contains a block hash (`snapshot_block_hash`) and a state root (`snapshot_state_root`) of the block where a snapshot was taken at. The header can be safely obtained from a `snapshot_block_hash` from a trusted source.
2. Download a snapshot

   1. A snapshot is made of multiple chunks. Start to download a chunk whose Merkle root is a `snapshot_state_root`:
`GetSnapshotChunks([snapshot_block_hash, [merkle_root]])`
   2. Build a Merkle tree from a downloaded chunk to reconstruct the chunk root. The chunk can be verified by comparing the reconstructed Merkle root with the Merkle root we know.
   3. Not all paths in a chunk from a Merkle root end with a `Leaf` node. They can end with a `Branch` node since the chunk doesn’t contain a full tree. The `Branch` nodes contain Merkle roots of child chunks. The Merkle roots are queued to fetch further chunks.
   4. Dequeue some Merkle roots from the queue and repeat the previous steps with the root until there is no Merkle root in the queue.

3. A state is restored. Start block synchronization from the `snapshot_block_header` to keep up with the tip.

## 2.3. Snapshot

![Snapshot%20Sync1|562x406](upload://wDovv51G6N2zqBo9VQAVr6LHr7g.png) 

A diagram of a state snapshot and its chunks. It is a smaller version(children=4, D=3) for illustrative purposes.

### 2.3.1. Chunk

A `chunk(root, D)` is a chunk that contains all nodes in a Merkle tree that satisfy all of these conditions:

* A node N is a descendant of the `root`
* `depth(root) <= depth(N) < depth(root) + D`

The nodes of `chunk(root, D)` satisfy a condition:

* The Merkle root of `chunk(root, D)` is the `root`.

In this format, we can verify each chunk individually by reconstructing the Merkle tree of the chunk and comparing its Merkle root with the known Merkle root. If you verify chunks from the trusted root to the leaves, you can extend the trust towards the leaves since. It means you can verify the entire state incrementally.

![Snapshot%20Sync2|570x289](upload://q2qVcC83SCOoCLITmYzzlfIaZlr.png) 

The figure above illustrates how a chunk and a subtree are different. A chunk is a generalization of a Merkle subtree, and thus, all subtrees are also chunks. A subtree contains all nodes of a tree that can be reached from a subtree root, while a chunk contains nodes that can reconstruct a chunk root by building a Merkle tree.

To avoid confusion, we call nodes at the end of a path in a chunk ‘terminal nodes’ (red ones in the figure) and the others, ‘non-terminal nodes’ (blue ones in the figure). A node in a Merkle tree is either a `Branch` node or a `Leaf` node. A `Leaf` node is a node that doesn’t have a child. Therefore, all `non-terminal nodes` are `Branch` nodes, but a `terminal node` can be either a `Leaf` or a `Branch`.

The depth of a chunk, which can be retrieved during reconstruction, cannot exceed the predefined constant D. D should neither be too large nor too small. A large D makes a chunk bigger, which will be a great burden for a node to process. A small D makes a chunk smaller, which will cut a state into more chunks and increase network and storage overheads. Thus, D = 4 is proposed.

If D = 4, a chunk can have children at most 16^4 = 65536. If every node is `Branch`, then the chunk’s size will be ~ (32 bytes per Merkle root * 16 Merkle roots per `Branch`) * 65536 = 32MB. However, a `Leaf` node doesn’t have a size limit by itself. The chunk size might grow indefinitely, but they usually contain a UTXO, which has an upper bound on its size (by a block limit). Thus, it won’t be a problem under normal circumstances with trusted bootstrap nodes. (TODO: should we have mitigation?)

We only store terminal nodes in a chunk to reduce duplications since `non-terminal nodes` can be reconstructed while building a Merkle tree from it.

### 2.3.2. Comparison to other snapshot sync methods

* Bitcoin AssumeUTXO: Snapshot proof is not a part of the consensus rule, so you have to sync blocks and replay it anyway.
* Parity's Warp Sync: The state is not verified incrementally while downloading chunks unless you trust the snapshot manifest, which is not a part of the consensus rule. 
* Go Ethereum's Fast Sync: It is implemented with interactively querying nodes of a state which isn't designed for static content distribution. Chunks easily be distributed over conventional CDNs or Bittorrent or IPFS.

## 2.4. Taking a snapshot

Start with a state root as a chunk root `r`. Next, retrieve all nodes that are either a leaf `L` with `depth(r) <= depth(L) < depth(r) + D`, or a branch `B` with `depth(B) = depth(r) + D - 1`. They are `terminal nodes` of a chunk, and a set of these nodes become a `chunk(r, D)`. Children of terminal Branch nodes become new chunk roots, and make chunks with its subtree recursively.

```
roots <- set { state_root }
while let Some(root) = roots.pop_any() {
  c = chunk(root, D);
  assert root == merklize(c)
  store(c)
  roots.insert(all children of terminal Branches in c)
}
```

### 2.4.1. Recommendations for snapshot taking interval

In an ideal situation, snapshots should be available for every block. However, there are issues that prevent the ideal situation from happening. Storage is one such issue. Snapshotting tasks might not be able to catch up with the block producing job due to its limited disk throughput. To mitigate this, the node will take a snapshot periodically. The time period should neither be too sparse nor too dense. The period `p` needs to be defined to minimize the cost function `E(snapshot cost) / p + E(block cost) * p`. (TBD: The cost should be measured after the implementation)

To maximize the availability of a snapshot, the period should be aligned by default.

Furthermore, the consensus module may have requirements as to which blocks are suitable for snapshots. For example, the current Tendermint PoS module implementation reads the state of the previous term when the term closes, therefore the snapshot must be taken at a term close to avoid looking up the state of the previous term.

For these reasons, the consensus module would suggest which blocks are suitable for the snapshotting. Tendermint PoS may use `term id % P` to decide the blocks, where `P` is the period in which snapshots are taken (TBD).

## 2.5. Messages and formats

The message format follows this spec: https://github.com/CodeChain-io/codechain/blob/master/spec/Block-Synchronization-Extension.md

### 2.5.1. Chunk format

`compress([terminal_node, ...])`

RLP list of terminal nodes. It is compressed with snappy.

### 2.5.2. Deprecated messages

`GetStateHead`, `StateHead`, `GetStateChunk`, `StateChunk` are deprecated in favor of `GetSnapshotChunks`, `SnapshotChunks`

### 2.5.3. GetSnapshotChunks([block_hash, [merkle_root,...]])

Identifier: `0x0A`

### 2.5.4. SnapshotChunks([[merkle_root, chunk], ...])

Identifier: `0x0B`

Responses to `GetSnapshotChunks([block_hash, [merkle_root,...]])`. It is possible to omit a pair of `[merkle_root, chunk]` when the chunk for the requested Merkle root is not available.

## See more

* CodeChain Snapshot Sync Proposal, 2019-10-16 CodeChain TechTalk - [slide](https://docs.google.com/presentation/d/1w0MGEBVuMbQKmuOznLFhIpDlj5uD0WtA75FsToO4z3M/edit?usp=sharing)
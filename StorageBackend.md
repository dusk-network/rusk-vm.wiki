State database backend.

What would be ideal for our state database, is a in-memory / on disk hybrid merkle tree.

# Parts

Flat append-only data, file.

Key-value store that maps hashes to offsets in the data file.

A way to recursively serialize/deserialize tree nodes.

An in-memory representation of the nodes, that transparantly link to either other in-memory nodes, or hashes of the children.

# Benefits

When executing a transaction, we cannot know beforehand if it will succed or not, so we need a cheap way of reverting state changes.

Using persistent data structures, a clone of the root is O(1). Only the nodes along the tree branches that are written to, needs to be read from disk and modified in memory.

Only when the block is finalized, we need to touch the disk. The intermediate states will not need to be written to disk.
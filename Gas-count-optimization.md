Some possible approaches to limit gas consumption, with the Transfer contract as an example.

# 1. Size of contract struct data types.

In memory size (mem::size_of) and Canon::encoded_len.

Example: The encoding of the Transfer contract is over 10k bytes in memory, and 

This leads to a lot of byte copying on each call, which can contribute to the gas expenditure.

One million gas is used solely for decoding the nested map structure.

Putting large fields behind another level of microkelvin::Link annotations can help reduce the size of structs.

# 2. Mind the size of arguments

At the moment the struct size of `Call` is 1312, and the encoded size 2526.

This needs some research to figure out why, in general encoded sizes should be _smaller_ than the in-memory representation.

In genereal, having one single enum for all possible call arguments is a waste of space, since each instance of the enum will neccesarily take up the space of the largest variant.

# 3. Reduce levels of function nesting

At the moment, the Transfer Contract contains the Tree structure, which contains the PoseidonTree, which in turn contains the NStack. One hypothesis is that this could lead to nested function calls that could be avoided. Needs more research however.

# 4. Research instruction count reduction

Create the smallest possible contract that just returns its argument, and build up from there including using more complicated datastructures.
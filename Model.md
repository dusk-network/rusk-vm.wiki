# The rusk-vm/canonical model.

The basic datastructure defining the network state is a simple map from contract ids to contracts.

```rust
/// The main network state, includes the full state of contracts.
#[derive(Clone, Default, Canon)]
pub struct NetworkState<E, S>
where
    S: Store,
{
    contracts: Map<ContractId, Contract, S, 17>,
    store: S,
    _marker: PhantomData<E>,
}
```

A contract is just a state and bytecode.

The state is kept as raw bytes in a buffer, since there is no way to name the actual type of the contract in a generic way.

```rust
/// A representation of a contract with a state and bytecode
#[derive(Clone, Canon)]
pub struct Contract {
    state: ContractState,
    code: Vec<u8>,
}
```

# Contract calls

On a contract call, the following things happen.

1. The VM creates a stack-frame and pushes it to the stack, this frame contains a WASMI-instance that comes loaded with the code of the contract.
2. The beginning of the 0-initialized wasm module memory is used temporarily as a scratch space, where the ContractState bytes and the arguments are copied.
3. Execution of the bytecode begins. The contract is responsible for reading its own state and to react to the arguments.
4. The VM expects the return value to be put in the scratch space, and in the case of a transaction, also the updated contract state.

# Canonical

A naive implementation of this would run into problems of size and efficiency, since a large map would have to be read and written on every single transaction. To get around this, copy-on-write recursive datastructures can be supported by the VM.

Say the contract needs a map, using a normal alloc based structure like the `std::hashmap` is out of the question, but with the help of the `canonical` and `microkelvin` crates, arbitrarily large maps can be efficiently supported.

Supported by two host calls, the `put` and `get`, nodes can be chained together into a merkle tree and efficiently updated. This is wrapped in a nice-to-use API behind the `Repr` type of `canonical`.

# Alloc vs non-alloc

Some parts of our stack has the requirement to support maps up to 17 levels deep. Without using an allocator we will have to reserve the space up front for a branch of 17 levels, even if we're actually only using, say 4 of them. In a tree with arity 4, since we're using merkle links, a node of the tree would take at least 32 * 4 = 128 bytes, 128 * 17 is already 2176, over 2kb of stack space!

Another issue is how we rely on delegation, every transaction needs to be sent through another contract to verify and pay for it. If we don't use allocation in our data, we will have to set a maximum transaction size.

Since some transactions can be tiny, while others might require larger proofs, there's really no sweet spot. We're either wasting a lot of bytes, or we're restricting the size too hard. Erring for extra large transaction at the expense of size however turned out to be a no-starter, since just having a 1kb size limit still ran into stack overflow errors. Not from runaway recursion, but just from stack bloat.

# Roadmap

Fortunately rust allows us to have a minimal allocator included in our contracts, and we can use Vec and its friends inside the contracts without pulling in the whole standard library.

Using hashmaps etc in the code could even be reasonable as long as they are small and ephemeral, but for anything serious we should still reach for the `microkelvin` structures.

The good news is that it will also simplify the `microkelvin` code, as well as removing the const requirement to specify maximum branch depth directly.

1st step will be to look around for `const_arrayvec` and replacing them with `alloc::Vec`. Most notably in the `microkelvin` - related repos such as `nstack`.

# Repr reference counting

An additional non-trivial performance boost could also be had were we to allow reference counted heap representations also in the hosted wasm environment

https://github.com/dusk-network/canonical/blob/master/canon/src/repr.rs

```rust
#[derive(Clone, Debug)]
/// A Repr to a value that is either local or in storage
pub enum Repr<T, S: Store> {
    /// Value is kept reference counted locally
    #[cfg(feature = "host")]
    Value {
        /// The reference counted value on the heap
        rc: Rc<T>,
        /// The cached identifier of the value, if any
        cached_ident: RefCell<Option<Box<S::Ident>>>,
    },

    /// Value is stored inline as bytes
    Inline {
        /// Thy bytes of the ident is used for the encoded value
        bytes: S::Ident,
        /// The length of the encoded value
        len: u8,
        /// Type of the represented type
        _marker: PhantomData<T>,
    },

    /// Value is represented by it's Identifier
    Ident {
        /// The value identifier
        ident: S::Ident,
        /// The store where to request the value
        store: S,
    },
}
```

This eliminates extra host calls on values already fetched, which could be a great speedup in certain cases.
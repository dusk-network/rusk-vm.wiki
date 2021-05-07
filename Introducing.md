
# Announcing rusk-vm 0.6.0-rc

Smart contracts in dusk network are powered by rusk-vm.

This is where the contract state root is stored, and where all WASM execution happens.

When a transaction is accepted in the rusk network it gets passed to rusk-vm to be executed.

![A visual representation of the rusk-vm architecture](img/rusk-vm.png "Rusk VM")

## Argument passing

All arguments are encoded with in canonical representation, which means contracts can call other contracts with very large collections as arguments, by just passing the root of the collection.

The dusk-abi and the canonical store then lazily provide the leaves of this collection to the contract that was called.

## Role in the stack

Rusk-vm sits under the [rusk](https://github.com/dusk-network/rusk) application, which deals with the consensus protocol and just forwards transactions to the vm, which applies them and returns the new state root.

The vm looks up the contract address in its merkle tree map, and begins executing.

## dusk-abi

Along with the release is the dusk-abi, for contract communication with the rusk-vm host.

The library contains the definitions neccesary to communicate with the host system, such as performing queries or transactions, getting the reference to the caller of the contract, and getting current block height.

The abi is also responsible for keeping track of the gas consumption of the contract.

## Host modules

The rusk-abi can also be extended with so called host-modules. This is also how the cryptographic heavy lifting for zero knowledge proofs are implemented. From the perspective of a contract, a host call and a call to another contract are equivalent and use the same calling conventions.

The library for defining host functions can be found at [rusk-abi](https://github.com/dusk-network/rusk/tree/master/rusk-abi).

## Simple example

An example contract computing fibbonaci numbers would look like this:

```rust
// query ids
pub const COMPUTE: u8 = 0;

#[derive(Clone, Canon, Debug)]
pub struct Fibonacci;

#[cfg(target_arch = "wasm32")]
mod hosted {
    use super::*;

    use canonical::{Canon, CanonError, Sink, Source};
    use dusk_abi::ReturnValue;

    const PAGE_SIZE: usize = 1024 * 4;

    impl Fibonacci {
        pub fn compute(&self, n: u64) -> u64 {
            if n < 2 {
                n
            } else {
                let callee = dusk_abi::callee();

                let a = dusk_abi::query::<_, u64>(&callee, &(COMPUTE, n - 1))
                    .unwrap();

                let b = dusk_abi::query::<_, u64>(&callee, &(COMPUTE, n - 2))
                    .unwrap();

                a + b
            }
        }
    }

    fn query(bytes: &mut [u8; PAGE_SIZE]) -> Result<(), CanonError> {
        let mut source = Source::new(&bytes[..]);

        // read self (noop).
        let slf = Fibonacci::decode(&mut source)?;

        // read query id
        let qid = u8::decode(&mut source)?;
        match qid {
            // read_value (&Self) -> i32
            COMPUTE => {
                // read arg
                let input = u64::decode(&mut source)?;
                let ret = slf.compute(input);

                let mut sink = Sink::new(&mut bytes[..]);

                ReturnValue::from_canon(&ret).encode(&mut sink);
                Ok(())
            }
            _ => panic!(""),
        }
    }

    #[no_mangle]
    fn q(bytes: &mut [u8; PAGE_SIZE]) {
        // todo, handle errors here
        let _ = query(bytes);
    }
}
```

The full code can be found in the rusk-vm/tests/contracts folder. In the near future the only part that the contract author will need to deal with is the `impl Fibonacci` part, the query and argument en/decoding will be derived automatically.

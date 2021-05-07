
# Announcing rusk-vm 0.x

Smart contracts in dusk network are powered by rusk-vm.

This is where the contract state root is stored, and where all WASM execution happens.

![A visual representation of the rusk-vm architecture](img/rusk-vm.png "Rusk VM")


## dusk-abi

Along with the release is the dusk-abi, for contract communication with the rusk-vm host.

The library contains the definitions neccesary to communicate with the host system, such as performing queries or transactions, getting the reference to the caller of the contract, and getting current block height.




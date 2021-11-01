# Rusk VM v2 Specification

## Introduction

Rusk VM is a stack-based virtual machine utilized as an execution layer of programme bytecode (referred to as smart contracts) within the Dusk Network protocol. Rusk VM is based on WebAssembly (Wasm from hereon), specifically Wasm32, meaning that Rusk VM has a 4-byte word size. Rusk VM has a linear ephemeral memory and offset-addressable linear persistent storage.

The benefits of basing the smart contract execution layer on Wasm are:

- Near-native execution speed for smart contracts,
- Expansive array of tools and solutions available for Wasm.

## Differences with EVM

EVM is a stack-based virtual machine utilized as an execution layer of programme bytecode within the Ethereum protocol (as well as other EVM-compatible protocols such as Binance Smart Chain).

The differences between the EVM and Rusk VM are listed below:

| - | EVM | Rusk VM |
| --- | --- | --- |
| **Based on** | - | Wasm |
| **Word size** | 32 bytes | 4 bytes |
| **Storage** | Merklized key-value persistent | offset-addressable linear persistent |
| **Higher-level language** | Solidity, Vyper | Cake! |
| **Native zero-knowledge proof verification** | no | yes (PLONK) |

## Opcodes

*Opcode* (an abbreviation of *operation code*) is a machine language instuction specifying the operation to be performed.

[pwasm-utils](https://github.com/paritytech/wasm-utils) defines 172 different opcodes, however, a number of native opcodes were omitted from the Rusk VM specification due to being related to floating-point arithmetic (which is not supported by Rusk VM, due to the deterministic nature of the underlying protocol). Therefore, Rusk VM supports 104 opcodes grouped into 16 instruction types:

- Unreachable
- Nop
- ControlFlow
- Local
- Global
- Load
- Store
- CurrentMemory
- GrowMemory
- Const
- IntegerComparison
- Bit
- Add
- Mul
- Div
- Conversion

The supported opcodes are listed below.

| Instruction | Opcode | Instruction-Type |
| --- | --- | --- |
| UNREACHABLE | `0x00` | Unreachable |
| NOP | `0x01` | Nop |
| BLOCK | `0x02` | ControlFlow |
| LOOP | `0x03` | ControlFlow |
| IF | `0x04` | ControlFlow |
| ELSE | `0x05` | ControlFlow |
| END | `0x0b` | ControlFlow |
| BR | `0x0c` | ControlFlow |
| BRIF | `0x0d` | ControlFlow |
| BRTABLE | `0x0e` | ControlFlow |
| RETURN | `0x0f` | ControlFlow |
| CALL | `0x10` | ControlFlow |
| CALLINDIRECT | `0x11` | ControlFlow |
| DROP | `0x1a` | ControlFlow |
| SELECT | `0x1b` | ControlFlow |
| GETLOCAL | `0x20` | Local |
| SETLOCAL | `0x21` | Local |
| TEELOCAL | `0x22` | Local |
| GETGLOBAL | `0x23` | Global |
| SETGLOBAL | `0x24` | Global |
| I32LOAD | `0x28` | Load |
| I64LOAD | `0x29` | Load |
| I32LOAD8S | `0x2c` | Load |
| I32LOAD8U | `0x2d` | Load |
| I32LOAD16S | `0x2e` | Load |
| I32LOAD16U | `0x2f` | Load |
| I64LOAD8S | `0x30` | Load |
| I64LOAD8U | `0x31` | Load |
| I64LOAD16S | `0x32` | Load |
| I64LOAD16U | `0x33` | Load |
| I64LOAD32S | `0x34` | Load |
| I64LOAD32U | `0x35` | Load |
| I32STORE | `0x36` | Store |
| I64STORE | `0x37` | Store |
| I32STORE8 | `0x3a` | Store |
| I32STORE16 | `0x3b` | Store |
| I64STORE8 | `0x3c` | Store |
| I64STORE16 | `0x3d` | Store |
| I64STORE32 | `0x3e` | Store |
| CURRENTMEMORY | `0x3f` | CurrentMemory |
| GROWMEMORY | `0x40` | GrowMemory |
| I32CONST | `0x41` | Const |
| I64CONST | `0x42` | Const |
| I32EQZ | `0x45` | IntegerComparison |
| I32EQ | `0x46` | IntegerComparison |
| I32NE | `0x47` | IntegerComparison |
| I32LTS | `0x48` | IntegerComparison |
| I32LTU | `0x49` | IntegerComparison |
| I32GTS | `0x4a` | IntegerComparison |
| I32GTU | `0x4b` | IntegerComparison |
| I32LES | `0x4c` | IntegerComparison |
| I32LEU | `0x4d` | IntegerComparison |
| I32GES | `0x4e` | IntegerComparison |
| I32GEU | `0x4f` | IntegerComparison |
| I64EQZ | `0x50` | IntegerComparison |
| I64EQ | `0x51` | IntegerComparison |
| I64NE | `0x52` | IntegerComparison |
| I64LTS | `0x53` | IntegerComparison |
| I64LTU | `0x54` | IntegerComparison |
| I64GTS | `0x55` | IntegerComparison |
| I64GTU | `0x56` | IntegerComparison |
| I64LES | `0x57` | IntegerComparison |
| I64LEU | `0x58` | IntegerComparison |
| I64GES | `0x59` | IntegerComparison |
| I64GEU | `0x5a` | IntegerComparison |
| I32CLZ | `0x67` | Bit |
| I32CTZ | `0x68` | Bit |
| I32POPCNT | `0x69` | Bit |
| I32ADD | `0x6a` | Add |
| I32SUB | `0x6b` | Add |
| I32MUL | `0x6c` | Mul |
| I32DIVS | `0x6d` | Div |
| I32DIVU | `0x6e` | Div |
| I32REMS | `0x6f` | Div |
| I32REMU | `0x70` | Div |
| I32AND | `0x71` | Bit |
| I32OR | `0x72` | Bit |
| I32XOR | `0x73` | Bit |
| I32SHL | `0x74` | Bit |
| I32SHRS | `0x75` | Bit |
| I32SHRU | `0x76` | Bit |
| I32ROTL | `0x77` | Bit |
| I32ROTR | `0x78` | Bit |
| I64CLZ | `0x79` | Bit |
| I64CTZ | `0x7a` | Bit |
| I64POPCNT | `0x7b` | Bit |
| I64ADD | `0x7c` | Add |
| I64SUB | `0x7d` | Add |
| I64MUL | `0x7e` | Mul |
| I64DIVS | `0x7f` | Div |
| I64DIVU | `0x80` | Div |
| I64REMS | `0x81` | Div |
| I64REMU | `0x82` | Div |
| I64AND | `0x83` | Bit |
| I64OR | `0x84` | Bit |
| I64XOR | `0x85` | Bit |
| I64SHL | `0x86` | Bit |
| I64SHRS | `0x87` | Bit |
| I64SHRU | `0x88` | Bit |
| I64ROTL | `0x89` | Bit |
| I64ROTR | `0x8a` | Bit |
| I32WRAPI64 | `0xa7` | Conversion |
| I64EXTENDSI32 | `0xac` | Conversion |
| I64EXTENDUI32 | `0xad` | Conversion |


## External Modules

*External modules* are a programmes that are accessible to Rusk VM via a *host function*.

Rusk VM defines 14 accessible external modules grouped into 3 module types:

- Cryptography
- Storage
- Context

The supported external modules are categorized below.

### Cryptography

Cryptography external modules enable Rusk VM to natively support cryptographic operation which are commonly utilized in the smart contracts targeting the use cases of the underlying protocol.

| Module | Input | Output | Description |
| --- | --- | --- | --- |
| POSEIDON_HASH | `Vec<BlsScalar>` | `BlsScalar` | Zero-knowledge-friendly hash function (Poseidon). |
| VERIFY_PROOF | `Vec<u8>; Vec<u8>; Vec<PublicInput>` | `bool` | Zero-knowledge proof (PLONK) verification function. |
| VERIFY_SCHNORR_SIGN | `Signature; PublicKey; BlsScalar` | `bool` | Cryptographic signature (Schnorr) verification function. |

### Storage

Storage external modules enable Rusk VM to access and interact with persistent storage.

| Module | Input | Output | Description |
| --- | --- | --- | --- |
| PUT | `bytes`  | `ContentId` | Puts an array of bytes into the persistent storage. |
| GET | `ContentId` | `Reference`  | Gets an array of bytes from the persistent storage. |

### Context

Context external modules enable Rusk VM to be context-aware, as well as being capable of initiating inter-contract calls.

| Module | Input | Output | Description |
| --- | --- | --- | --- |
| CALLER | - | `ContractId` | Returns the address of the smart contract responsible for creating the current instance. |
| CALLEE | - | `ContractId` | Returns the address of the smart contract being executed by the instance.  |
| GAS | `i32` | - | Deducts gas from the instance. |
| GAS_CONSUMED | - | `u64` | Returns the amount of gas comsumed in the instance. |
| GAS_LEFT | - | `u64` | Returns the amount of gas left in the instance. |
| BLOCK_HEIGHT | - | `u64` | Returns the current block height. |
| PAYMENT_INFO | `ContractId` | `PaymentInfo`  | Returns the payment data |
| QUERY | `ContractId; Query` | `ResultValue; CanonError` | An inter-contract call which doesn't mutate the sendee state. |
| TRANSACT | `ContractId; Transaction` | `ReturnValue; CanonError` | A inter-contract call which mutates the sendee state.|

## Memory

Rusk VM feature a linear ephemeral memory with a standard Wasm memory page size of 64KB. GROWMEMORY opcode grows the memory by `n* 64KB`, where `n` is the input that the opcode takes.

## Storage

The smart contract storage is offset-addressable persistent byte array.

The smart contract state is comprised of a tuple of the bytecode offset and state offset, where the latter can change between transactions. After the application of the transaction to the state (if the transaction mutates the smart contract state), the tuple is updated with the new state offset.

The model is illustrated below:

| Transaction | State |
| --- | --- |
| `add_bytes[wasm_code]` | `[wasm_code] <<state_offset[1378]`|
| `add_bytes[contract_state]` | `[wasm_code] [contract_state1] <<state_offset[1412]` |
| `add_bytes[contract_state]` | `[wasm_code] [contract_state1] [contract_state2] <<state_offset[1428]` |

## Global State

Global state is represented in a form of a Merklized Radix Trie, in which each leaf is represents an account.


## Serialization

Rusk VM utilizes [*rkyv*](https://crates.io/crates/rkyv) for handling the serialization/deserialization of FFI with the host as well as the transaction contents.

The byte order is assumed to be little-endian.

Using the format guarantees that the types used in smart contracts will be uniform across both the memory running in the instance of Wasm and handling the FFI with the host.

## To Be Defined

| Parameter | Value |
| --- | --- |
| Stack depth | N/A |
| Call depth | N/A |
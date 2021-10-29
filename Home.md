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

Wasm defines 172 different opcodes in the specification. However, a number of the Wasm-native opcodes were omitted from the Rusk VM specification due to being related to floating-point arithmetic (which is not supported by Rusk VM, due to the deterministic nature of the underlying protocol). Therefore, Rusk VM supports 95 opcodes grouped into 17 instruction types:

- Unreachable
- Nop
- Control Flow
- Local
- Global
- Load
- Store
- Current Memory
- Grow Memory
- Const
- Integer Comparison
- Bit
- Add
- Mul
- Div
- Conversion
- Reinterpretation

The supported opcodes are categorized below.

### Unreachable

| Instruction | Opcode |
| --- | --- |
| UNREACHABLE | `0x00` | 

### NOP

| Instruction | Opcode |
| --- | --- |
| NOP | `0x01` |

### Control Flow

| Instruction | Opcode |
| --- | --- |
| BLOCK | `0x02` | 
| LOOP | `0x03` | 
| IF | `0x04` | 
| ELSE | `0x05` | 
| END | `0x0b` | 
| BR | `0x0c` | 
| BRIF | `0x0d` | 
| BRTABLE | `0x0e` | 
| RETURN | `0x0f` | 
| CALL | `0x10` | 
| CALLINDIRECT | `0x11` | 
| DROP | `0x1a` | 
| SELECT | `0x1b` | 

### Local

| Instruction | Opcode |
| --- | --- |
| GETLOCAL | `0x20` | 
| SETLOCAL | `0x21` | 
| TEELOCAL | `0x22` | 

### Global

| Instruction | Opcode |
| --- | --- |
| GETGLOBAL | `0x23` | 
| SETGLOBAL | `0x24` | 

### Load

| Instruction | Opcode |
| --- | --- |
| I32LOAD | `0x28` | 
| I64LOAD | `0x29` | 
| I32LOAD8S | `0x2c` | 
| I32LOAD8U | `0x2d` | 
| I32LOAD16S | `0x2e` | 
| I32LOAD16U | `0x2f` | 
| I64LOAD8S | `0x30` | 
| I64LOAD8U | `0x31` | 
| I64LOAD16S | `0x32` | 
| I64LOAD16U | `0x33` | 
| I64LOAD32S | `0x34` | 
| I64LOAD32U | `0x35` | 

### Store

| Instruction | Opcode |
| --- | --- |
| I32STORE | `0x36` | 
| I64STORE | `0x37` | 
| I32STORE8 | `0x3a` | 
| I32STORE16 | `0x3b` | 
| I64STORE8 | `0x3c` | 
| I64STORE16 | `0x3d` | 
| I64STORE32 | `0x3e` | 

### Current Memory

| Instruction | Opcode |
| --- | --- |
| CURRENTMEMORY | `0x3f` | 

### Grow Memory

| Instruction | Opcode |
| --- | --- |

### Const

| Instruction | Opcode |
| --- | --- |
| I32CONST | `0x41` | 
| I64CONST | `0x42` | 

### Integer Comparison

| Instruction | Opcode |
| --- | --- |
| I32EQZ | `0x45` | 
| I32EQ | `0x46` | 
| I32NE | `0x47` | 
| I32LTS | `0x48` | 
| I32LTU | `0x49` | 
| I32GTS | `0x4a` | 
| I32GTU | `0x4b` | 
| I32LES | `0x4c` | 
| I32LEU | `0x4d` | 
| I32GES | `0x4e` | 
| I32GEU | `0x4f` | 
| I64EQZ | `0x50` | 
| I64EQ | `0x51` | 
| I64NE | `0x52` | 
| I64LTS | `0x53` | 
| I64LTU | `0x54` | 
| I64GTS | `0x55` | 
| I64GTU | `0x56` | 
| I64LES | `0x57` | 
| I64LEU | `0x58` | 
| I64GES | `0x59` | 
| I64GEU | `0x5a` | 

### Bit

| Instruction | Opcode |
| --- | --- |
| I32CLZ | `0x67` | 
| I32CTZ | `0x68` | 
| I32POPCNT | `0x69` | 
| I64AND | `0x83` | 
| I64OR | `0x84` | 
| I64XOR | `0x85` | 
| I64SHL | `0x86` | 
| I64SHRS | `0x87` | 
| I64SHRU | `0x88` | 
| I64ROTL | `0x89` | 
| I64ROTR | `0x8a` | 

### Add

| Instruction | Opcode |
| --- | --- |
| I32ADD | `0x6a` | 
| I32SUB | `0x6b` | 
| I64ADD | `0x7c` | 
| I64SUB | `0x7d` | 

### Mul

| Instruction | Opcode |
| --- | --- |
| I32MUL | `0x6c` | 
| I64MUL | `0x7e` | 

### Div

| Instruction | Opcode |
| --- | --- |
| I32DIVS | `0x6d` | 
| I32DIVU | `0x6e` | 
| I32REMS | `0x6f` | 
| I32REMU | `0x70` | 
| I64DIVS | `0x7f` | 
| I64DIVU | `0x80` | 
| I64REMS | `0x81` | 
| I64REMU | `0x82` | 

### Conversion

| Instruction | Opcode |
| --- | --- |
| I32WRAPI64 | `0xa7` | 
| I64EXTENDSI32 | `0xac` | 
| I64EXTENDUI32 | `0xad` | 

### Reinterpretation

| Instruction | Opcode |
| --- | --- |
| I32REINTERPRETF32 | `0xbc` | 
| I64REINTERPRETF64 | `0xbd` | 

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
| VERIFY_PROOF | `Vec<u8>, Vec<u8>; Vec<PublicInput>` | `bool` | Zero-knowledge proof (PLONK) verification function. |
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
| CALLER | - | `ContractId` | Returns the address of the smart contract responsible for instantiating the instance (if . |
| CALLEE | - | `ContractId` | Returns the address of the smart contract being executed by the instance.  |
| GAS | `i32` | - | Deducts gas from the instance. |
| GAS_CONSUMED | - | `u64` | Returns the amount of gas comsumed in the instance. |
| GAS_LEFT | - | `u64` | Returns the amount of gas left in the instance. |
| BLOCK_HEIGHT | - | `u64` | Returns the current block height. |
| PAYMENT_INFO | `ContractId` | `PaymentInfo`  | Returns the payment data |
| QUERY | `ContractId; Query` | `ResultValue; CanonError` | An inter-contract call which doesn't mutate the sendee state. |
| TRANSACT | `slf; ContractId; Transaction` | `ReturnValue; CanonError` | A inter-contract call which mutates the sendee state.|

## Memory

Rusk VM feature a linear ephemeral memory with a standard Wasm memory page size of 64KB. GROWMEMORY opcode grows the memory by 64KB.

## Storage

The smart contract storage is offset-addressable persistent byte array.

The smart contract state is comprised of a tuple of the bytecode offset and state offset, where the latter can change between transaction. After the application of the transaction to the state (if the transaction mutates the smart contract state), the tuple is updated with the new state offset.

The model is illustrated below:

| Transaction | State |
| --- | --- |
| `add_bytes[wasm_code]` | `[wasm_code] <<state_offset[1378]`|
| `add_bytes[contract_state]` | `[wasm_code] [contract_state1] <<state_offset[1412]` |
| `add_bytes[contract_state]` | `[wasm_code] [contract_state1] [contract_state2] <<state_offset[1428]` |

## Global State

Global state is represented in a form of a Merklized Radix Trie, in which each leaf is represent a smart contract account.


## Serialization

Rusk VM utilizes *rkyv* for handling the serialization/deserialization of FFI with the host as well as the transaction contents.

The byte order is assumed to be little-endian.

Using the format guarantees that the types used in smart contracts will be uniform across both the memory running in the instance of Wasm and handling the FFI with the host.

## To Be Defined

| Parameter | Value |
| --- | --- |
| Stack depth | N/A |
| Call depth | N/A |
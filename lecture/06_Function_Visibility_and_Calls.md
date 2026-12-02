# Function Visibility and Calls

## 📘 Introduction

Function visibility determines how a function can be called, whereas the call type determines how the function is actually executed by the EVM.

The distinction between **internal calls** and **external calls** affects:

- how data is passed
- how gas is consumed
- how the execution context is managed

Understanding these distinctions is essential for writing efficient and secure smart contracts.

---

## 🧠 Overview

Solidity provides four function visibility specifiers:

| Visibility | Internal call | External call |
|---|---|---|
| `external` | No | Yes |
| `internal` | Yes | No |
| `public` | Yes | Yes |
| `private` | Yes (defining contract only) | No |

An `internal` function is accessible within its defining contract and derived contracts. A `private` function is accessible only within its defining contract.

This lecture focuses on `external`, `internal`, and `public` functions.

---

## 🔹 Calling `external` functions

### 📌 Definition

An `external` function must be invoked through an external call. Externally accessible functions can be invoked by:

- an externally owned account (EOA) through a transaction
- another contract
- the same contract using `this.functionName()`

Frontends (dApps) and RPC tools can also interact with externally accessible functions, either by submitting transactions or by simulating calls using `eth_call` (e.g., `cast call`).

```solidity
function A() public {
    // B();    // Compilation error
    this.B();  // Valid external call
}

function B() external {
    // Function logic
}
```

### ⚙️ How it works

- Contract-to-contract calls are external calls that can invoke
functions declared as `public` or `external`. They typically use the EVM opcodes `CALL` or `STATICCALL` (which enforces read-only execution).
- A new execution context is created for a contract-to-contract call.
- Function selectors and arguments are ABI-encoded into calldata.

An **execution context** includes:

- `msg.sender`
- `msg.value`
- calldata
- memory
- stack
- available gas
- the executing contract's address (`address(this)`)

**ABI encoding** converts function arguments into a standardized binary representation. For ordinary external function calls, a four-byte function selector precedes the encoded arguments.

### EOA-to-contract vs. contract-to-contract calls

When an EOA sends a transaction to a contract, the EVM starts executing the target contract's bytecode directly, establishing the initial execution context.

When a contract calls another contract, the EVM typically executes a `CALL` or `STATICCALL` opcode to create a new execution context.

Therefore, an EOA-to-contract transaction does not require a `CALL` opcode.

```mermaid
sequenceDiagram
    participant EOA
    participant A as Contract A
    participant B as Contract B
    EOA->>A: Transaction (no CALL opcode)
    Note over A: msg.sender = EOA
    A->>B: CALL or STATICCALL
    Note over B: msg.sender = address(A)
    B-->>A: Return data
```

### `CALL` vs. `STATICCALL`

| Opcode | State modification | ETH transfer | Typical high-level external call |
|---|---|---|---|
| `CALL` | Allowed outside a static context | Allowed | `nonpayable`, `payable` |
| `STATICCALL` | Prohibited | Not allowed | `view`, `pure` |

Both opcodes create a new execution context. `STATICCALL` enforces read-only execution at the EVM level, including in subsequent subcalls. An attempt to modify storage or emit an event in a static context causes the offending call to fail.

The EVM does not distinguish `view` from `pure` through separate opcodes. The additional restriction on state reads in `pure` functions is enforced by the Solidity compiler.

These opcode mappings apply to ordinary high-level external calls between contracts on modern EVM targets, not internal calls or library calls.


### 🔑 Key properties

| Property | Description |
|---|---|
| Context | New execution context |
| `msg.sender` | Set to the immediate caller for ordinary calls |
| ABI | Used for function arguments and return values |
| Gas | Generally higher than equivalent internal calls |

### Example

```solidity
contract ExternalExample {
    function sum(uint[] calldata values) external pure returns (uint total) {
        for (uint i = 0; i < values.length; i++) {
            total += values[i];
        }
    }
}
```

---

## 🔹 Calling `internal` functions

### 📌 Definition

An internal function can be invoked directly within its defining contract or a derived contract through inheritance.

```solidity
function A() public {
    B(); // internal call
}

function B() internal {
    // function logic
}
```

An internal call runs within the existing EVM execution context. It does not create a new message call or require external-call ABI encoding.

An EOA cannot directly invoke an internal function, but it can invoke an externally accessible function that subsequently calls an internal function.

### ⚙️ How it works

- Typically compiled into EVM jumps or inlined by the compiler.
- Reuses the existing execution context.
- Does not require ABI encoding for the call itself.

### 🔑 Key properties

| Property | Description |
|---|---|
| Context | Same execution context |
| `msg.sender` | Unchanged |
| ABI | No external-call encoding required |
| Gas | Generally lower than equivalent external calls |

### Example

```solidity
contract InternalExample {
    uint[] internal data = [10, 20, 30];

    function _sum(uint[] storage arr) internal view returns (uint total) {
        for (uint i = 0; i < arr.length; i++) {
            total += arr[i];
        }
    }

    function getTotal() public view returns (uint) {
        return _sum(data);
    }
}
```

Here, `_sum(data)` receives a storage reference without copying the array into memory.

---

## 🔹 Calling `public` functions

### 📌 Definition

A `public` function supports both internal and external calls. Its execution depends on how it is invoked.

### 🔑 Key insight

| Call type | Behavior |
|---|---|
| Internal (`f(x)`) | Typically jumps or inlining |
| External (`this.f(x)`) | `CALL` or `STATICCALL`, with ABI encoding |

### ⚙️ Behavior breakdown

#### Internal call

```solidity
double(y);
```

- Same execution context
- No external-call ABI encoding
- Generally lower gas overhead

#### External call

```solidity
this.double(y);
```

- New execution context
- ABI encoding required
- Generally higher gas overhead

### Example

```solidity
contract PublicExample {
    function double(uint x) public pure returns (uint) {
        return x * 2;
    }

    function testCalls(uint y) public view returns (uint) {
        uint internalResult = double(y);      // internal call
        uint externalResult = this.double(y); // external call
        return internalResult + externalResult;
    }
}
```

Since `double()` is `pure`, the external call in this example normally uses `STATICCALL` on modern EVM targets.

---

## 🔥 Key difference: `msg.sender`

Assume that an EOA invokes function `A()` of the following contract:

```solidity
contract Test {
    function A() public view returns (address, address) {
        address internalSender = B();      // internal call
        address externalSender = this.B(); // external call
        return (internalSender, externalSender);
    }

    function B() public view returns (address) {
        return msg.sender;
    }
}
```

### Internal call (`B()`)

```text
msg.sender = EOA address
```

The original execution context is preserved.

### External call (`this.B()`)

```text
msg.sender = address(this)
```

Because `this.B()` creates a new message call, the contract itself becomes the caller of `B()`.

---

## Cross-contract calls and `msg.sender`

Consider the following external call chain involving `public` functions:

```text
EOA → A → B → C
```

Here, A, B, and C are three separate contracts. Assume ordinary calls, not `delegatecall`.

When execution reaches contract **C**:

```text
msg.sender = address(B)
```

Neither A nor the original EOA is the immediate caller of C.

### ⚙️ What happens under the hood

Each step enters a new execution context:

1. EOA invokes A through a transaction: in A, `msg.sender` is the EOA address.
2. A calls B: in B, `msg.sender` is the address of A.
3. B calls C: in C, `msg.sender` is the address of B.

### 🔑 Key insight

For ordinary external calls, `msg.sender` identifies the immediate caller, which need not be the original transaction sender. Internal calls preserve `msg.sender`.

---

## ✅ Use cases

| Visibility | Typical use |
|---|---|
| `external` | Entry points intended for EOAs, dApps, or other contracts |
| `internal` | Reusable logic within the contract and its derived contracts |
| `public` | Functions that must be both internally reusable and externally accessible |
| `private` | Helpers intended only for the defining contract |

Note that `private` visibility does not make on-chain data confidential.

---

## ⛽ Gas cost summary

For equivalent function logic, an internal call (`f()`) generally has less call overhead than an external call (`this.f()` or a cross-contract call).

External calls typically incur additional gas costs because of message-call overhead and ABI encoding/decoding. Actual gas consumption depends on the function implementation, data locations, compiler optimizations, and execution conditions.

---

## References

- [Solidity documentation: Visibility and getters](https://docs.soliditylang.org/en/latest/contracts.html#visibility-and-getters)
- [Solidity documentation: Function calls](https://docs.soliditylang.org/en/latest/control-structures.html#function-calls)
- [Solidity documentation: Contract ABI specification](https://docs.soliditylang.org/en/latest/abi-spec.html)

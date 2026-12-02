# Function Call Types in Solidity

## 📘 Introduction

In Solidity, the way a function is called — **external, internal, or public** — affects:

- how data is passed
- how gas is consumed
- how accessible the function is

Understanding these distinctions is essential for writing **efficient and secure smart contracts**.

---

## 🧠 Overview

Solidity provides three function visibility types relevant to the distinction between internal and external calls:

- `external` (external calls only)
- `internal` (internal calls only)
- `public` (both internal and external calls)

---

## 🔹 `external` Function Calls

### 📌 Definition

An **external call** occurs when a function is invoked via:

- an externally owned account (EOA)
- another contract
- a frontend (dApp)
- RPC tools (e.g., `cast call`)
- or via `this.functionName()`

```solidity
function A() public {
    this.B(); // external call
}
```

### ⚙️ How It Works

- Executed via EVM **CALL opcode**
- Creates a **new execution context**
- Requires **ABI encoding/decoding**

An **execution context** is the complete environment in which a function or contract call is executed. It includes:
- `msg.sender`
- `msg.value`
- calldata
- memory
- stack
- gas
- the currently executing contract (`address(this)`)

**ABI encoding** converts function calls and their arguments into a standardized binary format that can be decoded by the receiving smart contract.

### 🔑 Key Properties

| Property | Description |
|----------|------------|
| Context | New execution context |
| msg.sender | Changes |
| ABI | Required |
| Gas | Higher |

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

## 🔹 `internal` Function Calls

### 📌 Definition

An **internal call** occurs when a function is invoked directly:

- from within the same contract
- or from within a derived contract (through inheritance)

```solidity
function A() public {
    B(); // Internal call
}
```

Internal calls are executed within the same EVM execution context, without requiring ABI encoding or creating a new message call.

An EOA (Externally Owned Account) cannot directly perform internal function calls. It can only invoke externally accessible contract functions through transactions.

### ⚙️ How It Works

- Compiled into EVM **JUMP**
- Same execution context
- No ABI encoding

### 🔑 Key Properties

| Property | Description |
|----------|------------|
| Context | Same |
| msg.sender | Unchanged |
| ABI | Not used |
| Gas | Lower |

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

---

## 🔹 `public` Function Calls

### 📌 Definition

A **public function** can be called:

- internally (like an internal call)
- or externally (like an external call)

👉 It behaves differently depending on how it is invoked.


### 🔑 Key Insight

> A `public` function has **dual behavior**

| Call Type | Behavior |
|----------|--------|
| Internal (`f(x)`) | JUMP (cheap) |
| External (`this.f(x)`) | CALL (ABI-encoded) |


### ⚙️ Behavior Breakdown

#### ✅ Internal Call

```solidity
double(y);
```

- Same execution context
- No ABI encoding
- Lower gas cost

#### ✅ External Call

```solidity
this.double(y);
```

- New execution context
- ABI encoding required
- Higher gas cost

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

---

## 🔥 Key Difference: `msg.sender`

```solidity
contract Test {
    function A() public {
        B();          // internal call
        this.B();     // external call
    }

    function B() public view returns (address) {
        return msg.sender;
    }
}
```

### Internal call

```text
msg.sender = EOA
```

### External call

```text
msg.sender = address(this)
```

👉 Because a new execution context is created, the contract becomes the caller.

👉 Because a new message call (CALL opcode) is created, the caller becomes address(this).

---

## Cross-Contract Calls and `msg.sender`

Consider the following external call chain involving `public` functions:

```text
EOA → A → B → C
```

When execution reaches contract **C**:

```text
msg.sender = B
```

👉 Not A
👉 Not the original EOA

### ⚙️ What’s Happening Under the Hood

Each step creates a new **message call (CALL opcode)**:

1. EOA calls A: In contract A → `msg.sender = EOA`
2. A calls B: In contract B → `msg.sender = A`
3. B calls C: In contract C → `msg.sender = B`

At each step, the caller changes.

### 🔑 Key Insight

> `msg.sender` is always the **immediate caller**, not the original transaction sender.

---

## ✅ Use Cases

### 🔹 Use `external`

- For:
  - dApps
  - other contracts
  - EOAs

### 🔹 Use `internal`

- For:
  - internal logic
  - helper functions
  - encapsulation

### 🔹 Use `public`

- When a function must be:
  - internally reusable
  - externally accessible

---

## ⛽ Gas Cost Summary

### Function Call Execution
internal call (`X()`) < external call (`this.X()` or cross-contract calls)

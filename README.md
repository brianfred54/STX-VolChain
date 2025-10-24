

# STX-VolChain - Decentralized Peer-to-Peer BTC Options Protocol**

## 🧭 Overview

This smart contract implements a **decentralized peer-to-peer (P2P) options trading platform** for **Bitcoin (BTC)** using an **internal accounting mechanism**.
It allows users to **deposit BTC (tracked internally)**, **create options (CALL/PUT)**, **buy/sell options**, and **exercise or expire them** based on **on-chain oracle price data**.

All operations occur **on-chain**, without centralized custody or intermediaries, ensuring transparent and trust-minimized trading.

---

## ⚙️ **Core Features**

### 🪙 BTC Balance Management

* Users can **deposit** and **withdraw** BTC tokens (internally tracked).
* BTC is not real BTC on the Bitcoin network — it is **represented internally** within the contract (simulating wrapped BTC or tokenized BTC).
* Secure **transfers between users** are handled by internal functions.

### 📈 Option Creation

* Any user can **create** a CALL or PUT option with parameters such as:

  * Strike price
  * Premium
  * Expiry block height
  * BTC amount
* The creator deposits the BTC collateral when creating the option.

### 🧑‍🤝‍🧑 Option Ownership

* Users can create, purchase, or exercise options.
* A `UserOptions` map keeps track of each user’s **created** and **purchased** option IDs (up to 20 each).

### 🛒 Option Trading

* Buyers can **purchase** options directly from creators (not yet implemented in the snippet, but the structure supports it).
* Once purchased, the option is assigned to the buyer and marked as active.

### 🕰️ Option Lifecycle

* **Creation** → **Purchase** → **Exercise or Expiry**
* Options are **inactive** after expiration or execution.
* Exercise logic varies depending on whether it’s a **CALL** or **PUT** option.

### 💰 Oracle Integration

* The contract owner (trusted or DAO-controlled entity) can set the **BTC price oracle** via `set-btc-price`.
* This price is used to determine if exercising a CALL or PUT is profitable.

### 🔒 Authorization & Security

* Certain admin actions (like setting oracle price) are restricted to the **contract owner**.
* Users cannot withdraw or transfer more BTC than they own.
* Comprehensive **error handling** ensures predictable behavior.

---

## 🧩 **Contract Structure**

### **Constants**

Defines key values for error codes, option types, and role checks.

```clojure
CALL u1
PUT  u2
```

### **Data Maps**

| Map           | Purpose                                                    |
| ------------- | ---------------------------------------------------------- |
| `BTCBalances` | Tracks each user’s internal BTC balance                    |
| `Options`     | Stores all options with detailed metadata                  |
| `UserOptions` | Keeps user-specific lists of created and purchased options |

### **Data Variables**

* `next-option-id`: Tracks the next option’s ID (auto-increment logic)
* `oracle-price`: Latest BTC price from oracle

---

## 🔍 **Key Functions**

### 🔹 Public Functions

| Function                                                         | Description                        |
| ---------------------------------------------------------------- | ---------------------------------- |
| `deposit-btc(amount)`                                            | Deposit internal BTC balance       |
| `withdraw-btc(amount)`                                           | Withdraw internal BTC balance      |
| `set-btc-price(price)`                                           | Admin function to update BTC price |
| `get-option(option-id)`                                          | Returns full details of an option  |
| `get-btc-balance(holder)`                                        | Reads BTC balance of a user        |
| `get-user-options(user)`                                         | Reads a user’s option IDs          |
| *(future)* `create-option`, `purchase-option`, `exercise-option` | Extend to complete trading flow    |

### 🔹 Private Functions

| Function                                           | Description                                           |
| -------------------------------------------------- | ----------------------------------------------------- |
| `transfer-btc(from, to, amount)`                   | Internal BTC transfer                                 |
| `update-user-options(user, option-id, is-creator)` | Appends option ID to user’s created or purchased list |
| `exercise-call(option, holder)`                    | Logic for exercising a CALL option                    |
| `exercise-put(option, holder)`                     | Logic for exercising a PUT option                     |

---

## 🧠 **Option Exercise Logic**

### **CALL Option**

* The **buyer** pays the **strike price × BTC amount** to the **creator**.
* The **contract transfers BTC collateral** to the **buyer**.

### **PUT Option**

* The **creator** pays the **strike price × BTC amount** to the **buyer**.
* The **contract transfers BTC collateral** back to the **creator**.

Both actions mark the option as executed and inactive.

---

## 🚦 **Error Codes**

| Code | Error                      | Meaning                           |
| ---- | -------------------------- | --------------------------------- |
| `u1` | `ERR-EXPIRED`              | Option expired                    |
| `u2` | `ERR-INVALID-AMOUNT`       | Invalid BTC or STX amount         |
| `u3` | `ERR-UNAUTHORIZED`         | Caller not authorized             |
| `u4` | `ERR-NOT-FOUND`            | Option or entry missing           |
| `u5` | `ERR-INSUFFICIENT-BALANCE` | Not enough BTC balance            |
| `u6` | `ERR-ALREADY-EXECUTED`     | Option already executed           |
| `u7` | `ERR-INVALID-PRICE`        | Invalid price input               |
| `u8` | `ERR-OPTION-NOT-ACTIVE`    | Tried to exercise inactive option |

---

## 🔐 **Security Considerations**

* **Oracle trust**: Only the owner can set prices. In a production system, consider using a decentralized oracle.
* **Collateral safety**: Ensure BTC balances are properly escrowed when creating options.
* **Reentrancy protection**: Clarity contracts are naturally resistant, but careful sequence control is maintained.

---

## 🧩 **Planned Extensions**

* ✅ Implement `create-option`, `purchase-option`, and `exercise-option` public endpoints.
* 🔄 Add automated expiry settlements.
* 🪙 Integrate wrapped BTC token standard (e.g., `sip010`).
* 🏛 DAO-based oracle governance.

---

## 🧪 **Testing Recommendations**

* Test each lifecycle: deposit → create → buy → exercise/expire → withdraw.
* Simulate various oracle price scenarios to ensure correct payoff logic.
* Validate edge cases: overflows, expired options, insufficient balances.

---

## 📜 **License**

This project is open-source and distributed under the [MIT License](https://opensource.org/licenses/MIT).

---

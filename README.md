# 🟧 **OrangeVault Protocol**

**Next-Generation Bitcoin-Native Lending Infrastructure Built on Stacks Layer 2**

---

## **Overview**

**OrangeVault Protocol** is a decentralized lending infrastructure designed to unlock liquidity for Bitcoin holders through **Stacks Layer 2** smart contracts. It introduces a **Bitcoin-secured credit system**, allowing users to **deposit STX as collateral** and **borrow STX** in a permissionless, over-collateralized environment.

The protocol emphasizes **capital efficiency**, **institutional-grade risk management**, and **autonomous liquidation systems** — all governed by transparent and auditable Clarity smart contracts.

---

## **System Overview**

OrangeVault enables users to interact with a **trust-minimized lending marketplace**, where:

* 🧱 **STX tokens** serve as the primary collateral asset.
* 💰 **Borrowers** can obtain STX loans by locking up STX at specific collateral ratios.
* ⚖️ **Collateral ratios** and **liquidation thresholds** dynamically maintain system solvency.
* 🔒 **Risk management parameters** (e.g., collateral ratio, liquidation threshold, and protocol fees) are adjustable only by the **protocol owner** (admin contract).
* ⚡ **Liquidation engines** autonomously liquidate undercollateralized positions to preserve protocol stability.

This system merges **Bitcoin’s security model** with **Stacks’ smart contract programmability**, enabling a fully on-chain, non-custodial credit market.

---

## **Key Features**

* **Bitcoin-Native Security** – Built on Stacks, settling directly on Bitcoin.
* **Permissionless Access** – No KYC or centralized intermediaries.
* **Over-Collateralized Borrowing** – Ensures borrower solvency via dynamic ratios.
* **Autonomous Liquidation Engine** – Maintains protocol health automatically.
* **Institutional-Grade Governance** – Parameter management through controlled administrative functions.
* **Transparent Accounting** – Fully on-chain user and protocol metrics.

---

## **Contract Architecture**

### **1. Protocol Constants & Parameters**

Defines immutable system constants and global risk parameters:

| Constant               | Description                            | Default |
| ---------------------- | -------------------------------------- | ------- |
| `MIN-COLLATERAL-RATIO` | Minimum allowed loan collateralization | `110%`  |
| `MAX-COLLATERAL-RATIO` | Hard cap for conservative lending      | `500%`  |
| `MAX-PROTOCOL-FEE`     | Fee limit ceiling                      | `10%`   |

Dynamic variables such as `minimum-collateral-ratio`, `liquidation-threshold`, and `protocol-fee` can be tuned by the **contract owner** to balance risk and liquidity.

---

### **2. Core Data Structures**

| Structure        | Purpose                                                            |
| ---------------- | ------------------------------------------------------------------ |
| `loans`          | Stores individual loan records (collateral, debt, interest, etc.)  |
| `user-positions` | Tracks user-level collateral, debt, and active loans               |
| Global Variables | Aggregate system-level metrics (`total-deposits`, `total-borrows`) |

---

### **3. Core Functions**

| Function    | Type   | Description                                         |
| ----------- | ------ | --------------------------------------------------- |
| `deposit`   | Public | Lock STX as collateral for borrowing capacity       |
| `borrow`    | Public | Borrow STX against collateralized balance           |
| `repay`     | Public | Repay outstanding debt to recover position health   |
| `withdraw`  | Public | Withdraw collateral while maintaining safety ratios |
| `liquidate` | Public | Trigger liquidation of undercollateralized accounts |

---

### **4. Risk Management**

The protocol enforces two key thresholds:

* **Minimum Collateral Ratio (MCR):**
  Borrowers must maintain collateral ≥ MCR × loan value.

* **Liquidation Threshold (LT):**
  If the collateral ratio < LT, a liquidation event can be triggered, transferring collateral to the liquidator.

---

### **5. Administrative Controls**

Administrative actions are restricted to the **`CONTRACT-OWNER`**:

| Function                       | Description                                |
| ------------------------------ | ------------------------------------------ |
| `set-minimum-collateral-ratio` | Adjust system MCR within safe bounds       |
| `set-liquidation-threshold`    | Adjust liquidation trigger level           |
| `set-protocol-fee`             | Adjust system-wide fee up to maximum limit |

---

## **(Optional) System Architecture Overview**

```
+---------------------------------------------------------------+
|                      ORANGEVAULT PROTOCOL                     |
|---------------------------------------------------------------|
|                                                               |
|  +-------------------+     +-------------------+               |
|  |  Deposit Module   | --> |  Borrowing Engine |               |
|  +-------------------+     +-------------------+               |
|           |                         |                         |
|           v                         v                         |
|   +---------------+        +-------------------+               |
|   | Collateral DB | <----> | User Position Map |               |
|   +---------------+        +-------------------+               |
|           |                         |                         |
|           v                         v                         |
|     +-------------------+   +-------------------+               |
|     | Liquidation Engine|   | Risk Mgmt Controls|               |
|     +-------------------+   +-------------------+               |
|                                                               |
+---------------------------------------------------------------+
           |                       ^
           |                       |
           v                       |
    [Bitcoin Settlement Layer] <---+
```

**Key Interactions:**

* Users interact with **public entrypoints** (`deposit`, `borrow`, `repay`, etc.).
* Protocol autonomously updates internal **state mappings** (`user-positions`, `loans`).
* Liquidation logic ensures continuous system solvency.

---

## **Data Flow Summary**

1. **User deposits STX** → protocol updates collateral balance.
2. **Borrow request** → protocol validates collateral ratio → STX transferred to user.
3. **Repayment** → reduces outstanding debt, freeing collateral.
4. **Withdrawal** → allowed if collateral ratio remains ≥ MCR.
5. **Liquidation** → triggered if ratio < LT, collateral moved to liquidator.

---

## **Security Considerations**

* All STX transfers utilize **Clarity’s built-in `stx-transfer?`** for atomic safety.
* No hidden or upgradeable logic — protocol behavior is deterministic and transparent.
* Admin privileges limited strictly to parameter configuration (no direct asset control).
* Interest calculation and collateral ratios are fully on-chain auditable.

---

## **Deployment Notes**

* **Language:** Clarity (Stacks smart contract language)
* **Network Compatibility:** Stacks Mainnet & Testnet
* **Bitcoin Settlement:** Transactions settle via Stacks L2 secured by Bitcoin finality.

---

## **Future Extensions**

* Multi-asset collateral support (via SIP-010 tokens).
* Dynamic interest rate models.
* On-chain oracle integration for collateral price feeds.
* DAO governance for parameter management.

---

## **License**

MIT License © 2025 OrangeVault Protocol

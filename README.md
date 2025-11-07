# 🟠 SatoshiVault Protocol

**Unlock Bitcoin’s dormant value through decentralized, overcollateralized lending.**
Borrow against your BTC without selling — maintain sovereignty, liquidity, and upside potential.

---

## 📖 Overview

**SatoshiVault** is a decentralized lending protocol built on **Stacks**, enabling Bitcoin holders to access liquidity while retaining full ownership of their BTC.
Through smart-contract–enforced collateralization, users can **deposit BTC**, **borrow stablecoins**, and **repay loans** without intermediaries — all while ensuring transparent and trust-minimized execution.

The protocol maintains robust liquidation, interest accrual, and oracle integration mechanisms to preserve system integrity and fairness.

---

## ⚙️ System Overview

| Component                     | Description                                                                                               |
| ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Collateral Layer**          | Manages BTC deposits and tracks collateral locked per user.                                               |
| **Lending Engine**            | Handles loan issuance, repayment, interest accrual, and loan status transitions.                          |
| **Risk & Liquidation Module** | Continuously monitors collateral ratios and performs automated liquidations when thresholds are breached. |
| **Oracle Layer**              | Provides real-time BTC/USD pricing for accurate collateral valuation.                                     |
| **Administrative Controls**   | Protocol parameters and price feeds can be adjusted by the contract owner before DAO handover.            |

---

## 🧩 Contract Architecture

### 1. **Platform Constants and Parameters**

Defines global configuration for collateral ratios, liquidation thresholds, platform fees, and authorized assets.

```clarity
(define-constant VALID-ASSETS (list "BTC" "STX"))
(define-data-var minimum-collateral-ratio uint u150)
(define-data-var liquidation-threshold uint u120)
```

These parameters govern the system’s risk and leverage boundaries.

---

### 2. **Loan Registry**

The `loans` map stores all loan records, indexed by `loan-id`, including borrower address, collateral, principal, rate, and loan status.

```clarity
(define-map loans
  { loan-id: uint }
  {
    borrower: principal,
    collateral-amount: uint,
    loan-amount: uint,
    interest-rate: uint,
    start-height: uint,
    last-interest-calc: uint,
    status: (string-ascii 20)
  }
)
```

Complemented by a `user-loans` index for efficient user-level queries.

---

### 3. **Collateral and Liquidation**

BTC collateral is tracked via `total-btc-locked` and verified against live oracle prices to ensure health ratios are maintained.
If the **collateral ratio** falls below the `liquidation-threshold`, the protocol automatically triggers:

* **Loan liquidation**
* **User loan cleanup**
* **Collateral accounting update**

---

### 4. **Oracle Integration**

Price feeds are set by the contract owner (to be delegated to an oracle service) and verified through:

```clarity
(define-map collateral-prices
  { asset: (string-ascii 3) }
  { price: uint }
)
```

Ensuring validity and non-zero price constraints maintains on-chain price integrity.

---

## 🔄 Core Data Flow

1. **Deposit Collateral**

   * User calls `deposit-collateral(amount)`
   * BTC amount is locked in protocol storage

2. **Request Loan**

   * `request-loan(collateral, loan-amount)` checks collateral value vs required ratio
   * If valid, creates a new loan record and indexes it to the borrower

3. **Repay Loan**

   * `repay-loan(loan-id, amount)` verifies ownership and repays total due + interest
   * Loan marked as *repaid*, collateral released

4. **Liquidation**

   * Triggered automatically via `check-liquidation(loan-id)` when ratio breaches threshold

---

## 🧠 Key Design Considerations

* **Trustless Enforcement:**
  All rules — collateralization, liquidation, and repayment — are hard-coded and verifiable on-chain.

* **Extensible Architecture:**
  Designed for multi-asset support (`BTC`, `STX`, future wrapped assets).

* **Oracle Agnosticism:**
  Oracle layer can be replaced or upgraded with decentralized price feed mechanisms.

* **Parameter Governance:**
  Administrative functions (e.g., collateral ratio, liquidation threshold) are modifiable, enabling future DAO-managed upgrades.

---

## 🔐 Administrative Functions

| Function                       | Description                                      |
| ------------------------------ | ------------------------------------------------ |
| `initialize-platform`          | Activates protocol and prevents reinitialization |
| `update-collateral-ratio`      | Adjusts minimum collateral ratio                 |
| `update-liquidation-threshold` | Updates system liquidation ratio                 |
| `update-price-feed`            | Sets or refreshes BTC/STX price feeds            |

Each action requires **contract owner authorization** to ensure controlled evolution of the protocol.

---

## 📊 Public & Read-only Interfaces

| Function                                | Type      | Description                   |
| --------------------------------------- | --------- | ----------------------------- |
| `get-loan-details(loan-id)`             | Read-only | Returns full loan details     |
| `get-user-loans(user)`                  | Read-only | Lists active loans for a user |
| `get-platform-stats()`                  | Read-only | Provides system-wide metrics  |
| `deposit-collateral(amount)`            | Public    | Deposit BTC as collateral     |
| `request-loan(collateral, loan-amount)` | Public    | Open a new loan position      |
| `repay-loan(loan-id, amount)`           | Public    | Repay loan and reclaim BTC    |

---

## 🧱 Security & Safeguards

* **Immutable Loan Records:**
  Once issued, loans can only change via repayment or liquidation.

* **Collateral Integrity Checks:**
  Enforced minimum collateral ratios ensure systemic solvency.

* **Error Code Framework:**
  Each potential failure path is clearly enumerated for deterministic contract behavior.

---

## 🛠️ Future Enhancements

* DAO-controlled governance for parameter tuning
* Multi-collateral and synthetic asset support
* Dynamic interest rate model
* Layered oracle redundancy

---

## 🧾 License

This project is released under the **MIT License**.
Open for community contributions, audits, and protocol integrations.

---

## 🤝 Contributing

Pull requests and audits are welcome.
Before contributing, please review:

* The [Clarity Language Reference](https://docs.stacks.co/write-smart-contracts/clarity-language)
* Project coding standards and naming conventions

---

**SatoshiVault Protocol** — *Bridging Bitcoin’s immutability with DeFi liquidity.*

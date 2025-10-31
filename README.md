# 🧾 EmployeeStorage Solidity Contract

A Solidity exercise focused on **storage optimization**, **data encapsulation**, and **custom error handling**.

---

## 🎯 Objective

Create a contract called **`EmployeeStorage`** that demonstrates how to:
- Pack and optimize storage variables  
- Use private and public visibility  
- Manage constructor initialization  
- Implement custom errors and reverts  

---

## 🏗️ Contract Overview

### 🧱 State Variables
Your contract should define:

- `private uint16 shares` → Number of shares owned by the employee  
  - Employees with **> 5,000 shares** are considered directors (stored elsewhere)  

- `public string name` → Employee’s name  

- `private uint32 salary` → Employee’s salary (0–1,000,000)  

- `public uint idNumber` → Unique employee ID (non-sequential, up to 2²⁵⁶-1)  

> ⚡ The goal is to **minimize storage** by using smaller data types and packing variables efficiently.

---

## ⚙️ Constructor

When deploying the contract, the constructor must set:

| Variable | Value |
|-----------|--------|
| shares | `1000` |
| name | `"Pat"` |
| salary | `50000` |
| idNumber | `112358132134` |

---

## 🔍 View Functions

### `viewSalary()`
- Returns the stored **salary** value.

### `viewShares()`
- Returns the stored **shares** value.

> 🧠 Remember: “Private” in Solidity prevents access from other contracts — not from blockchain explorers!

---

## 💰 Grant Shares

### `grantShares(uint _newShares)`
- Increases the `shares` value by `_newShares`.  
- Must **revert** if any of the following conditions are met:
  - If `_newShares > 5000` → revert with `"Too many shares"`.  
  - If total shares exceed `5000` → revert with **custom error** `TooManyShares(uint totalShares)`.

---

## 🧪 Packing and Debugging

### Provided Functions (Do Not Modify)

```solidity
function checkForPacking(uint _slot) public view returns (uint r) {
    assembly {
        r := sload(_slot)
    }
}
function debugResetShares() public {
    shares = 1000;
}

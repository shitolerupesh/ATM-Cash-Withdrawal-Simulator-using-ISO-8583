# 🏧 ATM Cash Withdrawal Simulator using ISO 8583

A comprehensive end-to-end simulation of an ATM cash withdrawal transaction using the ISO 8583 messaging standard. This project demonstrates how real-world ATM transactions are authorized, processed and completed across the payments ecosystem.

---

## 📌 Project Overview

This simulator replicates the complete lifecycle of an ATM cash withdrawal transaction, from card insertion at the ATM terminal to authorization by the issuer host and final cash dispensing.

It includes:

* ISO 8583 `0200` Financial Request generation
* ISO 8583 `0210` Financial Response processing
* Reversal handling using `0400/0410`
* Request and response bitmap parsing
* Data Element (DE) validation and mapping
* Approval and decline scenario simulation
* End-to-end transaction testing using the NeaPay ISO 8583 Simulator

---

## 🏗️ Architecture

ATM Terminal (Client)
      ↓
Acquirer / Switch Network
      ↓
Issuer Host (Server)
      ↓
Authorization Engine
      ↓
Core Banking Validation


Response Flow:
Issuer Host → 0210 Response → ATM Terminal

Reversal Flow:
ATM → 0400 Reversal Request → Issuer
ATM ← 0410 Reversal Response ← Issuer

---

## 🔄 Transaction Lifecycle

1. Card inserted into ATM
2. Card details captured
3. Customer enters PIN
4. PIN block generated and encrypted
5. Customer enters withdrawal amount
6. ATM builds ISO 8583 `0200` request
7. Request sent to issuer host
8. Issuer validates transaction
9. Issuer returns `0210` response
10. ATM dispenses cash or declines transaction
11. Account debited upon approval
12. Reversal initiated if dispense failure occurs

---

## 📦 ISO 8583 Message Types Supported

| MTI    | Description                    |
| ------ | ------------------------------ |
| `0200` | Financial Transaction Request  |
| `0210` | Financial Transaction Response |
| `0400` | Reversal Request               |
| `0410` | Reversal Response              |

---

## 🧩 Key Data Elements Implemented

### Request (`0200`)

* DE2 – Primary Account Number (PAN)
* DE3 – Processing Code
* DE4 – Transaction Amount
* DE7 – Transmission Date & Time
* DE11 – System Trace Audit Number (STAN)
* DE12 – Local Transaction Time
* DE13 – Local Transaction Date
* DE14 – Expiry Date
* DE22 – POS Entry Mode
* DE35 – Track 2 Data
* DE37 – Retrieval Reference Number (RRN)
* DE41 – Terminal ID
* DE42 – Merchant ID
* DE49 – Transaction Currency Code
* DE52 – PIN Block

### Response (`0210`)

* DE3 – Processing Code
* DE4 – Transaction Amount
* DE11 – STAN
* DE37 – RRN
* DE38 – Authorization Code
* DE39 – Response Code
* DE41 – Terminal ID
* DE42 – Merchant ID
* DE49 – Currency Code
* DE54 – Additional Amounts (optional)

---

## 🧠 Authorization Validations

* Card number validation
* Card status verification
* Expiry date validation
* PIN verification
* Available balance check
* Daily withdrawal limit validation
* Transaction permission check
* Currency validation
* Fraud and risk rule evaluation

---

## ❌ Decline Scenarios Simulated

| Response Code | Description               |
| ------------- | ------------------------- |
| `05`          | Do Not Honor              |
| `14`          | Invalid Card Number       |
| `51`          | Insufficient Funds        |
| `54`          | Expired Card              |
| `55`          | Incorrect PIN             |
| `57`          | Transaction Not Permitted |
| `61`          | Exceeds Withdrawal Limit  |
| `62`          | Restricted Card           |
| `91`          | Issuer Inoperative        |
| `96`          | System Malfunction        |

---

## 🧪 Testing

This project was tested using the **NeaPay ISO 8583 Simulator**.

### Test Coverage

* Functional testing
* Negative testing
* Approval scenarios
* Decline scenarios
* Reversal scenarios
* Bitmap validation
* Field-level request/response verification
* End-to-end transaction flow validation

---

## 🛠️ Technology Stack

* **Language:** Java
* **Framework:** Spring Boot
* **Protocol:** TCP/IP
* **Standard:** ISO 8583
* **Simulator:** NeaPay ISO 8583 Simulator
* **Testing Tools:** Postman, NeaPay Simulator
* **Build Tool:** Maven
* **Logging:** Console / File Logging

---

## 🚀 Key Learning Outcomes

* Deep understanding of ISO 8583 message structure
* Hands-on experience with ATM transaction processing
* Bitmap decoding and field parsing expertise
* Real-time authorization workflow knowledge
* Reversal and exception handling implementation
* Practical exposure to payment switching concepts
* Stronger understanding of issuer host processing

---

## 🌍 Real-World Banking Mapping

| Simulator Component | Real Banking Component      |
| ------------------- | --------------------------- |
| ATM Client          | ATM Terminal                |
| NeaPay Client       | Acquirer Switch             |
| NeaPay Server       | Issuer Host                 |
| Transaction Service | Authorization Engine        |
| Validation Logic    | Core Banking / CMS          |
| Reversal Logic      | Exception Management System |

---

## 🎯 Business Value

This project demonstrates practical expertise in:

* Card payments
* ATM transaction processing
* Authorization systems
* Payment switching
* ISO 8583 messaging
* Reconciliation and traceability
* Banking technology workflows

---

## 🤝 Connect With Me

If you're interested in payment systems, ISO 8583 or banking technology, feel free to connect and collaborate.

#ISO8583 #Payments #ATM #CardPayments #BankingTechnology #FinTech #Java #SpringBoot #PaymentSystems #TransactionProcessing


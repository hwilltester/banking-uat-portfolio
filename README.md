# 🏦 Banking UAT Test Portfolio
**Platform:** Mobile Banking (iOS/Android) · Online Banking  
**Domain:** Digital Banking — Yoma Bank  
**Coverage:** Financial Transactions · Authentication · Security · Account Management  

> These test cases are representative samples from real UAT cycles I led at Yoma Bank.  
> Actual test data and bank-specific details have been anonymised for this portfolio.

---

## 📋 Requirements Traceability Matrix (RTM)

| REQ ID | Business Requirement | Test Case ID | Module | Priority | Status |
|--------|---------------------|--------------|--------|----------|--------|
| REQ-001 | System shall support SMS OTP as 2nd-level authentication | TC-AUTH-001 | Authentication | Critical | ✅ Pass |
| REQ-002 | System shall support QR token signing for transactions | TC-AUTH-002 | Authentication | Critical | ✅ Pass |
| REQ-003 | System shall support manual token signing | TC-AUTH-003 | Authentication | Critical | ✅ Pass (Round 2) |
| REQ-004 | System shall reject transfer from suspended (no-outflow) account | TC-TR-001 | Fund Transfer | Critical | ✅ Pass |
| REQ-005 | System shall allow transfer to suspended (no-outflow) account | TC-TR-002 | Fund Transfer | High | ✅ Pass |
| REQ-006 | System shall reject transfer during transaction cutoff window | TC-TR-003 | Fund Transfer | Critical | ✅ Pass |
| REQ-007 | System shall reject recurring/sequential PIN patterns | TC-PIN-001 | Security | High | ✅ Pass |
| REQ-008 | User must complete OTP verification on first login activation | TC-LOGIN-001 | Login | Critical | ✅ Pass |
| REQ-009 | PIN login must persist after app close/reopen | TC-LOGIN-002 | Login | High | ✅ Pass |
| REQ-010 | Card status must be changeable (active ↔ blocked) | TC-CARD-001 | Card Management | High | ✅ Pass |

---

## 🔐 Module 1 — Authentication (2nd Level)

> **Why this matters:** In banking apps, every financial transaction requires a secondary authentication layer. Failures here mean real money moves without proper authorisation.

### TC-AUTH-001 — SMS OTP Authentication

| Field | Detail |
|-------|--------|
| **Test ID** | TC-AUTH-001 |
| **Module** | 2nd Level Authentication |
| **Priority** | 🔴 Critical |
| **Test Type** | Functional · Security |
| **Round 1 Result** | ✅ Pass |

**Pre-conditions:**
- User has active mobile banking account
- Phone number is registered and SIM active
- Authentication method set to SMS OTP

**Test Steps:**
1. Log in to Mobile Banking app
2. Navigate to Personal Settings > Change Authentication Method > SMS OTP
3. Select Menu > Payment & Bills > Intrabank Transfer
4. Fill in transfer details and tap Sign
5. Verify SMS OTP is received on registered number
6. Enter OTP on the One-Time Password entry screen
7. Confirm transaction submission

**Expected Result:**
- SMS OTP is delivered within 60 seconds
- OTP is valid for the transaction amount and type
- Transaction completes successfully upon correct OTP entry
- Incorrect OTP shows appropriate error message

---

### TC-AUTH-002 — QR Token Signing

| Field | Detail |
|-------|--------|
| **Test ID** | TC-AUTH-002 |
| **Module** | 2nd Level Authentication |
| **Priority** | 🔴 Critical |
| **Test Type** | Functional · Security |
| **Round 1 Result** | ✅ Pass |

**Pre-conditions:**
- Mobile token app is activated on user's device
- Authentication method set to QR Token

**Test Steps:**
1. Log in to Online Banking channel
2. Navigate to Personal Settings > Change Authentication Method > Token
3. Select Menu > Payment & Bills > Intrabank Transfer
4. Fill in transfer details and tap Sign
5. Use mobile app to scan the QR code displayed
6. Enter the generated token number
7. Repeat test for: Intrabank Transfer, Mobile Top-up (Telenor, MPT), Wave Wallet Transfer, Fixed Deposit

**Expected Result:**
- QR token generates valid numbers for **all** transaction types
- Token expires after single use
- Expired token shows error, not silent failure

---

### TC-AUTH-003 — Manual Token Signing ⚠️ (Defect Found in Round 1)

| Field | Detail |
|-------|--------|
| **Test ID** | TC-AUTH-003 |
| **Module** | 2nd Level Authentication |
| **Priority** | 🔴 Critical |
| **Test Type** | Functional · Negative |
| **Round 1 Result** | ❌ Fail — System not prompting transaction details input |
| **Round 2 Result** | ✅ Pass — Defect fixed and verified |

**Defect Found (Round 1):**
> System was not asking user to input transaction details before generating the manual token. This means the token was generated without binding to a specific transaction — a critical security gap.

**Test Steps:**
1. Log in to Online Banking
2. Set Authentication method to Token
3. Select Wave Wallet Transfer and tap Sign
4. Use mobile app > Manual Signing option
5. Enter 6-character account reference + amount
6. Enter the generated code in Online Banking
7. **Negative test:** Enter *incorrect* transaction details in step 5

**Expected Result:**
- Correct details: Token is valid, transaction completes
- **Incorrect details: Token must be rejected** — system validates binding between token and transaction
- Round 2 verified fix resolves the security gap

---

## 💸 Module 2 — Fund Transfer (Critical Paths)

> **Why this matters:** Transfer failures or incorrect validations directly impact customer funds. Edge cases like suspended accounts and cutoff windows are where real bugs hide.

### TC-TR-001 — Transfer from Suspended Account (No Outflow Allowed)

| Field | Detail |
|-------|--------|
| **Test ID** | TC-TR-001 |
| **Module** | Fund Transfer — Intrabank |
| **Priority** | 🔴 Critical |
| **Test Type** | Negative · Boundary |
| **Result** | ✅ Pass |

**Pre-conditions:**
- Source account is set to "Suspended — No Outflow" status by FBE team
- Destination account is active

**Test Steps:**
1. Log in to Mobile Banking
2. Navigate to Menu > Payment & Bills > Transfer Between Own Accounts
3. Select suspended (no-outflow) Saving account as **From** account
4. Select active Current account as **To** account
5. Enter amount: 700,000 MMK
6. Set sending date to "As Soon As Possible"
7. Tap Sign and authenticate

**Expected Result:**
- ❌ Transaction must **fail** with a clear error message
- No partial debit/credit should occur
- Error message must be specific (not generic)

**QA Note:** This test protects against regulatory breaches — debiting a suspended account can trigger compliance flags.

---

### TC-TR-002 — Transfer to Suspended Account (No Outflow — Inflow Allowed)

| Field | Detail |
|-------|--------|
| **Test ID** | TC-TR-002 |
| **Module** | Fund Transfer — Intrabank |
| **Priority** | 🟠 High |
| **Test Type** | Boundary · Positive |
| **Result** | ✅ Pass |

**Pre-conditions:**
- Destination account is "Suspended — No Outflow" (inflow still permitted)

**Test Steps:**
1. Log in to Mobile Banking
2. Select active Saving account as **From**
3. Select suspended (no-outflow) Current account as **To**
4. Enter amount: 700,000 MMK
5. Sign and authenticate

**Expected Result:**
- ✅ Transaction **succeeds** — no-outflow suspension does not block receiving funds
- Balance updates correctly on destination account

**QA Note:** Common misunderstanding — "suspended" accounts can still receive funds unless specifically blocked for inflow too. This test clarifies the business rule.

---

### TC-TR-003 — Transfer During Transaction Cutoff Window

| Field | Detail |
|-------|--------|
| **Test ID** | TC-TR-003 |
| **Module** | Fund Transfer — Intrabank |
| **Priority** | 🔴 Critical |
| **Test Type** | Negative · Timing |
| **Result** | ✅ Pass (Pending → Resolved) |

**Pre-conditions:**
- FBE team executes EOD (End-of-Day) Batch to simulate cutoff
- Specific Date sending mode selected

**Test Steps:**
1. Log in to Mobile Banking
2. Menu > Payments & Bills > Send Money > New Partner
3. Add partner details (Bank Transfer — Intrabank)
4. Enter amount: 200,000 MMK
5. Set sending date to **Specific Date** (during cutoff window)
6. Submit and authenticate with OTP
7. Attempt while FBE EOD Batch is actively running

**Expected Result:**
- ❌ Transaction fails with informative cutoff error message
- No money is debited
- Transaction appears in Order Status as "Failed" — not silently dropped

---

## 🔒 Module 3 — Security & PIN Validation

### TC-PIN-001 — PIN Pattern Rejection (Recurring / Sequential)

| Field | Detail |
|-------|--------|
| **Test ID** | TC-PIN-001 |
| **Module** | Security — PIN Setup |
| **Priority** | 🟠 High |
| **Test Type** | Negative · Security |
| **Result** | ✅ Pass |

**Pre-conditions:**
- User is on first activation or Change PIN flow

**Test Steps:**
1. Navigate to Menu > Settings > Security Settings > Change Unlock Method > PIN
2. Attempt to set PIN: `111111` (recurring)
3. Attempt to set PIN: `123456` (ascending sequential)
4. Attempt to set PIN: `654321` (descending sequential)
5. Attempt a valid non-sequential PIN

**Expected Result:**
- Steps 2–4: ❌ System rejects with "PIN not allowed" message
- Step 5: ✅ PIN accepted
- No PIN hint shown in error message that could aid brute-force

---

## 📱 Module 4 — Login & Session Management

### TC-LOGIN-001 — First Activation Login with SMS OTP

| Field | Detail |
|-------|--------|
| **Test ID** | TC-LOGIN-001 |
| **Module** | Login — First Activation |
| **Priority** | 🔴 Critical |
| **Test Type** | Functional · End-to-End |
| **Result** | ✅ Pass |

**Test Steps:**
1. Install Mobile Banking app on fresh device
2. Enter Login ID and Password > Tap NEXT
3. Verify SMS OTP is received on registered number
4. Enter OTP code
5. Select Unlock Method: PIN > Set PIN
6. Confirm dashboard appears
7. Tap Menu > Logout
8. Close app completely > Reopen app

**Expected Result:**
- Step 3: OTP sent within 60 seconds
- Step 5: Dashboard visible after PIN set
- Step 8: Only PIN prompt appears — no full login required
- **Session persistence** works correctly after app restart

---

## 💳 Module 5 — Card Management

### TC-CARD-001 — Change Card Status (Active ↔ Temporarily Blocked)

| Field | Detail |
|-------|--------|
| **Test ID** | TC-CARD-001 |
| **Module** | Card Overview — Card Status |
| **Priority** | 🟠 High |
| **Test Type** | Functional · State Transition |
| **Result** | ✅ Pass |

**Pre-conditions:**
- User has active debit card linked to account
- Card is currently in Active status

**Test Steps:**
1. Navigate to Card Overview
2. Select card > Change Card Status > Temporarily Block
3. Verify status displays "Temporarily Blocked"
4. Attempt a transaction with blocked card (expected to fail)
5. Return to Card Overview > Reactivate card
6. Verify status returns to "Active"
7. Attempt transaction again (expected to succeed)

**Expected Result:**
- Block: Status updates instantly, transactions fail with "Card Blocked" message
- Reactivate: Status updates instantly, transactions succeed
- No permanent block applied — card fully reusable after reactivation

---

## 📊 Test Coverage Summary

| Module | Total TCs | Critical | High | Pass Rate |
|--------|-----------|----------|------|-----------|
| Authentication (2nd Level) | 3 | 3 | 0 | 100% (after fix) |
| Fund Transfer | 3 | 2 | 1 | 100% |
| Security / PIN | 1 | 0 | 1 | 100% |
| Login / Session | 2 | 1 | 1 | 100% |
| Card Management | 1 | 0 | 1 | 100% |
| **Total** | **10** | **6** | **4** | **100%** |

---

## 💡 Key QA Observations from These Cycles

1. **TC-AUTH-003 (Round 1 Fail):** Manual token was generated without transaction binding — this is a critical security gap where a user could theoretically reuse a token across different transaction amounts. Fixed in Round 2.

2. **Suspended Account Logic:** Business rules for suspended accounts are frequently misunderstood by developers. Explicitly testing inflow-vs-outflow restrictions caught a validation gap that would have caused incorrect rejections for valid transactions.

3. **Cutoff Window Handling:** Silent failures (no error, no status) during EOD batch are worse than rejections — users don't know if money moved or not. Verified system shows explicit "Failed" status.

4. **PIN Security:** Sequential and recurring patterns are the most common PINs users attempt. Rejection at setup (not at breach) is the right UX and security approach.

---

*For full test case suites and additional modules (Fixed Deposit, Foreign Transfer, Wallet Transfer, Partner Management), please reach out via [LinkedIn](https://www.linkedin.com/in/htuuwill/) or [email](mailto:htuuwill@gmail.com).*

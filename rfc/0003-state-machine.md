# RFC-0003

# Diamond Vault State Machine

Status: Draft

Version: 0.1

---

# Purpose

This document defines the valid states of a Diamond Vault and every valid transition between them.

Any operation not explicitly allowed by this specification MUST be rejected.

---

# State Model

The protocol has only two logical states.

## Locked

A Vault is Locked when:

```
current_time < unlock_time
```

During this state, the commitment is active.

---

## Unlocked

A Vault is Unlocked when:

```
current_time >= unlock_time
```

The commitment has expired and may be resolved.

---

# State Derivation

The protocol MUST NOT store the current state.

The current state MUST always be derived from:

- current blockchain time;
- unlock time.

---

# Allowed Operations

## While Locked

The following operations are permitted.

### Deposit

Allowed.

Result:

- balance increases.

State:

- remains Locked.

---

### Extend Unlock Time

Allowed.

Requirements:

- new unlock time MUST be greater than or equal to the current unlock time.

Result:

- unlock time increases or remains unchanged.

State:

- remains Locked.

---

### Deposit And Extend

Allowed.

Result:

- balance increases;
- unlock time increases.

State:

- remains Locked.

---

### Withdraw

Forbidden.

The operation MUST fail.

---

# While Unlocked

The commitment has expired.

The owner may resolve it.

---

### Partial Withdrawal

Allowed.

Requirements:

- remaining balance must be greater than zero;
- a new future unlock time MUST be provided.

Result:

- balance decreases;
- a new commitment cycle begins.

State:

- becomes Locked.

---

### Full Withdrawal

Allowed.

Requirements:

- remaining balance becomes zero.

Result:

- commitment cycle ends.

State:

- Unlocked.

---

### Deposit Without New Unlock Time

Forbidden.

The operation MUST fail.

Reason:

Assets must never remain permanently unlocked.

---

### Deposit With New Unlock Time

Allowed.

Result:

- balance increases;
- a new commitment cycle begins.

State:

- becomes Locked.

---

# Invalid Operations

The following operations MUST always fail.

- Early withdrawal.
- Decreasing unlock time.
- Changing owner.
- Changing asset.
- Weakening an active commitment.

---

# State Transition Diagram

```
            Create Vault
                  │
                  ▼
             +-----------+
             |  Locked   |
             +-----------+
                  │
        unlock_time reached
                  │
                  ▼
             +-----------+
             | Unlocked  |
             +-----------+
              │       │
   Full        │       │ Partial / Deposit
 Withdrawal    │       │ + New Unlock
              ▼       ▼
        Commitment   Locked
          Ends      (New Cycle)
```

---

# Determinism

Given the same Vault state and the same blockchain time, every compliant implementation MUST produce the same logical state and the same transition result.

No implementation-defined behavior is permitted.
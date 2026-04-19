# VEHA – Frappe Configuration Strategy

---

## 1. Configuration-First Principle

All system behavior must be implemented via Frappe's built-in configuration tools **before** writing any custom code.

### Decision Tree

```
Can it be done with a Custom Field?
  → YES → Use Custom Field
  → NO ↓

Can it be done with Role Permissions?
  → YES → Use Role Permissions
  → NO ↓

Can it be done with Workflow States?
  → YES → Use Workflow States
  → NO ↓

Can it be done with a Client Script?
  → YES → Use Client Script (keep it light)
  → NO ↓

Can it be done with a Server Script?
  → YES → Use Server Script (document why)
  → NO ↓

Write custom backend code (requires justification)
```

---

## 2. Custom Fields

### VEHA-Specific Fields

| DocType | Field | Type | Purpose |
|---------|-------|------|---------|
| Individual Medical Grant | `LOA Type` | Select (Yes/No) | Controls fund tab visibility |
| GAP | Grant Category | Select | Standard / Medical / Education |

*Add new custom fields here as they are created.*

---

## 3. Workflow Configuration

### Standard GAP Workflow States

| State | Action By | Next State |
|-------|-----------|------------|
| Draft | Applicant | Submitted |
| Submitted | Applicant | Under Review |
| Under Review | Grant Manager | Senior Review / Sent Back |
| Senior Review | Senior Reviewer | Finance Review / Sent Back |
| Finance Review | Finance Manager | COO Review / Sent Back |
| COO Review | COO | Director Review / Sent Back |
| Director Review | Director | Approved / Sent Back |
| Sent Back | System | Draft (editable) |
| Approved | System | Terminal |

### Education Grant Exception

* Same as above but **Director Review state is removed**
* COO Review → Approved directly

---

## 4. Role Permissions

### Permission Levels

| Role | Read | Write | Create | Submit | Amend |
|------|------|-------|--------|--------|-------|
| NGO Admin | Own | Own (Draft) | Yes | Yes | No |
| Hospital Rep | Own | Own (Draft) | IMG only | Yes | No |
| Grant Manager | All | All | Yes | Yes | No |
| Finance Manager | All | Assigned | No | Yes | No |
| COO | All | No | No | Yes | No |
| Director | All | No | No | Yes | No |

---

## 5. Client Scripts

### Usage Rules

- **DO**: Field visibility toggling, form validation, UI helpers
- **DON'T**: Business logic, data manipulation, API calls

### Active Client Scripts

| Script | DocType | Purpose |
|--------|---------|---------|
| LOA Tab Toggle | Individual Medical Grant | Hide/show Fund Disbursement tab based on LOA Type |

*Add new client scripts here as they are created.*

---

## 6. Server Scripts

### Usage Rules

- Only when logic **cannot** be handled via config
- Must include comment explaining why config was insufficient
- Must be documented here

### Active Server Scripts

*None yet — add here when created.*

---

## 7. Naming Conventions

| Item | Convention | Example |
|------|-----------|---------|
| Custom Fields | `veha_` prefix | `veha_loa_type` |
| Client Scripts | `VEHA - <DocType> - <Purpose>` | `VEHA - IMG - LOA Toggle` |
| Server Scripts | `VEHA - <DocType> - <Purpose>` | `VEHA - GAP - Auto Assign` |
| Workflow | `VEHA <Grant Type> Workflow` | `VEHA Standard GAP Workflow` |

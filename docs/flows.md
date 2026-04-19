# VEHA – Detailed Workflow Flows

---

## 1. NGO Onboarding Flow

```
VEHA Team creates NGO Profile
       ↓
NGO receives login credentials
       ↓
NGO logs into portal
       ↓
NGO completes profile (if required)
       ↓
NGO is ready to apply for grants
```

---

## 2. Standard GAP Flow (Direct Application)

```
NGO logs in
  ↓
Creates new GAP (Standard)
  ↓
Fills application details
  ↓
Submits GAP
  ↓
Grant Manager Review
  ↓
Senior Review (if applicable)
  ↓
Finance Manager Approval
  ↓
COO Review
  ↓
Director Approval
  ↓
Grant Approved → Fund Disbursement begins
```

---

## 3. RFP-Based GAP Flow

```
VEHA creates RFP (Closed Call)
  ↓
NGOs are invited to apply
  ↓
NGO submits GAP via RFP
  ↓
[Same approval flow as Standard GAP]
```

---

## 4. Medical Grant Flow – Individual (LOA = NO)

```
NGO / Hospital submits Individual Medical Grant
  ↓
LOA Type = NO
  ↓
Approval Workflow triggered
  ↓
Fund Request tab → ACTIVE
  ↓
Fund approved per patient
  ↓
Fund Disbursement tab → ACTIVE
  ↓
Disbursement recorded per patient
```

---

## 5. Medical Grant Flow – LOA-Based (LOA = YES)

```
NGO / Hospital with LOA submits Medical Grant
  ↓
LOA Type = YES
  ↓
Bulk funds already released to NGO/Hospital
  ↓
Fund Disbursement tab → HIDDEN
  ↓
NGO/Hospital reports patient-level utilization only
```

---

## 6. Education Grant Flow

```
NGO submits Education Grant
  ↓
Grant Manager Review
  ↓
Senior Review (if applicable)
  ↓
Finance Manager Approval
  ↓
COO Review
  ↓
[Director step SKIPPED]
  ↓
Grant Approved
```

---

## 7. Send-Back / Edit Loop

```
Application submitted by NGO
  ↓
Reviewer identifies issue
  ↓
Application sent back to applicant
  ↓
Applicant can now edit
  ↓
Applicant re-submits
  ↓
Review resumes from send-back stage
```

---

## 8. Fund Disbursement Flow (Non-LOA)

```
Grant Approved
  ↓
NGO raises Fund Request
  ↓
Finance Manager reviews
  ↓
Fund approved
  ↓
Disbursement recorded
  ↓
NGO reports utilization
```

---

## Flow Legend

| Symbol | Meaning |
|--------|---------|
| `↓` | Next step |
| `[...]` | Reference to another flow |
| `→` | System behavior / tab state |

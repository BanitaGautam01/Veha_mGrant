# VEHA – Role & Permission Matrix

---

## 1. External Users

### NGO Admin

| Action | Allowed | Notes |
|--------|---------|-------|
| Create GAP (Standard) | Yes | |
| Create GAP (Medical) | Yes | |
| Create GAP (Education) | Yes | |
| Apply via RFP | Yes | When invited |
| Edit submitted GAP | No | Only if sent back |
| View fund status | Yes | Own grants only |
| Report utilization | Yes | Own grants only |

---

### NGO + Hospital Admin

| Action | Allowed | Notes |
|--------|---------|-------|
| All NGO Admin permissions | Yes | |
| Submit medical cases | Yes | Via LOA |
| Report fund utilization | Yes | Patient-level |
| Access LOA-based grants | Yes | |

---

### Hospital Representative (No LOA)

| Action | Allowed | Notes |
|--------|---------|-------|
| Submit Individual Medical Grant | Yes | Only this grant type |
| Access Standard GAP | No | |
| Access Education Grant | No | |
| Access full NGO workflows | No | |
| Report utilization | Limited | Own submissions only |

---

## 2. Internal VEHA Users

### COO – Atul Gandhi

| Action | Allowed | Notes |
|--------|---------|-------|
| View all applications | Yes | |
| Approve at COO stage | Yes | |
| View aging reports | Yes | |
| Drill-down to application | Yes | |
| View approval timelines | Yes | |
| Create NGO profiles | No | Delegated to Grant Managers |

---

### Finance Manager – Parag Jamadagni

| Action | Allowed | Notes |
|--------|---------|-------|
| Approve at Finance stage | Yes | |
| View fund requests | Yes | |
| Approve fund disbursements | Yes | |
| View utilization reports | Yes | |
| Audit trail access | Yes | |

---

### Grant Managers – Nishi, Priyanka

| Action | Allowed | Notes |
|--------|---------|-------|
| Create NGO profiles | Yes | Mandatory first step |
| Review applications | Yes | First review stage |
| Send back applications | Yes | With comments |
| Coordinate with NGOs | Yes | |
| Create RFPs | Yes | |
| Approve at Grant Manager stage | Yes | |

---

## 3. Permission Rules

1. **No edits after submission** — Applicant cannot edit once submitted
2. **Send-back unlocks edit** — Only a reviewer sending back re-enables editing
3. **NGO profile creation** — Always by VEHA team (Grant Managers), never self-registration
4. **Hospital Rep restrictions** — Cannot access any workflow beyond Individual Medical Grant
5. **LOA-based visibility** — Fund Disbursement tab hidden when LOA = YES

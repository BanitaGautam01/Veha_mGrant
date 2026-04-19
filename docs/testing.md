# VEHA – Testing Strategy & QA Checklist

---

## 1. Testing Roles

You (Product Owner) will act as:

- **Product Owner** — Defines what to test
- **Developer** — Implements the feature
- **QA Tester** — Validates the implementation

---

## 2. Testing Approach

For every feature:

1. **Create scenario** — Define the user story and expected behavior
2. **Simulate user role** — Test as the specific role who will use it
3. **Validate workflow movement** — Confirm state transitions work correctly
4. **Check dashboard reflection** — Verify KPIs update accordingly
5. **Verify edge cases** — Test boundary conditions and error states

---

## 3. Key Test Scenarios

### 3.1 NGO Application Paths

| Scenario | Steps | Expected Result |
|----------|-------|-----------------|
| Direct GAP Application | NGO logs in → Creates GAP → Submits | GAP enters approval workflow |
| RFP-Based Application | VEHA creates RFP → NGO invited → NGO submits GAP | GAP linked to RFP, enters workflow |
| NGO without profile | NGO tries to log in | Access denied — profile must be created by VEHA first |

---

### 3.2 LOA Logic

| Scenario | Steps | Expected Result |
|----------|-------|-----------------|
| LOA = YES | Submit IMG with LOA Type = Yes | Fund Disbursement tab HIDDEN, only reporting |
| LOA = NO | Submit IMG with LOA Type = No | Fund Request + Disbursement tabs ACTIVE |
| LOA toggle | Change LOA value after creation | Tab visibility updates accordingly |

---

### 3.3 Hospital Representative Restrictions

| Scenario | Steps | Expected Result |
|----------|-------|-----------------|
| Submit IMG | Hospital Rep creates IMG | Allowed |
| Access Standard GAP | Hospital Rep tries to create Standard GAP | Blocked — no permission |
| Access Education Grant | Hospital Rep tries to create Education Grant | Blocked — no permission |

---

### 3.4 Approval Workflow

| Scenario | Steps | Expected Result |
|----------|-------|-----------------|
| Standard flow | Submit → GM → Senior → Finance → COO → Director | Approved |
| Education exception | Submit → GM → Senior → Finance → COO | Approved (no Director) |
| Send-back loop | Reviewer sends back → Applicant edits → Resubmits | Review resumes from send-back stage |
| Edit after submit | Applicant tries to edit after submission | Blocked |

---

### 3.5 Fund Disbursement

| Scenario | Steps | Expected Result |
|----------|-------|-----------------|
| Non-LOA disbursement | Grant approved → NGO raises fund request | Finance reviews and disburses |
| LOA reporting | LOA grant → NGO reports utilization | No fund request needed |
| Disbursement tracking | Multiple disbursements recorded | Finance dashboard reflects totals |

---

## 4. Pre-Release Checklist

- [ ] All key test scenarios pass
- [ ] No broken permissions (role-tested)
- [ ] Dashboards reflect correct data
- [ ] Workflow transitions work end-to-end
- [ ] Edge cases handled gracefully
- [ ] No data duplication
- [ ] Non-technical users can complete core flows

---

## 5. Bug Reporting Template

```
**Summary**: [One-line description]
**Role**: [Which user role encountered the issue]
**Steps to Reproduce**:
1. ...
2. ...
3. ...
**Expected**: [What should happen]
**Actual**: [What actually happened]
**Severity**: Critical / High / Medium / Low
**Screenshot/Evidence**: [If applicable]
```

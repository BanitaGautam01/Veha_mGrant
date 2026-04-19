# VEHA – Dashboard & KPI Definitions

---

## 1. COO Dashboard

**Primary User**: Atul Gandhi (COO)

**Purpose**: Operational oversight, bottleneck identification, approval efficiency tracking

---

### 1.1 Required KPIs

| KPI | Definition | Drill-Down |
|-----|-----------|------------|
| **Aging Report** | Days since submission per application, grouped by stage | Yes — to application detail |
| **Approval Turnaround Time** | Avg days per approval stage | Yes — by grant type |
| **Pending Applications by Stage** | Count of applications at each workflow stage | Yes — to application list |
| **Bottleneck Identification** | Stages with highest avg wait time | Yes — to reviewer |

### 1.2 Views Required

- Summary cards (total pending, avg turnaround, overdue count)
- Stage-wise pipeline view
- Trend chart (applications over time)
- Drill-down to individual application from any metric

---

## 2. Finance Dashboard

**Primary User**: Parag Jamadagni (Finance Manager)

**Purpose**: Fund tracking, disbursement monitoring, audit readiness

---

### 2.1 Required KPIs

| KPI | Definition | Drill-Down |
|-----|-----------|------------|
| **Funds Approved vs Disbursed** | Total approved amount vs actually disbursed | Yes — by grant |
| **Pending Fund Requests** | Count and amount of unapproved fund requests | Yes — to request detail |
| **Utilization Rate** | % of disbursed funds reported as utilized | Yes — by NGO |
| **Disbursement Timeline** | Avg days from approval to disbursement | Yes — by grant type |

### 2.2 Views Required

- Fund summary cards (total approved, disbursed, pending, utilized)
- NGO-wise fund breakdown
- Monthly disbursement trend
- Overdue utilization reports

---

## 3. Grant Manager Dashboard

**Primary Users**: Nishi, Priyanka

**Purpose**: Day-to-day application management

---

### 3.1 Required KPIs

| KPI | Definition |
|-----|------------|
| **My Pending Reviews** | Applications awaiting Grant Manager action |
| **Sent-Back Applications** | Applications returned to applicant, awaiting resubmission |
| **New Applications Today/Week** | Incoming application volume |
| **NGOs Onboarded** | Count of NGO profiles created |

---

## 4. Dashboard Design Principles

1. **Drill-down always** — Every number must be clickable to source data
2. **Role-based visibility** — Each user sees only their relevant dashboard
3. **Real-time data** — No stale caches; pull from live Frappe data
4. **Mobile-friendly** — Key metrics must be readable on mobile
5. **No vanity metrics** — Every KPI must drive an action or decision

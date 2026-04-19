# VEHA Foundation – Master Product & Development Guide

---

## 1. Document Objective

This document serves as the **single source of truth** for:

* Product understanding (VEHA workflows)
* User personas and responsibilities
* System behavior and constraints
* Development philosophy (Frappe-based)
* AI Agent operating rules
* Testing and iteration strategy

This document must be referred before:

* Any feature development
* Any workflow change
* Any dashboard creation
* Any automation or customization

---

## 2. System Context

### 2.1 Platform Base

* Built on **MGrant V3**
* Backend framework: **Frappe**
* Development approach: **Configuration-first, minimal custom code**

### 2.2 Core Philosophy

1. Prefer configuration over coding
2. Avoid introducing new features if existing modules can be extended
3. Keep system usable for **non-technical users**
4. Every logic must be **explicit and traceable**
5. No assumption-based development

---

## 3. Core System Modules

### 3.1 Standard Modules (From V3)

* NGO Management
* GAP (Grant Application Process)
* RFP (Closed Call)
* Approval Workflow
* Fund Management
* Dashboarding

### 3.2 VEHA-Specific Extensions

#### Grant Categories

1. **Standard GAP** — Program-level funding for general NGO initiatives
2. **Medical Grant** — Parent category for Individual Medical Grant + LOA-Based Grant
3. **Education Grant** — Separate GAP type with simplified approval workflow

---

## 4. NGO Onboarding & Entry Flow

### 4.1 Mandatory Rule

* NGO profile is **always created by VEHA team first**

### 4.2 GAP Entry Paths

| Path | Flow |
|------|------|
| **Direct Application** | NGO logs in → Creates GAP directly |
| **RFP-Based** | VEHA creates RFP → NGO invited → NGO submits GAP via RFP |

---

## 5. Organization Types

1. NGO Only
2. NGO + Hospital
3. NGO + Hospital + Institute
4. Hospital Only

---

## 6. Role Architecture

### 6.1 External Users

#### NGO Admin

* Creates and manages GAPs
* Applies for Standard + Medical + Education grants

#### NGO + Hospital Admin

* Has LOA with VEHA
* Can submit medical cases and report fund utilization

#### Hospital Representative

* No LOA
* Can submit Individual Medical Grants only
* Cannot access full NGO workflows

### 6.2 Internal VEHA Users

#### COO – Atul Gandhi

* **Focus**: Operational efficiency, bottleneck identification
* **System Needs**: Aging reports, approval timelines, drill-down capability

#### Finance Manager – Parag Jamadagni

* **Focus**: Fund approval, financial validation, audit readiness
* **Responsibilities**: Approves funding, oversees disbursement, acts as internal POC

#### Grant Managers (Nishi, Priyanka)

* **Focus**: Application handling, NGO coordination
* **Needs**: Simple workflows, clear action steps

---

## 7. Grant Logic (Critical Section)

### 7.1 Medical Grant Structure

Medical Grant includes:

* Individual Medical Grant
* LOA-Based Grant

### 7.2 LOA Logic (Application-Level)

LOA is defined **within Individual Medical Grant**

Field: `LOA Type = Yes / No`

### 7.3 Behavior Based on LOA

| LOA Value | Behavior | Fund Disbursement Tab | Fund Request Tab |
|-----------|----------|-----------------------|------------------|
| **YES** | Bulk funds already released; NGO reports patient-level utilization | HIDDEN | N/A |
| **NO** | Funds released per patient | ACTIVE | ACTIVE |

---

## 8. Approval Workflow

### 8.1 Standard Flow

1. Applicant Submission
2. Grant Manager Review
3. Senior Review (if applicable)
4. Finance Manager Approval
5. COO Review
6. Director Approval

### 8.2 Education Grant Exception

* Director step is removed

### 8.3 Edit Permissions

* After submission: No edits allowed by applicant
* Edits allowed only if: Sent back by internal reviewer

---

## 9. Dashboard Requirements

### 9.1 COO Dashboard

* Aging Report (Application-wise)
* Approval turnaround time
* Pending applications by stage
* Bottleneck identification
* Drill-down to application level

### 9.2 Finance Dashboard

* Funds approved vs disbursed
* Pending fund requests
* Utilization tracking

---

## 10. Versioning & Maintenance

* Version: v1.0
* Owner: Product (Self)
* Update Rule: Update document before major feature change

---

*For detailed breakdowns, see the individual docs in this folder.*

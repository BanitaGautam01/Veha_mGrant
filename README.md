# VEHA Foundation – mGrant Project

Grant management platform for VEHA Foundation, built on **MGrant V3 / Frappe**.

Manages the full grant lifecycle — NGO onboarding, grant applications (Standard, Medical, Education), approval workflows, fund disbursement, and utilization reporting.

---

## Documentation Structure

| File | Description |
|------|-------------|
| [master-guide.md](docs/master-guide.md) | Single source of truth — product, roles, logic, dev rules |
| [flows.md](docs/flows.md) | Detailed workflow diagrams for all grant types |
| [permissions.md](docs/permissions.md) | Role-permission matrix (external + internal users) |
| [dashboards.md](docs/dashboards.md) | Dashboard KPIs and reporting requirements |
| [configs.md](docs/configs.md) | Frappe configuration strategy and conventions |
| [dev-rules.md](docs/dev-rules.md) | Development guidelines and AI agent operating rules |
| [testing.md](docs/testing.md) | Testing strategy, scenarios, and QA checklist |

---

## Core Philosophy

1. **Configuration over code** — prefer DocType customization, role permissions, workflow configs
2. **Non-technical user first** — every UI must be usable without training
3. **Explicit and traceable** — no hidden logic, no assumption-based development
4. **Scalable simplicity** — avoid unnecessary complexity

---

## Tech Stack

- **Platform**: MGrant V3
- **Framework**: Frappe
- **Approach**: Configuration-first, minimal custom code

---

## Version

- **v1.0** | Owner: Product Team

# VEHA – Development Guidelines & AI Agent Rules

---

## 1. Development Absolute Rules

1. **Do NOT build new features if configurable** — Always check Frappe config options first
2. **Prefer in this order**:
   - DocType customization
   - Role permissions
   - Workflow configs
   - Field-based logic
   - Client scripts (light)
   - Server scripts (only if unavoidable)
   - Custom backend code (last resort)
3. **Use code ONLY when** logic cannot be handled via configuration
4. **No assumption-based development** — If requirements are unclear, ask
5. **Every change must be traceable** — Document what changed and why

---

## 2. Frappe Strategy

### Use

- Custom fields
- Role permissions
- Workflow states
- Client scripts (light UI logic only)
- Server scripts (only if unavoidable)

### Avoid

- Heavy backend changes
- Over-custom apps
- Direct database manipulation
- Bypassing Frappe's permission model

---

## 3. AI Agent Operating Rules

The AI agent MUST:

1. **Never assume missing logic** — If something is not documented, ask before implementing
2. **Always ask clarifying questions** — When requirements are ambiguous
3. **Suggest configuration-first solutions** — Code is the last resort
4. **Avoid feature creation unless necessary** — Extend existing modules first
5. **Validate every change against**:
   - User role impact (who is affected?)
   - Workflow impact (does the approval flow change?)
   - Reporting impact (do dashboards need updating?)
6. **No duplicate records** — Always check before creating
7. **Ask before destructive actions** — Never delete or overwrite without confirmation
8. **Create only, don't approve** — Agent should not auto-approve workflow transitions

---

## 4. Code Review Checklist

Before any code is merged:

- [ ] Is this achievable via Frappe config instead?
- [ ] Does it affect any user role's permissions?
- [ ] Does it change the approval workflow?
- [ ] Does it impact dashboard data?
- [ ] Is it usable by non-technical users?
- [ ] Is there a test scenario for it?
- [ ] Is it documented?

---

## 5. Naming & Convention Rules

- Custom fields: `veha_` prefix
- Client scripts: `VEHA - <DocType> - <Purpose>`
- Server scripts: `VEHA - <DocType> - <Purpose>`
- Workflows: `VEHA <Grant Type> Workflow`
- Commits: Descriptive, referencing the feature or fix

---

## 6. Forbidden Patterns

| Pattern | Why |
|---------|-----|
| Direct SQL queries | Bypasses Frappe ORM and permissions |
| Hard-coded role names in scripts | Use Frappe role checks |
| Auto-approval in scripts | Workflow must be explicit |
| Deleting records without confirmation | Data integrity |
| Skipping validation hooks | Security risk |

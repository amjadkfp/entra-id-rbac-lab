# Microsoft Entra ID — RBAC & Least-Privilege Access Lab

A hands-on identity security project demonstrating **Role-Based Access Control (RBAC)** design and the **principle of least privilege** using Microsoft Entra ID (formerly Azure AD).

---

## 🎯 Project Goal

Design and implement an access model where each identity is granted the **minimum permissions necessary** to perform its job function — then verify those boundaries actually hold under testing.

---

## 🧱 What Was Built

### 1. Test Identity Environment
| User | Job Title | Department | Purpose |
|---|---|---|---|
| Helpdesk Test User | IT Support Specialist | IT | Needs to reset passwords for staff |
| Auditor Test User | Security Auditor | Compliance | Needs read-only access to reports/logs |
| Marketing Test User | Marketing Coordinator | Marketing | Needs to manage one specific team group |

A dedicated security group, **RBAC-Test-Group**, was also created to test group-based access patterns.

![Test users list](screenshots/01-test-users-list.png)
*The 3 test identities created with role-relevant job titles.*

### 2. Role Mapping (Least-Privilege Decisions)

| User | Role Assigned | Broader Alternative Considered | Why the Narrower Role Was Chosen |
|---|---|---|---|
| helpdesk-test | **Password Administrator** | Helpdesk Administrator (flagged `PRIVILEGED`) | Only needs password resets, not session/token invalidation or extended role management |
| auditor-test | **Reports Reader** | Global Reader | Only needs read-only reporting data, not read access to the entire directory |
| marketing-test | **Owner of RBAC-Test-Group** (object-level, not a directory role) | Groups Administrator | Only needs to manage one group's membership, not every group across the tenant |

![Password Administrator assignment](screenshots/02-password-admin-assignment.png)
*helpdesk-test scoped to Password Administrator, Directory scope.*

![Reports Reader assignment](screenshots/03-reports-reader-assignment.png)
*auditor-test scoped to Reports Reader, Directory scope.*

![Group Owner assignment](screenshots/04-group-owner-marketing.png)
*marketing-test as Owner of RBAC-Test-Group only — no tenant-wide group access.*

### 3. Verification — Negative (Break-Glass) Testing
To confirm the access boundaries were real and not just configured on paper:
- Created a second, unrelated group (**Decoy-Group**)
- Signed in as `marketing-test` and attempted to add a member to Decoy-Group
- **Result: Access denied** — confirming Group Owner scope does not extend beyond the assigned group

![Negative test result](screenshots/05-negative-test-denied.png)
*marketing-test blocked from managing Decoy-Group — proof the access boundary holds.*

### 4. Audit Trail Review
- Signed in as test users and performed role-matching actions (e.g. password reset)
- Reviewed the actions in **Entra ID → Sign-in logs** and **Audit logs** as admin
- Documented what a real investigation would check: initiator identity, target account risk level, timing, and whether the action matches the assigned role's expected scope

![Sign-in logs](screenshots/06-signin-logs.png)
*Audit trail of test-user sign-ins.*

![Audit log entry](screenshots/07-audit-log-password-reset.png)
*Recorded password reset action, showing initiator and target.*

---

## 🔑 Key Takeaway

> Least privilege isn't a one-time checkbox — it's a per-role design decision, and it should be **tested**, not just configured. The gap between "what a built-in role technically allows" and "what a user actually needs" is where most real-world over-provisioning risk lives.

---

## ⚠️ Licensing Note

This tenant runs on **Microsoft Entra ID Free**. The following upgrades were identified but require an **Entra ID P1/P2 trial** to execute:
- Custom roles (hand-picked permission sets)
- Role-assignable groups (assigning a directory role directly to a group)
- Conditional Access policies
- Privileged Identity Management (PIM) — just-in-time role activation
- Access Reviews — recurring re-certification of access

These are documented as **planned next steps** below.

---

## 🚀 Next Steps / Future Upgrades

- [ ] Activate Entra ID P2 trial
- [ ] Rebuild role assignments using a **role-assignable group** instead of per-user assignment
- [ ] Build a **custom role** with hand-picked permissions (e.g. password reset only, no MFA method changes)
- [ ] Convert eligible role assignments to **PIM "Eligible"** (just-in-time activation) instead of permanent "Active"
- [ ] Add **Conditional Access** in report-only mode (require MFA for admin roles, block legacy auth)
- [ ] Set up a recurring **Access Review** on RBAC-Test-Group and role assignments
- [ ] Automate the entire setup using **Microsoft Graph PowerShell / API**

---

## 🛠️ Tools Used

- Microsoft Entra ID Admin Center (entra.microsoft.com)
- Built-in Entra roles: Password Administrator, Reports Reader, Group Owner
- Entra ID Sign-in logs & Audit logs

---

## 📸 Screenshots Checklist

> Screenshots are embedded inline above. Drop your image files into `/screenshots` using these exact filenames and they'll render automatically on GitHub — no further edits needed.

- [ ] `01-test-users-list.png`
- [ ] `02-password-admin-assignment.png`
- [ ] `03-reports-reader-assignment.png`
- [ ] `04-group-owner-marketing.png`
- [ ] `05-negative-test-denied.png`
- [ ] `06-signin-logs.png`
- [ ] `07-audit-log-password-reset.png`

---

## 📄 License

This is a personal learning/portfolio project. No real organizational data is used — all identities are synthetic test accounts.

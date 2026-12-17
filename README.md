# Megamp — Battery Warranty Claims Dashboard

A standalone, offline-ready warranty claims service desk dashboard and one-page Azure backend proposal built for the **Megamp Internship Technical Assignment**.

**Author:** Somashankar

---

## Project Files

| File | Description |
| :--- | :--- |
| `index.html` | Single-file Battery Warranty Claims Dashboard (HTML, CSS, vanilla JS — no frameworks or CDNs). |
| `proposal.pdf` | One-page backend architecture proposal covering Microsoft Azure hosting, schema, RBAC, API endpoints, and rollout plan. |
| `notes.txt` | Planned enhancements, known limitations, and AI tools disclosure. |
| `screenshots/` | Desktop (`1280×900`) and mobile (`375×812`) dashboard output previews. |

---

## Dashboard Features (`index.html`)

* **15 Seeded Claims (`WC-1001` – `WC-1015`):** Realistic battery warranty records (`MB12-YYMMDD-NNNN` serials, multiple battery models, Karnataka & South India cities, Oct–Dec 2026 dates, all four statuses).
* **Live Summary Cards:** Total, `New`, `Inspection`, `Approved`, and `Rejected` counts; clicking any card filters the table.
* **Search & Status Filter:** Case-insensitive search across Claim No or Serial No combined with the status dropdown (`All`, `New`, `Inspection`, `Approved`, `Rejected`).
* **Workflow Transitions:** Driven by a single `STATUS_FLOW` state machine:
  * `New` → **Start Inspection** → `Inspection`
  * `Inspection` → **Approve** / **Reject** → `Approved` / `Rejected` (`Final` state, no further actions)
* **Persistence & Reset:** Updates save to `localStorage` (wrapped in `try/catch`) with a **Reset demo data** button to restore the original 15 claims.
* **Desktop & Mobile Ready:** Deep-navy + electric-green UI with accessible labels, action toast feedback, and horizontal table scrolling on narrow screens.

### How to Run

Double-click `index.html` (or open it directly in any modern web browser). No server, build tool, or internet connection is required.

---

## Backend Proposal Summary (`proposal.pdf`)

* **Cloud Stack:** Azure App Service (REST API), Azure SQL / PostgreSQL Flexible Server (claims + audit trail), Azure Blob Storage (battery failure photos), and Azure Monitor (~`$35–$50/mo` factory estimate, compared against self-hosted trade-offs).
* **Data Model:** 5 relational tables (`users`, `customers`, `batteries`, `claims`, `claim_status_history`) with performance indexes on `claim_no`, `serial`, `status`, and `claim_date`.
* **Security & RBAC:** Microsoft Entra ID / JWT login, HTTPS/TLS, role-based API checks (`Viewer`, `Service Engineer`, `Approver / Manager`, `Admin`), and immutable status history logging.

---

## Screenshots

### Desktop View (`1280×900`)
![Desktop Dashboard View](screenshots/desktop.png)

### Mobile View (`375×812`)
![Mobile Dashboard View](screenshots/mobile.png)


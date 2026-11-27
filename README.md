# wEase — Money & Tax, Made Easy for Malaysian Freelancers and SMEs

**wEase** helps Malaysian freelancers, gig workers and small businesses track income from every source, see their tax position as they go, and issue LHDN MyInvois-style e-Invoices — instead of scrambling when the filing deadline arrives.

> 🔒 **This is a showcase repository.** The wEase source code is private and proprietary to TambahDarab.Co. It is available for review on request — contact [@asteraaaaa](https://github.com/asteraaaaa).

<p align="center">
  <img src="images/dashboard.png" alt="Freelancer dashboard: monthly income, months tracked, next filing deadline and tax pulse" width="260">
  <img src="images/tax-estimator.png" alt="Tax estimator with effective-rate gauge and summary" width="260">
  <img src="images/einvoice.png" alt="Accepted e-Invoice with seller, buyer and line items" width="260">
</p>

*Screenshots use fictional demo data.*

---

## The problem

Freelancers and micro-businesses in Malaysia often earn through many channels at once — Fiverr and direct clients, Shopee and Lazada, Grab and Foodpanda, bank transfers. Income is scattered, expenses go unrecorded, and tax only becomes real when the LHDN deadline is close. With e-Invoicing being rolled out through MyInvois, small businesses also need a simple way to issue compliant invoices.

## What wEase does

| | |
| --- | --- |
| 💸 **Income & expense tracking** | Every source in one place, with categories, tax-deductible flags, bank connections and monthly / annual reports with CSV export |
| 🧮 **Tax estimator** | Year-to-date estimate using Malaysian resident individual rates (with reliefs and the RM400 rebate) or SME company rates, plus an LHDN-style bracket breakdown and a live relief calculator |
| 📅 **Deadlines & notifications** | Tracks the filing deadlines that apply to the user and reminds them of anything overdue or due soon |
| 🧾 **e-Invoices** | MyInvois-style lifecycle: draft from a transaction → add seller, buyer and line items → generate → submit (mock) → accepted |
| 📷 **Receipt capture** | Upload a receipt, extract merchant, date and total, and save it as a linked, tax-deductible expense |
| 📊 **Dashboards** | Separate freelancer and SME views: income by category, profit margin, SST threshold progress for businesses |
| 💬 **Assistant** | Answers questions about the user's own income, expenses, tax and deadlines from their wEase data |

> MVP note: the MyInvois submission and receipt OCR are deterministic mocks, deadline dates are placeholders, and tax figures are estimates — not tax advice.

---

## Screenshots

| Dashboard | Insights | Transactions |
| --- | --- | --- |
| <img src="images/dashboard.png" width="240"> | <img src="images/dashboard-insights.png" width="240"> | <img src="images/transactions.png" width="240"> |

| Tax estimator | LHDN breakdown | Assistant |
| --- | --- | --- |
| <img src="images/tax-estimator.png" width="240"> | <img src="images/lhdn-breakdown.png" width="240"> | <img src="images/assistant.png" width="240"> |

| e-Invoice | Onboarding |
| --- | --- |
| <img src="images/einvoice.png" width="240"> | <img src="images/onboarding.jpg" width="240"> |

### API (Swagger UI)

![Swagger UI showing the Dashboard, Reports, e-Invoice, Tax Deadlines and Receipts endpoint groups](images/swagger-ui.png)

---

## Architecture

```mermaid
flowchart LR
  A["React + TypeScript app<br/>(mobile-first)"] -- "REST / JSON<br/>JWT" --> B["Express 5 API"]
  subgraph API ["Node.js API"]
    B --> C["Routes"] --> D["Services<br/>tax engine · e-Invoice · receipts · notifications"] --> E["Repositories"]
  end
  E --> F[("PostgreSQL 16")]
  D -. "mock" .-> G["MyInvois submission"]
  D -. "mock" .-> H["Receipt OCR"]
```

* **Layered API:** routes → services → repositories, with all SQL in the repository layer and plain numbered SQL migrations.
* **One tax engine:** the dashboards, tax estimator, LHDN breakdown, notifications and assistant all read from the same calculation, so every screen shows the same figures.
* **Auth:** JWT access and refresh tokens, revocable refresh tokens, rate-limited login.

## Tech stack

**Backend:** Node.js 22 · Express 5 · PostgreSQL 16 (`pg`) · JWT · bcrypt · Multer · OpenAPI 3.1 + Swagger UI
**Frontend:** React 18 · TypeScript · Vite · Tailwind CSS 4 · Motion · axios
**Quality:** Jest + Supertest · GitHub Actions CI

## Engineering in numbers

| | |
| --- | --- |
| API operations documented in OpenAPI 3.1 | **60** |
| Integration tests (run against a real PostgreSQL database) | **402** |
| Statement coverage | **~93 %** |
| CI | install → migrate → test → coverage on every push and pull request |

---

## Team — TambahDarab.Co

| Role | |
| --- | --- |
| CEO & prototype developer | Izzah |
| CTO | Nana |
| COO | Fatin |
| CFO | Filzah |
| CMO | Nawal |

---

## Licence

The screenshots and text in this repository are © 2026 TambahDarab.Co. All rights reserved. See [LICENSE](LICENSE).

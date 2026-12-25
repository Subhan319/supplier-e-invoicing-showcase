<h1 align="center">UAE E-Invoicing Readiness</h1>
<p align="center"><b>Digital transformation for supplier onboarding.</b><br/>Invite every supplier. Collect the right e-invoicing details. See who is ready.</p>

<p align="center"><img src="assets/uae-five-corner-model.jpg" alt="The UAE five-corner e-invoicing model" width="900" /></p>

<p align="center">
  <img src="https://img.shields.io/badge/UAE-E--Invoicing-0F766E?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Peppol-Ready%20data-B7832A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Encryption-AES--256-0D2F2A?style=for-the-badge" />
</p>

<p align="center"><a href="assets/video/supplier-e-invoicing-demo.mp4"><b>🎬 Watch the full video</b></a> &nbsp;·&nbsp; about 95 seconds, no sound · highlights below</p>

<p align="center"><img src="assets/video/supplier-e-invoicing-demo.gif" alt="UAE E-Invoicing Readiness demo" width="900" /></p>

> This repository is a **showcase**: overview, screenshots and video. The application source code is not published.
>
> The pictures and the video are **demo screens**, redrawn to illustrate the application. Every company, person, number and document in them is made up. This is an independent project, not a government service.

---

## 📌 Why this app

E-invoicing becomes mandatory in the UAE in phases from **1 January 2027**. A company needs correct tax details from its suppliers before that. By e-mail and spreadsheet this means many messages, missing documents and no clear view of who has answered.

**UAE E-Invoicing Readiness** turns it into one guided campaign. Each supplier gets a personal link, completes a short form and uploads two documents. The finance team sees where every supplier stands, and reminders go out automatically until the supplier submits.

---

## 🇦🇪 How UAE e-invoicing works

An e-invoice is **structured data (XML)** that systems can read. A PDF or paper invoice alone does not count. Invoices travel between companies through **Accredited Service Providers (ASPs)**, which are accredited by the Ministry of Finance.

```mermaid
flowchart LR
    C1["🏢 Supplier<br/>Corner 1"] -->|invoice data| C2["🔗 Supplier's ASP<br/>Corner 2"]
    C2 -->|XML over Peppol| C3["🔗 Buyer's ASP<br/>Corner 3"]
    C3 -->|e-invoice| C4["🏬 Buyer<br/>Corner 4"]
    C2 -->|tax data| C5["🏛️ Federal Tax Authority<br/>Corner 5"]
    C3 -->|tax data| C5
```

1. **The supplier** sends the invoice data to its ASP.
2. **The supplier's ASP** checks it, converts it to the UAE standard XML and sends it to the buyer's ASP.
3. It also reports the tax data to the **Federal Tax Authority (FTA)**.
4. **The buyer's ASP** checks the invoice, delivers it to the buyer and reports its tax data too.
5. **Confirmations** return to both companies through their ASPs.

### 📅 Dates

<p align="center"><img src="assets/uae-timeline.jpg" alt="E-invoicing start dates in the UAE" width="800" /></p>

| Who | Appoint an ASP by | E-invoicing from |
|---|---|---|
| Revenue of AED 50 million or more | 30 October 2026 | **1 January 2027** |
| Revenue below AED 50 million | 31 March 2027 | **1 July 2027** |
| Government entities | 31 March 2027 | **1 October 2027** |

Transactions between businesses and with government are in scope. Sales to consumers are not in scope at present.

### 🔗 Connecting to an ASP

1. Choose one ASP from the Ministry of Finance list and sign a contract. The same ASP is used for sending and receiving.
2. Start the onboarding in **EmaraTax**, the FTA portal, and continue in the ASP's own portal.
3. Test the exchange and the reporting.
4. Go live.

<sub>Source: UAE Ministry of Finance, <a href="https://mof.gov.ae/wp-content/uploads/2026/10/UAE-Electronic-Invoicing-Guidelines_En.pdf">Electronic Invoicing Guidelines V2.1</a>, 25 November 2026. This is a short summary, not tax advice. Check the official guidelines for your own case.</sub>

---

## 🎯 Where this application helps

The application works **before** the invoices start to flow. It prepares the supplier data that e-invoicing depends on. It does not send invoices, and it does not replace an ASP.

| Detail collected | Why it matters |
|---|---|
| **Tax Registration Number (TRN)** | 15 digits, checked while typing |
| **Tax Identification Number (TIN)** | The first 10 digits of the TRN |
| **Peppol ID** | `0235` + TIN, calculated by the application so it cannot be mistyped |
| **Go-live date** | Shows which suppliers start first |
| **VAT certificate and FTA portal screenshot** | Let the finance team compare the details |

---

## ⚙️ How the application works

```mermaid
flowchart LR
    A["🏢 Supplier record<br/>from the ERP"] --> B["✉️ Personal<br/>invitation"]
    B --> C["🔐 One-time<br/>access code"]
    C --> D["📝 E-invoicing profile<br/>and documents"]
    D --> E["✅ Review<br/>and submit"]
    E --> F["📊 Campaign tracker<br/>for the finance team"]
    F -. "not submitted yet" .-> G["⏰ Automatic<br/>reminder"]
    G -.-> C
```

---

## ✨ Features

### 🏢 For suppliers
- Short form with a progress list and a draft that can be continued later
- Checks each number while it is typed
- Drag-and-drop upload for PDF, JPG and PNG
- Confirmation e-mail with a reference number

### 📊 For the campaign team
- Suppliers counted at each step: e-mailed, opened, verified, started, submitted
- Filters, search and export to Excel (CSV)
- One view with the record, profile, documents and e-mail history of a supplier
- Send an invitation or a reminder to one supplier at any time

### 🛠️ For administrators
- Deadline, automatic reminders and e-mail attachment
- Staff access as viewer or administrator
- Activity list that records every change

### 🔐 Supplier MFA notices
- A second campaign that tells portal users to set up multi-factor authentication (MFA)
- Sends in small runs, with a limit set by the administrator
- Preview and test e-mail before the real mailing
- Failed e-mails are tried again, and one address can be stopped

---

## 🛡️ Safety by design

<p align="center"><img src="assets/encryption.jpg" alt="Requests are encrypted from the browser to the database" width="900" /></p>

| Risk | What the app does |
|---|---|
| **Someone reads the request** | Details, codes and answers are encrypted with AES-256-GCM inside the app, on top of HTTPS |
| **A request is copied and sent again** | Each request has a sequence number and cannot be replayed |
| **A file is changed on the way** | Its SHA-256 fingerprint is sent inside the encrypted request |
| **A link is forwarded** | The code goes only to the invited e-mail address |
| **A code is guessed or reused** | It works once, expires after 15 minutes, and requests are limited |
| **Too many e-mails** | Limits per run, pause switches and a last day for sending |

---

## 💼 Benefits

| For | Benefit |
|---|---|
| **Suppliers** | One short form, no password, clear next steps |
| **Finance** | Complete tax details and documents in one place |
| **Campaign team** | Always knows who still has to answer |
| **Audit** | A record of who changed or sent what, and when |

---

## 🖼️ Screenshots

### Supplier
| Invitation e-mail | Access code |
|---|---|
| ![Invitation e-mail](assets/screenshots/01-invitation-email.jpg) | ![Access code](assets/screenshots/02-access-code.jpg) |

| E-invoicing profile | Documents |
|---|---|
| ![E-invoicing profile](assets/screenshots/03-e-invoicing-profile.jpg) | ![Documents](assets/screenshots/04-documents.jpg) |

| Review and submit | Submitted |
|---|---|
| ![Review and submit](assets/screenshots/05-review-and-submit.jpg) | ![Submitted](assets/screenshots/06-submitted.jpg) |

### Campaign team
| Campaign tracker | Supplier details |
|---|---|
| ![Campaign tracker](assets/screenshots/07-campaign-tracker.jpg) | ![Supplier details](assets/screenshots/08-supplier-details.jpg) |

| Administration | MFA notice tracker |
|---|---|
| ![Administration](assets/screenshots/09-administration.jpg) | ![MFA notice tracker](assets/screenshots/10-mfa-notice-tracker.jpg) |

| MFA administration |
|---|
| ![MFA administration](assets/screenshots/11-mfa-administration.jpg) |

### Small screen
<p>
  <img src="assets/screenshots/12-mobile-tracker.jpg" width="280" alt="Campaign tracker on a phone" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/13-mobile-submitted.jpg" width="280" alt="Submitted profile on a phone" />
</p>

---

## 🧱 Technology

| Layer | Technology |
|---|---|
| Web application | JavaScript, CSS, responsive pages |
| Business logic | SQL and database packages |
| Security | Web Crypto (AES-256-GCM, RSA-OAEP, SHA-256), one-time codes |
| Documents | Cloud object storage |
| Automation | Scheduled jobs for invitations and reminders |
| Supplier data | ERP records |

---

## 🎓 Skills shown in this project

| Area | Skills |
|---|---|
| **Digital transformation** | Turning an e-mail and spreadsheet task into one guided process |
| **UAE e-invoicing** | Five-corner model, ASPs, TRN, TIN and Peppol ID |
| **Web development** | JavaScript, CSS, form checks, file upload |
| **Security** | Application-level encryption, one-time codes, activity history |
| **Automation** | Scheduled reminders with limits and pause switches |

---

## 👤 Author

**[Subhan319](https://github.com/Subhan319)** · Digital transformation, AI automation and system integration

See also: [AI Supplier Registration](https://github.com/Subhan319/ai-supplier-registration), a supplier onboarding project with AI document analysis.

Do you have a question about this project, or a similar idea? I am happy to talk about it.

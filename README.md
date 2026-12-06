<p align="center">
  <a href="https://parser-api.micro-ki.de" target="_blank" rel="noopener noreferrer">
    <img src="assets/icon.svg" width="90" height="90" alt="Parser API KI+ Logo">
  </a>
</p>

<h1 align="center">Parser API KI+ for Make</h1>

<p align="center">
  <b>Extract structured, validated JSON data from business documents with 100% static schema mapping in Make.</b>
</p>

<p align="center">
  <a href="https://www.make.com/en/hq/app-invitation/14daf32a9d18de978f6d1a4d2a23c015"><img src="https://img.shields.io/badge/Make-Install%20Custom%20App-purple?style=flat-square&logo=make" alt="Install in Make"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License: MIT"></a>
  <a href="https://parser-api.micro-ki.de/doku#make"><img src="https://img.shields.io/badge/Docs-English%20%26%20German-007a8a.svg?style=flat-square" alt="Documentation"></a>
  <img src="https://img.shields.io/badge/AI%20Inference-EU%20Hosted%20(GDPR)-0b7a2f.svg?style=flat-square" alt="EU Hosted">
  <img src="https://img.shields.io/badge/Schemas-invoice%20%7C%20creditnote%20%7C%20deliverynote%20%7C%20purchaseorder%20%7C%20bankstatement%20%7C%20cv-3d4a56.svg?style=flat-square" alt="Schemas">
</p>

<p align="center">
  <sub>🇩🇪 <b>Deutschsprachige Dokumentation &amp; Blueprints:</b> <a href="https://parser-api.micro-ki.de/make">Make-Integration (/make)</a> · <a href="https://parser-api.micro-ki.de/doku/make.de.md">Handbuch DE (.md)</a> · <a href="https://parser-api.micro-ki.de/doku/make.de.pdf">Handbuch DE (.pdf)</a> · <a href="https://parser-api.micro-ki.de/doku#make">API-Doku (DE/EN)</a></sub>
</p>

---

Official [Make](https://www.make.com/) Custom App for [Parser API KI+](https://parser-api.micro-ki.de). It sends business documents to `https://parser-api.micro-ki.de` and returns fixed, predictable JSON schemas (`invoice.v1`, `creditnote.v1`, `deliverynote.v1`, `purchaseorder.v1`, `bankstatement.v1`, `cv.v1`).

- **Deterministic Fast Path:** Structured e-documents (ZUGFeRD 1.0 & 2.x, Factur-X, XRechnung CII/UBL, Peppol BIS, EDIFACT INVOIC/DESADV, camt.052/053/054, SWIFT MT940/MT942) are parsed deterministically without AI at lightning speed.
- **EU-Hosted AI OCR:** Office documents (`DOCX`, `ODT`, `TXT`), scanned PDFs, and photos (`PDF`, `JPG`, `PNG`, `WEBP`, `TIFF`, `HEIC`) are processed via OCR and LLMs hosted entirely within the European Union (GDPR-compliant, no model training on customer data).
- **100% Static Output Interface:** Every document type has a dedicated Make module with all schema pills pre-declared. You can map `Invoice number`, `IBAN`, `Totals`, `Lines[]`, etc. immediately—without having to run a sample document through Make first.

The app definition and blueprints in this repository are free and [MIT-licensed](LICENSE). Parser API KI+ is a paid service; real document processing consumes prepaid credits from your account (no subscription required).

---

## Table of Contents

- [Typical Automation Workflows](#typical-automation-workflows)
- [Two Ways to Integrate in Make](#two-ways-to-integrate-in-make)
- [Installation in Make](#installation-in-make)
- [Connection & API Keys](#connection--api-keys)
- [Modules](#modules)
- [Quick Start](#quick-start)
- [Working with Line Items & Arrays](#working-with-line-items--arrays)
- [Public Sample Files for Free Testing](#public-sample-files-for-free-testing)
- [Ready-to-Import Make Blueprints (HTTP v4)](#ready-to-import-make-blueprints-http-v4)
- [Advanced Settings](#advanced-settings)
- [Error Handling & Automatic Retries](#error-handling--automatic-retries)
- [Timeout & Performance](#timeout--performance)
- [Documentation & Links](#documentation--links)
- [License & Support](#license--support)

---

## Typical Automation Workflows

- 📥 **Accounts Payable & Invoicing:** Watch email attachments in **Gmail** or **Microsoft 365 / Outlook**, or monitor folders in **Google Drive**, **OneDrive**, or **Dropbox**. Parse incoming supplier invoices and write line items directly into QuickBooks, Xero, DATEV, Sage, SAP, Airtable, or Google Sheets.
- 🔀 **Intelligent Document Router:** When documents arrive at a generic mailbox, catch mismatches using `error.detected_type` (for example, if a supplier sends a credit note or purchase order to the invoice address) and route them to the correct workflow branch automatically.
- 🏦 **Automated Bank Reconciliation:** Read incoming account statements (whether as scanned PDF, XML camt.053, or SWIFT MT940), extract `transactions[]` with their booking dates, reference IDs, and counterparties, and match them against open invoices in your ERP or CRM.
- 👥 **HR & Applicant Tracking (ATS):** Ingest candidate resumes and parse structured candidate data (contact information, work experience, education, skills, languages) into Notion, Airtable, or Personio.
- 📦 **Supply Chain & Logistics:** Parse delivery notes and purchase orders to verify shipped line items against expected order items.

---

## Two Ways to Integrate in Make

| Feature | Custom App Modules *(Recommended)* | Turnkey Blueprints (HTTP v4) |
| --- | --- | --- |
| **Best for** | Building custom Make scenarios from scratch | Turnkey jumpstart with full error handling |
| **Setup** | [Install via 1-click invite link](#installation-in-make) | Import `.make.json` into scenario canvas |
| **Field Mapping** | **100% static pills** (instant autocomplete in mapping drawer) | Pre-mapped HTTP response formulas |
| **Routing & Retries** | Configured via native Make router & error directives | 6-route router (`ok`, `human`, `credits`, `wait`, `unusable`, `other`) pre-built |
| **Prerequisites** | Free Custom App installation | Standard Make HTTP module (built-in) |

---

## Installation in Make

Install the custom app into your Make organization via the official invite link:

👉 **[Install Parser API KI+ in Make](https://www.make.com/en/hq/app-invitation/14daf32a9d18de978f6d1a4d2a23c015)**

Once accepted, **Parser API KI+** appears in the Make module drawer with all document and account modules ready to use.

---

## Connection & API Keys

Add a **Parser API KI+** module to your scenario, click **Add Connection**, and paste your API key without the `Bearer` prefix:

| Key | Usage & Cost | Description |
| --- | --- | --- |
| `pak_live_…` | **Live account** (Spends credits) | Your production API key from the [Parser API KI+ Dashboard](https://parser-api.micro-ki.de/account/zugang). Parsing real files spends prepaid credits. Need credits? [Get the Starter Package](https://parser-api.micro-ki.de/starten) (German web checkout · pay-as-you-go, no recurring subscription). |
| `pak_test_X0001` | **Public Sandbox** (`0` credits, free) | Public test key. Ignores uploaded file content, executes no AI inference, spends **`0` credits**, and instantly returns the official reference sample JSON for the chosen endpoint. Ideal for building and testing workflows. |

> **Security & Validation:** Saving a connection automatically verifies the key against `GET /api/v1/account` (`0` credits) and displays your account email address beside the connection name. The server host is strictly pinned to `https://parser-api.micro-ki.de` so credentials are never transmitted elsewhere.

---

## Modules

### Document Parsing (Actions)

Each document type has its own specialized module so Make renders a **100% static output interface** in the mapping dialog immediately:

| Module | Endpoint | Output Schema | Specification (EN / DE) |
| --- | --- | --- | --- |
| **Parse an invoice** | `POST /api/v1/invoice` | Fixed schema `invoice.v1` | [EN](https://parser-api.micro-ki.de/doku/rechnung.en.md) ([PDF](https://parser-api.micro-ki.de/doku/rechnung.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/rechnung.de.md) ([PDF](https://parser-api.micro-ki.de/doku/rechnung.de.pdf)) |
| **Parse a credit note** | `POST /api/v1/credit-note` | Fixed schema `creditnote.v1` | [EN](https://parser-api.micro-ki.de/doku/gutschrift.en.md) ([PDF](https://parser-api.micro-ki.de/doku/gutschrift.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/gutschrift.de.md) ([PDF](https://parser-api.micro-ki.de/doku/gutschrift.de.pdf)) |
| **Parse a delivery note** | `POST /api/v1/delivery-note` | Fixed schema `deliverynote.v1` | [EN](https://parser-api.micro-ki.de/doku/lieferschein.en.md) ([PDF](https://parser-api.micro-ki.de/doku/lieferschein.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/lieferschein.de.md) ([PDF](https://parser-api.micro-ki.de/doku/lieferschein.de.pdf)) |
| **Parse a purchase order** | `POST /api/v1/purchase-order` | Fixed schema `purchaseorder.v1` | [EN](https://parser-api.micro-ki.de/doku/bestellung.en.md) ([PDF](https://parser-api.micro-ki.de/doku/bestellung.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/bestellung.de.md) ([PDF](https://parser-api.micro-ki.de/doku/bestellung.de.pdf)) |
| **Parse a bank statement** | `POST /api/v1/bank-statement` | Fixed schema `bankstatement.v1` | [EN](https://parser-api.micro-ki.de/doku/kontoauszug.en.md) ([PDF](https://parser-api.micro-ki.de/doku/kontoauszug.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/kontoauszug.de.md) ([PDF](https://parser-api.micro-ki.de/doku/kontoauszug.de.pdf)) |
| **Parse a CV** | `POST /api/v1/cv` | Fixed schema `cv.v1` | [EN](https://parser-api.micro-ki.de/doku/lebenslauf.en.md) ([PDF](https://parser-api.micro-ki.de/doku/lebenslauf.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/lebenslauf.de.md) ([PDF](https://parser-api.micro-ki.de/doku/lebenslauf.de.pdf)) |

### Account & Usage

| Module | Endpoint | Type | Description |
| --- | --- | --- | --- |
| **Get a quote** | `POST /api/v1/quote` | Action | Calculates the exact credit cost, billable units, kind, and detected page count before parsing (`0` credits spent). |
| **Get an account** | `GET /api/v1/account` | Action | Returns your current credit balance, available credits, low-credit alert thresholds, and email (`0` credits spent). |
| **Search usage entries** | `GET /api/v1/usage` | Search | Iterates over usage records from today and yesterday (up to 50 calls, newest first). Filterable by document type. |

### Universal REST

| Module | Endpoint | Description |
| --- | --- | --- |
| **Make an API call** | `/api/v1/…` | Performs an authorized request to any current or future endpoint on `parser-api.micro-ki.de` (fixed host protection). |

---

## Quick Start

1. **Get the File:** Add an initial trigger/module that provides a binary file, e.g.:
   - **Gmail > Watch Attachments**
   - **Google Drive > Download a File**
   - **Dropbox / OneDrive > Download a File**
   - **HTTP > Download a file**
2. **Add Parser API KI+:** Insert the appropriate parse module (e.g. **Parse an invoice**).
3. **Map the File:** Map the binary data and file name from the source module:
   - **File:** `Data` (`{{1.data}}`)
   - **File name:** `File name` (`{{1.fileName}}`, including the extension such as `invoice.pdf`)
4. **Map the Output Pills:** Drag and drop the pre-populated output pills into your target app (e.g. `Invoice number`, `Issue date`, `Amount due`, `Supplier Name`, `IBAN`).
5. **Run & Test:** Test the scenario using your live key or the free sandbox key `pak_test_X0001`.

---

## Working with Line Items & Arrays

Documents such as invoices, delivery notes, and bank statements contain repeating item arrays (`lines[]` or `transactions[]`).

To process these items individually in Make:

```
[ Download File ] ➔ [ Parse an invoice ] ➔ [ Flow Control: Iterator ] ➔ [ Target App: Create Record ]
                                                    │
                                      Array: `body.lines[]`
```

1. Insert Make's native **Flow Control > Iterator** module directly after the parse module.
2. In the **Array** field of the Iterator, select the `lines[]` (or `transactions[]`) pill from the parse module.
3. In subsequent modules (e.g. *Google Sheets > Add a Row* or *ERP > Create Invoice Item*), map individual item pills from the Iterator:
   - `Description` / `Name`
   - `Quantity` & `Unit`
   - `Unit price (net)`
   - `Total amount (net / gross)`
   - `VAT rate (%)`
4. *(Optional)* Use a **Flow Control > Array Aggregator** or **Text Aggregator** after the loop to summarize processed items back into a single bundle or email body.

---

## Public Sample Files for Free Testing

You can build and test end-to-end Make scenarios immediately without connecting external mailboxes or spending credits. Use **HTTP > Download a file** with one of these public synthetic sample files:

| Document Type | Format | Sample Download URL |
| --- | --- | --- |
| **Invoice** (Hybrid e-invoice) | ZUGFeRD / Factur-X PDF | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/invoice.pdf` |
| **Invoice** (Pure XML) | XRechnung CII XML | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/invoice.xml` |
| **Credit Note** | PDF Scan | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/credit-note.pdf` |
| **Delivery Note** | PDF Scan | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/delivery-note.pdf` |
| **Purchase Order** | PDF Scan | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/purchase-order.pdf` |
| **Bank Statement** | Multi-page PDF | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/bank-statement.pdf` |
| **CV / Resume** | English PDF CV | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/cv.pdf` |

Combine these sample URLs with the sandbox key `pak_test_X0001` for 100% free offline development.

---

## Ready-to-Import Make Blueprints (HTTP v4)

Prefer a production-grade, turnkey scenario without wiring router branches or retry routines by hand? Import one of our ready-to-run Make blueprints from [`blueprints/`](blueprints/):

| Document Type | Blueprint File | Key Features Included |
| --- | --- | --- |
| **Invoice** | [`parser-api-ki-invoice.make.json`](blueprints/parser-api-ki-invoice.make.json) | 6-branch router (`ok`, `human`, `credits`, `wait`, `unusable`, `other`), 100% pre-mapped invoice schema fields, 60s auto-retry, optional support |
| **Credit Note** | [`parser-api-ki-credit-note.make.json`](blueprints/parser-api-ki-credit-note.make.json) | Full credit note schema mapping (`preceding_number`, positive line totals, totals), review queue, auto-retry |
| **Delivery Note** | [`parser-api-ki-delivery-note.make.json`](blueprints/parser-api-ki-delivery-note.make.json) | Delivery lines (`quantity`, `unit`), sender, recipient, auto-retry |
| **Purchase Order** | [`parser-api-ki-purchase-order.make.json`](blueprints/parser-api-ki-purchase-order.make.json) | Buyer, seller, order items, lines, totals, auto-retry |
| **Bank Statement** | [`parser-api-ki-bank-statement.make.json`](blueprints/parser-api-ki-bank-statement.make.json) | Statement period, opening/closing balances, full transaction array (`CRDT`/`DBIT`), auto-retry |
| **CV / Resume** | [`parser-api-ki-cv.make.json`](blueprints/parser-api-ki-cv.make.json) | Person contact data (`email`, `phone`), experience, education, skills, certifications, auto-retry |

### How to Import into Make:
1. In Make, create a new scenario, open the **`...` (More)** menu in the bottom toolbar, and select **Import Blueprint**.
2. Upload the desired `.make.json` file.
3. Under **Credentials** on the parse module (`[2]`), select or add your **API Key Auth** keychain (`Authorization: Bearer pak_live_...` or test key `Bearer pak_test_X0001`). Select the same keychain on the retry module (`[1002]`).
4. Read the **Scenario Notes** (purple sticky note markers on the canvas and in Make's Notes drawer) for details on attaching your target system or configuring alerts.

---

## Advanced Settings

Toggle **Show advanced settings** at the bottom of a parse or quote module to configure optional headers:

| Setting | Parameter | Available in | Effect |
| --- | --- | --- | --- |
| **Read lines with OCR** | `linesOcr` (Boolean, default `false`) | **Parse an invoice**, **Get a quote** | Sends `X-Parser-Lines: ocr`. For hybrid ZUGFeRD or Factur-X PDFs in the `MINIMUM` or `BASIC WL` profile whose embedded XML contains totals but no line items (`warnings` contains `xml_without_lines`). The AI reads line items from the visible page while preserving XML header and total values intact. Billed at the per-page PDF-OCR rate. |
| **Force fresh read** | `force` (Boolean, default `false`) | All **Parse** modules, **Get a quote** | Sends `X-Parser-Force: 1`. Bypasses the 15-minute server cache and forces a fresh extraction (spending credits again). On hybrid ZUGFeRD/Factur-X PDFs, skips the embedded XML and reads the visible page via OCR (`xml_forced_ocr`). In **Get a quote**, calculates the price of a fresh parse (`0` credits). |
| **Idempotency key** | `idempotencyKey` (Text, optional) | All **Parse** modules | Sends `Idempotency-Key` (`8` to `128` characters: `A–Z`, `a–z`, `0–9`, `.`, `_`, `-`). **Leave empty for automatic deduplication:** identical files uploaded within 15 minutes are cached by SHA-256 hash at `0` credits. When set, provide a unique key per file that remains identical across retries; reusing the key for a different file returns `409 idempotency_key_conflict`. |

---

## Error Handling & Automatic Retries

All API responses include the HTTP status code, stable snake_case `error.code`, descriptive English `error.message`, and—when a document was sent to the wrong endpoint—the `detected_type` hint:

- **Automatic Scenario Retries (`RateLimitError` / `ConnectionError`):**
  - `429 rate_limited` (exceeded requests per minute or concurrent parses)
  - `409 parse_in_progress` (the identical file is currently being processed by another worker)
  - `409 account_busy` (transient lock contention while reserving credits)
  - `502` / `503` / `504` and transient `500` server errors
  Make automatically pauses and retries execution according to your scenario error directives.
- **Immediate Failure (`RuntimeError`, not retried):**
  - `401` (invalid or missing API key)
  - `402 insufficient_credits` (credit balance too low; no AI is executed)
  - `409 idempotency_key_conflict` (idempotency key reused with a different file)
  - `413 document_too_large` / `415` (unsupported format or empty payload)
  - `422` (`not_an_invoice`, `unsupported_document_type`, `page_limit_exceeded`, `password_protected`)
  - `500 account_corrupt` / `capture_corrupt`

---

## Timeout & Performance

The app configures a **280-second (`280,000 ms`) HTTP timeout** via [`src/general/common.json`](src/general/common.json) and [`src/general/base.iml.json`](src/general/base.iml.json) (`"timeout": "{{common.timeout}}"`), matching the 270-second server processing budget of Parser API KI+:

- **Structured E-Invoices & Statements** (ZUGFeRD, Factur-X, XRechnung, EDIFACT, camt, MT940): Processed in **`< 2 seconds`** deterministically.
- **Scanned Multi-Page PDFs & Images** (up to 20 pages / 15 MB): Complete OCR and AI extraction within the full 280-second window.

---

## Documentation & Links

- **Make Integration Guides:**
  - English: [PDF](https://parser-api.micro-ki.de/doku/make.en.pdf) · [Markdown](https://parser-api.micro-ki.de/doku/make.en.md)
  - Deutsch: [PDF](https://parser-api.micro-ki.de/doku/make.de.pdf) · [Markdown](https://parser-api.micro-ki.de/doku/make.de.md)
- **Detailed Endpoint Specifications (English & German):**
  - Invoice (`invoice.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/rechnung.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/rechnung.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/rechnung.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/rechnung.de.pdf)
  - Credit Note (`creditnote.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/gutschrift.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/gutschrift.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/gutschrift.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/gutschrift.de.pdf)
  - Delivery Note (`deliverynote.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/lieferschein.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/lieferschein.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/lieferschein.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/lieferschein.de.pdf)
  - Purchase Order (`purchaseorder.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/bestellung.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/bestellung.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/bestellung.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/bestellung.de.pdf)
  - Bank Statement (`bankstatement.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/kontoauszug.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/kontoauszug.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/kontoauszug.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/kontoauszug.de.pdf)
  - CV (`cv.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/lebenslauf.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/lebenslauf.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/lebenslauf.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/lebenslauf.de.pdf)
- **Platform Reference:**
  - [Micro-KI+ Platform & Product Overview](https://micro-ki.de)
  - [Parser API KI+ Web Documentation](https://parser-api.micro-ki.de/doku#make)
  - [Make Integration Landing Page](https://parser-api.micro-ki.de/make)
  - [Apps SDK Development & Generator](docs/development.md)

---

## License & Support

- **App License:** [MIT](LICENSE) — The MIT license covers this Make Custom App and the blueprints. Parser API KI+ is a commercial web service.
- **Issues & Contributions:** Report bugs or suggest improvements in [GitHub Issues](https://github.com/Micro-KI/make-app-parser-api-ki/issues).
- **Security Inquiries:** For vulnerability disclosures, please review [SECURITY.md](https://github.com/Micro-KI/n8n-nodes-parser-api-ki/blob/main/SECURITY.md) or contact `support@micro-ki.de`.

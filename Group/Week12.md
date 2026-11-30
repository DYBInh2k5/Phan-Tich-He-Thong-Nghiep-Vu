# FACULTY OF TECHNOLOGY — HOA SEN UNIVERSITY
## COURSE: BUSINESS SYSTEMS ANALYSIS (BSA) — ACADEMIC YEAR 2026–2027, SEMESTER 1
### WEEK 12: GROUP ASSIGNMENT REPORT
**Topic:** TO-BE Validation & ERP Gap Analysis

---

# GROUP ASSIGNMENT REPORT (WEEK 12)
## TO-BE PROCESS VALIDATION & ERP GAP ANALYSIS ON ODOO ENTERPRISE

* **Course Title:** Business Systems Analysis (BSA) — Course Code: 2631
* **Course Instructor:** MSc. Nguyen Thi Thanh Thanh
* **Assigned Team:** **Group 6**
* **Project Domain / Scenario:** Scenario B — B2B Wholesale & Distribution (Office Supplies & Stationery)
* **Simulated Enterprise:** OfficePro Distribution Co., Ltd.
* **Team Members & Contribution:**
  1. **Vo Duy Binh (Student ID: 22301500)** — Team Leader / Lead Business Analyst & Solutions Architect (50%)
  2. **Pham Nguyen Gia Thuan (Student ID: 22204631)** — QA Specialist & Inventory/Operations Analyst (50%)
* **ERP Validation Environment:** Odoo Enterprise Cloud SaaS v18.0 ([https://edu-officeprodistribution.odoo.com/odoo](https://edu-officeprodistribution.odoo.com/odoo))
* **Submission Date:** November 30, 2026

---

## 1. SELECTED USE CASES FOR ERP WORKFLOW VALIDATION

In strict accordance with Slide 5 of the Week 12 lecture guidelines, Group 6 selected **three core business use cases** that represent the critical operational backbone of OfficePro Distribution Co., Ltd. These use cases involve direct, meaningful transactions on our live Odoo database rather than theoretical assumptions:

```mermaid
flowchart LR
    subgraph ACTORS["Enterprise Actors"]
        SalesStaff["Sales Representative\n(B2B Account Manager)"]
        WhStaff["Warehouse Operator\n(Inventory Controller)"]
        Acct["AR Accountant\n(Billing Specialist)"]
        Supplier["Paper Supplier\n(Double A / Ben Cat)"]
    end

    subgraph USE_CASES["Validated Odoo Use Cases (Week 12)"]
        UC01(["UC-01: Create & Confirm B2B Sales Order\nwith Contract Pricelist"])
        UC02(["UC-02: Check Product Availability (ATP) &\nFulfill Warehouse Delivery"])
        UC03(["UC-03: Execute Automated 3-Way Matching &\nIssue VAT e-Invoice"])
        UC04(["UC-04: Automated Reordering Rule &\nProcurement Purchase Order"])
    end

    SalesStaff --> UC01
    WhStaff --> UC02
    Acct --> UC03
    WhStaff -.->|Stock Drop < Min 100| UC04
    UC04 --> Supplier

    style UC01 fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px;
    style UC02 fill:#dcfce7,stroke:#15803d,stroke-width:2px;
    style UC03 fill:#fef3c7,stroke:#b45309,stroke-width:2px;
    style UC04 fill:#f3e8ff,stroke:#7e22ce,stroke-width:2px;
```

---

### Detailed Specification of Selected Use Cases:

#### 1.1. Use Case 1 (`UC-01`): Create and Confirm B2B Sales Order with Contract Pricing
* **Business Goal:** Eliminate the 5–8% contract price discrepancy rate caused by manual Excel price entry, safeguarding enterprise operating margin and preventing ~50 million VND monthly in billing dispute adjustments.
* **Primary Actor:** Sales Staff / Corporate Account Executive.
* **Related Business Process:** `BP1: B2B Order Fulfillment` (Quotation & Sales Order Phase).
* **Relevant TO-BE Activities:**
  1. Receive purchasing requirements from corporate clients via email/portal.
  2. Create a B2B quotation in Odoo, selecting the customer's verified master account.
  3. System automatically attaches the agreed framework contract pricelist (`CTR-2026-001`), locks the unit price against manual overrides, and performs an automated credit check.
  4. Confirm the quotation into a legally binding Sales Order (`S00001`).
* **Expected Business Outcome:** 100% pricing accuracy matching corporate contract terms, with zero manual pricing adjustments required post-confirmation.

#### 1.2. Use Case 2 (`UC-02`): Check Product Availability & Process Delivery Order
* **Business Goal:** Prevent post-confirmation stockouts (which previously occurred 3–4 times weekly under paper-based records) and reduce warehouse pick-and-pack fulfillment turnaround from 24–48 hours to under 2 hours.
* **Primary Actor:** Warehouse Staff / Inventory Controller.
* **Related Business Process:** `BP1: B2B Order Fulfillment` & `BP3: Real-Time Inventory Control`.
* **Relevant TO-BE Activities:**
  1. Perform real-time Available-to-Promise (ATP) inventory forecast check during order drafting.
  2. Receive the automatically generated Delivery Order (`WH/OUT/00002`) triggered by SO confirmation.
  3. Execute barcode-guided picking and packing at designated warehouse bin locations (`Aisle-02/Bin-04`).
  4. Validate the delivery order, updating physical stock (`On Hand`) and reservation balances instantaneously.
* **Expected Business Outcome:** Accurate stock reservations, zero overselling, and automated dispatch traceability.

#### 1.3. Use Case 3 (`UC-03`): Execute Automated 3-Way Matching & Issue Electronic VAT Invoice
* **Business Goal:** Eliminate 15–20 hours weekly of manual paper document reconciliation by Accounts Receivable, ensuring invoice accuracy against actual delivered quantities under Net 30 payment terms.
* **Primary Actor:** Accounts Receivable (AR) Accountant.
* **Related Business Process:** `BP1: B2B Order Fulfillment` (Billing & Invoicing Phase).
* **Relevant TO-BE Activities:**
  1. Receive automated notification of successful warehouse dispatch.
  2. Generate a customer VAT electronic invoice based strictly on delivered quantities (`Delivered Quantities` policy).
  3. Perform system-automated 3-way matching between Sales Order (`S00001`), Delivery Order (`WH/OUT/00002`), and Customer Invoice (`INV/2026/00001`).
  4. Post the invoice, record the accounts receivable debit (Account 131), and reconcile bank settlement.
* **Expected Business Outcome:** Instantaneous billing release, zero reconciliation discrepancies, and automated aging reports.

---

## 2. TO-BE TO ODOO WORKFLOW MAPPING

### 2.1. End-to-End TO-BE Cross-Functional Swimlane Model

```mermaid
flowchart TD
    subgraph SALES["Sales Department (Sales Staff)"]
        S1["Receive Customer Order\n(Corporate B2B)"] --> S2["Draft Quotation in Odoo\n(Select Customer Partner)"]
        S2 --> S3{"Check Credit Limit\n& Overdue Invoices"}
        S3 -- "Credit Alert > 50M" --> S3_Hold["Trigger Credit Hold Warning\n(Escalate to Manager)"]
        S3 -- "Credit OK" --> S4["Check ATP Inventory Forecast\n(Real-Time Stock Widget)"]
        S4 --> S5["Auto-apply Contract Pricelist\n(Fixed 65,000 VND / Ream)"]
        S5 --> S6["Confirm Sales Order (S00001)"]
    end

    subgraph WAREHOUSE["Warehouse Operations (Inventory Staff)"]
        W1["Auto-generate Delivery Order\n(WH/OUT/00002 - Ready)"] --> W2["Pick & Pack Stock at Kệ\n(Aisle-02/Bin-04 via Barcode)"]
        W2 --> W3["Validate Delivery Order\n(Status: Done, Stock Deducted)"]
        W3 --> W4{"Stock Level < Min\n(Safety Threshold: 100)"}
        W4 -- "Yes" --> W5["Trigger Reordering Rule\n(RR/ST-001/01)"]
    end

    subgraph PURCHASING["Procurement (Purchasing Officer)"]
        W5 --> P1["Auto-generate Purchase Order\n(P00001: 230 Reams from Ben Cat)"]
        P1 --> P2["Inbound Receipt & Vendor Bill\n(WH/IN/00001 & BILL/2026/11/0001)"]
    end

    subgraph ACCOUNTING["Finance & Accounting (AR Accountant)"]
        W3 -.->|Delivered Qty Trigger| A1["Generate Customer Invoice\n(Policy: Delivered Quantities)"]
        A1 --> A2["Automated 3-Way Match\n(SO S00001 = DO WH/OUT = INV)"]
        A2 --> A3["Post VAT Invoice (INV/2026/00001)\nStatus: Posted (Net 30)"]
        A3 --> A4["Reconcile Bank Payment\nStatus: In Payment via Vietcombank"]
    end

    S6 ==> W1
```

---

### 2.2. Detailed Activity-to-Odoo Mapping Table

| Step ID | TO-BE Business Activity | Responsible Role | Target Odoo App | Expected System Behavior | Compatibility Classification |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **ACT-01** | Create B2B quotation for corporate customer | Sales Representative | **Sales** | Form opens with pre-configured corporate billing and shipping addresses. | **Supported by Standard Odoo** |
| **ACT-02** | Enforce fixed framework contract pricing | System Engine | **Sales** | Automatically applies linked pricelist (`CTR-2026-001`), setting unit price to 65,000 VND. | **Requiring Configuration** *(Enable Advanced Price Rules)* |
| **ACT-03** | Evaluate customer credit limit & overdue status | System Engine | **Sales** | Checks outstanding balance against 50M VND limit; flags over-limit accounts with warning. | **Needing Process Adjustment** *(Standard warns; requires approval hierarchy)* |
| **ACT-04** | Verify real-time stock availability (ATP) | Sales Representative | **Sales / Inventory** | Forecasted stock widget indicates quantity available before committing to customer. | **Supported by Standard Odoo** |
| **ACT-05** | Confirm quotation into binding sales order | Sales Manager / Staff | **Sales** | Quotation transitions to Sales Order `S00001`; creates delivery order in warehouse queue. | **Supported by Standard Odoo** |
| **ACT-06** | Generate warehouse delivery order | System Engine | **Inventory** | Creates `WH/OUT/00002` tied 1-to-1 to SO `S00001` in Ready status with reserved quantities. | **Supported by Standard Odoo** |
| **ACT-07** | Perform bin picking and barcode scanning | Warehouse Operator | **Inventory / Barcode** | Displays specific location `Aisle-02/Bin-04`; verifies scanned EAN-13 barcode against demand. | **Supported by Standard Odoo** |
| **ACT-08** | Validate physical dispatch and stock deduction | Warehouse Operator | **Inventory** | Validates `WH/OUT/00002` to `Done`; instantly deducts 50 reams from physical On Hand stock. | **Supported by Standard Odoo** |
| **ACT-09** | Automated replenishment upon stock depletion | System Engine | **Purchase** | Detects warehouse balance below safety threshold (100); auto-generates PO `P00001` for 230 reams. | **Requiring Configuration** *(Configure Reordering Rule `RR/ST-001/01`)* |
| **ACT-10** | Generate 3-way matched customer VAT invoice | AR Accountant | **Invoicing** | Creates draft invoice `INV/2026/00001` pulling quantities strictly from `WH/OUT/00002`. | **Supported by Standard Odoo** *(Delivered Quantities policy)* |
| **ACT-11** | Post invoice and monitor Net 30 aging | AR Accountant | **Invoicing** | Posts invoice to General Ledger (Dr 131 / Cr 511, 3331) with payment due date calculated in 30 days. | **Supported by Standard Odoo** |
| **ACT-12** | Reconcile bank settlement against invoice | AR Accountant | **Accounting** | Matches bank bank feed from Vietcombank against invoice balance, marking invoice `In Payment`. | **Supported by Standard Odoo** |

---

## 3. ODOO WORKFLOW DEMONSTRATION & EVIDENCE

Group 6 executed a complete end-to-end transaction cycle on our live dedicated cloud instance ([https://edu-officeprodistribution.odoo.com/odoo](https://edu-officeprodistribution.odoo.com/odoo)). Below is the audit trail of live transactions:

### 3.1. Master Transaction Audit Trail Table:

| Ref Number | Transaction Type | Primary Partner | System Timestamp | Financial / Volume Data | System Status | Verification Outcome |
| :---: | :--- | :--- | :---: | :--- | :---: | :--- |
| **`S00001`** | Sales Order (B2B) | Tap doan ABC | Nov 16, 1:42 PM | 50 Reams ST-001 (3,575,000 VND) | **Sales Order** | Contract price 65,000 VND applied automatically. |
| **`WH/OUT/00002`** | Delivery Order | Tap doan ABC | Nov 16, 1:44 PM | 50 Reams from `Aisle-02/Bin-04` | **Done** | Stock deducted; pick-pack verified. |
| **`INV/2026/00001`**| Customer Invoice | Tap doan ABC | Nov 16, 1:47 PM | 3,575,000 VND (VAT 10% included) | **In Payment** | Matched 3 ways; reconciled via Vietcombank. |
| **`P00001`** | Purchase Order | NCC Giay Ben Cat | Nov 16, 2:10 PM | 230 Reams ST-001 (13,156,000 VND) | **Purchase Order**| Auto-triggered by Reordering Rule `RR/ST-001/01`. |
| **`S00003`** | Quotation (Credit Hold)| Cty Hoang Gia | Nov 22, 3:43 PM | 8,250,000 VND (Debt > 50M VND) | **Quotation (Hold)**| Credit Limit Warning triggered (Proof for GAP-03). |

---

### 3.2. Visual Transaction Evidence Captured from Live System:

#### Figure 3.1: Enterprise Main Application Hub (25 Modules Configured)
![Odoo Dashboard Overview](image/Week12/odoo_dashboard_overview.png)
*Figure 3.1: Live home dashboard for OfficePro Distribution Co., Ltd. running full ERP suite including Sales, Purchase, Inventory, Accounting, Manufacturing, and Barcode.*

#### Figure 3.2: B2B Sales Order `S00001` Demonstrating Contract Pricelist Application
![Sales Order S00001](image/Week12/odoo_sales_order_s00001.png)
*Figure 3.2: Confirmed Sales Order S00001 for Tap doan ABC — Odoo automatically applied framework contract rate of 65,000 VND/ream (10% discount off retail) with direct links to Delivery and Invoices.*

#### Figure 3.3: Completed Delivery Order `WH/OUT/00002` from Central Warehouse
![Delivery Order WH/OUT/00002](image/Week12/odoo_delivery_whout00002.png)
*Figure 3.3: Delivery Order WH/OUT/00002 in Done status — 50 reams dispatched from location WH/Stock (Aisle-02/Bin-04), instantaneously updating real-time stock balances.*

#### Figure 3.4: 3-Way Matched Electronic VAT Invoice `INV/2026/00001`
![Customer Invoice INV/2026/00001](image/Week12/odoo_invoice_inv00001.png)
*Figure 3.4: Customer Invoice INV/2026/00001 in "In Payment" status — Generated from delivered quantities, recorded under Account 5110, and reconciled with Vietcombank payment feed.*

#### Figure 3.5: Automated Procurement Purchase Order `P00001`
![Purchase Order P00001](image/Week12/odoo_purchase_order_p00001.png)
*Figure 3.5: Purchase Order P00001 for 230 reams from Ben Cat Paper Supplier (13,156,000 VND) auto-generated when stock dropped below the safety minimum of 100 units.*

#### Figure 3.6: Real-Time Inventory Master Data & Physical On-Hand Balances
![Inventory Products Catalog](image/Week12/odoo_products_inventory.png)
*Figure 3.6: Products catalog in Inventory module verifying actual on-hand stock for primary SKUs: ST-001 (278 reams), ST-002 (149 reams), ST-003 (189 boxes), and CB-001 (110 sets).*

#### Figure 3.7: Empirical Gap Evidence — Credit Limit Alert on Quotation `S00003`
![Quotation Credit Hold S00003](image/Week12/odoo_quotation_credit_hold_s00003.png)
*Figure 3.7: Quotation S00003 for Hoang Gia Paper displaying amber Credit Limit Warning banner due to outstanding debt exceeding 50M VND (Direct empirical evidence for GAP-03).*

---

## 4. ERP GAP ANALYSIS TABLE (PER SLIDE 23 STANDARD TEMPLATE)

Following the official format required in **Slide 23 of the Week 12 lecture**, Group 6 identified, analyzed, and categorized the operational gaps between our TO-BE model and standard Odoo functionality:

| ID | Related Use Case / FR | TO-BE Activity | Actual Odoo Behavior | Gap Description | Gap Category (6 Types) | Evidence | Recommended Solution |
| :---: | :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| **GAP-01** | `UC-01` / `FR-01` | Enforce contract pricing per client framework agreement (`CTR-2026-001`). | Odoo default maintains a single retail sales price for all customers. | Requires automated price rule assignment per customer profile without allowing sales reps to edit prices. | **Configuration Gap** | Order `S00001` using `B2B Pricelist Net 30`. | **Configure Odoo:** Enable native `Pricelists (Advanced price rules)` and restrict sales user field write permissions. |
| **GAP-02** | `UC-01` / `FR-02` | Sales reps must inspect real-time available stock (ATP) before sending quotes. | Reps can draft quotations without checking inventory; availability forecast requires clicking a widget. | Process requires mandatory ATP inspection, whereas Odoo makes widget viewing optional during drafting. | **Process / Usability Gap** | Stock forecast popup `0 Available` on `S00001`. | **Process Reengineering (BPR):** Update Sales Standard Operating Procedure (SOP) mandating ATP widget check prior to quotation submission. |
| **GAP-03** | `UC-01` / `FR-05` | Strictly block order confirmation when customer debt exceeds 50M VND or is 30+ days overdue. | Odoo Standard displays a soft amber warning ribbon; the "Confirm" button remains active for sales users. | TO-BE design demands a hard system lock; standard Odoo provides an informational warning only. | **Process & Role/Permission Gap** | Warning ribbon on quotation `S00003`. | **Process Adjustment & Role Permissions:** Establish a two-tier confirmation rule: general sales reps cannot confirm flagged orders; only the Sales Director can approve. |
| **GAP-04** | `UC-03` / `FR-04` | Invoices must strictly generate from delivered quantities (3-Way Matching). | If incorrectly configured, Odoo defaults to invoicing ordered quantities (`Ordered Quantities`). | Risk of premature invoicing prior to physical goods dispatch, creating tax and customer disputes. | **Configuration Gap** | Invoice `INV/2026/00001` generated from `WH/OUT/00002`. | **Configure Odoo:** Set company-wide default invoicing policy to `Invoicing Policy = Delivered Quantities`. |
| **GAP-05** | `UC-03` / `NFR-03` | Issue tax-compliant electronic invoices under Decree 123/2020/ND-CP & Circular 78/2021/TT-BTC. | Odoo Enterprise standard generates PDF invoices without a direct digital signature link to General Dept of Taxation. | System lacks native integration with authorized Vietnamese e-invoicing service providers (VNPT, Viettel, M-Invoice). | **Integration Gap** | Invoice `INV/2026/00001` currently exists as an internal accounting record only. | **System Integration:** Implement an API connector module integrating Odoo with an accredited Vietnamese e-invoice provider (e.g., VNPT-Invoice API). |

---

## 5. SOLUTION RECOMMENDATIONS & JUSTIFICATIONS

In accordance with the decision hierarchy taught in Slide 12 and Slide 13:
> **ERP Gap Resolution Order of Precedence:**  
> `(1) Standard Functionality` ➔ `(2) System Configuration` ➔ `(3) Process Reengineering (BPR)` ➔ `(4) Justified Customization / Integration`.

```mermaid
flowchart TD
    GAP["Identified ERP Gap"] --> Q1{"Supported by Standard Odoo?"}
    Q1 -- "Yes" --> S1["1. Use Standard Odoo Functionality"]
    Q1 -- "No" --> Q2{"Resolvable via Configuration?"}
    Q2 -- "Yes" --> S2["2. Configure Settings & Price Rules\n(GAP-01: Pricelist, GAP-04: Delivered Qty)"]
    Q2 -- "No" --> Q3{"Can Business Process Adapt\nWithout Damaging Needs?"}
    Q3 -- "Yes" --> S3["3. Business Process Reengineering & Roles\n(GAP-02: ATP SOP, GAP-03: Two-Tier Approval)"]
    Q3 -- "No" --> Q4{"External Regulatory / System Need?"}
    Q4 -- "Yes" --> S4["4. API System Integration\n(GAP-05: VNPT e-Invoice Connector)"]
    Q4 -- "No" --> S5["5. Custom Code / Module Development\n(Last Resort Only)"]

    style S2 fill:#dcfce7,stroke:#15803d,stroke-width:2px;
    style S3 fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px;
    style S4 fill:#fef3c7,stroke:#b45309,stroke-width:2px;
    style S5 fill:#fee2e2,stroke:#ef4444,stroke-width:2px;
```

### 5.1. Justification for Configuration Solutions (GAP-01 & GAP-04)
* **Rationale:** Both contract pricing and delivered-quantity invoicing are mature, native capabilities within Odoo's core engine.
* **Benefits:** Zero implementation cost, immediate deployment (under 1 hour), and complete stability across future Odoo SaaS upgrades.

### 5.2. Justification for Process Reengineering & Role Governance (GAP-02 & GAP-03)
* **Why Customization Was Rejected for Credit Holds:** Hardcoding a disabled button in Python creates operational rigidity. In commercial B2B wholesale, executive management frequently needs the discretion to override credit holds for high-value strategic clients under special guarantees.
* **Optimal Approach:** Establishing a two-tier organizational authority (Sales Rep drafts ➔ Sales Director approves) achieves 100% financial risk control without altering a single line of ERP code.

### 5.3. Justification for API Integration Solution (GAP-05)
* **Rationale:** Legal compliance with Vietnamese Tax Law (Decree 123) is non-negotiable. Because Odoo is a global platform, maintaining an official API bridge to a licensed tax transmission service (such as VNPT or Viettel) is the industry standard practice, avoiding the impossible task of re-building a domestic tax authority gateway inside ERP core.

---

## 6. GROUP REFLECTION & KEY LESSONS LEARNED

Executing the Week 12 TO-BE validation and ERP gap analysis provided Group 6 with **three transformative takeaways**:

1. **Distinguishing "System Limitations" from "Process Inefficiencies":**  
   Initially, when standard Odoo did not hard-lock over-limit orders, we presumed the software was deficient. Thorough analysis revealed that Odoo's soft alert reflects a deliberate commercial Best Practice balancing risk with managerial flexibility. A skilled Business Analyst must critique business processes before blaming software.
2. **The "Customization Trap" in Enterprise Systems:**  
   Custom code seems appealing initially but introduces high technical debt, upgrade incompatibilities, and elevated maintenance costs. Solving gaps through configuration and process alignment preserves system maintainability and delivers superior ROI.
3. **The Indispensability of Empirical Evidence:**  
   A gap analysis grounded in live transaction records (`S00001`, `WH/OUT/00002`, `INV/2026/00001`, `P00001`, `S00003`) carries undeniable credibility. By validating our models against a working prototype, our team developed actionable confidence for our final capstone defense.

---
*Report compiled, validated, and co-authored by Group 6:*  
* **Vo Duy Binh (Student ID: 22301500)** — Sections 1, 2, 4 (Sales & Invoicing Domains, Mermaid Architecture).  
* **Pham Nguyen Gia Thuan (Student ID: 22204631)** — Sections 2, 3, 4 (Inventory & Procurement Domains, Transaction Audit Evidence).

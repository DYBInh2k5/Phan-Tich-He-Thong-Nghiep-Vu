# FACULTY OF TECHNOLOGY — HOA SEN UNIVERSITY
## COURSE: BUSINESS SYSTEMS ANALYSIS (BSA) — ACADEMIC YEAR 2026–2027, SEMESTER 1
### WEEK 12: INDIVIDUAL ASSIGNMENT REPORT & EXIT TICKET
**Topic:** TO-BE Validation & ERP Gap Analysis

---

# INDIVIDUAL PRACTICE REPORT & EXIT TICKET (WEEK 12)

* **Student Full Name:** **Vo Duy Binh**
* **Student ID (MSSV):** **22301500**
* **Class:** BA2631 — Semester 1 (2026–2027)
* **Course Instructor:** MSc. Nguyen Thi Thanh Thanh
* **Assigned Team:** Group 6 (Scenario B: B2B Wholesale & Distribution — Office Supplies & Stationery)
* **Simulated Enterprise:** OfficePro Distribution Co., Ltd.
* **Role in Project:** **Team Leader / Lead Business Analyst & Solutions Architect**
* **Odoo User Account:** `Vo Duy Binh` (Email: `binh.vd22301500@sinhvien.hoasen.edu.vn` — Role: Administrator / System Admin / Lead BA — Badge ID: `041223015001`)
* **ERP Validation Environment:** Odoo Enterprise Cloud SaaS v18.0 ([https://edu-officeprodistribution.odoo.com/odoo](https://edu-officeprodistribution.odoo.com/odoo))
* **Submission Date:** November 30, 2026

---

## 📌 SECTION 1: INDIVIDUAL EXIT TICKET (PER SLIDE 20 GUIDELINES)

### Exit Ticket Question:
> *"What is one difference between your TO-BE process and the Odoo workflow? Explain why this difference does or does not require customization."*

---

### Detailed Answer & Critical Analysis by Vo Duy Binh:

#### 1. The Identified Difference Between Designed TO-BE Process and Odoo Workflow:
* **Designed TO-BE Process Requirement:**
  In the B2B Order Fulfillment process (`BP1: B2B Order Fulfillment`), the enterprise established Core Business Rule **`BR-R03 (Strict Credit Limit Enforcement)`**:
  When a sales representative drafts a sales order for a corporate account, if the customer's total outstanding balance plus the new order amount exceeds their granted credit ceiling (e.g., **50,000,000 VND**) or if the customer has unpaid invoices overdue by more than 30 days, the system **must strictly enforce a Hard Blocking / Credit Hold state**. The standard sales representative must be physically barred from clicking the **"Confirm"** button to eliminate unauthorized shipment releases to high-risk debtors.
* **Actual Standard Odoo Workflow Behavior:**
  In the standard Odoo Enterprise Sales application with the default `Sales Credit Limit` feature enabled, when a quotation is generated for an over-limit customer (such as `Cong ty TNHH Giay & Bao Bi Hoang Gia` under Quotation `S00003`), Odoo displays an amber/red informational ribbon banner (**Soft Warning**). However, the **"Confirm"** button remains active and clickable for general sales users, allowing the order to transition into a confirmed Sales Order unless restricted by specialized permission groups.

```mermaid
flowchart TD
    subgraph TO_BE["Designed TO-BE Process (Strict Rule)"]
        A1["Create B2B Quotation"] --> B1{"Credit Limit > 50M VND\nOR Overdue > 30 Days?"}
        B1 -- "Yes" --> C1["SYSTEM HARD BLOCK\n(Confirm Button Disabled)"]
        C1 --> D1["Escalate to Finance Director for Review"]
        B1 -- "No" --> E1["Standard Order Confirmation"]
    end

    subgraph ODOO_STD["Standard Odoo Out-of-the-Box Behavior"]
        A2["Create Quotation S00003"] --> B2["Odoo Triggers Warning Ribbon\n(Soft Alert Banner)"]
        B2 --> C2{"Is Confirm Button Clickable?"}
        C2 -- "Yes (Standard User)" --> D2["Order Confirmed into Sales Order\n(Risk of Bad Debt Leakage)"]
    end

    style C1 fill:#fee2e2,stroke:#ef4444,stroke-width:2px;
    style B2 fill:#fef3c7,stroke:#f59e0b,stroke-width:2px;
```

#### 2. Evaluation: Why This Difference Does NOT Require Software Customization:
Following the guiding principle of Week 12: *"A difference between the design and the system does not automatically mean the software must be customized"*, this gap **does NOT require custom Python code development (Customization)** due to the following business and architectural reasons:

1. **Resolution via Process Reengineering & Role-Based Permissions (BPR & Role/Permission Gap):**
   * Instead of spending developer resources modifying the underlying core codebase (which increases maintenance overhead and breaks future Odoo SaaS version upgrades), the organization adjusts the administrative workflow:
   * **Two-Tier Approval Hierarchy:** Standard sales representatives (`Sales / User: Own Documents Only`) are only granted permission to create Quotations (`Draft`). If a quotation triggers the Credit Limit Warning, only users in the **Sales Manager** or **Finance Director / Billing Officer** role possess the security credentials to confirm the order.
   * This aligns with the Business Process Reengineering principle: adapting the human approval procedure to standard ERP governance while fully satisfying the business risk objective.

2. **Zero-Code Automated Actions (Configuration over Code):**
   * Using native Odoo Studio / Automated Actions, an administrator can configure a trigger: *"When `credit_limit_exceeded = True`, assign the state to `Waiting for Manager Approval` and notify the Financial Controller"*.
   * Hence, expensive custom code is unjustified, honoring the principle: *"Customization comes last, not first"*.

---

## 📌 SECTION 2: INDIVIDUAL WORKFLOW DEMONSTRATION & EVIDENCE

During the Week 12 validation workshop, student Vo Duy Binh directly executed, verified, and audited the core Order-to-Cash B2B workflow on the team's live cloud database:

### 1. Summary of Individual Transactions Executed on Odoo:

| Record Reference | Odoo Module | Business Interaction Validated | System Status | Alignment with TO-BE Requirement |
| :---: | :---: | :--- | :---: | :---: |
| **`S00001`** | Sales | Generated B2B Quotation for *Tap doan ABC* for 50 reams `ST-001`. The system automatically matched contract price rule `CTR-2026-001` (65,000 VND instead of 75,000 VND). | **Sales Order** (Confirmed) | **100% Match** with Business Rule `BR-R01` (Automated Contract Pricing). |
| **`INV/2026/00001`** | Invoicing | Generated customer VAT e-Invoice linked 1-to-1 with SO `S00001` and picking slip `WH/OUT/00002`. Completed 3-way matching and bank reconciliation via Vietcombank. | **In Payment** (Reconciled) | **100% Match** with Rule `BR-R04` (Automated 3-Way Matching). |
| **`S00003`** | Sales | Created quotation for *Cong ty TNHH Giay & Bao Bi Hoang Gia* exceeding credit limit of 50M VND. Observed system credit warning ribbon. | **Quotation** (Credit Alert) | **Empirical Proof for Gap Analysis** (Identified Soft vs Hard Hold gap). |

---

### 2. Individual Workflow Interaction Sequence:

```mermaid
sequenceDiagram
    autonumber
    actor Binh as Vo Duy Binh (Lead BA)
    participant Sales as Odoo Sales Module
    participant Price as Contract Pricelist Engine
    participant Wh as Warehouse (WH/OUT/00002)
    participant Inv as Odoo Invoicing (INV/2026/00001)

    Binh->>Sales: Create Quotation S00001 for Tap doan ABC (50 Reams ST-001)
    Sales->>Price: Fetch contract price rule (CTR-2026-001)
    Price-->>Sales: Apply fixed price 65,000 VND & VAT 10%
    Binh->>Sales: Confirm Order -> Status: Sales Order
    Sales->>Wh: Auto-generate Delivery Order WH/OUT/00002
    Wh-->>Sales: Validate delivery (Pick & Pack Done: 50 reams)
    Sales->>Inv: Generate invoice from delivered quantities
    Inv-->>Binh: Invoice INV/2026/00001 posted & reconciled (In Payment via VCB)
```

---

### 3. Visual Photographic Evidence Captured from Live Odoo Instance:

#### Evidence 1: Home Dashboard & Enterprise Application Ecosystem
![Odoo Dashboard Overview](image/Week12/odoo_dashboard_overview.png)
*Figure 12.1: Main ERP operations dashboard for OfficePro Distribution Co., Ltd. running 25 integrated enterprise applications.*

#### Evidence 2: B2B Sales Order `S00001` with Automated Contract Price Application
![Sales Order S00001](image/Week12/odoo_sales_order_s00001.png)
*Figure 12.2: Sales Order S00001 created by Vo Duy Binh — Demonstrating automated contract pricing of 65,000 VND/ream, VAT 10%, and active smart buttons to Delivery and Invoices.*

#### Evidence 3: Customer VAT Invoice `INV/2026/00001` with 3-Way Matching & Bank Reconciliation
![Customer Invoice INV/2026/00001](image/Week12/odoo_invoice_inv00001.png)
*Figure 12.3: Posted electronic invoice INV/2026/00001 tied directly to SO S00001 and Delivery WH/OUT/00002, verified in "In Payment" status via Vietcombank.*

#### Evidence 4: Empirical Proof for Exit Ticket — Credit Limit Warning on Quotation `S00003`
![Quotation Credit Hold S00003](image/Week12/odoo_quotation_credit_hold_s00003.png)
*Figure 12.4: Quotation S00003 for Hoang Gia Paper Co. flagged with an amber Credit Limit Warning ribbon due to debt exceeding 50M VND — Real-world evidence for the Gap Analysis.*

---

## 📌 SECTION 3: INDIVIDUAL REFLECTION & LESSONS LEARNED

1. **Shift from "Feature-Driven" to "Value-Driven" Business Analysis:**  
   As an aspiring Business Analyst, this validation session taught me that evaluating an ERP system is not about checking off feature lists. It is about assessing how seamlessly the ERP enables end-to-end business outcomes. When software behavior diverges from initial process sketches, a BA must first ask whether the process should adapt to proven industry Best Practices before jumping to customization.
2. **Mastery of the Six ERP Gap Categories:**  
   Understanding the distinctions between Configuration, Process, Functional, Data, Role/Permission, and Integration gaps prevents costly organizational mistakes. Over 80% of perceived system flaws can be solved through configuration or workflow reengineering, preserving the integrity of standard enterprise software.

---
*Report compiled and submitted for BSA Week 12 by student Vo Duy Binh (Student ID: 22301500).*

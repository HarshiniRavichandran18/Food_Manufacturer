# Technical Design Note: Order-to-Audit ERP Architecture
### Centre for Digital Infrastructure, NIT Tiruchirappalli — Evaluation Submission

---

## 1. Data Model & Entity Relationship Architecture

The core of the system is a normalized, relational schema where every inventory movement is recorded as an immutable transaction in the double-entry `stock_ledger`. No stock balances are ever manually overwritten.

```mermaid
erDiagram
    USERS ||--o{ ORDERS : "places (salesman)"
    CUSTOMERS ||--o{ ORDERS : "orders for"
    CUSTOMERS ||--o{ INVOICES : "billed to"
    CUSTOMERS ||--o{ PAYMENTS : "pays"
    ORDERS ||--|{ ORDER_ITEMS : "contains"
    ORDERS ||--o| INVOICES : "generates"
    INVOICES ||--|{ INVOICE_ITEMS : "contains"
    INVOICES ||--o{ PAYMENTS : "settles"
    
    SUPPLIERS ||--o{ PURCHASES : "supplies"
    PURCHASES ||--|{ PURCHASE_ITEMS : "contains"
    
    ITEMS ||--o{ BOM_HEADERS : "finished product"
    ITEMS ||--o{ BOM_ITEMS : "recipe component"
    BOM_HEADERS ||--|{ BOM_ITEMS : "defines standard"
    BOM_HEADERS ||--o{ PRODUCTION_RUNS : "executes"
    PRODUCTION_RUNS ||--|{ PRODUCTION_RUN_ITEMS : "actual issues"
    
    ITEMS ||--o{ STOCK_LEDGER : "tracks inventory"
    PURCHASES ||--o{ STOCK_LEDGER : "qty_in (PURCHASE)"
    PRODUCTION_RUNS ||--o{ STOCK_LEDGER : "qty_out (PRODUCTION_ISSUE)"
    PRODUCTION_RUNS ||--o{ STOCK_LEDGER : "qty_in (PRODUCTION_YIELD)"
    INVOICES ||--o{ STOCK_LEDGER : "qty_out (DISPATCH_SALE)"
```

### Key Schema Design Decisions
1. **Integer-Paisa Monetary Fields:** Every currency column (`unit_price_paisa`, `taxable_amount_paisa`, `cgst_paisa`, `sgst_paisa`, `igst_paisa`, `grand_total_paisa`) is stored as an integer number of paise (`₹1.00 = 100 paise`). This completely avoids binary floating-point rounding drift.
2. **Audit Trail & Immutability:** Posted invoices and saved production runs are never deleted. Dispatches write irreversible ledger movements. Edits or rejections log to `audit_logs` with timestamps and user roles.

---

## 2. Stock Computation & BOM Consumption Mechanics

### 2.1 Double-Entry Inventory Ledger Formula
For every stock item (Raw Material, Packaging, Finished Good), the closing balance at any timestamp $T$ is computed dynamically from the ledger:

$$\text{Closing Balance}_T = \sum_{t \le T} \text{qty\_in}_t - \sum_{t \le T} \text{qty\_out}_t$$

Every ledger entry has a mandatory `transaction_type` and links to an external source document:
- `PURCHASE`: Raw materials received from supplier $\rightarrow \text{qty\_in} > 0$
- `PRODUCTION_ISSUE`: Raw and packaging materials issued to the factory floor $\rightarrow \text{qty\_out} > 0$
- `PRODUCTION_YIELD`: Finished goods produced and verified $\rightarrow \text{qty\_in} > 0$
- `WASTAGE`: Damaged packaging (e.g. 6 punctured pouches) scrapped $\rightarrow \text{qty\_out} > 0$
- `DISPATCH_SALE`: Goods packed and dispatched to retailer/distributor $\rightarrow \text{qty\_out} > 0$

### 2.2 BOM Expansion & Variance Analysis
For a production run of product $P$ with batch multiplier $B$:

$$\text{Planned Qty}_i = \text{Standard BOM Qty}_i \times B$$

$$\text{Expected Output} = \text{Standard Yield} \times B$$

When the supervisor logs actual floor consumption $\text{Actual Qty}_i$ and actual good output $\text{Actual Output}$:

$$\text{Consumption Variance \%}_i = \left( \frac{\text{Actual Qty}_i - \text{Planned Qty}_i}{\text{Planned Qty}_i} \right) \times 100$$

$$\text{Yield Variance \%} = \left( \frac{\text{Actual Output} - \text{Expected Output}}{\text{Expected Output}} \right) \times 100$$

- **Variance Alert Engine:** If $|\text{Variance \%}| > 3.0\%$, the run item is marked `is_flagged = 1`. In the benchmark scenario:
  - Cooking oil: $10.5\text{ L actual vs } 10.0\text{ L standard} \rightarrow \mathbf{+5.0\%}$ (Flagged).
  - Yield: $188\text{ packets actual vs } 200\text{ packets expected} \rightarrow \mathbf{-6.0\%}$ (Flagged).

---

## 3. Costing & Valuation Methodology

### 3.1 Material Valuation: Weighted Average Cost (WAC)
The unit cost of raw materials updates upon every purchase receipt:

$$\text{WAC} = \frac{\sum (\text{Qty Received} \times \text{Purchase Rate})}{\sum \text{Qty Received}}$$

**Benchmark Step 1 & 2 Execution:**
- Opening Flour: $100\text{ kg} \times ₹42.00 = ₹4,200.00$
- New Purchase: $60\text{ kg} \times ₹45.00 = ₹2,700.00$
- Total Stock = $160\text{ kg}$; Total Value = $₹6,900.00$
- **Weighted Average Rate** = $\frac{₹6,900.00}{160\text{ kg}} = \mathbf{₹43.125\text{ / kg}}$

*(Alternative FIFO Valuation: The 40 kg issued is drawn entirely from the opening 100 kg lot at ₹42.00/kg).*

### 3.2 Direct Materials Cost per Batch
Using the Weighted Average rates:
- **Flour:** $40\text{ kg} \times ₹43.125 = ₹1,725.00$ *(or ₹1,680.00 under FIFO)*
- **Cooking Oil:** $10.5\text{ L} \times ₹140.00 = ₹1,470.00$
- **Spice Mix:** $1.2\text{ kg} \times ₹200.00 = ₹240.00$
- **Pouches:** $(188\text{ good} + 6\text{ scrap}) \times ₹2.50 = 194 \times ₹2.50 = ₹485.00$
- **Cartons:** $9\text{ cartons used} \times ₹15.00 = ₹135.00$
- **Total Direct Materials Cost** = $₹1,725.00 + ₹1,470.00 + ₹240.00 + ₹485.00 + ₹135.00 = \mathbf{₹4,055.00}$ *(₹4,010.00 under FIFO)*

### 3.3 Overhead Allocation Rule
Direct production labour and energy costs are assigned specifically to the production batch and absorbed over the actual good output packets:
- **Direct Labour:** $₹1,200.00$
- **Gas & Power:** $₹600.00$
- **Total Direct Overheads** = $₹1,800.00$

$$\text{Total Production Run Cost} = \text{Total Materials Cost} + \text{Total Overheads} = ₹4,055.00 + ₹1,800.00 = \mathbf{₹5,855.00}$$

### 3.4 Unit Cost & Margin per Packet
Good packets produced = $188\text{ packets}$.

$$\text{Cost per Packet} = \frac{₹5,855.00}{188} = \mathbf{₹31.14\text{ per packet}}$$

*(Under FIFO: $\frac{₹4,010.00 + ₹1,800.00}{188} = \mathbf{₹30.90\text{ per packet}}$)*

- **Selling Price:** $₹50.00\text{ per packet}$ (pre-tax)
- **Gross Margin per Packet:** $₹50.00 - ₹31.14 = \mathbf{₹18.86\text{ per packet}}$
- **Gross Profit Margin \%:** $\left(\frac{₹18.86}{₹50.00}\right) \times 100 = \mathbf{37.72\%}$

---

## 4. Sales-to-Tax-Invoice & Statutory Compliance

1. **Place of Supply Logic:**
   - **Intra-State (Tamil Nadu, Code 33):** Retailer A is in TN $\rightarrow$ Split tax evenly:
     $$\text{CGST} = \text{Taxable} \times 2.5\% = ₹187.50, \quad \text{SGST} = \text{Taxable} \times 2.5\% = ₹187.50$$
     $$\text{Total Invoice Amount} = ₹7,500.00 + ₹187.50 + ₹187.50 = \mathbf{₹7,875.00}$$
   - **Inter-State (Karnataka, Code 29):** Distributor B is in KA $\rightarrow$ Unified tax:
     $$\text{IGST} = \text{Taxable} \times 5.0\% = ₹300.00, \quad \text{Total} = \mathbf{₹6,300.00}$$
2. **Sequential Invoicing:** Formats invoice IDs by Indian Financial Year (`INV/2024-25/0001`), resetting annually on April 1.
3. **Auditor Interoperability:** Generates GSTR-1 Table 12 HSN summaries, accounts receivable aging matrices (0–30, 31–60, 61–90, 90+ days), and standard Tally XML Sales Vouchers.

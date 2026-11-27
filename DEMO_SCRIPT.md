# Demo Video Walkthrough Script (Section 5 Benchmark)
### Order-to-Audit System — Centre for Digital Infrastructure, NIT Tiruchirappalli

This script guides an evaluator or applicant through recording or reviewing the **Section 5 Benchmark Scenario** within the 8-minute demo video limit.

---

### Pre-Demo Checklist (0:00 – 0:30)
1. Terminal: Run `npm run benchmark` to verify that all 11 checks are green.
2. Web Browser: Open `http://localhost:3000`.
3. In the UI top bar, click the **"Benchmark Runner"** button and click **"Reset to Opening Stock"** so all opening balances match Section 5 exactly:
   - Flour: 100 kg, Oil: 30 L, Spice Mix: 5 kg, Pouches: 500 pcs, Cartons: 30 pcs, Finished Murukku: 50 packets.

---

### Minute-by-Minute Walkthrough

#### Part 1: Factory Admin — Purchase Raw Material (0:30 – 1:30)
- **Role:** Select **"Factory Admin"** in top bar.
- **Tab:** Click **"Purchases (RM)"**.
- **Action:**
  - Supplier: Select *Sri Murugan Agro Mills* (Tamil Nadu).
  - Item: *Flour (Raw Rice / Urad Flour)*.
  - Quantity: `60` kg.
  - Rate: `₹45.00` / kg.
  - Bill No: `PUR-2024-001`.
  - *(Or click the preset button "Step 1: 60 kg flour @ ₹45/kg")*.
  - Click **"Record Purchase & Add to Stock"**.
- **Highlight on Screen:**
  - Flour stock instantly moves from 100 kg to **160 kg** (100 + 60).
  - Weighted average rate updates to **₹43.125 / kg**.

#### Part 2: Production Floor — Batch Run & Variance Analysis (1:30 – 3:30)
- **Role:** Switch to **"Production Floor"**.
- **Tab:** **"BOM Recipe Master"** (briefly show the standard Murukku 200g recipe: 40kg flour, 10L oil, 1.2kg spice, 200 pouches, 10 cartons per 200 packets yield).
- **Tab:** Click **"Log Production Run"**.
- **Action (Benchmark Step 2 & 3):**
  - Actual Raw Material Issues:
    - Flour: `40.0` kg (0% variance).
    - Cooking Oil: `10.5` L (**+0.5 L / +5.0% variance**).
    - Spice Mix: `1.2` kg (0% variance).
  - Output Yield & Scrap:
    - Actual Good Packets: `188` packets (**−12 packets / −6.0% yield variance**).
    - Damaged Pouches: `6` pcs scrapped.
    - Cartons Used: `9` pcs.
  - Direct Overheads:
    - Labour: `₹1,200`.
    - Power & Gas: `₹600`.
- **Highlight on Screen:**
  - Point to the **red warning alert**: Oil consumption variance (+5.0%) exceeds 3% tolerance.
  - Point to the **red warning alert**: Yield shortfall (−6.0%) exceeds 3% tolerance.
  - Click **"Save Production Run"**.
- **Result Verification:**
  - Stock updates atomically:
    - Flour: **120 kg** (160 − 40).
    - Oil: **19.5 L** (30 − 10.5).
    - Pouches: **306 pcs** (500 − 188 − 6).
    - Cartons: **21 pcs** (30 − 9).
    - Finished Murukku Stock: **238 packets** (50 opening + 188 produced).
  - Costing Breakdown: Total Run Cost = **₹5,855.00**; Cost per packet = **₹31.14 / pkt**; Margin = **₹18.86 (37.72%)**.

#### Part 3: Field Salesman A — Mobile Order Entry (3:30 – 4:30)
- **Role:** Switch to **"Salesman"** (show mobile-sized terminal layout).
- **Demonstrate Offline Capability (Stretch Goal):**
  - Toggle the top bar to **"Offline Mode (Weak Network)"**.
  - Customer: Select *Retailer A (Tamil Nadu)*.
  - Product: Add *150 packets* of Murukku 200 g.
  - Click **"Save Offline Order"**.
  - Show the amber badge: **"Sync 1 Order"** stored locally on the phone.
  - Toggle network back to **"Online"** and click **"Sync 1 Order"**. Order flows straight to the factory desk!

#### Part 4: Factory Admin — Verification, GST Invoice & Dispatch (4:30 – 5:30)
- **Role:** Switch to **"Factory Admin"**.
- **Tab:** **"Orders Desk"**.
- **Action (Benchmark Step 4 & 5):**
  - Select Retailer A's order (150 pkts).
  - Show the **Stock Coverage Check**: Available FG = 238 pkts $\ge$ 150 pkts $\rightarrow$ **Sufficient Stock (Green Check)**.
  - Click **"Approve Order"**.
  - Click **"Raise GST Tax Invoice"**.
  - Invoice modal opens: Show **Invoice No: `INV/2024-25/0001`**, Taxable: `₹7,500.00`, CGST 2.5%: `₹187.50`, SGST 2.5%: `₹187.50`, Grand Total: **`₹7,875.00`**.
  - Click **"Record Dispatch"**.
- **Highlight on Screen:**
  - Finished goods inventory reduces immediately from 238 pkts to **88 packets** (238 − 150).

#### Part 5: Salesman B — Distributor B (Karnataka) Stock Shortage Flag (5:30 – 6:30)
- **Role:** Switch to **"Salesman"**.
- **Action (Benchmark Step 6):**
  - Customer: Select *Distributor B (Karnataka)*.
  - Product: Add *120 packets* of Murukku 200 g.
  - Submit order.
- **Admin Desk Verification:**
  - Switch to **"Factory Admin"** and click on Distributor B's order.
  - **Show the Shortage Alert:** Available FG is only **88 packets** $\rightarrow$ System clearly flags **"Shortage: 32 packets!"** in blinking red.
  - Highlight place of supply: Karnataka (State code 29) $\rightarrow$ If invoiced, attracts **IGST 5% (₹300.00)**.

#### Part 6: Collections & Payments (6:30 – 7:15)
- **Role:** **"Factory Admin"** $\rightarrow$ **"Collections Desk"**.
- **Action (Benchmark Step 7):**
  - Customer: *Retailer A*.
  - Invoice: `INV/2024-25/0001`.
  - Amount: `₹4,000.00`.
  - Mode: *UPI*.
  - Click **"Record Payment"**.
- **Highlight on Screen:**
  - Retailer A's outstanding balance immediately updates to **₹3,875.00** (₹7,875 − ₹4,000).

#### Part 7: Auditor / Accountant Monthly Reports & Exports (7:15 – 8:00)
- **Role:** Switch to **"Auditor & CA"** (Desktop Read-Only).
- **Show Reports in Order:**
  1. **Sales Register:** Invoices list with tax breakup.
  2. **GSTR-1 Tax Summary:** Intra-State taxable ₹7,500 (CGST ₹187.50 + SGST ₹187.50) + HSN Table 12 summary.
  3. **Stock Ledger:** Show complete double-entry audit trail where every movement traces to Purchase, Production Run, or Invoice.
  4. **Receivables Aging:** Retailer A outstanding ₹3,875 in 0–30 days bucket.
  5. **Exports:** Click **"Export Tally XML"** to show instant download of Tally-compatible vouchers.
- **Conclude:** Open the **"Benchmark Runner"** modal to show all 11 checks passing at 100%!

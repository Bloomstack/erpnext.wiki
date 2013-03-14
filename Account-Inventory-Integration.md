### Chart of Accounts

- Assets (Dr)
  - Current Assets
    - Accounts Receivable
      - Jane Doe
    - Stock Assets
      - Stock In Hand
      - Stock Delivered But Not Billed
    - Tax Assets
      - VAT
- Liabilities (Cr)
  - Current Liabilities
    - Accounts Payable
      - East Wind Inc.
    - Stock Liabilities
      - Stock Received But Not Billed
    - Tax Liabilities
      - Service Tax
- Income (Cr)
  - Direct Income
    - Sales Account
- Expenses (Dr)
  - Direct Expenses
    - Stock Expenses
      - Cost of Goods Sold
      - Expenses Included In Valuation
      - Stock Adjustment
      - Shipping Charges
      - Customs Duty

--
### Transaction-wise Accounting Entries
--

### Purchase Receipt
**Supplier:** East Wind Inc.

**Items:**

- Item = Home Desktop 100 ; Qty = 10 ; Rate = 50 ; Amount = 500

**Taxes:**

- Shipping Charges = 100 ; Total and Valuation
- VAT = 120 ; Total
- Customs Duty = 150 ; Valuation

**GL Entry**

<table>
  <thead><tr><th>Account</th><th>Debit</th><th>Credit</th></tr></thead>
  <tbody>
  <tr><td>Stock In Hand</td><td>500 + 100 + 150 = 750</td><td>0</td></tr>
  <tr><td>Stock Received But Not Billed</td><td>0</td><td>750</td></tr>
  </tbody>
</table>

--

### Purchase Invoice

**Supplier:** East Wind Inc.

**Items:**

- Item = Home Desktop 100 ; Qty = 10 ; Rate = 50 ; Amount = 500

**Taxes:**

- Shipping Charges = 100 ; Total and Valuation
- VAT = 120 ; Total
- Customs Duty = 150 ; Valuation

**GL Entry**

<table>
  <thead><tr><th>Account</th><th>Debit</th><th>Credit</th></tr></thead>
  <tbody>
  <tr><td>East Wind Inc.</td><td>0</td><td>500 + 100 + 120 = 720</td></tr>
  <tr><td>Stock Received But Not Billed</td><td>500 + 100 + 150 = 750</td><td>0</td></tr>
  <tr><td>Shipping Charges</td><td>100</td><td>0</td></tr>
  <tr><td>VAT</td><td>120</td><td>0</td></tr>
  <tr><td>Expenses Included In Valuation</td><td>0</td><td>100 + 150 = 250</td></tr>
  </tbody>
</table>

--

### Delivery Note
**Customer:** Jane Doe

**Items:**

- Item = Home Desktop 100 ; Qty = 5 ; Rate = 100 ; Amount = 500

**Taxes:**

- VAT = 80
- Service Tax = 50

**GL Entry**

Item Valuation Rate for this transaction = 750 / 10 = 75

<table>
  <thead><tr><th>Account</th><th>Debit</th><th>Credit</th></tr></thead>
  <tbody>
  <tr><td>Stock In Hand</td><td>0</td><td>75 * 5 = 375</td></tr>
  <tr><td>Stock Delivered But Not Billed</td><td>375</td><td>0</td></tr>
  </tbody>
</table>

--

### Sales Invoice
**Customer:** Jane Doe

**Items:**

- Item = Home Desktop 100 ; Qty = 5 ; Rate = 100 ; Amount = 500

**Taxes:**

- VAT = 80
- Service Tax = 50

**GL Entry**

Item Valuation Rate for this transaction = 750 / 10 = 75

<table>
  <thead><tr><th>Account</th><th>Debit</th><th>Credit</th></tr></thead>
  <tbody>
  <tr><td>Jane Doe</td><td>500 + 80 + 50 = 630</td><td>0</td></tr>
  <tr><td>VAT</td><td>0</td><td>80</td></tr>
  <tr><td>Service Tax</td><td>0</td><td>50</td></tr>
  <tr><td>Sales Account</td><td>0</td><td>500</td></tr>
  <tr><td>Cost Of Goods Sold</td><td>75 * 5 = 375</td><td>0</td></tr>
  <tr><td>Stock Delivered But Not Billed</td><td>0</td><td>375</td></tr>
  </tbody>
</table>

--

### Stock Entry
**Transfer Type:** Material Receipt

**Items:**

- Item = Home Desktop 200 ; Qty = 20 ; Rate = 80 ; Amount = 1600

**GL Entry**

<table>
  <thead><tr><th>Account</th><th>Debit</th><th>Credit</th></tr></thead>
  <tbody>
  <tr><td>Stock In Hand</td><td>1600</td><td>0</td></tr>
  <tr><td>Stock Adjustment</td><td>0</td><td>1600</td></tr>
  </tbody>
</table>


--

### Stock Entry
**Transfer Type:** Material Issue

**Items:**

- Item = Home Desktop 200 ; Qty = 12 ; Valuation Rate = 1600 / 20 = 80 ; Amount = 960

**GL Entry**

<table>
  <thead><tr><th>Account</th><th>Debit</th><th>Credit</th></tr></thead>
  <tbody>
  <tr><td>Stock In Hand</td><td>0</td><td>960</td></tr>
  <tr><td>Stock Adjustment</td><td>960</td><td>0</td></tr>
  </tbody>
</table>

--

### Stock Entry
**Transfer Type:** Sales Return (Sales Invoice not booked)

**Customer:** Jane Doe

**Items:**

- Item = Home Desktop 100 ; Qty = 2 ; Rate = 75 ; Amount = 150

**GL Entry**

<table>
  <thead><tr><th>Account</th><th>Debit</th><th>Credit</th></tr></thead>
  <tbody>
  <tr><td>Stock In Hand</td><td>75 * 2 = 150</td><td>0</td></tr>
  <tr><td>Stock Delivered But Not Billed</td><td>0</td><td>150</td></tr>
  </tbody>
</table>

--

### Stock Entry
**Transfer Type:** Sales Return (Sales Invoice booked)

**Customer:** Jane Doe

**Items:**

- Item = Home Desktop 100 ; Qty = 2 ; Rate = 75 ; Amount = 150

**GL Entry**

<table>
  <thead><tr><th>Account</th><th>Debit</th><th>Credit</th></tr></thead>
  <tbody>
  <tr><td>Stock In Hand</td><td>75 * 2 = 150</td><td>0</td></tr>
  <tr><td>Cost of Goods Sold</td><td>0</td><td>150</td></tr>
  </tbody>
</table>

--

### Stock Entry
**Transfer Type:** Purchase Return

**Supplier:** East Wind Inc.

**Items:**

- Item = Home Desktop 100 ; Qty = 4 ; Rate = 50 ; Amount = 200

**GL Entry**

Item Valuation Rate for this transaction = 750 / 10 = 75


<table>
  <thead><tr><th>Account</th><th>Debit</th><th>Credit</th></tr></thead>
  <tbody>
  <tr><td>Stock In Hand</td><td>0</td><td>75*4=300</td></tr>
  <tr><td>Stock Received But Not Billed</td><td>300</td><td>0</td></tr>
  </tbody>
</table>

--

### Notes

- In case of new back-dated stock transactions or cancellation/amendment of an existing one, all the future Stock Ledger Entries and GL Entries will recalculated for all related items. The same is applicable if any cost is added to Purchase Receipt through Landed Cost Wizard.
- Account Inventory Integration requires correct Valuation Rate for each item.
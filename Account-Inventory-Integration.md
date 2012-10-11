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
- Income (Cr)
  - Direct Income
    - Sales Account
- Expenses (Dr)
  - Direct Expenses
    - Stock Expenses
      - Cost of Goods Sold
      - Valuation Price Difference
      - Stock Adjustment
      - Shipping Charges
      - Customs Duty

--
### Transaction-wise Accounting Entries
--

#### Purchase Receipt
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

#### Purchase Invoice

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
  <tr><td>Valuation Price Difference</td><td>0</td><td>100 + 150 = 250</td></tr>
  </tbody>
</table>



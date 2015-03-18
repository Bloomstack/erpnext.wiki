## Version 5 Release Notes

### Fresh New Look

- Cleaner lines
- Simpler Menus
- Indicators

### Item Variants

Item Variants feature allows you to auto-generate unique item for the each variant of a main item.

####Scenario:

A design of t-shirt is available in two sizes and two colours.

<table>
<tr>
<td>Item Code of Template Item </td> 
<td>T-Shirt-001</td>
</tr>
<tr>
<td>Colours</td>
<td>Blue (BL) and White (WT)</td>
</tr>
<tr>
<td>Sizes</td> 
<td>Small (SM), Medium (MD)</td>
</tr>
</table>

Items generated for the Variant Items will be:

`T-Shirt-001-BL-SM<br>
T-Shirt-001-BL-MD<br>
T-Shirt-001-WT-SM<br>
T-Shirt-001-WT-MD`

- Templates and Variants

To create variant items, you should first define a Template Item. In the template item, all possible variants will be listed. Based on the variants defined in the Template Item, unique Item Code will be generated for each item variant.

<video>

- Item Attributes

Item Attributes is the master where you can attributes based on which Item Variants will be generated. To setup Item Attributes master, go to:

Stock > Setup > Item Attributes

Item Attribute master for Size and Colour will be auto-created. Let's take an example of Size to learn how Item Attribute function.

In the attribute master, you can define various variants, different sizes in that case, and define abbreviation for each variant. You should also define abbreviation for each variant. It will be required for defining an Item Code for a Variant Item.

![Item Attribute Variant]()

In the template item, you will select Attribute (Size) and value of Attribute (Small, Medium etc.). Item Code for the variant item will be generated in combination of:

`Item Code of Template item - Abbreviation of Size Variant - Abbreviation of Colour Variant`

For Example:

Shirt0001-SM-BL where "Shirt0001" is Item code of template Item. "SM" is the abbreviation for Small size. And BL is the abbreviation of Blue colour.

In the Attribute master, you can also set preference following which Item Code for the variant items will be generated.

- Automatic updation of variants

On updating template item, respective variants item will be auto-updated. For example, Item Price record create for the Template Item will be applicable for all the Variant Items. Same way, updating value in any field of template item like Default Income Account, Cost Center, Max Discount etc. will update same value in the Item master of variants as well.

In the sales and purchase transactions, only variant items will be selectable. But on the website, only template item will be published. Customer will find option to define value for the attributes. Based on their selection, variant item will be updated in the sales transaction.

### Print Format Builder

- Drag and Drop
- Edit standard template
- Embed custom HTML, Templating
- Select grid columns

### Multiple Root Chart of Accounts

- Default Chart of accounts for different countries

### Capacity Planning

- Operations in Production Order
- Workstation hours and holidays
- Automatic Creation of Time Logs on Workstations
- Simplified Stock Entry

### Sharing

- Share documents
- Easy to set permission rules

### Starring

- Star documents

### EMail Account

- Multiple incoming and out going Email Accounts

### Reply via email

- Capture replies from customers, contacts in the timeline via (reply to)
- EMail notifications for all participants

### Document Timeline

- Integrated view of document communication and history

### Renaming and re-organizing

- New Module CRM
- Ticket to Issue
- Customer Issue to Warranty Claim
- Cleaner Stock Reconciliation
- New Stock Entry
- Renaming of child table fields

### Multi-currency

- Better calculations in multi currency

### Improved Translations

- Thanks to the community!

### Buying cycle enhancement

- Inclusive Tax
- Discount amount
- Discount amount on both net total and grand total

### Stock Reconciliation

- Item table
- Direct upload and download in the table

### Party Model

- No more individual accounting ledger for each customer and supplier
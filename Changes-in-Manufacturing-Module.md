### Change in Module Name
    Production --> Manufacturing

### Common changes
	* Rearranged fields
	* More intuitive field labels
	* Code cleanup/rewrite

### Bill of Operations & Materials

<table style="width: 100%"><tr>
<td style="width: 50%"><a href="http://imgur.com/X4nD6"><img src="http://i.imgur.com/X4nD6.png" title="Old" target="_blank" style="max-width: 435px" /></a></td>
<td style="width: 50%"><a href="http://imgur.com/1zCGD"><img src="http://i.imgur.com/1zCGD.png" title="New" target="_blank" style="max-width: 435px" /></a></td>
</tr></table>

	* Operations are not mandatory anymore. Check "With Operations" to use Operations)
	* Removed 'Standard Rate' option for Raw Material rate calculation
	* Materials Required (Exploded) will only contain end level Raw Materials.
	  It will exclude sub-assembly items.
	* Removed fields:
		* Maintained By
		* Remarks

### Production Order

<table style="width: 100%"><tr>
<td style="width: 50%"><a href="http://imgur.com/mVLhb"><img src="http://i.imgur.com/mVLhb.png" title="Old" target="_blank" style="max-width: 435px" /></a></td>
<td style="width: 50%"><a href="http://imgur.com/DIJ2j"><img src="http://i.imgur.com/DIJ2j.png" title="New" target="_blank" style="max-width: 435px" /></a></td>
</tr></table>

	* "FG Warehouse" label changed to "For Warehouse"
	* Added fields:
		* Naming Series
	* Removed fields:
		* WIP Warehouse (to be entered directly in Stock Entry)
		* Use Multi-Level BOM (to be entered directly in Stock Entry)
		* Posting Date
		* Origin
		* Production Item Description
		* Fiscal Year

### Stock Entry

<table style="width: 100%"><tr>
<td style="width: 50%"><a href="http://imgur.com/HbZNv"><img src="http://i.imgur.com/HbZNv.png" title="Old" target="_blank" style="max-width: 435px" /></a></td>
<td style="width: 50%"><a href="http://imgur.com/203CR"><img src="http://i.imgur.com/203CR.png" title="New" target="_blank" style="max-width: 435px" /></a></td>
</tr></table>

	* Purpose list changed to:
		* Material Issue
		* Material Receipt
		* Material Transfer
		* Manufacture/Repack
		* Subcontract
		* Sales Return
		* Purchase Return
	* From Production Order:
		* When issuing raw materials, purpose will be "Material Transfer"
		* When updating finished goods, purpose will be "Manufacture/Repack"
		* Production Order field mandatory (autofilled if created from Production Order)
	* "Other" purpose is deprecated. BOM No. visible for all purposes except
		"Sales/Purchase Return"
	* Purpose in existing records patched as per new purposes
	* India related fields converted to Custom Fields for existing customers
	  (only if data exists for those fields):
		* Is Excisable Goods
		* Excisable Goods
		* Under Rule
		* Transporter
		* Transfer Date
	  You may need to change their positions by going to Custom Fields

	* Removed fields:
		* Process
		* Total Amount
		* FG Item (Items Table)
		* Reqd Qty (Items Table)
		* Fiscal Year


> We are planning to remove the "Remarks" field (gradually) from all forms, as it serves the same purpose as comments.

### Further upcoming changes:
	* Create Purchase Request from Production Planning Tool
	* Multi-level BOM will be automatically identified if BOM of sub-assembly item is specified
Features Suggestions and Comments

## General

- User should have an option to set an alignment (left, right, center) for fields.
- Ability to add new fields from Customize Form, instead of Custom Field, as it seems more intuitive.
- From email address needs to be sent with name: "John Doe <johndoe@example.com>"

#### Numerical Precision

Say I by a bag of 100 items XYZ, for Euro 38,52. I enter the unit price as purchase price, but I am limited to 2 decimals. So one item, costing Euro 0.3852 is rounded of to 0.39. No in entering the PO/PI/PR etc The calculated price becomes Euro 39, so I introduce an error of almost half a Euro!!
Request is that more than two decimals can be used!!

#### Ability to make some Filters as default via Customize Form View

With the latest release of ERPNext there is now advanced searching possible through the filters. I think this is a great addition to an already robust system. The system would become even more user friendly if the system manager could have the ability to add some default filters so that the normal users who are not very proficient with the system are able to easily enter searches.

#### Editing Record Names within Records

We try to edit Cheque to Check by clicking on the Cheque record on the above URL. While we see "Save" as a choice, no field is displayed in edit mode that we can edit. Per a support session online today, they above field may be a key field and renaming may be the only way to "edit" it. Request that this field be made editable and that key fields not be used as data fields in the future.




## Accounts

- Their should be an option in payment entry which will calculate different between invoice and payment value caused due to currency rate fluctuation. Same difference will be booked in pre-defined account head. Same thing is done manually at the moment..

#### Item / customer wise profitability report

An "extended price" list showing purchase rate, production cost rate,
(if applicable), the tax rate (or rates), the sales price, the taxes
(Vat amount), the profit (sales rate- purchase rate)/(1+vat/100), and
the profit as an % of sales rate.
I believe such a table is a crucial information for any business.

Related to this the profit of the actual sales in the trend analyser
(that allows grouping per item, customer etc) also taking into account
the "real sales price" (one may have typed over the fetched price, or
not avialble, and the discounts offered. This would give a quick
overview whether the discounts (Dogs Love It, is quite generous in
this sense, but I am not capable of seeing the profitability per
customer/sales, and as a consequence "see" that we are maybe somewhat
overgenerous)

The inclusion of one (1) more field namely, the "standard price" (or the calculated cost price) in "Itemwise Sales Register" would allow the user to easily generate and item wise and custom wise profit reports in Excel, pending availability of such functionality in ERPNext., rgds robert

## Sales

- System should tell me how much of my SO order has been ordered... just like it updated for %delivered and %billed..

#### Customer Sales Prediction, Triggers

I am trying to find out of my existing customers who have been buying regularly and who are not, now it seems simple but I would put up the conditions which make the scenario really a challenge which I have not been able to conquer.

Some customers are large and they buy in the tune of 200,000 per month or maybe more but their order sizes are small. So these might have big number of orders of smaller values.
Some customers are only buying like 50k a month but they give order in one shot every month.
I think the customer master is missing one major ingredient here and that is: Estimated Monthly Sale field or we could have 2 fields, one for the amount of orders and the other the frequency of orders.

This/ these fields would act like triggers of Minimum  Inventory level so when a customer falls below this amount of SO then the system alerts the predefined person by email or a Task to call and find out the problem.

(via Aditya Duggal)

## Purchase

- Option to pull items in purchase order from BOM

## Stock / Inventory

- When making delivery note, user should get search option where he can see all serial nos. with status = in store for selected item in selected warehouse.

## Reports

- Itemwise sales / purchase report with other charges and taxes detail
- System manager should be able to run the report to see users activities on any given date...

#### Debitor / Creditor Report

We had been using ERP next for the past 1 year & found it very useful
for all our accounting purpose. We need few upgradations in your
software. Right now, we are unable to take a report for both debtors &
creditors together as we normally take out from Tally because that
report is very helpful for finalising the balances.
Request your feedback on the same.

Debtor Ledger format:

Date Party Name Bill raise Payment received Balance REMARKS
party 'A' All Transactions related to party 'A'

## Code / Model Optimization

- There is no need to save Amount in words. Wherever required, we should call amount in words function.
- Fractional Currency (for example: cents in case of USD), should be defined in Currency Master itself.
### Objective: 

To send daily, weekly notifications to users about activity in the system

### Digest Info:

1. Sales Invoiced, booked
2. Collections
3. Expenses booked
4. Payments
5. Bank balance
6. New leads, inquiries
7. Stock items below re-order level
8. New Transactions

### Configuration:

1. Select what info is required for the digest for both (Daily and Weekly)
2. Select users who will get this info - in a table
  - User, Daily (check), Weekly (check)

## To Do

1. Style
2. Queries (for getting data)
3. Email composition
4. Scheduler

## New Thoughts

### Scheduled Report Parameters

1. Type:

    * Daily
    * Weekly --> Monday-Sunday: emailed on monday??
    * Monthly --> Emailed at start of next month??

2. Delivery Time:

    * At what time of day should the email be delivered.
    * Time Zone aware
    * Half hour intervals

3. Deliver To:

    * List of email addresses separated by comma(,)
    * Role based bulk addition

### Form

* Standard: Yes/No
* Email Format Selector/Editor (Saved as a Print Format)
* Python Script Editor
* Enabled checkbox
* Generate Now button

### Notes

* Before sending email, the email addresses need to be verified as enabled profiles

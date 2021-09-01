### Custom Field List
* Associate - Lookup(Associate)
* Certification Type - Picklist [ADM, PD1, Advanced ADM, PD2, Platform App Builder, JS Developer 1]
* Certified - Checkbox
* Due Date - Date
* Eligible By - Date
* Expiration Date - Date
* Max Date - Roll-Up Summary (MAX Attempt)
* Number of Attempts - Roll-Up Summary (COUNT Attempt)
* Remaining Attempts - Formula (Number)
   * 6 - Number_of_Attempts__c
* Status - Picklist [Unused, Delivered, Pending, Used]
* Voucher Code - Text(Unique Case Insensitive)
* Voucher Type - Picklist [Practice, Certification]

### Purpose
Contains and coordinates the assignment information requires a certification object which will be used to determine the nature of the assignment there will be a practice assignment and a certification assignment, they will use the same information however the status of the associate as 'ready' will be dependent on a practice assignment made and the status of the associate as 'certified' will be dependent on the certification assignment, a certification assignment can only be made after an initial practice attempt has been made

### Process Automation
- When a new Voucher is created an email containing the Voucher type, Website, Due date, and the Voucher code needs to be sent to the user

### Page Layouts
![SalesforceVoucherPage.png](https://github.com/revaturelabs/AchievementUnlocked/blob/main/images/wiki-images/SalesforceVoucherPage.PNG)

### Related Lists
* Attempts

### Assignment Creation Form
![Creation form](/revaturelabs/AchievementUnlocked/blob/main/images/wiki-images/Assignment%20Creation%20Form.png)


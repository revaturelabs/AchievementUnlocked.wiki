# Overview
After a list of users is selected one can select the type of voucher ('practice' or 'certification') and the due date and assign available vouchers of the correct type to each of the users
if there aren't enough vouchers it returns a list of the users who did not receive an assignment. "Not enough vouchers, ({userFirst_name} {userLast_name}...) Did not receive vouchers"
if there are less than fifty vouchers remaining it warns the user: "WARNING ONLY {number} {voucher type} VOUCHERS REMAINING"

# Attributes
![assign image](/revaturelabs/AchievementUnlocked/blob/main/images/wiki-images/assign.png)

# Lifecycle Functions
see [Proposed Future Extensions](/revaturelabs/AchievementUnlocked/wiki/Design-Document#Proposed-Future-Extensions) for information on proposed changes

# Functions
receives a message using the lightning message service containing a list of all associates selected from the [Associate List Component](/revaturelabs/AchievementUnlocked/wiki/associateList-(Component,-Developer))

# Apex Methods - VoucherAssignment.apxc
* String Assign(List<Associate__c> associateIds, String voucherType, String certType, Date dueDate)
takes in the list of selected associates from the associateList, the type of voucher, the certification type, and the due date, assigns as many available vouchers as it can, returns a string containing the result, names of associates who were not assigned, and the number of remaining vouchers if the number falls below 50

* String newVouchers(String voucherType, Date expDate, String voucherCodes)
takes in the voucher type, the expiration date, and the list of voucher codes, splits the codes by newlines into a list and creates new vouchers from that list using the voucherType and expiration date.
returns a string that identifies if the vouchers were created successfully and an error message if it does not









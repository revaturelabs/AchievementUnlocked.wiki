# Overview
Creates [Voucher](/revaturelabs/AchievementUnlocked/wiki/Voucher-(Custom-Object)) objects from a list of voucher codes input into the text field, all expiration dates are set to the same date, as all vouchers retrieved at the same time have the same expiration date.
All practice vouchers are valid for all types of practice certifications, and all certification vouchers are good for all exams $200 and below, hence only two different values are needed for the voucher type - 'Practice' and 'Certification'
record creation is limited by voucher DML limits, 10000 in theory.

# Attributes
![voucher img](/revaturelabs/AchievementUnlocked/blob/main/images/wiki-images/Screenshot_51.png)

# Lifecycle Functions
see [Proposed Future Extensions](/revaturelabs/AchievementUnlocked/wiki/Design-Document#Proposed-Future-Extensions)  for more details on proposed future iterations

# Functions
Creating vouchers ready to be assigned by the cohort view's 'assignment bar' component, or directly using the associate view.

# Niche Details
Utilizes the newVouchers method on the VoucherAssignment class to perform assignments
method signature: @AuraEnabled(cacheable=false) public static String newVouchers(String voucherType, Date expDate, String voucherCodes)
Method returns a string which pops up in a modal to display the results of creating new vouchers, either success or failure

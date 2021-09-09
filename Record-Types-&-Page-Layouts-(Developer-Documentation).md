# Attempt__c
**Achievement Unlocked** currently tracks 6 different Salesforce certifications recognized by Revature, each with its own pre-determined set of topics and score weights. Some topics also may appear on multiple types of certification exams. In order to meet these requirements, record types and corresponding page layouts were created on the Attempt custom object through declarative customization in Salesforce to encapsulate the information relevant to each certification.

The Base Package for the application includes the necessary record types and page layouts based on [the certifications and topics outlined here.](https://github.com/revaturelabs/AchievementUnlocked/wiki/Certifications-&-Topics)

Each record type pertains to an individual type of certification. The fields on a record type for storing an attempt's topic scores are of date type `Percent(3, 2)` where 3 is the length in digits and 2 is the number of decimal places.

Due to some topics appearing on more than 1 certification exam, the page layouts differ in their _Results_ sections. However, all page layouts include an _Information_ section which display the following fields:

* Voucher (required): `Master-Detail relationship` to Voucher__c
* Attempt Number: `Auto Number` (Display Format: Attempt-{000000})
* Passed: `Checkbox`
* Practice Score: `Percent(3, 2)`
* Approx. Weighted Score: `Formula (Percent)` uses the `CASE()` function to calculate a weighted exam score by multiplying each topic score by its decimal weight, and then summing these results. By design, a topic that is not relevant to a particular score will be zero if blank, and therefore not included in the total score for that exam.
* Date: `Date`
* textDate: `Formula (Text)`

Lastly, the _System Information_ section provides system fields such as "Created By" and "Last Modified By", standard to page layouts in Salesforce.
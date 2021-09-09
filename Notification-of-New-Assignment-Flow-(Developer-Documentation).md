# Overview
The "Notification of New Assignment" is an auto-launched flow on the voucher object for notifying associates about upcoming exams, reminders for score updates, and new voucher assignments. This flow is triggered upon record creation of a voucher object, and the flow runs after the record is saved on the condition that the associate is not null. Three separate scheduled paths allow for different reminders and notifications regarding the associate's exams.

# Resources
There are text formula variables `AssignmentEmailBody`, and `AssignmentEmailSubject` which use references to the voucher which triggered the flow and create variables for the email subject and body. The formulas utilize the `TEXT()` function for returning a compatible data type to store into the flow resources.

`ReminderSubject` and `ReminderEmailBody` respectively store the subject and body information of an associate's upcoming exam. By referencing the `$Record` global variable, the voucher's certification and attempt types can be retrieved from the org.

The text formula variables for `UpdateEmailHeader` and `UpdateRequestBody` look up the associate's information through the voucher object, and store data in text format in order to reminder the associate to update the results of their recent exam on the **Achievement Unlocked** experience site.

Example:

`TEXT({!$Record.Certification_Type__c})` retrieves the certification type of a particular voucher by referencing the a global variable, and converts the resulting field to text.

# Actions
### Assignment Email
API Name: `Assignment_Email`<br/>
This action sends an email notification to an associate when a voucher is assigned to them. The "Send Email" core action takes the associate's email address through this input value: `{!$Record.Associate__r.Email__c}`.

### ReminderEmailSubject
API Name: `ReminderEmailSubject`<br/>
To remind the user when an exam attempt is approaching, this action will fire and notify the associate with via "Send Email" and includes the body, subject, and email input values specifying the information stored in the relevant resources.

### Update Request Email
API Name: `Update_Request_Email`</br>
When an exam attempt has taken place, the associate will be reminded to update the results of their exam as well as the individual topics in the experience site. Similar to the other actions in this flow, the input values depend on the email subject, body, and the associate's email address.

# Scheduled Paths

### Run Immediately
Action: `Assignment_Email`<br/>
When a record is created, and the condition requirements are met, the flow executes this path right away.

### Upcoming warning
API Name: `Upcoming_warning`<br/>
Action: `ReminderEmailSubject` <br/>
Time Source: `Voucher__c: Due Date`<br/>
Offset Options: `1 Day Before`<br/>

### Update Score
API Name: `Update_Score`<br/>
Action: `Update_Request_Email`<br/>
Time Source: `Voucher__c: Due Date`<br/>
Offset Options: `1 Day After`<br/>

# Known Bugs
TO-DO
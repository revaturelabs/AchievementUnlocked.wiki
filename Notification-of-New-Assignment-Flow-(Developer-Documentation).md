# Overview
The "Notification of New Assignment" is an auto-launched flow on the voucher object for notifying associates about upcoming exams, reminders for score updates, and new voucher assignments. This flow is triggered upon record creation of a voucher object, and the flow runs after the record is saved on the condition that the associate is not null. Three separate scheduled paths allow for different reminders and notifications regarding the associate's exams.

# Resources
There are text formula variables `AssignmentEmailBody`, and `AssignmentEmailSubject` which use references to the voucher which triggered the flow and create variables for the email subject and body. The formulas utilize the `TEXT()` function for returning a compatible data type to store into the flow resources.

`ReminderSubject` and `ReminderEmailBody` respectively store the subject and body information of an associate's upcoming exam. By referencing the `$Record` global variable, the voucher's certification and attempt types can be retrieved from the org.

# Actions
## Assignment_Email
This action is for notifying an associate when a voucher is assigned to them.

## ReminderEmailSubject

## Update_Request_Email

# Scheduled Paths
TO-DO

# Known Bugs
TO-DO
### Custom Field List
* Analytics, Reports and Dashboards - Percent(3, 2)
* [Approx. Weighted Score - Formula(Percent)](#weighted-field)
   * This formula takes a Case and determines the record type of the attempt and calculates the total approximate score of the attempt based on the weight of the topics and returns a percent
* Attempt Type - Picklist [Practice, Certification]
* Date - Date
* Passed - Checkbox
* Record Type - Record Type
* Voucher - Master-Detail Relationship
* textDate - formula( TEXT(Date__c) )

* Asynchronous Programming - Percent(3, 2)
* Auditing and Monitoring - Percent(3, 2)
* Browser and Events - Percent(3, 2)
* App Deployment - Percent(3, 2)
* Business Logic and Process Automation - Percent(3, 2)
* Change Management - Percent(3, 2)
* Configuration and Setup - Percent(3, 2)
* Content Management - Percent(3, 2)
* Data and Analytics Management - Percent(3, 2)
* Data Management - Percent(3, 2)
* Data Modeling and Management - Percent(3, 2)
* Debug and Deployment Tools - Percent(3, 2)
* Debugging and Error Handling - Percent(3, 2)
* Extending Custom Objects and Applications - Percent(3, 2)
* Integration - Percent(3, 2)
* Object Manager and Lightning App Builder - Percent(3, 2)
* Objects, Functions, and Classes - Percent(3, 2)
* Performance - Percent(3, 2)
* Practice Score - Percent(3, 2)
* Process Automation - Percent(3, 2)
* Process Automation and Logic - Percent(3, 2)
* Productivity and Collaboration - Percent(3, 2)
* Sales and Marketing Applications - Percent(3, 2)
* Sales Cloud Applications - Percent(3, 2)
* Salesforce Fundamentals - Percent(3, 2)
* Security and Access - Percent(3, 2)
* Server Side JavaScript - Percent(3, 2)
* Service and Support Applications - Percent(3, 2)
* Service Cloud Applications - Percent(3, 2)
* Testing - Percent(3, 2)
* Testing, Debugging, and Deployment - Percent(3, 2)
* User Interface - Percent(3, 2)
* Variables, Types, and Collections - Percent(3, 2)
* Workflow/Process Automation - Percent(3, 2)

### Purpose
Tracks the score of each attempt by showing topics of each certification based on the record type selected when creating the attempt. It utilizes the approximate score based on the topic scores entered. This can help the Instructors tweak their future cohorts' training to better the subjects taught to increase performance. Attempt Type is matched to the voucher's attempt type to ensure that the two attempt types match. 

### Record Types
* ADM
* PD1
* PD2
* Advanced ADM
* JavaScript Developer I
* Platform App Developer

### Page Layouts
Every layout has this similar design. The difference being the topics in the results section are different based on the different record types.

![SalesforceAttemptCreation.png](https://github.com/revaturelabs/AchievementUnlocked/blob/main/images/wiki-images/SalesforceAttemptCreation.PNG)

### Triggers
* AttemptTriggerHandler.setEligibility
   * After Insert, After Update, After Delete, After Undelete
   * Sets the Eligible by field

### Validation Rules
* Type_Match_Validation
   * Matches the Attempt Type on Attempt to Voucher Type on Voucher

### Weighted Field
The weighted field takes an account of the different fields based on the total scoring metrics of that specific exam
This and the referenced fields can be replaced in later versions using a single text field with the scores in comma separated values, the final score can be retrieved by getting a JSON string from a dynamically created Certification object that can contain all the information pertaining to a specific certification.

#### ADM:
* Security and Access: 20%
* Extending Custom Objects and Applications: 8%
* Auditing and Monitoring: 6%
* Sales Cloud Applications: 10%
* Service Cloud Applications: 10%
* Data Management: 10%
* Content Management: 3%
* Change Management: 10%
* Analytics, Reports and Dashboards: 10%
* Process Automation: 13%

#### PD1:
* Salesforce fundamentals: 7%
* Data modeling and management: 13%
* Process automation and logic: 40%
* User interface: 23%
* Testing, debugging and deployment: 17%

#### Advanced ADM:
* Security and Access: 20%
* Extending Custom Objects and Applications: 8%
* Auditing and Monitoring: 6%
* Sales Cloud Applications: 10%
* Service Cloud Applications: 10%
* Data Management: 10%
* Content Management: 3%
* Change Management: 10%
* Analytics, Reports and Dashboards: 10%
* Process Automation: 13%

#### PD2:
* Salesforce Fundamentals: 5%
* Data Modeling and Management: 6%
* Process Automation and Logic: 20%
* User Interface: 19%
* Performance: 16%
* Integration: 15%
* Testing: 14%
* Debug and Deployment Tools: 5%

#### Platform App Builder
* Salesforce Fundamentals: 23%
* Data Modeling and Management: 22%
* Business Logic and Process Automation: 28%
* User Interface: 17%
* App Deployment: 10%

#### JS Developer 1
* Variables, types, and collections: 23%
* Objects, functions, and classes: 25%
* Browsers and events: 17%
* Debugging and error handling: 7%
* Asynchronous programming: 13%
* Server-side JavaScript: 8%
* Testing: 7%


#### 

### Related Experience Site Pages


### Custom Field List
* Assignment - Master-Detail(Assignment)
* Status - Picklist [Not Taken, Passed, Failed]
* Configuration and Setup - Percent
* Data and Analytics Management - Percent
* Object Manager and Lightning App Builder - Percent
* Productivity and Collaboration - Percent
* Sales and Marketing Applications - Percent
* Service and Support Applications - Percent
* Workflow/Process Automation - Percent
* Salesforce Fundamentals - Percent
* Data Modeling and Management - Percent
* Process Automation and Logic - Percent
* User Interface - Percent
* Testing, Debugging and Deployment - Percent

### Purpose
* Tracks the score of each attempt
* When a new attempt is created it automatically creates a set of child category records based off the [Certification](/revaturelabs/AchievementUnlocked/wiki/Certification-(Custom-Object)) Object's category CSV

### Record Types
* Actual Exam
* Practice Exam

### Structure
* Assignment - Master-Detail(Assignment)
* Score - Rollup(Categories)
    * The score is calculated based on the percent of each category times the weight (sum ( foreach(categories ( value * weight))

### Page Layouts

### Related Lists

### List Views

### Related Experience Site Pages


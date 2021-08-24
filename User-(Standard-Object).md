### Custom Field List

### Purpose
The user object will be used both for instructors and for associates, utilizing the Role Hierarchy as shown below:
- public group share to admin who have a greater level of access
- staging manager - access to the staging, all cohorts
*CEO
    * CTO
        * Manager of Technology
            * Staging manager
            * Trainer
                * [Associate](/revaturelabs/AchievementUnlocked/wiki/Associate-(Custom-Object))
            * Sales associate - just to prove they aren't needed

### Structure

### Role
* The supervisor will be in charge of creating new Programs and certifications, optionally also in charge of a specific cohort
    * Cohort - access to all cohorts under his, role hierarchy
        * Program - Read
        * Start Date - Read/Edit
        * End Date - Read/edit (auto generated but can be changed)

    * Voucher - Read/Edit/Delete
        * Voucher Code - Read/Edit
        * Voucher Type - Read/Edit
        * Status - Read/Edit
        * Certification - Read/Edit
        * Assigned To - Read/Edit
        * Due Date - Read/Edit
        * Expiration Date - Read

    * Associate - Create/Read/Edit/Delete
        * First Name - Read/Edit
        * Last Name - Read/Edit
        * NickName - Read
        * FullName - Read/Edit
        * User - Read
        * Employement Read/Edit
        * Status - Read/Edit
        * Release Reason - Read/Edit

    * Attempts - Read/Edit/Delete
        * Assignment - Read/Edit
        * Status - Read
        * Configuration and Setup - Read
        * Data and Analytics Management - Read
        * Object Manager and Lightning App Builder - Read
        * Productivity and Collaboration - Read
        * Sales and Marketing Applications - Read
        * Service and Support Applications - Read
        * Workflow/Process Automation - Read
        * Salesforce Fundamentals - Read
        * Data Modeling and Management - Read
        * Process Automation and Logic - Read
        * User Interface - Read
        * Testing, Debugging and Deployment - Read

* The Instructor will be in charge of a specific cohort
    * Cohort
        * Program - Read
        * Start Date - Read
        * End Date - Read (auto generated but can be changed)

    * Voucher - Read/Edit/Delete
        * Voucher Code - Read/Edit
        * Voucher Type - Read/Edit
        * Status - Read/Edit
        * Certification - Read/Edit
        * Assigned To - Read/Edit
        * Due Date - Read/Edit
        * Expiration Date - Read

    * Associate - Create/Read/Edit/Delete
        * First Name - Read
        * Last Name - Read
        * NickName - Read
        * FullName - Read
        * User - Read
        * Employment Read
        * Status - Read/Edit
        * Release Reason - Read/Edit

    * Attempts - Read/Edit/Delete
        * Assignment - Read/Edit
        * Status - Read
        * Configuration and Setup - Read
        * Data and Analytics Management - Read
        * Object Manager and Lightning App Builder - Read
        * Productivity and Collaboration - Read
        * Sales and Marketing Applications - Read
        * Service and Support Applications - Read
        * Workflow/Process Automation - Read
        * Salesforce Fundamentals - Read
        * Data Modeling and Management - Read
        * Process Automation and Logic - Read
        * User Interface - Read
        * Testing, Debugging and Deployment - Read

* The Staging Manager will be in charge of Staging
    * Cohort
        * Program - Read
        * Start Date - Read
        * End Date - Read (auto generated but can be changed)

    * Voucher - Read/Edit/Delete
        * Voucher Code - Read/Edit
        * Voucher Type - Read/Edit
        * Status - Read/Edit
        * Certification - Read/Edit
        * Assigned To - Read/Edit
        * Due Date - Read/Edit
        * Expiration Date - Read

    * Associate - Create/Read/Edit/Delete
        * First Name - Read
        * Last Name - Read
        * NickName - Read
        * FullName - Read
        * User - Read
        * Employment Read
        * Status - Read/Edit
        * Release Reason - Read/Edit

    * Attempts - Read/Edit/Delete
        * Assignment - Read/Edit
        * Status - Read
        * Configuration and Setup - Read
        * Data and Analytics Management - Read
        * Object Manager and Lightning App Builder - Read
        * Productivity and Collaboration - Read
        * Sales and Marketing Applications - Read
        * Service and Support Applications - Read
        * Workflow/Process Automation - Read
        * Salesforce Fundamentals - Read
        * Data Modeling and Management - Read
        * Process Automation and Logic - Read
        * User Interface - Read
        * Testing, Debugging and Deployment - Read


The associate will be the trainee
    * Cohort - 
        * Program - Read
        * Start Date - Read
        * End Date - Read (auto generated but can be changed)

    * Voucher - Read
        * Voucher Code - Read
        * Voucher Type - Read
        * Status - Read
        * Certification - Read
        * Assigned To - Read
        * Due Date - Read/Edit
        * Expiration Date - Read

    * Associate - Create/Read/Edit/Delete
        * First Name - Read
        * Last Name - Read
        * NickName - Read/Edit
        * FullName - Read
        * User - Read
        * Employement Read
        * Status - Read
        * Release Reason - Read

    * Attempts - Read/Edit/Delete
        * Assignment - Read
        * Status - Read/Edit
        * Configuration and Setup - Read/Edit
        * Data and Analytics Management - Read/Edit
        * Object Manager and Lightning App Builder - Read/Edit
        * Productivity and Collaboration - Read/Edit
        * Sales and Marketing Applications - Read/Edit
        * Service and Support Applications - Read/Edit
        * Workflow/Process Automation - Read/Edit
        * Salesforce Fundamentals - Read/Edit
        * Data Modeling and Management - Read/Edit
        * Process Automation and Logic - Read/Edit
        * User Interface - Read/Edit
        * Testing, Debugging and Deployment - Read/Edit

### Access Requirements
The supervisor should be able to see create/change/destroy anything on the entire role hierarchy, able to dismiss associates, assign certifications, etc as they see fit

The instructor should only be able to control their own cohort, with an option to view (not edit) other cohorts for CQ

The associate should only be able to view and to a limited degree edit their own information, they should not have access to anyone elses page

### Related Experience Site Pages







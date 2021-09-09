## Standard Objects:
### [User](/revaturelabs/AchievementUnlocked/wiki/User-(Standard-Object))
### Account
### Contact

## Custom Objects:
### [Cohort](/revaturelabs/AchievementUnlocked/wiki/Cohort-(Custom-Object))
### [Associate](/revaturelabs/AchievementUnlocked/wiki/Associate-(Custom-Object))
### [Voucher](/revaturelabs/AchievementUnlocked/wiki/Voucher-(Custom-Object))
### [Attempts](/revaturelabs/AchievementUnlocked/wiki/Attempt-(Custom-Object))

## ERD:
![ERD image](/revaturelabs/AchievementUnlocked/blob/main/images/wiki-images/ERD%20v7.png)

## Role Hierarchy
* CEO
   * CTO
      * Manager of Technology
         * Lead Instructor
            * Instructor
               * Associate
         * Sales Associate
         * Staging Manager

## Important Details
* a complete list of categories by certification, necessary to calculate scores: [Certifications & Topics](/revaturelabs/AchievementUnlocked/wiki/Certifications-&-Topics)

## Internal User Interface
#### Views
* [Cohort View](/revaturelabs/AchievementUnlocked/wiki/cohortView-(-Component,-Developer))
* [Staging View](/revaturelabs/AchievementUnlocked/wiki/Staging-View-(Component,-Developer))
* [Voucher Generator](/revaturelabs/AchievementUnlocked/wiki/Voucher-Generator-(Component,-Developer))

#### Components
* [Base View](/revaturelabs/AchievementUnlocked/wiki/baseView-(Component,-Developer))
* [Assignment Bar](/revaturelabs/AchievementUnlocked/wiki/Assignment-Bar-(Component,-Developer))
* [Associate List](/revaturelabs/AchievementUnlocked/wiki/associateList-(Component,-Developer))
* [Carlo Test](/revaturelabs/AchievementUnlocked/wiki/carloTest-(Component,-Developer))
* [Certificates Chart](/revaturelabs/AchievementUnlocked/wiki/certificatesChart-(Component,-Developer))
* [Pie Chart](/revaturelabs/AchievementUnlocked/wiki/pieChart-(Component,-Developer))
* [Filter](/revaturelabs/AchievementUnlocked/wiki/Filter(Component,EndUser))

#### Apex
* [View Controller](/revaturelabs/AchievementUnlocked/wiki/viewController-(Apex-Class,-Developer))
* [Certificates Chart Controller](/revaturelabs/AchievementUnlocked/wiki/CertificatesChartController-(Apex))

## Experience Site
* [HomePage](/revaturelabs/AchievementUnlocked/wiki/homepage-(Component,-Developer))
* [Attempts Input Modal](/revaturelabs/AchievementUnlocked/wiki/AttemptsInputModal-Component,-Developer)
* [Attempts Page](/revaturelabs/AchievementUnlocked/wiki/attemptsPage-(Component,-Developer))
* [Wire Frames](/revaturelabs/AchievementUnlocked/wiki/Experience-Site-Wire-Frame)

* Data visualization
	* Utilizing the D3 Chart Library
	* displays charts based on pass/fail/release over time (month/year/all) and other factors
		* proposal: users should also enter information related to training itself, such as trailhead badges and points
			these could be used over time to determine correlations between failure and training and help improve the training program

* Cohort View

![view image](/revaturelabs/AchievementUnlocked/blob/main/images/wiki-images/cohort%20View.png)

	* list of associates that belong to a cohort
	* Status - (training, staging, selected, released)
		* proposal: select should have a by whom requirement, released should have a release reason requirement
	* Name - first and last name with optional alias/nickname
	* Voucher - voucher(s) they have been assigned
	* Certification status - certified, pending, ineligible, if ineligible when will they be eligible again
	* Attempts - how many attempts made, how many remaining per certification
	* Associates should have Assign button with due date for certifications
	* Should be able to bulk assign to associates (one, many, or all)
	* assignment button should be deactivated once delivered, should later update to say pending when registered to say used
	* filter: Status, Certification, Certification Status
	* sort: first name, last name, certification, status, certification status

* Staging View
	* should be identical to the cohort view, but for all associates in staging regardless of cohort
	* default view of those with the status of staging
	* filter and sorting options shared with cohort view

## Page Layouts
* Actual Exam
* Practice Exam

## List Views
* Cohort View
* Staging View

## Triggers & Apex
* backend processioning for categories

## Process Automation
* Associates should receive an email when assigned a new certification

## Sales & Service Cloud
* should associates need to be able to create cases when having issues?
* if an instructor fails to meet an associates needs should it be escalated?

## Experience Cloud site
![site image](/revaturelabs/AchievementUnlocked/blob/main/images/wiki-images/Experiance%20site.png)

### Associate Login
        * Associates will be able to login and logout utilizing the built in Salesforce components.

### Voucher Delivery
	* Associates should be able to see assigned vouchers, in distinct categories by type
	* Attempt date listed when completed & expiration date for voucher
	* Associates should receive email notification
### Certification Achievement
	* Associates need to be able to denote achievement status (Achieved, Failed, Pending)
		* pending needs to take in scheduled date, achieved needs date achieved, failed needs failed
			* proposal: a date is only added during pending
		* Any attempt recorded should have space to enter related category scores, scores should be totaled for overall score on exam
			* proposal: once the scheduled date has passed these fields appear automatically, the overall score is then used to determine pass/fail
		* Associates should be able to review their own exam scores only both overall and by category
			* proposal: a study order can be generated simply by sorting the categories by least to greatest

### Proposed Future Extensions
#### Refactoring Vouchers
* unused vouchers should be stored in a 'voucherSet' object, consisting of a type picklist, a dueDate date field, and a large text field to store the newline separated values
  * auto number - voucherSet-{00000}
  * VoucherType - Picklist ('Practice', 'Certification')
  * dueDate - Date
  * VoucherCodes - long Text (32000)
  * VoucherCount - Number (18,0)
* when vouchers are assigned they should be removed from one or more of these voucherSet objects and turned into active vouchers assigned to an associate
* a trigger should fire before a voucherSet is inserted or updated that counts the number of lines and sets it in VoucherCount
* when the backend apex code turns voucher codes into voucher records it should remove it from the voucher set, the code should also assume that the voucher set might not have enough vouchers remaining and select enough voucherSets from the database to fill all requests
* empty voucher sets should be deleted
* when a certification voucher is marked as passed in the approval process the voucher, associated practice voucher, and all attempts should be deleted, the information should then be turned into comma separated values which can be parsed along side the non-passed certifications to show scores on the charts

##### Pros:
* Fewer records on the database, 10 cohorts with 30 associates get 4 vouchers which they can attempt up to 6 times = 8710 records, by eliminating unused and passed vouchers that number can be kept relatively low
* vouchers can be more easily imported and exported as a single record can around ~1000 vouchers
* the Voucher Generator can be replaced by a VoucherSet list view and page layout

##### Cons:
* tedious to code, grabbing the right number of voucher sets and removing them in order of the lowest number of codes to the highest, ensuring there are no more voucherSets before returning an error might take some time













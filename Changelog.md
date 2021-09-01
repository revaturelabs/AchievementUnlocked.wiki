### Reflect all changes to the project below

## As of 08-30-21
* Objects
   * Attempt
      * Added PD2, App Developer, JavaScript Developer, and Advanced ADM cert topics as Percent Fields (won't list as there are SEVERAL)
      * Added a Formula Field for Approximate Scores
      * Added a Picklist Field for Attempt Type with "Certification" and "Practice"
      * Added a Date field for the date the exam was taken
      * Added a Checkbox Field for Passed? the associate can check to submit they passed the exam
         * Added an approval process so the trainer can ensure the certification was actually passed
      * Added a Master-Detail Relationship with Voucher
      * Added Record Types
         * Created a record type for each exam to display the correct topics for the exam taken; ADM, Advanced ADM, PD1, PD2, App Developer, JavaScript Developer
      * Deleted Assignment Master-Detail
      * Deleted Status Picklist
   * Associate
      * Added a lookup relationship to Account
      * Added a lookup relationship to Cohort
      * Added an email field named Email
      * Deleted the Password field; will already have a related password when fully developed
   * Voucher
      * Added a picklist field of Certification Type with ADM, Advanced ADM, Platform Developer I, Platform Developer II, JavaScript Developer I, and Platform App Builder
      * Added a checkbox field named Certified
      * Added a date field named Eligible by
      * Added a roll-up summary of MAX Attempts named Max Date
      * Added a roll-up summary of COUNT Attempts named Number of Attempts
      * Added a Formula field that calculates the number of attempts remaining named Remaining Attempts
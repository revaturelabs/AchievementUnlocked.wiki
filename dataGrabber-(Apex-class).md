# Overview

This class contains a number of methods that grab data from the Salesforce database. It's referenced by the carloTest component to get the different exam types from the Voucher__c custom object, as well as the average cohort data for a given exam type.

# Methods

## getCerts()
- Return type: List of Strings
- Parameters: none

This method grabs all the available certification types. It does this by looking at the Voucher custom object, specifically at the Certification Type picklist field. It takes all the values from that field, and returns them as a list of strings.

## getCohorts()
- Return type: List of Cohort__c objects
- Parameters: jCurrent (Boolean)

! This method is no longer used by the Javascript, and therefore serves no purpose. !

This method takes all the cohorts in the Salesforce org. If the parameter jCurrent is set to true, then it will only retrieve the cohorts whose end dates have not yet occurred -- AKA the cohorts that are still in training.

## getScoresByCohort()
- Return type: List of Objects
- Parameters: jCohort (String), jAttempt (String), jAverage (Boolean)

This method will get the individual scores from the category fields of a given exam, specified by cohort. The cohort ID is specified by jCohort, and the exam type is specified by jAttempt. A series of if-else statements take jAttempt as a condition, and depending on its value, it will extract different field values based on the exam type. If jAverage is false, then it will only seek out score averages for a given cohort. But if jAverage is true, then it will look for all scores of that exam type, regardless of cohort.

# dataGrabberTest.cls
This is a test class, mainly used to test the data-grabbing functionality of the dataGrabber methods. It absolutely does not follow best practices, as seeAllData has been enabled on all of its methods. Future iterations should provide a more robust, in-depth way of testing using test data.

## getData()

This test method covers the getCerts() and getCohorts() methods, by retrieving certifications and cohorts from the org.

## getScores()

This test method covers every if-else condition in the getScoresByCohort() method, by calling the method multiple times, with multiple values.
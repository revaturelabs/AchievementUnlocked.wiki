# Purpose
To create random but viable records to use for testing and demonstration purposes

# Function
Create a MockDataGenerator object and call the generate(integer) command
the integer passed in is the number of fortnights in the past that the current cohort started <br/>
example:<br/>
MockDataGenerator gen = new MockDataGenerator();
gen.generate(1);
//result: a cohort with a set number of trainees now exists in the database

you can retrieve records for testing using the list names
List<Associate__c> associateList
List<Cohort__c> cohortList
List<Voucher__c> voucherList
List<Attempt__c> attemptList

example: gen.attemptList;

# Known bugs
The records for an unknown reason do not show up properly on the graphs, likely due to how the attempt categories are populated
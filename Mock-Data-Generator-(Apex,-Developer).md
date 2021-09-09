# Purpose
To create random but viable records to use for testing and demonstration purposes

# Function
Create a MockDataGenerator object and call the generate(integer) command<br/>
the integer passed in is the number of fortnights in the past that the current cohort started <br/>
example:<br/>
MockDataGenerator gen = new MockDataGenerator();<br/>
gen.generate(1);<br/>
//result: a cohort with a set number of trainees now exists in the database<br/>
<br/>
you can retrieve records for testing using the list names<br/>
List<Associate__c> associateList<br/>
List<Cohort__c> cohortList<br/>
List<Voucher__c> voucherList<br/>
List<Attempt__c> attemptList<br/>

example: gen.attemptList;<br/>

# Known bugs<br/>
The records for an unknown reason do not show up properly on the graphs, likely due to how the attempt categories are populated<br/>
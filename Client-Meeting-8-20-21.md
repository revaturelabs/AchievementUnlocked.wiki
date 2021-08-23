## Would the program itself handle a structure that would allow the teachers to have **Associates** and have the Associates assigned certificates as an object?
- Experience Site: Time sheet, login, vouchers assigned, update certification status; should log when it was achieved and all information regarding that including whether they succeeded, failed, and the score; this can show us on the backend where people struggled and where they need to reconsider the information taught in the curriculum
- Cohort View: Trainer view to see all the students in the cohort and their information
- Staging View: Could be seen by everyone, but defaults to the staging team
- Data Visualization: "This will sneak up on you." Uses the D3 JavaScript library; the internal use should show pass percentages, areas people scored the lowest, the highest, and the certification attempts including information like their score on specific sections

## What happens with **Associates** that receive a mutual release? Should they be removed or set to inactive/terminated?
- We should have more powerful tools than this
![certification-spreadsheet-ex](https://github.com/revaturelabs/AchievementUnlocked/blob/main/images/wiki-images/certification-spreadsheet-ex.PNG)
- Typically someone only gets 3 attempts, but it could potentially have up to 6 attempts
- The pass % reveals the pass rate of everyone that's passed that specific certification

## Should the certification object contain a picklist of the selected certification so a single object can handle all cert types?
- We should use record types rather than a picklist because different certifications have different values
- We should have a **Junction Object** between **Associates** and their **Certifications** that contains scores and similar fields
- Picklist for data?

## A single Associate can have multiple certifications, if class was a record type, certification type, or single certification object would it need multiple Associates? i.e. Cert Status based on Associate
- You would still need record types to allow for different categories for each cert

## Would we be able to get a complete list of all available certifications?
- Yes, Harvey will get all certs for us
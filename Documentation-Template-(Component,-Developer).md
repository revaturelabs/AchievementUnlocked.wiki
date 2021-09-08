# Overview
## Model Schema/ ERD
Although the schema works, it is advised to restructure the models to include an Assignment object. Then link the voucher and attempt object to the assignment object. Although it would take some restructuring of the code it would ultimately make operations throughout the project run more smoothly.
# Attributes

# Lifecycle Functions

# Functions

# Niche Details

# Known Bugs
## Inputting Attempts Modal
* Currently a bug with the datefield where if the field is a date type then clicking into the field removes the field and throws an error. An attempt was made to try to have the field be a text field hence why there is a field called textDate in the js file. However, due to a miscommunication the field was accidentally created as a formula field in the package and it made the field not clickable at all in the modal.
* The modal is also a little buggy with linking a voucher code to the attempt made. Due to the nature of the model schema, each attempt has to be linked to an associate through the voucher. The structure of the pages made it slightly difficult to link the correct voucher code to the attempt depending on which certification the associate is currently looking at. The problem being adm is the default cert being shown and the voucher Id's need to be set correctly if none of the show buttons are clicked and an associate simply clicks log an attempt right after they enter the certifications page. The voucher is a required field that was made hidden and given a default value but there seems to be a problem with assignment if the associate doesn't have both vouchers for a cert.
## Certifications Page
* There are currently buttons commented out that are meant to let an associate show that they have used the voucher so that the voucher status can be updated. There are also modals for those buttons that are commented out near the bottom of the certification page html file. There is a bug where clicking the button when viewing a specific certification causes the button to disappear on all the certification pages.
# Overview
This component is a modal where associates can log their attempts by inputting different section scores based on the certification they are currently looking at in the certifications page in the experience site.
# Lifecycle Functions
* ConnectedCallback - Determines what the current certification is and changes the form fields based on the certification.
# Functions
* handleAttemptSubmit - Prevents the default submit of the form, and makes sure to assign the correct voucher Id depending on what attempt type they chose(practice to focusonforce/practice voucher Id). Then submits the form.
* handleCancel- Dispatches an event to the certificationsPage component to close the modal.
* handleSuccess - Displays a toast message that says "Attempt Submitted!"
* handleErrors - displays an error message if the submit doesn't submit successfully
# Variables/Properties
* **Lines 50-91**: Assigning variables to the imported fields for the form
* **Current Voucher Type**: What the current certification the associate is clicked into in the certifications page
* **certVoucherId**: The voucherId for a certification exam that is passed in from the certifications page. Changes based on what certification they are looking at. Passed in from the certifications page.
* **practiceVoucherId**: The voucherId for a practice exam(focus on force) that is passed in from the certifications page. Changes based on what certification they are looking at. Passed in from the certifications page.
* **recordTypeId**: Each cert has it's own record type. This variable is making sure the form is assigned the correct record type based on what certification they are looking at. Passed in from the certifications page.
*  **lines 102-107**: These variables determine what form is going to be shown based on the current certification an associate is looking at. One of these is set to true in the connectedCallback switch statement when the component loads.
* **attemptInfo**: This was used to test grabbing record types and was accidentally left in. Originally it was to grab the record type for a certification but the method was moved into the certifications page so this can be removed.

# Niche Details

# Known Bugs
* Currently a bug with the datefield where if the field is a date type then clicking into the field removes the field and throws an error. An attempt was made to try to have the field be a text field hence why there is a field called textDate in the js file. However, due to a miscommunication the field was accidentally created as a formula field in the package and it made the field not clickable at all in the modal.
* The modal is also a little buggy with linking a voucher code to the attempt made. Due to the nature of the model schema, each attempt has to be linked to an associate through the voucher. The structure of the pages made it slightly difficult to link the correct voucher code to the attempt depending on which certification the associate is currently looking at. The problem being adm is the default cert being shown and the voucher Id's need to be set correctly if none of the show buttons are clicked and an associate simply clicks log an attempt right after they enter the certifications page. The voucher is a required field that was made hidden and given a default value but there seems to be a problem with assignment if the associate doesn't have both vouchers for a cert.
* For some reason the showtoastevent on a successful submit doesn't show up in the actual experience site. It works if you put the component on a lightning page in the org.

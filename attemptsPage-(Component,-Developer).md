# Overview
The attemptsPage Lightning Web Component allows for associates to view all of their past exam attempts in a datatable view.
Filtering by cert type and/or attempt type is available via two comboboxes and a single button. The datatable also includes a column with a button that brings up a modal with a detailed view of that specific attempt. Here, an associate can see the individual topic scores as well as the attempt date for each exam attempt they have taken.

# Attributes
`@track attempts[]` --> A list of the associates attempts. This is responsive and changes the datatable when filtered.

`@track currentAttempt` --> A specific attempt chosen by the user. The information of this attempt will display in a modal.

`const columns[]` --> Designates the columns to be used in the past attempts datatable.

`initialData[]` --> Temporary variable for storing the unfiltered list of attempts.

`showModal` --> Boolean variable for determining the visibility of an exam results modal.

`certFilterType` --> The selected certification the user wishes to filter by (ADM, PD1, ..., or All). String data type.

`attemptFilterType` --> The selected attempt type the user wishes to filter by (Practice, Certification, or Both). String data type.

# Lifecycle Functions
`constructor()` --> Upon instantiation of the component, a single query to the Salesforce database will retrieve all of an associate's attempts. By filtering the results, no further queries to the database are needed. Future implementations may wish to leverage other Lightning Web Component lifecycle hooks.

# Functions
`certOptions()` --> Retrieves selected value from cert filter combobox. Defaults to "All".

`attemptOptions()` --> Retrieves selected value from attempt filter combobox. Defaults to "Both".

`@wire(getAttempts) DoAttempts()` --> Gets the associate's attempts from the server using the Apex method "getAttempts".

`handleFilterClick()` --> Fires when the Filter button is clicked. Filters the datatable by comparing the filter selections against all of the associate's attempts.

`handleRowAction(event)` --> Fires when the View button is clicked. Pulls the current attempt information into a modal with relevant attempt, cert, and date info.

`handleCertTypeChange(event)` --> This function handles the change event of the certification filter combobox.

`handleAttemptTypeChange(event)` --> This function handles the change event of the attempt type filter combobox.

`closeModalAction()` --> Closes the modal opened by "handleRowAction(event)". Sets the showModal back to "false" and resets modal values.

# Niche Details
Because the use case for this component involves the associate viewing their exam results, it is assumed that the associate has at least 1 exam attempt in the Salesforce system. Before using this component, please ensure that an associate's voucher has at least 1 attempt record to avoid any unforeseen issues from surfacing. 

# Known Bugs
There are no currently known bugs regarding this component.

If you experience any unintended behavior while using the attemptsPage Lightning Web Component, please bring the problem to the attention of your team lead with any relevant details, or refer to your team's policies for submitting bugs.
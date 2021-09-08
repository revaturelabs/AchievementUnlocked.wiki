# Overview
The attemptsPage Lightning Web Component allows for associates to view all of their past exam attempts in a datatable view.
Filtering by cert type and/or attempt type is available via two comboboxes and a single button. The datatable also includes a column with a button that brings up a modal with a detailed view of that specific attempt. Here, an associate can see the individual topic scores as well as the attempt date for each exam attempt they have taken.

# Attributes
`@track attempts[]` = a list of the associates attempts. this is responsive and changes the datatable when filtered.

`@track currentAttempt` = a specific attempt chosen by the user. the information of this attempt will display in a modal.

`const columns[]` = specifies the columns to be used in the past attempts datatable.

`initialData[]` = temporary variable for storing the unfiltered list of attempts.

`showModal` = boolean variable for determining the visibility of an exam results modal.

`certFilterType` = the selected certification the user wishes to filter by (ADM, PD1, ..., or All).

`attemptFilterType` = the selection attempt type the user wishes to filter by (Practice, Certification, or Both). 

# Lifecycle Functions
TO-DO

# Functions
To-Do

# Niche Details
TO-DO

# Known Bugs
TO-DO
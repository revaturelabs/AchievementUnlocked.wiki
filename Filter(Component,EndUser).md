# Overview
Contains a list of filter attributes to search for associates in the associate list.

# Attributes
@messageContext: Lightning message service used for publish and subscribe model. 
search Key used to keep track of data and allow users to search values
filters: Filter object that is transmitted to publish subscribe model.
@wire(getPicklistValues '0120000000000AAA') statuses gets all certifications statuses from org
Displays a list of cohorts within a lightning data table.

# Attributes
columns: The columns to be displayed in the data table.
cohortId: No longer used.
@api filter: Public property that can be set to 'all', 'active', or 'inactive' to determine which cohorts the cohorts wire property grabs.
@wire cohorts: The list of cohorts to be displayed.
# Functions
handleCheckboxChange : Will handle filter changes based on user input.
handleSearchKeyChange: Will handle search query changes based on user input.
delayedFireFilterChangeEvent: Will prevent multiple search queries to be launched based on 350 milliseconds. 

Niche Details
# Known Bugs
Sometimes Table will not be repopulated if Certifications is checked, must recheck certifications.
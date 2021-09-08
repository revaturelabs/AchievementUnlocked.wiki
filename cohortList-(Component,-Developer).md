# Overview
Displays a list of cohorts within a lightning data table.
# Attributes
* columns: The columns to be displayed in the data table.
* cohortId: No longer used.
* @api filter: Public property that can be set to 'all', 'active', or 'inactive' to determine which cohorts the cohorts wire property grabs.
* @wire cohorts: The list of cohorts to be displayed.
# Functions
* showCohort: Sends an event to a parent component with the cohort id of a cohort selected in the data table.
# Niche Details

# Known Bugs
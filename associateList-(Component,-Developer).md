# Overview
Displays a paginated list of associates within a lightning data table.
# Attributes
* columns: The columns to be displayed in the data table.
* sortField:
* sortDirection: 
* count: 
* filters: 
* @api status: This public property is no longer used.
* @api page: The current page of the paginated list. Usually set to 1 by the parent component.
* @api cohortId: This public property can be set by a parent component. If a cohort id is set, only associates belonging to that cohort will be displayed. By default, it is null and will not filter out any associates.
* @track selectionList: 
* @wire associates: The list of associates to be displayed. 
# Functions
* showCohort: Sends an event to a parent component with the cohort id of a cohort selected in the data table.
# Niche Details

# Known Bugs
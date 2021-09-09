# Overview
Displays a paginated list of associates within a lightning data table.
# Attributes
* columns: The columns to be displayed in the data table.
* sortField: The field used to sort the list of associates. Set 'Last_Name__c' in the constructor.
* sortDirection: The direction of the sorting. Set to 'ASC' in the constructor.
* count: The number of associates that meet current filter criteria. Used for pagination.
* filters: Properties to be passed into the getAssociates method
* @api status: This public property is no longer used.
* @api page: The current page of the paginated list. Usually set to 1 by the parent component.
* @api cohortId: This public property can be set by a parent component. If a cohort id is set, only associates belonging to that cohort will be displayed. By default, it is null and will not filter out any associates.
* @track selectionList: The list of currently selected associates.
* @wire associates: The list of associates to be displayed.
* searchTermSubscription: Used for the Lightning Message Service SearchMessage message channel.
# Lifecycle Functions
* constructor: Initializes some property values.
* connectedCallback: Sets up the subscription to the SearchMessage message channel.
# Functions
* @wire wiredFunction: Sets the value of count.
* showInfo: An event handler for when a view button is selected. Sends an event to the parent component with the id of the selected associate.
* handleSearchFilter: Sets the filters property in this component to the filters sent from the searchFilter component
* updateColumnSorting: The event handler for when a change in the sorting is selected.
* handleFirst: An event handler for the first button to set the current page to the first page.
* handlePrev: An event handler for the previous button to set the current page to the previous page if possible.
* handleNext: An event handler for the next button to set the current page to the next page if possible.
* clearAssociate: Clears the associate info from the other components whenever called.
* rowSelected: Sends the selected rows to the voucher assignment component.
* getAllSelectedRows: Returns the rows currently selected in the data table.
# Niche Details

# Known Bugs
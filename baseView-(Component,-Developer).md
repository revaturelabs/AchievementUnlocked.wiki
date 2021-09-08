# Overview
* Displays a list of associates using the associateList component.
  * Can be filtered using the searchFilter component
  * By default shows all associates
* Selecting an associate will display information about them using a lightning card.
* This lightning card contains
  * voucherList
  * attemptsList
  * certificationsList
* If an associate isn't selected, the card will prompt them to select an associate

# Attributes
* cohortId: The id of the currently selected cohort. Used to select the cohort id for the certificatesChart, carloTest, and cohortBarGraphIndex components in the cohortView component.
* Status: The status to be used as a search filter for the associatesList component. (Deprecated)
* Page: the current page in the associates list. Used for pagination in the associatesList component, set to 1 in the constructor upon initialization.
* associateId: the id of an associate to be passed down to the voucherList, attemptsList, and certificationsList components when an associate is selected in the associate list.

# Lifecycle Functions
* constructor to set the page to 1

# Functions
* showInfo: an event handler that sets the associateId property to the id of the associate selected in the associateList



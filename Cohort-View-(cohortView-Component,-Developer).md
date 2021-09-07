# Overview
* Displays a list cohorts using the cohortList component.
  * Can be filtered by active, inactive, and all cohorts by using the combo box.
  * Defaults to active cohorts.
* Selecting a cohort displays the associates in that cohort using the baseView component.
* The cohort view houses the assignmentBar component for assigning vouchers to the entire selected cohort.
* The cohort view includes three data visualization chart components:
  * certificatesChart component
  * carloTest component
  * cohortBarGraphIndex
* Each of these charts displays information based on the selected cohort.
# Attributes
* cohortId: The id of the currently selected cohort. Used to select the cohort id for the baseView, certificatesChart, carloTest, and cohortBarGraphIndex components. When null the associates accordion section is not displayed.
* filter: Passed in to the cohortList component to only display the selected type of cohorts.

# Lifecycle Functions
* renderedCallback for getting the associates accordion section to display when a cohort is selected.
# Functions
* handleChange is the event handler for a change in the filter combo box. It updates the component's filter property to the newly selected value in the combo box.
* displayCohorts is the event handler for a cohortselected event. This event is received from a cohortList component when a cohort is selected. The event passes the id of the selected cohort. This function sets the cohortView's cohortId property to that passed in id.
  * INCOMPLETE: Commented out of the current iteration of the function is additional functionality that publishes a CohortSelected message to be sent across Lightning Message Service to update D3 charts with a cohort Id.
* handleToggleSection is the event handler for a switch in the active accordion section. When switching to the cohort section is clears the associates section.
  * INCOMPLETE: Commented out of the current iteration of the function is additional functionality that publishes a CohortSelected message to be sent across Lightning Message Service to update D3 charts with a cohort Id.
# Niche Details

# Known Bugs
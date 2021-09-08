
# Overview:
  The bar graphs utilize the D3 data visualization library to display data obtained from an Apex controller correlating to the number of attempts for individual associates per cohort that is selected. There are two views, the side stacked bar graph, and the traditional bar graph. Both show the number of associates that pass on their first attempt, second attempt, third attempt, and the last shows their fourth or greater attempts.

# Usage:
  The main component that is used is the cohortBarGraphIndex component. This component takes in a cohortId when a cohort is clicked in the cohort list view on the internal page, and then re-renders the graphs with data from that particular cohort. 

# Details:
  The cohortBarGraphIndex component passes the data from the controller into another index component that displays the graphs with their functionality based on that data being passed. This data is a comma separated json array in the format:

  models = [{“model_name”: “COHORT_NAME”, “field1”: “ATTEMPT_1”, “field2”: “ATTEMPT_2”, “field3”: “ATTEMPT_3”, “field4”: “ATTEMPT_>=4”}]; 

The fields are what the charts reference and contain the pass rate of attempts for that cohort.

# Known Bugs:
  When the page opens initially, no data was passed into the graph, so a set of dummy data was passed in for testing purposes and was never taken out. This should be removed and replaced with live data, either from a cohort at the top of the list, or an overview of data. 
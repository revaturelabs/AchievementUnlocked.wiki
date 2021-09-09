cohortBarGraphIndex(Component, Developer)

# Overview
  Component Name: cohortBarGraphIndex
  Bundle contains files: HTML, Javascript
  Static resources: d3, d3scale
  Related Apex: AttemptChartsContrller
  Description: This comopnent contains the index that displays the bar charts. This component takes in and sets data
    that is passed to the charts.

# Attributes
  set/get cohortId()
    These methods are annotated with @api will set the id of the component being displayed from the component callling it.

  rerenderChart()
    This method makes an imperitive call to the apex controller passing in the set _cohortId and receives the cohort data. It then sets this.renderBarChart
    equal to true, which will rerender the barGraphIndex component.

  setAdmData(data)
    Method is used in rerenderChart and converts the apex data into the format the bar charts use.

  renderTestModels()
    Is used to insert test data when the comonent loads. Should be replaced with live data from a particular cohort, or an overview, or should be 
    removed altogether.

# Apex Methods
  getCohortById(String cohortId)
    Takes in a string that is a cohort id and performs a soql query gathering data from that cohort Id. It returns a list of custom objects
    that will be used to display in the graphs.

# Details
  The rerenderChart will run everytime the set method is called from outside the component.

# Known Bugs
  When the component is inizialized, there is nothing displayed, which is why the renderTestModels method was created, to show data on initialize.
  
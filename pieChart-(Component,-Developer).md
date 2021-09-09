# Overview

The pieChart component is used to generate an arbitrary pie chart, a legend, and possibly a title if one is provided.

# Attributes

* id: (string) (optional)
  * an id can be provided which will become the data-id on the svg tag for the pie chart
  * defaults to "pie-chart"
* width: (number) (optional)
  * the width of the pie chart to be generated
  * defaults to 150
* height: (number) (optional)
  * the height of the pie chart to be generated
  * defaults to 150
* inner-radius: (number) (optional)
  * the inner radius in pixels of the pie chart, if greater than 0, the pie chart will become a donut chart
  * defaults to 0
* chart-data: (string)
  * a JSON.stringified array of objects to be represented by the chart
  * each object in the chart-data must have two keys, one for the label and one for the value
  * defaults to dummy data
* value: (string) (optional)
  * the name of the key for the data value associated with each object in the chart-data
  * defaults to "value"
* label: (string) (optional)
  * the name of the key for the data label associated with each object in the chart-data
  * defaults to "label"
* title: (string) (optional)
  * the name of the title for the chart
  * no title will be rendered on the chart if the title is not specified
  * defaults to undefined
* colors: (string) (optional)
  * a JSON.stringified array of colors to be used when rendering the chart
  * defaults to JSON.stringify(['green', 'red', 'gray', 'blue', 'brown', 'orange', 'yellow', 'purple'])
# State Variables
* _chartData: (string)
  * JSON.stringified private variable that stores the data for the pie chart
  * defaults to dummy data
* hasError: (boolean)
  * whether or not the component has an error
  * defaults to false
* errorMessage: (string)
  * a string associated with any error generated
  * defaults to "" (empty string)
* d3Initialized: (boolean)
  * whether or not D3 was able to be loaded by the loadScript function
  * defaults to false

# Lifecycle Functions
 * renderedCallback
   * loads the d3 and d3Scale packages in from the static resources
   * sets an error message to display if loading the resources fails

# Functions
  * @api get chartData()
    * returns this._chartData where this._chartData is a private variable that stores the chart data information
  * @api set chartData(value: (string))
    * sets this._chartData data to a value, then renders the updated pie graph
  * setError(message: (string))
    * sets an error message and displays it on the screen, possible errors are that D3 failed to load, invalid data was provided for the chart data, or that invalid colors data was provided
  * renderLegend(chartWrapper: (D3.Selection), data: (array), colors: (array))
    * renders the legend on the chart for each data item, generating a colored rectangle to the left of them to map the item on the legend to a slice of the pie chart
  * renderTitle(chartWrapper: (D3.Selection))
    * renders the title of the chart onto the chartWrapper
  * renderChart(chartWrapper: (D3.Selection), data: (array), colors: (array))
    * renders the cart onto the svg node created in the HTML template using the data items and color-coding the slices on the pie chart using the colors array
  * setupChartWrapper()
    * grabs the svg node on the DOM and configures it using the attributes passed in to be the wrapper for our pie chart
    * returns (D3.Selection)
  * initializeD3()
    * renders the chart, legend, and the title if one has been provided
    * fails if the colors or data are cannot be parsed via JSON.parse
# Niche Details
  * although ideally we would have preferred this to work with the lightning message service, due to time constraints, we instead created a setter for the chartData attribute to rerender the chart whenever the data is set to something new
# Known Bugs
  * sometimes the percent (%) symbol text that's rendered on the graph can get blocked behind another slice of the graph, appears to be a styling issue
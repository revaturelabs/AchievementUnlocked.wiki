# Overview

Renders a set of input fields to filter the data by cohort or by certification, as well as a pie chart to display this data. The entire component is wrapped in a lightning card. 

There are four possible settings for the filters. I will use (cohort, certification) notation to specify them

* (no cohort, no certification): generates a pie chart for all associates for all certifications
* (cohort, no certification): generates a pie chart for all certifications in a specific cohort
* (no cohort, certification): generates a pie chart for all associates for a specific certification
* (cohort, certification): generates a chart for a specific cohort with a specific certification

# Attributes

* cohort-id: (string) (optional)
  * id of a specific cohort to filter by
  * defaults to "" (empty string)

# State Variables

* _cohortId: (string)
  * the id of the cohort to filter by
  * defaults to "" (empty string)
* chartData: (string)
  * JSON.stringified array of chart data to be displayed
  * defaults to "[ ]"
* cachedChartData: (object)
  * an object that stores the cached chart data
* label: (string)
  * the name of the label key for the chart data item objects
  * defaults to "label"
* value: (string)
  * the name of the value key for the chart data item objects
  * defaults to "total"
* title: (string)
  * the title of the chart
  * defaults to "Certificates"
* height: (number)
  * the height of the chart in px
  * defaults to 300
* width: (number)
  * the width of the chart in px
  * defaults to 300
* colorPalette: (object)
  * map of color names to their color code
  * defaults to { "Eton Blue": "#8CC7A1", "Chinese Violet": "#816E94" }
* colors: (string)
  * JSON.stringified array of colors for the pie chart
  * defaults to colors in the color palette
* certTypes: (array)
  * array of certificate type objects for the certificates type combobox
  * defaults to this.toComboboxOptions([defaultCertValue])
* selectedCert: (string)
  * the cert currently selected by the comobobox
  * defaults to defaultCertValue
* certLabel: (string)
  * the label for the certificates combobox
  * defaults to "Select certification"
* cohorts: (array)
  * deprecated
  * array of cohorts for a cohorts list combobox
  * defaults to this.toComboboxOptions([defaultCohortValue]);
* cohortLabel: (string)
  * deprecated
  * the label for the cohort combobox
  * defaults to "Select cohort"
* selectedCohort: (string)
  * the name of the currently selected cohort
  * defaults to defaultCohortValue
* required: (boolean)
  * whether the lightning-input-field is required
  * defaults to false

# Lifecycle Functions
* connectedCallback()
  * if a cohort-id was provided then a graph is rendered for a specific cohort and all certifications
  * if a cohort-id was not provided, then a graph is rendered for all associates and all certifications
  * if any Apex function calls fails, the chartData will be set to this.serializeData(0, 0)
# Functions
* @api set cohortId()
  * returns the current cohort id, saved in the private variable this._cohortId
  * returns (string)
* @api get cohortId()
  * sets the current cohort id (i.e. this._cohortId), then rerenders the chart
* toComboboxOptions(listOfStrings: (string))
  * converts a list of strings into values that can be used in a combobox
  * returns (array)
* toCacheIndex(cohortName: (string), certType: (string))
  * converts a cohortName and certType to something that can be used as a unique index for our cached data
  * returns (string)
* async onchange()
  * rerenders the chart with updated data
  * called by the getter for cohortId, and by changeCert
* changeCert(event: (event))
  * onchange handler for changing our certification type
* async changeCohort(event: (event))
  * onchange handler for changing our cohort
*  serializeData(numberWithCerts: (number), numberWithoutCerts: (number))
   * serialize the data returned by our apex functions to be displayed by our chart
   * returns (string)
* async loadCertsData(certType: (string), cohortName: (string))
  * load the data for a specific certification given a cohort's name
  * returns (array)
# Niche Details
* The cohortId's setter method is used to rerender the pie chart whenever the id is updated, this was to handle updates to the cohortId from the top level
# Known Bugs
N/A
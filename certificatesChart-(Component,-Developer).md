# Overview

Renders a set of input fields to filter the data by cohort or by certification, as well as a pie chart to display this data. The entire component is wrapped in a lightning card. 

There are four possible settings for the filters. I will use (cohort, certification) notation to specify them

(no cohort, no certification): generates a pie chart for all associates for all certifications
(cohort, no certification): generates a pie chart for all certifications in a specific cohort
(no cohort, certification): generates a pie chart for all associates for a specific certification
(cohort, certification): generates a chart for a specific cohort with a specific certification

# Attributes

* cohort-id: (string) (optional)
  * id of a specific cohort to filter by
  * defaults to "" (empty string)

# Lifecycle Functions
* connectedCallback()
  * if a cohort-id was provided then a graph is rendered for a specific cohort and all certifications
  * if a cohort-id was not provided, then a graph is rendered for all associates and all certifications

# Functions

# Niche Details
# Known Bugs
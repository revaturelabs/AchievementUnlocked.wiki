# Overview
- Component Name: carloTest
- Bundle contains files: HTML, Javascript, CSS
- Static resources: d3, d3scale
- Related Apex: dataGrabber.cls, dataGrabberTest.cls
- Description: This component contains a radar chart that shows the average scores of each cohort, according to certification sub-category. It utilizes the D3 Javscript library to render out a circular chart component. It can also show the average score in each category among all cohorts, if the user configures it so.


# Attributes and Variables

### averageData _(Array, public)_

This array contains a series of objects, depicting the average score among all cohorts in each exam's sub-categories. Each object has two properties each: the name of the sub-category, and the overall average score in that category. With the variable number of categories in each exam, this array can vary in length. If showAverage is set to false, this array will be disregarded, and will not be included in the main data array. It has a default value, which can be overridden when a user inputs a new cohort or category.

### cohortData _(Array, public)_

This array contains a series of objects, depicting the average score for each cohort according to exam. Each object has two properties each: the name of the sub-category, and the average exam score for that category (for a given cohort). It can vary in length, as each exam has a differing number of sub-categories. This array will always be included in the main data array. It has a default value, which can be overridden when a user inputs a new cohort or category.

### cohortNames _(Array, public, inoperative)_

An array containing the list of all cohorts. This one is mostly a leftover of the old functionality, which used to contain the cohort names in a Lightning Combobox, which would utilize the values in this array. In the current iteration, a Lightning Record Edit Form is instead used to select cohorts, so this array does not need to continue with its current functionality.

### d3Initialized _(Boolean, private)_

A simple Boolean that is changed during a rendered callback lifecycle function. It shows whether or not the D3 library was successfully initialized, becoming true once the library is loaded.

### data _(Array, public)_

This array is what the radar chart refers to when rendering its data. It is meant to hold other arrays, namely, cohortData and averageData. If showAverage has been set to false, the data array will only contain cohortData instead.

### examTypes _(Array, public)_

This array holds the different types of Salesforce certification exams. As of the current writing, the six different exam types are: ADM, Advanced ADM, PD1, PD2, Platform App Builder, and Javascript Developer I.

### loadedRadar _(Integer, private)_

This integer starts at zero, and switches to 1 when the radar chart is initialized. Its main goal is to prevent the rendered callback function from loading up more than one radar chart at a time, which happened often. When this attribute is set to anything other than zero, the rendered callback function will no longer render any more radar charts. Instead, radar charts will be generated via user input from then on forth.

### selectedCohort _(String, public)_

This attribute holds the Cohort ID of the cohort that is currently being selected.

### selectedExam _(String, public)_

This attribute holds the exam type name that is currently being selected.

### showAverage _(Boolean, public)_

If this is set to true, the radar chart will display two sets of data: the certification sub-category scores for the selected cohort, and the average sub-category scores for every cohort overall. If it's false, it will only display the metrics for the selected cohort.

### showCurrentCohorts _(Boolean, public, inoperative)_

This Boolean was part of an unused functionality that is now obsolete. As a result, it no longer needs to be included.

# Lifecycle Functions

### renderedCallback()
This function does a couple of things, in order:
1. It checks to see if this.d3initialized is true. If it isn't, it loads the D3 library.
2. It reads the data that was put into the component (namely, the selected Cohort ID and the exam type) and makes a radar chart out of those.

### connectedCallback()
This function serves to populate the Lightning Combobox that contains the different exam types. It does this by calling upon another function, called grabData(), which then calls upon an Apex function called getCerts. The return value of this Apex function (which should be a List of Strings) will then populate the examTypes array, which will then determine the options in the Lightning Combobox.

# Functions

### addOptions(stringList)
This function adds return values from a list of strings into an array. In this particular case, it's used to process the results of an Apex call. This call returns a complete list of exam certification types, which the addOptions() function will take and put into the examTypes array, adding each string as a label-value pair. This is best used for populating Lightning Comboboxes.

It takes in one parameter, _stringList,_ which is just the array of strings that you wish to convert into a map.

### changeAverage()
This function changes showAverage to true if it's false, or vice-versa. This way, users can toggle on/off the average scores, which can show up on their radar chart if they wish to view them.

### changeData()
This function will make an Apex call to a method called getScoresByCohort(), to determine the average scores in each category by cohort. Afterwards, it will update the cohortData attribute according to what it finds as a result of the Apex call. Once the cohortData attribute is updated, the radarChart() function will be called once again, to re-render the radar chart according to the data listed in cohortData.

If the showAverage attribute is set to true, the function will run again, querying for a second set of data from the same method, but without limiting itself to one cohort. The other set of data will update another attribute, averageData, which will be added to the data array alongside cohortData. Once both arrays are in the data array, the radarChart function will run once more, keeping both cohortData and averageData in mind.

### changeInput()
This function is called every time the user inputs a cohort or exam type. It assigns the value of the two HTML input elements to the selectedCohort and selectedExam attributes, and then calls upon another function, changeData(), which will then rerender the radar chart according to this new data set.

### grabData()
This function makes an Apex call to a method called getCerts(). It then calls upon the addOptions function to process the result of getCerts, adding them to the examTypes attribute.

### radarChart(id, data, options)
This function creates a radar chart. It does so in several parts. First, it clears out any radar charts that have already been made, as the user only needs to see one at a time. Then, it creates the "base" of the radar chart -- a series of concentric circles. Then, it divides those circles according to the number of values in your dataset -- in this case, the number of sub-categories in an exam type. Then, it populates the chart by drawing dots, lines, and shapes to create a "blob" in the radar chart, depicting the different scores in each sub-category. Finally, it calls upon a nested function, wrap(), which takes any text elements (the names of the sub-categories), and adds line breaks if they are too long.

The first parameter, _id,_ specifies the ID that you want to give the radar chart. It takes in a String.

The second parameter, _data_ is the public data array. It contains the set of data that the radar chart will use to load.

The third parameter, _options,_ has more to do with radar chart configuration. By default, the radarChart() function includes an object called cfg (or configuration), which the function will follow in order to make slight visual tweaks to the chart, such as size, number of levels, the color of the blobs, and so forth. You can specify your own values in your own object, which can then be passed into the radarChart() function to override that particular property in the cfg object. Any other property that isn't specified in the _options_ parameter will simply default to the value specified in the function's own cfg object. The _options_ parameter takes in an object, with properties such as width, height, and color.

### wrap(text, width)
This function exists inside radarChart(), and is only used to process the names of the categories as they appear on the radar chart. It will take each name and break it into separate lines if it gets too long.

The first parameter, _text,_ is the string you wish to break into lines.

The second parameter, _length,_ determines how wide you'll allow the line to be before it's broken into two.

# Apex Methods

### dataGrabber.cls
This class contains a number of methods that grab data from the Salesforce database.

- getCerts()
   - Return type: List of Strings
   - Parameters: none
   - This method grabs all the available certification types. It does this by looking at the Voucher custom object, specifically at the Certification Type picklist field. It takes all the values from that field, and returns them as a list of strings.
- getCohorts()
   - Return type: List of Cohort__c objects
   - Parameters: jCurrent (Boolean)
   - ! This method is no longer used by the Javascript, and therefore serves no purpose. !
   - This method takes all the cohorts in the Salesforce org. If the parameter jCurrent is set to true, then it will only retrieve the cohorts whose end dates have not yet occurred -- AKA the cohorts that are still in training.
- getScoresByCohort()
   - Return type: List of Objects
   - Parameters: jCohort (String), jAttempt (String), jAverage (Boolean)
   - This method will get the individual scores from the category fields of a given exam, specified by cohort. The cohort ID is specified by jCohort, and the exam type is specified by jAttempt. A series of if-else statements take jAttempt as a condition, and depending on its value, it will extract different field values based on the exam type. If jAverage is false, then it will only seek out score averages for a given cohort. But if jAverage is true, then it will look for all scores of that exam type, regardless of cohort.

### dataGrabberTest.cls
- This is a test class, mainly used to test the data-grabbing functionality of the dataGrabber methods. It absolutely does not follow best practices, as seeAllData has been enabled on all of its methods. Future iterations should provide a more robust, in-depth way of testing using test data.
- getData()
   - This test method covers the getCerts() and getCohorts() methods, by retrieving certifications and cohorts from the org.
- getScores()
   - This test method covers every if-else condition in the getScoresByCohort() method, by calling the method multiple times, with multiple values.


# Details
The renderedCallback function runs multiple times, potentially causing radarChart() to run multiple times and create multiple charts. This is the purpose behind the loadedRadar attribute, as it prevents the function from loading more than one radar chart. Messing with this attribute could fundamentally mess with the component's core functionality.

# Known Bugs
- If any part of the data is invalid (say, for instance, no one in the selected cohort has taken the specified exam), the radar chart will no longer show any numbers. Instead, each of the percentage markers would be replaced with a Not a Number (NaN). Additionally, some of the data points will load, but the rest will not. The blob shape will not render, either.
- When showAverage is false, the data point dots on the radar chart are pink. They are supposed to be the same cyan color as the data blob itself, but instead they render as pink.
# Overview
This component features a radar chart displaying the average scores in each exam type by cohort. It does this by displaying each of the sub-categories of each exam type (such as Security, API, Data Management, etc.), and the average score each cohort got in each category via their exams. By clicking the checkbox named "View Average Scores Across All Cohorts," you can view the average score attained by every cohort who has ever taken that exam, rather than just the specified cohort.

# Usage
The radar chart works with the Cohort View, by taking in a cohort's ID when a user selects a cohort. But it has its own way of selecting a cohort as well. Using the input field, you can search for a cohort by typing its name in, or by selecting it from a dropdown list.

To the right of that input field is the exam type selector. There, you can browse through the six exam types and select one. Once you've selected a cohort and exam type, the radar chart will automatically show the relevant data.

Right below the exam type selector, you'll find a checkbox. Clicking it will add another set of data to the radar chart -- another blob showing the average scores on that exam across all cohorts. You can click the checkbox to toggle this view on and off.

# Details
The data blobs on the chart feature large data points on each of the axes. Hovering your mouse over one of the points will display the exact numerical percentage at the center of the chart.

# Known Bugs
Selecting incomplete data (such as if no one in a cohort has taken a certain exam) will cause the percentage values on the chart to default to "NaN%," rather than sticking to the numerical percentage scale.
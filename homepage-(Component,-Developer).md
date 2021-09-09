# Overview
Renders a main Home Page which After the user logs in, shows the users general information, such
as the Splash Screen that welcomes the user, Certification Status that gives on the
fly current info on what certifications the user has either achieved or is currently
pending, Upcoming Exams that shows what exams are coming up, due dates that the
cohort assigned, and an easy view of vouchers given for the certification, and
Exam Results which shows the results of certified test and their scores on the fly.
If the user needs to see more details on these exams, then the Attempts and Certification
page can be located on the navigation bar


* Component Name: homepage
* Bundle contains files: HTML, CSS, JavaScript
* Static Resources: style.css, AdmLogo.png, AdvancedAdmLogo.png, JavascriptDevLogo.png, Pd1Logo.png, Pd2Logo.png, pabLogo.png
* Related Apex: UserAttempt.cls


# Attributes
## userId: (string)
* The user's id when they log in to the homepage, referencing their records on Vouchers and Attempts

## certificationColumn 
* Column which displays the Certification Status through Lightning Datatable

## upcomingExamsColumn 
* Column which displays the Upcoming Exams through Lightning Datatable

## examResultsColumn 
* Column which displays the Exam Results through Lightning Datatable



# Lifecycle Functions
## connectedCallback()
* References the style.css from the planned animated gradient Splash Screen


# Functions
## ShowCertStatus()
* Returns associate's certification status and checks to see if they "achieved" the Certification or if they are "pending" till the upcoming due date assigned through the cohort  

## ShowUpcomingExams()
* Returns associate's vouchers on the fly and other info such as the due date that the cohort assigns the associate to take the exam by

## ShowExamResults()
* Returns the associate's average results for certified exams and the date in which they took the said exam. It also shows whether they passed all together or not.


# Niche Details
* The Certification Status only shows the you are only certified for 1 specific exam category.


# Known Bugs
* Even when importing a static resource CSS file for the gradient animation, LWC still doesn't display it properly and it will not work
in the regular CSS location. This is a known bug when it comes to styling on LWC
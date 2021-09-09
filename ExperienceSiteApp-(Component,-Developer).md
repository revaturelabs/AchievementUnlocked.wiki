# Overview
This component is a container for all the components in the experience site. This component is calling upon all other components and handles a NavBar click to display the correct page.
# Lifecycle Functions

# Functions
* **get websiteBackground()**: This functions sets the app background to the orangish gradient that is seen across all pages. It uses a static resource (website Background)  and sets the style within the html page at the top. 
* **handleNavClick**: This function handles the event that is sent to the navigationBar component and uses a switch statement to display the correct page by setting one of the page properties to true(Home,certificationPage,attemptsPage)

# Variables/Properties
* **revLogo**: assigning the imported static resource Revature Logo to a variable so it can be used in the html to be at the top of the page
* **background**: This variable can be deleted as the import  WEBSITE_BACKGROUND was directly used in the get websiteBackground function.
* **home**: If this variable is set to true then the home page is displayed. Defaults to true but can also be set within the handleNavClick function.
* **attemptsPage** If this variable is set to true then the Attempts Page is displayed. Defaults to false but can also be set within the handleNavClick function.
* **certificationPage** If this variable is set to true then the Certifications Page is displayed. Defaults to false but can also be set within the handleNavClick function.



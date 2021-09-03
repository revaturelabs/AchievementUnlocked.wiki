# 8-30-21
## Internal Team
### Blake
Finished initial staging view, need some extra fields on some objects but no major roadblocks
### Greg
Finished initial cohort view, hasn't implemented all the fields but that's like 5 minutes if we have everything on the objects
### Rafael
Also worked on cohort view, intends to work on filtering.

## Backend Team
### Nouh
finished the issues on friday, created a relationship between associate and cohort, and roll up summary on voucher and attempts, added formula field to be on the voucher object for remaining attempts, added validation rule to match voucher and attempt type

### Evan
formula field for total weighted score, display based on certification type, created record types for different cert types so correct topic input fields would be displayed using page layouts, lightning record pages couldn't fulfill needs to add dependent picklist to control field visibility

### Jerry
currently in the process of merging the base package and backend packages due to the need of the backend team to work on the base package and the inevitability of other teams depending on the backend package. Checking over existing changes to confirm they will all work in the base package without issue

## Experience Team
### Milan
Team had issues with missing layouts in the base package, resolved. Working on fleshing out the main homepage and the certification page, CSS for the overall website, and a nav bar.

## D3
### Zack
Testing chart to group data by cohorts

### Carlo 
was having trouble rerendering datacharts but Zack encountered a similar problem and they expect to have it wrapped up quickly

### Jacob 
Wrapping up bar chart, implemented extra utilities

# 8-31-21
## Internal Team
### Greg
Worked on combining the common components of the cohort and staging views, hit a roadblock towards the end of the day involving the associates list, resolution in progress

### Rafael
Worked on the search bar for searching and filtering

### Blake
Worked on implementing pagination, converting the associates list query to a dynamic query, and column sorting.

## Backend Team
Finished restructuring backend with latest requirements, implemented eligibility date field, created a flow that goes off whenever a voucher is assigned to them, sending them an email letting them know when their exam is and if they need to reschedule

### Nouh
studied lightning web components from trailheads, studied for the PD1

### Jerry
finished rolling up all the changes into the final base package including the flows and determined how to create a package version using new flags. Disbanded the backend team

## D3
### Zack
Roadblocked while waiting for package, installing took a while, Carlo got radar chart up, needs fine tuning, Jacob updated bar chart, still fine tuning

## Experience
### Milan
Working on fleshing out pages, Nav bar, trying to implement a js calendar to display exams, no roadblocks.

## Dom
Moved Evan to the experience team, plans finish updating the base package by 11, do all the package installation work. Moved Jerry to internal team, Nouh to experience team.

# 9-1-21
## Internal
### Jerry
Worked on events with Greg, event tells associate list to get a list of all associates. Working on verifying we have all the information from other selections, dropdown menu and due date. Plans to work on apex backend. Roadblock getting values from the dropdown menu.

### Blake
Worked with Rafael to make filter LWC, hit roadblock when dealing with getting the picklist values but resolved it toward the end of the day, currently working on refactoring the apex controller to work with the new filter.

### Greg
In addition to the stuff with Jerry, worked with Jerry to fix method overloading bug.

### Rafael
Worked with Blake on search filter, laid the initial groundwork for it the previous day.

## Experience
### Milan
Completed Nav Bar, wants to have everything fleshed out by tomorrow and just do css and testing on Friday. Evan and Nouh are still learning stuff on LWC, getting started on page for real today.

## Backend

## D3
### Zack
Done working on component's apex controller, Jacob and Carlo are almost done, Carlo hit roadblock with not having permission to see certain fields as a lead trainer.

## Dom
Worked on getting new base package set up, hit roadblock

# 9-2-21
## Internal
### Blake
Got filter working, worked on portfolio, working on filling out displayed columns.

### Greg
Got portfolio accepted, worked on assignment bar, working on the apex code to assign vouchers to associates, has question for Harvey about it. Also working on the cohort view's display.

### Rafael
Worked on portfolio and tests. Filter tests should done by lunch today.

### Jerry
Worked on voucher assignment bar. Had an idea for a different layout. Ran into roadblock involving asynchronous call in the apex controller.

## D3
### Zack
Ran into a roadblock with Jest testing and D3, basically done outside of that. Carlo just needs to do testing, Jacob just needs to do an apex controller.

## Experience
### Milan
Evan and Nouh are close to being done, hoping that by Monday they'll just have CSS and testing, finishing up a modal today. Wants to do testing tomorrow.

# 9-3-21

## Internal Team
### Greg
Worked on getting filtering to work with the cohort view. Wrote test cases for view controller functions.

### Rafael
Worked on tests mainly, ran into a roadblock with configuration.

### Jerry
Finished the functionality on the mass assignment component, began work on voucher generator. Studied for PD1.

### Blake
Studied for PD1, fixed problems with pagination, worked on certification filter, edited displayed columns, made cert list.

## D3
### Zack
Worked on functionality requested by Harvey yesterday and working on bugs. Wants to work with experience team on showing d3 components in the LWCs.

## Experience
### Milan
Still need to finish the homepage, tweaks to the certification page. Ran into roadblocks involving the date, thinks it's an experience site issue. Attempts page is looking good, Nouh is having a roadblock with the modal for attempts.

## Dom
Updated changelog, updated flows and object pages on the wiki, been making notes of known issues and bugs for the next teams to work on it, helped people with problems as they popped up.
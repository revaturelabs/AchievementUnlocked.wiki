# Overview
Displays a list of certifications an associate has earned by passing certification exams. Since there isn't a certification object, this returns a list of attempts where the associate passed a certification exam. As it is a list of attempts, it shares functions with the attemptsList.

# Attributes
* Columns: The columns to be displayed in the data table
* flatCerts: an array of that contains a collection of "flattened" attempts which is displayed as the rows of the data table
* associateId: the id of an associate passed to the component by the base view
# Functions
* certs: passes an associate id back to the viewController Apex class and receives a list of attempt SObjects, which it then either inserts into the flatCerts array, or flattens it using the _flatten function if the returned value involves a field of a related object. This is done because lightning data tables cannot innately store values from related objects.
* _flatten: When given a field from a related object, it will create a new key using the related object's api name and the field's api name, and assign the value that was returned from the apex controller to the new key.
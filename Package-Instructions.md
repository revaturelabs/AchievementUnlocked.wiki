## Initially Creating a Package
1. Create an Org you would like to work with
2. Enable the Dev Hub and Unlocked Packages
   * Setup -> Development -> Dev Hub
   * Enable Dev Hub then Enable Unlocked Packages and Second-Generation Managed Packages ( **THIS CANNOT BE UNDONE** )
3. Authorize the Org in your VS Code ( **Unadvised** You can skip this step, but you won't have a name for your org in your VS Code)
4. Authorize the Dev Hub in your VS Code
5. Make sure that all the files you want to add to the org are in their respective folders within the package directory
6. Create a Scratch Org on your Dev Hub
7. Create your package
> sfdx force:<zero-width space>package:create --name "PACKAGEFOLDERNAME" --description "DESCRIPTIONHERE" --path "PACKAGEFOLDERNAME" --packagetype Unlocked
8. Create your package's version **REQUIRED**
> sfdx force:<zero-width space>package:version:create --package PACKAGENAME --definitionfile config/project-scratch-def.json -x -w 10
9. Make sure you're on the org you want to install the package on.
10. Install Package 
> sfdx force:<zero-width space>package:install --package "PACKAGENAME@VERSIONNAME" -w 1
<br/>

## Updating the Package
1. Go to a scratch org within the Dev Hub that you initially created the package in
2. Make sure all the files you want to add are in their respective folders within the package
3. Create a new version of the package within your scratch org that is within your org
> sfdx force:<zero-width space>package:version:create --package PACKAGENAME --definitionfile config/project-scratch-def.json -x -w 10
4. Install where needed
> sfdx force:<zero-width space>package:install --package "PACKAGENAME@VERSIONNAME" -w 1
<br/>

## Installing a Package
1. Create or go to the org for your project on VS Code
2. Ensure the Dev Hub and Unlocked Packages are enabled
   * Setup -> Development -> Dev Hub
   * Enable Dev Hub then Enable Unlocked Packages and Second-Generation Managed Packages ( **THIS CANNOT BE UNDONE** )
3. Go to your scratch org within VS Code (or whatever org you're working with)
4. Install in terminal
> sfdx force:<zero-width space>package:install --package "PACKAGENAME@VERSIONNAME" -w 1
<br/>

## General Notes
- When installing, editing, creating, or versioning a package make sure that no all packages in the sfdx-project.json have to exist in your directories. They don't necessarily have to have anything in them, but it will fail to do anything with an "InvalidPackageDirectory." If you're getting that error, then most likely that's the problem.
<br/>

## BasePackage Installation Notes
After you install the BasePackage you will have to go into the org and manually do a couple things.
1. Go to Setup
2. Under Administration go to Users->User Management Settings
3. Enable Enhanced Profile User Interface
4. Go back to Setup
5. Under Administration go to Users->Profile
6. Go to System Administrator
7. Click Object Settings
8. Click Attempts
9. Click Edits
10. Under Attempt: Record Types and Page Layout Assignments check all the boxes for Administrator, Advanced Administrator, JavaScript Developer I, Platform App Builder, Platform Developer I, Platform Developer II
<br/>

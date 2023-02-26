## Current Status (Feb 2023)
  
- DotDevelop will load, build and debug netcore3.1, netcore5.0, and netcore6.0 programs using the Samsung NetCoreDbg debugger
- The original MonoDevelop editor is used throughout (but can be slow and erratic - see 1(c) below)
- more real-world testing is required to determine the limits of the package (though only DotDevelop has been used for all the progress so far)




## Areas for further development  

### 1 - Stabilise and Consolidate existing code
 - a	- fix build warnings (ideally 0 warnings, 0 errors)
 - b	- add tests for netcore 5+ extensions from MonoDevelop code
 - c	- decide on vs-editor-api : fix or remove completely, and sort out current run-time exceptions
 - d	- after building a project : why does it still report that something has changed, and build again?

### 2 - Plan a route to upgrade Gtk2 to Gtk3 (using GtkSharp)
 -  Could Xwt be a stepping stone, as much Xwt GUI code already exists?

### 3 - Update to later/latest versions of submodules and replace with nuget packages where possible

### 4 - Rewrite IDE interfaces
 - Gradually rewrite the interfaces between the User and the various Integrated Packages (MSBuild, Nuget, Version Control, GUI Designer, etc).  
 - Only the Public API's of each package should be used, whereas at present parallel (and out-of-date) implementations exist in the DotDevelop codebase (which in many cases uses Reflection to override visibility issues!)

### 5 - Code map/up-to-date documentation for new contributors
-  this will be essential to attract newcomers





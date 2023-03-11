## DotDevelop Roadmap 2023
  We'd like comments on the Roadmap for DotDevelop work in 2023.  Please add to the initial draft below.

## Current Project Status (Mar 2023)
  
- DotDevelop will now load, build and debug netcore3.1, netcore5.0, and netcore6.0 programs using the Samsung NetCoreDbg debugger
- The original MonoDevelop editor is used throughout (but can be slow and erratic - see 1(c) below)
- more real-world testing is required to determine the limits of the package (though only DotDevelop has been used for all the debugging and progress so far, which is encouraging)




## Areas for further development  

### 1 - Stabilise and Consolidate existing code
 - a	- fix build warnings (ideally 0 warnings, 0 errors)
 - b	- add tests for the netcore 5.0+ fixes in the DotDevelop code
 - c	- decide on the vs-editor-api : fix or remove completely, and sort out all current run-time exceptions
 - d	- when starting to debug a project, it still reports that something has changed, even if it has just built successfully

### 2 - Plan a route to upgrade Gtk2 to Gtk3 (using GtkSharp)
 -  much of the existing GUI code uses Xwt, and as Xwt runs as a 'Guest', both Gtk3 and Xwt (with the Gtk3 backend) can co-exist (at least for now)

### 3 - Update to later/latest versions of submodules and replace with nuget packages where possible

### 4 - Rewrite IDE interfaces to clean up and improve the present codebase
 - Gradually rewrite the interfaces between the User and the various Integrated Packages (MSBuild, Nuget, Version Control, GUI Designer, etc).  
 - Only the Public API's of each package should be used, whereas at present parallel (and out-of-date) implementations exist in the DotDevelop codebase (which in many cases uses Reflection to override visibility issues!)

### 5 - Create a Code map/up-to-date documentation for new contributors
-  essential to attract new developers, as the current codebase is very large



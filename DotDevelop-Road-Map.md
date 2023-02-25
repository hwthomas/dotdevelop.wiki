
## Proposed New Roadmap

Build DotDevelop


### Areas to be Addressed
1. Stabilise/Consolidate existing code
a	fix build warnings
b	add tests for netcore 5+
c	decide on vs-editor-api: fix or remove completely, and sort out run-time exceptions
d	Building: why reporting something still changed when just built

2. Plan a route to upgrade Gtk2 to Gtk2 (or GtkSharp, which might have route to Gtk4)

3. Update to latest versions of submodules where possible and replace with nuget packages if possible.

4. code map for new contributors


Remove parallel implementations of package code and replace with higher level, public API calls in as many cases as possible. 
Try not to use private calls (currently using reflection to override visibility issues)





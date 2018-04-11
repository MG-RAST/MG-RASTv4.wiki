This page describes the programmatic flow and details about the analysis page (widget.metagenome_analysis.js) and is intended for programmers.

## Sections
* Workflow
* Profile Loader
* Analysis Object
* Matrix Manipulation
* Visualization
* Export
* Plugins
## Workflow
When the page loads, background data is loaded containing all functional annotation spaces and the taxonomy reference. The user selects data-sets and data-sources via the listselect renderer that uses the MG-RAST API search resource. Upon selection an analysis object is created containing all metadata about the current analysis and a query for the selected profiles will be sent to the API. When a profile is downloaded it is put into a compressed format in memory. 
## Profile Loader
## Analysis Object
## Matrix Manipulation
## Visualization
## Export
## Plugins

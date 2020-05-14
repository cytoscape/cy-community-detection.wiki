This page describes manual steps to verify correct operation of CDAPS. Easiest approach is to run the tests in order, but out of order is possible. Nested headers denote subtasks that depend on parent actions

# Tests are setup in this format:

# TEST NAME/SUMMARY

1. Operation in numerical order to perform 
   
   `Italicized text like this will denote what to verify`

  1. Sub operation dependent on current state to perform

**NOTE:** Menus will be in **bold** with *=>* denoting submenus. For example to invoke File menu then Open an operation would state: Click **File => Open** 

--------------------

# CDAPS installation

1. Open Cytoscape

1. Install CDAPS following [these instructions](https://cdaps.readthedocs.io/en/latest/Installation.html)

   **NOTE:** *If testing an unreleased version, just click **Install from File...** button and select built jar file.*

   *The App should install successfully*

# Test plans

* [Miscellaneous tests](miscellaneous-tests)

* [Community Detection tests](Community-Detection-tests)

* [Functional Enrichment tests](Functional-Enrichment-tests)

* [View Interactions for Selected Node tests](View-Interactions-for-Selected-Node-tests)

* [View Terms for Selected Node in iQuery](View-Terms-for-Selected-Node-in-iQuery)
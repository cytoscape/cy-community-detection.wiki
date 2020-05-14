This page describes manual steps to verify correct operation of CDAPS. Easiest approach is to run the tests in order, but out of order is possible. Nested headers denote subtasks that depend on parent actions

# CDAPS installation

1. Open Cytoscape

1. Install CDAPS following [these instructions](https://cdaps.readthedocs.io/en/latest/Installation.html)

   **NOTE:** *If testing an unreleased version, just click **Install from File...** button and select built jar file.*

   *The App should install successfully*
   

# Correct interaction when no network is in view

1. Open Cytoscape (if not opened already) with CDAPS installed

1. With no network in view click on **Apps => Community Detection => Run Community Detection**

   *A dialog mentioned there is no network to analyze*

1. With no network in view click on **Apps => Community Detection => Run Functional Enrichment**

   *A dialog mentioned there is no network to analyze*

# About menu

1. Open Cytoscape (if not opened already) with CDAPS installed

1. Click on **Apps => Community Detection => About**

   *A dialog should appear describing CDAPS with a link that when clicked opens a browser*

# Settings menu reset to default when REST server URL is cleared

1. Open Cytoscape (if not opened already) with CDAPS installed

1. Click on **Apps => Community Detection => Settings**

1. Hover over info icon

   *A tooltip should appear describing* **REST Server (app.baseurl)**

1. Click on info icon

   *A dialog should appear with more information about* **REST Server (app.baseurl)** *and include clickable links and notes about the default server, keep note of this default server value*

1. Delete text in **REST Server (app.baseurl)** and click update

   *Dialog should just close with no error*

1. Click on **Apps => Community Detection => Settings**

   *Verify* **REST Server (app.baseurl)** *is set to* `cdservice.cytoscape.org` *and verify this value matches what was in the info icon dialog above*

# Settings menu invalid REST server URL is set

1. Open Cytoscape (if not opened already) with CDAPS installed

1. Click on **Apps => Community Detection => Settings**

1. Enter the following text `doesnotexist12345` in **REST Server (app.baseurl)** and click update

   *Verify a dialog stating that CDAPS was unable to get a list of algorithms. Also verify an error dialog appears saying the settings have been reset to the default server*

1. Click on **Apps => Community Detection => Settings**

   *Verify **REST Server (app.baseurl)** *is set to* `cdservice.cytoscape.org` *and verify this value matches what was in the info icon dialog above*

   **NOTE:** Known bug: [Dialog appears after X second delay](https://github.com/cytoscape/cy-community-detection/issues/7)

# Test plans

* [Miscellaneous tests](miscellaneous-tests)

* [Community Detection tests](Community-Detection-tests)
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

# Run Community Detection on Affinity Purification network in Starter Panel

1. Open Cytoscape (if not opened already) with CDAPS installed

1. Open *Affinity Purification* network from Starter Panel

1. Click **Apps => Community Detection => Run Community Detection**

1. Select *Louvain* and click **Run** in dialog that appears

   * *Verify a new network collection appears named **louvain_(none)_HIV_human PPI** containing a network with the same name and is automatically displayed*

   * *Verify the following columns exist in the **Node Table**: CD_MemberList, CD_MemberList_Size, CD_MemberList_LogSize, CD_CommunityName, CD_AnnotatedMembers, CD_AnnotatedMembers_Size, CD_AnnotatedMembers_Overlap, CD_AnnotatedMembers_Pvalue, CD_Labeled. Also verify values in CD_Member... look valid.*

   * *Verify the following columns exist in **Network Table**: __CD_OriginalNetwork, description, prov:wasDerivedFrom, prov:wasGeneratedBy. Check they have information in them*



This page contains tests for View Terms for Selected Node in iQuery menu option of CDAPS

# Verify option is disabled for **Non** hierarchy network

1. Open Cytoscape (if not opened already) with CDAPS installed

1. Open *Affinity Purification* network from Starter Panel

1. Right click with mouse or (command click on mac) on one of the selected nodes to bring up the "Context Menu"

1. In "Context Menu" click **Apps => Community Detection**

   *Verify* **View Terms for Selected Node in iQuery** *menu option is greyed out*

# Verify option is disabled for multiple selected nodes in hierarchy network

1. [Run steps in this link to generate a hierarchy](Run-test-Community-Detection)

1. Select several nodes in network view

1. Right click with mouse or (command click on mac) on one of the selected nodes to bring up the "Context Menu"

1. In "Context Menu" click **Apps => Community Detection**

   *Verify* **View Terms for Selected Node in iQuery** *menu option is greyed out*

# Verify menu works on single selected node

1. If not done earlier, [run steps in this link to generate a hierarchy](Run-test-Community-Detection)

1. Select **one** node in network view

1. Right click with mouse or (command click on mac) on one of the selected nodes to bring up the "Context Menu"

1. In "Context Menu" click **Apps => Community Detection => View Terms for Selected Node in iQuery**

   *Verify iQuery is displayed in a browser with Terms (values in CD_MemberList) from selected node used in query*


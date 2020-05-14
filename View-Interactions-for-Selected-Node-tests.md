This page contains tests for View Interactions for Selected Node menu option of CDAPS

# Verify option is disabled for **Non** hierarchy network

1. Open Cytoscape (if not opened already) with CDAPS installed

1. Open *Affinity Purification* network from Starter Panel

1. Right click with mouse or (command click on mac) on one of the selected nodes to bring up the "Context Menu"

1. In "Context Menu" click **Apps => Community Detection**

   *Verify* **View Interactions for Selected Node** *menu option is greyed out*

# Verify option is disabled for multiple selected nodes in hierarchy network

1. [Run steps in this link to generate a hierarchy](Run-test-Community-Detection)

1. Select several nodes in network view

1. Right click with mouse or (command click on mac) on one of the selected nodes to bring up the "Context Menu"

1. In "Context Menu" click **Apps => Community Detection**

   *Verify* **View Interactions for Selected Node** *menu option is greyed out*

# Verify menu works on single selected node

1. If not done earlier, [run steps in this link to generate a hierarchy](Run-test-Community-Detection)

1. Select **one** node in network view

1. Right click with mouse or (command click on mac) on one of the selected nodes to bring up the "Context Menu"

1. In "Context Menu" click **Apps => Community Detection => View Interactions for Selected Node**

   *Verify new network is created under parent network (network this hierarchy was derived from) showing the nodes for this hierarchy cluster node (the nodes should match the member list nodes in the hierarchy)*

# Verify menu option works with save/reload sessions

1. Perform steps in test [above](View-Interactions-for-Selected-Node-tests#verify-menu-works-on-single-selected-node)

1. Save Cytoscape session by clicking **File => Save As...**

1. Exit Cytoscape

1. Open Cytoscape

1. Load session saved earlier

1. Navigate to hierarchy network generated earlier

1. Perform steps in test [above](View-Interactions-for-Selected-Node-tests#verify-menu-works-on-single-selected-node)

   *Verify dialog appears letting one select correct parent network*

1. Uncheck **Remember selection** and select correct parent network

1. Click **Update**

   *Verify new network is created under parent network (network this hierarchy was derived from) showing the nodes for this hierarchy cluster node (the nodes should match the member list nodes in the hierarchy)*

1. Navigate to hierarchy network generated earlier

1. Again perform steps in test [above](View-Interactions-for-Selected-Node-tests#verify-menu-works-on-single-selected-node)

1. Check **Remember selection** and select correct parent network

1. Click **Update**

   *Verify new network is created under parent network (network this hierarchy was derived from) showing the nodes for this hierarchy cluster node (the nodes should match the member list nodes in the hierarchy)*

1. Navigate to hierarchy network generated earlier

1. Again perform steps in test [above](View-Interactions-for-Selected-Node-tests#verify-menu-works-on-single-selected-node)

   *Verify this time no dialog appears and the interaction network is just displayed*

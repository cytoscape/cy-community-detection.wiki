This page contains tests related to the Community Detection side of CDAPS

# Run Community Detection on Affinity Purification network in Starter Panel

1. Open Cytoscape (if not opened already) with CDAPS installed

1. Open *Affinity Purification* network from Starter Panel

1. Click **Apps => Community Detection => Run Community Detection**

1. Select *Louvain* and click **Run** in dialog that appears

   * *Verify a new network collection appears named **louvain_(none)_HIV_human PPI** containing a network with the same name and is automatically displayed*

   * *Verify the following columns exist in the **Node Table**: CD_MemberList, CD_MemberList_Size, CD_MemberList_LogSize, CD_CommunityName, CD_AnnotatedMembers, CD_AnnotatedMembers_Size, CD_AnnotatedMembers_Overlap, CD_AnnotatedMembers_Pvalue, CD_Labeled. Also verify values in CD_Member... look valid.*

   * *Verify the following columns exist in **Network Table**: __CD_OriginalNetwork, description, prov:wasDerivedFrom, prov:wasGeneratedBy. Check they have information in them*

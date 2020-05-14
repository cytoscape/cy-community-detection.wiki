This page contains tests for Functional Enrichment portion of CDAPS

# Verify info icons work in Functional Enrichment Dialog

1. [Run steps in this link to generate a hierarchy](Run-test-Community-Detection)

1. Click **Apps => Community Detection => Run Functional Enrichment**

1. For each algorithm in algorithm dropdown do the following:

   1. Move mouse over info icon next to algorithm dropdown

      *Verify tooltip appears saying to click for more info*

   1. Click on info icon

      *Verify dialog appears describing that algorithm*

   1. If not already close info icon dialog

   1. Move mouse over info icon next to each parameter

      *Verify tooltip appears with small blurb about parameter*

   1. Click on each info icon (close after verify steps below)

      *Verify dialog appears providing information about algorithm*

1. Repeat above steps for each algorithm

# Verify Functional Enrichment Dialog remembers settings

1. If not done earlier [run steps in this link to generate a hierarchy](Run-test-Community-Detection)

1. Click **Apps => Community Detection => Run Functional Enrichment**

1. Select *gProfiler* from algorithm dropdown menu

1. Change *Minimum overlap* to `10` and set values in other columns and check boxes and notes values that were changed and what the original values were.

1. Click **Cancel** to close the dialog without running Functional Enrichment

1. Click **Apps => Community Detection => Run Functional Enrichment**

1. Select *gProfiler* from algorithm dropdown menu

   *Verify values are still set to those updated earlier*

1. Click **Reset to defaults**

   *Verify values reset back to their original values*
## VR Email History Cleanup in Salesforce

_This guide outlines the steps for archiving and deleting old VR Email History in Salesforce, a process that should be completed a couple times each year, when Salesforce data storage limits are reaching capacity._

1. Use DemandTools to backup existing VR Email History
   1. Navigate to &quot;Maintenance Tools &gt; BulkBackup&quot;
   2. Scroll to the bottom of the &quot;Tables to Export&quot; list and select:
      - vr\_\_VR\_Email\_History\_Contact\_\_History
      - vr\_\_VR\_Email\_History\_Contact\_\_c
      - vr\_\_VR\_Email\_History\_Lead\_\_History
      - vr\_\_VR\_Email\_History\_Lead\_\_c
   1. Leave controls as default (Save as CSV, default encoding, comma separated)
   2. Click &quot;Select Directory&quot;
      1. Navigate to P:\Salesforce\VR Email Backup
      2. Click &quot;OK&quot;
   3. Click &quot;Export&quot; and wait for the process to complete
2. Create a new sheet of records without click history
   1. Navigate to P:\Salesforce\VR Email Backup
   2. Select the first of the files just created (should have the same names as the list in step 1b, above)
   3. Select all cells and click &quot;Filter&quot; from the Data tab
   4. Select the &quot;vr\_\_Clicked\_\_c&quot; column and resort smallest to largest
   5. Filter the &quot;vr\_\_Clicked\_\_c&quot; column to include only FALSE
   6. Select the entire table and paste into a new tab, named &quot;No Clicks&quot;
   7. Save as an Excel Workbook
   8. Repeat for the remaining files
3. Use DemandTools to delete VR Email History records with no click history
   1. Navigate to &quot;Maintenance Tools &gt; MassEffect&quot;
   2. Click &quot;Select File&quot;
      1. Navigate to P:\Salesforce\VR Email Backup
      2. Select the first of the 4 files just created
      3. Select the &quot;No Clicks&quot; sheet and click &quot;Use&quot; (may take some time to load)
   3. In the &quot;Operation&quot; menu, select &quot;Delete Records&quot;
   4. Map the Id in the datafile to the Id in the corresponding vr\_\_VR\_Email\_History object
   5. Click &quot;Process&quot; then &quot;OK&quot; (this will take some time)
   6. Repeat step 3 with the other backup files
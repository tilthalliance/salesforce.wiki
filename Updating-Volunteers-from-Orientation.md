# Converting Volunteers in Salesforce

This guide outlines converting volunteer leads and updating volunteer contacts after an orientation

## Mass convert volunteer Leads using DemandTools

1. From DemandTools, select “Cleansing Tools > Lead -> Contact Deduplication” from the menu bar
2. Select “Load Scenario” at the bottom on the window
3. Select the “Volunteer Lead Conversion” file and click “Open”
4. Move to “Step 2 -> Mapping Display”
5. Move to “Step 3 -> Merge Control”
6. DemandTools will run a search process and return a list of Leads to convert
7. Click “Expand/Collapse” to open a list of matching Contacts
8. Review the Lead and the Contact for a match
9. If all match, select the checkbox at the top of the table to select all records
10. Click “Convert Checked” then “Yes” to confirm the process

## Mark volunteer hours as “Complete” in the volunteer orientation Shift

1. In Salesforce, navigate to the Volunteer Shift for the associated orientation 
2. Click “Mass Edit Volunteer Hours”
3. Based on the sign-in sheet, change the status for those who attended the orientation to “Completed,” and those who did not attend to “No-Show.”
4. Search for additional Contacts as needed, adding them to the end of the table
5. Click “Save”

## Add volunteer orientation to contact record

1. In DemandTools, select “Maintenance Tools > MassImpact” from the menu bar
2. Select “Load Scenario” at the bottom on the window
3. Select the “Add Volunteer Orientation Details” file and click “Open”
4. Move to “Step 2 -> Conditions and Settings”
5. Select the “gw_volunteers__last_volunteer_date__c” field under Current Conditions and set the value to the date of the orientation
6. Click “Update Condition”
7. Select the “ST_Volunteers_Orientation_Date__c” field in the Fields to Update table and set the value to the date and time of the orientation
8. Click “Update Set Condition”
9. Select the “ST_Volunteers_Orientation__c” field in the Fields to Update table and select the location of the orientation
10. Click “Update Set Condition”
11. Move to “Step 3-> Review records and update”
12. Compare list to volunteer orientation attendees
13. If there are no errors, click “Update Records” and click “Yes” to confirm the process

## Migrate birthdate from custom to native Salesforce field

1. In DemandTools, select “Maintenance Tools > MassImpact” from the menu bar
2. Select “Load Scenario” at the bottom on the window
3. Select the “Birthdate Update from Volunteer Application” file and click “Open”
4. Move to “Step 2 -> Conditions and Settings”
5. Move to “Step 3-> Review records and update”
6. Click “Update Records” and click “Yes” to confirm the process

## Review “Volunteers at Orientation” report

1. In Salesforce, click the “Reports” tab
2. Search “Volunteers at Orientation” in the “Find reports and dashboards…” search field
3. Click the report name to run the report
4. Review email and phone number, and ensure liability and birthdate are populated as applicable
    1. Liability may not transfer over with the lead conversion process; if someone has a birthdate listed, it means they completed the volunteer application, which means they agreed to our liability waiver
    2. Use DemandTools to check the liability box accordingly

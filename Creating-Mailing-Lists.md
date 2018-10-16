# Sending Email to Master List via Salesforce

1. **UPDATING “ENEWS MASTER LIST” CAMPAIGN** – You have to do this to make sure you are capturing all of the people added to the database since the last email went out.
   1. Login into Salesforce.com
   2. Navigate to the “Reports” tab
   3. In the left “All Folders” column, open the “Enews Add Reports” folder
   4. Open the first report, “Email Opt-In Form Leads”
   5. Click “Add to Campaign” button
   6. In the “Campaign” field, start typing “Enews Master List” or use the search button to find it
   7. The “Member Status” field will automatically populate
   8. Leave “Existing Members” option alone
   9. Click “Add to Campaign”
   10. A screen will come up showing how many new people were added
   11. Click done
   12. Repeat for the rest of the reports in “Enews Add Reports”
   13. Note: if a list has a lot of new people to add, it may take a while and will say “You will receive an email when this is complete”
2. **Creating the new list in Vertical Response** – In order to be able to track who opened and clicked on what, you have to create a new list from a campaign. Just sending to the standard “Master List” won’t allow that tracking **.**
   1. You need to switch to the Vertical Response app by clicking the blue drop down menu at the top-right corner of the window
   2. Navigate to the “VR Email” tab
   3. Under “Quick Start” click “New List”
   4. Under “Select List Type” click “Use a salesforce.com Campaign”
   5. Step 1: Find a salesforce.com campaign -- Find “Enews Master List” in the list or search for it then click Next
   6. Step 2: Map Your Fields – check the boxes under “Selected Fields” for First Name, Last Name and Salesforce ID, then click Next
   7. Step 3: Summary of your Query – just review and make sure things look correct then click Next
   8. Step 4: Create Your List – name the list something, such as Enews Master - [date] then click Create List
   9. It usually takes it a while to create the list and says it will email when done, you have to wait a little while before the list is created and populated with your contacts but you can click “Return Home” and it will work in the background
   10. You can delete previous “Enews Master – [date]”s when you’re done creating a new one since they are just duplicates of the new list with outdated contacts
3. **Sending your email** – once your list is created, you are ready to send your email. When it asks what list you want to use, remember not to use the standard “Master List (All Members)” one because it won’t allow for full tracking in Salesforce. Instead, find the “Enews Master – [date]” list that you just created and send.

# Additional Resources

* 🖥 [Create Deduplicated Mailing Lists from a Campaign](https://powerofus.force.com/articles/Resource/NPSP-Create-Mailing-Lists)
# Activities

Activities in Salesforce include "events" and "tasks." They can be used to track meetings, calls and to-dos, and associated with contacts, accounts, opportunities, etc. Two primary ways that Tilth Alliance uses Activities are 1) to record contact reports after a call or visit with a constituent, and 2) to log staff activities that will be reported for public benefit reports. Each use case is described in more detail below, followed by instructions for creating new Activities either within Salesforce, or from an email.

### Public Benefit Reports

Tilth Alliance staff should keep track of community meetings attended and other community-building activities for inclusion in semi-annual public benefit reports. Include details such as number and names of Tilth Alliance staff in attendance, event duration, and any relevant notes about the meeting/activity topic in the "Comments" field of the Activity record. **Important: Select `Public Benefit` from the "Type" field when saving an activity that should be included in a public benefit report.**

### Contact Reports

Contact reports are used to note meetings, calls, emails, etc. with Tilth Alliance constituents including donors, grantors, volunteers and program participants. We track contact reports through Activity records, which can be linked to up to 50 contacts and related to one additional record (organizational account, opportunity, grant deliverable, etc.).

## Create a new Activity

From a Salesforce record, look for the "Open Activities" or "Activity History" related list to find existing and to create new contact reports.

Creating a "New Task" under "Open Activities" will allow you to track the progress of upcoming meetings and events, which you can later mark as `Completed` in the Status field. _Avoid using the "New Event" and "New Meeting Request" features at this time, as we have not explored the user experience for the related Contact._

Completed activities appear in the "Activity History" list. For events that have already taken place, such as noting a phone call or email, you can click "Log a Call" under "Activity History" to quickly created an activity that will automatically have a status of completed.



## Email to Salesforce
To streamline the Activity record creation process, you can forward emails to a unique email address associated with your Salesforce user account, or include the address in the BCC field when you send an important email. Salesforce will attempt to link the record to an associated contact.

You can find your Email to Salesforce address when you’re logged in to Salesforce:

1. Click your name in the top right corner
2. Select “My Settings”
3. Click “Email” in the left navigation menu, then “My Email to Salesforce”
4. Copy the email address from the blue box and save it to your Outlook contacts
5. Review the settings, then click “Save”

Salesforce is pretty good at matching the activity to the proper contact, but if you’d prefer to review everything first, you can select “Always send them to My Unresolved Items” under “Email Associations.” You’ll always need to review the activity to connect it to more than just a single contact. Salesforce will not create a new Contact should a match not be identified.
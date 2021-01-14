# Adding Mailed Donations to Salesforce

## Create new Opportunity

1. Use the Global Search in Salesforce to access the Contact record for the donor.
1. From the buttons in the upper right of the Contact record, click "New Individual Donation" (you may need to click the down arrow to access the full set of buttons).
1. Enter the donation information in the "New Individual Donation" popup window. Some fields are auto-populated.
   * Opportunity Name: Leave auto-populated "Individual Donation" text. An automatic process will rename the Opportunity according to our naming conventions.
   * Amount: Enter the full donation amount.
   * Close Date: Auto-populates with today's date. Edit as necessary to reflect the date Tilth received the donation.
   * Primary Campaign Source: For most mailed donations, search for and select "Misc Donations - Mail." If the donor is responding directly to an appeal letter, enter the campaign associated with that letter.
   * Account Name: Auto-populates with a link to the donor's Account record.
   * Stage: Auto-populates as "Closed," which represents that the donation has been received.
   * Description: Enter any additional information about the donation, examples may include:
      * "Donation granted from a donor-advised fund at Schwab Charitable."
      * "Donor included note: Please use to support children's programing."
      * "Donor wishes to remain anonymous."
1. Once all information has been reviewed, click the blue "Save" button.
1. A green banner will appear confirming the Opportunity record has been created. Click the name of the opportunity in the green box to access the new record.

## Update Payment information

1. From the Opportunity record, locate the payment created for the opportunity in the related records to the right side of the screen.
1. Click the arrow next to the related payment and select "Edit"
   * Note, if you see options for "New," "Schedule Payments," and "Write-off Payments," click away from that menu and click instead the arrow just below, directly adjacent to the "PMT-#####" text.
1. Edit the following fields:
   * Scheduled Date: Enter the date from the check, regardless of when Tilth received the donation.
   * Check/Reference Number: Enter the check number from the upper right corner of the check. Leading zeros may be omitted.
   * Payment Method: Select "Check"
1. Click the blue "Save" button.
1. Drag the PDF copy of the check to the "Notes & Attachments" related list.
1. Wait for the upload to complete and click the blue "Done" button from the "Upload Files" popup window.
1. Click the name of the file to access a preview.
1. From the preview, click the down arrow at the top of the window and select "Edit File Details"
1. Rename the file Title according to the following naming convention:
   * [Last name/Company name on check] ([Donor last name if company name is included on check, as applicable]) Check #[check number] - [Check date in YYYY-MM-DD format]
   * Example from personal check: Smith Check #1234 - 2020-12-31
   * Example from donor-advised fund: Schwab Charitable (Smith) Check #1234 - 2020-12-31
   * Example from company check: Acme Insurance (Smith) Check #1234 - 2020-12-31
1. Click blue "Save" button
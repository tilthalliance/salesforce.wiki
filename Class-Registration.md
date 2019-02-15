Tilth Alliance uses Soapbox to manage external-facing class and camp registration forms and to collect payment information, and Salesforce to track tickets, contact information, and for reminder emails to registrants.

## Set up Campaign records in Salesforce

Class campaigns may be created individually, or uploaded to Salesforce using a template and the DemandTools Mass Effect tool.

#### Bulk upload templates:

* Template at: `P:\Salesforce\Data Entry Projects\Templates\Class Campaign Import.xlsx`
* DemandTools Scenario: `P:\Salesforce\Data Entry Projects\MassEffect Scenarios\Class Campaigns from Template.MExml`

    1. Follow naming convention for class name (name merges into reminder email)
    1. Include Start Time for correct functionality of reminder emails

#### Create class campaigns in Salesforce:

1. Select **+ New Campaign** under the **Campaigns** section at the top 
1. Choose `Soapbox Registration` as the record type and click Next
1. Complete the new Campaign fields as follows:
    * Campaign Name – follow format below 
        * This information is used in emails to class participants and to link registrations from Soapbox
        * In general, use the format in the example below: Grow Your Own Plant Starts on Thursday, January 17, 2019, 6:30 PM - 8:30 PM
        * For multi-session classes, replace “on” with “starting on” 
        * Salesforce has a character limit – as needed, reduce text by shortening the day of the week, month, etc. so that the date and time appear in the campaign name
    * Active  check box should be checked
    * Status – In progress
    * Type – Education – Adult Core
    * Description – Include name of co-instructor (if any)
    * Start Date – Date of class or first class if in series 
    * End Date – Date of class or first class if in series
    * Start Time – Date and time class begins, or first class if in series
    * End Time – Date and time class begins, or first class if in series
    * Location Name should be full name: Good Shepherd Center, Rainier Beach Urban Farm and Wetlands, Bradner Gardens Park, McAuliffe Park
    * Location fields  should be
        * GSC: 4649 Sunnyside Ave N, Seattle WA 98103
        * Bradner: 1730 Bradner Pl S, Seattle WA 98144
        * RBUFW: 5513 S Cloverdale St, Seattle WA 98118
        * McAuliffe: 10824 NE 116th St, Kirkland, WA 98034
    * Location Information is used to provide unique directions to each site, if applicable
        * GSC: Get directions to the classroom at http://bit.ly/gsc-classroom-directions.
        * McAuliffe: Get directions to the classroom at http://bit.ly/mcauliffe-park-directions.
    * Ticket capacity is based on planning spreadsheet
    * Campaign member type should be Soapbox Registration

## Set up Soapbox Events

First, make sure class description and details are confirmed and a Salesforce campaign for that class has been created (see above).

1. Add class details and terms
    * Use planning spreadsheet for title, date, time and location
    * Always use the Show in All Classes and Adult Classes terms
    * Use topic and location terms based on each class
1. Add class description
    * Paste as plain text and then format
    * Include standard class language regarding tickets, member discount and cancellation policy after the description
    * Add URLs to member/donate links
1. Add a photo (reference the photo from last year’s class, if possible)
1. Attendee Info
        1. Enable Attendee Fields: Yes
            * This information populates fields on the ticket record in Salesforce, but does not link to an existing or create a new contact.
1. Change Send Email to User to Yes on the Messages tab
1. Add ticket information for Reduce, Regular, and Full price tickets
    * Set class maximum
    * Most classes are $25/$45/$55, with 3 reduced price tickets
    * 3-hr and classes with supplies are $35/$55/$65
1. Add Member and Staff promo codes
1. Integrate with the relevant Salesforce campaign on the Integration tab

## Reminder Emails
Reminder emails are sent through Salesforce as defined by the "Class reminder email" process in Process Builder
* Reminder 4 days before the start time for adult ed classes
* Reminder 21 days before the start time for kids camps
* Follow-up email 4 days after end time for kids camps

## Class Roster
To pull a roster for a specific class:
1. Click the "Campaigns" tab in the upper navigation on Salesforce
1. In the drop-down _list view_ menu in the upper left, select "Upcoming Classes"
   * This view can also be used to quickly see the number of registrations to date
1. Click the name of the class for which you are pulling a roster
1. Click the "Tickets Report" action button (may need to click the arrow next to the other buttons in the upper right to see all options)
   * Reports can be exported as a CSV for manipulation using Excel

For a complete list of registrations for all upcoming classes, use this report (https://tilth.my.salesforce.com/00O2A000007Y5Qc ), which includes the first and last name of the “Ticket Holder” as well as the full name of the “Purchaser.” You can access the ticket using the link in the far right column. From there, if you scroll down to the “Ticket Holder Information” section you can edit the first and last name of the ticket holder.

## Cancellations
For class cancellations, remove the start and end time from the Salesforce Campaign to remove the automatic reminder email.
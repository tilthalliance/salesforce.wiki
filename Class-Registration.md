## Set up Campaign record in Salesforce

* Template at: `P:\Salesforce\Data Entry Projects\Templates\Class Campaign Import.xlsx`
* DemandTools Scenario: `P:\Salesforce\Data Entry Projects\MassEffect Scenarios\Class Campaigns from Template.MExml`

    1. Follow naming convention for class name (name merges into reminder email)
    1. Include Start Time for correct functionality of reminder emails

1. Create Soapbox Event
    1. Attendee Info
        1. Enable Attendee Fields: Yes
            * This information populates fields on the ticket record in Salesforce, but does not link to an existing or create a new contact.
1. Associate the Soapbox Event with the Salesforce Campaign

## Reminder Emails
Reminder emails are sent through Salesforce as defined by the "Class reminder email" process in Process Builder
* Final reminder 4 days before the class start date
* Limited to "Education - Adult Core" campaign types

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
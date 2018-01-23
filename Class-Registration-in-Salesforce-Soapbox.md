1. Set up Campaign record in Salesforce
    1. Follow naming convention for class name (name merges into reminder email) [need to create naming conventions]
    1. Include Start Time for correct functionality of reminder emails
1. Create Soapbox Event
    1. Attendee Info
        1. Enable Attendee Fields: Yes
            * This information populates fields on the ticket record in Salesforce, but does not link to an existing or create a new contact.
1. Associate the Soapbox Event with the Salesforce Campaign

Reminder emails are sent through Salesforce as defined by the "Class reminder email" process in Process Builder
* First reminder 14 days before the class start date
* Final reminder 4 days before the class start date
* Limited to "Education - Adult Core" campaign types
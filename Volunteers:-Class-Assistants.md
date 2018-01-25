Class assistant volunteer jobs are organized by class, with each instance of that class having and associated volunteer shift. Volunteers are able to sign up for a shift online, and will receive a confirmation email and two reminder emails leading up to the event. To ensure proper functionality, use the following guidelines when setting up a new class assistant volunteer opportunity.

## Importing Volunteer Jobs

A template can be found at `P:\Salesforce\Data Entry Projects\Templates` to do a bulk import of new volunteer jobs.

To upload the template, use the MassEffect tool in DemandTools and load the "Volunteer Jobs from Template" scenario, saved in `P:\Salesforce\Data Entry Projects\MassEffect Scenarios`.

After uploading Volunteer Jobs, add the Volunteer Job ID to the original spreadsheet and do a second upload using the "Volunteer Shifts from Template" scenario.

## Reminder Emails

A confirmation email and two reminder emails are sent through Salesforce according to the "Volunteer Signups - Class Assistant" Workflow Rule. The confirmation email is sent immediately, and the reminders are send 21 and 7 days before the shift start date.
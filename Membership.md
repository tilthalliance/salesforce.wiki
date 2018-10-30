### Convert Opportunity from Soapbox Donation to Membership

Membership gifts that come through Soapbox need to be converted to the Membership Opportunity Record Type and membership details such as start and end date manually added.

To identify membership gifts that need to be converted, see the [Soapbox Membership Gifts](http://tilth.my.salesforce.com/00O0Z000006qF39UAE) report in Salesforce.

1. From the report, open both the contact record and opportunity record in a new window.
1. From the contact record, make note of the current membership end date, last membership level, and check to see if "Farmer/Ag Professional" is checked.
1. From the opportunity record:
    1. Click the "Change Record Type" icon next to the Opportunity Record Type field.
    1. Select "Membership" from the list of available record types.
    1. Click "Next"
    1. Search for and add the name of the member in the "Contact" field.
    1. Use the opportunity close date as the Membership Start Date.
    1. Set the Membership End Date as the latter of one year from the previous membership end date (from the contact record) or the end of the month one year from the close date.
        * example 1: Arthur's current membership end date is 4/30/2019. He makes another membership gift 3/10/2019. His new membership end date should be set to 4/30/2020, one year from his current membership end date.
        * example 2: Betsy's current membership end date is 6/30/2019. She makes another membership gift 7/12/2019. Her new membership end date should be set to 7/31/2020, the end of the month one year from the close date.
    1. Select Membership Origin based on the following:
        * New: No previous membership opportunity exists for the contact
        * Renewal: A previous membership opportunity exists for the contact and they are making another membership gift within three months of the existing membership end date.
        * Reacquire: A previous membership opportunity exists for the contact and they are making another membership more than three months after the existing membership end date.
    1. Select Member Level based on the following:
        * Individual: Gift amount is $35, contact does not indicate being a Farmer/Ag Professional
        * Individual - Farmer: Gift amount is $35, contact indicates being a Farmer/Ag Professional (through check box or previous member level)
        * Household: Gift amount is $60, contact does not indicate being a Farmer/Ag Professional
        * Farm Business: Gift amount is $60, contact indicates being a Farmer/Ag Professional (through check box or previous member level)
        * Non-Farm Business: Gift amount is $100

### Send Membership Acknowledgement

Membership acknowledgement emails may be sent from the opportunity record based on an existing template.

1. From the opportunity record, select the "Activity" tab.
1. Click the "Compose" button next to "Write an email..."
1. Select Tilth Alliance <donorservices@tilthalliance.org> as the "From" address.
1. Enter the member name and select the appropriate contact as the "To" recipient.
1. Click the "Insert, create, or upload template" icon below the message area.
1. Select the "Membership Confirmation" or "Membership Confirmation - Farmer" template based on the member level, or select "Insert a template..." if the correct template does not appear in the list of recently used templates.
    1. To find the correct template after selecting "Insert a template..."
    1. Select "Classic Email Templates" from the template menu
    1. Select "Development" as the folder
    1. Select the appropriate template from the list of options.
1. Review the email to ensure the name, amount, and membership end date merged correctly.
1. Click the "Send" button.


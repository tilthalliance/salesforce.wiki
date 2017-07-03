# Adding Contacts and Accounts

This guide outlines entering new Contacts and Accounts into Salesforce, which represent people and organizations that have a relationship with Tilth Alliance. Note that Tilth Alliance uses the Nonprofit Success Pack (NPSP) with a One-to-One account model. This data structure means that objects are linked in a specific way that may differ from other Salesforce instances that may be aware of.

## Searching for records

The first step in creating a record in Salesforce is always to search for existing records. This reduces duplication and helps maintain data integrety. Search in multiple ways (e.g. full name, nickname, email address) to identify potential matches before entering a new record. Search for contacts and organization using the global search at the top of any Salesforce page, using an asterisk / * /  as a wildcard extension.
For example, if searching for a contact or organization named Jennifer Crouch, you might type: “Jen* Crouch” which could pull:

* Jen Crouch
* Jenny Crouch
* Jennifer Crouch

Similarly, if looking for a business, try a few options. For example, if searching for Bainbridge Graduate Institute, you might try: “BGI” or “Bainbridge Grad*”

## Creating Contacts

When creating a new Contact, Salesforce will automatically create a corresponding Account that connects donations, membership gifts and other transactions to the personal record. Always create and edit new Contacts rather than the corresponding Account. Business and organizational records are an exception; see “Creating Accounts,” below.

1. Click the ‘Contacts’ tab in the top navigation bar
#. Click the ‘New’ button
#. Enter the following information:
    #. First Name
    #. Last Name
    #. Phone number (enter into ‘Home’ unless mobile or work are specified)
    #. Select the appropriate ‘Preferred Phone’ from the dropdown menu (select the category for the phone number that you entered)
    #. Email address (enter into ‘Personal’ unless alternate or work are specified)
    #. Select the appropriate “Preferred Email’ from the dropdown menu (select the category for the email address that you entered)
    #. Primary Street (see “Appendix A: Address Normalization”)
    #. Primary City
    #. Primary State
    #. Primary Zip
#. Scroll to the top of the page and click the ‘Save’ button
#. Review that Salesforce automatically created
    #. Account record with the individual’s name
    #. Household record

### Add Household Members

To add a second person, such as a spouse or child, to the Household

1) Go to the first person’s record and click on Household link
2) Type the contact's name in the "Find a contact or add a new contact to the household" search field
  a) If the contact has an existing record in Salesforce, use the (+) button to add them to the household
  b) If the contact does not have an existing record in Salesforce, click "New Contact" to create a new record
3) For children and other household members who should not be listed as addressees, check all three boxes under "Exclude from"" (Household Name, Formal Greeting, Informal Greeting)
3) Click Save

ADD CONTACT TO EXISTING ORGANIZATION
This is only for contacts who should be affiliated exclusively with a business – i.e. they aren’t an individual donor
Search for existing organization
Scroll down to “Contacts”
Click “New Contacts”
Add individual to the organization with appropriate info (use work email and work phone, etc)
If organization info is already in record, the address should autopopulate

AFFILATE CONTACT TO EXISTING ORGANIZATION
If a contact already exists with an individual record – i.e. they are an individual donor – you’ll want to affiliate them with an organization instead
Find the contact
Scroll down to “Organizational Affiliations”
Choose “New Affiliation”
Type Organization name
For Role, type Employee
Save

 
CREATING ORGANIZATIONS

ADD NEW ORGANIZATION
Click the ‘Organization’ tab in the top navigation bar
Click the ‘New’ button
Type Organization name
Under “Type” choose appropriate organization model
If there is a parent organization, select appropriate one
In Description, type any alternative name that the business might be known as
Add address and website (do not put personalized phone numbers or emails here – that goes in contact info)
If there’s a contact who should be added to the organization or affiliated with the organization, see “Add contact to Existing Organization” or “Affiliate Contact to Existing Organization.”

CHANGE EXISTING ORGANIZATIONS
Go to contact record
Hover over the Organization name and double click on the pencil
A search bar pops up – you can search for the correct organization and select
Save
OR: 
Delete existing organization name
Save
The contact name will automatically become the contact name

Appendix A: Address Normalization
Enter street address on one line, omitting commas and periods e.g. “4649 Sunnyside Ave N Suite 100”, NOT “4649 Sunnyside Ave. N., Ste. 100”

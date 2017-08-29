# Contacts and Accounts

This guide outlines Contact and Account objects in Salesforce, which represent people and organizations that have a relationship with Tilth Alliance. Also included is information on creating links between people and organizations through the Household, Relationship, and Affiliation objects.

Note that Tilth Alliance uses the Nonprofit Success Pack (NPSP) with a One-to-One account model. This data structure means that objects are linked in a specific way that may differ from other Salesforce instances you may be aware of. Learn more about the Account Model [here](https://github.com/tilthalliance/salesforce/wiki/NPSP-Account-Model).

## Contents

* [Global Search](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#global-search)
* [Contacts](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#contacts)
    * [Adding new Contacts](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#adding-new-contacts)
    * [Editing Contact mailing address](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#editing-contact-mailing-address)
* [Accounts](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#accounts)
    * [Adding new Accounts](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#adding-new-accounts)
    * [Account Hierarchy](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#account-hierarchy)
* [Linking Records](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#linking-records)
    * [Managing Households](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#managing-households)
    * [Managing Relationships](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#managing-relationships)
    * [Managing Affiliations](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#managing-affiliations)

## Global Search

The quickest way to find an existing Contact or Account is to use the global search field at the top of every Salesforce page. You'll also use global search to identify potential matches before creating a new record in order to reduce duplication and help maintain data integrity.

In addition to full name search, global search can be used to search for nicknames, email addresses, phone numbers, etc. An asterisk \* can be used as a wildcard extension when only part of the name is known, or to expand the search parameters. For example, if searching for a Contact named Jennifer Smith, you might type: `Jen* Smith` to pull:

* Jen Simth
* Jenny Smith
* Jennifer Smith

Similarly, if looking for a business, try a few options. For example, if searching for Bainbridge Graduate Institute, you might try: `BGI` or `Bainbridge Grad*`

## Contacts

Each Contact in Salesforce represents an individual person. Contacts have a corresponding Account that is Salesforce's way of connecting donations, membership gifts and other transactions to the personal record. _Always create and edit new Contacts rather than the corresponding Account record._

### Adding new Contacts

1. Always begin by using the global search field to identify any potential matches from existing records
1. Click the "Contacts" tab in the top navigation bar
1. Click the "New" button
1. Enter as much of the following information as known (full name is required, and at least one form of contact information or an affiliation is preferred):
    1. First Name
        * Enter only an individual name, not the names of any related contacts. See [Managing Households](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#managing-households), below, for details on adding household members such as a spouse or children.
        * Do not enter businesses or organizations as Contacts. See [Accounts](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#accounts), below, for instructions on adding or editing businesses and organizations.
    1. Last Name
    1. Primary Affiliation, if applicable (this will create an Affiliation record, see below)
    1. Phone number
        1. Enter in "Home Phone" unless mobile or work are specified
        1. Also select the corresponding "Preferred Phone" from the dropdown menu
    1. Email address
        1. Enter in "Personal Email" unless work or alternate are specified
        1. Also select the corresponding "Preferred Email" from the dropdown menu
    1. Mailing Address (see [Address Normalization](https://github.com/tilthalliance/salesforce/wiki/Address-Normalization) for preferred formatting)
         1. Mailing Street (avoid punctuation)
         1. Mailing City
         1. Mailing State/Province (use two-letter state abbreviations)
         1. Mailing Zip/Postal Code (do not include four-digit extension)
         1. Mailing Country (include only if outside the US)
1. Scroll to the top of the page and click the "Save" button
1. Review that Salesforce automatically:
    1. Created an Account record with the individual's name
    1. Auto-filled Phone and Email fields according to preferred selection
    1. Created a Household record using the given mailing address

### Editing Contact mailing address

When updating a Contact's mailing address, do so from the associated Household record. Salesforce will automatically push address updates from the Household record to all associated Contacts, but will not update the Household record when editing the address on the Contact record. (See "Editing household addresses" under [Managing Households](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#managing-households))

## Accounts

An Account may serve one of two purposes in Salesforce. 1) it creates an invisible link between Contacts and Opportunities (more information [here](https://github.com/tilthalliance/salesforce/wiki/NPSP-Account-Model)); and 2) Accounts are used to manage business and organizational records. This section refers the second use of Accounts in Salesforce.

### Adding new Accounts

1. Always begin by using the global search field to identify any potential matches from existing records
1. Click the "Accounts" tab in the top navigation bar
1. Click the "New" button
1. Enter as much of the following information as known:
    1. Account name (the name of the organization)
    1. Type (choose the best match from the dropdown menu)
    1. Primary Contact, if applicable (this will create an Affiliation record, see below)
    1. Parent Account, if applicable (see [Account Hierarchy](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#account-hierarchy), below)
    1. Phone (main line for the organization; direct lines should be entered on a Contact record)
    1. Email (organization-wide email; personal email should be entered on a Contact record)
    1. Website
    1. Mailing Address (see [Address Normalization](https://github.com/tilthalliance/salesforce/wiki/Address-Normalization) for preferred formatting)
         1. Billing Street (avoid punctuation)
         1. Billing City
         1. Billing State/Province (use two-letter state abbreviations)
         1. Billing Zip/Postal Code (do not include four-digit extension)
         1. Billing Country (include only if outside the US)
    1. Description (include any alternate business names or widely-applicable notes)
1. Scroll to the top of the page and click the "Save" button

### Account Hierarchy

For organizations where Tilth Alliance maintains relationships with multiple locations, divisions, subsidiaries, etc. An account hierarchy can be created to note the link between accounts while maintaining each relationship separately. To create an account hierarchy:

1. Locate or create an Account record for both the parent account (e.g. `USDA`) and the subsidiary (e.g. `Local Food Promotion Program`) following the [Adding new Contacts](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts#adding-new-contacts) instructions, above
1. For the subsidiary Account, enter the Parent Account in the associated field and use the magnifying glass icon to bring up a list of search results
1. Select the Account Name of the parent account
1. Click the "Save" button

To view an account hierarchy, click "[View Hierarchy]" next to the Account Name on an Account record.

## Linking Records

Contacts can be linked to other Contacts either through a Household record (for spouses and other individuals who constitute a household), or a Relationship record (to note relationships between siblings, parents and adult children, business partners, etc.)

Contacts are linked to organizational Accounts through the Affiliation object. _(Contacts should only be linked to other Accounts through the Affiliation object, not by editing the Account field that appears on a Contact record. See note above about Account Models.)_  

### Managing Households

**Adding additional people, such as a spouse or children, to a Household**  

1. Access the Household either through global search or by clicking the Household link on a Contact record
1. Type the Contact's name in the "Find a contact or add a new contact to the household" search field
    1. If the contact has an existing record in Salesforce, use the (+) button to add them to this Household
        * As applicable, choose to add all members of the previous Household, or just the individual Contact 
    1. If the contact does not have an existing record in Salesforce, click "New Contact" to create a new record
        1. Review the first and last name
        1. Click "New Contact"
1. For children and other household members who should not be listed as addressees, check all three boxes under "Exclude from" (Household Name, Formal Greeting, and Informal Greeting)
1. Under Household Details, allow the default "Auto" option for all household naming unless there is a definite reason to vary, which will be rare.
1. To ensure the address matches for all Contacts within a Household
    1. Click "Change Address" under Household Address
    1. Select the appropriate address from the list of options
    1. Click "Set Address"
1. Click "Save"

**Editing Household addresses**  
When updating a Contact's mailing address, do so from the associated Household record. Salesforce will automatically push address updates from the Household record to all associated Contacts, but will not update the Household record when editing the address on the Contact record.

1. Access the Household either through global search or by clicking the Household link on a Contact record
1. Click "Change Address" under Household Address
    1. If the correct address is already listed on one of the Contact records, select the appropriate address from the list of options
    1. If the correct address does not appear, or if you need to make changes, select "Enter a new address" (see [Address Normalization](https://github.com/tilthalliance/salesforce/wiki/Address-Normalization) for preferred formatting)
         1. Street (avoid punctuation)
         1. City
         1. State (use two-letter state abbreviations)
         1. Postal Code (do not include four-digit extension)
         1. Country (include only if outside the US)
1. Click "Set Address"
1. Click "Save"

### Managing Relationships

The Relationships object may be used to link Contacts who are not part of the same household (e.g. siblings, parents and adult children, business partners, etc.), or to clarify the relationship between members of a Household (e.g. unmarried partners, children living with their parents, etc.). To create or edit a Relationship record:

1. Ensure both people have Salesforce records, creating new Contact records as necessary 
1. Access the Contact record for one of the people to be linked
1. Scroll down to the "Relationships" related list
1. Click "New Relationship" or the "Edit" link next to an exiting Relationship
    * For new relationships, enter the Related Contact using the lookup icon to search for an existing Contact record
1. Select the Type of relationship from the dropdown menu
    * The relationship type should describe the Related Contact (for example, if the Related Contact is the Contact's mother, choose `Mother` or `Parent` as the Type, not `Daughter` or `Child`)
    * For reciprocal relationships such as `Parent/Child` or `Employer/Employee`, Salesforce will invert the relationship for the related contact according to NPSP settings
1. Select the Status of the relationship as either `Current` or `Former`
1. Add any additional information about the relationship in the Description field
1. Click the "Save" button

### Managing Affiliations

**Creating or editing an Affiliation records**  
Affiliation records are automatically created when adding a Primary Affiliation to a Contact record, or a Primary Contact to an Account record. Affiliation records can also be managed from the "Organizational Affiliations" related list on a Contact record, or from the "Affiliated Contacts" related list on an Account record.

1. Ensure both the Contact and Account have existing records in Salesforce, creating new records as necessary
1. Access either the Contact or Account record for one of the entities to be linked
1. From either the "Organizational Affiliations" or "Affiliated Contacts" related list
1. Click "New Affiliation" or the "Edit" link next to an exiting Affiliation
    * For new affiliations, enter the Organization and Contact using the lookup icon to search for an existing Contact or Account
1. Enter the Role the contact plays at the organization (e.g. `Market Manager`, `Owner`)
1. If known, enter the Start Date, or leave as today's date
1. Select the Status of the relationship as either `Current` or `Former`
    1. For current relationships, leave the End Date blank
    1. For former relationships, enter the date the relationship ended, if known, or enter today's date
1. Add any additional information about the relationship in the Description field
1. Click the "Save" button

**Legacy Affiliations**  
Several fields on the Contact record have been used to track affiliations either as a shortcut to noting an affiliation, or when the affiliation is tangential to Tilth Alliance's relationship with that Contact (e.g. knowing the name of a Contact's business when that business entity does not have a relationship with Tilth Alliance). These fields include:

* **Farm Business** (still used to quickly capture farm business information for registration purposes)
* **Employer or School** (acceptable to use when the business entity does not have a relationship with Tilth Alliance)
* **Title** (acceptable to use in conjunction with the aforementioned fields)
* **Department** (rarely useful; avoid using)
* **Description** (this is not the correct use of the description field; prefer using the aforementioned fields or creating a new Affiliation record and recording additional notes in the corresponding Description field)

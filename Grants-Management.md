## Managing grants in Salesforce
The grants opportunity record type has a unique page layout and grant-specific fields designed specifically for tracking grant status, payment schedule, reporting requirements, documentation, etc.

### Creating a new grant
1. Use the global search field to locate the name of the granting organization
    * If the granting organization is not found after an exhaustive search, see "[Managing granting organizations](https://github.com/tilthalliance/salesforce/wiki/_new#managing-granting-organizations)," below.
1. Click on the organization name from the "Accounts" section of search results
1. Review the list of "Opportunities" on the record to ensure the grant has not already been created
1. Click the "New Account Donation" from the "Opportunities" list
1. Select "Grant" as the opportunity record type
1. Click "Continue" to access the edit view for the grant

### Editing grants
The editing view allows you to quickly enter details about the grant itself. Fields with a red bar are required in order to save the record. All other fields are optional, and may or may not be relevant to every grant or every stage of the grant. Below are brief descriptions of each field in the edit view:

**Donation Information**
* Opportunity Name: System generated; click "Refresh Name" button to automatically rename the grant according to pre-set naming conventions
* Account Name: Lookup field for the name of the granting organization
* Primary Contact: When known, lookup the Contact record for Tilth's primary contact at the granting organization
* Amount: When first creating a grant record, include the ask amount here; once awarded, change to the actual award amount
* Close Date: When first creating a grant record, list the ask date; once awarded, change to the grantor decision date
* Description: May be used to include additional details about a grant
* Stage: Select the appropriate grant stage and update accordingly
* Probability (%): Automatically set based on the selected stage
* Type: Cash or reimbursement
* Acknowledgement Status
* Acknowledgement Date
* Anonymous Donation

**Grant Projections**
* Conservative Estimate: Automatically calculated based on the Amount and Grant Confidence
* Medium-Confidence Estimate: Automatically calculated based on the Amount and Grant Confidence
* Confident Estimate: Automatically calculated based on the Amount and Grant Confidence
* Grant Confidence: Select High, Medium, Low, or Very Low to calculate estimates for budgeting/projection purposes
* Ask Date: The specific date the grantor is asked to provide funding
* Gift Strategy
* Closed Lost Reason
* Next Step

**Grant Information**
* Requested Amount: The amount requested from the grantor, regardless of what is actually awarded
* Grant Requirements Website: When applicable, include a link to a website where requirements or additional information can be found
* Grant Contact Number: When applicable, include the grant number; may be changed to the contract number for awarded government grants
* Program Areas: Include a brief description of requested funding--this field pulls to the Opportunity Name
* Grant Contract Date: The date Tilth Alliance signs any requisite contract or acknowledgement of funding restrictions
* Grant Period Start Date: The start date for the work funded by the grant
* Grant Period End Date: The end date for the work funded by the grant

**Payment Information**
* Payment information is automatically updated when related payments are created or edited. Payments are not automatically created for grants, so must be scheduled manually.

**System Information**
* Opportunity Owner: Defaults to the user who created the opportunity record. Can be changed as needed.
* Opportunity Record Type: Should be "Grant" to insure proper functionality of tracking tools

### Adding grant details
After saving a grant, additional details can be tracked through related objects, including deliverables (which may appear as "reporting requirements" to better reflect how this object is used), payments, activities (tasks), and notes and attachments.

## Managing granting organizations
Similar to grant opportunities, specific fields exist on an account record to note grantmaking information as applicable.
* Funding Focus
* Grantmaker

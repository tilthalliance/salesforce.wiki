# Gift Processing in Salesforce: Workplace Giving and Matching Gifts

_This guide outlines the steps to add workplace and matching gifts (such as those through Benevety) into Salesforce._

## Employee Gift
_Start by entering information for the original gift from the donation documentation. Do not include the amount for any employer matching. **Do not enter $0 donations; those donations may already be recorded in Salesforce.**_

1. Search for the donor who initiated the original gift using the global search field
1. Select the appropriate **Contact** from the search results
   1. Review contact information and update as needed
   1. If updating a street address, do so from the Household record and ensure the updated address is reflected for all household members
1. Go to the "Opportunities" related list and click "New Contact Donation"
1. Select `Individual Donation` as the **Record Type** for the new opportunity record
1. Click "Continue"
1. Enter donation details:
   1. **Opportunity Name** will automatically populate based on our naming conventions, but the date will need to be edited to reflect the date of donation
   1. **Account Name** should automatically populate with the donor name
   1. Enter the contact name in the **Primary Contact** field
   1. Enter the **Amount** of the employee's contribution (not including the employer match)
   1. For **Close Date**, enter the date of donation (not the distribution date)
   1. Select `Closed` as the **Stage**
   1. Leave **Type** blank
   1. Select `Unrestricted` as the **Donor Designation** unless a restriction is otherwise noted in the donation documentation, in which case select the appropriate restriction from the menu
   1. Enter `Employee Giving` as the **Primary Campaign Source**
   1. If indicated in the donation documentation, select **Anonymous Donation**
   1. Enter "Benevity disbursement ID ###" in the **Description** field (replacing ### with the actual disbursement ID), along with any donor comments from the disbursement report
   1. Enter Matching Gift Information on the original donation opportunity record
        1. Enter the name of the **Matching Gift Employer**
        1. Search for the corresponding **Matching Gift Account**
        1. Select `Submitted` as the **Matching Gift Status**
        1. Leave **Matching Gift** field blank; it will populate once the matching gift has been created and linked to the original gift
   1. Click "Save" to save and close the opportunity, or "Save & New" to enter another donation for the same donor, repeating from step 4

## Matching Gift
_Once the employee gift has been entered, any resulting employer match can be created and linked to the original gift._

1. Search for the organization making the matching gift using the global search box
1. Select the appropriate **Account** from the search results
    1. In some cases, there will be a specific account related to matching gifts; choose this account when available
    1. Review account information and update as needed
    1. Review **Matching Gift Information**
        1. Ensure **Matching Gift Company** box is checked for organizations that match employee giving
        1. If details are updated, select today’s date for **Matching Gift Info Updated**
1. Hover over the "Opportunities" related list link and click the "New Account Donation" button
1. Select `Matching Gifts` as the **Record Type** for the new opportunity record
1. Click "Continue"
1. Enter details for the matching gift
    1. **Opportunity Name** will automatically populate based on our naming conventions, but the date will need to be edited to reflect the distribution date
    1. **Account Name** should automatically populate with the donor name
    1. Enter the **Amount **of the employer match (not including the original donation)
    1. For **Close Date**, enter the distribution date, regardless of the original donation date
    1. Select `Unrestricted` as the **Donor Designation** unless a restriction is otherwise noted in the donation documentation, in which case select the appropriate restriction from the menu
    1. Enter "Benevity disbursement ID ###" in the **Description** field (replacing ### with the actual disbursement ID), along with any match notes from the disbursement report
    1. Enter `Matching Gifts` as the **Primary Campaign Source**
    1. Select `Closed` as the **Stage**
    1. Click "Save"
1. Click "Find Matched Gifts" to link the matched donation to the original donation
    1. Look through the list of potential matches for the original donation that is being matched
        1. If the gift is found, select the gift that resulted in the matching donation and continue to the next step
        1. If the gift is not found search for it using the following steps:
            1. Click "Find More Gifts"
            1. Enter the original donor in the **Account** field
            1. Click "Search"
            1. Select the original gifts that resulted in the matching donation
    1. Click "Save"
1. The original donation should now appear in the "Matched Gifts" related list, and the original donor should appear in the "Contact Roles" related list as a `Matched Donor`

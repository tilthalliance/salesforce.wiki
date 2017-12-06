# Gift Processing in Salesforce: Workplace Giving and Matching Gifts

_This guide outlines the steps to add workplace and matching gifts (such as those through Benevety) into Salesforce._

## Employee Gift
_Start by entering information for the original gift from the donation documentation. Do not include the amount for any employer matching._

1. Search for the donor who initiated the original gift using the global search field
2. Select the appropriate **Contact** from the search results
   1. Review contact information and update as needed
   2. If updating a street address, do so from the Household record and ensure the updated address is reflected for all household members
3. Go to the "Opportunities" related list and click "New Contact Donation"
4. Select `Individual Donation` as the **Record Type** for the new opportunity record
5. Click "Continue"
6. Enter donation details:
   1. **Opportunity Name** will automatically populate based on our naming conventions
   2. **Account Name** should automatically populate with the donor name
   3. Enter the contact name in the **Primary Contact** field
   4. Enter the **Amount** of the employee's contribution (not including the employermatch)
   5. For **Close Date**, enter the date of the gift distribution, regardless of the original donation date
   6. Select `Closed` as the **Stage**
   7. Select `Employee Deduction` as the chosen **Payment Type**
   8. Select `Unrestricted` as the **Donor Designation** unless a restriction is otherwise noted in the donation documentation, in which case select the appropriate restriction from the menu
   9. Enter `Employee Giving` as the **Primary Campaign Source**
   10. If indicated in the donation documentation, select **Anonymous Donation**
   11. Enter "Benevity disbursement ID ###" in the **Description** field (replacing ### with the actual disbursement ID)
   12. Enter Matching Gift Information on the original donation opportunity record
        1. Enter the name of the **Matching Gift Employer**
        1. Search for the corresponding **Matching Gift Account**
        1. **Matching Gift Status** and **Matching Gift** fields will populate once the matching gift has been created and linked to the original gift
   13. Click "Save" to save and close the opportunity, or "Save & New" to enter another donation for the same donor, repeating from step 5

## Matching Gift
_Once the employee gift has been entered, any resulting employer match can be created and linked to the original gift._

1. Search for the organization making the matching gift using the global search box
1. Select the appropriate **Account** from the search results
    1. In some cases, there will be a specific account related to matching gifts; choose this account when available
    1. Review account information and update as needed
    1. Review **Matching Gift Information**
        1. Ensure **Matching Gift Company** is selected for organizations that match employee giving
        1. If details are updated, select today’s date for **Matching Gift Info Updated**
1. Hover over the "Opportunities" related list link and click the "New Account Donation" button
1. Select `Matching Gifts` as the **Record Type** for the new opportunity record
1. Click "Continue"
1. Enter details for the matching gift
    1. **Opportunity Name** will automatically populate based on our naming conventions
    1. **Account Name** should automatically populate with the donor name
    1. Enter the **Amount **of the employer match (not including the original donation)
    1. For **Close Date**, enter the distribution date, regardless of the original donation date
    1. Select `Unrestricted` as the **Donor Designation** unless a restriction is otherwise noted in the donation documentation, in which case select the appropriate restriction from the menu
    1. Enter "Benevity disbursement ID ###" in the **Description** field (replacing ### with the actual disbursement ID)
    1. Enter `Matching Gifts` as the **Primary Campaign Source**
    1. Select `Closed` as the **Stage**
    1. Select `Transfer` as the chosen **Payment Type**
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

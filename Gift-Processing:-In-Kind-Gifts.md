# Gift Processing in Salesforce: In-Kind Gifts

_This guide outlines the process of entering in-kind donations into Salesforce. In-kind donations include all non-cash donations including food, personal property, or pro-bono services. Special gift processing procedures exist for stock transfers. As of this writing, gift certificates appear to be a gray area in terms of acknowledging as cash or in-kind contributions._

1. Search for the donor who initiated the original gift using the global search field
2. Select the appropriate **Account** (if a business donation) or **Contact** (if an individual donation) from the search results
   1. Review contact information and update as needed
   2. If updating a street address, do so from the Household record and ensure the updated address is reflected for all household members
3. Go to the "Opportunities" related list and click the "New Account Donation" button for business donations or "New Contact Donation" for individual donations
4. Select `In-Kind Gift` as the **Record Type** for the new opportunity record
5. Click "Continue"
6. Enter donation details:
   1. **Opportunity Name** will automatically populate based on our naming conventions
   2. **Account Name** should automatically populate with the donor name
   3. Enter the contact name in the **Primary Contact** field if applicable
   4. Leave the **Amount** blank (this will populate from Fair Market Value when saving)
   5. For **Close Date**, enter the date the gift was or is scheduled to be received
   6. Select `In-Kind Not Yet Received` as the **Stage** if the donor has pledged the gift but it has not yet been received, or `In-Kind Received` if the donation has been received
   7. If known, enter the **Fair Market Value** in US Dollars. If the value was based on the donor's assessment, check the box for **In-Kind Donor Declared Value**
   8. Select either `Goods` or `Services` as the **In-Kind Type**
   9. Enter a description of the contribution in the **In-Kind Description**
   10. Click "Save"

:trophy: 
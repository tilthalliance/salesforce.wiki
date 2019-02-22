# Gift Processing: Business Partnerships

_We use the "Business Partnerships" Opportunity Record Type to track gifts and sponsorship payments that come from a farm or business entity (as opposed to an individual). This guide outlines the process of entering business partnership Opportunities in Salesforce. Please pay special attention to the Account and Contact relationships to ensure the Opportunity is properly credited. See our guide on [Contacts and Accounts](https://github.com/tilthalliance/salesforce/wiki/Contacts-and-Accounts) for more information._

1. Search for the business that initiated the original gift using the global search field
1. Select the appropriate Account from the search results
1. Review primary contact and affiliation information and update as needed
1. Go to the "Opportunities" related list and click the "New Account Donation" button
1. Select `Business Partnerships` as the Record Type for the new Opportunity record
1. Click "Continue"
1. Enter donation details:
    * **Donation Information**
        * **Opportunity Name**: Enter a placeholder—this field will automatically update based on predefined naming conventions.
        	* If the name does not update after save, click the “Refresh Name” button in the upper right
        * **Account Name**: Search for and select the organization record
        * **Primary Contact**: Optionally, search for and select the record for the the primary contact person at the organization
        * **Amount**: The full dollar amount for the opportunity
        * **Close Date**: The date that the partnership has or is expected to be finalized
        * **Stage**: Select one of the following based on where the partnership currently stands:
        	* `Prospecting`: Tilth has identified the organization as a potential partner, but has not approached them with a proposal
        	* `Requested`: Tilth has made an initial proposal to the organization
        	* `Negotiation/Review`: The organization is actively reviewing the proposal, or Tilth is making a counter-offer based on their feedback
        	* `Denied`: The organization has decided not to partner with Tilth under the terms of this proposal
        	* `Closed`: The partnership has been finalized. Payment may or may not have been received yet
        * 	**Probability** will automatically update based on the selected Stage 
        * **Type**: Select from the following list the item that best describes this partnership
        	* `Sponsorship`: Unrestricted funding to support an event or activities—may include promotion of the organization as a deliverable, but distinct from “Advertising”
        	* `Underwriting`: Support meant to directly support program participants
	        * `Advertising`: A direct trade of funds in exchange for advertising at a fair-market rate
        	* `Exhibitor/Vendor`: Partnership involving physical presence at an event; may or may not include an opportunity for direct sales
        	* `Gift`: A tax-deductible donation to Tilth; does not have the deliverables that would be associated with a “Sponsorship”
        * **Donor Designation**: Largely a legacy field, but still used to note opportunities related to a fiscal sponsorship arrangement. For other restrictions, use GAU allocations
        * **Fiscal Sponsorship?** checkbox should automatically update if a fiscal sponsorship is selected as the Donor Designation
    * **Business Partnership Details** _The following are optional fields to help track the progress of a potential business partnership._
        * **Requested Amount**: The amount initially requested (as opposed to the amount received, which should be included in the Amount field, above)
        * **Qualified Date**: The date the organization was “qualified” by Tilth as a prospect for this partnership
        * **Ask Date**: The date a proposal was submitted to the organization for review
        * **Closed Lost Reason**: For proposals that have been denied, include a brief note on the reason (e.g. “Tilth does not meet organizations funding priories for the current year,” “All sponsorship decisions are made in Q1” or similar)
        * **Primary Campaign Source**: If the partnership is specific to a certain program or event, search for and select the corresponding campaign here (e.g. Farm Guide, May Edible Plant Sale, Tilth Conference)
        * **Description**: Include a brief note about the nature of the partnership
    * **Payment Information**
        * If payment has not yet been received when the opportunity stage is marked “Closed”, check the “Do Not Automatically Create Payment” checkbox to prevent Salesforce from automatically creating full payment for the opportunity.
        * Other fields in this section will update automatically based data from the related “Payment” object.
1. Create or edit Payment (as necessary)
    1. In the "Payments" related list, you will either see a payment that Salesforce created when the stage was marked "Closed", or a blank list that you can add payments to as received
        1. To edit an existing payment, click the down arrow next to the payment and select "Edit"
        1. To create a new payment, click the down arrow next to the list name and select "New"
    1. Enter/edit payment details:
        * **Opportunity** should be linked to the Opportunity record you were just viewing
        * Enter the full **Payment Amount** for the current payment (may be lower than the opportunity amount if there will be multiple payments)
        * Check the **Paid** checkbox if the payment has been received
        * Enter the date Tilth received payment as the **Payment Date**
        * If applicable, enter the check date as the **Scheduled Date**
        * Use **Custom Payment Field** if brief notes need to be made about a securities transfer, or the full check amount if necessary
        * Record the **Check/Reference Number** as applicable
        * Select the appropriate **Payment Method**
        * Do not check **Written Off** unless otherwise instructed
    1. Click save

## GAU Allocations
If any portion of the partnership represents restricted funding, click the “Manage Allocations” button to note the amount or percent of funding that should be restricted to specific program areas.
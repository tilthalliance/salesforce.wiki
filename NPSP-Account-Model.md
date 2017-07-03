# NPSP Account Model

The Salesforce NPSP offers several Account Models that define how data is stored and linked in each Salesforce instance. Tilth Alliance is using the legacy 1-to-1 Account Model, which uses an "invisible" Account record to connect Opportunities to the appropriate Contact. The  Household object is used to connect related Contacts, and the Affiliation object connects contacts with organization Accounts. _The Account that Salesforce associates with a Contact should not be altered by the end user._

## Household Account Model Migration
Salesforce views the 1-to-1 Account Model as a legacy model and recommends that users migrate to the Household Account Model in order to streamline data use and maintain compatibility with newly-developed tools.

## Additional Resources
<https://powerofus.force.com/articles/Resource/NPSP-What-is-an-Account-Model>
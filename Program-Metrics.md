**_This guide will review how to create and manage program metrics in Salesforce using the Campaign and Work Log objects, as well as creating notes for community benefit reporting._**

### Table of Contents
* [Tracking Program Metrics through Salesforce](https://github.com/tilthalliance/salesforce/wiki/Program-Metrics#tracking-program-metrics-through-salesforce)
* [Overview of Tilth Alliance Program Metrics](https://github.com/tilthalliance/salesforce/wiki/Program-Metrics#overview-of-tilth-alliance-program-metrics)
* [Creating a Campaign](https://github.com/tilthalliance/salesforce/wiki/Program-Metrics#creating-a-campaign)
* [Creating a Work Log](https://github.com/tilthalliance/salesforce/wiki/Program-Metrics#creating-a-work-log)
* [Community Benefit Reporting](https://github.com/tilthalliance/salesforce/wiki/Program-Metrics#community-benefit-reporting)

## Tracking Program Metrics through Salesforce

At its simplest, a Campaign in Salesforce is a list of people. Depending on the type of list, additional information can be noted, including revenue earned through a particular class, number of volunteer hours contributed through a work party, the location of a workshop, etc. Work Logs are a separate but related object, where additional, Tilth Alliance specific metrics can be tracked, including pounds of food harvested, number of meals served, and the number and type of plants planted.

The information that appears in a Campaign will depend on the Campaign Record Type. For program metrics, the record type might be:
* **Volunteer Campaign**: used to track volunteer metrics through the Volunteers for Salesforce App
* **Soapbox Registration**: used to track participation metrics for pre-registered events through integration with Soapbox
* **Outreach Events**: used to track participation metrics in events that are not pre-registered

## Overview of Tilth Alliance Program Metrics

Organization-wide metrics include (as applicable):
* Program Type
* Topics Covered
* Event Details:
  * Scheduled Time
  * Duration (hours)
  * Site/School (school, partner organization, etc.)
  * Program Location
* Participant Demographics:
  * Number of Participants
  * Audience Age
  * Youth Participants (and Youth Participation Hours)
  * Number of families receiving GFB (total and unduplicated)
* Program Impact:
  * Pounds of Food Harvested
  * Number of Meals Served
  * Number and Type of Plants Planted
  * Number of GFB distributed
  * Number of sites with GFB distribution
  * Spending with local farms

Data fields within an Outreach Event campaign (for topics covered and participation rates) and Work Logs (for program impact) correspond to each of the above, and with accurate and timely data entry, a report can easily be pulled to return a summary of metrics based on a specific time period, location, program type, etc.

In addition, other metrics are tracked specifically through Volunteer Campaigns and Soapbox Registration, including:
* Number of volunteers
* Volunteer hours
* Number of class registrants
* Number of class participants (how many people attended)
* Class revenue
* Scholarships granted _(not yet functional)_

## Creating a Campaign

A new campaign should be created for each outreach event, community meeting, or other public activity not otherwise captured in Salesforce through existing class registrations or volunteer shifts.

1. In Salesforce, click the "Campaigns" tab from the upper navigation menu
1. Check to see if the event has already been created by clicking "Recently Viewed" and selecting "Outreach Events" as the list view. This will show a list of all outreach events as well as date, status and location.
1. If the event does not already exist, click the "New" button to the upper right.
1. Select "Outreach Events" as the record type, then click "Next."
1. Fill in as much information as you have about the event:
    1. Campaign Name: A descriptive name for the event or activity.
    1. Active: Check box once the event has been confirmed.
    1. Topic(s) Covered: Select as many topics as applicable that the event covers (control+click to select multiple topics).
    1. Type: Select the option that best describes what type of event this represents.
    1. Status: Select the option that best describes the status of the event.
    1. Parent Campaign: Leave blank. This field may be used in the future to create hierarchy within campaigns.
    1. Start Date and Time
    1. End Date and Time
    1. Site/School: Lookup the account record for where the event took place.
    1. Location: This information will auto-populate with the location information from the associated site/school, or can be overridden with different location information.
    1. Description: A brief description about the event or activity. Include information that will be useful to future program managers in understanding the work that happened through this event.
    1. Review all information and click "Save."

## Creating a Work Log

Work Logs can be created from a Campaign object, Volunteer Shift, or independently from the Work Log tab in Salesforce. When creating a work log from a Campaign or Volunteer Shift, the log will automatically be associated with the corresponding event, and certain information (number of class participants, number of volunteers) will be pulled from the associated object. Each Work Log may be associated with one Campaign and/or one Volunteer Shift. Campaigns and Volunteer Shifts may have multiple Work Logs.

# Community Benefit Reporting

Hi Tom, do you have a way for us to track community partners/relationships  on salesforce? We have to submit a community benefit report to parks semi annually so tracking meetings with partners including dates and brief meeting bullets would be super helpful and I know your a salesforce magician! 
We can chat in person if that is easier for you.  I work in the desk directly adjacent to yours.
Thanks
Laura McGrath
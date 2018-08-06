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
* Program Impact:
  * Pounds of Food Harvested
  * Number of Meals Served
  * Number and Type of Plants Planted

Data fields within an Outreach Event campaign (for topics covered and participation rates) and Work Logs (for program impact) correspond to each of the above, and with accurate and timely data entry, a report can easily be pulled to return a summary of metrics based on a specific time period, location, program type, etc.

In addition, other metrics are tracked specifically through Volunteer Campaigns and Soapbox Registration, including:
* Number of volunteers
* Volunteer hours
* Number of class registrants
* Number of class participants (how many people attended)
* Class revenue
* Scholarships granted _(not yet functional)_

## Creating a Campaign

## Creating a Work Log

Work Logs can be created from a Campaign object, Volunteer Shift, or independently from the Work Log tab in Salesforce. When creating a work log from a Campaign or Volunteer Shift, the log will automatically be associated with the corresponding event, and certain information (number of class participants, number of volunteers) will be pulled from the associated object. Each Work Log may be associated with one Campaign and/or one Volunteer Shift. Campaigns and Volunteer Shifts may have multiple Work Logs.

# Community Benefit Reporting

Hi Tom, do you have a way for us to track community partners/relationships  on salesforce? We have to submit a community benefit report to parks semi annually so tracking meetings with partners including dates and brief meeting bullets would be super helpful and I know your a salesforce magician! 
We can chat in person if that is easier for you.  I work in the desk directly adjacent to yours.
Thanks
Laura McGrath
`Note: This guide may contain outdated or incomplete information. Please contact a Salesforce Administrator with any questions.`

# Volunteer Coordination in Salesforce

This guide documents how Tilth Alliance is currently using Saslesforce, and the Volunteers for Salesforce App, to manage volunteer positions and internships, communicate and track interested volunteers, and track volunteer and intern hours.

## Getting Started

The first time you try to log in on a new computer, Salesforce will send a verification code good for 24 hours to a Salesforce Administrator; please get in touch with them so they know to send you the code.

Once logged in, make sure you see the “Volunteers for Salesforce” header images in the top left. If you don’t click the blue oval button in the top righthand part of the screen and select “Volunteers” from the drop-down menu.

## Volunteer Applications

All contact info for a new volunteer is best captured in Salesforce through having them fill out their own volunteer application through the website. This is the ideal way to capture their contact info, profile, emergency contact info, background check details, and skills/interests. The application can be found at <http://seattletilth.nonprofitsoapbox.com/volunteer-registration-form>.

* As a rule, you should have your volunteers fill out this application instead of manually entering them into the system (unless you are doing Hours Data Entry, below).  
   * This cuts down on our own data entry, errors, has them provide us with relevant information, and opt-in to the Hold Harmless agreement
* After the individual fills out an application, they become a Lead. Converting a Lead (see below) to a Contact happens manually after they attend an orientation/sign up for a position, or show up to volunteer.
* Volunteers receive an automated confirmation email with Volunteer Orientation info and more.  We can set up an auto-response if they express interest in a certain program to include supplemental applications. Contact a Salesforce Administrator for additional information.

## Creating a new Volunteer Job

All current volunteer positions and internships should be listed in Salesforce.  If you do not notice a job that should be included, email the Volunteer Coordinator.

* All Internships have ”Intern” in the name to differentiate them from Volunteer Jobs
* All jobs except for events and “Group Work Parties” are Ongoing

## Converting a Lead

Converting a lead will happen a) after a volunteer orientation or b) after they have volunteered with your program. You can only enter in volunteer hours after they have been converted from a lead to a contact.

1. Go to the Lead’s profile
2. Click the “Convert Lead” button
3. On the Contact header, select “Create New…” on the drop-down menu. If a contact with the same name already exists in Salesforce, you will also have the option to “Merge with existing.” Please contact a Salesforce administrator if you notice a potential duplicate.
4. Click “Convert”

## Post-Volunteer Orientation

After someone attends an orientation, we change this new Lead to a Contact, update each contact’s profile as well as assign them to your programs in the system. Post-Orientation Process:

1. Go to Contact’s Profile
2. Select Orientation (e.g. GSC) and Orientation Date (e.g. 4/25/2012)
3. Check the Background Check box if the individual has passed their background check.


## Volunteer Orientation Contact Report

There is a report for all Volunteer Orientations you can access to communicate with people that signed up for your program at an Orientation to get them integrated, trained, scheduled, etc.  It’s best to communicate with Orientation attendees with this report soon after they attend, to get them incorporated.  This report is for the most recent Volunteer Orientation, it can be adjusted to pull all Orientation Contacts for the year.

1. Click on the “Reports” tab
2. Click on the “Volunteer/Intern Coordinator Reports” Folder
3. Click on “Volunteer Orientation Contacts”
4. Click “Export Details” to email your program’s Contacts out of an Excel list

## Tracking your active or inactive jobs

Our list of all current volunteer and internship opportunities, active and inactive, are in Salesforce.

When you fill a position, or have an open position, change its status:

1. Click on “Campaigns”, select your program/site
2. Scroll down to “Volunteer Jobs” and click on the relevant Job
3. You can also use the global search field to search for the Job name to find it
4. Check or uncheck the “Inactive” box accordingly
5. All “Group Work Party” positions should stay as inactive – this is a placeholder for any groups that come in to volunteer
6. Keep the 2-3 sentence “Description” field updated, this is used for outreach

## Assign Prospective Volunteer to your program or positions

This is important – it should generate the list you use to communicate with volunteers, create volunteer pools, and become part of tracking Volunteer Hours. If you meet someone on the street and want to add them to your program/email list before they come to an orientation, add them here. If you are interviewing a volunteer or intern for your program, you can add them as a Prospect here as well.

1. Go to the Campaign
2. Click on a Volunteer Job, under Volunteer Jobs
3. In Volunteer Hours, Hit the large New Volunteer Hours Button
  1. CONTACT: simply enter in their name and hit search (Bill Schmill)
    1. Note: If they are a Lead, they will not show up in this Hours search function.  If you can’t find your volunteer, try using the global search for their first or last name instead, to see if they are a Lead that needs to be converted.
  2. STATUS: Prospect
  3. START DATE: The day you enter them into the system
    1. Note: The END DATE automatically defaults to the same as the Start Date

You can also use a Volunteer Hours entry to track volunteers that have been trained, scheduled, etc. by changing their Hours Entry to “Confirmed”, allowing you to track two levels of participation in your program.

For a specific date:

- CONTACT:
- STATUS: Confirmed
- HOURS WORKED: Can leave blank or enter their potential hours
- STATUS: Confirmed
- START DATE
- END DATE

You can enter hours using the process above straight from a Volunteer’s Record as well:

1. Scroll down to Volunteer Hours
2. Click the “New Volunteer Hours” button
3. Enter as above

## Communicating with volunteers

Currently communication will be done using reports for most programs.  We can set up lists for the Veggie Crews or any other programs that are communicating via email with more static lists.

Communicating with a Report:

This will pull a list of all your volunteers and interns – basically anyone with a volunteer hours entry within your Campaign since a certain date (default is 1/01/2013)

1. Click “Reports”
2. Click “Email Lists and Veggie Crews”
3. Find the report, make any adjustments to pull the parameters (the date range may need to change)
4. Click “Export Details”, which will give you an excel sheet
5. You can also exclude interns or people from specific jobs from this.  You may also need to de-duplicate.

## Removing a Contact from communication

Based on the individual’s status and prior volunteering history, you must do one or more of the following

1. Go to their Profile and under “Campaign History”, click “Delete” for the corresponding program/site
2. If they have a “Prospect” Hours Entry, you can also delete this from their Volunteer Hours
3. If they wish to be removed from all Tilth Alliance communications in the future, be sure to check the “Email Opt Out” box on their profile.

## Shift management and sign-up

There is a “Shift” function for “Jobs” as well. “Hours” entries can be attached to these, and it can also be used to generate a calendar, your open slots, and more. Right now we are using this most heavily for events, and for the Children’s Garden as they have a regular schedule with slots to fill.

It is possible to have a public Sign-up page for your volunteers. Even if you have regular weekly volunteer shifts, maintaining this isn’t necessarily efficient, but talk to a Salesforce Administrator about setting this up if you are interested.

You could set up shifts for all your Jobs to manage and schedule volunteers internally.  This will also allow you to pull reports of who is signed up and use the “Shift Calendar” function.

For GSC Children’s Garden and PBI Children’s Ed Volunteer Sign-up Report

1. Click “Reports”
2. Click “Volunteer/Intern Coordinator Reports”
3. Click on either “GSC Children’s Garden Volunteer Signup” or “PBI Children’s Ed Volunteer Signup” for a list of upcoming volunteers

## Tracking Volunteer Hours for your program

This is very important and should be done on a monthly basis at least, if not twice a month. Gather volunteer and intern hours from your own tracking sheets, sign-in logs, etc.

### Adding volunteer hours individually:

1. Type the volunteer name in the global search field. If they don’t show up, try searching on just a last name or an email address to make sure you aren’t creating a duplicate. You can search for contacts by starting to type the person’s name, and using an asterisk \* as a wildcard extension. If they show up as a lead, convert them to a contact or if they are not yet in the system you can create a new contact (see directions on p. 1). If all you have is a name and no contact information, you can track hours using the Name Only Volunteer contact.
2. Open their contact record
3. If they signed in on one of our sheets that includes a waiver, make sure the “Liability” box in the record is checked
4. Scroll to the “Volunteer Hours” heading.
5. Hit the large New Volunteer Hours Button
  1. “CONTACT” should auto-fill in their name
  2. “VOLUNTEER JOB”. Enter the volunteer job name. If you don’t remember exactly what it is called, click the look-up button to the right.
  3. “VOLUNTEER SHIFT” -leave blank
  4. “STATUS”: Completed
  5. “NUMBER OF VOLUNTEERS”: Usually will be one. If you had a group volunteer and you only know the name of the group leader, you can use this field to enter the number of volunteers in the group.
  6. HOURS WORKED: The duration that they volunteered. For a group, only enter the duration of the work party, and Salesforce will automatically multiply by the number of volunteers in reports. So an hours entry for 10 people in “Number of Volunteers” would get 3 “Hours Worked”, not 30.
  7. START DATE (5/3/2011)
  8. END DATE (5/3/2011)
6. Repeat for each shift worked

If you want to enter hours for a date range for an intern/volunteer, this is possible.  It’s not ideal, but if you have (for example) an intern that hasn’t been tracking their hours specific to a date, you can enter them for a week or month.

- CONTACT
- STATUS: Completed
- HOURS WORKED: 30
- START DATE (1/1/2012)
- END DATE (1/30/2012)

If you have lots of hours/shifts to enter, don’t fret!  Use Mass Edit Volunteer Hours. This only works if your volunteer is already in the system as a “Contact” (not a Lead), so it is best to search for all of your contacts as described above to make sure they are all in the system first before proceeding.

1. Go to the your program Campaign
2. Click on a Volunteer Job under Volunteer Jobs
3. In Volunteer Hours, click the large “Mass Edit Volunteer Hours” Button
4. Enter their hours line by line as above – must be for a single date
5. Make sure you enter them as ”Complete”

### Where to track your hours

Make sure you are tracking hours under the proper jobs and positions. Ask a Salesforce Admin if you have any questions, or if you don’t see one of your volunteer jobs listed.

- Group Work Party, collects hours for a specific group of volunteers (ie, from Wells Fargo or Subway) at one of our sites. Not ongoing, drop-in or weekly work parties.
  - When entering Group Work Party Hours, make sure to enter in “Volunteer Organization” on their contact record for the business, company, etc. that they came to volunteer with
  - It’s also possible to do one hours entry for multiple volunteers, ie a school where we only have the name of the teach/group coordinator and not the individuals.
    - Change the “Number of Volunteers” field accordingly (ie, 10) – the “Hours Worked” should be only for the duration of the work party (ie, 3, not multiplied by the number of people there)  So an hours entry for 10 people in “Number of Volunteers” would get 3 “Hours Worked”, not 30.
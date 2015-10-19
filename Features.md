Scheduling
==========

Need an easy way for members to schedule when they will be on duty. The schedule should display a monthly calendar with who is on duty each day. Crew roles should be denoted. The calendar should reflect the status of each member at the time they signed up for the shift, which may be different from their current status.

Calendar admins should be able to mark a date as Out Of Service.

An `.ics` URL should be available through the API with HTTP authentication to allow members to subscribe to the calendar through external clients.

Membership Roster
=================

Accounts that have the permission to view the member roster should be able to see a list of all current members with the following basic information:

* Name
* Unit
* Graduation Year
* Phone
* Email
* Address
* Role(s)

The list should be filterable by name.

Accounts with permission to manage the roster should see all of this information for active as well as inactive members. There should be a clear visual distinction between active and inactive members.

Admins should be able to specify a particular date that they want to see a roster for, which would be computed based on the join and separation date for each member.

Admins should also be able to edit a member's info in-line; clicking on a row should change it to input fields.

Admins should also be able to create new member records from the roster page.

Member Details
==============

From the roster, admins can drill down into a particular member's record. There, they can see/change the following information, in addition to the information on the roster:

* Campus box
* Join date
* Separation date
* Life Member
* Role history, with the ability to add and remove roles as well as change the start and end dates
* List of certifications
* List of service credits
* Associated account summary
* Associated applicant summary

Account List
============

Users with the account administration permission should be able to see a list of all system accounts, with the following info:

* Username
* Last login date
* Associated person name, if applicable

The list should be filterable by username/person name.

There should be a button to create a new account.

In an adjacent pane, there should be an account details view that has the following additional information:

* Audit trail (logins, password change requests, password changes, permission grants/revocations)
* Username (editable)
* Reset password button (sends the user a new temporary password to their email)
* Grant/revoke permissions via checkboxes
* Enable/disable account
* Delete account

Configure Roles
===============

Need a simple interface to add/rename roles. People can have zero to many roles. Roles will have start/end dates, so a person should never have a role completely removed, unless it was added by accident.

Default roles:

* Training Corps
* Probationary
* General Member
* Driver
* Crew Chief
* Captain
* Lieutenant
* President
* Secretary
* Treasurer
* Technology Officer
* Infection Control Officer
* Supply Manager
* Recording Secretary
* Social Coordinator
* Medical Director
* Advisor
* Driver Trainee
* Crew Chief Trainee

Configure Certifications
========================

Certifications get associated with a Person, not a Member.

Add/rename/remove certification types. By default:

* CPR
* EMT
* EVOC
* CEVO
* Driver's License
* Epi-Pen
* IS100
* IS200
* IS700
* IS800
* NREMT
* TB Test
* Hep-B vaccination

Applications
============


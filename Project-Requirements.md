## Cohort View
View a list of associates that belong to a cohort.

We should be able to see the following on a per associate basis:

- Status
  Are they currently in training, staging, selected by the client, or released from the program?
- Name
   Their first and last name, with an optional alias/nickname
- Voucher
  The Voucher they have been assigned. Each associate may have multiple vouchers.
  There are many types of vouchers, there should be a way to denote what type of voucher was assigned.
- Current certification status
  Certified, Pending, Ineligible. If ineligible the date they will be eligible by. Each associate may have multiple certs.
- Attempts
  How many attempts have they made, how many do they have remaining per certification.

Ability to sort by:

- First Name
- Last Name
- Certification
- Status
- Certification Status

Filter by the following:

- Status
- Certification
- Certification Status
<br/>

## Staging View
We should be able to see the following on a per associate basis:

- Status
  Are they currently in training, staging, selected by the client, or released from the program?
  The view should default to seeing the associates in staging
- Name
  Their first and last name, with an optional alias/nickname
- Voucher
  The Voucher they have been assigned. Each associate may have multiple vouchers.
  There are many types of vouchers, there should be a way to denote what type of voucher was assigned.
- Current certification status
  Certified, Pending, Ineligible. If ineligible the date they will be eligible by. Each associate may have multiple certs.
- Attempts
  How many attempts have they made, how many do they have remaining per certification.

Ability to sort by:

- First Name
- Last Name
- Certification
- Status
- Certification Status

Filter by the following:

- Status
- Certification
- Certification Status
<br/>

## Data Visualization
Leveraging the D3 chart library:

At-a-glance understanding data:
- Cohort by Cohort basis 
- Global version that showcases across all time

Filter based on:
- month(s)
- year(s)
- curricula
- other factors (?)
<br/>

## Experience Site - Certification Achievement
Associate logging into the site needs to be able to denote their current achievement status:
- Achieved
   * Needs to take in the date achieved
- Failed
   * Needs to take in the date failed
- Pending
   * Needs to take in the date it is scheduled

Whenever an attempt is recorded:
- Enter related topic scores
- Give overall score based on topic scores

**Associates should only be able to review their own exams**:
- By overall
- By topics
<br/>

## Experience Site - Voucher Delivery
When an associate is assigned a voucher:
- See assigned vouchers
- Filter between voucher types
- Optional attempt date for when it should be completed by
- Expiration Date
- Associate should receive an email notification
<br/>

## Voucher Assignment - Experience & Internal LWC
Cohort View:
- Assign button to associates that will deliver the voucher to the associate
- This button will allow the trainer to set a due date as well
- Must be a way to select one, many, or all of the associates and have due date set at the same time
- Once delivered, button should be deactivated, replaced with a "Delivery" text, once associate uses it, it should say used

Experience Site:
- Show the voucher code once the trainer has assigned it

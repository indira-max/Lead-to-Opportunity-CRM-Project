# Salesforce Lead to Opportunity CRM
## 1. Project Overview
This project is a hands-on Salesforce Administration project developed using Sales Cloud. It focuses on managing the sales process, starting from lead creation and qualification through opportunity management and closure.

## 2. Project Environment
The application was developed and tested in a Salesforce Trailhead Playground using Salesforce Lightning Experience.

## 3. Salesforce Features Implemented
## Lead Management
### Lead Configuration
- Created custom Lead fields, including Product Interest, Budget, Lead Score and Follow-Up Date.
- Configured Compact Layouts, Dynamic Forms, Actions, and formula fields.
### Web-to-Lead Integration
- Enabled Web-to-Lead and created a customized external HTML form integrated with Salesforce to capture prospective customer enquiries as Lead records.
- Tested the form submission and verified successful Lead creation in Salesforce.
### Lead Automation and Email Notifications
- Configured Lead Assignment Rules to route leads to queues based on Lead Source.
- Created a Lead Auto-Response Rule to acknowledge incoming leads.
- Created email templates for lead creation and qualification notifications.
  - Welcome Email: Sends a welcome email when a new Lead is created.
  - Lead Qualified Email: Notifies the customer when their Lead is qualified.
### Lead Conversion and Data Management
- Configured Lead Conversion to convert qualified leads into Accounts, Contacts, and Opportunities.
- Implemented Lead List Views to organize and filter leads.
- Implemented a Lead Scoping Rule.
### Lead Validation Rules
- Configured validation rules to enforce data quality and ensure required information is captured during Lead creation and updates.
#### Validation Scenarios
- Budget Required for Hot Leads: Requires a Budget value for Hot-rated Leads.
- Follow-Up Date Required: Requires a Follow-Up Date for Leads with Working status.
- Phone Required: Ensures a Phone number is provided when creating or updating a Lead.
### Opportunity Management
### Opportunity Configuration
- Created Enterprise Sales and SMB Sales Opportunity Record Types.
- Configured Sales Processes for different sales categories.
- Implemented Enterprise Sales Path and SMB Sales Path to guide users through sales stages.
- Created Compact Layouts, Dynamic Forms, and Actions.
### Opportunity Validation Rules
- Configured validation rules to enforce opportunity business requirements.
#### Validation Scenarios
- Close Date cannot be in the past.
- Competitor Field is required for Enterprise Sales Opportunities.
- Select a Lost Reason before closing the Opportunity.
- Enter the Next Step before moving to Negotiation.
- Amount is required before an Opportunity can be marked Closed Won.
- Opportunity Amount is required before moving to Proposal.
### Approval Process
- Implemented a Discount Approval Process on Opportunity.
- Configured two approval steps.
   - 10%–20% Discount: Routed to the Sales Manager for approval.
   - Above 20% Discount: Routed to the Sales Director for approval.
- Configured Final Approval Actions:
  - Locked the Opportunity record after approval.
  - Updated the Approval Status field.
- Configured Final Rejection Actions:
  - Unlocked the Opportunity record after rejection.
  - Sent an email alert notifying that the discount was rejected.
### Email Template and Automation
- Created email templates for Opportunity-related notifications.
- Configured email automation to send notifications using these templates.
### Email Notifications Configured
- Opportunity Creation Email – Notifies the customer when a new Opportunity is created.
- Opportunity Closed Won Email – Notifies the customer when the Opportunity is successfully won.
- Opportunity Closed Lost Email – Notifies the customer when the Opportunity is lost.
## Duplicate Management
- Created Matching Rules for Accounts, Leads, and Contacts.
- Configured Duplicate Rules to identify duplicate records.
- Tested duplicate record identification using matching criteria.
## Security and Access Management
### Users and Roles
- Created Salesforce users and assigned them appropriate roles.
- Created a Role Hierarchy consisting of Sales Director, Sales Manager, and Sales Representative.
- Assigned users to their respective roles.
- Established the organizational reporting structure.
### Profiles and Field-Level Security (FLS)
- Configured a custom Profile for sales users.
- Configured Field-Level Security on the Lead object, setting the Budget and Rating fields as Visible and Read Only.
- Configured field permissions to control field visibility and edit access.
### Organization-Wide Defaults (OWD)
- Configured OWD for Leads, Accounts, and Opportunities as Private to establish baseline record-level access.
### Sharing Rules
- Configured Opportunity Sharing Rules to extend record access to the appropriate group based on sharing criteria.
### Flow Automation
- Implemented Salesforce Record-Triggered Flows to automate Lead and Opportunity processes:
  - Lead Auto-Qualification Flow – Automatically qualifies leads based on configured lead score and status criteria.
  - Lead Follow-Up Automation Flow – Automates lead follow-up activities based on configured conditions.
  - Inactive Opportunity Reminder Flow – Identifies inactive opportunities and sends reminder notifications.
  - Opportunity Stage Automation Flow – Automates actions based on Opportunity stage changes.
  - Opportunity Closed-Won Flow – Automates actions when an Opportunity is marked Closed Won.
### Reports and Analytics
- Created Salesforce reports to analyse lead conversion, lead sources, opportunity pipeline, sales performance and discount approvals.
### Reports Created
- Discount Approval Queue – Displays opportunities requiring discount approval review.
- Lead Conversion Report – Analyses lead conversion results.
- Lead Source Analysis – Evaluates leads generated from different sources.
- Opportunities Closing This Month – Tracks opportunities with upcoming close dates.
- Opportunity Aging Report – Identifies opportunities that have remained open over time.
- Opportunity Pipeline by Stage – Provides visibility into opportunities across sales stages.
- Sales Performance by Opportunity Owner – Analyses opportunity performance by owner.
- Won vs Lost Analysis – Compares successfully closed and lost opportunities.
#### Dashboards and Analytics
- Created a Salesforce dashboard to provide a consolidated view of lead generation, lead conversion, opportunity pipeline, sales performance and discount approvals.
### Lead-to-Opportunity Sales Performance Dashboard
#### Dashboard Components
- Lead Source Analysis
- Lead Conversion Report
- Sales Performance by Opportunity Owner
- Opportunities Closing This Month
- Opportunity Aging Report
- Won vs Lost Analysis
- Opportunity Pipeline by Stage
- Discount Approval Queue




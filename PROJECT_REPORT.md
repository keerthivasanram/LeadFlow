# LeadFlow · Lead intake and campaign management

LeadFlow helps sales and marketing teams manage enquiries that arrive through several channels. The main operational problem is keeping a single contact history when the same person responds more than once, while respecting the channels they have opted out of.

## A prospect submits two enquiries

1. A new enquiry arrives with contact details and source information. The intake service looks for an existing lead within the account using identifiers such as a Meta lead ID, email or normalized phone number.
2. If a match exists, the service updates the existing record and logs a duplicate merge. For a new lead, scoring helps determine whether automatic assignment should run. Low-priority leads can remain unassigned.
3. A campaign operator selects an audience. The email and WhatsApp filters check the relevant contact field and channel-specific opt-out flag before selecting recipients.

## Why the contact history matters

A second enquiry can show renewed interest. Treating it as a new person can split the conversation between representatives. The merge activity preserves evidence of the repeat enquiry. Consent needs separate attention because a new explicit consent event can change stored preferences.

## Suggested demo

In an isolated account, submit two fictional enquiries with the same contact details. Check the lead count, activity history and owner. Set an email opt-out and inspect the email audience without sending a message. Repeat for WhatsApp.

## Scope and limitations

Audience selection and provider delivery are separate steps. Confirm channel permissions, consent handling and provider responses before running a real campaign. No live message is needed for this walkthrough.

## Explore the implementation

- [Lead matching and assignment](backend/services/leadIngest.js)
- [Audience selection](backend/services/campaignSend.js)
- [Campaign tests](backend/tests/campaigns.test.js)

[Return to the README](README.md)

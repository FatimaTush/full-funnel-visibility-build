# System logic

## Flow

MailerLite (free audit email) -> Calendly (discovery call booking) -> Zapier (Calendly to HubSpot Zap) -> HubSpot (contact, deal, pipeline) -> Google Sheets (export and reporting).

## The Zap

Name: Calendly-HubSpot. Status: Draft, switched off.

1. Calendly: Invitee Created or Rescheduled
2. HubSpot: Create or Update Contact
3. HubSpot: Create Deal
4. HubSpot: Create Associations

Step 4 exists because the deal and contact are created in separate steps and need linking afterwards. The 20 imported deals were linked to contacts by hand, because the CSV import created no associations (the import log shows no new associations).

## What the evidence shows

- The Zap editor shows all 4 steps configured (assets/zapier-draft-4-steps.png).
- HubSpot shows one deal created by the Zapier integration on July 14, 2026 (assets/hubspot-record-source-zapier.png).
- Zap run history is empty. It was not published and has no logged live runs.

## Pipeline

Seven deal stages: Discovery Call Booked, No-Show / Rescheduled, Call Completed - Qualifying, Proposal Sent, Negotiation, Closed Won, Closed Lost. 21 deals sat across them in the July 2026 export.

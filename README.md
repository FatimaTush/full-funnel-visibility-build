# Full-Funnel Visibility Build

A practice-data demo of a lead-to-deal funnel: MailerLite for capture, Calendly for booking, Zapier to push bookings into HubSpot, HubSpot for the pipeline, and Google Sheets for reporting.

## Read this first

This is a demo build. The 20 contacts and deals imported into HubSpot are practice records, not client data, and the dollar amounts are practice figures. One more deal was created by the Zapier integration on July 14, 2026 (HubSpot shows its record source as Integration, detail Zapier). Screenshots are from July 2026. The HubSpot pipeline has been reworked since then, so stage names in the live account no longer match the images.

## What it does

1. MailerLite delivers a free audit email to new subscribers.
2. Calendly books discovery calls.
3. A 4-step Zap (Calendly trigger, Create or Update Contact, Create Deal, Create Associations) is built to turn each booking into a HubSpot contact and deal.
4. HubSpot holds the deals in a 7-stage pipeline: Discovery Call Booked, No-Show / Rescheduled, Call Completed - Qualifying, Proposal Sent, Negotiation, Closed Won, Closed Lost.
5. A Google Sheet reads an export of those deals and reports stage distribution, pipeline value, win rate, cycle time and discovery call show-up.

## Results from the practice dataset (July 2026 export)

| Stage | Deals | Value |
|---|---|---|
| Discovery Call Booked | 5 | $6,500 |
| No-Show / Rescheduled | 2 | $4,200 |
| Call Completed - Qualifying | 3 | $4,700 |
| Proposal Sent | 3 | $9,300 |
| Negotiation | 2 | $5,700 |
| Closed Won | 3 | $9,000 |
| Closed Lost | 3 | $4,700 |
| Total | 21 | $44,100 |

Win rate: 50% (3 won, 3 lost). Average cycle time for Closed Lost deals: 8.2 days.

## What this does not show

- The Zapier automation is a draft. It is not published, so it does not run on new bookings.
- No Closed Won cycle time. See docs/data-integrity-note.md.
- No stage-by-stage funnel history. The sheet is a snapshot of where deals sit now, because HubSpot's time-in-stage tracking needs a paid tier this account does not have.
- No real revenue. Every amount is practice data.

## Known limits

- The sheet reads a pasted export, not a live HubSpot connection. Its formulas cover rows 2 to 22 only and need extending when deals are added.
- The show-up rate (90.5%) divides over all 21 deals, including 5 still at Discovery Call Booked whose calls have not happened. Counting only deals past that stage gives 14 of 16, or 87.5%.
- The Is Closed and Close Date Is Estimated columns are typed values from the export, not formulas.
- Create dates on three deals changed in HubSpot after the July export. See the data note.

## Files

- docs/system-logic.md: how the pieces connect
- docs/sheets-formulas.md: every formula in the reporting sheet
- docs/data-integrity-note.md: the cycle-time decision
- assets/: screenshots, with names covered

# Reporting rule: cycle time is only reported where the create date can be verified

Cycle time is reported only where the create date matches the original import record. That holds for the three Closed Lost deals, which average 8.2 days. It does not hold for the three Closed Won deals, so no Closed Won cycle time is reported.

In the July export, those three deals carried the bulk import timestamp, which produced negative cycle times (-10.8, -23.8 and -31.8 days). When I rechecked the same records in HubSpot, their create dates had changed, and I found no change history in this account to explain it. Without a verifiable date, a number would look precise and mean nothing, so I left it out and documented why.

The sheet shows "N/A - see note below" for Closed Won and for all closed deals combined.

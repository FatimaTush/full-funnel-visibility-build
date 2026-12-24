# Sheet formulas

Workbook: three tabs (Raw Data, Funnel Summary, Cycle Time & Show-Up). Ranges stop at row 22.

## Funnel Summary

Deal count per stage (B5, same pattern down to B11):
```
=COUNTIF('Raw Data'!$C$2:$C$22,A5)
```
Pipeline value per stage (D5 to D11):
```
=SUMIFS('Raw Data'!$F$2:$F$22,'Raw Data'!$C$2:$C$22,A5)
```
Share of total deals (C5 to C11):
```
=IF($B$12=0,0,B5/$B$12)
```
Totals (row 12): `=SUM(B5:B11)`, `=SUM(C5:C11)`, `=SUM(D5:D11)`

Closed counts (B14, B15):
```
=COUNTIF('Raw Data'!$C$2:$C$22,"Closed Won")
=COUNTIF('Raw Data'!$C$2:$C$22,"Closed Lost")
```
Win rate (B16):
```
=IF((B14+B15)=0,0,B14/(B14+B15))
```

## Raw Data

Cycle time in days (J2, copied down):
```
=IF(H2="Yes",E2-D2,"")
```
Columns H (Is Closed) and I (Close Date Is Estimated) are typed values, not formulas.

## Cycle Time & Show-Up

Closed Lost average (B5):
```
=IFERROR(AVERAGEIF('Raw Data'!$C$2:$C$22,"Closed Lost",'Raw Data'!$J$2:$J$22),"")
```
Closed Won and all-closed averages (B4, B6) are typed text: "N/A - see note below".

Deals that reached a discovery call stage (B11) adds up all seven stages, so it returns every deal:
```
=COUNTIFS('Raw Data'!$C$2:$C$22,"Discovery Call Booked")+COUNTIFS('Raw Data'!$C$2:$C$22,"No-Show / Rescheduled")+COUNTIFS('Raw Data'!$C$2:$C$22,"Call Completed - Qualifying")+COUNTIFS('Raw Data'!$C$2:$C$22,"Proposal Sent")+COUNTIFS('Raw Data'!$C$2:$C$22,"Negotiation")+COUNTIFS('Raw Data'!$C$2:$C$22,"Closed Won")+COUNTIFS('Raw Data'!$C$2:$C$22,"Closed Lost")
```
No-show count (B12):
```
=COUNTIF('Raw Data'!$C$2:$C$22,"No-Show / Rescheduled")
```
Show-up rate (B13):
```
=IF(B11=0,0,(B11-B12)/B11)
```
Note: because B11 includes deals still at Discovery Call Booked, this is a rough proxy, not a measured show-up rate.

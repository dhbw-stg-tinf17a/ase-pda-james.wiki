# Anforderungen
| Information  | Parameter  | Beispiel Ergebnis  |  Antragstellender |  Endpoint |
|---|---|---|---|---|
| Zeit bis zum Nächsten Termin (optional nur heute)  | - | ```{timeUntilNextEvent:45}```  | Stefan  |   |
| Start des ersten Events | Timespan of Interest (minTime-maxTime) | `{startTime: DateObj}` | Oliver |   |
|  Checken ob in einem Timeslot ein Event stattfindet (nur Busy reicht) für Vorlesungskalendar |  Timespan of Interest (minTime-maxTime), KalendarID | true,false/[]  | Melanie | 
| Busy Zeiten in einem Interval wiedergeben |  intervalStart, intervalStop (gerne nur Uhrzeit und soll automatisch auf heute bezogen sein) | array mit events die jeweils start, end und sowas wie einen title haben | Bengin | |

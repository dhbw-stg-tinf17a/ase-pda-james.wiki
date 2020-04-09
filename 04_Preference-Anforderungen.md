Bitte hier die Präferenzen angeben. Sollten bereits Eure Präferenzen in einem anderen Use Case erwähnt worden sein, **bitte trotzdem erwähnen und gleiche Schreibweise übernehmen**

---

### Diese Präferenzen setzt der Nutzer für den Use Case:
**To-Do**  

**Essen**

**Lernen**

**Muss los**  
* `homeAddr`: Adresse zuhause
* `uni`: Universität oder Hochschule
* `commute`: Transportmittel (Auto, Laufen, Rad, ÖPNV)
* `lecutureCal`: Vorlesungskalender

**Abwesend**
* `homeAddr`: Adresse zuhause
* `lecutureCal`: Vorlesungskalender
* `secretaryMail`: Addresse vom Sekretariat
### Diese Präferenzen werden implizit gesetzt (bspw. für bessere Anwendungsperformance), unter welchen Umständen, und wie
**To-Do**

**Essen**

**Lernen**

**Muss los**
* `uniAddr`: Adresse der Universität oder Hochschule (über Google Places API und Buttons)
* `homeStopId`: ID der nächsten Haltestelle zuhause (wenn `commute` auf ÖPNV gesetzt wird, über VVS API und Buttons)
* `uniStopId`: ID der nächsten Haltestelle Uni/Hochschule (wenn `commute` auf ÖPNV gesetzt wird, über VVS API und Buttons)
* `lectureCalId`: ID des Vorlesungskalenders (über Google Kalender API und Buttons); 

**Abwesend**
* `homeAddr`: Adresse als String lat, long z.B "48.805960, 9.234850"
* `lecutureCal`: ID des Vorlesungskalenders (über Google Kalender API und Buttons); 
* `secretaryMail`: Mailaddresse vom Sekretariat
### Diese Präferenzen müssen im Setup gesetzt werden
**To-Do**

**Essen**

**Lernen**

**Muss los**
* alle o.g.

**Abwesend**
* alle o.g

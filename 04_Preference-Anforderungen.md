Bitte hier die Präferenzen angeben. Sollten bereits Eure Präferenzen in einem anderen Use Case erwähnt worden sein, **bitte trotzdem erwähnen und gleiche Schreibweise übernehmen**

---

### Diese Präferenzen setzt der Nutzer für den Use Case:
**Tasks**  
* `ms_todo_folder_id`: Folder_id in ToDo damit die richtige "ToDo-Liste" benutzt wird
* `ms_task_id`: Wenn der Nutzer nach seiner Nächsten aufgabe gefragt hat, wird die id gespeichert um nach Erledigung das Todo Element löschen zu können, falls der Nutzer das möchte

**Essen**

**Lernen**
* `homeAddr`: Adresse zuhause
* `lecutureCal`: Vorlesungskalender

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
**Tasks**
* `chat_id_ms_todo`: die telegram chat_id vom user (wird automatisch ohne Nutzereingabe gespeichert)
* `ms_todo_token`: oauth_token für ToDo
* `ms_todo_refresh_token`: refresh_token um neue oauth_token zu bekommen wenn der alte abgelaufen ist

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

* `google_auth_tokens`: für Google oAuth2 (s. rest.js)

**Tasks**
* Keine
**Essen**

**Lernen**
* `homeAddr`: Adresse als String lat, long z.B "48.805960, 9.234850"
* `lecutureCal`: ID des Vorlesungskalenders (über Google Kalender API und Buttons); 
* `emailAddress`: Email-Adresse des Nutzers
**Muss los**
* alle o.g.

**Abwesend**
* alle o.g

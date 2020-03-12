Wo soll ich heute Essen?
Der Use Case soll einem eine Nachricht schicken, wo man heute Essen kann und wann man los muss

## Services
### Präferenzen
* Checkt welches Transportmittel bevorzugt wird
=> transport_method in Google Maps
* Checkt wie lang man zum Essen braucht
* Vegan/Vegetarisch/Alles
* Checkt was man isst

### VVS
* Checkt die Bahnen die genommen werden können um zur Mensa zu kommen
### Google Maps
* Checkt Weg zur Bahn und Weg von Bahn zur Mensa
### Kalender
* Checkt Vorlesungsplan um zu sagen so viel Zeit hat
### Places 
* Such Restaurants

### Ablauf (WIP):
U: "Ich möchte Essen"

B: "Wie lange möchtest du Essen" -> Preferences? Calendar?

B: "Deine nächste Vorlesung beginnt um x Uhr - du hast y Minuten Zeit zum Essen"  -> Calendar

B: "Was möchtest du Essen?" -> Preferences vorschlagen

B: "Wie möchtest du dort hin kommen?" Auto|VVS -> gmaps travel method implementieren

B: Streckenbeschreibung: Maps Link | VVS
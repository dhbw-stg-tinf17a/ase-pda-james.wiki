# Beschreibung
Der User kann mit Hilfe dieses Use Cases Termine zum Lernen erstellen.

# Angefragte APIs
* Springer: Artikel und Bücher zu einem Stichwort finden
* Google Places: Bibliotheken finden
* Google Calendar: freie Timeslots finden, Termin anlegen
* Preferences: bevorzugte Bibliothek finden

# Ablauf
U: "Ich will lernen."

B: "Ich checke ab, wann du die demnächst Zeit hast."

B: "Wähle einen freien Zeitraum."

B: Zeigt freie Timeslots an, die länger als 90 Minuten sind (als Inline Buttons).

U: Wählt Timeslot aus.

B: "Möchtest du in deiner Lieblingsbibliothek lernen?"

B: Zeigt Ja/Nein als Inline Buttons.

U: Wählt aus.

B: Falls ja => erstelle Termin und schicke Link in den Chat. Falls nein => Zeige Bibliotheken als Inline Buttons an.

U: wählt aus.

Fertig.
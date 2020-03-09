**Beschreibung**:  
Der User kann mit Hilfe dieses Use Cases erfragen, wann und wie dieser zur Uni muss.

**Angefragte APIs**:  
- VVS: Öffentliche Verkehrsmittel für die Route von Zuhause bis zur Uni
- Google Maps: Navigation von Zuhause zur ersten Station, zwischen Stationen und von der letzten Station zur Uni
- Google Calendar: Uni-Beginn auf Basis des hinterlegten Vorlesungsplans
- Preferences: bevorzugte Transportmittel, Adresse zuhause, Adresse Uni (bevorzugte Starthaltestelle, bevorzugte ÖPNV-Optionen)
- Locations: Position des Nutzers für die entsprechende Navigation

**Ablauf** (`WiP)`:  
U: "Wann muss ich zur Uni los?"  
B: "Lass mich mal schauen, wann Du heute Uni hast"  
B: "Deine erste Vorlesung beginnt um [Uhrzeit]. Möchtest Du, wie immer, mit [dem Auto/dem Fahrrad/öffentlichen Verkehrsmitteln] fahren"  
U: wählt aus.  
B: wenn ja: `break` | wenn nein: "Okay, hier sind deine Fahrtmöglichkeiten."  
B:`break`| wenn nein: zeigt Verkehrsmittel als Inline-Buttons an.  
B: "Du musst um [Uhrzeit] los. [Routenzusammenfassung]"  
B (zuhause, zwischen Haltestellen, an der Endhaltestelle): Diese Google Maps-Navigation zeigt dir, wie du zu [nächste Position] kommst.  

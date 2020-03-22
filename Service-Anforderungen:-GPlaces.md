# Anforderungen
| Information  | Parameter  | Beispiel Ergebnis  |  Antragstellender |  Endpoint |
|---|---|---|---|---|
| Restaurants in der Nähe | Location sobald implementiert  | ```[{name:"Döner", Location: "<GoogleLocationID"},... ca 3x]```  |  Stefan |   |
| Adresse eines POI  | Name des POI | `{poi: "DHBW Stuttgart, addresses: [{street: "Rotebühlplatz", no: "41", zip: 701.., city: "Stuttgart"}] # (Array, da es möglicherweise mehrere Ergebnisse geben könnte, an dieser Stelle nach Nähe sortieren, wenn Location vom Device abgegriffen werden kann}` | Oliver |   |
| 3 Bibliotheken in der Nähe + Öffnungszeiten finden  | "Bibliothek"  | `[{poi: "Bibliothek A", address: "XXX", open: { monday: { start: "XXX", end: "YYY"}, tuesday: {...}}}, {...}]`  | Erik |   |

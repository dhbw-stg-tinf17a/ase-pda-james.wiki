- [**Dokumentation**](http://data.linz.gv.at/katalog/linz_ag/linz_ag_linien/fahrplan/LINZ_AG_Linien_Schnitstelle_EFA_v7_Echtzeit.pdf)
- API-URL Fahrplanauskunft: http://efastatic.vvs.de/vvs/XML_TRIP_REQUEST2
- API-URL Abfahrsauskunft: http://efastatic.vvs.de/vvs/XML_DM_REQUEST
- API-URL Haltestellenauskunft: http://efastatic.vvs.de/vvs/XML_STOPFINDER_REQUEST

---

**Typ**: HTTP-API, Request-Parameter in URL | Format: `param=value`(Trennung mit `&`)


## Endpoints für den API-Service
```javascript
getStopId(input)
```
**Parameter**: `input` (String, Bezeichnung einer geografischen Position im Großraum Stuttgart)  
**Return**: `validPoints` (`[Object]`, passende Namen zur Eingabe samt ID)
```javascript
validPoints = [
  {
    stopId: // ID der Position (d.h. der Halstestelle)
    stopName: // Name der Position (d.h. der Haltestelle)
  },
  { // ...
  }, // ...
]
```
---
```javascript
getTrips(originId, destinationId, date, time, isDepTime)
```
**Parameter**: 
- `originId` (Number, ID der Start-Position, zu ermitteln über `getStopId(...)`)
- `destinationId` (Number, ID der Ziel-Position, zu ermitteln über `getStopId(...)`)
- `date` (Number, Datum, vorzugsweise default "heute", Format `YYYYMMDD`)
- `time` (Number, Uhrzeit, vorzugsweise default "jetzt", Format `HHMM`)
- `isDepTime` (Boolean, `true` wenn angegebene(s) Datum/Zeit Abfahrtszeit ist, `false` wenn Ankunftszeit)
**Return**: `trips` (`[Object]`, mögliche Routen)

`WiP`: **gewünschter Return**: `legs` (`[Object]`, )
```javascript
trips = [
  {
    start: {
      id: // Number,
      name: // String,
      date: // DateObject,
      time: // TimeObject
    },
    end: {
      id: // Number,
      name: // String,
      date: // DateObject,
      time: // TimeObject
    }
    mode: {
      type: // String,
      code: // String,
      destination: // String
    },
  },
  { // ...
  }, // ...
]
```

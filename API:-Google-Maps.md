[Developer Documentation](https://developers.google.com/maps/documentation/distance-matrix/intro)
## Beispiel
### Query
```
https://maps.googleapis.com/maps/api/distancematrix/json?origins=DHBW+Stuttgart+Stadtmitte&destinations=Gerber+Stuttgart&mode=bicycling&language=fr-FR&key=<API-Key>
```

### Result
```json
{
   "destination_addresses" : [ "Sophienstraße 21, 70178 Stuttgart, Allemagne" ],
   "origin_addresses" : [ "Friedrichstraße 14, 70174 Stuttgart, Allemagne" ],
   "rows" : [
      {
         "elements" : [
            {
               "distance" : {
                  "text" : "1,4 km",
                  "value" : 1431
               },
               "duration" : {
                  "text" : "5 minutes",
                  "value" : 298
               },
               "status" : "OK"
            }
         ]
      }
   ],
   "status" : "OK"
}
```

mode = bicycling | walking | transit | driving 
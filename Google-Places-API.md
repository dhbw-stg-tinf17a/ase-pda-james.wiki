[Developer Documentation](https://developers.google.com/places/web-service/search)

# getPlaceByText
## Parameters
* `query`: the search term that should be related to the place
## Optional Parameters
* `region`: ccTLD (country code top-level domain) two-character value. Most ccTLD codes are identical to ISO 3166-1 codes, with some exceptions. This parameter will only influence, not fully restrict, search results. If more relevant results exist outside of the specified region, they may be included. When this parameter is used, the country name is omitted from the resulting formatted_address for results in the specified region.
* `location`: The latitude/longitude around which to retrieve place information. This must be specified as latitude,longitude. If you specify a location parameter, you must also specify a radius parameter.
* `radius`: Defines the distance (in meters) within which to bias place results. The maximum allowed radius is 50 000 meters. Results inside of this region will be ranked higher than results outside of the search circle; however, prominent results from outside of the search radius may be included.
* `language`: The language code, indicating in which language the results should be returned, if possible. See the list of supported languages and their codes. Note that we often update supported languages so this list may not be exhaustive.
    minprice and maxprice (optional) — Restricts results to only those places within the specified price level. Valid values are in the range from 0 (most affordable) to 4 (most expensive), inclusive. The exact amount indicated by a specific value will vary from region to region.
* `opennow`: Returns only those places that are open for business at the time the query is sent. Places that do not specify opening hours in the Google Places database will not be returned if you include this parameter in your query.
* `pagetoken`: Returns up to 20 results from a previously run search. Setting a pagetoken parameter will execute a search with the same parameters used previously — all parameters other than pagetoken will be ignored.
* `type`: Restricts the results to places matching the specified type. Only one type may be specified (if more than one type is provided, all types following the first entry are ignored). See the list of supported types.
## Response
```json
{
   "html_attributions":[

   ],
   "next_page_token":"CoQC9wAAAJuU3C_fjLkQM-32CydnEvKJqJyf0DDOyhJm1LIteDdFPsN5eTdmv4eOOwicikdUB9VqFmt2KXgif-HOHho6CQRabrFy3aTWK6MLE73dbG0Actj0zx0_t_CDuGPqjvGEE0y_Wm1sccjD1j99jOUmAKYU1CkMFujXIb1I7BcKCPWrnY7Uz9B1_LaoNNdd7sRzjWRb9Q9Yz698BzzoZz9pbdB-FMouWqlKzA8CMO35bXLDVegY99ThRAOt3PDrae5m8tWNF4uxTORDZzv_WGRMFF3KPO4z-G0xPbr4Qbe-AVm2LicztXuMiqeYL2Dz_3Lqu6HfqzrvLihxd14tC8LMEZISEFf52EP7Ed2_HXG1g-ZZk5QaFMnWe6um-wICyTKF1puLNet-S_et",
   "results":[
      {
         "formatted_address":"Büchsenstraße 10, 70173 Stuttgart, Germany",
         "geometry":{
            "location":{
               "lat":48.7769917,
               "lng":9.1750495
            },
            "viewport":{
               "northeast":{
                  "lat":48.77839027989271,
                  "lng":9.175953429892724
               },
               "southwest":{
                  "lat":48.77569062010727,
                  "lng":9.17325377010728
               }
            }
         },
         "icon":"https://maps.gstatic.com/mapfiles/place_api/icons/pharmacy_cross-71.png",
         "id":"5c9173340094fa8c6d6ad7f75eca295175c8c709",
         "name":"Kreuser'sche Apotheke",
         "opening_hours":{
            "open_now":true
         },
         "photos":[
            {
               "height":3024,
               "html_attributions":[
                  "<a href=\"https://maps.google.com/maps/contrib/100828053875118872337\">J Bauer</a>"
               ],
               "photo_reference":"CmRaAAAA2T6jdPJ_O-xB2VfRjiywFgNRg9M1eej34eL2noNJnmv0lgD4KSq2q6l5CAx7U0YMXXg978YBEY-Qul5fr3vpTwo2x1ExXJiJZ0jtRE-1qQ7pME4HPU2El7QSt-2qbj24EhCWfdc6DYuoFNqIW-a4rk13GhQgUgaVjLz1-CtOni8ZhyZPdT5L-A",
               "width":4032
            }
         ],
         "place_id":"ChIJJeQ-4knbmUcRWcXTyQxuY6g",
         "plus_code":{
            "compound_code":"Q5GG+Q2 Stuttgart",
            "global_code":"8FWFQ5GG+Q2"
         },
         "rating":4.9,
         "reference":"ChIJJeQ-4knbmUcRWcXTyQxuY6g",
         "types":[
            "pharmacy",
            "health",
            "point_of_interest",
            "store",
            "establishment"
         ],
         "user_ratings_total":17
      },
     ...
   ],
   "status":"OK"
}
```

# getPlaceById
## Parameters
* `id`: the id of the place you want to search
## Response
```json
{}

```

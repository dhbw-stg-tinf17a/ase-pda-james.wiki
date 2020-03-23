[Developer Documentation](https://developers.google.com/places/web-service/search)

# getPlaces
## Parameters
* `query`: the search term that should be related to the place
* `location`: The latitude/longitude around which to retrieve place information. This must be specified as latitude,longitude. If you specify a location parameter, you must also specify a radius parameter/rankby:distance
* `radius`: Defines the distance (in meters) within which to return place results. The maximum allowed radius is 50 000 meters. (must not be specified if `rankby: distance` )
* `rankby`: specify how to order the results `distance` or `prominence` (if `rankby: distance` query or type must be specified)
* `type`: Restricts the results to places matching the specified type. Only one type may be specified (if more than one type is provided, all types following the first entry are ignored) ([Supported types](https://developers.google.com/places/web-service/supported_types))
## Optional Parameters
* `region`: ccTLD (country code top-level domain) two-character value. Most ccTLD codes are identical to ISO 3166-1 codes, with some exceptions. This parameter will only influence, not fully restrict, search results. If more relevant results exist outside of the specified region, they may be included. When this parameter is used, the country name is omitted from the resulting formatted_address for results in the specified region.
* `language`: The language code, indicating in which language the results should be returned, if possible. See the list of supported languages and their codes. Note that we often update supported languages so this list may not be exhaustive.
* `minprice` and `maxprice` (optional) — Restricts results to only those places within the specified price level. Valid values are in the range from 0 (most affordable) to 4 (most expensive), inclusive. The exact amount indicated by a specific value will vary from region to region.
* `opennow`: Returns only those places that are open for business at the time the query is sent. Places that do not specify opening hours in the Google Places database will not be returned if you include this parameter in your query.
* `pagetoken`: Returns up to 20 results from a previously run search. Setting a pagetoken parameter will execute a search with the same parameters used previously — all parameters other than pagetoken will be ignored.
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
# getFormattedAddress
## Parameters
* `query`: the search term that should be related to the place
## optional Parameters
* `location`: The latitude/longitude around which to retrieve place information. This must be specified as latitude,longitude. If you specify a location parameter, you must also specify a radius parameter
* `radius`: Defines the distance (in meters) within which to return place results. The maximum allowed radius is 50 000 meters. 
* `type`: Restricts the results to places matching the specified type. Only one type may be specified (if more than one type is provided, all types following the first entry are ignored) ([Supported types](https://developers.google.com/places/web-service/supported_types))
* `region`: ccTLD (country code top-level domain) two-character value. Most ccTLD codes are identical to ISO 3166-1 codes, with some exceptions. This parameter will only influence, not fully restrict, search results. If more relevant results exist outside of the specified region, they may be included. When this parameter is used, the country name is omitted from the resulting formatted_address for results in the specified region.
* `language`: The language code, indicating in which language the results should be returned, if possible. See the list of supported languages and their codes. Note that we often update supported languages so this list may not be exhaustive.
* `minprice` and `maxprice` (optional) — Restricts results to only those places within the specified price level. Valid values are in the range from 0 (most affordable) to 4 (most expensive), inclusive. The exact amount indicated by a specific value will vary from region to region.
* `opennow`: Returns only those places that are open for business at the time the query is sent. Places that do not specify opening hours in the Google Places database will not be returned if you include this parameter in your query.
* `pagetoken`: Returns up to 20 results from a previously run search. Setting a pagetoken parameter will execute a search with the same parameters used previously — all parameters other than pagetoken will be ignored.
## Response
```json
[   {
      "street":"Ernst-Reuter-Platz 2",
      "postalCode":"70499",
      "city":"Stuttgart",
      "name":"Giebel Apotheke"
   
},
   {
      "street":"Weilimdorfer Str. 91",
      "postalCode":"70839",
      "city":"Gerlingen",
      "name":"Apotheke im Real"
   
},
   {
      "street":"Weilimdorfer Str. 33",
      "postalCode":"70839",
      "city":"Gerlingen",
      "name":"Goethe-Apotheke"
   
},
   {
      "street":"Löwen-Markt 13",
      "postalCode":"70499",
      "city":"Stuttgart",
      "name":"Stadt Apotheke Weilimdorf"
   
},
   {
      "street":"Kirchstraße 10",
      "postalCode":"70839",
      "city":"Gerlingen",
      "name":"Adler Apotheke"
   
},
   {
      "street":"Hauptstraße 54",
      "postalCode":"70839",
      "city":"Gerlingen",
      "name":"Schiller Apotheke"
   
},
   {
      "street":"Marktstraße 10",
      "postalCode":"70173",
      "city":"Stuttgart",
      "name":"Schwanenapotheke"
   
},
   {
      "street":"Büchsenstraße 10",
      "postalCode":"70173",
      "city":"Stuttgart",
      "name":"Kreuser'sche Apotheke"
   
},
   {
      "street":"Königstraße 28",
      "postalCode":"70173",
      "city":"Stuttgart",
      "name":"Königsbau Apothecary"
   
},
   {
      "street":"Liststraße 38",
      "postalCode":"70180",
      "city":"Stuttgart",
      "name":"Hubertus-Apotheke"
   
},
   {
      "street":"Herdweg 24",
      "postalCode":"70174",
      "city":"Stuttgart",
      "name":"Kaiser-Apotheke Stuttgart"
   
},
   {
      "street":"Charlottenstraße 21",
      "postalCode":"70182",
      "city":"Stuttgart",
      "name":"Charlotten Apotheke"
   
},
   {
      "street":"Nordbahnhofstraße 61",
      "postalCode":"70191",
      "city":"Stuttgart",
      "name":"Nordbahnhof Apotheke"
   
},
   {
      "street":"Gerlinger Str. 18",
      "postalCode":"71254",
      "city":"Ditzingen",
      "name":"Bahnhof Apotheke"
   
},
   {
      "street":"Königstraße 49",
      "postalCode":"70173",
      "city":"Stuttgart",
      "name":"Europa Apotheke oHG"
   
},
   {
      "street":"Stuttgarter Str. 92",
      "postalCode":"70469",
      "city":"Stuttgart",
      "name":"Talkrabb Apotheke Feuerbach"
   
},
   {
      "street":"Arnulf-Klett-Passage 31",
      "postalCode":"70173",
      "city":"Stuttgart",
      "name":"U-Apotheke Klettpassage am HBF"
   
},
   {
      "street":"Stuttgarter Str. 46",
      "postalCode":"70469",
      "city":"Stuttgart",
      "name":"Apotheke im E-Center"
   
},
   {
      "street":"Pforzheimer Str. 365",
      "postalCode":"70499",
      "city":"Stuttgart",
      "name":"Solitude-Apotheke"
   
},
   {
      "street":"Am Kochenhof 12",
      "postalCode":"70192",
      "city":"Stuttgart",
      "name":"Laralex-Apotheke Killesberg"
   
}
]
```
# getPlaceById
## Parameters
* `id`: the id of the place you want to search
## Response
```json
{
   "html_attributions":[

   ],
   "result":{
      "address_components":[
         {
            "long_name":"48",
            "short_name":"48",
            "types":[
               "street_number"
            ]
         },
         {
            "long_name":"Pirrama Road",
            "short_name":"Pirrama Rd",
            "types":[
               "route"
            ]
         },
         {
            "long_name":"Sydney",
            "short_name":"Sydney",
            "types":[
               "locality",
               "political"
            ]
         },
         {
            "long_name":"Council of the City of Sydney",
            "short_name":"Sydney",
            "types":[
               "administrative_area_level_2",
               "political"
            ]
         },
         {
            "long_name":"New South Wales",
            "short_name":"NSW",
            "types":[
               "administrative_area_level_1",
               "political"
            ]
         },
         {
            "long_name":"Australia",
            "short_name":"AU",
            "types":[
               "country",
               "political"
            ]
         },
         {
            "long_name":"2009",
            "short_name":"2009",
            "types":[
               "postal_code"
            ]
         }
      ],
      "adr_address":"<span class=\"street-address\">48 Pirrama Rd</span>, <span class=\"locality\">Sydney</span> <span class=\"region\">NSW</span> <span class=\"postal-code\">2009</span>, <span class=\"country-name\">Australia</span>",
      "formatted_address":"48 Pirrama Rd, Sydney NSW 2009, Australia",
      "formatted_phone_number":"(02) 8084 6690",
      "geometry":{
         "location":{
            "lat":-33.8666114,
            "lng":151.1958324
         },
         "viewport":{
            "northeast":{
               "lat":-33.86554936970849,
               "lng":151.1970892302915
            },
            "southwest":{
               "lat":-33.86824733029149,
               "lng":151.1943912697085
            }
         }
      },
      "icon":"https://maps.gstatic.com/mapfiles/place_api/icons/generic_business-71.png",
      "id":"4f89212bf76dde31f092cfc14d7506555d85b5c7",
      "international_phone_number":"+61 2 8084 6690",
      "name":"Google Australia",
      "opening_hours":{
         "open_now":false,
         "periods":[
            {
               "close":{
                  "day":1,
                  "time":"1730"
               },
               "open":{
                  "day":1,
                  "time":"0900"
               }
            },
            {
               "close":{
                  "day":2,
                  "time":"1730"
               },
               "open":{
                  "day":2,
                  "time":"0900"
               }
            },
            {
               "close":{
                  "day":3,
                  "time":"1730"
               },
               "open":{
                  "day":3,
                  "time":"0900"
               }
            },
            {
               "close":{
                  "day":4,
                  "time":"1730"
               },
               "open":{
                  "day":4,
                  "time":"0900"
               }
            },
            {
               "close":{
                  "day":5,
                  "time":"1700"
               },
               "open":{
                  "day":5,
                  "time":"0900"
               }
            }
         ],
         "weekday_text":[
            "Monday: 9:00 AM – 5:30 PM",
            "Tuesday: 9:00 AM – 5:30 PM",
            "Wednesday: 9:00 AM – 5:30 PM",
            "Thursday: 9:00 AM – 5:30 PM",
            "Friday: 9:00 AM – 5:00 PM",
            "Saturday: Closed",
            "Sunday: Closed"
         ]
      },
      "photos":[
         {
            "height":3024,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/105067373811767106297\">Shaun Craig</a>"
            ],
            "photo_reference":"CmRaAAAARiclfYKYkpcfHGAARsqF-ZY51dip9KqtESs7svg8xWAnhmTRZxjuTY-6U_hPylqg_6PZdJMnTTmouX_oSaSc4rkvgSLjURDoKQaV5TDakySWAienVueNRFPYFgwgvvogEhCq_tLp5xpOZbEEL6XyXUBGGhRgxRrmsK-k_VgcNH4m-egUl4ztOQ",
            "width":4032
         },
         {
            "height":3264,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/102493344958625549078\">Thomas Li</a>"
            ],
            "photo_reference":"CmRaAAAArWJVH9InnjGWX0ZiomiPSyiSoTCaKsSgOQjBBn15pbhgiPK1P28WAtVeo8eh2HVFnZpXTSLGFn7sIB8KsUPA_iLZmlLV4sjP-KNdisGCc88fK_ZHqi2jVDMYPmjJHNBIEhBa7_RSBR1P_RiVwnkVFNmXGhRXJe-jB6o6UDYUF5ErA70ONBXe6w",
            "width":4912
         },
         {
            "height":4016,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/107755640736541028674\">Jonah Deller</a>"
            ],
            "photo_reference":"CmRaAAAA8m9ibdE52_gmWsT76djTUcPMfZxNnNozpGLgFKRXMt2mBdjs2e8xBWz47FsAJrBweqbvlD9FPChf8KL5FkSFBSmmR29JHl2KkXaMrevaxEHiOy8dn4NTdAohQFUxLbK2EhAAEcGAzGtk7NNTrAmHfA6WGhR9ceaImIlkgV62VcVxwLo4R162kA",
            "width":6016
         },
         {
            "height":1365,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/105932078588305868215\">Maksym Kozlenko</a>"
            ],
            "photo_reference":"CmRaAAAA41cqvfwrrUTHtoKotch1-tcqop4FaqbwnG12vnJwWKV-zD4hZj62swMAxigvvk499b6y409sPq_Phc41iPpg9VjL0AiuRiqyoNlmcqYsQS3oqDS9GydxmOmvFbAkBqhqEhB-yEs8zZNSeZb8BJXkm6nkGhTP3fbyzPzh28lNa0kYS-Ij4I7q7w",
            "width":2048
         },
         {
            "height":3024,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/115886271727815775491\">Anthony Huynh</a>"
            ],
            "photo_reference":"CmRaAAAApmEY7IrIBVSF7tyn508Gv4WII5VRuXHi4MBoqjmnkAMlCviRHO4BPNjMB8HX2V5rCtuzG0n3hZvyCpvnJuSLynivINV83MeHfW3v-5CyPxVLnH5TEj-hMIcIn64xzMc3EhCPyTOvqak-i5BdSYF1vUC8GhRglRV8c8h9BoSAJYNo0a0Wfzu0jw",
            "width":4032
         },
         {
            "height":3024,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/100678816592586275978\">Jeremy Hsiao</a>"
            ],
            "photo_reference":"CmRaAAAAfSbyvIO8MMVsjdxy1hBVC6R2w7kPCJiuR_IhbPP53gUw6bj_R4-_yErrmJXoJaxchFosNmoM6wfBY_H6dcGn7TNpUyPZctx5wLY08mgWJ0XjKy6ma9txnRd65YU1THxgEhCOMKoSOTSGH39pKM5uQgOFGhRz23OZFiEiARp-7y70iZncqo41pw",
            "width":4032
         },
         {
            "height":4032,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/104578111747260232633\">Raymond LAM</a>"
            ],
            "photo_reference":"CmRaAAAA7wXZceV2lMai4AfLNPRA9eQtMPnTo30Lyx0u9pJz9lpWqRyDHAc7srLl4f9d_LW4AY541KU6LjgKyVPFHEDf9ZtSu4Qbhto2PQ4N9leXNIPXk8ltsp9Q4iXBu8_rMRKOEhAI9_Dr5iUYou7rUIQ98QlGGhRm_POnlsiTdtJTKdGrJOmT1FLugg",
            "width":3024
         },
         {
            "height":3024,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/102939237947063969663\">Jasen Baker</a>"
            ],
            "photo_reference":"CmRaAAAAWFNVv7xbnArvwn6zhU55GsLPFRIg38AB5HcuwlUO_FhN5CCwGsdKFGR6elumbguSRuRCuxGY5sq8aUzxXI4jlqi6k-YzdvQzsrZoMZLPO_0tchjXXuuDmRoxwf4dPGkOEhCZcQ3PliypJMXgO0vVlRSzGhQdTvX_ny6b8xvCgxJtbQ6Hw4sr_A",
            "width":4032
         },
         {
            "height":2160,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/100659772571554240861\">Paul Newson</a>"
            ],
            "photo_reference":"CmRaAAAAR9HCM3ELAuOz6j3lQ6V8kGXhxSDpJzOsIceAhxwhQDd_NDKyr8mxhHZmoZanK9ahrOgy6NOaTtvcOu6g3rKAe80DBo6eaenjMfV1qKlMa-3NWZSmAKruYiuWAn5svDsyEhChW69mIEXRVaDpU_stFMqrGhTZyPm-K6dS7oaY9LDXM0ND_zhHjQ",
            "width":2160
         },
         {
            "height":3024,
            "html_attributions":[
               "<a href=\"https://maps.google.com/maps/contrib/103695313945250148899\">Penny Christie</a>"
            ],
            "photo_reference":"CmRaAAAATPOuR9Tf4mcmGupWP-b6FMw6Q1KL0t0hEVRxSRUfuPkvlbWrU5Io9y9X-ERCCJvi54YP0Y-QYeF1n2pcuLUU12__EnOaFROP5oBdhMO52aWyOmyyGKOHgaAid87ZCEjpEhBWpjVGY4DhFphUTalnGihyGhQgbRNVeET_CTUJaFtzluNrZCtuvA",
            "width":4032
         }
      ],
      "place_id":"ChIJN1t_tDeuEmsRUsoyG83frY4",
      "plus_code":{
         "compound_code":"45MW+98 Pyrmont, New South Wales, Australia",
         "global_code":"4RRH45MW+98"
      },
      "rating":4.1,
      "reference":"ChIJN1t_tDeuEmsRUsoyG83frY4",
      "reviews":[
         {
            "author_name":"LMN O",
            "author_url":"https://www.google.com/maps/contrib/111096825911336321074/reviews",
            "language":"en",
            "profile_photo_url":"https://lh4.ggpht.com/-nI_b9eoPLsw/AAAAAAAAAAI/AAAAAAAAAAA/eS8NFjcIhB4/s128-c0x00000000-cc-rp-mo/photo.jpg",
            "rating":5,
            "relative_time_description":"a month ago",
            "text":"The food here is fabulous.  Google runs great education courses.  We love Betcher!!",
            "time":1579751199
         },
         {
            "author_name":"LIMUEL SWANSON",
            "author_url":"https://www.google.com/maps/contrib/100598724294317120607/reviews",
            "language":"en",
            "profile_photo_url":"https://lh3.ggpht.com/-VApg8x__oU8/AAAAAAAAAAI/AAAAAAAAAAA/fannhft5H2c/s128-c0x00000000-cc-rp-mo-ba3/photo.jpg",
            "rating":5,
            "relative_time_description":"3 months ago",
            "text":"Really? I’m a Google map contributor so what else am I gonna do but to give this location five stars. \n\nYou know what they say, “don’t bite the hand that doesn’t feed you” Because yeah, we don’t get paid for this gig! \n\nAlso, Google likes me, something about algorithms.",
            "time":1574851497
         },
         {
            "author_name":"Guru s",
            "author_url":"https://www.google.com/maps/contrib/106780570080138238260/reviews",
            "language":"en",
            "profile_photo_url":"https://lh3.ggpht.com/-DTR0hYa08Aw/AAAAAAAAAAI/AAAAAAAAAAA/xlkETZk8IJg/s128-c0x00000000-cc-rp-mo/photo.jpg",
            "rating":5,
            "relative_time_description":"5 months ago",
            "text":"Its been more than 3 years since I got the PR with great guidance & professional work from Dr. Anna. I had approached him this week for getting the passport details update . No questions asked. And the update was done in a most professional way. \n\nIf you want to get your feedback on whether you are eligible for PR , stop anything else you are doing and Dr. Anna is the person you have to speak to.\n\nBe ready to get the honest feedback on your status.",
            "time":1570001987
         },
         {
            "author_name":"Simon Cookes",
            "author_url":"https://www.google.com/maps/contrib/117324324636388331456/reviews",
            "language":"en",
            "profile_photo_url":"https://lh6.ggpht.com/-3H2w0qJn47s/AAAAAAAAAAI/AAAAAAAAAAA/qPdu7ic6TOc/s128-c0x00000000-cc-rp-mo/photo.jpg",
            "rating":3,
            "relative_time_description":"3 months ago",
            "text":"Do not use Google Shared Drive (yet) - cannot move between content manager folders even though it says you can, cannot share folders with external clients or partners, if you did not create the file then you cant move it the author of the file needs to do that so takes days to move hundreds of files as you need to copy them individually. Stick with Dropbox (for now). Oh and unlimited space is not actually unlimited. Gmail a little clunky too. (I would have given 2 star but know some great folks working at Google.)",
            "time":1574918492
         },
         {
            "author_name":"Bastian M Goonewardena",
            "author_url":"https://www.google.com/maps/contrib/116469171974372645286/reviews",
            "language":"en",
            "profile_photo_url":"https://lh5.ggpht.com/-zwvTCguP_4E/AAAAAAAAAAI/AAAAAAAAAAA/0pqwNUfNP-g/s128-c0x00000000-cc-rp-mo-ba5/photo.jpg",
            "rating":5,
            "relative_time_description":"5 months ago",
            "text":"It was a honour for me to get in to google Australia office. The staff is extremely helpful very kind. I had high expectations even before entering the office but the architecture and the design of the office itself blew my expectations over the roof. \nOne thing I noticed is that google actually cares about their staff and their well-being.\n\nI was there at a google education conference. The food that they serve was very good, possibly the best ever food I have had in a conference.",
            "time":1568879793
         }
      ],
      "scope":"GOOGLE",
      "types":[
         "point_of_interest",
         "establishment"
      ],
      "url":"https://maps.google.com/?cid=10281119596374313554",
      "user_ratings_total":888,
      "utc_offset":660,
      "vicinity":"48 Pirrama Road, Sydney",
      "website":"https://about.google/locations/?region=asia-pacific&office=sydney"
   },
   "status":"OK"
}

```

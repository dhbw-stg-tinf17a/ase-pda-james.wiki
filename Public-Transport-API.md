- [**Dokumentation**](http://data.linz.gv.at/katalog/linz_ag/linz_ag_linien/fahrplan/LINZ_AG_Linien_Schnitstelle_EFA_v7_Echtzeit.pdf)
- API-URL Fahrplanauskunft: http://efastatic.vvs.de/vvs/XML_TRIP_REQUEST2
- API-URL Abfahrsauskunft: http://efastatic.vvs.de/vvs/XML_DM_REQUEST
- API-URL Haltestellenauskunft: http://efastatic.vvs.de/vvs/XML_STOPFINDER_REQUEST

---

**Typ**: HTTP-API, Request-Parameter in URL | Format: `param=value`(Trennung mit `&`)
**Response**:  
```json
{
    "parameters": [
        {
            "name": "serverID",
            "value": "efa-static04.dc.vvs.de_"
        },
        {
            "name": "requestID",
            "value": "0"
        },
        {
            "name": "sessionID",
            "value": "0"
        },
        {
            "name": "calcTime",
            "value": "479.003"
        },
        {
            "name": "serverTime",
            "value": "2020-03-09T12:13:07"
        }
    ],
    "itdMessageList": [
        {
            "message": [
                {
                    "name": "code",
                    "value": "-10015"
                },
                {
                    "name": "error",
                    "value": "itp"
                },
                {
                    "name": "type",
                    "value": "warning"
                },
                {
                    "name": "module",
                    "value": "BROKER"
                }
            ]
        }
    ],
    "origin": {
        "input": {
            "input": "5000355"
        },
        "points": {
            "point": {
                "usage": "origin",
                "type": "any",
                "name": "Stuttgart, Wallgraben",
                "stateless": "5000355",
                "anyType": "stop",
                "sort": "2",
                "quality": "100000",
                "best": "0",
                "object": "Wallgraben",
                "ref": {
                    "id": "5000355",
                    "gid": "de:08111:355",
                    "omc": "8111000",
                    "placeID": "51",
                    "place": "Stuttgart",
                    "coords": "3509291.00000,761164.00000"
                },
                "infos": null
            }
        },
        "itdOdvAssignedStops": {
            "stopID": "5000355",
            "name": "Wallgraben",
            "x": "3509291",
            "y": "761164",
            "mapName": "NBWT",
            "value": "5000355:Wallgraben",
            "place": "Stuttgart",
            "nameWithPlace": "Wallgraben",
            "distanceTime": "0",
            "isTransferStop": "0",
            "vm": "100",
            "gid": "de:08111:355"
        }
    },
    "destination": {
        "input": {
            "input": "5003198"
        },
        "points": {
            "point": {
                "usage": "destination",
                "type": "any",
                "name": "Maichingen, Maichingen",
                "stateless": "5003198",
                "anyType": "stop",
                "sort": "2",
                "quality": "0",
                "best": "0",
                "object": "Maichingen",
                "ref": {
                    "id": "5003198",
                    "gid": "de:08115:3198",
                    "omc": "8115045",
                    "placeID": "5",
                    "place": "Maichingen",
                    "coords": "3497839.00000,761770.00000"
                },
                "infos": null
            }
        },
        "itdOdvAssignedStops": [
            {
                "stopID": "5003198",
                "name": "Maichingen",
                "x": "3497839",
                "y": "761770",
                "mapName": "NBWT",
                "value": "5003198:Maichingen",
                "place": "Maichingen",
                "nameWithPlace": "Maichingen",
                "distanceTime": "0",
                "isTransferStop": "0",
                "vm": "100",
                "gid": "de:08115:3198"
            },
            {
                "stopID": "5003179",
                "name": "Bahnhof (Schlüsseläcker)",
                "x": "3497896",
                "y": "761611",
                "mapName": "NBWT",
                "value": "5003179:Bahnhof (Schlüsseläcker)",
                "place": "Maichingen",
                "nameWithPlace": "Maichingen Bf (Schlüsseläcker)",
                "distanceTime": "0",
                "isTransferStop": "0",
                "vm": "100",
                "gid": "de:08115:3179"
            }
        ]
    },
    "via": {
        "input": {
            "input": ""
        },
        "points": null
    },
    "notVia": {
        "input": {
            "input": ""
        },
        "points": null
    },
    "addOdvs": null,
    "dateTime": {
        "deparr": "dep",
        "ttpFrom": "20191215",
        "ttpTo": "20201212",
        "year": "2020",
        "month": "3",
        "day": "7",
        "hour": "10",
        "minute": "30"
    },
    "option": {
        "ptOption": {
            "active": "1",
            "maxChanges": "9",
            "maxTime": "360",
            "maxWait": "120",
            "routeType": "LEASTTIME",
            "changeSpeed": "normal",
            "lineRestriction": "400",
            "useProxFootSearch": "0",
            "useProxFootSearchOrigin": "0",
            "useProxFootSearchDestination": "0",
            "bike": "0",
            "plane": "0",
            "noCrowded": "0",
            "noSolidStairs": "0",
            "noEscalators": "0",
            "noElevators": "0",
            "lowPlatformVhcl": "0",
            "wheelchair": "0",
            "needElevatedPlt": "0",
            "assistance": "0",
            "SOSAvail": "0",
            "noLonelyTransfer": "0",
            "illumTransfer": "0",
            "overgroundTransfer": "0",
            "noInsecurePlaces": "0",
            "privateTransport": "0",
            "excludedMeans": [
                {
                    "means": "Zug",
                    "value": "0",
                    "selected": "0"
                },
                {
                    "means": "S-Bahn",
                    "value": "1",
                    "selected": "0"
                },
                {
                    "means": "U-Bahn",
                    "value": "2",
                    "selected": "0"
                },
                {
                    "means": "Stadtbahn",
                    "value": "3",
                    "selected": "0"
                },
                {
                    "means": "Straßen-/Trambahn",
                    "value": "4",
                    "selected": "0"
                },
                {
                    "means": "Stadtbus",
                    "value": "5",
                    "selected": "0"
                },
                {
                    "means": "Regionalbus",
                    "value": "6",
                    "selected": "0"
                },
                {
                    "means": "Schnellbus",
                    "value": "7",
                    "selected": "0"
                },
                {
                    "means": "Seil-/Zahnradbahn",
                    "value": "8",
                    "selected": "0"
                },
                {
                    "means": "Schiff",
                    "value": "9",
                    "selected": "0"
                },
                {
                    "means": "AST/Rufbus",
                    "value": "10",
                    "selected": "0"
                },
                {
                    "means": "Sonstige",
                    "value": "11",
                    "selected": "0"
                },
                {
                    "means": "Flugzeug",
                    "value": "12",
                    "selected": "0"
                },
                {
                    "means": "Zug (Nahverkehr)",
                    "value": "13",
                    "selected": "0"
                },
                {
                    "means": "Zug (Fernverkehr)",
                    "value": "14",
                    "selected": "0"
                },
                {
                    "means": "Zug Fernv m Zuschlag",
                    "value": "15",
                    "selected": "0"
                },
                {
                    "means": "Zug Fernv m spez Fpr",
                    "value": "16",
                    "selected": "0"
                },
                {
                    "means": "SEV Schienenersatzv",
                    "value": "17",
                    "selected": "0"
                },
                {
                    "means": "Zug Shuttle",
                    "value": "18",
                    "selected": "0"
                },
                {
                    "means": "Bürgerbus",
                    "value": "19",
                    "selected": "0"
                }
            ],
            "activeImp": "-1",
            "activeCom": "-1",
            "activeSec": "-1"
        }
    },
    "trips": [
        {
            "distance": "0",
            "duration": "00:35",
            "interchange": "2",
            "desc": "1",
            "optValue": "0",
            "legs": [
                {
                    "timeMinute": "3",
                    "points": [
                        {
                            "name": "Wallgraben",
                            "nameWO": "Wallgraben",
                            "platformName": "",
                            "plannedPlatformName": "",
                            "place": "Stuttgart",
                            "nameWithPlace": "Wallgraben",
                            "usage": "departure",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:04",
                                "timeSec": "10:04:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:04",
                                "rtTimeSec": "10:04:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1004",
                                "timeSec": "100400",
                                "rtDate": "20200307",
                                "rtTime": "1004",
                                "rtTimeSec": "100400"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C31.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uWall.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5000355",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:355",
                                "areaGid": "de:08111:355:1",
                                "pointGid": "de:08111:355:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3509291.00000,761162.00000",
                                "niveau": "1"
                            }
                        },
                        {
                            "name": "Vaihingen Bf",
                            "nameWO": "Vaihingen Bf",
                            "platformName": "Gleis 12",
                            "plannedPlatformName": "Gleis 12",
                            "place": "Stuttgart",
                            "nameWithPlace": "Vaihingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:07",
                                "timeSec": "10:07:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:07",
                                "rtTimeSec": "10:07:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1007",
                                "timeSec": "100700",
                                "rtDate": "20200307",
                                "rtTime": "1007",
                                "rtTimeSec": "100700"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C32.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uvaih.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5006002",
                                "area": "3",
                                "platform": "12",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:3",
                                "pointGid": "de:08111:6002:3:12",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508318.00000,761237.00000",
                                "niveau": "1"
                            }
                        }
                    ],
                    "mode": {
                        "name": "Stadtbahn U3",
                        "number": "U3",
                        "symbol": "U3",
                        "product": "Stadtbahn",
                        "productId": "2",
                        "type": "1",
                        "code": "3",
                        "mtSubcode": "0",
                        "destination": "Vaihingen Bf",
                        "destID": "5006002",
                        "desc": "Plieningen - Möhringen - Vaihingen",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "20",
                            "line": "20003",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:20003: :H:j20",
                            "tripCode": "56",
                            "operator": "SSB",
                            "opCode": "01",
                            "isTTB": "1",
                            "isSTT": "1",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Wallgraben",
                            "nameWO": "Wallgraben",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "",
                            "desc": "",
                            "ref": {
                                "id": "5000355",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:355",
                                "areaGid": "de:08111:355:1",
                                "pointGid": "de:08111:355:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3509291.00000,761162.00000",
                                "niveau": "1",
                                "depDateTime": "20200307 10:04",
                                "depDateTimeSec": "20200307 10:04:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Jurastraße",
                            "nameWO": "Jurastraße",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "",
                            "desc": "",
                            "ref": {
                                "id": "5000356",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:356",
                                "areaGid": "de:08111:356:1",
                                "pointGid": "de:08111:356:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508699.00000,760949.00000",
                                "niveau": "1",
                                "arrDateTime": "20200307 10:05",
                                "arrDateTimeSec": "20200307 10:05:00",
                                "depDateTime": "20200307 10:05",
                                "depDateTimeSec": "20200307 10:05:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Vaihingen Bf",
                            "nameWO": "Vaihingen Bf",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 12",
                            "desc": "",
                            "ref": {
                                "id": "5006002",
                                "area": "3",
                                "platform": "12",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:3",
                                "pointGid": "de:08111:6002:3:12",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508318.00000,761237.00000",
                                "niveau": "1",
                                "arrDateTime": "20200307 10:07",
                                "arrDateTimeSec": "20200307 10:07:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "footpath": [
                        {
                            "position": "AFTER",
                            "duration": "2",
                            "dTM": "20",
                            "footpathElem": [
                                {
                                    "description": "",
                                    "type": "STAIRS",
                                    "lF": "1",
                                    "lT": "-1",
                                    "level": "DOWN",
                                    "orig": {
                                        "stopID": "5006002",
                                        "area": "3",
                                        "platform": "",
                                        "x": "3508318.00000",
                                        "y": "761237.00000",
                                        "mapName": "NBWT",
                                        "georef": "1000253087:31:NBWT:100"
                                    },
                                    "dest": {
                                        "stopID": "5006002",
                                        "area": "80",
                                        "x": "3508378.00000",
                                        "y": "761237.00000",
                                        "mapName": "NBWT",
                                        "georef": "0:-1:NBWT:100"
                                    }
                                },
                                {
                                    "description": "",
                                    "type": "STAIRS",
                                    "lF": "-1",
                                    "lT": "1",
                                    "level": "UP",
                                    "orig": {
                                        "stopID": "5006002",
                                        "area": "80",
                                        "platform": "",
                                        "x": "3508378.00000",
                                        "y": "761235.00000",
                                        "mapName": "NBWT",
                                        "georef": "0:-1:NBWT:100"
                                    },
                                    "dest": {
                                        "stopID": "5006002",
                                        "area": "1",
                                        "x": "3508457.00000",
                                        "y": "761235.00000",
                                        "mapName": "NBWT",
                                        "georef": "1000253094:119:NBWT:100"
                                    }
                                }
                            ]
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3509291.05412,761162.56014 3509255.41310,761160.59495 3509239.77803,761159.84220 3509223.89988,761158.90077 3509209.29275,761156.88965 3509198.52763,761155.85081 3509187.41591,761154.31209 3509179.62934,761152.61224 3509170.41472,761150.43653 3509149.23762,761143.80984 3509081.83669,761119.29829 3509066.00849,761112.74049 3508998.66655,761087.84975 3508865.45541,761037.77439 3508847.84485,761029.65080 3508834.71442,761021.34219 3508827.92757,761014.24686 3508812.40775,760983.42300 3508807.69915,760973.88900 3508803.77594,760967.90121 3508800.18599,760963.31407 3508795.28639,760958.64001 3508789.74752,760954.45624 3508784.83645,760951.85060 3508779.66876,760949.80138 3508774.48746,760948.45276 3508767.42990,760946.92913 3508760.22687,760946.47329 3508740.48714,760945.56986 3508733.86652,760945.90263 3508717.23451,760947.02934 3508699.11729,760948.71432 3508699.11729,760948.71432 3508697.77854,760948.83871 3508679.17721,760951.46961 3508664.10760,760954.40639 3508658.41580,760955.94978 3508653.80578,760957.71390 3508649.11653,760960.57907 3508643.90546,760963.78977 3508636.66838,760969.91713 3508568.00915,761039.02457 3508538.60683,761065.48035 3508477.98549,761114.37970 3508436.17735,761145.09051 3508418.05409,761157.98402 3508401.05527,761170.13071 3508352.63648,761208.66844 3508318.84392,761237.76512",
                    "interchange": {
                        "desc": "Fussweg",
                        "type": "100",
                        "path": "3508318.00000,761237.00000 3508318.38653,761236.30453 3508340.50000,761217.18000 3508339.58000,761216.21000 3508338.12000,761214.56000 3508349.56000,761205.15000 3508352.64000,761208.66000 3508355.17000,761211.38000 3508358.89000,761215.59000 3508362.26000,761219.37000 3508366.58000,761219.45000 3508373.46000,761227.15000 3508372.71000,761227.81000 3508376.12000,761231.53000 3508390.79000,761218.72000 3508398.57000,761211.94000 3508400.94000,761209.74000 3508420.58000,761191.53000 3508442.41000,761170.98000 3508459.59655,761154.80069 3508457.00000,761158.00000"
                    },
                    "turnInst": [
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "LEAVE",
                            "name": "Ausstieg U-Bahn rechts",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "30",
                            "dis": "0",
                            "cDis": "33",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "0",
                            "fPCIdx": "0",
                            "tPCIdx": "0",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508318.00000,761237.00000"
                        },
                        {
                            "dir": "STRAIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Vaihingen",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "229",
                            "tTime": "30",
                            "ctTime": "30",
                            "dis": "33",
                            "cDis": "33",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "1",
                            "fPCIdx": "0",
                            "tPCIdx": "4",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508318.00000,761237.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Weg im Geb�ude",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "231",
                            "tTime": "13",
                            "ctTime": "43",
                            "dis": "15",
                            "cDis": "48",
                            "niveau": "0",
                            "fPLIdx": "2",
                            "tPLIdx": "2",
                            "fPCIdx": "4",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "BUILDING_WAY"
                                }
                            ],
                            "coords": "3508338.00000,761215.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "319",
                            "tTime": "34",
                            "ctTime": "77",
                            "dis": "34",
                            "cDis": "82",
                            "niveau": "0",
                            "fPLIdx": "3",
                            "tPLIdx": "8",
                            "fPCIdx": "5",
                            "tPCIdx": "11",
                            "guideSigns": null,
                            "attrs": [],
                            "coords": "3508350.00000,761205.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Bahnsteig",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "49",
                            "tTime": "106",
                            "ctTime": "183",
                            "dis": "119",
                            "cDis": "201",
                            "dUp": "1",
                            "dDown": "1",
                            "niveau": "0",
                            "fPLIdx": "9",
                            "tPLIdx": "9",
                            "fPCIdx": "11",
                            "tPCIdx": "20",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508373.00000,761228.00000"
                        },
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "ENTER",
                            "name": "Einstieg S-Bahn",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "183",
                            "dis": "0",
                            "cDis": "201",
                            "niveau": "0",
                            "fPLIdx": "9",
                            "tPLIdx": "9",
                            "fPCIdx": "20",
                            "tPCIdx": "20",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508457.00000,761158.00000"
                        }
                    ]
                },
                {
                    "timeMinute": "9",
                    "points": [
                        {
                            "name": "Vaihingen",
                            "nameWO": "Vaihingen",
                            "platformName": "Gleis 1",
                            "plannedPlatformName": "Gleis 1",
                            "place": "Stuttgart",
                            "nameWithPlace": "Vaihingen",
                            "usage": "departure",
                            "pointType": "Gleis",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:20",
                                "timeSec": "10:20:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:20",
                                "rtTimeSec": "10:20:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1020",
                                "timeSec": "102000",
                                "rtDate": "20200307",
                                "rtTime": "1020",
                                "rtTimeSec": "102000"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C32.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uvaih.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5006002",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:1",
                                "pointGid": "de:08111:6002:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508457.00000,761158.00000",
                                "niveau": "1"
                            }
                        },
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "platformName": "Gleis 4",
                            "plannedPlatformName": "Gleis 4",
                            "place": "Böblingen",
                            "nameWithPlace": "Böblingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8115003",
                            "placeID": "1",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:29",
                                "timeSec": "10:29:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:29",
                                "rtTimeSec": "10:29:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1029",
                                "timeSec": "102900",
                                "rtDate": "20200307",
                                "rtTime": "1029",
                                "rtTimeSec": "102900"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C33.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uboebl.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "4",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:4",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500406.00000,765516.00000",
                                "niveau": "0"
                            }
                        }
                    ],
                    "mode": {
                        "name": "S-Bahn S1",
                        "number": "S1",
                        "symbol": "S1",
                        "product": "S-Bahn",
                        "productId": "0",
                        "type": "2",
                        "code": "1",
                        "mtSubcode": "0",
                        "destination": "Herrenberg",
                        "destID": "5004512",
                        "desc": "Kirchheim (T) - Plochingen - Stuttgart - Herrenberg",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "10",
                            "line": "10001",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:10001: :H:j20",
                            "tripCode": "7121",
                            "operator": "DB",
                            "opCode": "10",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Vaihingen",
                            "nameWO": "Vaihingen",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5006002",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:1",
                                "pointGid": "de:08111:6002:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508457.00000,761158.00000",
                                "niveau": "1",
                                "depDateTime": "20200307 10:20",
                                "depDateTimeSec": "20200307 10:20:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Rohr",
                            "nameWO": "Rohr",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 2",
                            "desc": "",
                            "ref": {
                                "id": "5006001",
                                "area": "1",
                                "platform": "2",
                                "gid": "de:08111:6001",
                                "areaGid": "de:08111:6001:1",
                                "pointGid": "de:08111:6001:1:2",
                                "zone": "vvs:1|2",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "2"
                                    }
                                ],
                                "coords": "3508029.00000,762170.00000",
                                "niveau": "2",
                                "arrDateTime": "20200307 10:21",
                                "arrDateTimeSec": "20200307 10:21:00",
                                "depDateTime": "20200307 10:22",
                                "depDateTimeSec": "20200307 10:22:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Goldberg",
                            "nameWO": "Goldberg",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003212",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3212",
                                "areaGid": "de:08115:3212:1",
                                "pointGid": "de:08115:3212:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3501526.00000,764560.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 10:27",
                                "arrDateTimeSec": "20200307 10:27:00",
                                "depDateTime": "20200307 10:27",
                                "depDateTimeSec": "20200307 10:27:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 4",
                            "desc": "",
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "4",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:4",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500406.00000,765516.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 10:29",
                                "arrDateTimeSec": "20200307 10:29:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "footpath": [
                        {
                            "position": "AFTER",
                            "duration": "0",
                            "dTM": "0"
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3508457.41476,761158.14743 3508443.17670,761171.46888 3508402.05764,761210.77451 3508391.80793,761219.85298 3508374.26925,761235.23645 3508369.21340,761239.20286 3508331.75362,761271.09630 3508303.01837,761292.49004 3508241.25636,761334.22691 3508197.80792,761362.15821 3508161.11629,761387.19918 3508145.39570,761398.85394 3508130.56756,761412.08648 3508115.49810,761426.38688 3508104.76520,761437.72297 3508086.77706,761458.79986 3508066.44876,761484.77304 3508043.16315,761521.48161 3508022.72329,761557.25191 3508019.34706,761563.06160 3507992.57613,761612.14087 3507981.60554,761637.90028 3507972.90417,761660.67617 3507957.47304,761711.37390 3507955.72374,761717.90408 3507953.77699,761725.29081 3507947.84643,761751.25431 3507945.32826,761765.63661 3507943.51961,761777.05987 3507941.91750,761788.84980 3507938.12470,761822.92821 3507936.31679,761866.22267 3507935.94650,761885.41709 3507939.62978,761924.97846 3507941.45896,761938.52059 3507949.26406,761978.91017 3507957.88839,762010.55790 3507974.72430,762057.57358 3507979.17612,762068.00938 3507992.51335,762096.77018 3508005.94625,762125.45298 3508020.65364,762155.07916 3508028.70267,762169.82452 3508028.70267,762169.82452 3508034.95893,762181.26966 3508040.73521,762191.51447 3508065.69299,762236.32754 3508084.60971,762270.82939 3508089.43442,762279.34073 3508090.55610,762281.55208 3508109.78928,762320.97976 3508119.11278,762341.49466 3508128.52580,762362.81010 3508139.25440,762388.03801 3508144.83577,762400.61828 3508149.76957,762413.17724 3508153.89922,762424.31395 3508161.04671,762446.11078 3508164.73814,762459.49444 3508168.31293,762473.62334 3508171.40954,762487.84189 3508174.09496,762502.67266 3508176.23713,762518.39385 3508179.32983,762540.02974 3508180.54585,762561.53490 3508180.91679,762573.73349 3508181.07407,762585.75445 3508180.64543,762604.77102 3508179.63375,762617.56100 3508178.51527,762627.76006 3508177.18972,762637.25884 3508175.04565,762650.68432 3508172.41506,762663.55448 3508169.45986,762675.86909 3508166.15780,762687.51698 3508162.82426,762697.76373 3508159.38691,762707.47685 3508155.40565,762717.65782 3508151.07791,762727.43895 3508147.88703,762734.59400 3508144.30614,762741.77186 3508141.46609,762747.26946 3508138.28787,762753.01220 3508131.80605,762764.33104 3508123.90540,762776.70836 3508117.79576,762785.88041 3508111.01620,762794.90885 3508104.28756,762803.54799 3508089.35806,762820.59483 3508073.95574,762836.44130 3508062.46855,762847.18897 3508058.20516,762850.68689 3508049.83368,762858.22739 3508049.24558,762858.67305 3508028.46342,762874.56044 3508006.35630,762890.32731 3508004.88554,762891.10783 3507980.41660,762907.35613 3507805.82679,763011.27649 3507791.57576,763019.74774 3507778.31790,763027.98405 3507751.02962,763044.68006 3507723.68967,763061.38712 3507697.03370,763077.87070 3507650.33949,763106.79180 3507612.56375,763129.55086 3507588.21565,763144.22930 3507533.79804,763177.21877 3507479.50469,763210.04073 3507453.18525,763226.06677 3507371.24759,763275.91618 3507357.95879,763283.94024 3507356.68647,763284.65361 3507356.20845,763284.94337 3507318.66546,763307.39989 3507291.70530,763323.82633 3507243.95505,763353.19020 3507242.42535,763354.10404 3507153.62888,763407.47311 3507119.60732,763428.02223 3507104.75834,763436.73713 3507083.12819,763449.33042 3507062.06356,763461.03329 3507039.04943,763473.55030 3507025.70642,763480.17247 3506991.39992,763497.21823 3506924.80601,763527.77035 3506872.63711,763552.03220 3506782.36914,763593.02014 3506684.59649,763637.52957 3506661.35694,763647.47648 3506629.70826,763660.68034 3506614.66309,763666.45838 3506590.83318,763675.29364 3506574.45541,763680.81736 3506558.52602,763685.85121 3506540.79340,763690.96495 3506523.25906,763695.72255 3506502.06720,763701.02922 3506491.51541,763703.67691 3506481.14731,763706.04636 3506433.89554,763714.37404 3506417.52913,763717.18390 3506343.41645,763729.86715 3506285.31691,763739.95167 3506204.52893,763753.77480 3506140.12947,763764.92118 3506083.59664,763774.66829 3506038.81607,763782.26715 3505973.23787,763793.02366 3505903.88522,763805.47366 3505819.52615,763819.92884 3505780.55827,763826.10735 3505760.18720,763829.05284 3505739.49945,763831.84289 3505727.09862,763833.57915 3505714.42531,763835.17109 3505689.37282,763838.09883 3505639.01627,763842.71984 3505603.89376,763845.00114 3505538.36718,763849.93654 3505437.55589,763857.14047 3505366.80303,763862.12338 3505337.29629,763864.23086 3505276.65609,763868.50248 3505207.60308,763873.29275 3505148.79582,763877.92827 3505125.12593,763880.06267 3505109.40511,763881.73386 3505094.61922,763883.55984 3505080.14993,763885.50782 3505065.42323,763887.70064 3505050.31417,763890.33859 3505036.11785,763893.02016 3505024.82870,763895.38774 3505020.03787,763896.47068 3505014.65832,763897.69870 3505006.27632,763899.73005 3504998.59348,763901.66068 3504982.82321,763905.80028 3504971.47599,763909.14640 3504961.30627,763912.26905 3504943.57953,763918.15616 3504928.01638,763923.56315 3504909.82644,763930.14003 3504893.71921,763936.33694 3504858.38553,763950.85732 3504832.00674,763961.90026 3504812.03685,763970.34656 3504809.83676,763971.26031 3504763.96612,763990.65978 3504702.06924,764017.20041 3504638.16986,764044.02001 3504611.57680,764055.15105 3504577.26531,764070.28044 3504556.56600,764078.82650 3504535.40281,764087.26166 3504508.46978,764097.18036 3504481.16810,764106.47648 3504454.71911,764114.37062 3504439.08776,764118.58642 3504427.57740,764121.36443 3504392.12576,764129.22083 3504376.80986,764132.15737 3504360.75755,764134.71635 3504345.73543,764136.84079 3504329.65333,764138.97712 3504304.73812,764141.23134 3504285.27661,764142.46936 3504264.78448,764143.59689 3504249.75349,764143.79725 3504243.60711,764143.85746 3504209.54715,764142.95992 3504193.06527,764142.10477 3504177.66530,764141.03749 3504150.05939,764138.01082 3504123.28520,764134.84996 3504069.05827,764126.52669 3503984.16956,764113.14254 3503847.30750,764091.50797 3503700.25790,764068.15308 3503695.13421,764067.37800 3503621.77554,764055.73785 3503566.74753,764046.99878 3503557.41298,764045.44780 3503500.79463,764035.73048 3503465.47406,764030.44777 3503309.96739,764002.43949 3503255.92663,763993.51887 3503255.56590,763993.44124 3503254.88865,763993.33042 3503230.76484,763988.94054 3503202.48983,763984.95324 3503180.52389,763982.49688 3503160.55314,763980.75102 3503147.25911,763979.89103 3503133.31749,763979.30937 3503112.45696,763979.12069 3503103.15306,763979.31483 3503093.35611,763979.74276 3503083.26477,763980.24867 3503072.50380,763981.13302 3503061.55890,763982.18426 3503050.11369,763983.65831 3503039.11743,763985.04315 3503029.01926,763986.57204 3503009.37531,763990.27447 3502993.13922,763993.69702 3502977.68335,763997.09687 3502946.94877,764004.96391 3502864.80606,764027.18004 3502845.33935,764032.53874 3502784.46606,764049.28287 3502692.16536,764074.28154 3502571.48370,764107.24268 3502537.49504,764116.51012 3502522.87797,764120.51997 3502498.96508,764127.00260 3502483.76652,764131.16828 3502473.55807,764133.95283 3502431.32578,764145.55849 3502409.77527,764151.37250 3502387.56975,764157.56480 3502343.29830,764169.65995 3502262.24754,764191.72224 3502227.46294,764201.19940 3502110.95655,764233.07032 3502060.96489,764246.73333 3501937.73650,764280.44906 3501929.17633,764283.02077 3501904.69582,764291.19135 3501885.81656,764297.71417 3501872.63435,764302.82277 3501860.23983,764308.10900 3501847.57297,764313.58434 3501836.23845,764318.97027 3501826.60415,764323.74400 3501816.57982,764328.94042 3501806.74687,764334.17012 3501797.98863,764339.33274 3501788.79620,764344.94030 3501779.76570,764350.57004 3501767.92384,764358.32462 3501753.20446,764368.60439 3501745.27813,764374.37830 3501737.67566,764380.10761 3501732.09716,764384.57970 3501711.33592,764401.24429 3501695.30685,764414.37112 3501665.22861,764440.29045 3501651.00265,764452.68268 3501630.81543,764470.46997 3501602.15701,764495.19867 3501574.88945,764519.15954 3501549.83694,764541.17361 3501539.17263,764550.53985 3501529.78893,764558.88265 3501527.31603,764561.02954 3501527.31603,764561.02954 3501497.75881,764586.63646 3501468.00266,764612.65473 3501445.18674,764632.63273 3501423.43786,764651.67625 3501422.82697,764652.19906 3501406.48758,764666.37045 3501341.32810,764723.67824 3501284.05750,764773.51061 3501179.65616,764864.24185 3501122.63298,764914.05027 3500949.83499,765065.62967 3500949.74666,765065.70753 3500940.29493,765073.88254 3500880.58793,765125.57938 3500826.31266,765173.23812 3500801.67383,765194.40363 3500799.12678,765196.76149 3500769.55562,765223.08738 3500746.45493,765242.82902 3500740.87481,765247.53365 3500737.70930,765250.21406 3500736.80382,765250.98148 3500684.19669,765292.50018 3500634.14313,765329.78125 3500626.21431,765335.76486 3500600.66826,765355.31711 3500585.57616,765367.18406 3500564.22641,765385.55697 3500556.17974,765392.73037 3500541.62493,765404.74171 3500525.44303,765418.05423 3500488.89716,765446.81460 3500478.05262,765455.65616 3500452.86635,765476.13070 3500422.06985,765501.94330 3500406.08622,765515.82261",
                    "interchange": {
                        "desc": "Fussweg",
                        "type": "100",
                        "path": "3500404.49302,765516.03446 3500407.54000,765513.46000 3500406.13000,765511.60000 3500402.88000,765508.69000 3500399.86667,765511.35222 3500400.63314,765510.67505"
                    },
                    "turnInst": [
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "LEAVE",
                            "name": "Ausstieg S-Bahn rechts",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "17",
                            "dis": "0",
                            "cDis": "10",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "0",
                            "fPCIdx": "0",
                            "tPCIdx": "0",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500404.00000,765516.00000"
                        },
                        {
                            "dir": "STRAIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Bahnsteig",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "227",
                            "tTime": "17",
                            "ctTime": "17",
                            "dis": "10",
                            "cDis": "10",
                            "dUp": "1",
                            "dDown": "1",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "3",
                            "fPCIdx": "0",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500404.00000,765516.00000"
                        },
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "ENTER",
                            "name": "Einstieg S-Bahn",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "17",
                            "dis": "0",
                            "cDis": "10",
                            "niveau": "0",
                            "fPLIdx": "3",
                            "tPLIdx": "3",
                            "fPCIdx": "5",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500401.00000,765511.00000"
                        }
                    ]
                },
                {
                    "timeMinute": "5",
                    "points": [
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "platformName": "Gleis 5",
                            "plannedPlatformName": "Gleis 5",
                            "place": "Böblingen",
                            "nameWithPlace": "Böblingen",
                            "usage": "departure",
                            "pointType": "Gleis",
                            "omc": "8115003",
                            "placeID": "1",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:34",
                                "timeSec": "10:34:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:34",
                                "rtTimeSec": "10:34:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1034",
                                "timeSec": "103400",
                                "rtDate": "20200307",
                                "rtTime": "1034",
                                "rtTimeSec": "103400"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C33.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uboebl.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "5",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:5",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500398.00000,765509.00000",
                                "niveau": "0"
                            }
                        },
                        {
                            "name": "Maichingen",
                            "nameWO": "Maichingen",
                            "platformName": "Gleis 1",
                            "plannedPlatformName": "Gleis 1",
                            "place": "Maichingen",
                            "nameWithPlace": "Maichingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8115045",
                            "placeID": "5",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:39",
                                "timeSec": "10:39:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:39",
                                "rtTimeSec": "10:39:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1039",
                                "timeSec": "103900",
                                "rtDate": "20200307",
                                "rtTime": "1039",
                                "rtTimeSec": "103900"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C34.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uMaich.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5003198",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3198",
                                "areaGid": "de:08115:3198:1",
                                "pointGid": "de:08115:3198:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3497838.00000,761770.00000",
                                "niveau": "0"
                            }
                        }
                    ],
                    "mode": {
                        "name": "S-Bahn S60",
                        "number": "S60",
                        "symbol": "S60",
                        "product": "S-Bahn",
                        "productId": "0",
                        "type": "2",
                        "code": "1",
                        "mtSubcode": "0",
                        "destination": "Schwabstraße",
                        "destID": "5006052",
                        "desc": "Böblingen - Renningen (- Stuttgart)",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "10",
                            "line": "10060",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:10060: :H:j20",
                            "tripCode": "7023",
                            "operator": "DB",
                            "opCode": "10",
                            "isTTB": "1",
                            "isSTT": "1",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 5",
                            "desc": "",
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "5",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:5",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500398.00000,765509.00000",
                                "niveau": "0",
                                "depDateTime": "20200307 10:34",
                                "depDateTimeSec": "20200307 10:34:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Sindelfingen",
                            "nameWO": "Sindelfingen",
                            "place": "Sindelfingen",
                            "nameWithPlace": "",
                            "omc": "8115045",
                            "placeID": "9",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003201",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3201",
                                "areaGid": "de:08115:3201:1",
                                "pointGid": "de:08115:3201:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3500021.00000,763745.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 10:36",
                                "arrDateTimeSec": "20200307 10:36:00",
                                "depDateTime": "20200307 10:37",
                                "depDateTimeSec": "20200307 10:37:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Maichingen",
                            "nameWO": "Maichingen",
                            "place": "Maichingen",
                            "nameWithPlace": "",
                            "omc": "8115045",
                            "placeID": "5",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003198",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3198",
                                "areaGid": "de:08115:3198:1",
                                "pointGid": "de:08115:3198:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3497838.00000,761770.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 10:39",
                                "arrDateTimeSec": "20200307 10:39:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3500398.38433,765509.33994 3500414.23545,765495.74980 3500415.13366,765495.02691 3500446.22463,765468.80288 3500468.57653,765451.85374 3500479.40635,765442.98996 3500488.61655,765436.53940 3500510.45288,765420.49089 3500524.11713,765410.88171 3500549.46507,765393.13132 3500562.54759,765384.03364 3500585.00921,765366.78378 3500600.66826,765355.31711 3500626.21431,765335.76486 3500634.14313,765329.78125 3500647.57863,765319.48233 3500660.68270,765308.53844 3500668.12545,765301.95434 3500675.28840,765295.27018 3500684.67450,765286.03919 3500692.76483,765277.24203 3500693.89851,765276.02978 3500707.74525,765258.95836 3500714.00965,765250.35043 3500723.61576,765235.23667 3500732.00701,765219.97848 3500736.69563,765210.18085 3500745.73406,765190.00735 3500753.24861,765171.20184 3500754.18331,765168.73300 3500758.05454,765158.29047 3500763.24269,765140.74184 3500767.32644,765123.05992 3500769.49659,765109.95983 3500770.99673,765096.59294 3500771.85637,765083.42631 3500772.19393,765075.01926 3500772.38474,765070.40428 3500772.49336,765056.70396 3500772.17604,765051.01037 3500771.66682,765041.69157 3500769.82387,765023.32095 3500766.82509,765005.06168 3500763.00927,764987.87008 3500758.03764,764970.70087 3500753.18428,764957.02343 3500747.85980,764943.50173 3500741.41627,764929.65768 3500734.18508,764916.13621 3500724.72299,764900.47989 3500714.49540,764885.64656 3500707.15438,764876.07281 3500702.36844,764870.40199 3500695.64612,764863.01885 3500685.67686,764852.60023 3500675.42789,764842.21498 3500664.79625,764832.83059 3500653.87757,764823.74646 3500646.29419,764817.76453 3500640.59562,764813.35036 3500632.66627,764807.46854 3500613.94370,764794.14829 3500595.99427,764781.41729 3500578.34667,764767.86329 3500561.26596,764753.71981 3500552.66665,764745.68058 3500546.67363,764739.83181 3500532.81750,764725.28761 3500519.78588,764710.02047 3500507.56408,764694.19722 3500496.33610,764677.53983 3500485.78544,764660.53763 3500485.47620,764659.94827 3500482.51640,764654.76641 3500477.71592,764646.17074 3500470.59612,764632.22634 3500461.60609,764612.81085 3500453.39642,764592.93935 3500444.26612,764566.34007 3500436.33563,764537.08292 3500432.28550,764518.65673 3500429.03773,764499.44094 3500426.60705,764479.50226 3500425.13337,764459.64136 3500424.42505,764436.46652 3500424.78414,764413.30273 3500425.33577,764406.61934 3500426.02622,764384.96790 3500427.15832,764363.21635 3500431.10598,764288.12009 3500432.87685,764243.66065 3500432.86938,764242.07043 3500432.87664,764240.71375 3500432.92800,764238.40070 3500435.58886,764184.63343 3500434.70355,764157.03268 3500432.70727,764136.80484 3500430.19588,764118.51197 3500426.96327,764102.12074 3500421.06557,764079.07970 3500413.49705,764056.75048 3500403.78640,764031.65240 3500393.26651,764012.13680 3500380.70759,763989.84121 3500365.92582,763967.59020 3500353.34543,763952.56728 3500335.89945,763933.26325 3500319.90386,763918.14036 3500303.48886,763904.16284 3500294.01535,763897.27976 3500276.24620,763885.15934 3500258.99974,763873.45028 3500219.81823,763847.12976 3500214.38601,763843.79382 3500202.55733,763836.68826 3500185.94423,763827.01399 3500152.77716,763810.27861 3500133.40401,763799.36989 3500078.62672,763773.07087 3500063.49350,763765.69815 3500040.33739,763754.39991 3500020.93521,763744.71404 3500020.93521,763744.71404 3500007.74529,763738.11961 3499994.81302,763732.05892 3499989.58713,763729.63464 3499983.34550,763726.73216 3499955.33924,763712.50886 3499912.97311,763692.07995 3499863.52670,763669.10394 3499812.57926,763644.43714 3499766.09986,763621.73840 3499700.80835,763593.16662 3499672.73722,763579.03087 3499653.27747,763568.23168 3499627.60623,763551.16007 3499588.79829,763520.44260 3499570.61301,763499.90175 3499561.72281,763489.77033 3499540.96981,763460.68870 3499529.42370,763439.77020 3499518.30464,763418.00656 3499491.20363,763355.91880 3499482.44758,763332.50950 3499474.03747,763309.60064 3499466.19382,763289.87225 3499457.26833,763270.07702 3499450.88882,763255.94233 3499443.50827,763243.09749 3499434.75893,763229.32951 3499425.57526,763216.95151 3499418.82734,763207.85428 3499410.25447,763196.69957 3499403.73463,763188.73663 3499400.83524,763185.63372 3499390.35625,763174.61220 3499375.82976,763161.14371 3499365.69650,763152.39076 3499354.84935,763143.92683 3499338.41656,763132.92674 3499328.94545,763126.80933 3499318.83407,763120.65847 3499304.85911,763112.93912 3499297.95627,763109.16840 3499290.13348,763105.49764 3499279.05792,763100.48086 3499268.06325,763096.10905 3499246.09597,763087.91028 3499201.66852,763071.42344 3499157.17507,763055.08080 3499113.44721,763039.06042 3499062.34588,763020.15825 3499051.36620,763016.09739 3498988.46884,762992.89999 3498863.56605,762946.99256 3498659.13993,762871.89462 3498556.66401,762834.23714 3498504.12419,762814.64003 3498479.06865,762804.98063 3498466.87587,762799.75065 3498453.93261,762794.03113 3498442.51268,762788.48994 3498431.16641,762782.77083 3498416.30311,762774.87107 3498398.63683,762764.11252 3498382.22901,762753.43212 3498363.82769,762740.19338 3498348.07545,762727.91174 3498332.19862,762714.17324 3498316.49876,762699.50063 3498306.43464,762689.40021 3498297.50373,762679.66709 3498285.47614,762665.27354 3498271.55816,762648.27719 3498257.56686,762630.69141 3498232.19632,762597.50000 3498202.20674,762557.99057 3498174.18886,762521.17278 3498147.00311,762483.74350 3498094.70713,762410.94253 3498068.87559,762375.92646 3498046.65595,762345.14844 3498029.94503,762323.07958 3497997.83964,762282.03367 3497957.31448,762226.83928 3497937.78703,762201.96676 3497918.68738,762174.83688 3497910.02347,762163.50189 3497901.76474,762151.04388 3497895.50674,762140.59942 3497890.46964,762131.76788 3497885.07966,762122.11329 3497880.21953,762112.41442 3497877.78558,762108.08764 3497869.67616,762090.44752 3497861.65542,762071.94003 3497853.80465,762051.69781 3497847.29273,762032.50142 3497843.58922,762019.60028 3497839.72473,762004.45274 3497835.00854,761984.62317 3497830.64654,761962.33612 3497828.27703,761944.11993 3497828.22569,761943.68621 3497827.06698,761933.83305 3497826.19602,761922.00057 3497825.27646,761902.78411 3497824.82690,761885.91424 3497825.00992,761869.58951 3497825.87725,761853.19834 3497828.26411,761827.14410 3497829.72536,761816.00200 3497831.58427,761803.97043 3497835.08667,761785.10042 3497836.99582,761776.28267 3497837.15797,761775.55990 3497838.20469,761770.70068"
                }
            ],
            "itdFare": {
                "fares": {
                    "fare": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "currency": "EUR",
                        "unitName": "Zonen",
                        "fareAdult": "4.20",
                        "fareChild": "2.10",
                        "unitsAdult": "3",
                        "unitsChild": "3",
                        "fareBikeAdult": "",
                        "fareBikeChild": "",
                        "unitsBikeAdult": "",
                        "unitsBikeChild": "",
                        "levelAdult": "",
                        "levelChild": "",
                        "idAdult": "3",
                        "idChild": "10",
                        "note": "",
                        "genericTicketGroups": [
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTicket Mobil"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "3.97"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "1.97"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "17"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "24"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "4er-Ticket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.90"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "7.90"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "32"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "39"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTagesTicket (Automat)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "8.60"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "185"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTagesTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "8.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "190"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "GruppenTagesTicket (Automat)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "195"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "GruppenTagesTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.50"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "200"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "WochenTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "38.60"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "52"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "MonatsTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "115.20"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "59"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "JahresTicket (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1152.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "66"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "JahresTicket (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1283.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "73"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "MonatsTicket für Schüler, Auszubildende, Studenten"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "83.50"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "80"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "SeniorenTicket (MonatsTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "56.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "85"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "SeniorenTicket (JahresTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "560.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "87"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1094.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "91"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (persönlich) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "91.20"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "98"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1219.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "105"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (übertragbar) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "101.57"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "112"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1036.80"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "141"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (persönlich) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "86.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "148"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1154.76"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "155"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (übertragbar) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "96.23"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "162"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (MonatsTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "87.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "133"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (JahresTicket) (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "877.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "119"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (JahresTicket) (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1008.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "126"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "StudiTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "Netz"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "207.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "138"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            }
                        ]
                    }
                },
                "tickets": {
                    "ticket": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "currency": "EUR",
                        "weekAdult": "",
                        "weekChild": "",
                        "monthAdult": "",
                        "monthChild": "",
                        "weekEducation": "",
                        "monthEducation": "",
                        "yearAdults": "",
                        "yearChildren": "",
                        "yearStudents": "",
                        "dayAdults": "",
                        "dayChildren": "",
                        "dayStudents": "",
                        "levelAdult": "3",
                        "levelChild": "3",
                        "genericTickets": null
                    }
                },
                "tariffZones": {
                    "tariffZone": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "neutralZone": "",
                        "zones": [
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "1"
                                    }
                                }
                            },
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "2"
                                    }
                                }
                            },
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "3"
                                    }
                                }
                            }
                        ]
                    }
                },
                "specialTickets": null
            },
            "attrs": []
        },
        {
            "distance": "0",
            "duration": "00:35",
            "interchange": "2",
            "desc": "1",
            "optValue": "0",
            "legs": [
                {
                    "timeMinute": "3",
                    "points": [
                        {
                            "name": "Wallgraben",
                            "nameWO": "Wallgraben",
                            "platformName": "",
                            "plannedPlatformName": "",
                            "place": "Stuttgart",
                            "nameWithPlace": "Wallgraben",
                            "usage": "departure",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:34",
                                "timeSec": "10:34:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:34",
                                "rtTimeSec": "10:34:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1034",
                                "timeSec": "103400",
                                "rtDate": "20200307",
                                "rtTime": "1034",
                                "rtTimeSec": "103400"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C31.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uWall.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5000355",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:355",
                                "areaGid": "de:08111:355:1",
                                "pointGid": "de:08111:355:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3509291.00000,761162.00000",
                                "niveau": "1"
                            }
                        },
                        {
                            "name": "Vaihingen Bf",
                            "nameWO": "Vaihingen Bf",
                            "platformName": "Gleis 12",
                            "plannedPlatformName": "Gleis 12",
                            "place": "Stuttgart",
                            "nameWithPlace": "Vaihingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:37",
                                "timeSec": "10:37:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:37",
                                "rtTimeSec": "10:37:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1037",
                                "timeSec": "103700",
                                "rtDate": "20200307",
                                "rtTime": "1037",
                                "rtTimeSec": "103700"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C32.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uvaih.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5006002",
                                "area": "3",
                                "platform": "12",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:3",
                                "pointGid": "de:08111:6002:3:12",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508318.00000,761237.00000",
                                "niveau": "1"
                            }
                        }
                    ],
                    "mode": {
                        "name": "Stadtbahn U3",
                        "number": "U3",
                        "symbol": "U3",
                        "product": "Stadtbahn",
                        "productId": "2",
                        "type": "1",
                        "code": "3",
                        "mtSubcode": "0",
                        "destination": "Vaihingen Bf",
                        "destID": "5006002",
                        "desc": "Plieningen - Möhringen - Vaihingen",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "20",
                            "line": "20003",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:20003: :H:j20",
                            "tripCode": "61",
                            "operator": "SSB",
                            "opCode": "01",
                            "isTTB": "1",
                            "isSTT": "1",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Wallgraben",
                            "nameWO": "Wallgraben",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "",
                            "desc": "",
                            "ref": {
                                "id": "5000355",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:355",
                                "areaGid": "de:08111:355:1",
                                "pointGid": "de:08111:355:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3509291.00000,761162.00000",
                                "niveau": "1",
                                "depDateTime": "20200307 10:34",
                                "depDateTimeSec": "20200307 10:34:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Jurastraße",
                            "nameWO": "Jurastraße",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "",
                            "desc": "",
                            "ref": {
                                "id": "5000356",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:356",
                                "areaGid": "de:08111:356:1",
                                "pointGid": "de:08111:356:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508699.00000,760949.00000",
                                "niveau": "1",
                                "arrDateTime": "20200307 10:35",
                                "arrDateTimeSec": "20200307 10:35:00",
                                "depDateTime": "20200307 10:35",
                                "depDateTimeSec": "20200307 10:35:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Vaihingen Bf",
                            "nameWO": "Vaihingen Bf",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 12",
                            "desc": "",
                            "ref": {
                                "id": "5006002",
                                "area": "3",
                                "platform": "12",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:3",
                                "pointGid": "de:08111:6002:3:12",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508318.00000,761237.00000",
                                "niveau": "1",
                                "arrDateTime": "20200307 10:37",
                                "arrDateTimeSec": "20200307 10:37:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "footpath": [
                        {
                            "position": "AFTER",
                            "duration": "2",
                            "dTM": "20",
                            "footpathElem": [
                                {
                                    "description": "",
                                    "type": "STAIRS",
                                    "lF": "1",
                                    "lT": "-1",
                                    "level": "DOWN",
                                    "orig": {
                                        "stopID": "5006002",
                                        "area": "3",
                                        "platform": "",
                                        "x": "3508318.00000",
                                        "y": "761237.00000",
                                        "mapName": "NBWT",
                                        "georef": "1000253087:31:NBWT:100"
                                    },
                                    "dest": {
                                        "stopID": "5006002",
                                        "area": "80",
                                        "x": "3508378.00000",
                                        "y": "761237.00000",
                                        "mapName": "NBWT",
                                        "georef": "0:-1:NBWT:100"
                                    }
                                },
                                {
                                    "description": "",
                                    "type": "STAIRS",
                                    "lF": "-1",
                                    "lT": "1",
                                    "level": "UP",
                                    "orig": {
                                        "stopID": "5006002",
                                        "area": "80",
                                        "platform": "",
                                        "x": "3508378.00000",
                                        "y": "761235.00000",
                                        "mapName": "NBWT",
                                        "georef": "0:-1:NBWT:100"
                                    },
                                    "dest": {
                                        "stopID": "5006002",
                                        "area": "1",
                                        "x": "3508457.00000",
                                        "y": "761235.00000",
                                        "mapName": "NBWT",
                                        "georef": "1000253094:119:NBWT:100"
                                    }
                                }
                            ]
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3509291.05412,761162.56014 3509255.41310,761160.59495 3509239.77803,761159.84220 3509223.89988,761158.90077 3509209.29275,761156.88965 3509198.52763,761155.85081 3509187.41591,761154.31209 3509179.62934,761152.61224 3509170.41472,761150.43653 3509149.23762,761143.80984 3509081.83669,761119.29829 3509066.00849,761112.74049 3508998.66655,761087.84975 3508865.45541,761037.77439 3508847.84485,761029.65080 3508834.71442,761021.34219 3508827.92757,761014.24686 3508812.40775,760983.42300 3508807.69915,760973.88900 3508803.77594,760967.90121 3508800.18599,760963.31407 3508795.28639,760958.64001 3508789.74752,760954.45624 3508784.83645,760951.85060 3508779.66876,760949.80138 3508774.48746,760948.45276 3508767.42990,760946.92913 3508760.22687,760946.47329 3508740.48714,760945.56986 3508733.86652,760945.90263 3508717.23451,760947.02934 3508699.11729,760948.71432 3508699.11729,760948.71432 3508697.77854,760948.83871 3508679.17721,760951.46961 3508664.10760,760954.40639 3508658.41580,760955.94978 3508653.80578,760957.71390 3508649.11653,760960.57907 3508643.90546,760963.78977 3508636.66838,760969.91713 3508568.00915,761039.02457 3508538.60683,761065.48035 3508477.98549,761114.37970 3508436.17735,761145.09051 3508418.05409,761157.98402 3508401.05527,761170.13071 3508352.63648,761208.66844 3508318.84392,761237.76512",
                    "interchange": {
                        "desc": "Fussweg",
                        "type": "100",
                        "path": "3508318.00000,761237.00000 3508318.38653,761236.30453 3508340.50000,761217.18000 3508339.58000,761216.21000 3508338.12000,761214.56000 3508349.56000,761205.15000 3508352.64000,761208.66000 3508355.17000,761211.38000 3508358.89000,761215.59000 3508362.26000,761219.37000 3508366.58000,761219.45000 3508373.46000,761227.15000 3508372.71000,761227.81000 3508376.12000,761231.53000 3508390.79000,761218.72000 3508398.57000,761211.94000 3508400.94000,761209.74000 3508420.58000,761191.53000 3508442.41000,761170.98000 3508459.59655,761154.80069 3508457.00000,761158.00000"
                    },
                    "turnInst": [
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "LEAVE",
                            "name": "Ausstieg U-Bahn rechts",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "30",
                            "dis": "0",
                            "cDis": "33",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "0",
                            "fPCIdx": "0",
                            "tPCIdx": "0",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508318.00000,761237.00000"
                        },
                        {
                            "dir": "STRAIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Vaihingen",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "229",
                            "tTime": "30",
                            "ctTime": "30",
                            "dis": "33",
                            "cDis": "33",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "1",
                            "fPCIdx": "0",
                            "tPCIdx": "4",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508318.00000,761237.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Weg im Geb�ude",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "231",
                            "tTime": "13",
                            "ctTime": "43",
                            "dis": "15",
                            "cDis": "48",
                            "niveau": "0",
                            "fPLIdx": "2",
                            "tPLIdx": "2",
                            "fPCIdx": "4",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "BUILDING_WAY"
                                }
                            ],
                            "coords": "3508338.00000,761215.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "319",
                            "tTime": "34",
                            "ctTime": "77",
                            "dis": "34",
                            "cDis": "82",
                            "niveau": "0",
                            "fPLIdx": "3",
                            "tPLIdx": "8",
                            "fPCIdx": "5",
                            "tPCIdx": "11",
                            "guideSigns": null,
                            "attrs": [],
                            "coords": "3508350.00000,761205.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Bahnsteig",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "49",
                            "tTime": "106",
                            "ctTime": "183",
                            "dis": "119",
                            "cDis": "201",
                            "dUp": "1",
                            "dDown": "1",
                            "niveau": "0",
                            "fPLIdx": "9",
                            "tPLIdx": "9",
                            "fPCIdx": "11",
                            "tPCIdx": "20",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508373.00000,761228.00000"
                        },
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "ENTER",
                            "name": "Einstieg S-Bahn",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "183",
                            "dis": "0",
                            "cDis": "201",
                            "niveau": "0",
                            "fPLIdx": "9",
                            "tPLIdx": "9",
                            "fPCIdx": "20",
                            "tPCIdx": "20",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508457.00000,761158.00000"
                        }
                    ]
                },
                {
                    "timeMinute": "9",
                    "points": [
                        {
                            "name": "Vaihingen",
                            "nameWO": "Vaihingen",
                            "platformName": "Gleis 1",
                            "plannedPlatformName": "Gleis 1",
                            "place": "Stuttgart",
                            "nameWithPlace": "Vaihingen",
                            "usage": "departure",
                            "pointType": "Gleis",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:50",
                                "timeSec": "10:50:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:50",
                                "rtTimeSec": "10:50:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1050",
                                "timeSec": "105000",
                                "rtDate": "20200307",
                                "rtTime": "1050",
                                "rtTimeSec": "105000"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C32.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uvaih.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5006002",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:1",
                                "pointGid": "de:08111:6002:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508457.00000,761158.00000",
                                "niveau": "1"
                            }
                        },
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "platformName": "Gleis 4",
                            "plannedPlatformName": "Gleis 4",
                            "place": "Böblingen",
                            "nameWithPlace": "Böblingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8115003",
                            "placeID": "1",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "10:59",
                                "timeSec": "10:59:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "10:59",
                                "rtTimeSec": "10:59:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1059",
                                "timeSec": "105900",
                                "rtDate": "20200307",
                                "rtTime": "1059",
                                "rtTimeSec": "105900"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C33.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uboebl.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "4",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:4",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500406.00000,765516.00000",
                                "niveau": "0"
                            }
                        }
                    ],
                    "mode": {
                        "name": "S-Bahn S1",
                        "number": "S1",
                        "symbol": "S1",
                        "product": "S-Bahn",
                        "productId": "0",
                        "type": "2",
                        "code": "1",
                        "mtSubcode": "0",
                        "destination": "Herrenberg",
                        "destID": "5004512",
                        "desc": "Kirchheim (T) - Plochingen - Stuttgart - Herrenberg",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "10",
                            "line": "10001",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:10001: :H:j20",
                            "tripCode": "7123",
                            "operator": "DB",
                            "opCode": "10",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Vaihingen",
                            "nameWO": "Vaihingen",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5006002",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:1",
                                "pointGid": "de:08111:6002:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508457.00000,761158.00000",
                                "niveau": "1",
                                "depDateTime": "20200307 10:50",
                                "depDateTimeSec": "20200307 10:50:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Rohr",
                            "nameWO": "Rohr",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 2",
                            "desc": "",
                            "ref": {
                                "id": "5006001",
                                "area": "1",
                                "platform": "2",
                                "gid": "de:08111:6001",
                                "areaGid": "de:08111:6001:1",
                                "pointGid": "de:08111:6001:1:2",
                                "zone": "vvs:1|2",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "2"
                                    }
                                ],
                                "coords": "3508029.00000,762170.00000",
                                "niveau": "2",
                                "arrDateTime": "20200307 10:51",
                                "arrDateTimeSec": "20200307 10:51:00",
                                "depDateTime": "20200307 10:52",
                                "depDateTimeSec": "20200307 10:52:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Goldberg",
                            "nameWO": "Goldberg",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003212",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3212",
                                "areaGid": "de:08115:3212:1",
                                "pointGid": "de:08115:3212:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3501526.00000,764560.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 10:57",
                                "arrDateTimeSec": "20200307 10:57:00",
                                "depDateTime": "20200307 10:57",
                                "depDateTimeSec": "20200307 10:57:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 4",
                            "desc": "",
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "4",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:4",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500406.00000,765516.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 10:59",
                                "arrDateTimeSec": "20200307 10:59:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "footpath": [
                        {
                            "position": "AFTER",
                            "duration": "0",
                            "dTM": "0"
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3508457.41476,761158.14743 3508443.17670,761171.46888 3508402.05764,761210.77451 3508391.80793,761219.85298 3508374.26925,761235.23645 3508369.21340,761239.20286 3508331.75362,761271.09630 3508303.01837,761292.49004 3508241.25636,761334.22691 3508197.80792,761362.15821 3508161.11629,761387.19918 3508145.39570,761398.85394 3508130.56756,761412.08648 3508115.49810,761426.38688 3508104.76520,761437.72297 3508086.77706,761458.79986 3508066.44876,761484.77304 3508043.16315,761521.48161 3508022.72329,761557.25191 3508019.34706,761563.06160 3507992.57613,761612.14087 3507981.60554,761637.90028 3507972.90417,761660.67617 3507957.47304,761711.37390 3507955.72374,761717.90408 3507953.77699,761725.29081 3507947.84643,761751.25431 3507945.32826,761765.63661 3507943.51961,761777.05987 3507941.91750,761788.84980 3507938.12470,761822.92821 3507936.31679,761866.22267 3507935.94650,761885.41709 3507939.62978,761924.97846 3507941.45896,761938.52059 3507949.26406,761978.91017 3507957.88839,762010.55790 3507974.72430,762057.57358 3507979.17612,762068.00938 3507992.51335,762096.77018 3508005.94625,762125.45298 3508020.65364,762155.07916 3508028.70267,762169.82452 3508028.70267,762169.82452 3508034.95893,762181.26966 3508040.73521,762191.51447 3508065.69299,762236.32754 3508084.60971,762270.82939 3508089.43442,762279.34073 3508090.55610,762281.55208 3508109.78928,762320.97976 3508119.11278,762341.49466 3508128.52580,762362.81010 3508139.25440,762388.03801 3508144.83577,762400.61828 3508149.76957,762413.17724 3508153.89922,762424.31395 3508161.04671,762446.11078 3508164.73814,762459.49444 3508168.31293,762473.62334 3508171.40954,762487.84189 3508174.09496,762502.67266 3508176.23713,762518.39385 3508179.32983,762540.02974 3508180.54585,762561.53490 3508180.91679,762573.73349 3508181.07407,762585.75445 3508180.64543,762604.77102 3508179.63375,762617.56100 3508178.51527,762627.76006 3508177.18972,762637.25884 3508175.04565,762650.68432 3508172.41506,762663.55448 3508169.45986,762675.86909 3508166.15780,762687.51698 3508162.82426,762697.76373 3508159.38691,762707.47685 3508155.40565,762717.65782 3508151.07791,762727.43895 3508147.88703,762734.59400 3508144.30614,762741.77186 3508141.46609,762747.26946 3508138.28787,762753.01220 3508131.80605,762764.33104 3508123.90540,762776.70836 3508117.79576,762785.88041 3508111.01620,762794.90885 3508104.28756,762803.54799 3508089.35806,762820.59483 3508073.95574,762836.44130 3508062.46855,762847.18897 3508058.20516,762850.68689 3508049.83368,762858.22739 3508049.24558,762858.67305 3508028.46342,762874.56044 3508006.35630,762890.32731 3508004.88554,762891.10783 3507980.41660,762907.35613 3507805.82679,763011.27649 3507791.57576,763019.74774 3507778.31790,763027.98405 3507751.02962,763044.68006 3507723.68967,763061.38712 3507697.03370,763077.87070 3507650.33949,763106.79180 3507612.56375,763129.55086 3507588.21565,763144.22930 3507533.79804,763177.21877 3507479.50469,763210.04073 3507453.18525,763226.06677 3507371.24759,763275.91618 3507357.95879,763283.94024 3507356.68647,763284.65361 3507356.20845,763284.94337 3507318.66546,763307.39989 3507291.70530,763323.82633 3507243.95505,763353.19020 3507242.42535,763354.10404 3507153.62888,763407.47311 3507119.60732,763428.02223 3507104.75834,763436.73713 3507083.12819,763449.33042 3507062.06356,763461.03329 3507039.04943,763473.55030 3507025.70642,763480.17247 3506991.39992,763497.21823 3506924.80601,763527.77035 3506872.63711,763552.03220 3506782.36914,763593.02014 3506684.59649,763637.52957 3506661.35694,763647.47648 3506629.70826,763660.68034 3506614.66309,763666.45838 3506590.83318,763675.29364 3506574.45541,763680.81736 3506558.52602,763685.85121 3506540.79340,763690.96495 3506523.25906,763695.72255 3506502.06720,763701.02922 3506491.51541,763703.67691 3506481.14731,763706.04636 3506433.89554,763714.37404 3506417.52913,763717.18390 3506343.41645,763729.86715 3506285.31691,763739.95167 3506204.52893,763753.77480 3506140.12947,763764.92118 3506083.59664,763774.66829 3506038.81607,763782.26715 3505973.23787,763793.02366 3505903.88522,763805.47366 3505819.52615,763819.92884 3505780.55827,763826.10735 3505760.18720,763829.05284 3505739.49945,763831.84289 3505727.09862,763833.57915 3505714.42531,763835.17109 3505689.37282,763838.09883 3505639.01627,763842.71984 3505603.89376,763845.00114 3505538.36718,763849.93654 3505437.55589,763857.14047 3505366.80303,763862.12338 3505337.29629,763864.23086 3505276.65609,763868.50248 3505207.60308,763873.29275 3505148.79582,763877.92827 3505125.12593,763880.06267 3505109.40511,763881.73386 3505094.61922,763883.55984 3505080.14993,763885.50782 3505065.42323,763887.70064 3505050.31417,763890.33859 3505036.11785,763893.02016 3505024.82870,763895.38774 3505020.03787,763896.47068 3505014.65832,763897.69870 3505006.27632,763899.73005 3504998.59348,763901.66068 3504982.82321,763905.80028 3504971.47599,763909.14640 3504961.30627,763912.26905 3504943.57953,763918.15616 3504928.01638,763923.56315 3504909.82644,763930.14003 3504893.71921,763936.33694 3504858.38553,763950.85732 3504832.00674,763961.90026 3504812.03685,763970.34656 3504809.83676,763971.26031 3504763.96612,763990.65978 3504702.06924,764017.20041 3504638.16986,764044.02001 3504611.57680,764055.15105 3504577.26531,764070.28044 3504556.56600,764078.82650 3504535.40281,764087.26166 3504508.46978,764097.18036 3504481.16810,764106.47648 3504454.71911,764114.37062 3504439.08776,764118.58642 3504427.57740,764121.36443 3504392.12576,764129.22083 3504376.80986,764132.15737 3504360.75755,764134.71635 3504345.73543,764136.84079 3504329.65333,764138.97712 3504304.73812,764141.23134 3504285.27661,764142.46936 3504264.78448,764143.59689 3504249.75349,764143.79725 3504243.60711,764143.85746 3504209.54715,764142.95992 3504193.06527,764142.10477 3504177.66530,764141.03749 3504150.05939,764138.01082 3504123.28520,764134.84996 3504069.05827,764126.52669 3503984.16956,764113.14254 3503847.30750,764091.50797 3503700.25790,764068.15308 3503695.13421,764067.37800 3503621.77554,764055.73785 3503566.74753,764046.99878 3503557.41298,764045.44780 3503500.79463,764035.73048 3503465.47406,764030.44777 3503309.96739,764002.43949 3503255.92663,763993.51887 3503255.56590,763993.44124 3503254.88865,763993.33042 3503230.76484,763988.94054 3503202.48983,763984.95324 3503180.52389,763982.49688 3503160.55314,763980.75102 3503147.25911,763979.89103 3503133.31749,763979.30937 3503112.45696,763979.12069 3503103.15306,763979.31483 3503093.35611,763979.74276 3503083.26477,763980.24867 3503072.50380,763981.13302 3503061.55890,763982.18426 3503050.11369,763983.65831 3503039.11743,763985.04315 3503029.01926,763986.57204 3503009.37531,763990.27447 3502993.13922,763993.69702 3502977.68335,763997.09687 3502946.94877,764004.96391 3502864.80606,764027.18004 3502845.33935,764032.53874 3502784.46606,764049.28287 3502692.16536,764074.28154 3502571.48370,764107.24268 3502537.49504,764116.51012 3502522.87797,764120.51997 3502498.96508,764127.00260 3502483.76652,764131.16828 3502473.55807,764133.95283 3502431.32578,764145.55849 3502409.77527,764151.37250 3502387.56975,764157.56480 3502343.29830,764169.65995 3502262.24754,764191.72224 3502227.46294,764201.19940 3502110.95655,764233.07032 3502060.96489,764246.73333 3501937.73650,764280.44906 3501929.17633,764283.02077 3501904.69582,764291.19135 3501885.81656,764297.71417 3501872.63435,764302.82277 3501860.23983,764308.10900 3501847.57297,764313.58434 3501836.23845,764318.97027 3501826.60415,764323.74400 3501816.57982,764328.94042 3501806.74687,764334.17012 3501797.98863,764339.33274 3501788.79620,764344.94030 3501779.76570,764350.57004 3501767.92384,764358.32462 3501753.20446,764368.60439 3501745.27813,764374.37830 3501737.67566,764380.10761 3501732.09716,764384.57970 3501711.33592,764401.24429 3501695.30685,764414.37112 3501665.22861,764440.29045 3501651.00265,764452.68268 3501630.81543,764470.46997 3501602.15701,764495.19867 3501574.88945,764519.15954 3501549.83694,764541.17361 3501539.17263,764550.53985 3501529.78893,764558.88265 3501527.31603,764561.02954 3501527.31603,764561.02954 3501497.75881,764586.63646 3501468.00266,764612.65473 3501445.18674,764632.63273 3501423.43786,764651.67625 3501422.82697,764652.19906 3501406.48758,764666.37045 3501341.32810,764723.67824 3501284.05750,764773.51061 3501179.65616,764864.24185 3501122.63298,764914.05027 3500949.83499,765065.62967 3500949.74666,765065.70753 3500940.29493,765073.88254 3500880.58793,765125.57938 3500826.31266,765173.23812 3500801.67383,765194.40363 3500799.12678,765196.76149 3500769.55562,765223.08738 3500746.45493,765242.82902 3500740.87481,765247.53365 3500737.70930,765250.21406 3500736.80382,765250.98148 3500684.19669,765292.50018 3500634.14313,765329.78125 3500626.21431,765335.76486 3500600.66826,765355.31711 3500585.57616,765367.18406 3500564.22641,765385.55697 3500556.17974,765392.73037 3500541.62493,765404.74171 3500525.44303,765418.05423 3500488.89716,765446.81460 3500478.05262,765455.65616 3500452.86635,765476.13070 3500422.06985,765501.94330 3500406.08622,765515.82261",
                    "interchange": {
                        "desc": "Fussweg",
                        "type": "100",
                        "path": "3500404.49302,765516.03446 3500407.54000,765513.46000 3500406.13000,765511.60000 3500402.88000,765508.69000 3500399.86667,765511.35222 3500400.63314,765510.67505"
                    },
                    "turnInst": [
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "LEAVE",
                            "name": "Ausstieg S-Bahn rechts",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "17",
                            "dis": "0",
                            "cDis": "10",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "0",
                            "fPCIdx": "0",
                            "tPCIdx": "0",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500404.00000,765516.00000"
                        },
                        {
                            "dir": "STRAIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Bahnsteig",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "227",
                            "tTime": "17",
                            "ctTime": "17",
                            "dis": "10",
                            "cDis": "10",
                            "dUp": "1",
                            "dDown": "1",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "3",
                            "fPCIdx": "0",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500404.00000,765516.00000"
                        },
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "ENTER",
                            "name": "Einstieg S-Bahn",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "17",
                            "dis": "0",
                            "cDis": "10",
                            "niveau": "0",
                            "fPLIdx": "3",
                            "tPLIdx": "3",
                            "fPCIdx": "5",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500401.00000,765511.00000"
                        }
                    ]
                },
                {
                    "timeMinute": "5",
                    "points": [
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "platformName": "Gleis 5",
                            "plannedPlatformName": "Gleis 5",
                            "place": "Böblingen",
                            "nameWithPlace": "Böblingen",
                            "usage": "departure",
                            "pointType": "Gleis",
                            "omc": "8115003",
                            "placeID": "1",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:04",
                                "timeSec": "11:04:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:04",
                                "rtTimeSec": "11:04:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1104",
                                "timeSec": "110400",
                                "rtDate": "20200307",
                                "rtTime": "1104",
                                "rtTimeSec": "110400"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C33.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uboebl.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "5",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:5",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500398.00000,765509.00000",
                                "niveau": "0"
                            }
                        },
                        {
                            "name": "Maichingen",
                            "nameWO": "Maichingen",
                            "platformName": "Gleis 1",
                            "plannedPlatformName": "Gleis 1",
                            "place": "Maichingen",
                            "nameWithPlace": "Maichingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8115045",
                            "placeID": "5",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:09",
                                "timeSec": "11:09:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:09",
                                "rtTimeSec": "11:09:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1109",
                                "timeSec": "110900",
                                "rtDate": "20200307",
                                "rtTime": "1109",
                                "rtTimeSec": "110900"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C34.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uMaich.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5003198",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3198",
                                "areaGid": "de:08115:3198:1",
                                "pointGid": "de:08115:3198:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3497838.00000,761770.00000",
                                "niveau": "0"
                            }
                        }
                    ],
                    "mode": {
                        "name": "S-Bahn S60",
                        "number": "S60",
                        "symbol": "S60",
                        "product": "S-Bahn",
                        "productId": "0",
                        "type": "2",
                        "code": "1",
                        "mtSubcode": "0",
                        "destination": "Schwabstraße",
                        "destID": "5006052",
                        "desc": "Böblingen - Renningen (- Stuttgart)",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "10",
                            "line": "10060",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:10060: :H:j20",
                            "tripCode": "7025",
                            "operator": "DB",
                            "opCode": "10",
                            "isTTB": "1",
                            "isSTT": "1",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 5",
                            "desc": "",
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "5",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:5",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500398.00000,765509.00000",
                                "niveau": "0",
                                "depDateTime": "20200307 11:04",
                                "depDateTimeSec": "20200307 11:04:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Sindelfingen",
                            "nameWO": "Sindelfingen",
                            "place": "Sindelfingen",
                            "nameWithPlace": "",
                            "omc": "8115045",
                            "placeID": "9",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003201",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3201",
                                "areaGid": "de:08115:3201:1",
                                "pointGid": "de:08115:3201:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3500021.00000,763745.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 11:06",
                                "arrDateTimeSec": "20200307 11:06:00",
                                "depDateTime": "20200307 11:07",
                                "depDateTimeSec": "20200307 11:07:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Maichingen",
                            "nameWO": "Maichingen",
                            "place": "Maichingen",
                            "nameWithPlace": "",
                            "omc": "8115045",
                            "placeID": "5",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003198",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3198",
                                "areaGid": "de:08115:3198:1",
                                "pointGid": "de:08115:3198:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3497838.00000,761770.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 11:09",
                                "arrDateTimeSec": "20200307 11:09:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3500398.38433,765509.33994 3500414.23545,765495.74980 3500415.13366,765495.02691 3500446.22463,765468.80288 3500468.57653,765451.85374 3500479.40635,765442.98996 3500488.61655,765436.53940 3500510.45288,765420.49089 3500524.11713,765410.88171 3500549.46507,765393.13132 3500562.54759,765384.03364 3500585.00921,765366.78378 3500600.66826,765355.31711 3500626.21431,765335.76486 3500634.14313,765329.78125 3500647.57863,765319.48233 3500660.68270,765308.53844 3500668.12545,765301.95434 3500675.28840,765295.27018 3500684.67450,765286.03919 3500692.76483,765277.24203 3500693.89851,765276.02978 3500707.74525,765258.95836 3500714.00965,765250.35043 3500723.61576,765235.23667 3500732.00701,765219.97848 3500736.69563,765210.18085 3500745.73406,765190.00735 3500753.24861,765171.20184 3500754.18331,765168.73300 3500758.05454,765158.29047 3500763.24269,765140.74184 3500767.32644,765123.05992 3500769.49659,765109.95983 3500770.99673,765096.59294 3500771.85637,765083.42631 3500772.19393,765075.01926 3500772.38474,765070.40428 3500772.49336,765056.70396 3500772.17604,765051.01037 3500771.66682,765041.69157 3500769.82387,765023.32095 3500766.82509,765005.06168 3500763.00927,764987.87008 3500758.03764,764970.70087 3500753.18428,764957.02343 3500747.85980,764943.50173 3500741.41627,764929.65768 3500734.18508,764916.13621 3500724.72299,764900.47989 3500714.49540,764885.64656 3500707.15438,764876.07281 3500702.36844,764870.40199 3500695.64612,764863.01885 3500685.67686,764852.60023 3500675.42789,764842.21498 3500664.79625,764832.83059 3500653.87757,764823.74646 3500646.29419,764817.76453 3500640.59562,764813.35036 3500632.66627,764807.46854 3500613.94370,764794.14829 3500595.99427,764781.41729 3500578.34667,764767.86329 3500561.26596,764753.71981 3500552.66665,764745.68058 3500546.67363,764739.83181 3500532.81750,764725.28761 3500519.78588,764710.02047 3500507.56408,764694.19722 3500496.33610,764677.53983 3500485.78544,764660.53763 3500485.47620,764659.94827 3500482.51640,764654.76641 3500477.71592,764646.17074 3500470.59612,764632.22634 3500461.60609,764612.81085 3500453.39642,764592.93935 3500444.26612,764566.34007 3500436.33563,764537.08292 3500432.28550,764518.65673 3500429.03773,764499.44094 3500426.60705,764479.50226 3500425.13337,764459.64136 3500424.42505,764436.46652 3500424.78414,764413.30273 3500425.33577,764406.61934 3500426.02622,764384.96790 3500427.15832,764363.21635 3500431.10598,764288.12009 3500432.87685,764243.66065 3500432.86938,764242.07043 3500432.87664,764240.71375 3500432.92800,764238.40070 3500435.58886,764184.63343 3500434.70355,764157.03268 3500432.70727,764136.80484 3500430.19588,764118.51197 3500426.96327,764102.12074 3500421.06557,764079.07970 3500413.49705,764056.75048 3500403.78640,764031.65240 3500393.26651,764012.13680 3500380.70759,763989.84121 3500365.92582,763967.59020 3500353.34543,763952.56728 3500335.89945,763933.26325 3500319.90386,763918.14036 3500303.48886,763904.16284 3500294.01535,763897.27976 3500276.24620,763885.15934 3500258.99974,763873.45028 3500219.81823,763847.12976 3500214.38601,763843.79382 3500202.55733,763836.68826 3500185.94423,763827.01399 3500152.77716,763810.27861 3500133.40401,763799.36989 3500078.62672,763773.07087 3500063.49350,763765.69815 3500040.33739,763754.39991 3500020.93521,763744.71404 3500020.93521,763744.71404 3500007.74529,763738.11961 3499994.81302,763732.05892 3499989.58713,763729.63464 3499983.34550,763726.73216 3499955.33924,763712.50886 3499912.97311,763692.07995 3499863.52670,763669.10394 3499812.57926,763644.43714 3499766.09986,763621.73840 3499700.80835,763593.16662 3499672.73722,763579.03087 3499653.27747,763568.23168 3499627.60623,763551.16007 3499588.79829,763520.44260 3499570.61301,763499.90175 3499561.72281,763489.77033 3499540.96981,763460.68870 3499529.42370,763439.77020 3499518.30464,763418.00656 3499491.20363,763355.91880 3499482.44758,763332.50950 3499474.03747,763309.60064 3499466.19382,763289.87225 3499457.26833,763270.07702 3499450.88882,763255.94233 3499443.50827,763243.09749 3499434.75893,763229.32951 3499425.57526,763216.95151 3499418.82734,763207.85428 3499410.25447,763196.69957 3499403.73463,763188.73663 3499400.83524,763185.63372 3499390.35625,763174.61220 3499375.82976,763161.14371 3499365.69650,763152.39076 3499354.84935,763143.92683 3499338.41656,763132.92674 3499328.94545,763126.80933 3499318.83407,763120.65847 3499304.85911,763112.93912 3499297.95627,763109.16840 3499290.13348,763105.49764 3499279.05792,763100.48086 3499268.06325,763096.10905 3499246.09597,763087.91028 3499201.66852,763071.42344 3499157.17507,763055.08080 3499113.44721,763039.06042 3499062.34588,763020.15825 3499051.36620,763016.09739 3498988.46884,762992.89999 3498863.56605,762946.99256 3498659.13993,762871.89462 3498556.66401,762834.23714 3498504.12419,762814.64003 3498479.06865,762804.98063 3498466.87587,762799.75065 3498453.93261,762794.03113 3498442.51268,762788.48994 3498431.16641,762782.77083 3498416.30311,762774.87107 3498398.63683,762764.11252 3498382.22901,762753.43212 3498363.82769,762740.19338 3498348.07545,762727.91174 3498332.19862,762714.17324 3498316.49876,762699.50063 3498306.43464,762689.40021 3498297.50373,762679.66709 3498285.47614,762665.27354 3498271.55816,762648.27719 3498257.56686,762630.69141 3498232.19632,762597.50000 3498202.20674,762557.99057 3498174.18886,762521.17278 3498147.00311,762483.74350 3498094.70713,762410.94253 3498068.87559,762375.92646 3498046.65595,762345.14844 3498029.94503,762323.07958 3497997.83964,762282.03367 3497957.31448,762226.83928 3497937.78703,762201.96676 3497918.68738,762174.83688 3497910.02347,762163.50189 3497901.76474,762151.04388 3497895.50674,762140.59942 3497890.46964,762131.76788 3497885.07966,762122.11329 3497880.21953,762112.41442 3497877.78558,762108.08764 3497869.67616,762090.44752 3497861.65542,762071.94003 3497853.80465,762051.69781 3497847.29273,762032.50142 3497843.58922,762019.60028 3497839.72473,762004.45274 3497835.00854,761984.62317 3497830.64654,761962.33612 3497828.27703,761944.11993 3497828.22569,761943.68621 3497827.06698,761933.83305 3497826.19602,761922.00057 3497825.27646,761902.78411 3497824.82690,761885.91424 3497825.00992,761869.58951 3497825.87725,761853.19834 3497828.26411,761827.14410 3497829.72536,761816.00200 3497831.58427,761803.97043 3497835.08667,761785.10042 3497836.99582,761776.28267 3497837.15797,761775.55990 3497838.20469,761770.70068"
                }
            ],
            "itdFare": {
                "fares": {
                    "fare": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "currency": "EUR",
                        "unitName": "Zonen",
                        "fareAdult": "4.20",
                        "fareChild": "2.10",
                        "unitsAdult": "3",
                        "unitsChild": "3",
                        "fareBikeAdult": "",
                        "fareBikeChild": "",
                        "unitsBikeAdult": "",
                        "unitsBikeChild": "",
                        "levelAdult": "",
                        "levelChild": "",
                        "idAdult": "3",
                        "idChild": "10",
                        "note": "",
                        "genericTicketGroups": [
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTicket Mobil"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "3.97"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "1.97"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "17"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "24"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "4er-Ticket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.90"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "7.90"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "32"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "39"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTagesTicket (Automat)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "8.60"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "185"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTagesTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "8.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "190"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "GruppenTagesTicket (Automat)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "195"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "GruppenTagesTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.50"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "200"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "WochenTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "38.60"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "52"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "MonatsTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "115.20"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "59"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "JahresTicket (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1152.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "66"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "JahresTicket (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1283.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "73"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "MonatsTicket für Schüler, Auszubildende, Studenten"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "83.50"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "80"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "SeniorenTicket (MonatsTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "56.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "85"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "SeniorenTicket (JahresTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "560.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "87"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1094.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "91"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (persönlich) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "91.20"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "98"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1219.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "105"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (übertragbar) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "101.57"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "112"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1036.80"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "141"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (persönlich) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "86.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "148"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1154.76"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "155"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (übertragbar) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "96.23"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "162"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (MonatsTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "87.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "133"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (JahresTicket) (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "877.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "119"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (JahresTicket) (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1008.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "126"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "StudiTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "Netz"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "207.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "138"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            }
                        ]
                    }
                },
                "tickets": {
                    "ticket": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "currency": "EUR",
                        "weekAdult": "",
                        "weekChild": "",
                        "monthAdult": "",
                        "monthChild": "",
                        "weekEducation": "",
                        "monthEducation": "",
                        "yearAdults": "",
                        "yearChildren": "",
                        "yearStudents": "",
                        "dayAdults": "",
                        "dayChildren": "",
                        "dayStudents": "",
                        "levelAdult": "3",
                        "levelChild": "3",
                        "genericTickets": null
                    }
                },
                "tariffZones": {
                    "tariffZone": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "neutralZone": "",
                        "zones": [
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "1"
                                    }
                                }
                            },
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "2"
                                    }
                                }
                            },
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "3"
                                    }
                                }
                            }
                        ]
                    }
                },
                "specialTickets": null
            },
            "attrs": []
        },
        {
            "distance": "0",
            "duration": "00:35",
            "interchange": "2",
            "desc": "1",
            "optValue": "0",
            "legs": [
                {
                    "timeMinute": "3",
                    "points": [
                        {
                            "name": "Wallgraben",
                            "nameWO": "Wallgraben",
                            "platformName": "",
                            "plannedPlatformName": "",
                            "place": "Stuttgart",
                            "nameWithPlace": "Wallgraben",
                            "usage": "departure",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:04",
                                "timeSec": "11:04:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:04",
                                "rtTimeSec": "11:04:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1104",
                                "timeSec": "110400",
                                "rtDate": "20200307",
                                "rtTime": "1104",
                                "rtTimeSec": "110400"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C31.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uWall.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5000355",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:355",
                                "areaGid": "de:08111:355:1",
                                "pointGid": "de:08111:355:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3509291.00000,761162.00000",
                                "niveau": "1"
                            }
                        },
                        {
                            "name": "Vaihingen Bf",
                            "nameWO": "Vaihingen Bf",
                            "platformName": "Gleis 12",
                            "plannedPlatformName": "Gleis 12",
                            "place": "Stuttgart",
                            "nameWithPlace": "Vaihingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:07",
                                "timeSec": "11:07:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:07",
                                "rtTimeSec": "11:07:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1107",
                                "timeSec": "110700",
                                "rtDate": "20200307",
                                "rtTime": "1107",
                                "rtTimeSec": "110700"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C32.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uvaih.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5006002",
                                "area": "3",
                                "platform": "12",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:3",
                                "pointGid": "de:08111:6002:3:12",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508318.00000,761237.00000",
                                "niveau": "1"
                            }
                        }
                    ],
                    "mode": {
                        "name": "Stadtbahn U3",
                        "number": "U3",
                        "symbol": "U3",
                        "product": "Stadtbahn",
                        "productId": "2",
                        "type": "1",
                        "code": "3",
                        "mtSubcode": "0",
                        "destination": "Vaihingen Bf",
                        "destID": "5006002",
                        "desc": "Plieningen - Möhringen - Vaihingen",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "20",
                            "line": "20003",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:20003: :H:j20",
                            "tripCode": "66",
                            "operator": "SSB",
                            "opCode": "01",
                            "isTTB": "1",
                            "isSTT": "1",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Wallgraben",
                            "nameWO": "Wallgraben",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "",
                            "desc": "",
                            "ref": {
                                "id": "5000355",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:355",
                                "areaGid": "de:08111:355:1",
                                "pointGid": "de:08111:355:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3509291.00000,761162.00000",
                                "niveau": "1",
                                "depDateTime": "20200307 11:04",
                                "depDateTimeSec": "20200307 11:04:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Jurastraße",
                            "nameWO": "Jurastraße",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "",
                            "desc": "",
                            "ref": {
                                "id": "5000356",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:356",
                                "areaGid": "de:08111:356:1",
                                "pointGid": "de:08111:356:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508699.00000,760949.00000",
                                "niveau": "1",
                                "arrDateTime": "20200307 11:05",
                                "arrDateTimeSec": "20200307 11:05:00",
                                "depDateTime": "20200307 11:05",
                                "depDateTimeSec": "20200307 11:05:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Vaihingen Bf",
                            "nameWO": "Vaihingen Bf",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 12",
                            "desc": "",
                            "ref": {
                                "id": "5006002",
                                "area": "3",
                                "platform": "12",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:3",
                                "pointGid": "de:08111:6002:3:12",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508318.00000,761237.00000",
                                "niveau": "1",
                                "arrDateTime": "20200307 11:07",
                                "arrDateTimeSec": "20200307 11:07:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "footpath": [
                        {
                            "position": "AFTER",
                            "duration": "2",
                            "dTM": "20",
                            "footpathElem": [
                                {
                                    "description": "",
                                    "type": "STAIRS",
                                    "lF": "1",
                                    "lT": "-1",
                                    "level": "DOWN",
                                    "orig": {
                                        "stopID": "5006002",
                                        "area": "3",
                                        "platform": "",
                                        "x": "3508318.00000",
                                        "y": "761237.00000",
                                        "mapName": "NBWT",
                                        "georef": "1000253087:31:NBWT:100"
                                    },
                                    "dest": {
                                        "stopID": "5006002",
                                        "area": "80",
                                        "x": "3508378.00000",
                                        "y": "761237.00000",
                                        "mapName": "NBWT",
                                        "georef": "0:-1:NBWT:100"
                                    }
                                },
                                {
                                    "description": "",
                                    "type": "STAIRS",
                                    "lF": "-1",
                                    "lT": "1",
                                    "level": "UP",
                                    "orig": {
                                        "stopID": "5006002",
                                        "area": "80",
                                        "platform": "",
                                        "x": "3508378.00000",
                                        "y": "761235.00000",
                                        "mapName": "NBWT",
                                        "georef": "0:-1:NBWT:100"
                                    },
                                    "dest": {
                                        "stopID": "5006002",
                                        "area": "1",
                                        "x": "3508457.00000",
                                        "y": "761235.00000",
                                        "mapName": "NBWT",
                                        "georef": "1000253094:119:NBWT:100"
                                    }
                                }
                            ]
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3509291.05412,761162.56014 3509255.41310,761160.59495 3509239.77803,761159.84220 3509223.89988,761158.90077 3509209.29275,761156.88965 3509198.52763,761155.85081 3509187.41591,761154.31209 3509179.62934,761152.61224 3509170.41472,761150.43653 3509149.23762,761143.80984 3509081.83669,761119.29829 3509066.00849,761112.74049 3508998.66655,761087.84975 3508865.45541,761037.77439 3508847.84485,761029.65080 3508834.71442,761021.34219 3508827.92757,761014.24686 3508812.40775,760983.42300 3508807.69915,760973.88900 3508803.77594,760967.90121 3508800.18599,760963.31407 3508795.28639,760958.64001 3508789.74752,760954.45624 3508784.83645,760951.85060 3508779.66876,760949.80138 3508774.48746,760948.45276 3508767.42990,760946.92913 3508760.22687,760946.47329 3508740.48714,760945.56986 3508733.86652,760945.90263 3508717.23451,760947.02934 3508699.11729,760948.71432 3508699.11729,760948.71432 3508697.77854,760948.83871 3508679.17721,760951.46961 3508664.10760,760954.40639 3508658.41580,760955.94978 3508653.80578,760957.71390 3508649.11653,760960.57907 3508643.90546,760963.78977 3508636.66838,760969.91713 3508568.00915,761039.02457 3508538.60683,761065.48035 3508477.98549,761114.37970 3508436.17735,761145.09051 3508418.05409,761157.98402 3508401.05527,761170.13071 3508352.63648,761208.66844 3508318.84392,761237.76512",
                    "interchange": {
                        "desc": "Fussweg",
                        "type": "100",
                        "path": "3508318.00000,761237.00000 3508318.38653,761236.30453 3508340.50000,761217.18000 3508339.58000,761216.21000 3508338.12000,761214.56000 3508349.56000,761205.15000 3508352.64000,761208.66000 3508355.17000,761211.38000 3508358.89000,761215.59000 3508362.26000,761219.37000 3508366.58000,761219.45000 3508373.46000,761227.15000 3508372.71000,761227.81000 3508376.12000,761231.53000 3508390.79000,761218.72000 3508398.57000,761211.94000 3508400.94000,761209.74000 3508420.58000,761191.53000 3508442.41000,761170.98000 3508459.59655,761154.80069 3508457.00000,761158.00000"
                    },
                    "turnInst": [
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "LEAVE",
                            "name": "Ausstieg U-Bahn rechts",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "30",
                            "dis": "0",
                            "cDis": "33",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "0",
                            "fPCIdx": "0",
                            "tPCIdx": "0",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508318.00000,761237.00000"
                        },
                        {
                            "dir": "STRAIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Vaihingen",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "229",
                            "tTime": "30",
                            "ctTime": "30",
                            "dis": "33",
                            "cDis": "33",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "1",
                            "fPCIdx": "0",
                            "tPCIdx": "4",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508318.00000,761237.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Weg im Geb�ude",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "231",
                            "tTime": "13",
                            "ctTime": "43",
                            "dis": "15",
                            "cDis": "48",
                            "niveau": "0",
                            "fPLIdx": "2",
                            "tPLIdx": "2",
                            "fPCIdx": "4",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "BUILDING_WAY"
                                }
                            ],
                            "coords": "3508338.00000,761215.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "319",
                            "tTime": "34",
                            "ctTime": "77",
                            "dis": "34",
                            "cDis": "82",
                            "niveau": "0",
                            "fPLIdx": "3",
                            "tPLIdx": "8",
                            "fPCIdx": "5",
                            "tPCIdx": "11",
                            "guideSigns": null,
                            "attrs": [],
                            "coords": "3508350.00000,761205.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Bahnsteig",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "49",
                            "tTime": "106",
                            "ctTime": "183",
                            "dis": "119",
                            "cDis": "201",
                            "dUp": "1",
                            "dDown": "1",
                            "niveau": "0",
                            "fPLIdx": "9",
                            "tPLIdx": "9",
                            "fPCIdx": "11",
                            "tPCIdx": "20",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508373.00000,761228.00000"
                        },
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "ENTER",
                            "name": "Einstieg S-Bahn",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "183",
                            "dis": "0",
                            "cDis": "201",
                            "niveau": "0",
                            "fPLIdx": "9",
                            "tPLIdx": "9",
                            "fPCIdx": "20",
                            "tPCIdx": "20",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508457.00000,761158.00000"
                        }
                    ]
                },
                {
                    "timeMinute": "9",
                    "points": [
                        {
                            "name": "Vaihingen",
                            "nameWO": "Vaihingen",
                            "platformName": "Gleis 1",
                            "plannedPlatformName": "Gleis 1",
                            "place": "Stuttgart",
                            "nameWithPlace": "Vaihingen",
                            "usage": "departure",
                            "pointType": "Gleis",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:20",
                                "timeSec": "11:20:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:20",
                                "rtTimeSec": "11:20:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1120",
                                "timeSec": "112000",
                                "rtDate": "20200307",
                                "rtTime": "1120",
                                "rtTimeSec": "112000"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C32.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uvaih.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5006002",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:1",
                                "pointGid": "de:08111:6002:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508457.00000,761158.00000",
                                "niveau": "1"
                            }
                        },
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "platformName": "Gleis 4",
                            "plannedPlatformName": "Gleis 4",
                            "place": "Böblingen",
                            "nameWithPlace": "Böblingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8115003",
                            "placeID": "1",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:29",
                                "timeSec": "11:29:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:29",
                                "rtTimeSec": "11:29:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1129",
                                "timeSec": "112900",
                                "rtDate": "20200307",
                                "rtTime": "1129",
                                "rtTimeSec": "112900"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C33.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uboebl.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "4",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:4",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500406.00000,765516.00000",
                                "niveau": "0"
                            }
                        }
                    ],
                    "mode": {
                        "name": "S-Bahn S1",
                        "number": "S1",
                        "symbol": "S1",
                        "product": "S-Bahn",
                        "productId": "0",
                        "type": "2",
                        "code": "1",
                        "mtSubcode": "0",
                        "destination": "Herrenberg",
                        "destID": "5004512",
                        "desc": "Kirchheim (T) - Plochingen - Stuttgart - Herrenberg",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "10",
                            "line": "10001",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:10001: :H:j20",
                            "tripCode": "7125",
                            "operator": "DB",
                            "opCode": "10",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Vaihingen",
                            "nameWO": "Vaihingen",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5006002",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:1",
                                "pointGid": "de:08111:6002:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508457.00000,761158.00000",
                                "niveau": "1",
                                "depDateTime": "20200307 11:20",
                                "depDateTimeSec": "20200307 11:20:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Rohr",
                            "nameWO": "Rohr",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 2",
                            "desc": "",
                            "ref": {
                                "id": "5006001",
                                "area": "1",
                                "platform": "2",
                                "gid": "de:08111:6001",
                                "areaGid": "de:08111:6001:1",
                                "pointGid": "de:08111:6001:1:2",
                                "zone": "vvs:1|2",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "2"
                                    }
                                ],
                                "coords": "3508029.00000,762170.00000",
                                "niveau": "2",
                                "arrDateTime": "20200307 11:21",
                                "arrDateTimeSec": "20200307 11:21:00",
                                "depDateTime": "20200307 11:22",
                                "depDateTimeSec": "20200307 11:22:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Goldberg",
                            "nameWO": "Goldberg",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003212",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3212",
                                "areaGid": "de:08115:3212:1",
                                "pointGid": "de:08115:3212:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3501526.00000,764560.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 11:27",
                                "arrDateTimeSec": "20200307 11:27:00",
                                "depDateTime": "20200307 11:27",
                                "depDateTimeSec": "20200307 11:27:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 4",
                            "desc": "",
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "4",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:4",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500406.00000,765516.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 11:29",
                                "arrDateTimeSec": "20200307 11:29:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "footpath": [
                        {
                            "position": "AFTER",
                            "duration": "0",
                            "dTM": "0"
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3508457.41476,761158.14743 3508443.17670,761171.46888 3508402.05764,761210.77451 3508391.80793,761219.85298 3508374.26925,761235.23645 3508369.21340,761239.20286 3508331.75362,761271.09630 3508303.01837,761292.49004 3508241.25636,761334.22691 3508197.80792,761362.15821 3508161.11629,761387.19918 3508145.39570,761398.85394 3508130.56756,761412.08648 3508115.49810,761426.38688 3508104.76520,761437.72297 3508086.77706,761458.79986 3508066.44876,761484.77304 3508043.16315,761521.48161 3508022.72329,761557.25191 3508019.34706,761563.06160 3507992.57613,761612.14087 3507981.60554,761637.90028 3507972.90417,761660.67617 3507957.47304,761711.37390 3507955.72374,761717.90408 3507953.77699,761725.29081 3507947.84643,761751.25431 3507945.32826,761765.63661 3507943.51961,761777.05987 3507941.91750,761788.84980 3507938.12470,761822.92821 3507936.31679,761866.22267 3507935.94650,761885.41709 3507939.62978,761924.97846 3507941.45896,761938.52059 3507949.26406,761978.91017 3507957.88839,762010.55790 3507974.72430,762057.57358 3507979.17612,762068.00938 3507992.51335,762096.77018 3508005.94625,762125.45298 3508020.65364,762155.07916 3508028.70267,762169.82452 3508028.70267,762169.82452 3508034.95893,762181.26966 3508040.73521,762191.51447 3508065.69299,762236.32754 3508084.60971,762270.82939 3508089.43442,762279.34073 3508090.55610,762281.55208 3508109.78928,762320.97976 3508119.11278,762341.49466 3508128.52580,762362.81010 3508139.25440,762388.03801 3508144.83577,762400.61828 3508149.76957,762413.17724 3508153.89922,762424.31395 3508161.04671,762446.11078 3508164.73814,762459.49444 3508168.31293,762473.62334 3508171.40954,762487.84189 3508174.09496,762502.67266 3508176.23713,762518.39385 3508179.32983,762540.02974 3508180.54585,762561.53490 3508180.91679,762573.73349 3508181.07407,762585.75445 3508180.64543,762604.77102 3508179.63375,762617.56100 3508178.51527,762627.76006 3508177.18972,762637.25884 3508175.04565,762650.68432 3508172.41506,762663.55448 3508169.45986,762675.86909 3508166.15780,762687.51698 3508162.82426,762697.76373 3508159.38691,762707.47685 3508155.40565,762717.65782 3508151.07791,762727.43895 3508147.88703,762734.59400 3508144.30614,762741.77186 3508141.46609,762747.26946 3508138.28787,762753.01220 3508131.80605,762764.33104 3508123.90540,762776.70836 3508117.79576,762785.88041 3508111.01620,762794.90885 3508104.28756,762803.54799 3508089.35806,762820.59483 3508073.95574,762836.44130 3508062.46855,762847.18897 3508058.20516,762850.68689 3508049.83368,762858.22739 3508049.24558,762858.67305 3508028.46342,762874.56044 3508006.35630,762890.32731 3508004.88554,762891.10783 3507980.41660,762907.35613 3507805.82679,763011.27649 3507791.57576,763019.74774 3507778.31790,763027.98405 3507751.02962,763044.68006 3507723.68967,763061.38712 3507697.03370,763077.87070 3507650.33949,763106.79180 3507612.56375,763129.55086 3507588.21565,763144.22930 3507533.79804,763177.21877 3507479.50469,763210.04073 3507453.18525,763226.06677 3507371.24759,763275.91618 3507357.95879,763283.94024 3507356.68647,763284.65361 3507356.20845,763284.94337 3507318.66546,763307.39989 3507291.70530,763323.82633 3507243.95505,763353.19020 3507242.42535,763354.10404 3507153.62888,763407.47311 3507119.60732,763428.02223 3507104.75834,763436.73713 3507083.12819,763449.33042 3507062.06356,763461.03329 3507039.04943,763473.55030 3507025.70642,763480.17247 3506991.39992,763497.21823 3506924.80601,763527.77035 3506872.63711,763552.03220 3506782.36914,763593.02014 3506684.59649,763637.52957 3506661.35694,763647.47648 3506629.70826,763660.68034 3506614.66309,763666.45838 3506590.83318,763675.29364 3506574.45541,763680.81736 3506558.52602,763685.85121 3506540.79340,763690.96495 3506523.25906,763695.72255 3506502.06720,763701.02922 3506491.51541,763703.67691 3506481.14731,763706.04636 3506433.89554,763714.37404 3506417.52913,763717.18390 3506343.41645,763729.86715 3506285.31691,763739.95167 3506204.52893,763753.77480 3506140.12947,763764.92118 3506083.59664,763774.66829 3506038.81607,763782.26715 3505973.23787,763793.02366 3505903.88522,763805.47366 3505819.52615,763819.92884 3505780.55827,763826.10735 3505760.18720,763829.05284 3505739.49945,763831.84289 3505727.09862,763833.57915 3505714.42531,763835.17109 3505689.37282,763838.09883 3505639.01627,763842.71984 3505603.89376,763845.00114 3505538.36718,763849.93654 3505437.55589,763857.14047 3505366.80303,763862.12338 3505337.29629,763864.23086 3505276.65609,763868.50248 3505207.60308,763873.29275 3505148.79582,763877.92827 3505125.12593,763880.06267 3505109.40511,763881.73386 3505094.61922,763883.55984 3505080.14993,763885.50782 3505065.42323,763887.70064 3505050.31417,763890.33859 3505036.11785,763893.02016 3505024.82870,763895.38774 3505020.03787,763896.47068 3505014.65832,763897.69870 3505006.27632,763899.73005 3504998.59348,763901.66068 3504982.82321,763905.80028 3504971.47599,763909.14640 3504961.30627,763912.26905 3504943.57953,763918.15616 3504928.01638,763923.56315 3504909.82644,763930.14003 3504893.71921,763936.33694 3504858.38553,763950.85732 3504832.00674,763961.90026 3504812.03685,763970.34656 3504809.83676,763971.26031 3504763.96612,763990.65978 3504702.06924,764017.20041 3504638.16986,764044.02001 3504611.57680,764055.15105 3504577.26531,764070.28044 3504556.56600,764078.82650 3504535.40281,764087.26166 3504508.46978,764097.18036 3504481.16810,764106.47648 3504454.71911,764114.37062 3504439.08776,764118.58642 3504427.57740,764121.36443 3504392.12576,764129.22083 3504376.80986,764132.15737 3504360.75755,764134.71635 3504345.73543,764136.84079 3504329.65333,764138.97712 3504304.73812,764141.23134 3504285.27661,764142.46936 3504264.78448,764143.59689 3504249.75349,764143.79725 3504243.60711,764143.85746 3504209.54715,764142.95992 3504193.06527,764142.10477 3504177.66530,764141.03749 3504150.05939,764138.01082 3504123.28520,764134.84996 3504069.05827,764126.52669 3503984.16956,764113.14254 3503847.30750,764091.50797 3503700.25790,764068.15308 3503695.13421,764067.37800 3503621.77554,764055.73785 3503566.74753,764046.99878 3503557.41298,764045.44780 3503500.79463,764035.73048 3503465.47406,764030.44777 3503309.96739,764002.43949 3503255.92663,763993.51887 3503255.56590,763993.44124 3503254.88865,763993.33042 3503230.76484,763988.94054 3503202.48983,763984.95324 3503180.52389,763982.49688 3503160.55314,763980.75102 3503147.25911,763979.89103 3503133.31749,763979.30937 3503112.45696,763979.12069 3503103.15306,763979.31483 3503093.35611,763979.74276 3503083.26477,763980.24867 3503072.50380,763981.13302 3503061.55890,763982.18426 3503050.11369,763983.65831 3503039.11743,763985.04315 3503029.01926,763986.57204 3503009.37531,763990.27447 3502993.13922,763993.69702 3502977.68335,763997.09687 3502946.94877,764004.96391 3502864.80606,764027.18004 3502845.33935,764032.53874 3502784.46606,764049.28287 3502692.16536,764074.28154 3502571.48370,764107.24268 3502537.49504,764116.51012 3502522.87797,764120.51997 3502498.96508,764127.00260 3502483.76652,764131.16828 3502473.55807,764133.95283 3502431.32578,764145.55849 3502409.77527,764151.37250 3502387.56975,764157.56480 3502343.29830,764169.65995 3502262.24754,764191.72224 3502227.46294,764201.19940 3502110.95655,764233.07032 3502060.96489,764246.73333 3501937.73650,764280.44906 3501929.17633,764283.02077 3501904.69582,764291.19135 3501885.81656,764297.71417 3501872.63435,764302.82277 3501860.23983,764308.10900 3501847.57297,764313.58434 3501836.23845,764318.97027 3501826.60415,764323.74400 3501816.57982,764328.94042 3501806.74687,764334.17012 3501797.98863,764339.33274 3501788.79620,764344.94030 3501779.76570,764350.57004 3501767.92384,764358.32462 3501753.20446,764368.60439 3501745.27813,764374.37830 3501737.67566,764380.10761 3501732.09716,764384.57970 3501711.33592,764401.24429 3501695.30685,764414.37112 3501665.22861,764440.29045 3501651.00265,764452.68268 3501630.81543,764470.46997 3501602.15701,764495.19867 3501574.88945,764519.15954 3501549.83694,764541.17361 3501539.17263,764550.53985 3501529.78893,764558.88265 3501527.31603,764561.02954 3501527.31603,764561.02954 3501497.75881,764586.63646 3501468.00266,764612.65473 3501445.18674,764632.63273 3501423.43786,764651.67625 3501422.82697,764652.19906 3501406.48758,764666.37045 3501341.32810,764723.67824 3501284.05750,764773.51061 3501179.65616,764864.24185 3501122.63298,764914.05027 3500949.83499,765065.62967 3500949.74666,765065.70753 3500940.29493,765073.88254 3500880.58793,765125.57938 3500826.31266,765173.23812 3500801.67383,765194.40363 3500799.12678,765196.76149 3500769.55562,765223.08738 3500746.45493,765242.82902 3500740.87481,765247.53365 3500737.70930,765250.21406 3500736.80382,765250.98148 3500684.19669,765292.50018 3500634.14313,765329.78125 3500626.21431,765335.76486 3500600.66826,765355.31711 3500585.57616,765367.18406 3500564.22641,765385.55697 3500556.17974,765392.73037 3500541.62493,765404.74171 3500525.44303,765418.05423 3500488.89716,765446.81460 3500478.05262,765455.65616 3500452.86635,765476.13070 3500422.06985,765501.94330 3500406.08622,765515.82261",
                    "interchange": {
                        "desc": "Fussweg",
                        "type": "100",
                        "path": "3500404.49302,765516.03446 3500407.54000,765513.46000 3500406.13000,765511.60000 3500402.88000,765508.69000 3500399.86667,765511.35222 3500400.63314,765510.67505"
                    },
                    "turnInst": [
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "LEAVE",
                            "name": "Ausstieg S-Bahn rechts",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "17",
                            "dis": "0",
                            "cDis": "10",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "0",
                            "fPCIdx": "0",
                            "tPCIdx": "0",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500404.00000,765516.00000"
                        },
                        {
                            "dir": "STRAIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Bahnsteig",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "227",
                            "tTime": "17",
                            "ctTime": "17",
                            "dis": "10",
                            "cDis": "10",
                            "dUp": "1",
                            "dDown": "1",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "3",
                            "fPCIdx": "0",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500404.00000,765516.00000"
                        },
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "ENTER",
                            "name": "Einstieg S-Bahn",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "17",
                            "dis": "0",
                            "cDis": "10",
                            "niveau": "0",
                            "fPLIdx": "3",
                            "tPLIdx": "3",
                            "fPCIdx": "5",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500401.00000,765511.00000"
                        }
                    ]
                },
                {
                    "timeMinute": "5",
                    "points": [
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "platformName": "Gleis 5",
                            "plannedPlatformName": "Gleis 5",
                            "place": "Böblingen",
                            "nameWithPlace": "Böblingen",
                            "usage": "departure",
                            "pointType": "Gleis",
                            "omc": "8115003",
                            "placeID": "1",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:34",
                                "timeSec": "11:34:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:34",
                                "rtTimeSec": "11:34:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1134",
                                "timeSec": "113400",
                                "rtDate": "20200307",
                                "rtTime": "1134",
                                "rtTimeSec": "113400"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C33.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uboebl.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "5",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:5",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500398.00000,765509.00000",
                                "niveau": "0"
                            }
                        },
                        {
                            "name": "Maichingen",
                            "nameWO": "Maichingen",
                            "platformName": "Gleis 1",
                            "plannedPlatformName": "Gleis 1",
                            "place": "Maichingen",
                            "nameWithPlace": "Maichingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8115045",
                            "placeID": "5",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:39",
                                "timeSec": "11:39:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:39",
                                "rtTimeSec": "11:39:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1139",
                                "timeSec": "113900",
                                "rtDate": "20200307",
                                "rtTime": "1139",
                                "rtTimeSec": "113900"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C34.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uMaich.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5003198",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3198",
                                "areaGid": "de:08115:3198:1",
                                "pointGid": "de:08115:3198:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3497838.00000,761770.00000",
                                "niveau": "0"
                            }
                        }
                    ],
                    "mode": {
                        "name": "S-Bahn S60",
                        "number": "S60",
                        "symbol": "S60",
                        "product": "S-Bahn",
                        "productId": "0",
                        "type": "2",
                        "code": "1",
                        "mtSubcode": "0",
                        "destination": "Schwabstraße",
                        "destID": "5006052",
                        "desc": "Böblingen - Renningen (- Stuttgart)",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "10",
                            "line": "10060",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:10060: :H:j20",
                            "tripCode": "7027",
                            "operator": "DB",
                            "opCode": "10",
                            "isTTB": "1",
                            "isSTT": "1",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 5",
                            "desc": "",
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "5",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:5",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500398.00000,765509.00000",
                                "niveau": "0",
                                "depDateTime": "20200307 11:34",
                                "depDateTimeSec": "20200307 11:34:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Sindelfingen",
                            "nameWO": "Sindelfingen",
                            "place": "Sindelfingen",
                            "nameWithPlace": "",
                            "omc": "8115045",
                            "placeID": "9",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003201",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3201",
                                "areaGid": "de:08115:3201:1",
                                "pointGid": "de:08115:3201:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3500021.00000,763745.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 11:36",
                                "arrDateTimeSec": "20200307 11:36:00",
                                "depDateTime": "20200307 11:37",
                                "depDateTimeSec": "20200307 11:37:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Maichingen",
                            "nameWO": "Maichingen",
                            "place": "Maichingen",
                            "nameWithPlace": "",
                            "omc": "8115045",
                            "placeID": "5",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003198",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3198",
                                "areaGid": "de:08115:3198:1",
                                "pointGid": "de:08115:3198:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3497838.00000,761770.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 11:39",
                                "arrDateTimeSec": "20200307 11:39:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3500398.38433,765509.33994 3500414.23545,765495.74980 3500415.13366,765495.02691 3500446.22463,765468.80288 3500468.57653,765451.85374 3500479.40635,765442.98996 3500488.61655,765436.53940 3500510.45288,765420.49089 3500524.11713,765410.88171 3500549.46507,765393.13132 3500562.54759,765384.03364 3500585.00921,765366.78378 3500600.66826,765355.31711 3500626.21431,765335.76486 3500634.14313,765329.78125 3500647.57863,765319.48233 3500660.68270,765308.53844 3500668.12545,765301.95434 3500675.28840,765295.27018 3500684.67450,765286.03919 3500692.76483,765277.24203 3500693.89851,765276.02978 3500707.74525,765258.95836 3500714.00965,765250.35043 3500723.61576,765235.23667 3500732.00701,765219.97848 3500736.69563,765210.18085 3500745.73406,765190.00735 3500753.24861,765171.20184 3500754.18331,765168.73300 3500758.05454,765158.29047 3500763.24269,765140.74184 3500767.32644,765123.05992 3500769.49659,765109.95983 3500770.99673,765096.59294 3500771.85637,765083.42631 3500772.19393,765075.01926 3500772.38474,765070.40428 3500772.49336,765056.70396 3500772.17604,765051.01037 3500771.66682,765041.69157 3500769.82387,765023.32095 3500766.82509,765005.06168 3500763.00927,764987.87008 3500758.03764,764970.70087 3500753.18428,764957.02343 3500747.85980,764943.50173 3500741.41627,764929.65768 3500734.18508,764916.13621 3500724.72299,764900.47989 3500714.49540,764885.64656 3500707.15438,764876.07281 3500702.36844,764870.40199 3500695.64612,764863.01885 3500685.67686,764852.60023 3500675.42789,764842.21498 3500664.79625,764832.83059 3500653.87757,764823.74646 3500646.29419,764817.76453 3500640.59562,764813.35036 3500632.66627,764807.46854 3500613.94370,764794.14829 3500595.99427,764781.41729 3500578.34667,764767.86329 3500561.26596,764753.71981 3500552.66665,764745.68058 3500546.67363,764739.83181 3500532.81750,764725.28761 3500519.78588,764710.02047 3500507.56408,764694.19722 3500496.33610,764677.53983 3500485.78544,764660.53763 3500485.47620,764659.94827 3500482.51640,764654.76641 3500477.71592,764646.17074 3500470.59612,764632.22634 3500461.60609,764612.81085 3500453.39642,764592.93935 3500444.26612,764566.34007 3500436.33563,764537.08292 3500432.28550,764518.65673 3500429.03773,764499.44094 3500426.60705,764479.50226 3500425.13337,764459.64136 3500424.42505,764436.46652 3500424.78414,764413.30273 3500425.33577,764406.61934 3500426.02622,764384.96790 3500427.15832,764363.21635 3500431.10598,764288.12009 3500432.87685,764243.66065 3500432.86938,764242.07043 3500432.87664,764240.71375 3500432.92800,764238.40070 3500435.58886,764184.63343 3500434.70355,764157.03268 3500432.70727,764136.80484 3500430.19588,764118.51197 3500426.96327,764102.12074 3500421.06557,764079.07970 3500413.49705,764056.75048 3500403.78640,764031.65240 3500393.26651,764012.13680 3500380.70759,763989.84121 3500365.92582,763967.59020 3500353.34543,763952.56728 3500335.89945,763933.26325 3500319.90386,763918.14036 3500303.48886,763904.16284 3500294.01535,763897.27976 3500276.24620,763885.15934 3500258.99974,763873.45028 3500219.81823,763847.12976 3500214.38601,763843.79382 3500202.55733,763836.68826 3500185.94423,763827.01399 3500152.77716,763810.27861 3500133.40401,763799.36989 3500078.62672,763773.07087 3500063.49350,763765.69815 3500040.33739,763754.39991 3500020.93521,763744.71404 3500020.93521,763744.71404 3500007.74529,763738.11961 3499994.81302,763732.05892 3499989.58713,763729.63464 3499983.34550,763726.73216 3499955.33924,763712.50886 3499912.97311,763692.07995 3499863.52670,763669.10394 3499812.57926,763644.43714 3499766.09986,763621.73840 3499700.80835,763593.16662 3499672.73722,763579.03087 3499653.27747,763568.23168 3499627.60623,763551.16007 3499588.79829,763520.44260 3499570.61301,763499.90175 3499561.72281,763489.77033 3499540.96981,763460.68870 3499529.42370,763439.77020 3499518.30464,763418.00656 3499491.20363,763355.91880 3499482.44758,763332.50950 3499474.03747,763309.60064 3499466.19382,763289.87225 3499457.26833,763270.07702 3499450.88882,763255.94233 3499443.50827,763243.09749 3499434.75893,763229.32951 3499425.57526,763216.95151 3499418.82734,763207.85428 3499410.25447,763196.69957 3499403.73463,763188.73663 3499400.83524,763185.63372 3499390.35625,763174.61220 3499375.82976,763161.14371 3499365.69650,763152.39076 3499354.84935,763143.92683 3499338.41656,763132.92674 3499328.94545,763126.80933 3499318.83407,763120.65847 3499304.85911,763112.93912 3499297.95627,763109.16840 3499290.13348,763105.49764 3499279.05792,763100.48086 3499268.06325,763096.10905 3499246.09597,763087.91028 3499201.66852,763071.42344 3499157.17507,763055.08080 3499113.44721,763039.06042 3499062.34588,763020.15825 3499051.36620,763016.09739 3498988.46884,762992.89999 3498863.56605,762946.99256 3498659.13993,762871.89462 3498556.66401,762834.23714 3498504.12419,762814.64003 3498479.06865,762804.98063 3498466.87587,762799.75065 3498453.93261,762794.03113 3498442.51268,762788.48994 3498431.16641,762782.77083 3498416.30311,762774.87107 3498398.63683,762764.11252 3498382.22901,762753.43212 3498363.82769,762740.19338 3498348.07545,762727.91174 3498332.19862,762714.17324 3498316.49876,762699.50063 3498306.43464,762689.40021 3498297.50373,762679.66709 3498285.47614,762665.27354 3498271.55816,762648.27719 3498257.56686,762630.69141 3498232.19632,762597.50000 3498202.20674,762557.99057 3498174.18886,762521.17278 3498147.00311,762483.74350 3498094.70713,762410.94253 3498068.87559,762375.92646 3498046.65595,762345.14844 3498029.94503,762323.07958 3497997.83964,762282.03367 3497957.31448,762226.83928 3497937.78703,762201.96676 3497918.68738,762174.83688 3497910.02347,762163.50189 3497901.76474,762151.04388 3497895.50674,762140.59942 3497890.46964,762131.76788 3497885.07966,762122.11329 3497880.21953,762112.41442 3497877.78558,762108.08764 3497869.67616,762090.44752 3497861.65542,762071.94003 3497853.80465,762051.69781 3497847.29273,762032.50142 3497843.58922,762019.60028 3497839.72473,762004.45274 3497835.00854,761984.62317 3497830.64654,761962.33612 3497828.27703,761944.11993 3497828.22569,761943.68621 3497827.06698,761933.83305 3497826.19602,761922.00057 3497825.27646,761902.78411 3497824.82690,761885.91424 3497825.00992,761869.58951 3497825.87725,761853.19834 3497828.26411,761827.14410 3497829.72536,761816.00200 3497831.58427,761803.97043 3497835.08667,761785.10042 3497836.99582,761776.28267 3497837.15797,761775.55990 3497838.20469,761770.70068"
                }
            ],
            "itdFare": {
                "fares": {
                    "fare": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "currency": "EUR",
                        "unitName": "Zonen",
                        "fareAdult": "4.20",
                        "fareChild": "2.10",
                        "unitsAdult": "3",
                        "unitsChild": "3",
                        "fareBikeAdult": "",
                        "fareBikeChild": "",
                        "unitsBikeAdult": "",
                        "unitsBikeChild": "",
                        "levelAdult": "",
                        "levelChild": "",
                        "idAdult": "3",
                        "idChild": "10",
                        "note": "",
                        "genericTicketGroups": [
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTicket Mobil"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "3.97"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "1.97"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "17"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "24"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "4er-Ticket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.90"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "7.90"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "32"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "39"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTagesTicket (Automat)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "8.60"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "185"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTagesTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "8.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "190"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "GruppenTagesTicket (Automat)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "195"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "GruppenTagesTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.50"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "200"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "WochenTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "38.60"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "52"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "MonatsTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "115.20"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "59"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "JahresTicket (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1152.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "66"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "JahresTicket (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1283.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "73"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "MonatsTicket für Schüler, Auszubildende, Studenten"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "83.50"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "80"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "SeniorenTicket (MonatsTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "56.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "85"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "SeniorenTicket (JahresTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "560.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "87"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1094.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "91"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (persönlich) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "91.20"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "98"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1219.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "105"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (übertragbar) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "101.57"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "112"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1036.80"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "141"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (persönlich) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "86.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "148"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1154.76"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "155"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (übertragbar) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "96.23"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "162"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (MonatsTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "87.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "133"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (JahresTicket) (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "877.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "119"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (JahresTicket) (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1008.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "126"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "StudiTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "Netz"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "207.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "138"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            }
                        ]
                    }
                },
                "tickets": {
                    "ticket": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "currency": "EUR",
                        "weekAdult": "",
                        "weekChild": "",
                        "monthAdult": "",
                        "monthChild": "",
                        "weekEducation": "",
                        "monthEducation": "",
                        "yearAdults": "",
                        "yearChildren": "",
                        "yearStudents": "",
                        "dayAdults": "",
                        "dayChildren": "",
                        "dayStudents": "",
                        "levelAdult": "3",
                        "levelChild": "3",
                        "genericTickets": null
                    }
                },
                "tariffZones": {
                    "tariffZone": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "neutralZone": "",
                        "zones": [
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "1"
                                    }
                                }
                            },
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "2"
                                    }
                                }
                            },
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "3"
                                    }
                                }
                            }
                        ]
                    }
                },
                "specialTickets": null
            },
            "attrs": []
        },
        {
            "distance": "0",
            "duration": "00:35",
            "interchange": "2",
            "desc": "1",
            "optValue": "0",
            "legs": [
                {
                    "timeMinute": "3",
                    "points": [
                        {
                            "name": "Wallgraben",
                            "nameWO": "Wallgraben",
                            "platformName": "",
                            "plannedPlatformName": "",
                            "place": "Stuttgart",
                            "nameWithPlace": "Wallgraben",
                            "usage": "departure",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:34",
                                "timeSec": "11:34:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:34",
                                "rtTimeSec": "11:34:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1134",
                                "timeSec": "113400",
                                "rtDate": "20200307",
                                "rtTime": "1134",
                                "rtTimeSec": "113400"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C31.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uWall.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5000355",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:355",
                                "areaGid": "de:08111:355:1",
                                "pointGid": "de:08111:355:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3509291.00000,761162.00000",
                                "niveau": "1"
                            }
                        },
                        {
                            "name": "Vaihingen Bf",
                            "nameWO": "Vaihingen Bf",
                            "platformName": "Gleis 12",
                            "plannedPlatformName": "Gleis 12",
                            "place": "Stuttgart",
                            "nameWithPlace": "Vaihingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:37",
                                "timeSec": "11:37:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:37",
                                "rtTimeSec": "11:37:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1137",
                                "timeSec": "113700",
                                "rtDate": "20200307",
                                "rtTime": "1137",
                                "rtTimeSec": "113700"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C32.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uvaih.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5006002",
                                "area": "3",
                                "platform": "12",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:3",
                                "pointGid": "de:08111:6002:3:12",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508318.00000,761237.00000",
                                "niveau": "1"
                            }
                        }
                    ],
                    "mode": {
                        "name": "Stadtbahn U3",
                        "number": "U3",
                        "symbol": "U3",
                        "product": "Stadtbahn",
                        "productId": "2",
                        "type": "1",
                        "code": "3",
                        "mtSubcode": "0",
                        "destination": "Vaihingen Bf",
                        "destID": "5006002",
                        "desc": "Plieningen - Möhringen - Vaihingen",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "20",
                            "line": "20003",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:20003: :H:j20",
                            "tripCode": "71",
                            "operator": "SSB",
                            "opCode": "01",
                            "isTTB": "1",
                            "isSTT": "1",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Wallgraben",
                            "nameWO": "Wallgraben",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "",
                            "desc": "",
                            "ref": {
                                "id": "5000355",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:355",
                                "areaGid": "de:08111:355:1",
                                "pointGid": "de:08111:355:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3509291.00000,761162.00000",
                                "niveau": "1",
                                "depDateTime": "20200307 11:34",
                                "depDateTimeSec": "20200307 11:34:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Jurastraße",
                            "nameWO": "Jurastraße",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "",
                            "desc": "",
                            "ref": {
                                "id": "5000356",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:356",
                                "areaGid": "de:08111:356:1",
                                "pointGid": "de:08111:356:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508699.00000,760949.00000",
                                "niveau": "1",
                                "arrDateTime": "20200307 11:35",
                                "arrDateTimeSec": "20200307 11:35:00",
                                "depDateTime": "20200307 11:35",
                                "depDateTimeSec": "20200307 11:35:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Vaihingen Bf",
                            "nameWO": "Vaihingen Bf",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 12",
                            "desc": "",
                            "ref": {
                                "id": "5006002",
                                "area": "3",
                                "platform": "12",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:3",
                                "pointGid": "de:08111:6002:3:12",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508318.00000,761237.00000",
                                "niveau": "1",
                                "arrDateTime": "20200307 11:37",
                                "arrDateTimeSec": "20200307 11:37:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "footpath": [
                        {
                            "position": "AFTER",
                            "duration": "2",
                            "dTM": "20",
                            "footpathElem": [
                                {
                                    "description": "",
                                    "type": "STAIRS",
                                    "lF": "1",
                                    "lT": "-1",
                                    "level": "DOWN",
                                    "orig": {
                                        "stopID": "5006002",
                                        "area": "3",
                                        "platform": "",
                                        "x": "3508318.00000",
                                        "y": "761237.00000",
                                        "mapName": "NBWT",
                                        "georef": "1000253087:31:NBWT:100"
                                    },
                                    "dest": {
                                        "stopID": "5006002",
                                        "area": "80",
                                        "x": "3508378.00000",
                                        "y": "761237.00000",
                                        "mapName": "NBWT",
                                        "georef": "0:-1:NBWT:100"
                                    }
                                },
                                {
                                    "description": "",
                                    "type": "STAIRS",
                                    "lF": "-1",
                                    "lT": "1",
                                    "level": "UP",
                                    "orig": {
                                        "stopID": "5006002",
                                        "area": "80",
                                        "platform": "",
                                        "x": "3508378.00000",
                                        "y": "761235.00000",
                                        "mapName": "NBWT",
                                        "georef": "0:-1:NBWT:100"
                                    },
                                    "dest": {
                                        "stopID": "5006002",
                                        "area": "1",
                                        "x": "3508457.00000",
                                        "y": "761235.00000",
                                        "mapName": "NBWT",
                                        "georef": "1000253094:119:NBWT:100"
                                    }
                                }
                            ]
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3509291.05412,761162.56014 3509255.41310,761160.59495 3509239.77803,761159.84220 3509223.89988,761158.90077 3509209.29275,761156.88965 3509198.52763,761155.85081 3509187.41591,761154.31209 3509179.62934,761152.61224 3509170.41472,761150.43653 3509149.23762,761143.80984 3509081.83669,761119.29829 3509066.00849,761112.74049 3508998.66655,761087.84975 3508865.45541,761037.77439 3508847.84485,761029.65080 3508834.71442,761021.34219 3508827.92757,761014.24686 3508812.40775,760983.42300 3508807.69915,760973.88900 3508803.77594,760967.90121 3508800.18599,760963.31407 3508795.28639,760958.64001 3508789.74752,760954.45624 3508784.83645,760951.85060 3508779.66876,760949.80138 3508774.48746,760948.45276 3508767.42990,760946.92913 3508760.22687,760946.47329 3508740.48714,760945.56986 3508733.86652,760945.90263 3508717.23451,760947.02934 3508699.11729,760948.71432 3508699.11729,760948.71432 3508697.77854,760948.83871 3508679.17721,760951.46961 3508664.10760,760954.40639 3508658.41580,760955.94978 3508653.80578,760957.71390 3508649.11653,760960.57907 3508643.90546,760963.78977 3508636.66838,760969.91713 3508568.00915,761039.02457 3508538.60683,761065.48035 3508477.98549,761114.37970 3508436.17735,761145.09051 3508418.05409,761157.98402 3508401.05527,761170.13071 3508352.63648,761208.66844 3508318.84392,761237.76512",
                    "interchange": {
                        "desc": "Fussweg",
                        "type": "100",
                        "path": "3508318.00000,761237.00000 3508318.38653,761236.30453 3508340.50000,761217.18000 3508339.58000,761216.21000 3508338.12000,761214.56000 3508349.56000,761205.15000 3508352.64000,761208.66000 3508355.17000,761211.38000 3508358.89000,761215.59000 3508362.26000,761219.37000 3508366.58000,761219.45000 3508373.46000,761227.15000 3508372.71000,761227.81000 3508376.12000,761231.53000 3508390.79000,761218.72000 3508398.57000,761211.94000 3508400.94000,761209.74000 3508420.58000,761191.53000 3508442.41000,761170.98000 3508459.59655,761154.80069 3508457.00000,761158.00000"
                    },
                    "turnInst": [
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "LEAVE",
                            "name": "Ausstieg U-Bahn rechts",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "30",
                            "dis": "0",
                            "cDis": "33",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "0",
                            "fPCIdx": "0",
                            "tPCIdx": "0",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508318.00000,761237.00000"
                        },
                        {
                            "dir": "STRAIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Vaihingen",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "229",
                            "tTime": "30",
                            "ctTime": "30",
                            "dis": "33",
                            "cDis": "33",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "1",
                            "fPCIdx": "0",
                            "tPCIdx": "4",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508318.00000,761237.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Weg im Geb�ude",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "231",
                            "tTime": "13",
                            "ctTime": "43",
                            "dis": "15",
                            "cDis": "48",
                            "niveau": "0",
                            "fPLIdx": "2",
                            "tPLIdx": "2",
                            "fPCIdx": "4",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "BUILDING_WAY"
                                }
                            ],
                            "coords": "3508338.00000,761215.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "319",
                            "tTime": "34",
                            "ctTime": "77",
                            "dis": "34",
                            "cDis": "82",
                            "niveau": "0",
                            "fPLIdx": "3",
                            "tPLIdx": "8",
                            "fPCIdx": "5",
                            "tPCIdx": "11",
                            "guideSigns": null,
                            "attrs": [],
                            "coords": "3508350.00000,761205.00000"
                        },
                        {
                            "dir": "RIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Bahnsteig",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "49",
                            "tTime": "106",
                            "ctTime": "183",
                            "dis": "119",
                            "cDis": "201",
                            "dUp": "1",
                            "dDown": "1",
                            "niveau": "0",
                            "fPLIdx": "9",
                            "tPLIdx": "9",
                            "fPCIdx": "11",
                            "tPCIdx": "20",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508373.00000,761228.00000"
                        },
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "ENTER",
                            "name": "Einstieg S-Bahn",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "183",
                            "dis": "0",
                            "cDis": "201",
                            "niveau": "0",
                            "fPLIdx": "9",
                            "tPLIdx": "9",
                            "fPCIdx": "20",
                            "tPCIdx": "20",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3508457.00000,761158.00000"
                        }
                    ]
                },
                {
                    "timeMinute": "9",
                    "points": [
                        {
                            "name": "Vaihingen",
                            "nameWO": "Vaihingen",
                            "platformName": "Gleis 1",
                            "plannedPlatformName": "Gleis 1",
                            "place": "Stuttgart",
                            "nameWithPlace": "Vaihingen",
                            "usage": "departure",
                            "pointType": "Gleis",
                            "omc": "8111000",
                            "placeID": "51",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:50",
                                "timeSec": "11:50:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:50",
                                "rtTimeSec": "11:50:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1150",
                                "timeSec": "115000",
                                "rtDate": "20200307",
                                "rtTime": "1150",
                                "rtTimeSec": "115000"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C32.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uvaih.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5006002",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:1",
                                "pointGid": "de:08111:6002:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508457.00000,761158.00000",
                                "niveau": "1"
                            }
                        },
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "platformName": "Gleis 4",
                            "plannedPlatformName": "Gleis 4",
                            "place": "Böblingen",
                            "nameWithPlace": "Böblingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8115003",
                            "placeID": "1",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "11:59",
                                "timeSec": "11:59:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "11:59",
                                "rtTimeSec": "11:59:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1159",
                                "timeSec": "115900",
                                "rtDate": "20200307",
                                "rtTime": "1159",
                                "rtTimeSec": "115900"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C33.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uboebl.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "4",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:4",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500406.00000,765516.00000",
                                "niveau": "0"
                            }
                        }
                    ],
                    "mode": {
                        "name": "S-Bahn S1",
                        "number": "S1",
                        "symbol": "S1",
                        "product": "S-Bahn",
                        "productId": "0",
                        "type": "2",
                        "code": "1",
                        "mtSubcode": "0",
                        "destination": "Herrenberg",
                        "destID": "5004512",
                        "desc": "Kirchheim (T) - Plochingen - Stuttgart - Herrenberg",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "10",
                            "line": "10001",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:10001: :H:j20",
                            "tripCode": "7127",
                            "operator": "DB",
                            "opCode": "10",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Vaihingen",
                            "nameWO": "Vaihingen",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5006002",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08111:6002",
                                "areaGid": "de:08111:6002:1",
                                "pointGid": "de:08111:6002:1:1",
                                "zone": "vvs:1",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    }
                                ],
                                "coords": "3508457.00000,761158.00000",
                                "niveau": "1",
                                "depDateTime": "20200307 11:50",
                                "depDateTimeSec": "20200307 11:50:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Rohr",
                            "nameWO": "Rohr",
                            "place": "Stuttgart",
                            "nameWithPlace": "",
                            "omc": "8111000",
                            "placeID": "51",
                            "platformName": "Gleis 2",
                            "desc": "",
                            "ref": {
                                "id": "5006001",
                                "area": "1",
                                "platform": "2",
                                "gid": "de:08111:6001",
                                "areaGid": "de:08111:6001:1",
                                "pointGid": "de:08111:6001:1:2",
                                "zone": "vvs:1|2",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "2"
                                    }
                                ],
                                "coords": "3508029.00000,762170.00000",
                                "niveau": "2",
                                "arrDateTime": "20200307 11:51",
                                "arrDateTimeSec": "20200307 11:51:00",
                                "depDateTime": "20200307 11:52",
                                "depDateTimeSec": "20200307 11:52:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Goldberg",
                            "nameWO": "Goldberg",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003212",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3212",
                                "areaGid": "de:08115:3212:1",
                                "pointGid": "de:08115:3212:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3501526.00000,764560.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 11:57",
                                "arrDateTimeSec": "20200307 11:57:00",
                                "depDateTime": "20200307 11:57",
                                "depDateTimeSec": "20200307 11:57:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 4",
                            "desc": "",
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "4",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:4",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500406.00000,765516.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 11:59",
                                "arrDateTimeSec": "20200307 11:59:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "footpath": [
                        {
                            "position": "AFTER",
                            "duration": "0",
                            "dTM": "0"
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3508457.41476,761158.14743 3508443.17670,761171.46888 3508402.05764,761210.77451 3508391.80793,761219.85298 3508374.26925,761235.23645 3508369.21340,761239.20286 3508331.75362,761271.09630 3508303.01837,761292.49004 3508241.25636,761334.22691 3508197.80792,761362.15821 3508161.11629,761387.19918 3508145.39570,761398.85394 3508130.56756,761412.08648 3508115.49810,761426.38688 3508104.76520,761437.72297 3508086.77706,761458.79986 3508066.44876,761484.77304 3508043.16315,761521.48161 3508022.72329,761557.25191 3508019.34706,761563.06160 3507992.57613,761612.14087 3507981.60554,761637.90028 3507972.90417,761660.67617 3507957.47304,761711.37390 3507955.72374,761717.90408 3507953.77699,761725.29081 3507947.84643,761751.25431 3507945.32826,761765.63661 3507943.51961,761777.05987 3507941.91750,761788.84980 3507938.12470,761822.92821 3507936.31679,761866.22267 3507935.94650,761885.41709 3507939.62978,761924.97846 3507941.45896,761938.52059 3507949.26406,761978.91017 3507957.88839,762010.55790 3507974.72430,762057.57358 3507979.17612,762068.00938 3507992.51335,762096.77018 3508005.94625,762125.45298 3508020.65364,762155.07916 3508028.70267,762169.82452 3508028.70267,762169.82452 3508034.95893,762181.26966 3508040.73521,762191.51447 3508065.69299,762236.32754 3508084.60971,762270.82939 3508089.43442,762279.34073 3508090.55610,762281.55208 3508109.78928,762320.97976 3508119.11278,762341.49466 3508128.52580,762362.81010 3508139.25440,762388.03801 3508144.83577,762400.61828 3508149.76957,762413.17724 3508153.89922,762424.31395 3508161.04671,762446.11078 3508164.73814,762459.49444 3508168.31293,762473.62334 3508171.40954,762487.84189 3508174.09496,762502.67266 3508176.23713,762518.39385 3508179.32983,762540.02974 3508180.54585,762561.53490 3508180.91679,762573.73349 3508181.07407,762585.75445 3508180.64543,762604.77102 3508179.63375,762617.56100 3508178.51527,762627.76006 3508177.18972,762637.25884 3508175.04565,762650.68432 3508172.41506,762663.55448 3508169.45986,762675.86909 3508166.15780,762687.51698 3508162.82426,762697.76373 3508159.38691,762707.47685 3508155.40565,762717.65782 3508151.07791,762727.43895 3508147.88703,762734.59400 3508144.30614,762741.77186 3508141.46609,762747.26946 3508138.28787,762753.01220 3508131.80605,762764.33104 3508123.90540,762776.70836 3508117.79576,762785.88041 3508111.01620,762794.90885 3508104.28756,762803.54799 3508089.35806,762820.59483 3508073.95574,762836.44130 3508062.46855,762847.18897 3508058.20516,762850.68689 3508049.83368,762858.22739 3508049.24558,762858.67305 3508028.46342,762874.56044 3508006.35630,762890.32731 3508004.88554,762891.10783 3507980.41660,762907.35613 3507805.82679,763011.27649 3507791.57576,763019.74774 3507778.31790,763027.98405 3507751.02962,763044.68006 3507723.68967,763061.38712 3507697.03370,763077.87070 3507650.33949,763106.79180 3507612.56375,763129.55086 3507588.21565,763144.22930 3507533.79804,763177.21877 3507479.50469,763210.04073 3507453.18525,763226.06677 3507371.24759,763275.91618 3507357.95879,763283.94024 3507356.68647,763284.65361 3507356.20845,763284.94337 3507318.66546,763307.39989 3507291.70530,763323.82633 3507243.95505,763353.19020 3507242.42535,763354.10404 3507153.62888,763407.47311 3507119.60732,763428.02223 3507104.75834,763436.73713 3507083.12819,763449.33042 3507062.06356,763461.03329 3507039.04943,763473.55030 3507025.70642,763480.17247 3506991.39992,763497.21823 3506924.80601,763527.77035 3506872.63711,763552.03220 3506782.36914,763593.02014 3506684.59649,763637.52957 3506661.35694,763647.47648 3506629.70826,763660.68034 3506614.66309,763666.45838 3506590.83318,763675.29364 3506574.45541,763680.81736 3506558.52602,763685.85121 3506540.79340,763690.96495 3506523.25906,763695.72255 3506502.06720,763701.02922 3506491.51541,763703.67691 3506481.14731,763706.04636 3506433.89554,763714.37404 3506417.52913,763717.18390 3506343.41645,763729.86715 3506285.31691,763739.95167 3506204.52893,763753.77480 3506140.12947,763764.92118 3506083.59664,763774.66829 3506038.81607,763782.26715 3505973.23787,763793.02366 3505903.88522,763805.47366 3505819.52615,763819.92884 3505780.55827,763826.10735 3505760.18720,763829.05284 3505739.49945,763831.84289 3505727.09862,763833.57915 3505714.42531,763835.17109 3505689.37282,763838.09883 3505639.01627,763842.71984 3505603.89376,763845.00114 3505538.36718,763849.93654 3505437.55589,763857.14047 3505366.80303,763862.12338 3505337.29629,763864.23086 3505276.65609,763868.50248 3505207.60308,763873.29275 3505148.79582,763877.92827 3505125.12593,763880.06267 3505109.40511,763881.73386 3505094.61922,763883.55984 3505080.14993,763885.50782 3505065.42323,763887.70064 3505050.31417,763890.33859 3505036.11785,763893.02016 3505024.82870,763895.38774 3505020.03787,763896.47068 3505014.65832,763897.69870 3505006.27632,763899.73005 3504998.59348,763901.66068 3504982.82321,763905.80028 3504971.47599,763909.14640 3504961.30627,763912.26905 3504943.57953,763918.15616 3504928.01638,763923.56315 3504909.82644,763930.14003 3504893.71921,763936.33694 3504858.38553,763950.85732 3504832.00674,763961.90026 3504812.03685,763970.34656 3504809.83676,763971.26031 3504763.96612,763990.65978 3504702.06924,764017.20041 3504638.16986,764044.02001 3504611.57680,764055.15105 3504577.26531,764070.28044 3504556.56600,764078.82650 3504535.40281,764087.26166 3504508.46978,764097.18036 3504481.16810,764106.47648 3504454.71911,764114.37062 3504439.08776,764118.58642 3504427.57740,764121.36443 3504392.12576,764129.22083 3504376.80986,764132.15737 3504360.75755,764134.71635 3504345.73543,764136.84079 3504329.65333,764138.97712 3504304.73812,764141.23134 3504285.27661,764142.46936 3504264.78448,764143.59689 3504249.75349,764143.79725 3504243.60711,764143.85746 3504209.54715,764142.95992 3504193.06527,764142.10477 3504177.66530,764141.03749 3504150.05939,764138.01082 3504123.28520,764134.84996 3504069.05827,764126.52669 3503984.16956,764113.14254 3503847.30750,764091.50797 3503700.25790,764068.15308 3503695.13421,764067.37800 3503621.77554,764055.73785 3503566.74753,764046.99878 3503557.41298,764045.44780 3503500.79463,764035.73048 3503465.47406,764030.44777 3503309.96739,764002.43949 3503255.92663,763993.51887 3503255.56590,763993.44124 3503254.88865,763993.33042 3503230.76484,763988.94054 3503202.48983,763984.95324 3503180.52389,763982.49688 3503160.55314,763980.75102 3503147.25911,763979.89103 3503133.31749,763979.30937 3503112.45696,763979.12069 3503103.15306,763979.31483 3503093.35611,763979.74276 3503083.26477,763980.24867 3503072.50380,763981.13302 3503061.55890,763982.18426 3503050.11369,763983.65831 3503039.11743,763985.04315 3503029.01926,763986.57204 3503009.37531,763990.27447 3502993.13922,763993.69702 3502977.68335,763997.09687 3502946.94877,764004.96391 3502864.80606,764027.18004 3502845.33935,764032.53874 3502784.46606,764049.28287 3502692.16536,764074.28154 3502571.48370,764107.24268 3502537.49504,764116.51012 3502522.87797,764120.51997 3502498.96508,764127.00260 3502483.76652,764131.16828 3502473.55807,764133.95283 3502431.32578,764145.55849 3502409.77527,764151.37250 3502387.56975,764157.56480 3502343.29830,764169.65995 3502262.24754,764191.72224 3502227.46294,764201.19940 3502110.95655,764233.07032 3502060.96489,764246.73333 3501937.73650,764280.44906 3501929.17633,764283.02077 3501904.69582,764291.19135 3501885.81656,764297.71417 3501872.63435,764302.82277 3501860.23983,764308.10900 3501847.57297,764313.58434 3501836.23845,764318.97027 3501826.60415,764323.74400 3501816.57982,764328.94042 3501806.74687,764334.17012 3501797.98863,764339.33274 3501788.79620,764344.94030 3501779.76570,764350.57004 3501767.92384,764358.32462 3501753.20446,764368.60439 3501745.27813,764374.37830 3501737.67566,764380.10761 3501732.09716,764384.57970 3501711.33592,764401.24429 3501695.30685,764414.37112 3501665.22861,764440.29045 3501651.00265,764452.68268 3501630.81543,764470.46997 3501602.15701,764495.19867 3501574.88945,764519.15954 3501549.83694,764541.17361 3501539.17263,764550.53985 3501529.78893,764558.88265 3501527.31603,764561.02954 3501527.31603,764561.02954 3501497.75881,764586.63646 3501468.00266,764612.65473 3501445.18674,764632.63273 3501423.43786,764651.67625 3501422.82697,764652.19906 3501406.48758,764666.37045 3501341.32810,764723.67824 3501284.05750,764773.51061 3501179.65616,764864.24185 3501122.63298,764914.05027 3500949.83499,765065.62967 3500949.74666,765065.70753 3500940.29493,765073.88254 3500880.58793,765125.57938 3500826.31266,765173.23812 3500801.67383,765194.40363 3500799.12678,765196.76149 3500769.55562,765223.08738 3500746.45493,765242.82902 3500740.87481,765247.53365 3500737.70930,765250.21406 3500736.80382,765250.98148 3500684.19669,765292.50018 3500634.14313,765329.78125 3500626.21431,765335.76486 3500600.66826,765355.31711 3500585.57616,765367.18406 3500564.22641,765385.55697 3500556.17974,765392.73037 3500541.62493,765404.74171 3500525.44303,765418.05423 3500488.89716,765446.81460 3500478.05262,765455.65616 3500452.86635,765476.13070 3500422.06985,765501.94330 3500406.08622,765515.82261",
                    "interchange": {
                        "desc": "Fussweg",
                        "type": "100",
                        "path": "3500404.49302,765516.03446 3500407.54000,765513.46000 3500406.13000,765511.60000 3500402.88000,765508.69000 3500399.86667,765511.35222 3500400.63314,765510.67505"
                    },
                    "turnInst": [
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "LEAVE",
                            "name": "Ausstieg S-Bahn rechts",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "17",
                            "dis": "0",
                            "cDis": "10",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "0",
                            "fPCIdx": "0",
                            "tPCIdx": "0",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500404.00000,765516.00000"
                        },
                        {
                            "dir": "STRAIGHT",
                            "manoeuvre": "UNKNOWN",
                            "name": "Bahnsteig",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "227",
                            "tTime": "17",
                            "ctTime": "17",
                            "dis": "10",
                            "cDis": "10",
                            "dUp": "1",
                            "dDown": "1",
                            "niveau": "0",
                            "fPLIdx": "0",
                            "tPLIdx": "3",
                            "fPCIdx": "0",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500404.00000,765516.00000"
                        },
                        {
                            "dir": "UNKNOWN",
                            "manoeuvre": "ENTER",
                            "name": "Einstieg S-Bahn",
                            "dirHint": "",
                            "place": "",
                            "skyDir": "0",
                            "tTime": "0",
                            "ctTime": "17",
                            "dis": "0",
                            "cDis": "10",
                            "niveau": "0",
                            "fPLIdx": "3",
                            "tPLIdx": "3",
                            "fPCIdx": "5",
                            "tPCIdx": "5",
                            "guideSigns": null,
                            "attrs": [
                                {
                                    "name": "INDOOR_TYPE",
                                    "value": "PLATFORM_WAY"
                                }
                            ],
                            "coords": "3500401.00000,765511.00000"
                        }
                    ]
                },
                {
                    "timeMinute": "5",
                    "points": [
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "platformName": "Gleis 5",
                            "plannedPlatformName": "Gleis 5",
                            "place": "Böblingen",
                            "nameWithPlace": "Böblingen",
                            "usage": "departure",
                            "pointType": "Gleis",
                            "omc": "8115003",
                            "placeID": "1",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "12:04",
                                "timeSec": "12:04:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "12:04",
                                "rtTimeSec": "12:04:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1204",
                                "timeSec": "120400",
                                "rtDate": "20200307",
                                "rtTime": "1204",
                                "rtTimeSec": "120400"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C33.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uboebl.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "5",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:5",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500398.00000,765509.00000",
                                "niveau": "0"
                            }
                        },
                        {
                            "name": "Maichingen",
                            "nameWO": "Maichingen",
                            "platformName": "Gleis 1",
                            "plannedPlatformName": "Gleis 1",
                            "place": "Maichingen",
                            "nameWithPlace": "Maichingen",
                            "usage": "arrival",
                            "pointType": "Gleis",
                            "omc": "8115045",
                            "placeID": "5",
                            "desc": "",
                            "dateTime": {
                                "date": "07.03.2020",
                                "time": "12:09",
                                "timeSec": "12:09:00",
                                "rtDate": "07.03.2020",
                                "rtTime": "12:09",
                                "rtTimeSec": "12:09:00"
                            },
                            "stamp": {
                                "date": "20200307",
                                "time": "1209",
                                "timeSec": "120900",
                                "rtDate": "20200307",
                                "rtTime": "1209",
                                "rtTimeSec": "120900"
                            },
                            "links": [
                                {
                                    "type": "RM",
                                    "href": "FILELOAD?Filename=vvs1_5E6624C34.pdf"
                                },
                                {
                                    "type": "SM",
                                    "href": "vvs/uMaich.pdf"
                                }
                            ],
                            "ref": {
                                "id": "5003198",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3198",
                                "areaGid": "de:08115:3198:1",
                                "pointGid": "de:08115:3198:1:1",
                                "NaPTANID": "",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3497838.00000,761770.00000",
                                "niveau": "0"
                            }
                        }
                    ],
                    "mode": {
                        "name": "S-Bahn S60",
                        "number": "S60",
                        "symbol": "S60",
                        "product": "S-Bahn",
                        "productId": "0",
                        "type": "2",
                        "code": "1",
                        "mtSubcode": "0",
                        "destination": "Schwabstraße",
                        "destID": "5006052",
                        "desc": "Böblingen - Renningen (- Stuttgart)",
                        "timetablePeriod": "",
                        "realtime": "0",
                        "diva": {
                            "branch": "10",
                            "line": "10060",
                            "supplement": " ",
                            "dir": "H",
                            "project": "j20",
                            "network": "vvs",
                            "stateless": "vvs:10060: :H:j20",
                            "tripCode": "7029",
                            "operator": "DB",
                            "opCode": "10",
                            "isTTB": "1",
                            "isSTT": "1",
                            "isROP": "1",
                            "attrs": []
                        }
                    },
                    "hints": null,
                    "stopSeq": [
                        {
                            "name": "Böblingen",
                            "nameWO": "Böblingen",
                            "place": "Böblingen",
                            "nameWithPlace": "",
                            "omc": "8115003",
                            "placeID": "1",
                            "platformName": "Gleis 5",
                            "desc": "",
                            "ref": {
                                "id": "5007100",
                                "area": "1",
                                "platform": "5",
                                "gid": "de:08115:7100",
                                "areaGid": "de:08115:7100:1",
                                "pointGid": "de:08115:7100:1:5",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "0"
                                    }
                                ],
                                "coords": "3500398.00000,765509.00000",
                                "niveau": "0",
                                "depDateTime": "20200307 12:04",
                                "depDateTimeSec": "20200307 12:04:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Sindelfingen",
                            "nameWO": "Sindelfingen",
                            "place": "Sindelfingen",
                            "nameWithPlace": "",
                            "omc": "8115045",
                            "placeID": "9",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003201",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3201",
                                "areaGid": "de:08115:3201:1",
                                "pointGid": "de:08115:3201:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3500021.00000,763745.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 12:06",
                                "arrDateTimeSec": "20200307 12:06:00",
                                "depDateTime": "20200307 12:07",
                                "depDateTimeSec": "20200307 12:07:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        },
                        {
                            "name": "Maichingen",
                            "nameWO": "Maichingen",
                            "place": "Maichingen",
                            "nameWithPlace": "",
                            "omc": "8115045",
                            "placeID": "5",
                            "platformName": "Gleis 1",
                            "desc": "",
                            "ref": {
                                "id": "5003198",
                                "area": "1",
                                "platform": "1",
                                "gid": "de:08115:3198",
                                "areaGid": "de:08115:3198:1",
                                "pointGid": "de:08115:3198:1:1",
                                "zone": "vvs:3",
                                "attrs": [
                                    {
                                        "name": "AREA_NIVEAU_DIVA",
                                        "value": "1"
                                    },
                                    {
                                        "name": "AREA_NIVEAU_GIS",
                                        "value": "  0.00"
                                    }
                                ],
                                "coords": "3497838.00000,761770.00000",
                                "niveau": "0",
                                "arrDateTime": "20200307 12:09",
                                "arrDateTimeSec": "20200307 12:09:00",
                                "arrDelay": "0",
                                "arrValid": "0",
                                "depDelay": "0",
                                "depValid": "0"
                            }
                        }
                    ],
                    "infos": null,
                    "format": "x,y",
                    "path": "3500398.38433,765509.33994 3500414.23545,765495.74980 3500415.13366,765495.02691 3500446.22463,765468.80288 3500468.57653,765451.85374 3500479.40635,765442.98996 3500488.61655,765436.53940 3500510.45288,765420.49089 3500524.11713,765410.88171 3500549.46507,765393.13132 3500562.54759,765384.03364 3500585.00921,765366.78378 3500600.66826,765355.31711 3500626.21431,765335.76486 3500634.14313,765329.78125 3500647.57863,765319.48233 3500660.68270,765308.53844 3500668.12545,765301.95434 3500675.28840,765295.27018 3500684.67450,765286.03919 3500692.76483,765277.24203 3500693.89851,765276.02978 3500707.74525,765258.95836 3500714.00965,765250.35043 3500723.61576,765235.23667 3500732.00701,765219.97848 3500736.69563,765210.18085 3500745.73406,765190.00735 3500753.24861,765171.20184 3500754.18331,765168.73300 3500758.05454,765158.29047 3500763.24269,765140.74184 3500767.32644,765123.05992 3500769.49659,765109.95983 3500770.99673,765096.59294 3500771.85637,765083.42631 3500772.19393,765075.01926 3500772.38474,765070.40428 3500772.49336,765056.70396 3500772.17604,765051.01037 3500771.66682,765041.69157 3500769.82387,765023.32095 3500766.82509,765005.06168 3500763.00927,764987.87008 3500758.03764,764970.70087 3500753.18428,764957.02343 3500747.85980,764943.50173 3500741.41627,764929.65768 3500734.18508,764916.13621 3500724.72299,764900.47989 3500714.49540,764885.64656 3500707.15438,764876.07281 3500702.36844,764870.40199 3500695.64612,764863.01885 3500685.67686,764852.60023 3500675.42789,764842.21498 3500664.79625,764832.83059 3500653.87757,764823.74646 3500646.29419,764817.76453 3500640.59562,764813.35036 3500632.66627,764807.46854 3500613.94370,764794.14829 3500595.99427,764781.41729 3500578.34667,764767.86329 3500561.26596,764753.71981 3500552.66665,764745.68058 3500546.67363,764739.83181 3500532.81750,764725.28761 3500519.78588,764710.02047 3500507.56408,764694.19722 3500496.33610,764677.53983 3500485.78544,764660.53763 3500485.47620,764659.94827 3500482.51640,764654.76641 3500477.71592,764646.17074 3500470.59612,764632.22634 3500461.60609,764612.81085 3500453.39642,764592.93935 3500444.26612,764566.34007 3500436.33563,764537.08292 3500432.28550,764518.65673 3500429.03773,764499.44094 3500426.60705,764479.50226 3500425.13337,764459.64136 3500424.42505,764436.46652 3500424.78414,764413.30273 3500425.33577,764406.61934 3500426.02622,764384.96790 3500427.15832,764363.21635 3500431.10598,764288.12009 3500432.87685,764243.66065 3500432.86938,764242.07043 3500432.87664,764240.71375 3500432.92800,764238.40070 3500435.58886,764184.63343 3500434.70355,764157.03268 3500432.70727,764136.80484 3500430.19588,764118.51197 3500426.96327,764102.12074 3500421.06557,764079.07970 3500413.49705,764056.75048 3500403.78640,764031.65240 3500393.26651,764012.13680 3500380.70759,763989.84121 3500365.92582,763967.59020 3500353.34543,763952.56728 3500335.89945,763933.26325 3500319.90386,763918.14036 3500303.48886,763904.16284 3500294.01535,763897.27976 3500276.24620,763885.15934 3500258.99974,763873.45028 3500219.81823,763847.12976 3500214.38601,763843.79382 3500202.55733,763836.68826 3500185.94423,763827.01399 3500152.77716,763810.27861 3500133.40401,763799.36989 3500078.62672,763773.07087 3500063.49350,763765.69815 3500040.33739,763754.39991 3500020.93521,763744.71404 3500020.93521,763744.71404 3500007.74529,763738.11961 3499994.81302,763732.05892 3499989.58713,763729.63464 3499983.34550,763726.73216 3499955.33924,763712.50886 3499912.97311,763692.07995 3499863.52670,763669.10394 3499812.57926,763644.43714 3499766.09986,763621.73840 3499700.80835,763593.16662 3499672.73722,763579.03087 3499653.27747,763568.23168 3499627.60623,763551.16007 3499588.79829,763520.44260 3499570.61301,763499.90175 3499561.72281,763489.77033 3499540.96981,763460.68870 3499529.42370,763439.77020 3499518.30464,763418.00656 3499491.20363,763355.91880 3499482.44758,763332.50950 3499474.03747,763309.60064 3499466.19382,763289.87225 3499457.26833,763270.07702 3499450.88882,763255.94233 3499443.50827,763243.09749 3499434.75893,763229.32951 3499425.57526,763216.95151 3499418.82734,763207.85428 3499410.25447,763196.69957 3499403.73463,763188.73663 3499400.83524,763185.63372 3499390.35625,763174.61220 3499375.82976,763161.14371 3499365.69650,763152.39076 3499354.84935,763143.92683 3499338.41656,763132.92674 3499328.94545,763126.80933 3499318.83407,763120.65847 3499304.85911,763112.93912 3499297.95627,763109.16840 3499290.13348,763105.49764 3499279.05792,763100.48086 3499268.06325,763096.10905 3499246.09597,763087.91028 3499201.66852,763071.42344 3499157.17507,763055.08080 3499113.44721,763039.06042 3499062.34588,763020.15825 3499051.36620,763016.09739 3498988.46884,762992.89999 3498863.56605,762946.99256 3498659.13993,762871.89462 3498556.66401,762834.23714 3498504.12419,762814.64003 3498479.06865,762804.98063 3498466.87587,762799.75065 3498453.93261,762794.03113 3498442.51268,762788.48994 3498431.16641,762782.77083 3498416.30311,762774.87107 3498398.63683,762764.11252 3498382.22901,762753.43212 3498363.82769,762740.19338 3498348.07545,762727.91174 3498332.19862,762714.17324 3498316.49876,762699.50063 3498306.43464,762689.40021 3498297.50373,762679.66709 3498285.47614,762665.27354 3498271.55816,762648.27719 3498257.56686,762630.69141 3498232.19632,762597.50000 3498202.20674,762557.99057 3498174.18886,762521.17278 3498147.00311,762483.74350 3498094.70713,762410.94253 3498068.87559,762375.92646 3498046.65595,762345.14844 3498029.94503,762323.07958 3497997.83964,762282.03367 3497957.31448,762226.83928 3497937.78703,762201.96676 3497918.68738,762174.83688 3497910.02347,762163.50189 3497901.76474,762151.04388 3497895.50674,762140.59942 3497890.46964,762131.76788 3497885.07966,762122.11329 3497880.21953,762112.41442 3497877.78558,762108.08764 3497869.67616,762090.44752 3497861.65542,762071.94003 3497853.80465,762051.69781 3497847.29273,762032.50142 3497843.58922,762019.60028 3497839.72473,762004.45274 3497835.00854,761984.62317 3497830.64654,761962.33612 3497828.27703,761944.11993 3497828.22569,761943.68621 3497827.06698,761933.83305 3497826.19602,761922.00057 3497825.27646,761902.78411 3497824.82690,761885.91424 3497825.00992,761869.58951 3497825.87725,761853.19834 3497828.26411,761827.14410 3497829.72536,761816.00200 3497831.58427,761803.97043 3497835.08667,761785.10042 3497836.99582,761776.28267 3497837.15797,761775.55990 3497838.20469,761770.70068"
                }
            ],
            "itdFare": {
                "fares": {
                    "fare": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "currency": "EUR",
                        "unitName": "Zonen",
                        "fareAdult": "4.20",
                        "fareChild": "2.10",
                        "unitsAdult": "3",
                        "unitsChild": "3",
                        "fareBikeAdult": "",
                        "fareBikeChild": "",
                        "unitsBikeAdult": "",
                        "unitsBikeChild": "",
                        "levelAdult": "",
                        "levelChild": "",
                        "idAdult": "3",
                        "idChild": "10",
                        "note": "",
                        "genericTicketGroups": [
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTicket Mobil"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "3.97"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "1.97"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "17"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "24"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "4er-Ticket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.90"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "7.90"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "32"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "39"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTagesTicket (Automat)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "8.60"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "185"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "EinzelTagesTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "8.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "190"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "GruppenTagesTicket (Automat)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "195"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "GruppenTagesTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "15.50"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "200"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "WochenTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "38.60"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "52"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "MonatsTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "115.20"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "59"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "JahresTicket (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1152.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "66"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "JahresTicket (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1283.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "73"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "MonatsTicket für Schüler, Auszubildende, Studenten"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "83.50"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": "80"
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "SeniorenTicket (MonatsTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "56.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "85"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "SeniorenTicket (JahresTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "560.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "87"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1094.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "91"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (persönlich) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "91.20"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "98"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1219.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "105"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 5 % Rabatt (übertragbar) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "101.57"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "112"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1036.80"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "141"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (persönlich) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "86.40"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "148"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1154.76"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "155"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "FirmenTicket 10 % Rabatt (übertragbar) Abbuchung"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "96.23"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "162"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (MonatsTicket)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "87.70"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "133"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (JahresTicket) (persönlich)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "877.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "119"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "9-Uhr-UmweltTicket (JahresTicket) (übertragbar)"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "3"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "1008.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "126"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            },
                            {
                                "genericTickets": [
                                    {
                                        "ticket": "TICKETTYPE",
                                        "value": "StudiTicket"
                                    },
                                    {
                                        "ticket": "FARE_CATEGORY",
                                        "value": "Netz"
                                    },
                                    {
                                        "ticket": "FARE_ADULT",
                                        "value": "207.00"
                                    },
                                    {
                                        "ticket": "FARE_CHILD",
                                        "value": "0.00"
                                    },
                                    {
                                        "ticket": "CURRENCY_CODE",
                                        "value": "EUR"
                                    },
                                    {
                                        "ticket": "TICKET_ID_ADULT",
                                        "value": "138"
                                    },
                                    {
                                        "ticket": "TICKET_ID_CHILD",
                                        "value": ""
                                    },
                                    {
                                        "ticket": "TARIFF_AUTHORITY",
                                        "value": "vvs"
                                    }
                                ]
                            }
                        ]
                    }
                },
                "tickets": {
                    "ticket": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "currency": "EUR",
                        "weekAdult": "",
                        "weekChild": "",
                        "monthAdult": "",
                        "monthChild": "",
                        "weekEducation": "",
                        "monthEducation": "",
                        "yearAdults": "",
                        "yearChildren": "",
                        "yearStudents": "",
                        "dayAdults": "",
                        "dayChildren": "",
                        "dayStudents": "",
                        "levelAdult": "3",
                        "levelChild": "3",
                        "genericTickets": null
                    }
                },
                "tariffZones": {
                    "tariffZone": {
                        "net": "vvs",
                        "toPR": "2",
                        "fromPR": "0",
                        "neutralZone": "",
                        "zones": [
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "1"
                                    }
                                }
                            },
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "2"
                                    }
                                }
                            },
                            {
                                "zoneElems": {
                                    "zoneElem": {
                                        "zone": "3"
                                    }
                                }
                            }
                        ]
                    }
                },
                "specialTickets": null
            },
            "attrs": []
        }
    ]
}
```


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

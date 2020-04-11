# Transaktion anzeigen

+ **Resource**: `/wbs/transaktion/{transaktionId}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**:
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/transaktion/1",
        "templated": false
      }
    ]
  },
  "_embedded": {
    "positionen": [
      {
        "_embedded": {
          "groesse": [
            {
              "_links": {
                "add": [
                  {
                    "href": "/wbs/kategorie/2/groessen",
                    "templated": false
                  }
                ],
                "update": [
                  {
                    "href": "/kategorie/2",
                    "templated": false
                  }
                ],
                "self": [
                  {
                    "href": "/kategorie/2",
                    "templated": false
                  }
                ],
                "delete": [
                  {
                    "href": "/kategorie/2",
                    "templated": false
                  }
                ]
              },
              "_embedded": {
                "kategorie": [
                  {
                    "_links": {
                      "add": [
                        {
                          "href": "/wbs/traeger/2/kategorien",
                          "templated": false
                        }
                      ],
                      "update": [
                        {
                          "href": "/wbs/kategorie/2",
                          "templated": false
                        }
                      ],
                      "self": [
                        {
                          "href": "/wbs/kategorie/2",
                          "templated": false
                        }
                      ],
                      "delete": [
                        {
                          "href": "/wbs/kategorie/2",
                          "templated": false
                        }
                      ]
                    },
                    "name": "Polo-Hemd",
                    "id": 2
                  }
                ]
              },
              "name": "XXL",
              "id": 2
            }
          ]
        },
        "anzahl": 5,
        "id": 1
      }
    ],
    "von": [
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/traeger/2/zielorte",
              "templated": false
            }
          ],
          "lock": [
            {
              "href": "/wbs/zielort/7/lock",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/zielort/7",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/zielort/7",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/zielort/7",
              "templated": false
            }
          ]
        },
        "erfasst": false,
        "generated": true,
        "name": "Lager",
        "id": 7
      }
    ],
    "benutzer": [
      {
        "_links": {
          "update": [
            {
              "href": "/wbs/benutzer/4",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/benutzer/4",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/benutzer/4",
              "templated": false
            }
          ]
        },
        "einkaeufer": false,
        "mail": "helsaBuchung@domain.de",
        "gravatar": "c887aab8a9d6d06ce149a53de754392f",
        "id": 4,
        "username": "HelsaBuchung"
      }
    ],
    "nach": [
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/traeger/2/zielorte",
              "templated": false
            }
          ],
          "lock": [
            {
              "href": "/wbs/zielort/8/lock",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/zielort/8",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/zielort/8",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/zielort/8",
              "templated": false
            }
          ]
        },
        "erfasst": false,
        "generated": true,
        "name": "Aussonderung",
        "id": 8
      }
    ]
  },
  "datum": "2019-10-01T00:00:00.000+0000",
  "id": 1
}
```

# Transaktionen von Träger anzeigen

+ **Resource**: `/wbs/traeger/{traegerId}/transaktion`
+ **Method**: GET
+ **Query-Parameter**: 
  - `page`, Default: 0 
  - `size`, Default: 20
+ **Response Status**: 200
+ **Response Body**:
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/traeger/2/transaktion?page=2&size=5",
        "templated": false
      }
    ],
    "first": [
      {
        "href": "/wbs/traeger/2/transaktion?page=0&size=5",
        "templated": false
      }
    ],
    "prev": [
      {
        "href": "/wbs/traeger/2/transaktion?page=1&size=5",
        "templated": false
      }
    ],
    "next": [
      {
        "href": "/wbs/traeger/2/transaktion?page=3&size=5",
        "templated": false
      }
    ],
    "last": [
      {
        "href": "/wbs/traeger/2/transaktion?page=9&size=5",
        "templated": false
      }
    ]
  },
  "_embedded": {
    "elemente": [
      {
        "_links": {
          "self": [
            {
              "href": "/wbs/transaktion/1",
              "templated": false
            }
          ]
        },
        "_embedded": {
          "positionen": [
            {
              "_embedded": {
                "groesse": [
                  {
                    "_links": {
                      "add": [
                        {
                          "href": "/wbs/kategorie/2/groessen",
                          "templated": false
                        }
                      ],
                      "update": [
                        {
                          "href": "/kategorie/2",
                          "templated": false
                        }
                      ],
                      "self": [
                        {
                          "href": "/kategorie/2",
                          "templated": false
                        }
                      ],
                      "delete": [
                        {
                          "href": "/kategorie/2",
                          "templated": false
                        }
                      ]
                    },
                    "_embedded": {
                      "kategorie": [
                        {
                          "_links": {
                            "add": [
                              {
                                "href": "/wbs/traeger/2/kategorien",
                                "templated": false
                              }
                            ],
                            "update": [
                              {
                                "href": "/wbs/kategorie/2",
                                "templated": false
                              }
                            ],
                            "self": [
                              {
                                "href": "/wbs/kategorie/2",
                                "templated": false
                              }
                            ],
                            "delete": [
                              {
                                "href": "/wbs/kategorie/2",
                                "templated": false
                              }
                            ]
                          },
                          "name": "Polo-Hemd",
                          "id": 2
                        }
                      ]
                    },
                    "name": "XXL",
                    "id": 2
                  }
                ]
              },
              "anzahl": 5,
              "id": 1
            }
          ],
          "von": [
            {
              "_links": {
                "add": [
                  {
                    "href": "/wbs/traeger/2/zielorte",
                    "templated": false
                  }
                ],
                "lock": [
                  {
                    "href": "/wbs/zielort/7/lock",
                    "templated": false
                  }
                ],
                "update": [
                  {
                    "href": "/wbs/zielort/7",
                    "templated": false
                  }
                ],
                "self": [
                  {
                    "href": "/wbs/zielort/7",
                    "templated": false
                  }
                ],
                "delete": [
                  {
                    "href": "/wbs/zielort/7",
                    "templated": false
                  }
                ]
              },
              "erfasst": false,
              "generated": true,
              "name": "Lager",
              "id": 7
            }
          ],
          "benutzer": [
            {
              "_links": {
                "update": [
                  {
                    "href": "/wbs/benutzer/4",
                    "templated": false
                  }
                ],
                "self": [
                  {
                    "href": "/wbs/benutzer/4",
                    "templated": false
                  }
                ],
                "delete": [
                  {
                    "href": "/wbs/benutzer/4",
                    "templated": false
                  }
                ]
              },
              "einkaeufer": false,
              "mail": "helsaBuchung@domain.de",
              "gravatar": "c887aab8a9d6d06ce149a53de754392f",
              "id": 4,
              "username": "HelsaBuchung"
            }
          ],
          "nach": [
            {
              "_links": {
                "add": [
                  {
                    "href": "/wbs/traeger/2/zielorte",
                    "templated": false
                  }
                ],
                "lock": [
                  {
                    "href": "/wbs/zielort/8/lock",
                    "templated": false
                  }
                ],
                "update": [
                  {
                    "href": "/wbs/zielort/8",
                    "templated": false
                  }
                ],
                "self": [
                  {
                    "href": "/wbs/zielort/8",
                    "templated": false
                  }
                ],
                "delete": [
                  {
                    "href": "/wbs/zielort/8",
                    "templated": false
                  }
                ]
              },
              "erfasst": false,
              "generated": true,
              "name": "Aussonderung",
              "id": 8
            }
          ]
        },
        "datum": "2019-10-01T00:00:00.000+0000",
        "id": 1
      }, { ... }
    ]
  },
  "size": 5, 
  "totalPages": 10,
  "page": 2,
  "totalElements": 49
}
```

# Buchung einer Transaktion

+ **Resource**: `/wbs/traeger/{traegerId}/transaktion`
+ **Method**: POST
+ **Body**: 
```javascript
{
  "von": <zielortId>,
  "nach": <zielortId>,
  "positions": [
    {
      "anzahl": <anzahl>,
      "groesse": <groesseId>
    },
    {
      "anzahl": <anzahl>,
      "groesse": <groesseId>
    }, { ... }
  ]
}
```
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, 
    - wenn die Daten für die neue Transaktion nicht vollständig angegeben wurden.
    - wenn die Zielorte nicht zum gleichen  Träger gehören
    - wenn aus den Ausgangszielort mehr Gegenstände an einen Zielort gebucht werden sollen als existieren.
    - wenn ein Zielort nicht als "Erfassung abgeschlossen" gilt
    - wenn keine Position angegeben wurde
    - wenn eine Größe in mehr als einer Position auftaucht.
+ **Response Body**: _leer_
+ **Resonse-Header**: `Location : /wbs/transaktion/{transaktionId}`


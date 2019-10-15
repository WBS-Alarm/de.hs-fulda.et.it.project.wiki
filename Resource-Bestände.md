# Bestände anzeigen

+ **Resource**: `/wbs/bestand/{groesseId}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**:
```javascript
{
  "_links": {
    "add": [
      {
        "href": "/wbs/zielort/2/bestand",
        "templated": false
      }
    ],
    "update": [
      {
        "href": "/wbs/bestand/1",
        "templated": false
      }
    ],
    "self": [
      {
        "href": "/wbs/bestand/1",
        "templated": false
      }
    ],
    "delete": [
      {
        "href": "/wbs/bestand/1",
        "templated": false
      }
    ]
  },
  "_embedded": {
    "groesse": [
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/kategorie/1/groessen",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/kategorie/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/kategorie/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/kategorie/1",
              "templated": false
            }
          ]
        },
        "name": "XXL",
        "id": 1
      }
    ],
    "kategorie": [
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/traeger/1/kategorien",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/kategorie/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/kategorie/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/kategorie/1",
              "templated": false
            }
          ]
        },
        "name": "Polo-Hemd",
        "id": 1
      }
    ],
    "zielort": [
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/traeger/1/zielorte",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/zielort/2",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/zielort/2",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/zielort/2",
              "templated": false
            }
          ]
        },
        "name": "Wareneingang",
        "id": 2
      }
    ]
  },
  "anzahl": 10,
  "id": 1
}
```

# Bestände zu Zielort anzeigen

+ **Resource**: `/wbs/zielort/{zielortId}/bestand`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**:
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/zielort/2/bestand",
        "templated": false
      }
    ]
  },
  "_embedded": {
    "elemente": [
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/zielort/2/bestand",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/bestand/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/bestand/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/bestand/1",
              "templated": false
            }
          ]
        },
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
                    "href": "/kategorie/1",
                    "templated": false
                  }
                ],
                "self": [
                  {
                    "href": "/kategorie/1",
                    "templated": false
                  }
                ],
                "delete": [
                  {
                    "href": "/kategorie/1",
                    "templated": false
                  }
                ]
              },
              "name": "XXL",
              "id": 1
            }
          ],
          "kategorie": [
            {
              "_links": {
                "add": [
                  {
                    "href": "/wbs/traeger/1/kategorien",
                    "templated": false
                  }
                ],
                "update": [
                  {
                    "href": "/kategorie/1",
                    "templated": false
                  }
                ],
                "self": [
                  {
                    "href": "/kategorie/1",
                    "templated": false
                  }
                ],
                "delete": [
                  {
                    "href": "/kategorie/1",
                    "templated": false
                  }
                ]
              },
              "name": "Polo-Hemd",
              "id": 1
            }
          ]
        },
        "anzahl": 10,
        "id": 1
      }
    ]
  }
}
```

# Bestände zu Zielort erstellen

+ **Resource**: `/wbs/zielort/{zielortId}/bestand`
+ **Method**: POST
+ **Body**: `{"anzahl": <anzahl>, "groessseId" : <groesseId>}`
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, wenn die Daten für die neue Bestände nicht vollständig angegeben wurden.
+ **Response Body**: _leer_
+ **Resonse-Header**: `Location : /wbs/bestand/{bestandId}`

# Bestände bearbeiten

+ **Resource**: `/wbs/bestand/{bestandId}`
+ **Method**: PUT
+ **Body**: `{"anzahl": <anzahl>}`
+ **Response Status**: 200
  - Der Status `400` wird zurückgegeben, wenn die Daten für die neue Bestände nicht vollständig angegeben wurden, oder es sich bei der Anzahl um eine negative Zahl handelt.
  - Der Status `423` wird zurückgegeben, wenn der Zielort alle Bestände bereits erfasst ist und für die Änderung gesperrt ist.
+ **Response Body**: _s. Bestände anzeigen_

# Beständen löschen

+ **Resource**: `/wbs/groesse/{groesseId}`
+ **Method**: DELETE
+ **Response Status**: 200

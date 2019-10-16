# Kategorie anzeigen

+ **Resource**: `/wbs/kategorie/{kategorieId}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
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
  "_embedded": {
    "traeger": [
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/traeger",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/traeger/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/traeger/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/traeger/1",
              "templated": false
            }
          ]
        },
        "name": "Feuerwehr",
        "id": 1
      }
    ]
  },
  "name": "Wareneingang",
  "id": 2
}
```

# Kategorien zu Träger anzeigen

+ **Resource**: `/wbs/traeger/{traegerId}/kategorien`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/traeger/1/kategorien",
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
              "href": "/wbs/traeger/1/kategorien",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/kategorie/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/kategorie/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/kategorie/1",
              "templated": false
            }
          ]
        },
        "name": "Wäscherei",
        "id": 1
      },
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
        "name": "Wareneingang",
        "id": 2
      },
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
              "href": "/wbs/kategorie/3",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/kategorie/3",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/kategorie/3",
              "templated": false
            }
          ]
        },
        "name": "Lager",
        "id": 3
      },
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
              "href": "/wbs/kategorie/4",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/kategorie/4",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/kategorie/4",
              "templated": false
            }
          ]
        },
        "name": "Aussonderung",
        "id": 4
      }
    ]
  }
}
```

# Kategorien zu Träger erstellen

+ **Resource**: `/wbs/traeger/{traegerId}/kategorien`
+ **Method**: POST
+ **Body**: `{"name": "<kategoriename>"}`
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, wenn die Daten für die neue Kategorie nicht vollständig angegeben wurden.
+ **Response Body**: _leer_
+ **Resonse-Header**: `Location : /wbs/kategorie/{kategorieId}`

# Kategorien bearbeiten

+ **Resource**: `/wbs/kategorie/{kategorieId}`
+ **Method**: PUT
+ **Body**: `{"name": "<kategoriename>"}`
+ **Response Status**: 200
  - Der Status `400` wird zurückgegeben, wenn die Daten für die neue Kategorie nicht vollständig angegeben wurden.
+ **Response Body**: _s. Kategorie erstellen_

# Kategorien deaktivieren

+ **Resource**: `/wbs/kategorie/{kategorieId}`
+ **Method**: DELETE
+ **Response Status**: 200

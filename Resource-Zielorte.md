# Zielort anzeigen

+ **Resource**: `/wbs/zielort/{zielortId}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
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

# Zielorte zu Träger anzeigen

+ **Resource**: `/wbs/traeger/{traegerId}/zielorte`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/traeger/1/zielorte",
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
              "href": "/wbs/traeger/1/zielorte",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/zielort/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/zielort/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/zielort/1",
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
      },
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
              "href": "/wbs/zielort/3",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/zielort/3",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/zielort/3",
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
              "href": "/wbs/traeger/1/zielorte",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/zielort/4",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/zielort/4",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/zielort/4",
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

# Zielorte zu Träger erstellen

+ **Resource**: `/wbs/traeger/{traegerId}/zielorte`
+ **Method**: POST
+ **Body**: `{"name": "<zielortname>"}`
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, wenn die Daten für den neuen Träger nicht vollständig angegeben wurden.
+ **Response Body**: _s. Zielort erstellen_

# Zielorte bearbeiten

+ **Resource**: `/wbs/zielort/{zielortId}`
+ **Method**: PUT
+ **Body**: `{"name": "<zielortname>"}`
+ **Response Status**: 200
  - Der Status `400` wird zurückgegeben, wenn die Daten für den neuen Träger nicht vollständig angegeben wurden.
+ **Response Body**: _s. Zielort erstellen_

# Zielorte deaktivieren

+ **Resource**: `/wbs/zielort/{zielortId}`
+ **Method**: DELETE
+ **Response Status**: 200

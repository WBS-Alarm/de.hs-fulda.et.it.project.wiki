# Zielort anzeigen

+ **Resource**: `/zielort/{zielortId}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "add": [
      {
        "href": "/traeger/1/zielorte",
        "templated": false
      }
    ],
    "update": [
      {
        "href": "/zielort/2",
        "templated": false
      }
    ],
    "self": [
      {
        "href": "/zielort/2",
        "templated": false
      }
    ],
    "delete": [
      {
        "href": "/zielort/2",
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
              "href": "/traeger",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/traeger/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/traeger/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/traeger/1",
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

+ **Resource**: `/traeger/{traegerId}/zielorte`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/traeger/1/zielorte",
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
              "href": "/traeger/1/zielorte",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/zielort/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/zielort/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/zielort/1",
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
              "href": "/traeger/1/zielorte",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/zielort/2",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/zielort/2",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/zielort/2",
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
              "href": "/traeger/1/zielorte",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/zielort/3",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/zielort/3",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/zielort/3",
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
              "href": "/traeger/1/zielorte",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/zielort/4",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/zielort/4",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/zielort/4",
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

+ **Resource**: `/traeger/{traegerId}/zielorte`
+ **Method**: POST
+ **Body**: `{"name": "<zielortname>"}`
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, wenn die Daten für den neuen Träger nicht vollständig angegeben wurden.
+ **Response Body**: _s. Zielort erstellen_

# Zielorte bearbeiten

+ **Resource**: `/zielort/{zielortId}`
+ **Method**: PUT
+ **Body**: `{"name": "<zielortname>"}`
+ **Response Status**: 200
  - Der Status `400` wird zurückgegeben, wenn die Daten für den neuen Träger nicht vollständig angegeben wurden.
+ **Response Body**: _s. Zielort erstellen_

# Zielorte deaktivieren

+ **Resource**: `/zielort/{zielortId}`
+ **Method**: DELETE
+ **Response Status**: 200

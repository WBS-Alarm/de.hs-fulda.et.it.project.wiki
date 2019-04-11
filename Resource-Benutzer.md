# Benutzer aufrufen

+ **Resource**: `/wbs/benutzer/{id}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "update": [
      {
        "href": "/wbs/benutzer/2",
        "templated": false
      }
    ],
    "self": [
      {
        "href": "/wbs/benutzer/2",
        "templated": false
      }
    ],
    "delete": [
      {
        "href": "/wbs/benutzer/2",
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
  "einkaeufer": false,
  "mail": "leser@domain.de",
  "gravatar" : "d3c90b7bcd52094d6d79624f4131e243",
  "id": 2,
  "username": "Leser"
}
```

# Benutzer zu einem Träger auflisten

+ **Resource**: `/wbs/traeger/{id}/benutzer`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/traeger/{traegerId}/benutzer",
        "templated": true
      }
    ]
  },
  "_embedded": {
    "elemente": [
      {
        "_links": {
          "update": [
            {
              "href": "/wbs/benutzer/2",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/benutzer/2",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/benutzer/2",
              "templated": false
            }
          ]
        },
        "_embedded": {
          "authorities": [
            {
              "_links": {
                "grant": [
                  {
                    "href": "/wbs/authority/5/grant/{benutzerId}",
                    "templated": true
                  }
                ],
                "delete": [
                  {
                    "href": "/wbs/authority/5/grant/2",
                    "templated": false
                  }
                ]
              },
              "code": "READ",
              "bezeichnung": "Lesender Zugriff",
              "id": 5
            }
          ]
        },
        "einkaeufer": false,
        "mail": "leser@domain.de",
        "gravatar": "d3c90b7bcd52094d6d79624f4131e243",
        "id": 2,
        "username": "Leser"
      },
      {
        "_links": {
          "update": [
            {
              "href": "/wbs/benutzer/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/benutzer/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/benutzer/1",
              "templated": false
            }
          ]
        },
        "_embedded": {
          "authorities": [
            {
              "_links": {
                "grant": [
                  {
                    "href": "/wbs/authority/1/grant/{benutzerId}",
                    "templated": true
                  }
                ],
                "delete": [
                  {
                    "href": "/wbs/authority/1/grant/1",
                    "templated": false
                  }
                ]
              },
              "code": "ADMIN",
              "bezeichnung": "Trägeradministration",
              "id": 1
            }
          ]
        },
        "einkaeufer": false,
        "mail": "superuser@domain.de",
        "gravatar": "ea822810c23c72795457a7c5522fd3fc",
        "id": 1,
        "username": "Superuser"
      }
    ]
  }
}
```

# Benutzer bearbeiten

+ **Resource**: `/wbs/benutzer/{id}`
+ **Method**: PUT
+ **Body**: `{"mail": "<mail>", "einkaeufer" : true|false }`
+ **Response Status**: 200
  - Der Status `404` wird zurückgegeben, wenn der Benutzer für den User nicht sichtbar ist, oder nicht existiert.
+ **Response Body**: s. _Benutzer aufrufen_, mit aktualisierten Daten.

# Benutzer inaktiv setzen

+ **Resource**: `/wbs/benutzer/{id}`
+ **Method**: DELETE
+ **Response Status**: 200
  - Der Status `404` wird zurückgegeben, wenn der Benutzer für den User nicht sichtbar ist, oder nicht existiert.

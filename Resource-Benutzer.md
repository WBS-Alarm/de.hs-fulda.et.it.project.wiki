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

+ **Resource**: `/wbs/traeger/{id}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: s. [Traeger](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Träger)
Die Benutzer werden als Embedded-Resources aufgelistet. Dabei handelt es sich um die aktiven (nicht gelöschten) Benutzer.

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

# Benutzer aufrufen

+ **Resource**: `/benutzer/{id}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "update": [
      {
        "href": "/benutzer/2",
        "templated": false
      }
    ],
    "self": [
      {
        "href": "/benutzer/2",
        "templated": false
      }
    ],
    "delete": [
      {
        "href": "/benutzer/2",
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
  "einkaeufer": false,
  "mail": "leser@domain.de",
  "id": 2,
  "username": "Leser"
}
```

# Benutzer zu einem Träger auflisten

+ **Resource**: `/traeger/{id}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: s. [Traeger](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resourcen---Träger)
Die Benutzer werden als Embedded-Resources aufgelistet. Dabei handelt es sich um die aktiven (nicht gelöschten) Benutzer.

# Benutzer bearbeiten

+ **Resource**: `/benutzer/{id}`
+ **Method**: PUT
+ **Body**: `{"mail": "<mail>", "einkaeufer" : true|false }`
+ **Response Status**: 200
  - Der Status `404` wird zurückgegeben, wenn der Benutzer für den User nicht sichtbar ist, oder nicht existiert.
+ **Response Body**: s. _Benutzer aufrufen_, mit aktualisierten Daten.

# Benutzer inaktiv setzen

+ **Resource**: `/benutzer/{id}`
+ **Method**: DELETE
+ **Response Status**: 200
  - Der Status `404` wird zurückgegeben, wenn der Benutzer für den User nicht sichtbar ist, oder nicht existiert.

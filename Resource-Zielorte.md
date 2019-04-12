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
    ],
    "lock": [
      {
        "href": "/wbs/zielort/2/lock",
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
  "erfasst" : false,
  "generated" : "true",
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
          ],
          "lock": [
            {
              "href": "/wbs/zielort/1/lock",
              "templated": false
            }
          ]
        },
        "name": "Wäscherei",
        "erfasst" : false,
        "generated" : "true",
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
          ],
          "lock": [
            {
              "href": "/wbs/zielort/1/lock",
              "templated": false
            }
          ]
        },
        "name": "Wareneingang",
        "erfasst" : false,
        "generated" : "true",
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
          ],
          "lock": [
            {
              "href": "/wbs/zielort/1/lock",
              "templated": false
            }
          ]
        },
        "name": "Lager",
        "erfasst" : false,
        "generated" : "true",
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
        "erfasst" : true, /* Der Link zu Lock ist dann nicht mehr gültig */
        "generated" : "true",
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
+ **Response Body**: _leer_
+ **Resonse-Header**: `Location : /wbs/zielort/{zielortId}`

# Zielorte bearbeiten

+ **Resource**: `/wbs/zielort/{zielortId}`
+ **Method**: PUT
+ **Body**: `{"name": "<zielortname>"}`
+ **Response Status**: 200
  - Der Status `400` wird zurückgegeben, wenn die Daten für den neuen Träger nicht vollständig angegeben wurden.
+ **Response Body**: _s. Zielort erstellen_

# Zielorte für Erfassung von Beständen sperren

Dies ist erforderlich, damit Benutzer nach der Erfassung der Bestände nicht weiterhin Bestände anpassen können. Um hier eine Sicherheit und Nachvollziehbarkeit in der Buchungsschnittstelle zu gewährleisten, können auf nicht erfasste Zielorte keine Buchungen vorgenommen werden. Sollte nach der Erfassung festgestellt werden, dass Bestände nicht die korrekten Werte enthalten (durch eine Inventur, oder unbemerkte Tippfehler), muss über eine Buchung der Bestand angepasst werden. 

+ **Resource**: `/wbs/zielort/{zielortId}/lock`
+ **Method**: POST
+ **Response Status**: 200

# Zielorte deaktivieren

+ **Resource**: `/wbs/zielort/{zielortId}`
+ **Method**: DELETE
+ **Response Status**: 200

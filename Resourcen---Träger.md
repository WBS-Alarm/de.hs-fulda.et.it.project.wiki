Die URLs werden im folgenden relativ zum Context-Pfad gesetzt.

# Alle Träger anzeigen

+ **Resource**: `/traeger`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/traeger",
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
  }
}
```

# Einen Träger hinzufügen

+ **Resource**: `/traeger`
+ **Method**: POST
+ **Body**: `{"name": "<traegername>"}`
+ **Response Status**: 200
  - Der Status `400` wird zurückgegeben, wenn die Daten für den neuen Träger nicht vollständig angegeben wurden.
+ **Response Body**: 
```javascript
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
  "_embedded": {
    "zielorte": [
      {
        "_links": {
          "add": [
            {
              "href": "/traeger/{traegerId}/zielorte",
              "templated": true
            }
          ],
          "update": [
            {
              "href": "/zielort/9",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/zielort/9",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/zielort/9",
              "templated": false
            }
          ]
        },
        "name": "Wäscherei",
        "id": 9
      },
      {
        "_links": {
          "add": [
            {
              "href": "/traeger/{traegerId}/zielorte",
              "templated": true
            }
          ],
          "update": [
            {
              "href": "/zielort/10",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/zielort/10",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/zielort/10",
              "templated": false
            }
          ]
        },
        "name": "Wareneingang",
        "id": 10
      },
      {
        "_links": {
          "add": [
            {
              "href": "/traeger/{traegerId}/zielorte",
              "templated": true
            }
          ],
          "update": [
            {
              "href": "/zielort/11",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/zielort/11",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/zielort/11",
              "templated": false
            }
          ]
        },
        "name": "Lager",
        "id": 11
      },
      {
        "_links": {
          "add": [
            {
              "href": "/traeger/{traegerId}/zielorte",
              "templated": true
            }
          ],
          "update": [
            {
              "href": "/zielort/12",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/zielort/12",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/zielort/12",
              "templated": false
            }
          ]
        },
        "name": "Aussonderung",
        "id": 12
      }
    ],
    "benutzer": []
  },
  "name": "Feuerwehr",
  "id": 1
}
```
**Wichtig**: Die Links in der Resource stehen nur zur Verfügung, wenn diese über die Berechtigung des angemeldeten Benutzers verwendet werden können. Sollte zum Beispiel der Link `delete` nicht vorhanden sein, kann der Benutzer diesen Träger nicht löschen.

Zusätzlich werden bei der Anlage eines Träger vier Zielorte für den Kleidungstransfer angelegt: _Wäscherei_, _Wareneingang_, _Lager_ und _Aussonderung_ (für weitere Zielorte s. [Zielorte](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resourcen---Zielorte)).

# Einen Träger anzeigen

+ **Resource**: `/traeger/{id}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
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
  "_embedded": {
    "zielorte": [ /* ... */ ],
    "benutzer": [] /* #1 */
  },
  "name": "Feuerwehr",
  "id": 1
}
```
Zu #1: Liste von [Benutzer](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resourcen---Benutzer) 

**Wichtig**: Die Links in der Resource stehen nur zur Verfügung, wenn diese über die Berechtigung des angemeldeten Benutzers verwendet werden können. Sollte zum Beispiel der Link `delete` nicht vorhanden sein, kann der Benutzer diesen Träger nicht löschen.

# Einen Träger ändern

+ **Resource**: `/traeger/{id}`
+ **Method**: PUT
+ **Body**: `{"name": "<traegername>"}`
+ **Response Status**: 200
  - Der Status `400` wird zurückgegeben, wenn die Daten für den Träger nicht vollständig angegeben wurden.
+ **Response Body**: 
```javascript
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
```
**Wichtig**: Die Links in der Resource stehen nur zur Verfügung, wenn diese über die Berechtigung des angemeldeten Benutzers verwendet werden können. Sollte zum Beispiel der Link `delete` nicht vorhanden sein, kann der Benutzer diesen Träger nicht löschen.

# Einen Träger löschen

+ **Resource**: `/traeger/{id}`
+ **Method**: DELETE
+ **Response Status**: 200

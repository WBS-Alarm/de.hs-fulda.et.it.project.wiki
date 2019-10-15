Die URLs werden im folgenden relativ zum Context-Pfad gesetzt.

# Alle Träger anzeigen

+ **Resource**: `/wbs/traeger`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/traeger",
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
  }
}
```

# Einen Träger hinzufügen

+ **Resource**: `/wbs/traeger`
+ **Method**: POST
+ **Body**: `{"name": "<traegername>"}`
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, wenn die Daten für den neuen Träger nicht vollständig angegeben wurden.
+ **Response Body**: _leer_
+ **Resonse-Header**: `Location : /wbs/traeger/{traegerId}`

Zusätzlich werden bei der Anlage eines Träger vier Zielorte für den Kleidungstransfer angelegt: _Wäscherei_, _Wareneingang_, _Lager_ und _Aussonderung_ (für weitere Zielorte s. [Zielorte](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Zielorte)).

_Wareneingang_ und _Lager_ spielen für die Buchung eine gesonderte Rolle. Wenn Kleidung eingekauft wird, sind diese beiden Zielorte für die Buchung neuer Kleidung zuständig. Dabei werden keine negativen Bestände auf den _Wareneingang_ gebucht. Dieser gilt nur als Vermerk, dass Kleidung eingekauft wurde (weitere Details zum Einkauf s. [Einkauf](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Einkauf)).

# Einen Träger anzeigen

+ **Resource**: `/wbs/traeger/{id}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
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
  "_embedded": {
    "zielorte": [ /* ... */ ],
    "kategorien": [ /* ... */ ],
    "benutzer": [] /* #1 */
  },
  "name": "Feuerwehr",
  "id": 1
}
```
Zu #1: Liste von [Benutzer](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Benutzer) 

**Wichtig**: Die Links in der Resource stehen nur zur Verfügung, wenn diese über die Berechtigung des angemeldeten Benutzers verwendet werden können. Sollte zum Beispiel der Link `delete` nicht vorhanden sein, kann der Benutzer diesen Träger nicht löschen.

# Einen Träger ändern

+ **Resource**: `/wbs/traeger/{id}`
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
```
**Wichtig**: Die Links in der Resource stehen nur zur Verfügung, wenn diese über die Berechtigung des angemeldeten Benutzers verwendet werden können. Sollte zum Beispiel der Link `delete` nicht vorhanden sein, kann der Benutzer diesen Träger nicht löschen.

# Einen Träger löschen

+ **Resource**: `/wbs/traeger/{id}`
+ **Method**: DELETE
+ **Response Status**: 200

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
  "name": "Feuerwehr",
  "id": 1
}
```
**Wichtig**: Die Links in der Resource stehen nur zur Verfügung, wenn diese über die Berechtigung des angemeldeten Benutzers verwendet werden können. Sollte zum Beispiel der Link `delete` nicht vorhanden sein, kann der Benutzer diesen Träger nicht löschen.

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
  "name": "Feuerwehr",
  "id": 1
}
```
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

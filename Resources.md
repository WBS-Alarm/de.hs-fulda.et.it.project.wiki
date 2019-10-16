Ressourcen werden im [HAL+JSON](https://en.wikipedia.org/wiki/Hypertext_Application_Language) Format von der REST-Schnittstelle übermittelt. Die einzelnen Ressourcen und dessen Aufbau sind in den untergeordneten Wiki-Seiten beschrieben. 

# HTTP-Status 2xx

Bei Anfangen oder Erstellen von Ressourcen werden die folgenden Status-Codes zurückgegeben:
- `200`: Die Ressource wurde erfolgreich geladen oder geändert.
- `201`: Die Ressource wurde erfolgreich erstellt. Die URL, unter der diese aufgerufen werden kann, befindet sich im Response-Header `Location`.

# HTTP-Status 4xx

Im Fehlerfall wird neben dem Status-Code noch eine Meldung ausgegeben, mit einem  Hinweis was schief gelaufen ist:

```javascript 
{
  "message": "<Fehlermeldung/Begründung>"
}
```
Folge Status-Codes enthalten eine entsprechende Meldung: 
- `400` (_BAD REQUEST_): Die übergebenen Parameter sind nicht kompatibel mit der Spezifikation der Resource.
- `404` (_NOT FOUND_): Die Resource wurde nicht gefunden, oder kann vom angemeldeten Benutzer nicht gesehen werden.
- `409` (_CONFLICT_): Die Resource steht in einem Konflikt mit einer anderen bereits existierenden Resource.
- `423` (_LOCKED_): Die Resource konnte nicht verwendet werden, da diese oder eine abhängige Resource gesperrt ist.

Ansonsten werden folgende Status-Code zurückgegeben:
- `401` (_UNAUTHORIZED_): Der Benutzer ist nicht authorisiert auf eine Resource zuzugreifen.
- `403` (_FORBIDDEN_): Der Benutzer ist angemeldet, darf aber auf die Resource nicht zugreifen.

# Links und Berechtigungen

Allgemein gilt: 
Link-Relationen zu Ressourcen werden nur ausgeliefert, wenn der angemeldete Benutzer diese auch ausführen darf. 

Zum Beispiel wird einem Träger-Manager, der die Resourcen zu einem Träger verwaltet ein Zielort in folgender Weise angezeigt:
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
  "id": 2
}
```

Einem angemeldeten Benutzer, der nur lesenden Zugriff hat wird die selbe Ressource in folgender Weise angezeigt:

```javascript
{
  "_links": {
    "self": [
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
          "self": [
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
  "id": 2
}
```
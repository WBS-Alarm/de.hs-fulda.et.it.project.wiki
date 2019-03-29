Ressourcen werden im [HAL+JSON](https://en.wikipedia.org/wiki/Hypertext_Application_Language) Format von der REST-Schnittstelle übermittelt. Die einzelnen Ressourcen und dessen Aufbau sind in den untergeordneten Wiki-Seiten beschrieben. 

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
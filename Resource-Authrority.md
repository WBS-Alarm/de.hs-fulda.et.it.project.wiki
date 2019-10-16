# Alle Authorities anzeigen

Hier werden alle Berechtigungen die einem Benutzer zugewiesen werden können wie folgt aufgelistet:

+ **Resource**: `/wbs/authorities`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/authorities",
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
              "href": "/wbs/authority/2/grant/{benutzerId}",
              "templated": true
            }
          ]
        },
        "code": "CONTROL",
        "bezeichnung": "Administration",
        "id": 2
      },
      {
        "_links": {
          "grant": [
            {
              "href": "/wbs/authority/3/grant/{benutzerId}",
              "templated": true
            }
          ]
        },
        "code": "MANAGE",
        "bezeichnung": "Kleiderverwaltung",
        "id": 3
      },
      {
        "_links": {
          "grant": [
            {
              "href": "/wbs/authority/4/grant/{benutzerId}",
              "templated": true
            }
          ]
        },
        "code": "WRITE",
        "bezeichnung": "Kleiderbuchung",
        "id": 4
      },
      {
        "_links": {
          "grant": [
            {
              "href": "/wbs/authority/5/grant/{benutzerId}",
              "templated": true
            }
          ]
        },
        "code": "READ",
        "bezeichnung": "Lesender Zugriff",
        "id": 5
      }
    ]
  }
}
```


# Größe anzeigen

+ **Resource**: `/wbs/groesse/{groesseId}`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "add": [
      {
        "href": "/wbs/kategorie/1/groessen",
        "templated": false
      }
    ],
    "update": [
      {
        "href": "/wbs/groesse/2",
        "templated": false
      }
    ],
    "self": [
      {
        "href": "/wbs/groesse/2",
        "templated": false
      }
    ],
    "delete": [
      {
        "href": "/wbs/groesse/2",
        "templated": false
      }
    ]
  },
  "_embedded": {
    "kategorie": [
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/kategorie",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/kategorie/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/kategorie/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/kategorie/1",
              "templated": false
            }
          ]
        },
        "name": "Polo-Hemd",
        "id": 1
      }
    ]
  },
  "name": "XXL",
  "id": 2,
  "bestandsgrenze" : 0
}
```

# Größen zu Kategorie anzeigen

+ **Resource**: `/wbs/kategorie/{kategorieId}/groessen`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/kategorie/1/groessen",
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
              "href": "/wbs/kategorie/1/groessen",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/groesse/1",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/groesse/1",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/groesse/1",
              "templated": false
            }
          ]
        },
        "name": "XXL",
        "id": 1,
        "bestandsgrenze" : 0
      },
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/kategorie/1/groessen",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/groesse/2",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/groesse/2",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/groesse/2",
              "templated": false
            }
          ]
        },
        "name": "XL",
        "id": 2,
        "bestandsgrenze" : 0
      },
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/kategorie/1/groessen",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/groesse/3",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/groesse/3",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/groesse/3",
              "templated": false
            }
          ]
        },
        "name": "L",
        "id": 3,
        "bestandsgrenze" : 0
      },
      {
        "_links": {
          "add": [
            {
              "href": "/wbs/kategorie/1/groessen",
              "templated": false
            }
          ],
          "update": [
            {
              "href": "/wbs/groesse/4",
              "templated": false
            }
          ],
          "self": [
            {
              "href": "/wbs/groesse/4",
              "templated": false
            }
          ],
          "delete": [
            {
              "href": "/wbs/groesse/4",
              "templated": false
            }
          ]
        },
        "name": "S",
        "id": 4,
        "bestandsgrenze" : 0
      }
    ]
  }
}
```

# Größen zu Kategorie erstellen

+ **Resource**: `/wbs/kategorie/{kategorieId}/groessen`
+ **Method**: POST
+ **Body**: `{"name" : "<groessename>", "bestandsgrenze" : <bestandsgrenze>}`
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, wenn die Daten für die neue Größe nicht vollständig angegeben wurden.
+ **Response Body**: _leer_
+ **Resonse-Header**: `Location : /wbs/groesse/{groesseId}`

# Größen bearbeiten

+ **Resource**: `/wbs/groesse/{groesseId}`
+ **Method**: PUT
+ **Body**: `{"name": "<groessename>", "bestandsgrenze" : <bestandsgrenze>}`
+ **Response Status**: 200
  - Der Status `400` wird zurückgegeben, wenn die Daten für die neue Größe nicht vollständig angegeben wurden.
+ **Response Body**: _s. Größe erstellen_

# Größen deaktivieren

+ **Resource**: `/wbs/groesse/{groesseId}`
+ **Method**: DELETE
+ **Response Status**: 200

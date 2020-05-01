# Report - Aktuelle Bestände über Kategorien eines Trägers anzeigen

+ **Resource**: `/wbs/report/{traegerId}/kategorie`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/report/1/kategorie",
        "templated": false
      }
    ]
  },
  "_embedded": {
    "elements": [
      {
        "traeger": "Feuerwehr",
        "anzahl": 10,
        "kategorie": "Polo-Hemd"
      }
    ]
  }
}```

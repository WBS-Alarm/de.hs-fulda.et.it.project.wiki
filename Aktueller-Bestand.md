# Report - Aktuelle Bestände anzeigen.

+ **Resource**: `/wbs/report/{traegerId}/bestand`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/report/1/bestand",
        "templated": false
      }
    ]
  },
  "_embedded": {
    "elements": [
      {
        "groesse": "XXL",
        "traeger": "Feuerwehr",
        "anzahl": "10",
        "kategorie": "Polo-Hemd",
        "zielort": "Wareneingang"
      }, 
      { ... }, 
      { ... }, 
      { ... }
    ]
  }
}```

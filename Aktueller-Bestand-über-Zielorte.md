# Report - Aktuelle Bestände über Zielorte anzeigen

+ **Resource**: `/wbs/report/{traegerId}/zielort`
+ **Method**: GET
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/report/1/zielort",
        "templated": false
      }
    ]
  },
  "_embedded": {
    "elements": [
      {
        "traeger": "Feuerwehr",
        "anzahl": 10,
        "kategorie": "Polo-Hemd",
        "zielort": "Wareneingang"
      }
    ]
  }
}```


# Hilfsresource für den Einkauf von Kleidung

+ **Resource**: `/wbs/traeger/{traegerId}/einkauf`
+ **Method**: POST
+ **Body**: 
```javascript
[
  {
    "anzahl": <anzahl>,
    "groesse": <groesseId>
  },
  {
    "anzahl": <anzahl>,
    "groesse": <groesseId>
  }, { ... }
]
```
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, 
    - wenn die Daten für die neue Transaktion nicht vollständig angegeben wurden.
    - wenn ein Zielort nicht als "Erfassung abgeschlossen" gilt
    - wenn keine Position angegeben wurde
    - wenn eine Größe in mehr als einer Position auftaucht.
  - Der Status `500` wird zurückgegeben, wenn der Träger keinen Wareneingang oder kein Lager besitzt. In diesen Fall muss durch den Systemadministrator eingeschritten werden.
+ **Response Body**: _leer_
+ **Resonse-Header**: `Location : /wbs/transaktion/{transaktionId}`


Die URLs werden im folgenden relativ zum Context-Pfad gesetzt.

# Login

+ **Resource**: `/wbs/public/users/login`
+ **Method**: POST
+ **Accept**: `application/json`
+ **Body**: `{"username": "<username>", "password" : "<password>"}`
+ **Response Status**: 200
+ **Response Body**: Token

Um sich bei der Anwendung anzumelden müssen Benutzername und Passwort übermittelt werden. Das Token, dass dabei erzeugt wird muss bei Requests im Header `Authorization` mit dem Schlüsselwort `Bearer ` mitgeliefert werden. 

## Logout

Das Token sollte nach erfolgreicher Anmeldung des Benutzers in ein Cookie gespeichert werden. Dieses muss für den Logout einfach gelöscht werden. Weitere Anfragen ohne das Token werden nicht akzeptiert und die angeforderten Requests senden `401` zurück.

# Eigenen User aufrufen

+ **Resource**: `/wbs/users/current`
+ **Method**: GET
+ **Content-Type**: `application/hal+json`
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/wbs/benutzer/1",
        "templated": false
      }
    ]
  },
  "_embedded": {
    "traeger": [
      {
        "_links": {
          /* Links für Aktionen auf den Träger, s. Träger-Resource*/
        },
        "name": <Name, String>,
        "id": <ID, number>
      }
    ]
  },
  "einkaeufer": <true|false>,
  "mail": <E-Mail, String>,
  "gravatar": <Gravatar-ID, Stirng>,
  "id": <ID, number>,
  "authorities": [
    {
      "authority": "TRAEGER_MANAGER"
    },
    {
      "authority": "ADMIN"
    },
    {
      "authority": "READ_ALL"
    }
  ],
  "username": <Benutzername, String>
}
```
Über die `authorities` kann geprüft werden, welche Elemente im Frontend erlaubt sind und welche nicht. Folgende Authorities sind vergügbar:
- `ADMIN`: Darf neue Träger anlegen.
- `TRAEGER_MANAGER`: Darf seinen Träger verwalten (Resourcen zum Träger anlegen, ändern, löschen).
- `ACCOUNTANT`: Darf Buchungen durchführen.
- `READ_ALL`: Darf Daten lesen, aber nicht ändern.

# User erstellen

Damit ein User erstellt werden kann müssen initial der Name und das Passwort angegeben werden. Zudem muss der User auch einem Träger zugewiesen werden, unter dem er ggf. Kleidung verwalten, umbuchen oder aussondern kann. Weitere Einstellungen, wie die E-Mail Adresse, Berechtigungen oder sonstige Parameter, werden in einer separaten Ressource [Benutzer](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Benutzer) verwaltet. 

Ein User kann nicht an einen anderen Träger verwiesen werden.

+ **Resource**: `/wbs/users/register/{traegerId}`
+ **Method**: POST
+ **Accept**: `application/json`
+ **Body**: `{"username": "<username>", "password" : "<password>"}`
+ **Resonse-Header**: `Location : /wbs/benutzer/{benutzerId}`
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, wenn nicht alle erforderlichen Informationen an den Service gesendet 
wurden.
  - Der Status `403` wird zurückgegeben, wenn der angemeldete User keine neuen User registrieren darf.
  - Der Status `404` wird zurückgegeben, wenn der Träger über die ID nicht ermittelt werden konnte.
  - Der Status `409` wird zurückgegeben, wenn der Benutzername bereits vergeben wurde und ein neuer gewählt werden muss.

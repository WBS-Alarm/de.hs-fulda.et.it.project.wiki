Die URLs werden im folgenden relativ zum Context-Pfad gesetzt.

# Login

+ **Resource**: `/public/users/login`
+ **Method**: POST
+ **Accept**: `application/json`
+ **Body**: `{"username": "<username>", "password" : "<password>"}`
+ **Response Status**: 200
+ **Response Body**: Token

Um sich bei der Anwendung anzumelden müssen Benutzername und Passwort übermittelt werden. Das Token, dass dabei erzeugt wird muss bei Requests im Header `Authorization` mit dem Schlüsselwort `Bearer ` mitgeliefert werden. 

## Logout

+ **Resource**: `/users/logout`
+ **Method**: GET
+ **Response Status**: 200

Das Token wird ungültig gemacht und kann nicht mehr verwendet werden für die aktuelle Sitzung.

# Eigenen Benutzer aufrufen

+ **Resource**: `/users/current`
+ **Method**: GET
+ **Content-Type**: `application/hal+json`
+ **Response Status**: 200
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/users/<username>",
        "templated": false
      }
    ]
  },
  "username": "<username>"
}
```

# Einen Benutzer aufrufen

+ **Resource**: `/users/{username}`
+ **Method**: GET
+ **Content-Type**: `application/hal+json`
+ **Response Status**: 200
  - Der Status `404` wird zurückgegeben, wenn der angemeldete Benutzer den gesuchten Benutzer nicht sehen kann oder er nicht vorhanden ist.
+ **Response Body**: 
```javascript
{
  "_links": {
    "self": [
      {
        "href": "/users/<username>",
        "templated": false
      }
    ]
  },
  "username": "<username>"
}
```

# Benutzer erstellen

+ **Resource**: `/users/register`
+ **Method**: POST
+ **Accept**: `application/json`
+ **Body**: `{"username": "<username>", "password" : "<password>"}`
+ **Response Status**: 201
  - Der Status `400` wird zurückgegeben, wenn nicht alle erforderlichen Informationen an den Service gesendet 
wurden.
  - Der Status `403` wird zurückgegeben, wenn der angemeldete Benutzer keine Benutzer registrieren darf.
  - Der Status `409` wird zurückgegeben, wenn der Benutzername bereits vergeben wurde und ein neuer gewählt werden muss.

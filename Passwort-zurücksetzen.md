Die URLs werden im folgenden relativ zum Context-Pfad gesetzt.

# Passwort vergessen

+ **Resource**: `/wbs/public/forgot/{username}`
+ **Method**: POST
+ **Accept**: `application/json`
+ **Body**: _leer_
+ **Response Status**: 200
  - Der Status `503` wird zurückgegeben, wenn die E-Mail nicht an den Anwender rausgeschickt werden konnte. Die Verbindung zum SMTP Server muss hier überprüft werden.

Der Status-Code `200` wird auch zurückgegeben wenn ein Benutzername nicht gefunden wird. So wird das Raten von Benutzernamen vermieden.

# Passwort zurücksetzen

+ **Resource**: `/wbs/public/reset-password`
+ **Method**: POST
+ **Accept**: `application/json`
+ **Body**: `{"token" : "<token>", "password" : "<password>"}`
+ **Response Status**: 200
  - Der Status `503` wird zurückgegeben, wenn die E-Mail nicht an den Anwender rausgeschickt werden konnte. Die Verbindung zum SMTP Server muss hier überprüft werden.

Der Anwender bekommt zur Bestätigung des neuen Passworts eine E-Mail mit dem er darauf hingewiesen wird, dass sein Passwort geändert worden ist. Das Password wird natürlich nicht mit veröffentlicht. Es soll dem Anwender dazu dienen, von ihm nicht ausgeführte Aktionen in seine Aufmerksamkeit zu rücken.
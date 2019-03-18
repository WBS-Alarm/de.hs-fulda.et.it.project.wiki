Über die folgende Resource können Berechtigungen für WBS vergeben werden. Die Beschreibung der Resource über verfügbaren Authories befindet sich auf der entsprechenden [Wiki-Seite](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Authrority).

# Authority an einem User vergeben

+ **Resource**: `/wbs/authority/{authorityId}/grant/{benutzerId}`
+ **Method**: POST
+ **Response Status**: 201
  - Der Status `403` wird zurückgegeben, wenn der angemeldete User keine Authorities an User vergeben darf.
  - Der Status `404` wird zurückgegeben, wenn die Authority oder der Benutzer über die ID nicht ermittelt werden konnte.
  - Der Status `409` wird zurückgegeben, wenn der Benutzer bereits die Authority besitzt.

# Authority einem User entziehen

+ **Resource**: `/wbs/authority/{authorityId}/grant/{benutzerId}`
+ **Method**: DELETE
+ **Response Status**: 200
  - Der Status `404` wird zurückgegeben, wenn die vergebene Authority nicht existiert.

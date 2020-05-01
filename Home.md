Folgende Konfiguration wird aktuell verwendet:
- Setup und Download.Links
  - MySql
    - [Ubuntu Installation](https://www.digitalocean.com/community/tutorials/so-installieren-sie-mysql-auf-ubuntu-18-04-de)
    - [Mac Installation](https://praxistipps.chip.de/mysql-datenbank-unter-mac-os-x-installieren_31414)
  - [Tomcat (9.0.26)](https://tomcat.apache.org/download-90.cgi)
  - Node
    - [NodeJS (12.9.1)](https://nodejs.org/en/download/)
    - npm (6.10.2)
  - [Maven (3.6)](https://maven.apache.org/download.cgi?Preferred=ftp://mirror.reverse.net/pub/apache/)
  - Git (2.17.1)
    - [für Windows](https://git-scm.com/download/win)
    - [für macOS](https://git-scm.com/download/mac)
    - [für Ubuntu](https://git-scm.com/download/linux)
  - [NGINX (1.15.9)](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/NGINX-Konfiguration)
- Zuständigkeiten
  - Tim: Kundenkontakt / Frontend
  - Achim: Softwarearchitektur / Backend / DB 

Folgendes Setup ist für die aktuelle Setup nicht mehr notwendig. Diese werden zur Dokumentation hier weiter aufgelistet:

  - PostgreSQL (10.7)
    - [für Windows](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
    - [für macOS](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
    - [für Ubuntu](https://www.postgresql.org/download/linux/ubuntu/)

# Bauen mit Maven

Um dieses Projekt zu bauen werden Node und NPM in den o.g. Versionen benötigt. Nach Umstellung auf die Commandozeile werden nur noch die `node_modules` installiert, anstelle dem Herunterladen von Nodejs. Desweiteren wird lokal eine MySQL Datenbank benötigt, damit die Integrationstests ausgeführt werden können. Die Datenbank heißt lokal `wbsalarm` und es existiert ein Datenbankbenuter `root` mit dem Passwort `PLEASECHANGEME!`.

    mvn clean package

# Ressourcen

- [Allgemeine Hinweise zu Resourcen](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resources)
- [User](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-User) (Anmeldung, Registrierung, Abmeldung)
- [Authority](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Authrority) (Zu vergebene Rechte)
- [Grant Authority](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Grant-Authority) (Zuordnung der Rechte zu einzelnen Benutzern)
- [Träger](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Träger) (Verwaltung und Löschung einzelner Träger und Erfassung neuer Träger)
- [Benutzer](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Benutzer) (Benutzer erstellen und registrieren, _es fehlt das Zurücksetzen von Passwörtern, nächste Phase_)
- [Zielorte](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Zielorte) (Zielorte auflisten, erstellen, ändern, entfernen und für Bestandserfassung sperren)
- [Kategorie](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Kategorie) (Kategorien auflisten, erstellen, ändern, entfernen)
- [Größe](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Größe) (Größen zu Kategorien auflisten, erstellen, ändern, entfernen)
- [Bestände](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Bestände) (Bestände für Zielorte auflisten und erfassen, ändern und entfernen)
- [Transaktionen](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Transaktionen) (Transaktionen auflisten, buchen)
  - [Einkauf von Waren](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Resource-Einkauf) (Hilfsressource für die Aufnahme von Waren ins Lager)
- [Passwort zurücksetzen](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Passwort-zurücksetzen) ("Passwort vergessen" Ressource und "Neues Passwort setzen" Ressource)

# Reports
- [Aktueller Bestand](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Aktueller-Bestand)
- [Aktueller Bestand über Kategorien](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Aktueller-Bestand-über-Kategorien) Listet summierte Bestände eines Trägers auf. Dabei werden Größen außen vor gelassen.
- [Aktueller Bestand über Zielorte](https://github.com/argh87/de.hs-fulda.et.it.project/wiki/Aktueller-Bestand-über-Zielorte) Listet summierte Bestände eines Trägers gegliedert in die Ortsteile auf. Dabei werden Größen außen vor gelassen.
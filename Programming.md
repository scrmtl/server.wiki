# Repository
Es wird **[git](https://git-scm.com/)** verwendet. Die Dokumentation von git findet man [hier](https://git-scm.com/doc).

Als Git GUI Clients ist [Fork](https://git-fork.com/) zu empfehlen. Diese unterstützt auch bei git Flow.

**Grundbefehle**
* add: lokale Änderungen zum Index hinzufügen
* commit: indizierte lokale Änderungen übernehmen und mit Commit Beschreibung versehen.
* push: Übernahme der lokale Änderungen in den entfernten Branch (remote bzw. origin)
* pull: Übernahme der entfernten Änderungen (aus remote bzw. origin) in den lokalen Branch 

Weitere Gundbefehle findet man im [Cheat sheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)

**Commit**

Bei Commit ist darauf zu achten, dass die Commit Nachricht bzw. Beschreibung aussagekräftig ist und bei Erledigungen von Issues diese mit anzugeben. (Syntax #[NummerDesIssues])

## Workflow
Es wird nach dem **git flow** Schema im Repository gearbeitet (Ab V0.2).
Git Flow unterstützt bei der Zusammenarbeit und Organisation des Repos.
Als Hilfsmittel kann man dieses [Tutorial](https://zellwk.com/blog/git-flow/) oder [dieses](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) anschauen bzw. besuchen.

# Regeln
## Clean Code
Es soll nach den Graden des [Clean Codes](https://clean-code-developer.de/die-grade/) gearbeitet werden.

Es sollte auf jeden Fall die Prinzipien und Praktiken von dem [roten](https://clean-code-developer.de/die-grade/roter-grad/) und [orangen](https://clean-code-developer.de/die-grade/orangener-grad/) Grad eingehalten werden

## Branch
Bei der Benennung wird auf die gitFlow Syntax geachtet und die Namen der Feature Banches werden im **CamelCasing** geschrieben

Die **Versionsnummer Vergabe** wird anhand der [Meilenstein-Bezeichnung](https://github.com/scrmtl/server/milestones) vergeben.

In git wird in zwei unterschiedliche Brancharten unterschieden:
* **local branch**: Diese Branch sind im lokalen Workspace und spiegeln in den meisten Fällen den remote Branch wieder bzw. referenziert auf einem Remote Branch. D.h. ich _commite _ meine Änderungen erst in meinen lokalen Branch und dann mittels _push_ werden diese in den Remote Branch übertragen.
* **remote branch**: Dieser Branch ist der zentrale bzw. entfernte Branch über den die Zusammenarbeit stattfinden kann. Der _remote_ Branch wird oft auch als _origin_ bezeichnet.

### remote Branches
* _master_: Lauffähige und getestete Applikation. Wird ausschließlich für das Release am Ende eines Sprints verwendet. Enthält alle Features eines Sprints
* _next_: Branch für während dem Sprint, beinhaltet nur Lauffähigen und getesteten Code. (in Dokus auch _develop_ genannt)
* _feature/[NameDesFeatures]_: Branch für die Implementierung des genannten Features
* _release/[Versionsnummer]_: Branch für die Veröffentlichung kurz vor Sprintende

![Branch Aufbau (Quelle: atlassian)](https://wac-cdn.atlassian.com/dam/jcr:61ccc620-5249-4338-be66-94d563f2843c/05%20(2).svg?cdnVersion=888)
## master Branch

## next Branch
# Architektur
## Back-End
django mit restful-framework

## Front-End

### vue.js

* Axios: API Konsumieren
* Webpack:
* Vuex:

[Beispiel-Frameworks für das vue.js Framework](https://madewithvuejs.com/blog/the-best-vue-js-frameworks)
* Vuetify: UI Frameworks im Material (Vue.js Framwork erster Stunde, umfangreiche Doku teilweise auf Deutsch, MIT Lizenz) als Web App für Browser, iOS und Android
* Nuxt.js: Allgemeines Framework
* Element Ui: Framework für Desktop Apps
* Framework7: Framework für native aussehende iOS & Android WebApps
* Vue Native: Framework für native iOS und Android Apps

# Docker Container
Es gibt zwei Container. Einen für das Backend (_scrmtl-backend_) und einen für das Frontend (_scrmtl-frontend_). Beide Container stehen als Docker Container bei [GitHub Packages](https://github.com/orgs/scrmtl/packages) zur Verfügung. Dadurch ist es möglich den Backend Container unabhängig von der aktuellen Frontend Version für die Frontend Entwicklung zu nutzen, um die REST-API zu konsumieren.

## Wie nutzt man den Container für die Frontend Entwicklung?

### Einrichtung unter Windows/Mac:

1. Token erweiteren, wenn:
- bereits ein Token für den jeweiligen PC vorhanden
- scope 'read:packages' nicht aktiviert
- docker auf dem selben PC laufen soll
sonst weiter bei 2.

2. Token erweitern unter https://github.com/settings/tokens und den Scope _read:packages_ aktivieren

3. `docker login docker.pkg.github.com --username USERNAME` ausführen in Kommandozeile/Terminal.
`USERNAME ` ist der GitHub Benutzername 

4. Passwort eingeben
   (Soll der Container heruntergeladen werden einfach statt dem Account Passwort den Token angeben.)

5. `docker pull docker.pkg.github.com/scrmtl/server/scrmtl-server:latest` ausführen in Kommandozeile/Terminal

6. docker run --name backendserver -p 8000:8000 scrmtl-server:latest

7. _weitere schritte folgen._

### Einrichtung unter Linux:
1. Token erweiteren, wenn:
- bereits ein Token für den jeweiligen PC vorhanden
- scope 'read:packages' nicht aktiviert
- docker auf dem selben PC laufen soll
sonst weiter bei 2.

2. Token erweitern unter https://github.com/settings/tokens und den Scope _read:packages_ aktivieren
3. `$ cat ~/TOKEN.txt | docker login docker.pkg.github.com -u USERNAME --password-stdin` ausführen im Terminal.
`USERNAME ` ist der GitHub Benutzername und `~/TOKEN.txt` Pfad zu dem personal access token für GitHub.
4. `docker pull docker.pkg.github.com/scrmtl/server/scrmtl-server:latest` ausführen in Kommandozeile/Terminal

6. docker run --name backendserver -p 8000:8000 scrmtl-server:latest

7. _weitere schritte folgen._
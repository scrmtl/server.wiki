# Colors


# Logo

# Wording

## Project 
* Man kann mehrere Projects anlegen
* Besteht aus:
  * Product Backlog Board (PB)
  * Sprint Backlog Board (SB)
  * Archiv Board (AB)
  * Ein Projekt Team
## Project Team und Team Member
* Benutzerverwaltung innerhalb eines Projects
* Benutzer (Team Member) werden innerhalb von Project Teams für ein Project gruppiert.
* Es kann auch  Unter Project Teams geben (geplant)
* Die Rechte der Benutzer (Team Member) werden über User Roles definiert, gruppiert und vergeben
* Es gibt 3 Standard User Roles für Team Member: 
  * Developer
  * Scrum Master
  * Product Owner

## Sprint
Für die bessere Plannung können einzelne Sprints definiert werden.
Diese haben immer folgende Eigenschaften:
* Startdatum
* Enddatum
* Dauer
* Sprint Story
* Status
  * _In Planning_: Der Sprint befindet sich in Plannung (Default State)
  * _Released_: Der Sprint wurde im Sprint Planning freigegeben
    * PO gibt Sprint frei
  * _In Progress_: Der Sprint läuft im Moment
    * autom. Gesetzt bei erreichen von Startdatum -> Übertrag der Cards in SB Next Lane
  * _Done_: Sprint wurde fertig bearbeitet und ist zu Ende
    * autom. Gesetzt bei erreichen des Enddatums
  * _Accepted_: Sprint wurde in Sprint Review abgenommen
    * PO hat Sprint mit Team gereviewt-> PO setzt den Status -> Bereit für Archivierung

[[https://github.com/scrmtl/server/wiki/images/SprintSeq.png|alt=SprintStatusSequenz]]

## Boards
Es gibt akt. 3 Arten von Boards
* Product Backlog Board (PB)
* Sprint Backlog Board (SB)
* Archiv Board (AB)

### Lanes
* Lanes beherbergen Cards
* Lanes gibt es in den Boards

**Verfügbare Lanes in den Boards:**
* Product Backlog Board (PB) (Vertikale Lanes)
  * Bugs
  * Ideas
  * Produkt Backlog
  * Growning (for Refinement)
  * Ready (for next Sprints)

* Sprint Backlog Board (SB) (Vertikale Lanes)
  * Next (Sprint Backlog)
  * Doing
  * On Hold/Blocked
  * Ready (for Review)
  * Done

* Archiv Board (AB) (Vertikale Lanes)
  * Sprint 0
  * Sprint 1
  * Sprint n

## Cards
* Sind die Grundform der Objekte die in einer Lane sein können.

Eine Card hat immer folgende Eigenschaften:
* Titel
* Beschreibung (Mehrzeiliger Test)
* Labels
* Bearbeiter
* Status
  * _New_: Card wurde neu angelegt (Default State)
  * _Planned_: Card wurde in einem Sprint verplant
  * _Not Started_: Card noch nicht bearbeitet
    * autom. Gesetzt bei Aufenthalt in Next Lane in SB
  * _In Progress_: Card wird bearbeitet
    * autom. Gesetzt bei Aufenthalt in Doing Lane in SB
  * _Done_: (Card wurde fertig bearbeitet)
    * autom. Gesetzt bei Aufenthalt in Done Lane in SB    
  * _Accepted_: Card wurde in Sprint Review abgenommen
    * PO setzt den Statu sim Sprint Review -> Bereit für Archivierung

[[https://github.com/scrmtl/server/wiki/images/CardSeq.png|alt=CardStatusSequenz]]

### Epic (geplant)
* sehr große User Stories, die noch klarer spezifiziert werden müssen bzw. in einzelne Features untergliedert sind


### Feature (geplant)
* Features können in einem Epic zusammengefasst (Zukunft)
* Können innerhalb eines Sprint bewältigt werden
* Können vorhanden sein in einer Lane sein
* Kann eine Verknüpfung zu einem Epic haben

### Task 
* Tasks können in einem Features zusammengefasst (geplant)
* Tasks sind Anleitungen zur Umsetzung von Features in einem Sprint
* Können vorhanden sein in einer Lane des SBs und in einem Feature 
* Kann eine Verknüpfung zu einem Feature

### Steps
* Steps werden in einer Steplist innerhalb eines Task oder Feature zusammengefasst
* Steps sind ToDos innerhalb eines Tasks oder Feature
* Es kann mehrere Steplist in einem Task oder Feature geben

## Flows
Flows sind nützliche Helfer die den Alltag im Scrum Umfeld erleichtern.
Sie automatisieren Aktionen und Arbeitsabläufe


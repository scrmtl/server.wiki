# Repository
Es wird **[git](https://git-scm.com/)** verwendet.

Als Git GUI Clients ist [Fork](https://git-fork.com/) zu empfehlen. Diese unterstützt auch bei git Flow.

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

### remote Branches
* _master_: Lauffähige und getestete Applikation. Wird ausschließlich für das Release am Ende eines Sprints verwendet. Enthält alle Features eines Sprints
* _develop_: Branch für während dem Sprint, beinhaltet nur Lauffähigen und getesteten Code.
* _feature/[NameDesFeatures]_: Branch für die Implementierung des genannten Features
* _release/[Versionsnummer]_: Branch für die Veröffentlichung kurz vor Sprintende
# master Branch

# develop Branch
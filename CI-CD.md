## Repository



Branches:
* master: Lauffähige Applikation. Wird ausschließlich für das Release am Ende eines Sprints verwendet. Enthält alle Features eines Sprints
* next: Branch für während dem Sprint, beinhaltet nur Lauffähigen Code.

##  Deployment (master branch)

Unser CD setzt auf die Github action und nutzt Azure als ausführende Plattform.

### Aufbau
1. Check out @ GitHub (Worked)
1. Build @ GitHub (Worked)
1. Unit Test @ GitHub (Worked)
1. Trigger Pipeline @ Azure (Worked)
1. Build container from Docker file @ Azure (Worked)
1. Push new container in Azure container registry @ Azure (Worked)
1. Create Instance of new container @ Azure (Worked)
1. Create Instance of database "mongoDB" via docker-compose or kubernetes @ Azure (planned)
1. Connnect both container via docker-compose or kubernetes @ Azure (planned)
1. publish on url (Worked)

##  Deployment (next branch)

**_im Aufbau_**

## Azure

Das CD Projekt ist unter https://dev.azure.com/ScrumToolDevs/scrmtl 

ScrmtlAcr: Scrum Tool azure container registry

### Quellen bzw. Informationstank
* https://github.com/marketplace/actions/azure-webapp-container
* https://github.com/Azure/actions-workflow-samples/blob/master/assets/create-secrets-for-GitHub-workflows.md

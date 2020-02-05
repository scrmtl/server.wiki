# Hallo dies ist unser Wiki!

##  Deployment

Unser CD setzt auf die Github action und nutzt Azure als ausführende Plattform.

Hilfreiche Tipps für die genutzten actions:
https://github.com/marketplace/actions/azure-webapp-container
https://github.com/Azure/actions-workflow-samples/blob/master/assets/create-secrets-for-GitHub-workflows.md

### Aufbau
1. Check out (Work)
1. Build (Work)
1. Unit Test (Work)
1. Login on Azure (Work)
1. Build container from Docker file (Work)
1. Push new container in Azure container registry (implemented, but not Work)
1. Create Instance of new container (implemented, but not Work)
1. Create Instance of database "mongoDB" (planned)
1. Connnect both container (planned)
1. publish on url (planned)


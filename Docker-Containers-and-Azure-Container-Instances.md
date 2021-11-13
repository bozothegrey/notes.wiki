# Step by step, how to deploy docker container to Azure. 
Not making use of virtual machines, I use Azure Container Instances.

The advantage is that I build the container/server  on the local machine, test it and then deploy it.
(The project is to have a wireguard server deployed on the fly - also thinking of flash forum).


Cloud: Azure using Owner user (I thought about Digital Ocean)
Local machine: Ubuntu (not root)

I make use of both 
- docker
- az (Azure CLI)

First struggle was to make sure that I could use docker without su privileges
Best quick-start on docker which helps to sort out the privileges issues ?
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04l

## Create Resources.
This should be reasonably straight forward
## Create a (container) registry
 A container registry is a box, part of your resources; you will push your containers into it.
The Container Registry belongs to the Resources
My user is Owner of the registry.


Basic concepts:
You need to tag your container with your registry name and with a version number using the command 
`docker tag`
You push your containers with a command like:
`docker push <my container registry>.azurecr.io/<namespace>/<container name>`
When you looks into the Repositories of your container registry, you will see all the containers you pushed.
`az acr repository list --name <my container registry> --output table`

More details on how to add build a container and add it to the registry: (steps 1 & 2)
https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli?tabs=azure-cli

For steps 3. (deployment) you need more work which is not clearly explained in the tutorial

## Pre-Deployment boring stuff
### Networking stuff
Create a Virtual Network in the Resource group and DNS (I thin that these objects are generally created by default when you use Virtual Machines - here we need to create them ex ante as we are not using VM)
Create a Private DNS Zone (not public!)
https://docs.microsoft.com/en-us/azure/container-registry/container-registry-private-link
https://docs.microsoft.com/en-us/azure/dns/private-dns-getstarted-portal
### Permissions (again!)
create an application object and a service principal
https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal
which means that you do the registration of an App in the Azure Active Directory and you give the app a certain role.
You are basically giving rights to an App to create and manage all aspects of app registrations

you will need the Application ID and a toke or a password (I picked password) to use for deployment.
Still unclear why this job cannot be performed by the admin but needs to be delegated to the service principal. 

## Deployment !
Now you can to deploy the container, from the registry to the ACI
https://docs.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-deploy-app



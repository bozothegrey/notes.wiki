# Step by step, how to deploy docker container to Azure. 
Not making use of virtual machines, I use Azure Container Instances.

The advantage is that I build the container/server  on the local machine, test it and then deploy it.
(The project is to have a wireguard server deployed on the fly - also thinking of flash Discourse or Thredded forum).


Cloud: 
* Azure using Owner user (I thought about Digital Ocean)
* Local machine: Ubuntu (not root)

I make use of both command lines commands 
* docker
* az (Azure CLI)

First struggle was to make sure that I could use docker without su privileges.
The best quick-start guide on docker that I found is this
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04l
and it helped me to sort out the docker privilages issues too (I had to restart ubuntu).

You should be able to login through `az login` from your local machine, with your non-root user

This guide by Docker on Docker/Azure integration doesnt seem to be update but I leave it here for future ref
https://docs.docker.com/cloud/aci-integration/

## Create Resources.
This should be reasonably straight forward

## Create a (container) registry

An Azure container registry (acr) is a box, part of your resources; you will push your containers into it.
The Container Registry belongs to the Resources.
My user is Owner of the registry.
You need to login and refer to your registry using its Server name.
This is how you get the Server name:
`az acr show --name <registry name> --query loginServer`

You will get something like `<your registry>.azurecr.io`
You will need to login to your Container server through:
* `az acr login --name <container registry>`; and
* `docker login <container registry>.azurecr.io`

## Add containers to your registry
Basic concepts:
You need to tag your container with your registry name and with a version number/tag using the command 
`docker tag <image> <acr Server>/<image>`
You push your containers with a command like:
`docker push <my container registry>.azurecr.io/<namespace>/<container name>`
When you looks into the Repositories of your container registry, you will see all the containers you pushed.
`az acr repository list --name <my container registry> --output table`

More details on how to add build a container and add it to the registry: (steps 1 & 2)
https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli?tabs=azure-cli

For steps 3. (deployment) you need more work which is not clearly explained in the tutorial

## Pre-Deployment boring stuff
I think that the boring stuff are tasks usually performed in automation by the cloud services.
Here I don't want to use VM, so I have to suck it and do it.

### Networking stuff
Create a Virtual Network in the Resource group and DNS (I thin that these objects are generally created by default when you use Virtual Machines - here we need to create them ex ante as we are not using VM)
Create a Private DNS Zone (not public!)
https://docs.microsoft.com/en-us/azure/container-registry/container-registry-private-link
https://docs.microsoft.com/en-us/azure/dns/private-dns-getstarted-portal
This will give you your server name (each application will be on <prefix>.<server name>
You will specify the prefix on deployment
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

the command is:
`az container create --resource-group <resource group> --name <app name> --image <acrLoginServer>/<app name>:<tag> --cpu 1 --memory 1 --registry-login-server <acrLoginServer> --registry-username <service-principal-ID> --registry-password <service-principal-password> --dns-name-label <just a prefix for the addresss> --ports 80`


You can add environment variables with
`--environment-variables 'NumWords'='5' 'MinLength'='8'`

## Adding a volume to the Containers
https://docs.microsoft.com/en-us/azure/container-instances/container-instances-volume-azure-files
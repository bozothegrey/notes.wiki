Step by step, how to deploy docker container to Azure. 
Not making use of virtual machines, I use Azure Container Instances.

The advantage is that I build the container/server  on the local machine, test it and then deploy it.
(The project is to have a wireguard server deployed on the fly - also thinking of flash forum).


Cloud: Azure (I thought about Digital Ocean)
Local machine: Ubuntu

I make use of both 
- docker
- az (Azure CLI)

First struggle was to make sure that I could use docker without su privileges
Best quick-start on docker which helps to sort out the privileges issues ?
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04l

1. Create Resources.
This should be reasonably straight forward
2. Create a (container) registry, belongs to the Resources 
A container registry is a box, part of your resources; you will push your containers into it.
My user is Owner of the registry.



2.
Basic concepts:
You need to tag your container with your registry name and with a version number using the command 
>> docker tag
You push your containers with a command like:
>> docker push <my container registry>.azurecr.io/<namespace>/<container name>
When you looks into the Repositories of your container registry, you will see all the containers you pushed.
>> az acr repository list --name <my container registry> --output table

More details on how to add build a container and add it to the registry: (steps 1 & 2)
https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli?tabs=azure-cli

For steps 3. (deployments)you need more work which is not clearly explained in the tutorial

3. Pre-Deployment boring stuff
- Networking stuff
Create a Virtual Network and Server name
- Permissions again: create an application object and a service principal
 https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal

3. Now you can to deploy the container, from the registry to the ACI
https://docs.microsoft.com/en-us/azure/container-instances/container-instances-tutorial-deploy-app

but missess some steps:

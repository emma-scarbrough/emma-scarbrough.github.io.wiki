Required: Azure CLI.

## Azure Container Registry Pipeline
The project, including Dockerfile and docker-compose.yml, are committed to the GitHub repository. The Release branch should push the images/container to the Azure Container Registry. All our direct interactions with the Azure Container Registry are related to retrieving images and containers.

## Useful Commands
Require Azure CLI for this.

```powershell
az login
az acr login
```

```powershell
az acr repository list --name mycontainerregistry
az acr repository show
az acr repository update
az acr repository show-tags
az acr repository delete
```

## Build the local docker image
```powershell
docker build -t myapplication:dev .
```

## New external URI tag
```powershell
docker tag myapplication:dev mytestimageregistry.azurecr.io/myapplication:dev
```

## Login to Azure CLI
```powershell
az login
```

## Authenticate to image registry
```powershell
az acr login -n myContainerRegistry
```

## Push image to image registry
```powershell
docker push mytestimageregistry.azurecr.io/myapplication:dev
```
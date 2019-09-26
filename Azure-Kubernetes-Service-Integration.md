## Create AKS cluster

```sh
# create resource group
az group create --name <resource group> --location <region>

# create AKS cluster
az aks create --resource-group <resource group> --name <cluster name> --node-count 1 --enable-addons monitoring --generate-ssh-keys
```
## Connect to AKS 

```
az aks get-credentials --resource-group <resource group> --name <cluster name>
```

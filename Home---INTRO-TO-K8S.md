Welcome to the Option1-Kubernetes wiki!


# Kubernetes
OPEN SOURCE CONTAINER ORCHESTRATION TOOL DEVELOPED BY GOOGLE
MANAGEMENT CONTAINERIZED APPLICATIONS IN DIFFERENT DEPLOYMENT ENVIRONMENTS - PHYSICAL | VIRTUAL | CLOUD

FEATURES:
-------------------------------
HA OR NO DOWNTIME
SCALABILITY OR HIGH PERFORMANCE
DR - BACKUP AND RESTORE
-------------------------------

# K8S Architecture

NODE AND POD - smallest unit of K8S, abstraction over container, usually 1 APP per POD,
               each POD gets its own IP address, new IP address on re-creation

3 NODE PROCESSES:

1. KUBELET
2. KUBE PROXY - forwards the requests
3. CONTAINER RUNTIME

4 PROCESSES ON MASTER NODE:

1. API SERVER - cluster gateway, is load balanced, enables interaction with cluster
2. SCHEDULER - where to put the POD
3. CONTROLLER MANAGER - detects cluster state changes
4. ETCD - key value store - the cluster brain

SERVICE AND INGRESS - permanent IP address, lifecycle of POD and SERVICE not connected, communication

CONFIGMAP AND SECRET - external configuration of application like URL of database, credentials not in ConfigMap,
                       used to store secret data like credentials, base64 encoded

VOLUMES - data storage, storage on local machine, or remote, outside of the K8S cluster

DEPLOYMENT AND STATEFULSET - blueprint for my-app pods, you create deployments, abstraction of PODs, for STATELESS APPS 
                             for databases or STATEFUL APPS 

# Main K8S Components 
* POD
* SERVICE
* INGRESS
* DEPLOYMENT
* SECRETS
* CONFIGMAP
* VOLUMES
* STATEFULSET

# MINIKUBE and KUBECTL - LOCAL SETUP

# K8S CLI - KUBECTL- configuring the MINIKUBE cluster
      MINIKUBE CLI - start up/deleting the cluster      

# K8S YAML CONFIGURATION FILES

# ADVANCED CONCEPTS - NAMESPACES, INGRESS, HELM - PACKAGE MANAGER,
# VOLUMES - PERSISTING DATA in K8S, K8S STATEFULSET - DEPLOYING STATEFUL APPS

# K8S SERVICES - TYPES: CLUSTERIP, NODEPORT, HEADLESS, LOADBALANCER

# Welcome to the Option1-Kubernetes wiki!

## MINIKUBE AND KUBECTL - LOCAL CLUSTER SETUP FOR TESTING PURPOSES

TEST ON LOCAL MACHINE!  MASTER AND NODE(WORKER) PROCESSES RUN ON ONE MACHINE

DOCKER is PRE-INSTALLED!


# INSTALLATION OF MINIKUBE + KUBECTL

LINKS: [MINIKUBE INSTALLATION](https://minikube.sigs.k8s.io/docs/start/)
       [KUBECTL INSTALLATION](https://kubernetes.io/docs/tasks/tools/)

MINIKUBE needs virtualization - HyperVisor like KVM, Vbox

# CREATE AND START THE CLUSTER
`minikube start --vm-driver=docker

`kubectl get nodes` - get status of nodes

`minikube status`


VERSION OF K8S in MINIKUBE: `kubectl version`    CLIENT + SERVER VERSION

lukasz@lukasz-MS-7B18:~$ *kubectl get nodes*
``NAME       STATUS   ROLES                  AGE    VERSION``
``minikube   Ready    control-plane,master   6d1h   v1.23.3``

lukasz@lukasz-MS-7B18:~$ **kubectl get pod**
No resources found in default namespace.

lukasz@lukasz-MS-7B18:~$ **kubectl get services**
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   3m15s

-------------------------------------------------------------------------------------------

**DEPLOYMENT**
`kubectl create deployment NAME --image=image [--dry-run] [options]`







`
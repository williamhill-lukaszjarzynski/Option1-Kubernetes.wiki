# CRUD COMMANDS
CREATE DEPLOYMENT   `kubectl create deployment [name]`
EDIT DEPLOYMENT     `kubectl edit deployment [name]`
DELETE DEPLOYMENT   `kubectl delete deployment [name]`

#STATUS OF DIFFERENT K8S COMPONENTS
`kubectl get nodes|pod|services|replicaset|deployment`

#DEBUGGING PODS
`kubectl logs [pod name]`
`kubeclt exec -it [pod name] -- bin/bash`
`kubectl describe pod [pod name]`


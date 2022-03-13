# NGINX

`kubectl create deployment nginx-deploy --image=nginx`    1 POD or 1 RS

kubectl get deployment
kubectl get pod
kubectl get replicaset

REPLICASET is managing the replicas of POD.

DEPLOYMENT manages RS.

kubectl edit deployment [name]
`kubeclt edit deployment nginx-deploy`     Auto-generated configuration file with default values    - value of image

kubectl get deployment
kubectl get pod
kubeclt get replicaset

--------------------------------------------------------------------------------------------------------
# kubectl apply -f [file name]

# NGINX DEPLOYMENT
# kubectl apply -f nginx-deployment.yaml












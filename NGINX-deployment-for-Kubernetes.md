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

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ pwd
/home/lukasz/DEVOPS2022-Infoshare/TASK1

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ ls -la
total 76
drwxrwxr-x 3 lukasz lukasz  4096 mar 13 23:48 .
drwxrwxr-x 4 lukasz lukasz  4096 mar 11 12:30 ..
-rw-r--r-- 1 lukasz lukasz 12288 mar 11 12:31 .deployment.yaml.swp
drwxrwxr-x 8 lukasz lukasz  4096 mar 13 23:33 .git
-rw-rw-r-- 1 lukasz lukasz 46551 mar 13 23:12 nginx-deployment.pdf
-rw-rw-r-- 1 lukasz lukasz   363 mar 13 23:48 nginx-deployment.yaml

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ `kubectl apply -f nginx-deployment.yaml` 
deployment.apps/nginx-deployment created
------------------------------------------------------------------------------------------------

`kubectl get pod`

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ kubectl get pod
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-74d589986c-lshsv   1/1     Running   0          2m

`kubectl get deployment`

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ kubectl get deployment
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   1/1     1            1           2m47s

vim nginx-deployment.yaml - changing REPLICAS=2

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ kubectl apply -f nginx-deployment.yaml 
deployment.apps/nginx-deployment configured

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ kubectl get deployment
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   2/2     2            2           7m

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ kubectl get pod
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-74d589986c-lshsv   1/1     Running   0          7m34s
nginx-deployment-74d589986c-xnb6d   1/1     Running   0          109s


















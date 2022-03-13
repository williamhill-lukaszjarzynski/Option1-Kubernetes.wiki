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

# NGINX deployment from ETCD:

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ `kubectl get deployment nginx-deployment -o yaml > nginx-deployment-result.yml`

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ cat nginx-deployment-result.yml 
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"labels":{"app":"nginx"},"name":"nginx-deployment","namespace":"default"},"spec":{"replicas":2,"selector":{"matchLabels":{"app":"nginx"}},"template":{"metadata":{"labels":{"app":"nginx"}},"spec":{"containers":[{"image":"nginx","name":"nginx","ports":[{"containerPort":80}]}]}}}}
  creationTimestamp: "2022-03-13T22:52:21Z"
  generation: 2
  labels:
    app: nginx
  name: nginx-deployment
  namespace: default
  resourceVersion: "7183"
  uid: 094bd5d5-3725-4529-b713-708bd8377eb6
spec:
  progressDeadlineSeconds: 600
  replicas: 2
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: nginx
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        imagePullPolicy: Always
        name: nginx
        ports:
        - containerPort: 80
          protocol: TCP
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
status:
  availableReplicas: 2
  conditions:
  - lastTransitionTime: "2022-03-13T22:52:21Z"
    lastUpdateTime: "2022-03-13T22:52:40Z"
    message: ReplicaSet "nginx-deployment-74d589986c" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  - lastTransitionTime: "2022-03-13T22:58:10Z"
    lastUpdateTime: "2022-03-13T22:58:10Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  observedGeneration: 2
  readyReplicas: 2
  replicas: 2
  updatedReplicas: 2

-----------------------------------------------------------------------------------------------------























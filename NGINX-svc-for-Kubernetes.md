# lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ kubectl apply -f nginx-service.yaml 
service/nginx-service created

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ kubectl get pod                  // 2 REPLICAS
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-74d589986c-lshsv   1/1     Running   0          45m
nginx-deployment-74d589986c-xnb6d   1/1     Running   0          39m

----------------------------------------------------------------------------------------------------

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ `kubectl get service`
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
kubernetes      ClusterIP   10.96.0.1       <none>        443/TCP   3h20m
nginx-service   ClusterIP   10.99.225.105   <none>        80/TCP    116s     // listening on port 80


lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ `kubectl describe service nginx-service`
Name:              nginx-service
Namespace:         default
Labels:            <none>
Annotations:       <none>
**Selector:          app=nginx**
Type:              ClusterIP
IP Family Policy:  SingleStack
IP Families:       IPv4
IP:                10.99.225.105
IPs:               10.99.225.105
Port:              <unset>  80/TCP
**TargetPort:        8080/TCP**
Endpoints:         **172.17.0.3:8080,172.17.0.4:8080**
Session Affinity:  None
Events:            <none>

lukasz@lukasz-MS-7B18:~/DEVOPS2022-Infoshare/TASK1$ `kubectl get pod -o wide`
NAME                                READY   STATUS    RESTARTS   AGE   IP           NODE       NOMINATED NODE   READINESS GATES
nginx-deployment-74d589986c-lshsv   1/1     Running   0          51m   **172.17.0.3**   minikube   <none>           <none>
nginx-deployment-74d589986c-xnb6d   1/1     Running   0          45m   **172.17.0.4**   minikube   <none>           <none>







# Tasks
* Expose the hr-web-app created in the previous task as a service named hr-web-app-service, accessible on port 30082 on the nodes of the cluster.

The web application listens on port 8080.

## Step 1: Use imperative command to create service file
```
kubectl expose pod hr-web-app --name hr-web-app-service --type=NodePort --port=80 --dry-run=client -o yaml > hr-web-app-service.yaml
```

## Step 2: Add nodePort in the file
```
apiVersion: v1
kind: Service
metadata:
  creationTimestamp: null
  labels:
    run: hr-web-app
  name: hr-web-app-service
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
    nodePort: 30082 ## Add nodeport
  selector:
    run: hr-web-app
  type: NodePort
status:
  loadBalancer: {}
```

## Step 3: Apply the file to create the service
```
kubectl apply -f hr-web-app-service.yaml
```

## Step 4: Verify correct nodePort
```
kubectl describe service hr-web-app-service
Name:                     hr-web-app-service
Namespace:                default
Labels:                   run=hr-web-app-service
Annotations:              <none>
Selector:                 run=hr-web-app
Type:                     NodePort
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.96.119.109
IPs:                      10.96.119.109
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
NodePort:                 <unset>  30082/TCP
Endpoints:                10.244.2.99:80
Session Affinity:         None
External Traffic Policy:  Cluster
Internal Traffic Policy:  Cluster
Events:                   <none>
```
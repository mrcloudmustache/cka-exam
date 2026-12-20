# Resource Requirements

## Resource Quota
Defines constraints on a namespace level

## Limit Range
Defines constraints or defaults on a single object of a specific type

Can force defaults on pods that do contain any compute resource requirements

## Resource Quota YAML file
```
apiVersion: v1
kind: ResourceQuota
metadata:
  name: awesome-quota
  namespace: team-awesome
spec:
  hard:
    pods: 2
    requests.cpu: "1"
    requests.memory: 1024Mi
    limits.cpu: "4"
    limits.memory: 4096Mi
```

## Troubleshoot reason why deployment are not created
Review the deployments replicaset logs
```
kubectl describe rs nginx-deploy-6d49476cd5 

Conditions:
  Type             Status  Reason
  ----             ------  ------
  ReplicaFailure   True    FailedCreate
Events:
  Type     Reason        Age                   From                   Message
  ----     ------        ----                  ----                   -------
  Warning  FailedCreate  7m26s                 replicaset-controller  Error creating: pods "nginx-deploy-6d49476cd5-cmn4g" is forbidden: exceeded quota: awesome-quota, requested: pods=1,requests.cpu=250m,requests.memory=100Mi, used: pods=2,requests.cpu=1,requests.memory=1Gi, limited: pods=2,requests.cpu=1,requests.memory=1Gi
  Warning  FailedCreate  7m26s   
```

## Resource quota lab

Resource quota
```
Name:            app
Namespace:       team-awesome
Resource         Used  Hard
--------         ----  ----
pods             0     2
requests.cpu     0     2
requests.memory  0     500Mi
```

Pod resources
```
spec:
  containers:
  - image: nginx:1.25.3
    name: nginx-pod-1
    resources:
      requests:
        cpu: "0.5"
        memory: "1Gi"
      limits:
        cpu: "1"
        memory: "1Gi"
```

Error message
```
Error from server (Forbidden): error when creating "nginx-pod-1.yaml": pods "nginx-pod-1" is forbidden: exceeded quota: app, requested: requests.memory=1Gi, used: requests.memory=0, limited: requests.memory=500Mi
```

Updated pod resources memory requests to 250Mi. The pods is scheduled successfully and below are the used resources.
```
Name:            app
Namespace:       team-awesome
Resource         Used   Hard
--------         ----   ----
pods             1      2
requests.cpu     500m   2
requests.memory  250Mi  500Mi
```


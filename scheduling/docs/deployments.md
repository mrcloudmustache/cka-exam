# Deployments

## Create a deployment
```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: nginx-deploy
  name: nginx-deploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-deploy # must match template.metadata.labels
  strategy: {}
  template:
    metadata:
      labels:
        app: nginx-deploy # must match spec.selector.matchLabels
    spec:
      containers:
      - image: nginx
        name: nginx
        resources: {}
status: {}
```

## Set image using rolling update
```
kubectl set image deployments nginx-deploy nginx=nginx:1.25.2
```

## View deployment roll out status
```
 kubectl rollout status deployment nginx-deploy 
```

## View deployment rollout revisions
```
kubectl rollout history deployment nginx-deploy 

deployment.apps/nginx-deploy 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

## View specific deployment rollout revision
```
kubectl rollout history deployment nginx-deploy --revision=2

deployment.apps/nginx-deploy with revision #2
Pod Template:
  Labels:       app=nginx-deploy
        pod-template-hash=5f9fbb7959
  Containers:
   nginx:
    Image:      nginx:1.25.2
    Port:       <none>
    Host Port:  <none>
    Environment:        <none>
    Mounts:     <none>
  Volumes:      <none>
  Node-Selectors:       <none>
  Tolerations:  <none>
```

## Annotate change cause 
```
kubectl annotate deployments.apps nginx-deploy kubernetes.io/change-cause="Updated image 1.25.2"
```

## Rollback to specific revision
```
kubectl rollout undo deployment/nginx-deploy --to-revision=1
```

## Manually scale deployment
```
kubectl scale deployment nginx-deploy --replicas=4
```
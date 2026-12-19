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
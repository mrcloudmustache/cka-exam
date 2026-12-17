# Config Maps

## ConfigMaps as Environment Variables

### Create configmap from-literal
```
kubectl create configmap db-config --from-literal=DB_USER=admin --from-literal=DB_URL=db.hostname.example
```

### Create config map from env file
```
kubectl create configmap db-config-file --from-env-file=../labs/db-envs
```

### Injecting ConfigMap key value pairs into the container
```
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: pod-env
  name: pod-env
spec:
  containers:
  - image: nginx
    name: pod-env
    envFrom:
      - configMapRef:
          name: db-config
```

## ConfigMaps as volumes

ConfigMap volumes are mounted as read-only


### Create configmap from file
```
kubectl create cm db-data --from-file=../labs/db.json
```

Review the YAML file
```
apiVersion: v1
data:
  db.json: |-
    {
        "server": "10.10.10.1",
        "username": "mickey"
    }
kind: ConfigMap
metadata:
  creationTimestamp: "2026-12-17T16:41:39Z"
  name: db-data
  namespace: default
  resourceVersion: "8105"
  uid: 894edb6f-c385-4bf7-ae84-c7aa942775c0
```

### Inject configmap as volume in the pod
```
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: pod-file
  name: pod-file
spec:
  containers:
  - image: nginx
    name: pod-env
    resources: {}
    volumeMounts:
    - name: db-config-volume
      mountPath: /etc/config
  volumes:
  - name: db-config-volume
    configMap:
      name: db-data
```

### Verify configmap data is mounted correctly
```
kubectl exec pod-file -- cat /etc/config/db.json

{
    "server": "10.10.10.1",
    "username": "mickey"
}
```



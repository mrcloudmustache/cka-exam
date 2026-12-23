# Pod Scheduling

## Node Selectors

Defines a requirement for scheduling a pod on a specific node

Steps include labeling a node and then reference the node label in pod specification via the ```spec.nodeSelector``` attribute.

### Label a node
```
kubectl label nodes kind-worker disk=ssd 
```

### Display node labels
```
kubectl get nodes --show-labels
```


## Node Affinity

Node affinity allows you to match nodes using label selector expressions, enabling more complex criteria such as logical operators (In, NotIn, Exists, etc.) and prioritized preferences.

### Required During Scheduling
```
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disk
            operator: NotIn
            values:
            - ssd
```

Preffered During Scheduling
```
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disk
            operator: In
            values:
            - ssd
```

## Taints and Tolerations

### Get taints 
```
kubectl get node kind-control-plane -o jsonpath='{.spec.taints}'
```

### Taint node
```
kubectl taint node kind-worker color=red:NoSchedule 
```

### Add Pod Toleration
```
spec:
  tolerations:
    - key: "color"
      operator: "Equal"
      value: "red"
      effect: "NoSchedule"
  containers:
  ...
```
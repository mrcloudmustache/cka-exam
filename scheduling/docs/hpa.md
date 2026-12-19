# HorizontalPodAutoscaler

Scales the number of managed pods

* Requires metrics server installed
* Requires container resource requests to be defined

## Create HPA for deployment
```
kubectl autoscale deployment nginx-deploy --cpu-percent=80 --min=1 --max=8 
```

## HPA YAML file
```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-deploy
spec:
  maxReplicas: 8
  metrics:
  - resource:
      name: cpu
      target:
        averageUtilization: 80
        type: Utilization
    type: Resource
  - resource:
      name: memory
      target:
        averageValue: 500Mi
        type: AverageValue
    type: Resource
  minReplicas: 1
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deploy
```

## Pod tempalte with resource requests
```
...
spec:
  containers:
  - image: nginx
    name: nginx
    resources:
      requests:
        cpu: 250m
        memory: 100Mi
      limits:
        cpu: 500m
        memory: 500Mi
...
```


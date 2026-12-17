# Pods

## Follow pod logs
```
kubectl logs hr-web-app -f
```

## Retrieve logs from previous pod
```
kubectl logs hr-web-app -p
```

## Create a temporary pod 
```
kubectl run busybox --image=busybox --rm -it --restart=Never -- env
```

## Retrieve pod IP address with grep
```
kubectl get pod hr-web-app -o yaml | grep podIP:

podIP: 10.244.2.99
```

## Retrieve pod IP address with wide output
```
kubectl get pod hr-web-app -o wide

NAME         READY   STATUS    RESTARTS   AGE     IP            NODE          NOMINATED NODE   READINESS GATES
hr-web-app   1/1     Running   0          6d15h   10.244.2.99   kind-worker   <none>           <none>
```

## Retrieve pod subnet - Cluster wide
```
kubectl get cm kubeadm-config -n kube-system -o yaml | grep podSubnet:

podSubnet: 10.244.0.0/16,fd00:10:244::/56
```

## Retrieve pod subnet - Per node
```
kubectl get nodes kind-worker -o yaml | grep podCIDR:
```

## Add environment variables to container 
```
spec:
  containers:
  - env:
    - name: DB_HOST
      value: 10.10.10.10
    - name: DB_USER
      value: admin
    image: nginx
    imagePullPolicy: Always
    name: hr-web-app
```

## Pod commands and arguments
Pod definition ```commands``` overrides the images ```ENTRYPOINT``` instructions.

Args replaces the ```CMD``` instructions in the image.

### Create pod definition file with command args
```
kubectl run pod-commands --image=busybox -o yaml --dry-run=client \
  > pod-commands.yaml -- /bin/sh -c "while true; do date; sleep 10; done"
```

## Using crictl to inspect static pods
Remote into the control plane or worker node

### View all local containers
```
crictl ps -a
```

### View local container logs
```
crictl logs <container id>
```

### Inspect local container 
Used to troubleshoot containers with missing logs

```
crictl inspect <container id>
```

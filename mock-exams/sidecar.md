# Tasks
* Configure a pod in namespace ```mc-namespace``` with name of ```test-pd```
* Configure ```mc-pod-1``` with environment variables with image ```nginx:alpine```
* Configure ```mc-pod-2``` to write the date to a file every 1 second in the volume shared by all containers in the pod.
* Configure ```mc-pod-3``` to read from the date log file and print the results.
* Configure a shared volume that does not persists after the pod is terminated.

## Step 1: Generate mc-pod-2 args using kubectl
```
kubectl -n mc-namespace run sidecar --image=busybox --dry-run=client -o yaml > sidecar1.yaml -- sh -c "while true; do date >> var/log/shared/date.log; sleep 1; done"
```

## Step 2: Edit sidecar.yaml with addtional containers and volumeMounts
```
vim sidecar.yml
```

##  Step 3: Add mc-pod-1 with environment variable
```
spec:
  containers:
    - name: mc-pod-1
      image: nginx:alpine
      env:
      - name: NODE_NAME
        value: controlplane
```

##  Step 4: Update sidecar container to mc-pod-2
```
spec:
  containers:
  - args:
    - sh
    - -c
    - while true; do date >> var/log/shared/date.log; sleep 1; done
    name: mc-pod-2
    image: busybox:1
    volumeMounts:
      - name: shared-volume
        mountPath: /var/log/shared
```

##  Step 5: Add mc-pod-2 container to print data.log
```
spec:
  containers:
  - name: mc-pod-2
    image: busybox:1
    command: ["cat", "var/log/shared/date.log"]
    volumeMounts:
      - name: shared-volume
        mountPath: /var/log/shared
```

##  Step 6: Add emptyDir shared-volume
```
spec:
  volumes:
    - name: shared-volume
      emptyDir: {}
```


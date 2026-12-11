# Tasks
* Create a Persistent Volume with the given specification: -
* Volume name: pv-analytics
* Storage: 100Mi
* Access mode: ReadWriteMany
* Host path: /pv/data-analytics

# Create the PV
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-analytics
spec:
  capacity:
    storage: 100Mi
  accessModes:
    - ReadWriteMany
  hostPath:
    path: "/pv/data-analytics"
```
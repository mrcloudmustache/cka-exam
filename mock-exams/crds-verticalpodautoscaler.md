# Tasks
* On controlplane node, identify all CRDs related to VerticalPodAutoscaler and save their names into the file /root/vpa-crds.txt.

## Save CRD names to file
```
kubectl get crds -o name --no-headers -o custom-columns=NAME:.metadata.name | grep vertical > /root/vpa-crds.txt
```
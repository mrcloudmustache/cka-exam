# Tasks
* Use imperative commands to reate a service named messaging-service to expose the messaging pod within the cluster on port 6379. The messaging pod is running in the default namespace.

## Use expose command to match labels
```
kubectl expose pod messaging --port=6379
```
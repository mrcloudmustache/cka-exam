# namespaces

## Set custom namespace context
```
kubectl config set-context --current --namespace=blue-ns
```

## View current context namespace
```
kubectl config view --minify | grep namespace:
```

## Set namespace back to default
```
kubectl config set-context --current namespace=default
```

## Assign labels to namespace
Used by network policies for filtering network traffic by namespace

```
kubectl label namespaces blue-ns env=prod
```

## View assigned labels
```
kubectl get namespaces blue-ns --show-labels

NAME      STATUS   AGE   LABELS
blue-ns   Active   14m   env=prod,kubernetes.io/metadata.name=blue-ns
```
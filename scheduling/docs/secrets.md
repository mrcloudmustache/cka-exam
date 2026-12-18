# Secrets

## Create generic secret
```
kubectl create secret generic mysecret --from-literal=password=notencrypted
```

## Create generic secret from file
```
kubectl create secret generic db-secret-file --from-file=db.json
```

## Create secret yaml
```
apiVersion: v1
kind: Secret
metadata:
  name: db-creds
type: Opaque
data:
  pwd: czNjcmUh
```


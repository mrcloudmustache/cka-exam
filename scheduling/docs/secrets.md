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

## Use stringData to clear text values

When using ```data``` you must provide a base64 encoded value
```
apiVersion: v1
kind: Secret
metadata:
  name: secret-ssh-auth
type: kubernetes.io/ssh-auth
stringData:
  # the data is abbreviated in this example
  ssh-privatekey: |
    RSA#1234
```


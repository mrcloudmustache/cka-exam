
# Q1
vim /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt-cache madison kubeadm

sudo apt-mark unhold kubeadm && \
sudo apt-get update && sudo apt-get install -y kubeadm='1.37.0-1.1' && \
sudo apt-mark hold kubeadm

# upgrade control plane
sudo kubeadm upgrade apply v1.37.0

sudo apt-mark unhold kubelet kubectl && \
sudo apt-get update && sudo apt-get install -y kubelet='1.37.0-1.1' kubectl='1.37.0-1.1' && \
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet

# upgrade worker nodes
kubectl drain node01 --ignore-daemonsets

sudo kubeadm upgrade node

sudo apt-mark unhold kubelet kubectl && \
sudo apt-get update && sudo apt-get install -y kubelet='1.37.0-1.1' kubectl='1.37.0-1.1' && \
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet

kubectl uncordon node01

# Q2
kubectl get deployments -n admin2406 --sort-by='{.metadata.name}' -o custom-columns='DEPLOYMENT:{.metadata.name},CONTAINER_IMAGE:{.spec.template.spec.containers[*].image},READY_REPLICAS:{.status.readyReplicas},NAMESPACE:{.metadata.namespace}' > /opt/admin2406_data

# Q3 
update admin port to 6443

# Q4
kubectl create deployment nginx-deploy --image=nginx.1.16 --dry-run=client -o yaml > deploy.yaml
kubectl create -f deploy.yaml 
kubectl set image deployment/nginx-deploy nginx-1-16-zrcvh=nginx:1.17
kubectl annotate deployment/nginx-deploy kubernetes.io/change-cause="Updated nginx image to 1.17" 

# Q6
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 snapshot save /opt/etcd-backup.db

ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/etcd-backup.db

# Q7
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: secret-1401
  name: secret-1401
  namespace: admin1401
spec:
  volumes:
    - name: secret-volume
      secret:
        secretName: dotfile-secret
  containers:
  - image: busybox
    name: secret-admin
    resources: {}
    command: ["sleep", "4800"]
    volumeMounts:
      - name: secret-volume
        readOnly: true
        mountPath: "/etc/secret-volume"
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
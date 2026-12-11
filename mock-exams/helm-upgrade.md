# Tasks

* One co-worker deployed a podinfo helm chart kk-mock1 in the kk-ns namespace on the cluster. A new update is pushed to the helm chart, and the team wants you to update the helm repository to fetch the new changes.

* After updating the helm chart, upgrade the helm chart version to 6.11.2.

## List the releases in the kk-ns namespace

```
helm list -n kk-ns

NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART           APP VERSION
kk-mock1        kk-ns           3               2026-12-11 16:51:31.28440098 +0000 UTC  deployed        podinfo-6.11.2  6.11.2 
```

## List repos

```
helm repo list

NAME            URL                                   
kk-mock1        https://stefanprodan.github.io/podinfo
```

## Update helm repository

```
helm repo update kk-mock1
```

## Searh the repo with chart versions

```
helm search repo kk-mock1 --versions

NAME                    CHART VERSION   APP VERSION     DESCRIPTION                      
kk-mock1/podinfo        7.0.0           7.0.0           Podinfo Helm chart for Kubernetes
kk-mock1/podinfo        6.17.0          6.17.0          Podinfo Helm chart for Kubernetes
kk-mock1/podinfo        6.16.0          6.16.0          Podinfo Helm chart for Kubernetes
kk-mock1/podinfo        6.15.0          6.15.0          Podinfo Helm chart for Kubernetes
kk-mock1/podinfo        6.14.1          6.14.1          Podinfo Helm chart for Kubernetes
kk-mock1/podinfo        6.14.0          6.14.0          Podinfo Helm chart for Kubernetes
kk-mock1/podinfo        6.13.0          6.13.0          Podinfo Helm chart for Kubernetes
kk-mock1/podinfo        6.12.0          6.12.0          Podinfo Helm chart for Kubernetes
```

## Upgade chart to specific version in kk-ns namespace

```
helm upgrade kk-mock1 kk-mock1/podinfo --version 6.11.2 -n kk-ns
```
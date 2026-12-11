# Tasks
* Install the cri-docker_0.3.16.3-0.debian.deb package located in /root.
* Ensure that the cri-docker service is running.
* Ensure the service enabled to start on boot.

## Install deb package 
```
sudo apt install ./cri-docker_0.3.16.3-0.debian.deb
```

## Enable the service at boot
```
systemctl enable cri-docker.service 
```

## Start the service
```
systemctl start cri-docker.service 
```
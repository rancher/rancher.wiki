## Description
These instructions are for using etcdctl to access cluster information, indexes, or data or debug K3s embedded etcd when running single Node Rancher in Docker.

# Setup
1. Run Rancher in Docker.
```
sudo docker run -d --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher
```
2. Drop into the docker container.
```
docker exec -it <Node IP> /bin/sh
```
3. Access embedded etcd on default port 2379. The `member list` command will display all the members for the running embedded etcd cluster. Find other commands using `etcd --help`.
```
etcdctl --endpoints=https://<host>:2379 member list
```
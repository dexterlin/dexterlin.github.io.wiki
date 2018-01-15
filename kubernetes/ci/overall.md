# Jobs

- compile  
- ut  
- e2e
- verify



# image

- base image
 ubuntu:16.04

- base addon
  - vi curl make gcc python git

- extra
 - go
 - etcd
 - cfssl cfssljson


 ```shell
apt-get update
apt-get install vi curl make gcc python git

mkdir -p /home/k8s
cd /home/k8s
mkdir env workspace

CONTAINER_ID=
docker cp /usr/local/bin/cfssl ${CONTAINER_ID}:/usr/bin/
docker cp /usr/local/bin/cfssl ${CONTAINER_ID}:/usr/bin/

docker cp /usr/local/go ${CONTAINER_ID}:/home/k8s/env/
docker cp /var/downloads/etcd-v3.2.6-linux-amd64 ${CONTAINER_ID}:/home/k8s/env/

docker cp /var/downloads/set_env.sh ${CONTAINER_ID}:/home/k8s/env/
 ```

 ```shell
 #set_env.sh
#!/bin/bash
export GOPATH=/home/k8s/workspace
export GOROOT=/home/k8s/env/go
export PATH=$PATH:${GOROOT}/bin
export PATH=$PATH:/home/k8s/env/etcd-v3.2.6-linux-amd64
 ```




# ut

```shell
docker run --rm=true --privileged=true \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v /etc/localtime:/etc/localtime:ro \
    -v /workspace/k8s.io/kubernetes:/go/src/k8s.io/kubernetes
    -v /workspace/k8s.io/:/workspace/k8s.io/
    -e REPO_DIR=/workspace/k8s.io/kubernetes \
    -tmpfs /tmp:exec,mode=1777 \
    gcr.io/k8s-testimages/kubekins-test:1.9-v20171018-6ddbad97 \
    bash -c cd kubernetes && ./hack/jenkins/test-dockerized.sh



```
 ('docker', 'run', '--rm=true', '--privileged=true', '-v', '/var/run/docker.sock:/var/run/docker.sock', '-v', '/etc/localtime:/etc/localtime:ro', '-v', '/workspace/k8s.io/kubernetes:/go/src/k8s.io/kubernetes', '-v', '/workspace/k8s.io/:/workspace/k8s.io/', '-v', '/workspace/_artifacts:/workspace/artifacts', '-e', 'KUBE_FORCE_VERIFY_CHECKS=n', '-e', 'KUBE_VERIFY_GIT_BRANCH=master', '-e', 'REPO_DIR=/workspace/k8s.io/kubernetes', '--tmpfs', '/tmp:exec,mode=1777', 'gcr.io/k8s-testimages/kubekins-test:1.9-v20171018-6ddbad97', 'bash', '-c', 'cd kubernetes && ./hack/jenkins/test-dockerized.sh')

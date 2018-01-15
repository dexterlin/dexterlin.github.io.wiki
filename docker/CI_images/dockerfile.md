```shell

#renamed as dockerfile
#Image for ci.
#Please modify it according to the kubernetes version.

FROM ubuntu:16.04

#install basic pkg:
#gcc g++ zip tree make vim dos2unix git python java
#and go. etcd,
#
#/home/paas/env: go, etcd
#/home/paas/workspace: for source code 
#
#basic pkg
RUN basicPkg='apt-transport-https ca-certificates apt-utils gcc g++ zip tree make vim curl dos2unix git wget python default-jdk' \
    && export http_proxy=http://10.229.53.140:8118 https_proxy=https://10.229.53.140:8118 \
    && apt-get update \
    && apt-get install -y $basicPkg

RUN echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" >> /etc/apt/sources.list.d/docker.list  \
    && apt-key adv --keyserver hkp://pgp.mit.edu:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D \
    && apt-get update \
    && apt-get install -y docker-engine=1.12.6-0~ubuntu-xenial \
    && mkdir -p /home/paas/env /home/paas/workspace \
    && wget -O go.tar.gz "https://mirrors.ustc.edu.cn/golang/go1.8.3.linux-amd64.tar.gz" \
    && mkdir -p /home/paas/env/go \
    && tar -xzf go.tar.gz -C /home/paas/env/go --strip-components=1 \
    && wget -O etcd.tar.gz "https://github.com/coreos/etcd/releases/download/v3.2.7/etcd-v3.2.7-linux-amd64.tar.gz" \
    && mkdir -p /home/paas/env/etcd \
    && tar -xzf etcd.tar.gz -C /home/paas/env/etcd --strip-components=1 \
    && wget -O cfssl "https://pkg.cfssl.org/R1.2/cfssl_linux-amd64" \
    && wget -O cfssljson "https://pkg.cfssl.org/R1.2/cfssljson_linux-amd64" \
    && chmod +x cfssl cfssljson \
    && mv cfssl cfssljson /usr/local/bin/ \

#for statistics
RUN wget -O cloc.tar.gz "https://github.com/AlDanial/cloc/releases/download/v1.72/cloc-1.72.tar.gz" \
    && mkdir -p /home/paas/env/cloc \
    && tar -xzf cloc.tar.gz -C /home/paas/env/cloc --strip-components=1 \
    && wget -O simian.tar.gz "http://www.harukizaemon.com/simian/simian-2.5.8.tar.gz" \
    && mkdir -p /home/paas/env/simian \
    && tar -xzf simian.tar.gz -C /home/paas/env/simian --strip-components=1 \
    && export GOPATH=/home/paas/workspace \
    && go get -u github.com/fzipp/gocyclo  github.com/golang/lint/golint github.com/tools/godep \
    && cd ${GOPATH}/github.com/fzipp/gocyclo \
    && go build \
    && cd ${GOPATH}/github.com/golang/lint/golint \
    && go build \
    && cd ${GOPATH}/github.com/tools/godep \
    && go build \
    && cp ${GOPATH}/github.com/fzipp/gocyclo/gocyclo ${GOPATH}/github.com/golang/lint/golint/golint ${GOPATH}/github.com/tools/godep/godep /usr/local/bin/ \
    && rm go.tar.gz etcd.tar.gz cloc.tar.gz simian.tar.gz \
    && unset http_proxy https_proxy

    ```
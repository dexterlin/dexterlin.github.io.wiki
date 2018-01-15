# Intro
使用GO语言开发，基于Linux内核的cgroup，namespace，AUFS类的Union FS等技术，对进程进行封装隔离，属于操作系统层面的虚拟化。

？
- Linux内核的cgroup,namespace
- AUFS类的Union FS
- 操作系统层面的虚拟化

基于 LXC --> libcontainer(0.7) --> runC,containerd(1.11)

Docker vs. VM
- docker  
Server --> HostOS --> Docker Engine (shared)  
--> Bins/Libs --> App

- VM  
Server --> HostOS --> Hypervisor (shared)  
--> Guest OS --> Bins/Libs --> App

传统虚拟技术虚拟出一套硬件后，在其上运行一个完整的操作系统，在该系统运行进程。
容器内的进程直接运行于宿主内核。

CI: Continuous Intergration
CD: Continuous Delivery/Deployment

优势

# Basic Concepts
## Image 镜像
- root 文件系统

- OS：内核，用户空间
Linux：内核启动后，挂载root文件系统提供用户空间支持

Docker镜像，一个特殊的文件系统，提供容器运行时所需的程序、库、资源、配置等，还包含为运行时准备的一些配置参数（匿名卷、环境变量、用户等）。不包含动态数据，构建后内容不再改变。

### 分层存储
利用Union FS的技术。  
镜像实际体现由多层文件系统组成。  
每一层构建完就不再发生改变，后一层的操作只发生在该层(删除前面层的文件只是标记为删除)。

## Container 容器
镜像 - 容器， 类 - 实例  
容器的实质是进程，运行于自己的独立的命名空间。因此，容器拥有自己的root文件系统、网络配置、进程空间、用户ID空间。

容器运行时，以镜像为基础层，在其上创建一个当前容器的存储层（容器存储层）。

按照docker最佳实践（？）的要求，容器不应该向其存储层写入任何数据，容器存储层要保持无状态化。所有文件写入操作，应该使用数据卷（Volume），或者绑定宿主目录，在这些位置的读写会跳过容器存储层，直接对宿主（或网络存储）发生读写，其性能和稳定性更高。  
？这个存储在镜像里配置的？起多个容器时，相同文件？会不会有冲突？

## Docker Registry
集中存储、分发镜像的服务。
Repository:Tag

Docker Registry镜像

# 安装docker
docker在1.13版本以后，版本格式 YY.MM,每季度发行Stable版本，每月发行Edge版本。

https://yeasy.gitbooks.io/docker_practice/content/install/ubuntu.html

### Ubuntu Xenial 16.04

```shell

# installed docker
apt-cache policy docker-engine
#or
docker version
docker info

# uninstall
sudo apt-get remove docker-engine
rm -rf /var/lib/docker

# add docker source
vi /etc/apt/sources.list.d/docker.list
deb https://apt.dockerproject.org/repo ubuntu-xenial main
# for Ubuntu 14.04
echo "deb https://apt.dockerproject.org/repo ubuntu-trusty main" >> /etc/apt/sources.list


```

`apt-get update`

```
W: GPG error: https://apt.dockerproject.org/repo ubuntu-xenial InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY F76221572C52609D
W: The repository 'https://apt.dockerproject.org/repo ubuntu-xenial InRelease' is not signed.
```

```shell
# add gpg key
apt-key adv --keyserver hkp://pgp.mit.edu:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D

# search docker versions and install specified version
apt-cache policy docker-engine
apt-get install -y docker-engine=1.12.6-0~ubuntu-trusty
```
#

```shell
# i:interactive
# t:terminal
# rm:remove it after exit
docker run -it --rm ubuntu:16.04 bash

#list images
docker image ls
docker images

#docker镜像是多层存储结构，可以继承、复用，不同镜像可能使用相同的接触镜像，有很多共同层
docker system df

#dangling image 虚悬镜像: <none>:<none>
docker image ls -f dangling=true
docker iamge prune

#显示包括中间层（无标签）在内的所有镜像
docker image ls -a

docker image ls ubuntu

#--filter, -f
#在mongo：3.2之后建立的镜像，before,label
docker image ls -f since=mongo:3.2

#list the id
docker image ls -q

#使用Go的模板语法
docker image ls --format "{{.ID}}: {{.Repository}}"
docker image ls --format "table {{.ID}}\t{{.Repository}}\t{{.Tag}}"

#
docker image rm [option] <image 1> [<image 2>]

docker image ls --digests
docker image rm {{.Repository}}@{{.DIGEST}}

docker rmi

# Untagged，Deleted

docker image rm $(docker image ls -q redis)

```

定制镜像应该使用Dockerfile而非docker commit

docker commit [options] <Container ID/name> [<Repository>[:<Tag>]]
docker commit \  
  --author= "" \  
  --message="" \  
  webserver \  
  nginx:v2 \  
  sha256:07


运行容器时的文件修改被记录于容器存储层（不使用卷的情况），保存为镜像即在原有镜像的基础之上叠加容器存储层。

## Dockerfile
文本文件，包含了一条条指令（instruction），每一条指令构建一层。  

- FROM
指定基础镜像  
scratch 表示空白的镜像  

- RUN
执行命令行命令
  - shell格式
    RUN <COMMAND>
  - exec格式
    RUN ["executable file","arg1","arg2"]

行首注释，命令最后清理工作

```shell
FROM debian:jessie

#编译、安装redis
RUN buildDeps='gcc libc6-dev make' \
    && apt-get update \
    && apt-get install -y $buildDeps \
    && wget -O redis.tar.gz "http://download.redis.io/releases/redis-3.2.5.tar.gz" \
    && mkdir -p /usr/src/redis \
    && tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1 \
    && make -C /usr/src/redis \
    && make -C /usr/src/redis install \
    && rm -rf /var/lib/apt/lists/* \
    && rm redis.tar.gz \
    && rm -r /usr/src/redis \
    && apt-get purge -y --auto-remove $buildDeps
```

### 构建镜像  
在Dockerfile文件所在目录执行  docker build -t nginx:v3 .

docker build [options] <context dir/URL/->

- 镜像构建上下文(Context)

#log
journalctl -u docker.service > /tmp/docker.log
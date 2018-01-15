# Kubelet

在每一个节点(node)都有一个kubelet进程。
监听apiserver，定时从APIServer获取节点pod、container期望状态，调用对应的容器接口达到这个状态。

source of truth{file, url, API server} --> kubelet --> container platform{docker, rkt}

mirror pod: create in APIserver for static pods (from file/url) 

pod里的容器共享网络、volume

- 容器健康检查  
ExecAction、TcpSocketAction、HTTPGetAction
  - 在容器中执行命令
  - HTTP访问预定义的endpoint  
健康检查不通过，kubelet删除容器，根据容器的重启策略进行处理。

- cAdvisor
Analyzes resource usage and performance characteristics of running containers.
 (管理界面：http://<host_ip>:4194)

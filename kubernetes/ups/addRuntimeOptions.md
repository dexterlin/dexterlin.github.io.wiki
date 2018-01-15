# Target  
pod/Container API 支持显式选择runC、runV的runtime  
kubelet传参给CRI


# problem sets
## runtime
### container runtime
- docker
- rkt

### OCI runtime
- runC


Ref:
http://www.linuxidc.com/Linux/2017-02/140561.htm


- runV


## CRI
Container Runtime Interface (a concept in kubernetes)
http://blog.kubernetes.io/2016/12/container-runtime-interface-cri-in-kubernetes.html

related concepts
- protobuf
- gRPC
- CRI shim
- Unix sockets


How does kubernetes start a container?

--> docker --> containerd --> runC

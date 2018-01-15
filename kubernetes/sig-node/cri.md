Ref:
- http://blog.kubernetes.io/2016/12/container-runtime-interface-cri-in-kubernetes.html

# Concept
CRI, container runtime interface  
consists  
- protocol buffers
- gRPC API
- libraries

kubelet <---> CRI shim <---> container runtime


## PodSandBox
the isolated env containers run in.  
Linxu namespaces, virtual machines

# intro
https://github.com/kubernetes/website/blob/master/docs/concepts/overview/components.md#kubelet
```
kubelet is the primary node agent. It watches for pods that have been assigned to its node (either by apiserver or via local configuration file) and:

  * Mounts the pod's required volumes.
  * Downloads the pod's secrets.
  * Runs the pod's containers via docker (or, experimentally, rkt).
  * Periodically executes any requested container liveness probes.
  * Reports the status of the pod back to the rest of the system, by creating a *mirror pod* if necessary.
  * Reports the status of the node back to the rest of the system.

```
other work:  
- Clear images and containers (?in what condition)

## pod creation
- apiserver  
listen etcd dir, kubeclient (?)
- file  
–pod-manifest-path, static pod (difference?)
- http
–manifest-url –manifest-url-header

## mirror pod (?)


# modules
ref:
http://blog.csdn.net/jettery/article/details/78891733

## kubelet API
- 10250 kubelet API  
get node resource, status  
contention-profiling, enable-debugging-handlers

- 4194 cAdvisor  
node env info, containers status

- 10255 readonly kubelet API  
src/k8s.io/kubernetes/pkg/kubelet/server/server.go:149

- 10248 /healthz  
–healthz-port, –healthz-bind-address  

## PLEG
PodLifecycleEvent generator   
PLEG calls container runtime to check if statuses of containers in pods change.(compared with cached)  
status change --> eventRecord --> eventChannel --> syncPod -->  


## ProbeManager
statusManager, livenessManager, containerRefManager  
- LivenessProbe
container lives or not. Kubelet kills it if it's unhealthy and acts as the restart strategy.
- ReadinessProbe  
container start successfully or not

Implementation of probe
- exec - exec command inside container and check whether it returns 0
- tcp - set up tcp link or not
- http - http Get,status >=200 & status <=400

## runtimeManager
kubelt - runtime  
-container-runtime (docker, rkt)


### e2e Conformance Tests on upstream kubernetes v1.7.3



















### Failed tests on kubernetes v1.5.0

VM  |OS   |go |docker |etcd |Network Zone|
----|-------------------------------------
1   |Ubuntu 16.04.3 LTS |1.7.4 |1.12.6 |3.2.6 |Blue

26/117 failed and 1 skipped.

- Networking (1)

should provide Internet connection for containers [Conformance] [BeforeEach]

Reason: Blocked website.

Passed after replacing "google.com" with "huawei.com".


- EmptyDir volumes (17)

  - volume on tmpfs should have the correct mode [Conformance] [It]

  > pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - volume on default medium should have the correct mode [Conformance] [It]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (non-root,0777,default) [Conformance] [It]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (root,0777,default) [Conformance] [It]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (non-root,0666,default) [Conformance]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should be consumable from pods in volume with mappings as non-root [Conformance] [It]

  >pod.Spec.SecurityContext.RunAsUser is forbidden

  - should be consumable from pods in volume as non-root with defaultMode and fsGroup set [Conformance] [It]

  >pod.Spec.SecurityContext.RunAsUser is forbidden

  - should support (root,0644,default) [Conformance] [It]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (non-root,0644,tmpfs) [Conformance]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (root,0777,tmpfs) [Conformance]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (non-root,0666,tmpfs) [Conformance]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (non-root,0777,tmpfs) [Conformance]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should be consumable from pods in volume as non-root [Conformance]

  >pod.Spec.SecurityContext.RunAsUser is forbidden

  - should support (non-root,0644,default) [Conformance]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (root,0666,default) [Conformance]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (root,0644,tmpfs) [Conformance]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden

  - should support (root,0666,tmpfs) [Conformance]

  >pod.Spec.SecurityContext.SELinuxOptions is forbidden






- Port forwarding (3)

  -
[Fail] [k8s.io] Port forwarding [k8s.io] With a server that expects a client request [It] should support a client that connects, sends no data, and disconnects [Conformance]

  > Pod did not stop running: timed out waiting for the condition

 -
  [Fail] [k8s.io] Port forwarding [k8s.io] With a server that expects no client request [It] should support a client that connects, sends no data, and disconnects [Conformance]

 -
  [Fail] [k8s.io] Port forwarding [k8s.io] With a server that expects a client request [It] should support a client that connects, sends data, and disconnects [Conformance]

>  >Expected "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" from server, got ""

known issue?

- Pods Delete Grace Period (1)
  [Fail] [k8s.io] Pods Delete Grace Period [It] should be submitted and removed [Conformance]

 >deletion has not yet been observed

 >timed out waiting for the condition

- Kubectl client (1)
[Fail] [k8s.io] Kubectl client [k8s.io] Guestbook application [It] should create and stop a working application [Conformance]

>Frontend service did not start serving content in 600 seconds

><b>Fatal error</b>:  Uncaught exception 'Predis\Connection\ConnectionException' with message 'php_network_getaddresses: getaddrinfo failed: Name or service not known [tcp:     //redis-slave:6379]' in /usr/local/lib/php/Predis/Connection/AbstractConnection.php:168

DNS?

https://github.com/kubernetes/kubernetes/issues/14020

https://stackoverflow.com/questions/33558082/name-or-service-not-known-tcp-redis-slave6379


- DNS (2)


[Fail] [k8s.io] DNS [It] should provide DNS for the cluster [Conformance]


 - [Fail] [k8s.io] DNS [It] should provide DNS for services [Conformance]

>timed out waiting for the condition


### Modifications

- Networking (1)

should provide Internet connection for containers [Conformance] [BeforeEach]

Reason: Blocked website.

Passed after replacing "google.com" with "huawei.com".

- EmptyDir volumes (17)

Reason: the "SecurityContextDeny" plugin

removed the plugin in hack/local-up-cluster.sh

Cause new tests to fail:
  - PreStop

  should call prestop when killing a pod [Conformance]

  >Error validating prestop: an error on the server ("Error: 'dial tcp 172.17.0.2:8080: getsockopt: connection refused'\nTrying to reach: 'http://172.17.0.2:8080/read'") has prevented the request from succeeding (get pods server)

  Solved by adding ServiceAccounts plugin in apiserver.

  - ServiceAccounts

  should mount an API token into pods [Conformance]

  Solved by adding ServiceAccounts plugin in apiserver.

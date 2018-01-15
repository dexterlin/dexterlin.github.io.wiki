## Updates on sig-auth (2017.9.20)

### Possible features

- Minimize Kubelet's privilege accessing APIserver (Security enhancement for multi-tenancy with dedicated node approach)

  - [x] list the
  - [ ] list

- Field level RBAC
Requirement from: upstream discussions
Feedback from upstream discussion: TBD
Estimated milestone: TBD


- Template-for-new-projects (default Role/RoleBinding per namespace, already in OpenShift, incorporate CFE implementation)  
Requirement from: CFE, upstream discussions  
In FusionStage for private cloud currently, CFE implemented in a very hacky way to make sure a specific role have default/same access to all namespaces, while user with those roles only get privileges for its own namespaces.
We need move to the approach that RedHat did in OpenShift.

Feedback from upstream discussion: TBD
Estimated milestone: TBD   

### Sig-Auth meeting



### Others
  -

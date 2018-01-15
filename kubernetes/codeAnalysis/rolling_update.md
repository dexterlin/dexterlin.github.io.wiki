```go
//pkg/controller/deployment/deployment_controller.go

type DeploymentController struct{}
//clientset.Interface
//*Lister and informer's store --- List from cache?

func NewDeploymentController(){
  //
  *Informer.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs){
    Add/Update/DeleteFunc: *.*
  }
}

//func NewDeploymentController calls
func syncDeployment{

  // Rolllout
  dc.rollout*(d, rsList, podMap)
}





```

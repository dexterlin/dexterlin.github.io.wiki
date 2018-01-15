# general
cmd/kubelet/kubelet.go
```go
func main(){
    // construct KubeletFlags object and register command line flags mapping --- ?
	kubeletFlags := options.NewKubeletFlags()
    kubeletFlags.AddFlags(pflag.CommandLine)
    
    defaultConfig, err := options.NewKubeletConfiguration()
    options.AddKubeletConfigFlags(pflag.CommandLine, defaultConfig)

    // parse the command line flags into the respective objects
    flag.InitFlags()
    
    //feature gates ?
    // --- enable or disable alpha/experimental features


    // bootstrap the kubelet config controller, app.BootstrapKubeletConfigController will check
	// feature gates and only turn on relevant parts of the controller
	kubeletConfig, kubeletConfigController, err := app.BootstrapKubeletConfigController(
        defaultConfig, kubeletFlags.InitConfigDir, kubeletFlags.DynamicConfigDir)
        
    // construct a KubeletServer from kubeletFlags and kubeletConfig
	kubeletServer := &options.KubeletServer{
		KubeletFlags:         *kubeletFlags,
		KubeletConfiguration: *kubeletConfig,
    }
    
    // use kubeletServer to construct the default KubeletDeps --- ?
    kubeletDeps, err := app.UnsecuredDependencies(kubeletServer)
    
    // add the kubelet config controller to kubeletDeps
    kubeletDeps.KubeletConfigController = kubeletConfigController
    
    // start the experimental docker shim, if enabled
	if kubeletFlags.ExperimentalDockershim {
		if err := app.RunDockershim(kubeletFlags, kubeletConfig); err != nil {
			die(err)
		}
    }
    
    // run the kubelet
	if err := app.Run(kubeletServer, kubeletDeps)

}
```

cmd/kubelet/app/server.go
```go
func Run(s *options.KubeletServer, kubeDeps *kubelet.Dependencies) error {
    if err := run(s, kubeDeps);
}

func run(s *options.KubeletServer, kubeDeps *kubelet.Dependencies) (err error) {
    // Set global feature gates based on the value on the initial KubeletServer
    utilfeature.DefaultFeatureGate.SetFromMap(s.KubeletConfiguration.FeatureGates)
    // validate the initial KubeletServer
    options.ValidateKubeletServer(s)

    // Obtain Kubelet Lock File

    // Register current configuration with /configz endpoint --- ?
    initConfigz(&s.KubeletConfiguration)

    

}
```
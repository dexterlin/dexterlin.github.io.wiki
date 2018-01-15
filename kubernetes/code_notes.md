make -j 8 WHAT=vendor/github.com/onsi/ginkgo/ginkgo 
make -j 8 WHAT=test/e2e/e2e.test     
export KUBE_MASTER_IP=127.0.0.1     
export KUBE_MASTER=127.0.0.1     
export KUBERNETES_PROVIDER=local     
export GINKGO_PARALLEL=y

# go run hack/e2e.go -v --test \
--test_args="--host=http://127.0.0.1:8080 --ginkgo.failFast=true --ginkgo.focus=\"node-agent\""    
 
# go run hack/e2e.go -v --test \
--test_args="--host=http://127.0.0.1:8080 --ginkgo.failFast=true --ginkgo.focus=\"test/e2e/job.go\" \
--ginkgo.regexScansFilePath=true“

#./e2e.test --host="127.0.0.1:8080" --provider="local" --ginkgo.v=true \
--kubeconfig="$HOME/.kube/config" --repo-root="$GOPATH/src/k8s.io/kubernetes" \
--ginkgo.focus="Conformance" 

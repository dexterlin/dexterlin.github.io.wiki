# e2e testing in Kubernetes

offical docs:
[End-to-End Testing in Kubernetes](https://github.com/kubernetes/community/blob/master/contributors/devel/e2e-tests.md)

## Conformance tests

### from official docs

```shell
# setup for conformance tests
export KUBECONFIG=/path/to/kubeconfig
export KUBERNETES_CONFORMANCE_TEST=y

# run all conformance tests
go run hack/e2e.go -- --provider=skeleton -v --test --test_args="--ginkgo.focus=\[Conformance\]"

# run all parallel-safe conformance tests in parallel
GINKGO_PARALLEL=y go run hack/e2e.go -- --provider=skeleton -v --test --test_args="--ginkgo.focus=\[Conformance\] --ginkgo.skip=\[Serial\]"

# ... and finish up with remaining tests in serial
go run hack/e2e.go -- --provider=skeleton -v --test --test_args="--ginkgo.focus=\[Serial\].*\[Conformance\]"
```

### alternative

```shell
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

# http://
./e2e.test --host="127.0.0.1:8080" --provider="local" --ginkgo.v=true \
--kubeconfig="$HOME/.kube/config" --repo-root="$GOPATH/src/k8s.io/kubernetes" \
--ginkgo.focus="Conformance"
```

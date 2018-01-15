# Testing in Kubernetes

official docs: [Testing  guide](https://github.com/thtanaka/kubernetes/blob/master/docs/devel/testing.md)

- Unit tests
- Integration tests
- End-to-End tests

[x]

## Unit tests

- hermetic (Only access resources in the test binary)

- all packages and any significant files requires ut

- Table driven testing preferred for multiple scenarios

- unit tests must pass on OS X and Windows (skip or compile out some)

- Concurrent unit test runs must pass

```shell
cd kubernetes
# run all UTs
make test
# test particular package(s)
# The path is supposed to be prefixed with "k8s.io/kubernetes".
make test WHAT=./pkg/api
make test WHAT="./pkg/api ./pkg/kubelet"
make test WHAT=./pkg/{api,kubelet}

go test ./pkg/api ./pkg/kubelet

# test specific cases
# Runs TestValidatePod in pkg/api/validation with the verbose flag set
make test WHAT=./pkg/api/validation GOFLAGS="-v" KUBE_TEST_ARGS='-run ^TestValidatePod$'
# Runs tests that match the regex ValidatePod|ValidateConfigMap in pkg/api/validation
make test WHAT=./pkg/api/validation GOFLAGS="-v" KUBE_TEST_ARGS="-run ValidatePod\|ValidateConfigMap$"

# Stress running unit tests
# Have 2 workers run all tests 5 times each (10 total iterations).
make test PARALLEL=2 ITERATION=5

```

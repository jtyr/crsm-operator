# CRSM Operator

This is a Kubernetes operator to process `CustomResourceStateMetric` resources
that allow to configure custom metrics for the [Kube State
Metrics](https://github.com/kubernetes/kube-state-metrics/) exporter.

## Description

The Kube State Metrics allows to define custom metrics by specifying a
`CustomResourceStateMetric` YAML structure in the specific `ConfigMap`.
Unfortunately the `CustomResourceStateMetric` is not a Kubernetes resource which
makes the configuration a little bit awkward. This is where the CRSM Operator
steps it and allows the used to specify the `CustomResourceStateMetric`
Kubernetes resources and then inject those into a `ConfigMap` that's processed
by the Kube State Metrics exporter.

## Usage

The operator is published as a Docker image:

```shell
docker pull ghcr.io/jtyr/docker/crsm-operator
```

The easiest way to install it is the [Helm
chart](https://github.com/jtyr/helm-charts/tree/main/charts/crsm-operator):

```shell
helm install crsm-operator oci://ghcr.io/jtyr/helm/helm-charts/crsm-operator
```

## Getting Started

### Prerequisites

- Go version v1.23.0+.
- Docker version 17.03+.
- `kubectl` version v1.11.3+.
- Access to a Kubernetes v1.24+ cluster.

### To Deploy on the cluster

**Build and push your image to the location specified by `IMG`:**

```shell
make docker-build docker-push IMG=<some-registry>/crsm-operator:tag
```

**NOTE:** This image ought to be published in the personal registry you specified.
And it is required to have access to pull the image from the working environment.
Make sure you have the proper permission to the registry if the above commands don’t work.

**Install the CRDs into the cluster:**

```shell
make install
```

**Deploy the Manager to the cluster with the image specified by `IMG`:**

```shell
make deploy IMG=<some-registry>/crsm-operator:tag
```

> **NOTE**: If you encounter RBAC errors, you may need to grant yourself cluster-admin
privileges or be logged in as admin.

**Create instances of your solution**
You can apply the samples (examples) from the config/sample:

```shell
kubectl apply -k config/samples/
```

>**NOTE**: Ensure that the samples has default values to test it out.

### To Uninstall

**Delete the instances (CRs) from the cluster:**

```shell
kubectl delete -k config/samples/
```

**Delete the APIs(CRDs) from the cluster:**

```shell
make uninstall
```

**UnDeploy the controller from the cluster:**

```shell
make undeploy
```

## Project Distribution

Following the options to release and provide this solution to the users.

### By providing a bundle with all YAML files

#### Build the installer for the image built and published in the registry

```shell
make build-installer IMG=<some-registry>/crsm-operator:tag
```

**NOTE:** The makefile target mentioned above generates an `install.yaml`
file in the dist directory. This file contains all the resources built
with Kustomize, which are necessary to install this project without its
dependencies.

#### Using the installer

Users can just run `kubectl apply -f <URL for YAML BUNDLE>` to install
the project, i.e.:

```shell
kubectl apply -f https://raw.githubusercontent.com/<org>/crsm-operator/<tag or branch>/dist/install.yaml
```

### By providing a Helm Chart

Build the chart using the optional helm plugin:

```shell
kubebuilder edit --plugins=helm/v1-alpha
```

See that a chart was generated under `dist/chart`, and users can obtain this
solution from there.

**NOTE:** If you change the project, you need to update the Helm Chart
using the same command above to sync the latest changes. Furthermore,
if you create webhooks, you need to use the above command with
the `--force` flag and manually ensure that any custom configuration
previously added to `dist/chart/values.yaml` or `dist/chart/manager/manager.yaml`
is manually re-applied afterwards.

## Contributing

Please create a PR to extend this operator. Its title must follow [Conventional
Commits](https://www.conventionalcommits.org/) because it defines the version of
the release:

- `fix: ...` releases a patch version.
- `feat: ...` releases a minor version.
- `feat!: ...` releases a major version.
- Other types (e.g. `docs`, `chore`) don't release anything.

Run `pre-commit install` to check also the commit messages.

**NOTE:** Run `make help` for more information on all potential `make` targets

More information can be found via the [Kubebuilder Documentation](https://book.kubebuilder.io/introduction.html)

## License

Copyright 2025.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

[http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

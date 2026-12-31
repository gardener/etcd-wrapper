# Operations & Debugging

## Motivation

To ensure a reduced attack surface, `etcd-wrapper` docker image uses a distroless image as its base image. See [Dockerfile](../../Dockerfile). As a consequence there is not going to be any shell available in the container. This constraints the operators who would wish to debug an issue by connecting and querying the etcd process.

The purpose of this document is to demonstrate a way to interact with etcd. This provides a way to access and interact with etcd so that commands can be run on the etcd process itself to test etcd operations and as a way to help debug any issue that etcd might run into.

## Ephemeral Containers

We propose to use an [Ephemeral container](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/) as a debug container. Since `etcd-wrapper` does not have a shell, nor does it have any etcd cli tools in-built, a debug container helps to exec into a pod and perform operations. <br />A new container is added to the pod and this container can be exec'd into.

The image to use for this container is the [ops-toolbelt](https://github.com/gardener/ops-toolbelt), a standard container image with pre-installed tools for troubleshooting issues on Gardener landscapes. It ships with `bash`, `curl`, `vim` and many other tools. [etcdctl](https://etcd.io/docs/v3.5/dev-guide/interacting_v3/) and [etcd-defrag](https://github.com/ahrtr/etcd-defrag) are installed on demand on first use (the `etcdctl` wrapper also auto-fills the TLS and endpoint flags). The image also contains an `etcd-wrapper`-aware cheatsheet script (see [below](#get-etcd-pki-resource-paths-and-common-commands)). Refer to the [ops-toolbelt README](https://github.com/gardener/ops-toolbelt#readme) for the available image locations, the full list of installed tools (`ghelp`), and further usage options.

### Using the image

> This step adds a new container to an already running pod. Make sure that an etcd pod is already running before you run this step.

```bash
> kubectl debug -it  <etcd-pod-name> --image=europe-docker.pkg.dev/gardener-project/releases/gardener/ops-toolbelt:latest --target=etcd
```

Now you have a new container as a part of the pod. You can exec into this newly created container and freely run any bash command or any etcdctl command.

### Get ETCD PKI resource paths and common commands

If TLS has been enabled then you will need to provide paths to CA-Cert, Server-Cert and Server-Key to connect to etcd process via `etcdctl`. To get the paths, `ops-toolbelt` provides a convenience script, `print-etcd-cheatsheet`, which prints all required PKI resource paths.
This script also doubles up as a cheatsheet that contains some of the most common `etcdctl` commands that an operator might use along with their PKI resource paths.

Since the ephemeral container runs as a non-root user (65532), the script is located in the `/nonroot/hacks` directory:

```bash
> /nonroot/hacks/print-etcd-cheatsheet
```

The script assumes that both the `etcd-wrapper` and the `etcd-backup-restore` container are running in the pod. Please refer to the [ops-toolbelt documentation](https://github.com/gardener/ops-toolbelt#readme) for further details on the script and its output.

### Work directory

The ephemeral container is started with a non-root user (65532), which may not provide write access to existing directories. The `/nonroot` directory in the `ops-toolbelt` image is owned by this user and can be used for any temporary creation/copy of files.

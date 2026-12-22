---
type: docs
title: "uninstall CLI command reference"
linkTitle: "uninstall"
description: "Detailed information on the uninstall CLI command"
---

### Description

Uninstall Dapr runtime.

### Supported platforms

- [Self-Hosted]({{% ref self-hosted %}})
- [Kubernetes]({{% ref kubernetes %}})

### Usage

```bash
dapr uninstall [flags]
```

### Flags

| Name                 | Environment Variable | Default       | Description                                                                                                                                         |
| -------------------- | -------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--all`              |                      | `false`       | Remove Redis, Zipkin containers in addition to the Scheduler service and the actor Placement service containers. Remove default Dapr dir located at `$HOME/.dapr or %USERPROFILE%\.dapr\`. With `-k`, delete the Dapr CRDs and **all Dapr resources in all namespaces**, such as components, configurations, and subscriptions. |
| `--dev`              |                      | `false`       | Remove the Redis and Zipkin deployments that `dapr init -k --dev` created. Only with `-k` |
| `--help`, `-h`       |                      |               | Print this help message                                                                                                                             |
| `--kubernetes`, `-k` |                      | `false`       | Uninstall Dapr from a Kubernetes cluster                                                                                                            |
| `--namespace`, `-n`  |                      | `dapr-system` | The Kubernetes namespace from which Dapr is uninstalled                                                                                                     |
|  `--container-runtime`  |              |    `docker`      | Used to pass in a different container runtime other than Docker. Supported container runtimes are: `docker`, `podman` |
| `--network`          |                      |               | The Docker network from which to remove the Dapr runtime |
| `--timeout`          |                      | `300`         | The timeout for the Kubernetes uninstall, in seconds |

### Examples

#### Uninstall from self-hosted mode

```bash
dapr uninstall
```

You can also use option `--all` to remove .dapr directory, Redis, Placement, Scheduler, and Zipkin containers

```bash
dapr uninstall --all
```

You can specify a different container runtime while setting up Dapr. If you omit the `--container-runtime` flag, the default container runtime is Docker.

```bash
dapr uninstall --all --container-runtime podman
```

#### Uninstall from Kubernetes

```bash
dapr uninstall -k
```

This command keeps the Dapr CRDs, your Dapr resources, and the `dapr-system` namespace. It also keeps the persistent volume claims of the Scheduler service, which contain your scheduled jobs, actor reminders, and workflow reminders.

Use `--all` to also delete the Dapr CRDs:

```bash
dapr uninstall -k --all
```

{{% alert title="Data loss" color="warning" %}}
With `--all`, Kubernetes deletes every Dapr resource in every namespace together with the CRDs. This includes all components, configurations, subscriptions, resiliency policies, and HTTP endpoints. Before you run the command, make sure that you can apply them again. The persistent volume claims stay.
{{% /alert %}}

If you installed Dapr with `dapr init -k --dev`, use `--dev` to also remove Redis and Zipkin. `--all` does not remove them. Use the flag in the command that uninstalls Dapr, because it has no effect after Dapr is removed:

```bash
dapr uninstall -k --dev
```

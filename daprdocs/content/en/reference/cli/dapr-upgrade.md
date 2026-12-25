---
type: docs
title: "upgrade CLI command reference"
linkTitle: "upgrade"
description: "Detailed information on the upgrade CLI command"
---

### Description

Upgrade or downgrade Dapr on supported hosting platforms.

{{% alert title="Warning" color="warning" %}}
Version steps should be done incrementally, including minor versions as you upgrade or downgrade.

Prior to downgrading, confirm components are backwards compatible and application code does ultilize APIs that are not supported in previous versions of Dapr.
{{% /alert %}}

{{% alert title="Custom Helm values are not kept" color="warning" %}}
`dapr upgrade` resets the Helm values of the Dapr release. It keeps only high availability mode, the mTLS root and issuer certificates, and whether mTLS is enabled. Set all other custom values again with `--set`, for example `--set global.logAsJson=true`, and set a private registry again with `--image-registry`. To see your current values before the upgrade, run `helm get values dapr -n dapr-system`. The output can contain the private issuer key, so do not share it.
{{% /alert %}}

### Supported platforms

- [Kubernetes]({{% ref kubernetes %}})

### Usage

```bash
dapr upgrade [flags]
```

### Flags

| Name                 | Environment Variable | Default  | Description                                                                                               |
| -------------------- | -------------------- | -------- | --------------------------------------------------------------------------------------------------------- |
| `--help`, `-h`       |                      |          | Print this help message                                                                                   |
| `--kubernetes`, `-k` |                      | `false`  | Upgrade/Downgrade Dapr in a Kubernetes cluster                                                            |
| `--runtime-version`  |                      |          | The version of the Dapr runtime to upgrade/downgrade to, for example: `1.0.0` (required)                  |
| `--set`              |                      |          | Set values on the command line (can specify multiple or separate values with commas: key1=val1,key2=val2) |
|  `--image-registry`  |                    |          | Pulls container images required by Dapr from the given image registry |
| `--image-variant`    |                      |          | The image variant to use for the Dapr runtime, for example: `mariner`                                     |
| `--timeout`          |                      | `300`    | The timeout for the Kubernetes upgrade, in seconds                                                        |

### Examples

```bash
# Upgrade or downgrade to a specified version of Dapr runtime in Kubernetes
dapr upgrade -k --runtime-version {{% dapr-latest-version long="true" %}}

# Upgrade or downgrade to a specified version of Dapr runtime in Kubernetes with value set
dapr upgrade -k --runtime-version {{% dapr-latest-version long="true" %}} --set global.logAsJson=true
```
```bash
# Upgrade or downgrade using private registry, if you are using private registry for hosting dapr images and have used it while doing `dapr init -k`
# Scenario 1 : dapr images hosted directly under root folder in private registry
dapr upgrade -k --runtime-version {{% dapr-latest-version long="true" %}} --image-registry docker.io/username
# Scenario 2 : dapr images hosted under a new/different directory in private registry
dapr upgrade -k --runtime-version {{% dapr-latest-version long="true" %}} --image-registry docker.io/username/<directory-name>
```

### Warning messages
This command can issue warning messages.

#### Root certificate renewal warning
If the mtls root certificate deployed to the Kubernetes cluster expires in under 30 days the following warning message is displayed:

```
Dapr root certificate of your Kubernetes cluster expires in <n> days. Expiry date: <date:time> UTC. 
Please see docs.dapr.io for certificate renewal instructions to avoid service interruptions.
```

### Related links

- [Upgrade Dapr on a Kubernetes cluster]({{% ref kubernetes-upgrade.md %}})
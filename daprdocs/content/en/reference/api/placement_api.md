---
type: docs
title: "Placement API reference"
linkTitle: "Placement API"
description: "Detailed documentation on the Placement API"
weight: 1100
---

{{% alert title="Deprecation notice" color="warning" %}}
The standalone Placement service is planned for deprecation in Dapr v1.21, when the [Scheduler service]({{% ref scheduler %}}) serves actor placement by default. Until then, scheduler placement is enabled by the opt-in flag `global.scheduler.placement.enabled=true` (`false` by default). This API is not served by the Scheduler.
{{% /alert %}}

Dapr has an HTTP API `/placement/state` for Placement service that exposes placement table information. The Placement service exposes the API on the same port as its healthz endpoint (`8080` by default). This is an unauthenticated endpoint, and is disabled by default.

To enable the placement metadata in self-hosted mode you can either set`DAPR_PLACEMENT_METADATA_ENABLED` environment variable or `metadata-enabled` command line args on the Placement service to `true` to. See [how to run the Placement service in self-hosted mode]({{% ref "self-hosted-no-docker.md#enable-actors" %}}).

{{% alert title="Important" color="warning" %}}
When running placement in [multi-tenant mode]({{% ref namespaced-actors.md %}}), disable the `metadata-enabled` command line args to prevent different namespaces from seeing each other's data.
{{% /alert %}}

If you are using Helm for deployment of the Placement service on Kubernetes then to enable the placement metadata, set `dapr_placement.metadataEnabled` to `true`.

> **Note:** This API is only available from the standalone Placement service. When actor placement is [served by the Scheduler service]({{% ref "placement#serving-placement-from-the-scheduler-service" %}}), the `/placement/state` endpoint is not available.

## Usecase

The placement table API can be used for retrieving the current placement table, which contains all the actors registered. This can be helpful for debugging and allows tools to extract and present information about actors.

## HTTP Request

```
GET http://localhost:<healthzPort>/placement/state
```

## HTTP Response Codes

Code | Description
---- | -----------
200  | Placement tables information returned
500  | Placement could not return the placement tables information

## HTTP Response Body

**Placement tables API Response Object**

Name                   | Type                                                                  | Description
----                   | ----                                                                  | -----------
tables                 | map of string to [Placement Table](#placementtable)                    | The placement tables. The key is the namespace.

<a id="placementtable"></a>**Placement Table**

Name    | Type    | Description
----    | ----    | -----------
hosts   | [Actor Host Info](#actorhostinfo)[] | A json array of registered actors host info.
version | int     | The placement table version.

<a id="actorhostinfo"></a>**Actor Host Info**

Name  | Type    | Description
----  | ----    | -----------
name  | string  | The host:port address of the actor.
id    | string  | app id.
namespace | string | The namespace of the app.
entities | json string array | List of actor types it hosts.
api_level | int  | The actor API level of the sidecar.
operation | int  | The placement operation that the host is responding to, for example `1` (report).

## Examples

```shell
 curl localhost:8080/placement/state
```

```json
{
    "tables": {
        "ns1": {
            "hosts": [{
                "name": "198.18.0.1:49347",
                "entities": ["testActorType1", "testActorType3"],
                "id": "actor1",
                "api_level": 20,
                "namespace": "ns1",
                "operation": 1
            }],
            "version": 1
        },
        "ns2": {
            "hosts": [{
                    "name": "198.18.0.2:49347",
                    "entities": ["testActorType2"],
                    "id": "actor2",
                    "api_level": 20,
                    "namespace": "ns2",
                    "operation": 1
                },
                {
                    "name": "198.18.0.3:49347",
                    "entities": ["testActorType2"],
                    "id": "actor2",
                    "api_level": 20,
                    "namespace": "ns2",
                    "operation": 1
                }
            ],
            "version": 2
        }
    }
}
```
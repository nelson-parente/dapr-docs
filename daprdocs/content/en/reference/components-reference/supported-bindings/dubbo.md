---
type: docs
title: "Apache Dubbo binding spec"
linkTitle: "Dubbo"
description: "Detailed documentation on the Apache Dubbo binding component"
aliases:
  - "/operations/components/setup-bindings/supported-bindings/dubbo/"
---

## Component format

To set up an Apache Dubbo binding, create a component of type `bindings.dubbo`.
See [this guide]({{% ref "howto-bindings.md#1-create-a-binding" %}}) on how to create and apply a binding configuration.

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: <NAME>
spec:
  type: bindings.dubbo
  version: v1
  metadata: []
```

{{% alert title="Note" color="info" %}}
The Dubbo binding does not require authentication or secret configuration by default.
However, if your Dubbo deployment requires secure communication, you can integrate Dapr's [secret store]({{% ref component-secrets.md %}}) for sensitive values.
{{% /alert %}}

## Spec metadata fields

This component has no metadata fields. Set the fields below in the `metadata` of each request. Dapr ignores them in the component.

| Field              | Required | Binding support | Details                                   | Example                     |
| ------------------ | :------: | --------------- | ----------------------------------------- | --------------------------- |
| `interfaceName`    |     Y    | Output          | The Dubbo interface name to invoke.       | `"com.example.UserService"` |
| `methodName`       |     Y    | Output          | The method name to call on the interface. | `"getUser"`                 |
| `version`          |     N    | Output          | Version of the Dubbo service.             | `"1.0.0"`                   |
| `group`            |     N    | Output          | Group name for the Dubbo service.         | `"mygroup"`                 |
| `providerHostname` |     Y    | Output          | Hostname of the Dubbo provider.           | `"localhost"`               |
| `providerPort`     |     Y    | Output          | Port of the Dubbo provider.               | `"8080"`                    |

---

## Binding support

This component supports **output binding** with the following operation:

* `get`: invokes a Dubbo service method.

---

## Example: Invoke a Dubbo Service

To invoke a Dubbo service using the binding:

```json
{
  "operation": "get",
  "metadata": {
    "interfaceName": "com.example.UserService",
    "methodName": "getUser",
    "version": "1.0.0",
    "providerHostname": "localhost",
    "providerPort": "8080"
  },
  "data": "<HESSIAN2_BYTES>"
}
```

The `data` field contains the arguments of the Dubbo service method in Hessian2 encoding: first the list of argument types, then the arguments. Dapr sends these bytes unchanged and does not convert JSON. The response is also in Hessian2 encoding. The HTTP API sends `data` to the component as JSON, so use the gRPC API to send the bytes.

---

## Related links

- [Basic schema for a Dapr component]({{% ref component-schema %}})
- [Bindings building block]({{% ref bindings %}})
- [How-To: Trigger application with input binding]({{% ref howto-triggers.md %}})
- [How-To: Use bindings to interface with external resources]({{% ref howto-bindings.md %}})
- [Bindings API reference]({{% ref bindings_api.md %}})

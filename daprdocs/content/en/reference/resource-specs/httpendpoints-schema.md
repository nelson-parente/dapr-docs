---
type: docs
title: "HTTPEndpoint spec"
linkTitle: "HTTPEndpoint"
description: "The basic spec for a Dapr HTTPEndpoint resource"
weight: 4000
aliases:
  - "/operations/httpEndpoints/"
---

The `HTTPEndpoint` is a Dapr resource that is used to enable the invocation of non-Dapr endpoints from a Dapr application.

{{% alert title="Note" color="primary" %}}
Any HTTPEndpoint resource can be restricted to a particular [namepsace]({{% ref isolation-concept.md %}}) and restricted access through scopes to any particular set of applications.
{{% /alert %}}

## Format

```yaml
apiVersion: dapr.io/v1alpha1
kind: HTTPEndpoint
metadata:
  name: <NAME>  
spec:
  baseUrl: <REPLACE-WITH-BASEURL> # Required. Use "http://" or "https://" prefix.
  headers: # Optional
  - name: <REPLACE-WITH-A-HEADER-NAME>
    value: <REPLACE-WITH-A-HEADER-VALUE>
  - name: <REPLACE-WITH-A-HEADER-NAME>
    secretKeyRef:
      name: <REPLACE-WITH-SECRET-NAME>
      key: <REPLACE-WITH-SECRET-KEY>
  - name: <REPLACE-WITH-A-HEADER-NAME>
    envRef: <REPLACE-WITH-ENV-VAR-NAME>
  clientTLS: # Optional
    rootCA:
      secretKeyRef:
        name: <REPLACE-WITH-SECRET-NAME>
        key: <REPLACE-WITH-SECRET-KEY>
    certificate: # Requires privateKey
      secretKeyRef:
        name: <REPLACE-WITH-SECRET-NAME>
        key: <REPLACE-WITH-SECRET-KEY>
    privateKey: # Requires certificate
      secretKeyRef:
        name: <REPLACE-WITH-SECRET-NAME>
        key: <REPLACE-WITH-SECRET-KEY>
    renegotiation: <REPLACE-WITH-RENEGOTIATION> # Never, OnceAsClient, or FreelyAsClient
scopes: # Optional
  - <REPLACE-WITH-SCOPED-APPIDS>
auth: # Optional
  secretStore: <REPLACE-WITH-SECRETSTORE>
```

## Spec fields

| Field              | Required | Details | Example |
|--------------------|:--------:|---------|---------|
| baseUrl            | Y        | Base URL of the non-Dapr endpoint | `"https://api.github.com"`, `"http://api.github.com"`
| headers            | N        | HTTP request headers for service invocation. Supports `value`, `secretKeyRef`, and `envRef`. | `name: "Accept-Language" value: "en-US"` <br/> `name: "Authorization" secretKeyRef.name: "my-secret" secretKeyRef.key: "myGithubToken" `
| clientTLS          | N        | Enables TLS authentication to an endpoint. Set `rootCA`, or `certificate` and `privateKey`, or all three. Other combinations are not valid. |
| clientTLS.rootCA, clientTLS.certificate, clientTLS.privateKey | N | PEM documents. Each supports `value` and `secretKeyRef`. | `secretKeyRef.name: "dapr-tls-client" secretKeyRef.key: "ca.crt"`
| clientTLS.renegotiation | N   | TLS renegotiation that the endpoint can request: `Never`, `OnceAsClient`, or `FreelyAsClient`. Default is `Never`. Use it only together with `rootCA` or `privateKey`. | `OnceAsClient`
| scopes             | N        | The applications that can use the endpoint, specified by their app IDs | `order-processor`, `checkout`
| auth.secretStore   | N        | The secret store that resolves each `secretKeyRef` in `headers` and `clientTLS`. In Kubernetes, the default is the Kubernetes secret store. In self-hosted mode there is no default, so set this field if you use `secretKeyRef`. | `my-secret-store`

## Related links

[Learn how to invoke non-Dapr endpoints.]({{% ref howto-invoke-non-dapr-endpoints.md %}})

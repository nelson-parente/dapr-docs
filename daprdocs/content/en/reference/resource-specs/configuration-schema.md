---
type: docs
title: "Configuration spec"
linkTitle: "Configuration"
description: "The basic spec for a Dapr Configuration resource"
weight: 5000
---

The `Configuration` is a Dapr resource that is used to configure the Dapr sidecar, control plane, and others.

## Sidecar format

```yaml
apiVersion: dapr.io/v1alpha1
kind: Configuration
metadata:
  name: <REPLACE-WITH-NAME>
  namespace: <REPLACE-WITH-NAMESPACE>
spec:
  api:
    allowed:
      - name: <REPLACE-WITH-API>
        version: <VERSION>
        protocol: <HTTP-OR-GRPC>
    denied:
      - name: <REPLACE-WITH-API>
        version: <VERSION>
        protocol: <HTTP-OR-GRPC>
  tracing:
    samplingRate: "<REPLACE-WITH-RATE>" # A string from "0" to "1"
    stdout: true
    zipkin:
      endpointAddress: <REPLACE-WITH-ZIPKIN-URL>
    otel:
      endpointAddress: <REPLACE-WITH-ENDPOINT-ADDRESS>
      isSecure: <TRUE-OR-FALSE>
      protocol: <HTTP-OR-GRPC>
      headers: # Kubernetes format. See the note below for self-hosted mode
        - name: <HEADER-NAME>
          value: <HEADER-VALUE>
        - name: <HEADER-NAME>
          secretKeyRef:
            name: <KUBERNETES-SECRET-NAME>
            key: <SECRET-KEY>
      timeout: <DURATION>
  metrics:
    enabled: <TRUE-OR-FALSE>
    rules:
      - name: <METRIC-NAME>
        labels:
          - name: <LABEL-NAME>
            regex: {}
    recordErrorCodes: <TRUE-OR-FALSE>
    latencyDistributionBuckets:
      - <BUCKET-VALUE-MS-0>
      - <BUCKET-VALUE-MS-1>
    workflow:
      latencyDistributionBuckets:
        - <BUCKET-VALUE-0>
        - <BUCKET-VALUE-1>
      latencyDistributionUnits: <DURATION>
    http:
      increasedCardinality: <TRUE-OR-FALSE>
      pathMatching: 
        - <PATH-A>
        - <PATH-B>
      excludeVerbs: <TRUE-OR-FALSE>
  httpPipeline: # for incoming http calls
    handlers:
      - name: <HANDLER-NAME>
        type: <HANDLER-TYPE>
  appHttpPipeline: # for outgoing http calls
    handlers:
      - name: <HANDLER-NAME>
        type: <HANDLER-TYPE>
  nameResolution:
    component: <NAME-OF-NAME-RESOLUTION-COMPONENT>
    version: <NAME-RESOLUTION-COMPONENT-VERSION>
    configuration:
     <NAME-RESOLUTION-COMPONENT-METADATA-CONFIGURATION>
  secrets:
    scopes:
      - storeName: <NAME-OF-SCOPED-STORE>
        defaultAccess: <ALLOW-OR-DENY>
        allowedSecrets:
          - <REPLACE-WITH-ALLOWED-SECRET>
        deniedSecrets:
          - <REPLACE-WITH-DENIED-SECRET>
  components:
    deny:
      - <COMPONENT-TO-DENY>
  features:
    - name: <FEATURE-NAME>
      enabled: <TRUE-OR-FALSE>
  accessControl:
    defaultAction: <ALLOW-OR-DENY>
    trustDomain: <REPLACE-WITH-TRUST-DOMAIN>
    policies:
      - appId: <APP-NAME>
        defaultAction: <ALLOW-OR-DENY>
        trustDomain: <REPLACE-WITH-TRUST-DOMAIN>
        namespace: "default"
        operations:
          - name: <OPERATION-NAME>
            httpVerb: ['POST', 'GET']
            action: <ALLOW-OR-DENY>
  logging:
    apiLogging:
      enabled: <TRUE-OR-FALSE>
      obfuscateURLs: <TRUE-OR-FALSE>
      omitHealthChecks: <TRUE-OR-FALSE>
  wasm:
    strictSandbox: <TRUE-OR-FALSE>
  workflow:
    maxConcurrentWorkflowInvocations: <REPLACE-WITH-INTEGER>
    maxConcurrentActivityInvocations: <REPLACE-WITH-INTEGER>
    globalMaxConcurrentWorkflowInvocations: <REPLACE-WITH-INTEGER>
    globalMaxConcurrentActivityInvocations: <REPLACE-WITH-INTEGER>
    workflowConcurrencyLimits:
      - name: <WORKFLOW-NAME>
        maxConcurrent: <REPLACE-WITH-INTEGER>
    activityConcurrencyLimits:
      - name: <ACTIVITY-NAME>
        maxConcurrent: <REPLACE-WITH-INTEGER>
    stateRetentionPolicy:
      anyTerminal: <DURATION>
      completed: <DURATION>
      failed: <DURATION>
      terminated: <DURATION>
```

{{% alert title="Note" color="primary" %}}
The format of `tracing.otel.headers` is different in self-hosted mode. There, each entry must be a `name=value` string, and `secretKeyRef` is not available. The Dapr sidecar does not start if an entry has the `name` and `value` fields.

```yaml
      headers:
        - <HEADER-NAME>=<HEADER-VALUE>
```
{{% /alert %}}

### Spec fields

| Field              | Required | Details | Example |
|--------------------|:--------:|---------|---------|
| accessControl      | N        | Applied to Dapr sidecar for the called application. Enables the configuration of policies that restrict what operations calling applications can perform (via service invocation) on the called appliaction.  | [Learn more about the `accessControl` configuration.]({{% ref invoke-allowlist.md %}}) |
| api                | N        | Used to enable only the Dapr sidecar APIs used by the application.  | [Learn more about the `api` configuration.]({{% ref api-allowlist.md %}}) |
| httpPipeline       | N        | Configure API middleware pipelines | [Middleware pipeline configuration overview]({{% ref "configuration-overview.md#middleware" %}})<br>[Learn more about the `httpPipeline` configuration.]({{% ref "middleware.md#configure-api-middleware-pipelines" %}}) |
| appHttpPipeline    | N        | Configure application middleware pipelines | [Middleware pipeline configuration overview]({{% ref "configuration-overview.md#middleware" %}})<br>[Learn more about the `appHttpPipeline` configuration.]({{% ref "middleware.md#configure-app-middleware-pipelines" %}}) |
| components         | N        | Used to specify a denylist of component types that can't be initialized. | [Learn more about the `components` configuration.]({{% ref "configuration-overview.md#disallow-usage-of-certain-component-types" %}}) |
| features           | N        | Enables or disables Dapr features, including preview features and on-by-default features such as `HotReload`. | [Learn more about the `features` configuration.]({{% ref preview-features.md %}}) |
| logging            | N        | Configure how logging works in the Dapr runtime. | [Learn more about the `logging` configuration.]({{% ref "configuration-overview.md#logging" %}})  |
| metrics            | N        | Enable or disable metrics for an application. | [Learn more about the `metrics` configuration.]({{% ref "configuration-overview.md#metrics" %}}) |
| nameResolution     | N        | Name resolution configuration spec for the service invocation building block. | [Learn more about the `nameResolution` configuration per components.]({{% ref supported-name-resolution.md %}}) |
| secrets            | N        | Limit the secrets to which your Dapr application has access.  | [Learn more about the `secrets` configuration.]({{% ref secret-scope.md %}}) |
| tracing            | N        | Turns on tracing for an application. | [Learn more about the `tracing` configuration.]({{% ref "configuration-overview.md#tracing" %}}) |
| wasm               | N        | Security settings for all Wasm components. If `strictSandbox` is `true`, all Wasm components run in strict sandbox mode, and the component metadata cannot turn it off. Default is `false`. | `strictSandbox: true` |
| workflow           | N        | Concurrency limits and state retention for workflows. | [Learn more about the `workflow` configuration.]({{% ref "configuration-overview.md#workflow" %}})<br>[Learn more about `stateRetentionPolicy`.]({{% ref workflow-history-retention-policy.md %}}) |


## Control plane format

The `daprsystem` configuration file installed with Dapr applies global settings and is only set up when Dapr is deployed to Kubernetes. 

```yml
apiVersion: dapr.io/v1alpha1
kind: Configuration
metadata:
  name: daprsystem
  namespace: dapr-system # The namespace where Dapr is installed
spec:
  mtls:
    enabled: true
    allowedClockSkew: 15m
    workloadCertTTL: 24h
    controlPlaneTrustDomain: cluster.local # Required
    sentryAddress: dapr-sentry.dapr-system.svc.cluster.local:443 # Required
```

### Spec fields

| Field              | Required | Details | Example |
|--------------------|:--------:|---------|---------|
| mtls               | N        | Defines the mTLS configuration. In Kubernetes, `enabled`, `controlPlaneTrustDomain`, and `sentryAddress` are required. `allowedClockSkew`, `workloadCertTTL`, and `tokenValidators` are optional. | `allowedClockSkew: 15m`<br>`workloadCertTTL:24h`<br>[Learn more about the `mtls` configuration.]({{% ref "configuration-overview.md#mtls-mutual-tls" %}}) |


## Related links

- [Learn more about how to use configuration specs]({{% ref configuration-overview.md %}})
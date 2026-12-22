---
type: docs
title: "invoke CLI command reference"
linkTitle: "invoke"
description: "Detailed information on the invoke CLI command"
---

### Description

Invoke a method on a given Dapr application.

### Supported platforms

- [Self-Hosted]({{% ref self-hosted %}})

### Usage

```bash
dapr invoke [flags]
```

### Flags

| Name                | Environment Variable | Default | Description                                           |
| ------------------- | -------------------- | ------- | ----------------------------------------------------- |
| `--app-id`, `-a`    |                      |         | The application id to invoke (required)               |
| `--help`, `-h`      |                      |         | Print this help message                               |
| `--method`, `-m`    |                      |         | The method to invoke (required)                       |
| `--data`, `-d`      |                      |         | The JSON serialized data string (optional)            |
| `--data-file`, `-f` |                      |         | A file containing the JSON serialized data (optional) |
| `--verb`, `-v`      |                      | `POST`  | The HTTP verb to use                                  |
| `--unix-domain-socket`, `-u` |             |         | The path to the unix domain socket directory of the app's sidecar. Not available on Windows (optional) |

### Examples

```bash
# Invoke a sample method on target app with POST Verb
dapr invoke --app-id target --method sample --data '{"key":"value"}'

# Invoke a sample method on target app with GET Verb
dapr invoke --app-id target --method sample --verb GET
```
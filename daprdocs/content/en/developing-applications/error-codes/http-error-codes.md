---
type: docs
title: "Handling HTTP error codes"
linkTitle: "HTTP"
description: "Detailed reference of the Dapr HTTP error codes and how to handle them"
weight: 30
---

For HTTP calls made to Dapr runtime, when an error is encountered, an error JSON is returned in response body. The JSON contains an error code and an descriptive error message. 

```
{
    "errorCode": "ERR_STATE_GET",
    "message": "fail to get mykey from state store statestore: <error from the state store>"
}
```

A request for a state key that does not exist is not an error. Dapr returns status `204` and an empty body.

## Related

- [Error code reference list]({{% ref error-codes-reference.md %}})
- [Handling gRPC error codes]({{% ref grpc-error-codes.md %}})
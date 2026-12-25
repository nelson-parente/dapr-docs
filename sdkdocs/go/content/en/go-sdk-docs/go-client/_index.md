---
type: docs
title: "Getting started with the Dapr client Go SDK"
linkTitle: "Client"
weight: 20000
description: How to get up and running with the Dapr Go SDK
no_list: true
---

The Dapr client package allows you to interact with other Dapr applications from a Go application.

## Prerequisites

- [Dapr CLI]({{% ref install-dapr-cli.md %}}) installed
- Initialized [Dapr environment]({{% ref install-dapr-selfhost.md %}})
- [Go installed](https://golang.org/doc/install)


## Import the client package
```go
import "github.com/dapr/go-sdk/client"
```
## Error handling
Dapr errors are based on [gRPC's richer error model](https://cloud.google.com/apis/design/errors#error_model).
The following code shows an example of how you can parse and handle the error details:

```go
if err != nil {
    st := status.Convert(err)

    fmt.Printf("Code: %s\n", st.Code().String())
    fmt.Printf("Message: %s\n", st.Message())

    for _, detail := range st.Details() {
        switch t := detail.(type) {
        case *errdetails.ErrorInfo:
            // Handle ErrorInfo details
            fmt.Printf("ErrorInfo:\n- Domain: %s\n- Reason: %s\n- Metadata: %v\n", t.GetDomain(), t.GetReason(), t.GetMetadata())
        case *errdetails.BadRequest:
            // Handle BadRequest details
            fmt.Println("BadRequest:")
            for _, violation := range t.GetFieldViolations() {
                fmt.Printf("- Key: %s\n", violation.GetField())
                fmt.Printf("- The %q field was wrong: %s\n", violation.GetField(), violation.GetDescription())
            }
        case *errdetails.ResourceInfo:
            // Handle ResourceInfo details
            fmt.Printf("ResourceInfo:\n- Resource type: %s\n- Resource name: %s\n- Owner: %s\n- Description: %s\n",
                t.GetResourceType(), t.GetResourceName(), t.GetOwner(), t.GetDescription())
        case *errdetails.Help:
            // Handle ResourceInfo details
            fmt.Println("HelpInfo:")
            for _, link := range t.GetLinks() {
                fmt.Printf("- Url: %s\n", link.Url)
                fmt.Printf("- Description: %s\n", link.Description)
            }

        default:
            // Add cases for other types of details you expect
            fmt.Printf("Unhandled error detail type: %v\n", t)
        }
    }
}
```

## Building blocks

The Go SDK allows you to interface with all of the [Dapr building blocks]({{% ref building-blocks %}}).

### Service Invocation

To invoke a specific method on another service running with Dapr sidecar, the Dapr client Go SDK provides two options:

Invoke a service without data:
```go
resp, err := client.InvokeMethod(ctx, "app-id", "method-name", "post")
```

Invoke a service with data:
```go
content := &dapr.DataContent{
    ContentType: "application/json",
    Data:        []byte(`{ "id": "a123", "value": "demo", "valid": true }`),
}

resp, err = client.InvokeMethodWithContent(ctx, "app-id", "method-name", "post", content)
```

For a full guide on service invocation, visit [How-To: Invoke a service]({{% ref howto-invoke-discover-services.md %}}).

### Workflows

Workflows and their activities can be authored and managed using the Dapr Go SDK like so:

```go
import (
	"context"
	"fmt"
	"log"

	"github.com/dapr/durabletask-go/workflow"
	dapr "github.com/dapr/go-sdk/client"
)

func ExampleWorkflow(ctx *workflow.WorkflowContext) (any, error) {
	var output string
	input := "world"

	if err := ctx.CallActivity(ExampleActivity, workflow.WithActivityInput(input)).Await(&output); err != nil {
		return nil, err
	}

	// Print output - "hello world"
	fmt.Println(output)

	return nil, nil
}

func ExampleActivity(ctx workflow.ActivityContext) (any, error) {
	var input string
	if err := ctx.GetInput(&input); err != nil {
		return "", err
	}

	return fmt.Sprintf("hello %s", input), nil
}

func main() {
	r := workflow.NewRegistry()

	// Register the workflow
	r.AddWorkflow(ExampleWorkflow)

	// Register the activity
	r.AddActivity(ExampleActivity)

	client, err := dapr.NewWorkflowClient()
	if err != nil {
		log.Fatal(err)
	}

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()
	if err := client.StartWorker(ctx, r); err != nil {
		log.Fatal(err)
	}

	// Start a new workflow
	id, err := client.ScheduleWorkflow(ctx, "ExampleWorkflow")
	if err != nil {
		log.Fatal(err)
	}

	// Wait for the workflow to complete
	metadata, err := client.WaitForWorkflowCompletion(ctx, id)
	if err != nil {
		log.Fatal(err)
	}

	// Print workflow status post-completion
	fmt.Println(metadata.String())
}
```

#### Managing workflows

The workflow client returned by `dapr.NewWorkflowClient()` also exposes the
management operations: `SuspendWorkflow`, `ResumeWorkflow`, `TerminateWorkflow`,
`PurgeWorkflowState`, `RaiseEvent` and `FetchWorkflowMetadata`, plus the advanced
operations below.

##### Listing workflow instances

`ListInstanceIDs` returns the workflow instance IDs belonging to the app. Results
are paginated: the page size is an upper bound on how many IDs a page carries, and
you keep calling with the continuation token from the previous response until it
comes back `nil`.

```go
var token string
for {
	opts := []workflow.ListInstanceIDsOptions{
		workflow.WithListInstanceIDsPageSize(100),
	}
	if token != "" {
		opts = append(opts, workflow.WithListInstanceIDsContinuationToken(token))
	}

	resp, err := client.ListInstanceIDs(ctx, opts...)
	if err != nil {
		log.Fatal(err)
	}

	for _, id := range resp.InstanceIds {
		fmt.Println(id)
	}

	if resp.ContinuationToken == nil {
		break
	}
	token = *resp.ContinuationToken
}
```

This requires a state store with actor support that can list keys.

##### Reading a workflow's history

`GetInstanceHistory` returns the full execution history of an instance, which is
useful for auditing a run or for finding an event to rerun from.

```go
hist, err := client.GetInstanceHistory(ctx, id)
if err != nil {
	log.Fatal(err)
}

var rerunFrom uint32
for _, event := range hist.Events {
	if ts := event.GetTaskScheduled(); ts != nil {
		fmt.Printf("event %d scheduled activity %s\n", event.GetEventId(), ts.GetName())

		// History event IDs are int32 and some event types carry -1, while
		// RerunWorkflowFromEvent takes a uint32, so narrow before reusing it.
		if id := event.GetEventId(); id >= 0 {
			rerunFrom = uint32(id)
		}
	}
}
```

The call returns `NotFound` if the instance does not exist or its state has been
purged.

##### Rerunning a workflow from an event

`RerunWorkflowFromEvent` reruns ("rewinds") a completed workflow from one of its
history events into a **new** instance. The source instance is left untouched.

Activities that had not completed before the target event are executed again in
the new instance. See [Rerunning workflows]({{% ref "workflow-features-concepts.md#rerunning-workflows" %}})
for what is replayed, what is re-executed, and the limitations that apply to
every rerun.

```go
newID, err := client.RerunWorkflowFromEvent(ctx, id, eventID,
	workflow.WithRerunNewInstanceID("my-rerun"),
	workflow.WithRerunInput(newInput),
)
if err != nil {
	log.Fatal(err)
}

metadata, err := client.WaitForWorkflowCompletion(ctx, newID)
if err != nil {
	log.Fatal(err)
}
fmt.Println(metadata.String())
```

Go-specific notes:

- `eventID` is a `uint32` and is the event's own ID, not its index in the
  history slice.
- `WithRerunInput` replaces the input of the target event.
- `WithRerunNewChildInstanceID` sets the instance ID of the rerun child workflow.
- `WithRerunNewInstanceID` sets the new instance ID. If omitted, the runtime
  generates one.
- A request that breaks one of the [rerun limitations]({{% ref "workflow-features-concepts.md#rerun-limitations" %}})
  fails with `InvalidArgument`, `NotFound` (the source instance or event does
  not exist, or the event type cannot be rerun from) or `AlreadyExists` (the new
  instance ID is taken).

- For a more comprehensive guide on workflows visit these How-To guides:
  - [How-To: Author a workflow]({{% ref howto-author-workflow.md %}}).
  - [How-To: Manage a workflow]({{% ref howto-manage-workflow.md %}}).
- Visit the Go SDK Examples to jump into complete examples:
  - [Workflow Example](https://github.com/dapr/go-sdk/tree/main/examples/workflow)
  - [Workflow - Parallelised](https://github.com/dapr/go-sdk/tree/main/examples/workflow-parallel)

### State Management

For simple use-cases, Dapr client provides easy to use `Save`, `Get`, `Delete` methods:

```go
ctx := context.Background()
data := []byte("hello")
store := "my-store" // defined in the component YAML

// save state with the key key1, default options: strong, last-write
if err := client.SaveState(ctx, store, "key1", data, nil); err != nil {
    panic(err)
}

// get state for key key1
item, err := client.GetState(ctx, store, "key1", nil)
if err != nil {
    panic(err)
}
fmt.Printf("data [key:%s etag:%s]: %s", item.Key, item.Etag, string(item.Value))

// delete state for key key1
if err := client.DeleteState(ctx, store, "key1", nil); err != nil {
    panic(err)
}
```

For more granular control, the Dapr Go client exposes `SetStateItem` type, which can be use to gain more control over the state operations and allow for multiple items to be saved at once:

```go
item1 := &dapr.SetStateItem{
    Key:  "key1",
    Etag: &dapr.ETag{
        Value: "1",
    },
    Metadata: map[string]string{
        "created-on": time.Now().UTC().String(),
    },
    Value: []byte("hello"),
    Options: &dapr.StateOptions{
        Concurrency: dapr.StateConcurrencyLastWrite,
        Consistency: dapr.StateConsistencyStrong,
    },
}

item2 := &dapr.SetStateItem{
    Key:  "key2",
    Metadata: map[string]string{
        "created-on": time.Now().UTC().String(),
    },
    Value: []byte("hello again"),
}

item3 := &dapr.SetStateItem{
    Key:  "key3",
    Etag: &dapr.ETag{
	Value: "1",
    },
    Value: []byte("hello again"),
}

if err := client.SaveBulkState(ctx, store, item1, item2, item3); err != nil {
    panic(err)
}
```

Similarly, `GetBulkState` method provides a way to retrieve multiple state items in a single operation:

```go
keys := []string{"key1", "key2", "key3"}
items, err := client.GetBulkState(ctx, store, keys, nil,100)
```

And the `ExecuteStateTransaction` method to execute multiple upsert or delete operations transactionally.

```go
ops := make([]*dapr.StateOperation, 0)

op1 := &dapr.StateOperation{
    Type: dapr.StateOperationTypeUpsert,
    Item: &dapr.SetStateItem{
        Key:   "key1",
        Value: []byte(data),
    },
}
op2 := &dapr.StateOperation{
    Type: dapr.StateOperationTypeDelete,
    Item: &dapr.SetStateItem{
        Key:   "key2",
    },
}
ops = append(ops, op1, op2)
meta := map[string]string{}
err := testClient.ExecuteStateTransaction(ctx, store, meta, ops)
```

Retrieve, filter, and sort key/value data stored in your statestore using `QueryStateAlpha1`.

```go
// Define the query string
query := `{
	"filter": {
		"EQ": { "value.Id": "1" }
	},
	"sort": [
		{
			"key": "value.Balance",
			"order": "DESC"
		}
	]
}`

// Use the client to query the state
queryResponse, err := client.QueryStateAlpha1(ctx, "querystore", query, nil)
if err != nil {
	log.Fatal(err)
}

fmt.Printf("Got %d\n", len(queryResponse.Results))

for _, account := range queryResponse.Results {
	var data Account
	err := json.Unmarshal(account.Value, &data)
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("Account: %s has %f\n", data.ID, data.Balance)
}
```

> **Note:** Query state API is currently in alpha

For a full guide on state management, visit [How-To: Save & get state]({{% ref howto-get-save-state.md %}}).

### Publish Messages
To publish data onto a topic, the Dapr Go client provides a simple method:

```go
data := []byte(`{ "id": "a123", "value": "abcdefg", "valid": true }`)
if err := client.PublishEvent(ctx, "component-name", "topic-name", data); err != nil {
    panic(err)
}
```

To publish multiple messages at once, the `PublishEvents` method can be used:

```go
events := []interface{}{"event1", "event2", "event3"}
res := client.PublishEvents(ctx, "component-name", "topic-name", events)
if res.Error != nil {
    panic(res.Error)
}
```

For a full guide on pub/sub, visit [How-To: Publish & subscribe]({{% ref howto-publish-subscribe.md %}}).

### Workflow

You can create [workflows]({{% ref workflow-overview.md %}}) using the Go SDK. For example, start with a simple workflow activity:

```go
func TestActivity(ctx workflow.ActivityContext) (any, error) {
	var input int
	if err := ctx.GetInput(&input); err != nil {
		return "", err
	}

	// Do something here
	return "result", nil
}
```

Write a simple workflow function:

```go
func TestWorkflow(ctx *workflow.WorkflowContext) (any, error) {
	var input int
	if err := ctx.GetInput(&input); err != nil {
		return nil, err
	}
	var output string
	if err := ctx.CallActivity(TestActivity, workflow.WithActivityInput(input)).Await(&output); err != nil {
		return nil, err
	}
	if err := ctx.WaitForExternalEvent("testEvent", time.Second*60).Await(&output); err != nil {
		return nil, err
	}

	if err := ctx.CreateTimer(time.Second).Await(nil); err != nil {
		return nil, nil
	}
	return output, nil
}
```

To wait for the first of several tasks to complete, use `ctx.Select`. It returns the index of the task that completed first. For example, an approval gate waits for an `Approve` event, a `Reject` event or a timeout, whichever comes first:

```go
func ApprovalWorkflow(ctx *workflow.WorkflowContext) (any, error) {
	// A negative timeout waits for the event without a time limit
	approve := ctx.WaitForExternalEvent("Approve", -1)
	reject := ctx.WaitForExternalEvent("Reject", -1)
	timeout := ctx.CreateTimer(24 * time.Hour)

	winner, err := ctx.Select(approve, reject, timeout)
	if err != nil {
		return nil, err
	}

	switch winner {
	case 0:
		var approver string
		if err := approve.Await(&approver); err != nil {
			return nil, err
		}
		return "approved by " + approver, nil
	case 1:
		return "rejected", nil
	default:
		return "timed out", nil
	}
}
```

Without `Select`, a workflow has to poll each event with short `WaitForExternalEvent` timeouts, and every poll adds a timer and a history entry. `Select` itself adds no timers or history entries, so a workflow that waits at a gate does not grow its history. The tasks that lose stay pending, and you can await them or pass them to a later `Select`. When you select on the same event name in a loop, pass the pending task to the next `Select` instead of calling `WaitForExternalEvent` again for that name. `Select` needs Go SDK v1.16.0 or later, which uses durabletask-go v0.15.0 or later.

Then compose your application that will use the workflow you've created. [Refer to the How-To: Author workflows guide]({{% ref howto-author-workflow.md %}}) for a full walk-through. 

Try out the [Go SDK workflow example.](https://github.com/dapr/go-sdk/blob/main/examples/workflow)

### Jobs

The Dapr client Go SDK allows you to schedule, get, and delete jobs. Jobs enable you to schedule work to be executed at specific times or intervals.

#### Scheduling a Job

To schedule a new job, use the `ScheduleJob` method:

```go
import (
    dapr "github.com/dapr/go-sdk/client"
    "google.golang.org/protobuf/types/known/anypb"
    "google.golang.org/protobuf/types/known/wrapperspb"
)

// Create job data. The value must be a protobuf message.
data, err := anypb.New(wrapperspb.String("Hello, Job!"))
if err != nil {
    panic(err)
}

// Create a simple job using the builder pattern
job := dapr.NewJob("my-scheduled-job",
    dapr.WithJobData(data),
    dapr.WithJobDueTime("10s"), // Execute in 10 seconds
)

// Schedule the job
err = client.ScheduleJob(ctx, job)
if err != nil {
    panic(err)
}
```

#### Job with Schedule and Repeats

You can create recurring jobs using the `Schedule` field with cron expressions:

```go
job := dapr.NewJob("recurring-job",
    dapr.WithJobData(data),
    dapr.WithJobSchedule("0 0 9 * * *"), // Run at 9 AM every day. The first field is the seconds.
    dapr.WithJobRepeats(10),            // Repeat 10 times
    dapr.WithJobTTL("240h"),            // Job expires after 10 days
)

err = client.ScheduleJob(ctx, job)
```

#### Job with Failure Policy

Configure how jobs should handle failures using failure policies:

```go
// Constant retry policy with max retries and interval
job := dapr.NewJob("resilient-job",
    dapr.WithJobData(data),
    dapr.WithJobDueTime("2024-01-01T10:00:00Z"),
    dapr.WithJobConstantFailurePolicy(),
    dapr.WithJobConstantFailurePolicyMaxRetries(3),
    dapr.WithJobConstantFailurePolicyInterval(30*time.Second),
)

err = client.ScheduleJob(ctx, job)
```

For jobs that should not be retried on failure, use the drop policy:

```go
job := dapr.NewJob("one-shot-job",
    dapr.WithJobData(data),
    dapr.WithJobDueTime("2024-01-01T10:00:00Z"),
    dapr.WithJobDropFailurePolicy(),
)

err = client.ScheduleJob(ctx, job)
```

#### Getting a Job

To get information about a scheduled job:

```go
job, err := client.GetJob(ctx, "my-scheduled-job")
if err != nil {
    panic(err)
}

fmt.Printf("Job: %s, Schedule: %s, Repeats: %d\n",
    job.Name, *job.Schedule, *job.Repeats)
```

#### Deleting a Job

To cancel a scheduled job:

```go
err = client.DeleteJob(ctx, "my-scheduled-job")
if err != nil {
    panic(err)
}
```

For a full guide on jobs, visit [How-To: Schedule and manage jobs]({{< ref howto-schedule-and-handle-triggered-jobs.md >}}).

### Output Bindings


The Dapr Go client SDK provides two methods to invoke an operation on a Dapr-defined binding. Dapr supports input, output, and bidirectional bindings.

For simple, output-only binding:

```go
in := &dapr.InvokeBindingRequest{ Name: "binding-name", Operation: "operation-name" }
err = client.InvokeOutputBinding(ctx, in)
```

To invoke method with content and metadata:

```go
in := &dapr.InvokeBindingRequest{
    Name:      "binding-name",
    Operation: "operation-name",
    Data: []byte("hello"),
    Metadata: map[string]string{"k1": "v1", "k2": "v2"},
}

out, err := client.InvokeBinding(ctx, in)
```

For a full guide on output bindings, visit [How-To: Use bindings]({{% ref howto-bindings.md %}}).

### Actors

Use the Dapr Go client SDK to write actors.

```go
package main

import (
	"context"
	"log"
	"net/http"

	"github.com/dapr/go-sdk/actor"
	daprd "github.com/dapr/go-sdk/service/http"
)

// MyActor represents an example actor type.
type MyActor struct {
	actor.ServerImplBaseCtx
}

// Type returns the actor type that the app registers with Dapr.
func (a *MyActor) Type() string {
	return "myActorType"
}

// MyActorMethod is a method that can be invoked on MyActor.
func (a *MyActor) MyActorMethod(ctx context.Context, req string) (string, error) {
	log.Printf("Received message: %s", req)
	// Save the message in the actor state
	if err := a.GetStateManager().Set(ctx, "data", req); err != nil {
		return "", err
	}
	return "Hello from MyActor!", nil
}

func main() {
	// Register the actor type and start the app server
	s := daprd.NewService(":8080")
	s.RegisterActorImplFactoryContext(func() actor.ServerContext { return &MyActor{} })
	if err := s.Start(); err != nil && err != http.ErrServerClosed {
		log.Fatalf("error: %v", err)
	}
}
```

Run this app with a Dapr sidecar that uses `--app-port 8080`. The state store must be [enabled for actors]({{% ref "actors-overview.md#state" %}}). Then invoke the actor method from a client:

```go
package main

import (
	"context"
	"log"

	dapr "github.com/dapr/go-sdk/client"
)

func main() {
	// Create a Dapr client
	daprClient, err := dapr.NewClient()
	if err != nil {
		log.Fatal("Error creating Dapr client: ", err)
	}
	defer daprClient.Close()

	// Invoke a method on the actor with the ID "myactor". The data is JSON.
	resp, err := daprClient.InvokeActor(context.Background(), &dapr.InvokeActorRequest{
		ActorType: "myActorType",
		ActorID:   "myactor",
		Method:    "MyActorMethod",
		Data:      []byte(`"Hello from client!"`),
	})
	if err != nil {
		log.Fatal("Error invoking actor method: ", err)
	}

	log.Printf("Response from actor: %s", resp.Data)
}
```

For a full guide on actors, visit [the Actors building block documentation]({{% ref actors %}}).

#### Host actors over gRPC (Alpha)

From Go SDK v1.16.0, the app can host actors over gRPC instead of an HTTP callback server. `SubscribeActorEvents` registers the actor types of the actor runtime with the Dapr sidecar and receives actor method invocations, reminders, timers and deactivations on one bidirectional stream (`SubscribeActorEventsAlpha1`). It reconnects and registers the actor types again when the stream fails. Use it when the app should not expose HTTP endpoints for actor callbacks. If the sidecar has an app port, run it with `--app-protocol grpc`: the sidecar rejects the stream when the app channel is HTTP.

```go
// MyActor embeds actor.ServerImplBaseCtx and implements Type().
// Register the actor types on the actor runtime, as for HTTP hosting.
rt := runtime.GetActorRuntimeInstanceContext()
rt.RegisterActorFactory(func() actor.ServerContext { return &MyActor{} })

// Receive the actor callbacks over the actor event stream.
stop, err := daprClient.SubscribeActorEvents(ctx, rt, client.ActorEventSubscriptionOptions{
	ActorIdleTimeout: time.Hour,
})
if err != nil {
	log.Fatal("Error subscribing to actor events: ", err)
}
defer stop()
```

Learn more in [Actor app-initiated gRPC event streams]({{% ref actors-app-initiated-streams.md %}}), and try the [Go SDK gRPC actor example](https://github.com/dapr/go-sdk/tree/main/examples/actor-grpc).

### Secret Management

The Dapr client also provides access to the runtime secrets that can be backed by any number of secrete stores (e.g. Kubernetes Secrets, HashiCorp Vault, or Azure KeyVault):

```go
opt := map[string]string{
    "version": "2",
}

secret, err := client.GetSecret(ctx, "store-name", "secret-name", opt)
```

### Authentication

By default, Dapr relies on the network boundary to limit access to its API. If however the target Dapr API is configured with token-based authentication, users can configure the Go Dapr client with that token in two ways:

**Environment Variable**

If the DAPR_API_TOKEN environment variable is defined, Dapr will automatically use it to augment its Dapr API invocations to ensure authentication.

**Explicit Method**

In addition, users can also set the API token explicitly on any Dapr client instance. This approach is helpful in cases when the user code needs to create multiple clients for different Dapr API endpoints.

```go
func main() {
    client, err := dapr.NewClient()
    if err != nil {
        panic(err)
    }
    defer client.Close()
    client.WithAuthToken("your-Dapr-API-token-here")
}
```


For a full guide on secrets, visit [How-To: Retrieve secrets]({{% ref howto-secrets.md %}}).

### Distributed Lock

The Dapr client provides mutually exclusive access to a resource using a lock. With a lock, you can:

- Provide access to a database row, table, or an entire database
- Lock reading messages from a queue in a sequential manner

```go
package main

import (
    "context"
    "fmt"

    dapr "github.com/dapr/go-sdk/client"
)

func main() {
    ctx := context.Background()

    client, err := dapr.NewClient()
    if err != nil {
        panic(err)
    }
    defer client.Close()

    resp, err := client.TryLockAlpha1(ctx, "lockstore", &dapr.LockRequest{
			LockOwner:         "random_id_abc123",
			ResourceID:      "my_file_name",
			ExpiryInSeconds: 60,
		})
    if err != nil {
        panic(err)
    }

    fmt.Println(resp.Success)
}
```

For a full guide on distributed lock, visit [How-To: Use a lock]({{% ref howto-use-distributed-lock.md %}}).

### Configuration

With the Dapr client Go SDK, you can consume configuration items that are returned as read-only key/value pairs, and subscribe to configuration item changes.

#### Config Get

```go
	items, err := client.GetConfigurationItem(ctx, "example-config", "mykey")
	if err != nil {
		panic(err)
	}
	fmt.Printf("get config = %s\n", (*items).Value)
```

#### Config Subscribe

```go
go func() {
	if _, err := client.SubscribeConfigurationItems(ctx, "example-config", []string{"mySubscribeKey1", "mySubscribeKey2", "mySubscribeKey3"}, func(id string, items map[string]*dapr.ConfigurationItem) {
		for k, v := range items {
			fmt.Printf("get updated config key = %s, value = %s \n", k, v.Value)
		}
		subscribeID = id
	}); err != nil {
		panic(err)
	}
}()
```

For a full guide on configuration, visit [How-To: Manage configuration from a store]({{% ref howto-manage-configuration.md %}}).

### Cryptography

With the Dapr client Go SDK, you can use the high-level `Encrypt` and `Decrypt` cryptography APIs to encrypt and decrypt files while working on a stream of data.

To encrypt:

```go
// Encrypt the data using Dapr
out, err := client.Encrypt(context.Background(), rf, dapr.EncryptOptions{
	// These are the 3 required parameters
	ComponentName: "mycryptocomponent",
	KeyName:        "mykey",
	KeyWrapAlgorithm: "RSA",
})
if err != nil {
	panic(err)
}
```

To decrypt:

```go
// Decrypt the data using Dapr
out, err := client.Decrypt(context.Background(), rf, dapr.DecryptOptions{
	// Only required option is the component name
	ComponentName: "mycryptocomponent",
})
```

For a full guide on cryptography, visit [How-To: Use the cryptography APIs]({{% ref howto-cryptography.md %}}).

## Related links
[Go SDK Examples](https://github.com/dapr/go-sdk/tree/main/examples)

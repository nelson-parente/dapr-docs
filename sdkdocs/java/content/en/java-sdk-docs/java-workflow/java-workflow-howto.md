---
type: docs
title: "How to: Author and manage Dapr Workflow in the Java SDK"
linkTitle: "How to: Author and manage workflows"
weight: 20000
description: How to get up and running with workflows using the Dapr Java SDK
---

Let's create a Dapr workflow and invoke it using the console. With the [provided workflow example](https://github.com/dapr/java-sdk/tree/master/examples/src/main/java/io/dapr/examples/workflows), you will:

- Execute the workflow instance using the [Java workflow worker](https://github.com/dapr/java-sdk/blob/master/examples/src/main/java/io/dapr/examples/workflows/chain/DemoChainWorker.java)
- Utilize the Java workflow client and API calls to [start a workflow instance and wait for its result](https://github.com/dapr/java-sdk/blob/master/examples/src/main/java/io/dapr/examples/workflows/chain/DemoChainClient.java)

This example uses the default configuration from `dapr init` in [self-hosted mode](https://github.com/dapr/cli#install-dapr-on-your-local-machine-self-hosted).

## Prerequisites

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- Java JDK 17 (or greater):
  - [Oracle JDK](https://www.oracle.com/java/technologies/downloads), or
  - OpenJDK
- [Apache Maven](https://maven.apache.org/install.html), version 3.x.
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->
- Verify you're using the latest proto bindings

## Set up the environment

Clone the Java SDK repo and navigate into it.

```bash
git clone https://github.com/dapr/java-sdk.git
cd java-sdk
```

Run the following command to install the requirements for running this workflow sample with the Dapr Java SDK.

```bash
mvn clean install
```

From the Java SDK root directory, navigate to the Dapr Workflow example.

```bash
cd examples
```

## Run the `DemoChainWorker`

The `DemoChainWorker` class registers an implementation of `DemoChainWorkflow` in Dapr's workflow runtime engine. In the `DemoChainWorker.java` file, you can find the `DemoChainWorker` class and the `main` method:

```java
public class DemoChainWorker {

  public static void main(String[] args) throws Exception {
    // Register the Workflow with the builder.
    WorkflowRuntimeBuilder builder = new WorkflowRuntimeBuilder().registerWorkflow(DemoChainWorkflow.class);
    builder.registerActivity(ToUpperCaseActivity.class);

    // Build and then start the workflow runtime pulling and executing tasks
    WorkflowRuntime runtime = builder.build();
    System.out.println("Start workflow runtime");
    runtime.start();
  }
}
```

In the code above:
- `registerWorkflow()` registers `DemoChainWorkflow` as a workflow in the Dapr Workflow runtime. `registerActivity()` registers the activity that the workflow calls.
- `runtime.start()` starts the engine within the Dapr Workflow runtime.

In the terminal, execute the following command to kick off the `DemoChainWorker`:

```sh
dapr run --app-id chainingworker --resources-path ./components/workflows --dapr-grpc-port 50001 -- java -jar target/dapr-java-sdk-examples-exec.jar io.dapr.examples.workflows.chain.DemoChainWorker
```

**Expected output**

```
You're up and running! Both Dapr and your app logs will appear here.

...

== APP == Start workflow runtime
== APP == INFO: Durable Task worker is connecting to sidecar at 127.0.0.1:50001.
```

## Run the `DemoChainClient`

The `DemoChainClient` starts an instance of the workflow that has been registered with Dapr.

```java
public class DemoChainClient {

  // ...
  public static void main(String[] args) {
    try (DaprWorkflowClient client = new DaprWorkflowClient()) {
      String instanceId = client.scheduleNewWorkflow(DemoChainWorkflow.class);

      System.out.printf("Started a new chaining model workflow with instance ID: %s%n", instanceId);
      WorkflowState workflowState =
          client.waitForWorkflowCompletion(instanceId, null, true);

      String result = workflowState.readOutputAs(String.class);
      System.out.printf("workflow instance with ID: %s completed with result: %s%n", instanceId, result);
    } catch (TimeoutException | InterruptedException e) {
      throw new RuntimeException(e);
    }
  }
}
```

In a second terminal window, start the workflow by running the following command:

```sh
java -jar target/dapr-java-sdk-examples-exec.jar io.dapr.examples.workflows.chain.DemoChainClient
```

**Expected output**

```
Started a new chaining model workflow with instance ID: 69055790-e943-4da2-810f-0e504f7bd600
workflow instance with ID: 69055790-e943-4da2-810f-0e504f7bd600 completed with result: TOKYO, LONDON, SEATTLE
```

## What happened?

1. When you ran `dapr run`, the workflow worker registered the workflow (`DemoChainWorkflow`) and its activity (`ToUpperCaseActivity`) to the Dapr Workflow engine.
1. When you ran `java`, the workflow client started a workflow instance. You can follow along with the output in the terminal where you ran `dapr run`.
   1. The workflow calls `ToUpperCaseActivity` three times, one call after the other: for `Tokyo`, `London` and `Seattle`.
   1. The workflow completes with the three results joined in one string.
   1. The workflow client gets the result, prints it, and exits.

For more workflow patterns, see the [workflow examples](https://github.com/dapr/java-sdk/tree/master/examples/src/main/java/io/dapr/examples/workflows).

## Next steps
- [Learn more about Dapr workflow]({{% ref workflow-overview.md %}})
- [Workflow API reference]({{% ref workflow_api.md %}})

## Advanced features

### Task Execution Keys

Task execution keys are unique identifiers generated by the durabletask-java library. They are stored in the `WorkflowActivityContext` and can be used to track and manage the execution of workflow activities. They are particularly useful for:

1. **Idempotency**: Ensuring activities are not executed multiple times for the same task
2. **State Management**: Tracking the state of activity execution
3. **Error Handling**: Managing retries and failures in a controlled manner

Here's an example of how to use task execution keys in your workflow activities:

```java
public class TaskExecutionKeyActivity implements WorkflowActivity {
  @Override
  public Object run(WorkflowActivityContext ctx) {
    // Get the task execution key for this activity
    String taskExecutionKey = ctx.getTaskExecutionId();
    
    // Use the key to implement idempotency or state management
    // For example, check if this task has already been executed
    if (isTaskAlreadyExecuted(taskExecutionKey)) {
      return getPreviousResult(taskExecutionKey);
    }
    
    // Execute the activity logic
    Object result = executeActivityLogic();
    
    // Store the result with the task execution key
    storeResult(taskExecutionKey, result);
    
    return result;
  }
}
```

### Stateful workflow history

From Dapr 1.19, the workflow worker keeps the history of each workflow instance in memory, so the Dapr sidecar sends only the new events on each turn. This is on by default. To turn it off, for example when worker memory is limited, call `withStatefulHistoryDisabled(true)` on the `WorkflowRuntimeBuilder`:

```java
WorkflowRuntime runtime = new WorkflowRuntimeBuilder()
    .registerWorkflow(DemoChainWorkflow.class)
    .withStatefulHistoryDisabled(true)
    .build();
```

The builder also has `withHistoryCacheTtl`, `withHistoryCacheMaxInstances` and `withHistoryCacheMaxBytes` methods to tune the history cache. Learn more in [Stateful workflow client]({{% ref workflow-stateful-client.md %}}).

### Handling duplicate workflow instance IDs

From Dapr 1.19, `DaprWorkflowClient.scheduleNewWorkflow` throws `WorkflowInstanceAlreadyExistsException` when the runtime rejects an instance ID because a workflow instance with that ID already exists.

Which existing instances cause the rejection depends on `NewWorkflowOptions.setEnforceUniqueInstanceId(boolean)`:

- By default (the option disabled), the runtime only rejects an instance ID that belongs to an **active** instance. Scheduling with the instance ID of a workflow that already reached a terminal state (completed, failed, or terminated) succeeds and re-runs the workflow with fresh state.
- When the option is enabled, the runtime rejects the instance ID if an instance with that ID exists in **any** status, including terminal ones. The existing instance is left untouched.

```java
NewWorkflowOptions options = new NewWorkflowOptions()
    .setInstanceId("order-123")
    .setInput("input data")
    .setEnforceUniqueInstanceId(true);

try {
  client.scheduleNewWorkflow(DemoChainWorkflow.class, options);
} catch (WorkflowInstanceAlreadyExistsException e) {
  System.out.printf("Workflow instance already exists: %s%n", e.getInstanceId());
}
```

### List, inspect and rerun workflow instances

From Dapr 1.19, `DaprWorkflowClient` can list the workflow instance IDs of the app, read the history of an instance, and rerun a finished instance from one of its history events. Use them to find instances without storing their IDs yourself, to see where a failed instance stopped, and to retry it from that step with a new input instead of from the start.

```java
// List the first page of instance IDs, up to 100 per page.
// Pass page.getContinuationToken() to listInstanceIds to read the next page.
WorkflowInstancePage page = client.listInstanceIds(null, 100);
for (String id : page.getInstanceIds()) {
  System.out.println(id);
}

// Read the full history of an instance
List<WorkflowHistoryEvent> history = client.getInstanceHistory(instanceId);
for (WorkflowHistoryEvent event : history) {
  System.out.printf("eventId=%d type=%s%n", event.getEventId(), event.getEventType());
}

// Rerun from the first scheduled activity, with a new input
int eventId = history.stream()
    .filter(event -> event.getEventType() == WorkflowHistoryEventType.TASK_SCHEDULED)
    .mapToInt(WorkflowHistoryEvent::getEventId)
    .findFirst()
    .orElseThrow();
String newInstanceId = client.rerunWorkflowFromEvent(instanceId, eventId,
    new RerunWorkflowFromEventOptions().setInput("new input").setOverwriteInput(true));
```

`rerunWorkflowFromEvent` creates a new workflow instance, returns its ID, and leaves the source instance unchanged. The source instance must be in a terminal state and must not be a child workflow. The event must be the scheduling of an activity, the creation of a timer or the creation of a child workflow. To replace the input, call `setOverwriteInput(true)` together with `setInput`. To choose the ID of the new instance, call `setNewInstanceId`.

For a runnable version, see the [workflow management example](https://github.com/dapr/java-sdk/tree/master/examples/src/main/java/io/dapr/examples/workflows/management).

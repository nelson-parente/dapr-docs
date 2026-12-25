---
type: docs
title: "Quickstart: State Management"
linkTitle: "State Management"
weight: 74
description: "Get started with Dapr's State Management building block"
---

Let's take a look at Dapr's [State Management building block]({{% ref state-management %}}). In this Quickstart, you will save, get, and delete state using a Redis state store by either:
- [Running all applications simultaneously with the Multi-App Run template file]({{% ref "#run-using-multi-app-run" %}}), or
- [Running a single application at a time]({{% ref "#run-one-application-at-a-time" %}})

<img src="/images/state-management-quickstart.png" width=1000 style="padding-bottom:15px;">

While this sample uses Redis, you can swap it out for any one of the [supported state stores]({{% ref supported-state-stores.md %}}). 

## Run using Multi-App Run

Select your preferred language-specific Dapr SDK before proceeding with the Quickstart.

{{< tabpane text=true >}}
 <!-- Python -->
{{% tab "Python" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- [Python 3.11 or later installed](https://www.python.org/downloads/).
- [uv](https://docs.astral.sh/uv/getting-started/installation/), the Python package manager that the sample uses.
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/python/sdk).

```bash
git clone --depth 1 https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `python/sdk` directory. The `dapr.yaml` file is in this directory.

```bash
cd state_management/python/sdk
```

Install the dependencies:

```bash
uv sync
```

Run the `order-processor` service alongside a Dapr sidecar using [Multi-App Run]({{% ref multi-app-dapr-run %}}).

```bash
uv run dapr run -f .
```

The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```python
with DaprClient() as client:

    # Save state into the state store
    client.save_state(DAPR_STORE_NAME, orderId, str(order))
    logging.info('Saving Order: %s', order)

    # Get state from the state store
    result = client.get_state(DAPR_STORE_NAME, orderId)
    logging.info('Result after get: ' + str(result.data))

    # Delete state from the state store
    client.delete_state(store_name=DAPR_STORE_NAME, key=orderId)
    logging.info('Deleting Order: %s', order)
```

### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
== APP - order-processor == INFO:root:Saving Order: {'orderId': '1'}
== APP - order-processor == INFO:root:Result after get: b"{'orderId': '1'}"
== APP - order-processor == INFO:root:Deleting Order: {'orderId': '1'}
== APP - order-processor == INFO:root:Saving Order: {'orderId': '2'}
== APP - order-processor == INFO:root:Result after get: b"{'orderId': '2'}"
== APP - order-processor == INFO:root:Deleting Order: {'orderId': '2'}
== APP - order-processor == INFO:root:Saving Order: {'orderId': '3'}
== APP - order-processor == INFO:root:Result after get: b"{'orderId': '3'}"
== APP - order-processor == INFO:root:Deleting Order: {'orderId': '3'}
== APP - order-processor == INFO:root:Saving Order: {'orderId': '4'}
== APP - order-processor == INFO:root:Result after get: b"{'orderId': '4'}"
== APP - order-processor == INFO:root:Deleting Order: {'orderId': '4'}
```

##### `dapr.yaml` Multi-App Run template file

When you run `dapr init`, Dapr creates a default [Multi-App Run template file]({{% ref multi-app-dapr-run %}}) named `dapr.yaml`. Running `dapr run -f` starts all applications in your project. In this sample, the `dapr.yaml` file contains the following:

```yml
version: 1
common:
  resourcesPath: ../../resources/
apps:
  - appID: order-processor
    appDirPath: ./order-processor/
    command: ["uv", "run", "python", "app.py"]
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr also creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `DAPR_STORE_NAME` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

 <!-- JavaScript -->
{{% tab "JavaScript" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- [Latest Node.js installed](https://nodejs.org/download/).
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/javascript/sdk).

```bash
git clone https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `order-processor` directory.

```bash
cd state_management/javascript/sdk/order-processor
```

Install the dependencies:

```bash
npm install
```

Go back to the `sdk` directory, which contains the `dapr.yaml` file, and run the `order-processor` service alongside a Dapr sidecar.

```bash
cd ..
dapr run -f .
```

The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```js
const client = new DaprClient()

const state = [{ key: order.orderId, value: order }]

// Save state into a state store
await client.state.save(DAPR_STATE_STORE_NAME, state)
console.log("Saving Order: ", order)

// Get state from a state store
const savedOrder = await client.state.get(DAPR_STATE_STORE_NAME, order.orderId)
console.log("Getting Order: ", savedOrder)

// Delete state from the state store
await client.state.delete(DAPR_STATE_STORE_NAME, order.orderId)
console.log("Deleting Order: ", order)
```
### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
== APP - order-processor == > order-processor@1.0.0 start
== APP - order-processor == > node index.js
== APP - order-processor == Saving Order:  { orderId: 1 }
== APP - order-processor == Saving Order:  { orderId: 2 }
== APP - order-processor == Saving Order:  { orderId: 3 }
== APP - order-processor == Saving Order:  { orderId: 4 }
== APP - order-processor == Saving Order:  { orderId: 5 }
== APP - order-processor == Getting Order:  { orderId: 1 }
== APP - order-processor == Deleting Order:  { orderId: 1 }
== APP - order-processor == Getting Order:  { orderId: 2 }
== APP - order-processor == Deleting Order:  { orderId: 2 }
== APP - order-processor == Getting Order:  { orderId: 3 }
== APP - order-processor == Deleting Order:  { orderId: 3 }
== APP - order-processor == Getting Order:  { orderId: 4 }
== APP - order-processor == Deleting Order:  { orderId: 4 }
== APP - order-processor == Getting Order:  { orderId: 5 }
== APP - order-processor == Deleting Order:  { orderId: 5 }
```

##### `dapr.yaml` Multi-App Run template file

When you run `dapr init`, Dapr creates a default Multi-App Run template file named `dapr.yaml`. Running `dapr run -f` starts all applications in your project. In this sample, the `dapr.yaml` file contains the following:

```yml
version: 1
common:
  resourcesPath: ../../resources/
apps:
  - appID: order-processor
    appDirPath: ./order-processor/
    command: ["npm", "run", "start"]
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `DAPR_STATE_STORE_NAME` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

 <!-- .NET -->
{{% tab ".NET" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) installed. The sample targets `net10.0`, so earlier SDKs cannot build it.

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/csharp/sdk).

```bash
git clone https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `order-processor` directory.

```bash
cd state_management/csharp/sdk/order-processor
```

Install the dependencies:

```bash
dotnet restore
dotnet build
```

Go back to the `sdk` directory, which contains the `dapr.yaml` file, and run the `order-processor` service alongside a Dapr sidecar.

```bash
cd ..
dapr run -f .
```

The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```cs
// IStateStore.cs connects the IStateStore interface to the state store
[StateStore(State.Constants.DAPR_STORE_NAME)]
public partial interface IStateStore : IDaprStateStoreClient;

// Program.cs
var stateStore = app.Services.GetRequiredService<IStateStore>();

// Save state into the state store
await stateStore.SaveStateAsync(order.OrderId.ToString(), order);
Console.WriteLine("Saving Order: " + order);

// Get state from the state store
var result = await stateStore.GetStateAsync<Order>(order.OrderId.ToString());
Console.WriteLine("Getting Order: " + JsonSerializer.Serialize(result));

// Delete state from the state store
await stateStore.DeleteStateAsync(order.OrderId.ToString());
Console.WriteLine("Deleting Order: " + order);
```
### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
== APP - order-processor == Saving Order: Order { OrderId = 1 }
== APP - order-processor == Getting Order: {"orderId":1}
== APP - order-processor == Deleting Order: Order { OrderId = 1 }
== APP - order-processor == Saving Order: Order { OrderId = 2 }
== APP - order-processor == Getting Order: {"orderId":2}
== APP - order-processor == Deleting Order: Order { OrderId = 2 }
== APP - order-processor == Saving Order: Order { OrderId = 3 }
== APP - order-processor == Getting Order: {"orderId":3}
== APP - order-processor == Deleting Order: Order { OrderId = 3 }
== APP - order-processor == Saving Order: Order { OrderId = 4 }
== APP - order-processor == Getting Order: {"orderId":4}
== APP - order-processor == Deleting Order: Order { OrderId = 4 }
== APP - order-processor == Saving Order: Order { OrderId = 5 }
== APP - order-processor == Getting Order: {"orderId":5}
== APP - order-processor == Deleting Order: Order { OrderId = 5 }
```

##### `dapr.yaml` Multi-App Run template file

When you run `dapr init`, Dapr creates a default Multi-App Run template file named `dapr.yaml`. Running `dapr run -f` starts all applications in your project. In this sample, the `dapr.yaml` file contains the following:

```yml
version: 1
common:
  resourcesPath: ../../resources/
apps:
  - appID: order-processor
    appDirPath: ./order-processor/
    command: ["dotnet", "run"]
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `DAPR_STORE_NAME` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

 <!-- Java -->
{{% tab "Java" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- Java JDK 17 (or greater):
  - [Oracle JDK](https://www.oracle.com/java/technologies/downloads), or
  - OpenJDK
- [Apache Maven](https://maven.apache.org/install.html), version 3.x.
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/java/sdk).

```bash
git clone https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `order-processor` directory.

```bash
cd state_management/java/sdk/order-processor
```

Install the dependencies:

```bash
mvn clean install
```

Go back to the `sdk` directory, which contains the `dapr.yaml` file, and run the `order-processor` service alongside a Dapr sidecar.

```bash
cd ..
dapr run -f .
```

The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```java
try (DaprClient client = new DaprClientBuilder().build()) {
  for (int i = 1; i <= 10; i++) {
    int orderId = i;
    Order order = new Order();
    order.setOrderId(orderId);

    // Save state into the state store
    client.saveState(DAPR_STATE_STORE, String.valueOf(orderId), order).block();
    System.out.println("Saving Order: " + order.getOrderId());

    // Get state from the state store
    State<Order> response = client.getState(DAPR_STATE_STORE, String.valueOf(orderId), Order.class).block();
    System.out.println("Getting Order: " + response.getValue().getOrderId());

    // Delete state from the state store
    client.deleteState(DAPR_STATE_STORE, String.valueOf(orderId)).block();
    System.out.println("Deleting Order: " + orderId);
    TimeUnit.MILLISECONDS.sleep(1000);
  }
```
### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
== APP - order-processor == Saving Order: 1
== APP - order-processor == Getting Order: 1
== APP - order-processor == Deleting Order: 1
== APP - order-processor == Saving Order: 2
== APP - order-processor == Getting Order: 2
== APP - order-processor == Deleting Order: 2
== APP - order-processor == Saving Order: 3
== APP - order-processor == Getting Order: 3
== APP - order-processor == Deleting Order: 3
== APP - order-processor == Saving Order: 4
== APP - order-processor == Getting Order: 4
== APP - order-processor == Deleting Order: 4
```

##### `dapr.yaml` Multi-App Run template file

When you run `dapr init`, Dapr creates a default Multi-App Run template file named `dapr.yaml`. Running `dapr run -f` starts all applications in your project. In this sample, the `dapr.yaml` file contains the following:

```yml
version: 1
common:
  resourcesPath: ../../resources/
apps:
  - appID: order-processor
    appDirPath: ./order-processor/
    command: ["java", "-jar", "target/OrderProcessingService-0.0.1-SNAPSHOT.jar"]
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this Quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `DAPR_STATE_STORE` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

 <!-- Go -->
{{% tab "Go" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- [Latest version of Go](https://go.dev/dl/).
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/go/sdk).

```bash
git clone https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `order-processor` directory.

```bash
cd state_management/go/sdk/order-processor
```

Install the dependencies:

```bash
go build .
```

Go back to the `sdk` directory, which contains the `dapr.yaml` file, and run the `order-processor` service alongside a Dapr sidecar.

```bash
cd ..
dapr run -f .
```

The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```go
  client, err := dapr.NewClient()

  // Save state into the state store
  _ = client.SaveState(ctx, STATE_STORE_NAME, strconv.Itoa(orderId), []byte(order), nil)
  log.Print("Saving Order: " + string(order))

  // Get state from the state store
  result, _ := client.GetState(ctx, STATE_STORE_NAME, strconv.Itoa(orderId), nil)
  fmt.Println("Getting Order: " + string(result.Value))

  // Delete state from the state store
  _ = client.DeleteState(ctx, STATE_STORE_NAME, strconv.Itoa(orderId), nil)
  log.Print("Deleting Order: " + string(order))
```

### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
== APP - order-processor == dapr client initializing for: 127.0.0.1:53689
== APP - order-processor == 2022/04/01 09:16:03 Saving Order: {"orderId":1}
== APP - order-processor == Getting Order: {"orderId":1}
== APP - order-processor == 2022/04/01 09:16:03 Deleting Order: {"orderId":1}
== APP - order-processor == 2022/04/01 09:16:03 Saving Order: {"orderId":2}
== APP - order-processor == Getting Order: {"orderId":2}
== APP - order-processor == 2022/04/01 09:16:03 Deleting Order: {"orderId":2}
== APP - order-processor == 2022/04/01 09:16:03 Saving Order: {"orderId":3}
== APP - order-processor == Getting Order: {"orderId":3}
== APP - order-processor == 2022/04/01 09:16:03 Deleting Order: {"orderId":3}
== APP - order-processor == 2022/04/01 09:16:03 Saving Order: {"orderId":4}
== APP - order-processor == Getting Order: {"orderId":4}
== APP - order-processor == 2022/04/01 09:16:03 Deleting Order: {"orderId":4}
== APP - order-processor == 2022/04/01 09:16:03 Saving Order: {"orderId":5}
== APP - order-processor == Getting Order: {"orderId":5}
== APP - order-processor == 2022/04/01 09:16:03 Deleting Order: {"orderId":5}
```

##### `dapr.yaml` Multi-App Run template file

When you run `dapr init`, Dapr creates a default Multi-App Run template file named `dapr.yaml`. Running `dapr run -f` starts all applications in your project. In this sample, the `dapr.yaml` file contains the following:

```yml
version: 1
common:
  resourcesPath: ../../resources/
apps:
  - appID: order-processor
    appDirPath: ./order-processor/
    command: ["go", "run", "."]
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this Quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `STATE_STORE_NAME` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

{{< /tabpane >}}


## Run one application at a time

Select your preferred language-specific Dapr SDK before proceeding with the Quickstart.

{{< tabpane text=true >}}
 <!-- Python -->
{{% tab "Python" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- [Python 3.11 or later installed](https://www.python.org/downloads/).
- [uv](https://docs.astral.sh/uv/getting-started/installation/), the Python package manager that the sample uses.
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/python/sdk).

```bash
git clone --depth 1 https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `order-processor` directory.

```bash
cd state_management/python/sdk/order-processor
```

Install the dependencies:

```bash
uv sync
```

Run the `order-processor` service alongside a Dapr sidecar.

```bash
dapr run --app-id order-processor --resources-path ../../../resources/ -- uv run python app.py
```


The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```python
with DaprClient() as client:

    # Save state into the state store
    client.save_state(DAPR_STORE_NAME, orderId, str(order))
    logging.info('Saving Order: %s', order)

    # Get state from the state store
    result = client.get_state(DAPR_STORE_NAME, orderId)
    logging.info('Result after get: ' + str(result.data))

    # Delete state from the state store
    client.delete_state(store_name=DAPR_STORE_NAME, key=orderId)
    logging.info('Deleting Order: %s', order)
```

### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
INFO:root:Saving Order: {'orderId': '1'}
INFO:root:Result after get: b"{'orderId': '1'}"
INFO:root:Deleting Order: {'orderId': '1'}
INFO:root:Saving Order: {'orderId': '2'}
INFO:root:Result after get: b"{'orderId': '2'}"
INFO:root:Deleting Order: {'orderId': '2'}
INFO:root:Saving Order: {'orderId': '3'}
INFO:root:Result after get: b"{'orderId': '3'}"
INFO:root:Deleting Order: {'orderId': '3'}
INFO:root:Saving Order: {'orderId': '4'}
INFO:root:Result after get: b"{'orderId': '4'}"
INFO:root:Deleting Order: {'orderId': '4'}
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `DAPR_STORE_NAME` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

 <!-- JavaScript -->
{{% tab "JavaScript" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- [Latest Node.js installed](https://nodejs.org/download/).
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/javascript/sdk).

```bash
git clone https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `order-processor` directory.

```bash
cd state_management/javascript/sdk/order-processor
```

Install dependencies, which will include the `@dapr/dapr` package from the JavaScript SDK:

```bash
npm install
```

Verify you have the following files included in the service directory:

- `package.json`
- `package-lock.json`

Run the `order-processor` service alongside a Dapr sidecar.

```bash
dapr run --app-id order-processor --resources-path ../../../resources/ -- npm run start
```
The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```js
const client = new DaprClient()

const state = [{ key: order.orderId, value: order }]

// Save state into a state store
await client.state.save(DAPR_STATE_STORE_NAME, state)
console.log("Saving Order: ", order)

// Get state from a state store
const savedOrder = await client.state.get(DAPR_STATE_STORE_NAME, order.orderId)
console.log("Getting Order: ", savedOrder)

// Delete state from the state store
await client.state.delete(DAPR_STATE_STORE_NAME, order.orderId)
console.log("Deleting Order: ", order)
```
### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
> order-processor@1.0.0 start
> node index.js
Saving Order:  { orderId: 1 }
Saving Order:  { orderId: 2 }
Saving Order:  { orderId: 3 }
Saving Order:  { orderId: 4 }
Saving Order:  { orderId: 5 }
Getting Order:  { orderId: 1 }
Deleting Order:  { orderId: 1 }
Getting Order:  { orderId: 2 }
Deleting Order:  { orderId: 2 }
Getting Order:  { orderId: 3 }
Deleting Order:  { orderId: 3 }
Getting Order:  { orderId: 4 }
Deleting Order:  { orderId: 4 }
Getting Order:  { orderId: 5 }
Deleting Order:  { orderId: 5 }
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `DAPR_STATE_STORE_NAME` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

 <!-- .NET -->
{{% tab ".NET" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) installed. The sample targets `net10.0`, so earlier SDKs cannot build it.
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/csharp/sdk).

```bash
git clone https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `order-processor` directory.

```bash
cd state_management/csharp/sdk/order-processor
```

Recall NuGet packages:

```bash
dotnet restore
dotnet build
```

Run the `order-processor` service alongside a Dapr sidecar.

```bash
dapr run --app-id order-processor --resources-path ../../../resources/ -- dotnet run
```

The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```cs
// IStateStore.cs connects the IStateStore interface to the state store
[StateStore(State.Constants.DAPR_STORE_NAME)]
public partial interface IStateStore : IDaprStateStoreClient;

// Program.cs
var stateStore = app.Services.GetRequiredService<IStateStore>();

// Save state into the state store
await stateStore.SaveStateAsync(order.OrderId.ToString(), order);
Console.WriteLine("Saving Order: " + order);

// Get state from the state store
var result = await stateStore.GetStateAsync<Order>(order.OrderId.ToString());
Console.WriteLine("Getting Order: " + JsonSerializer.Serialize(result));

// Delete state from the state store
await stateStore.DeleteStateAsync(order.OrderId.ToString());
Console.WriteLine("Deleting Order: " + order);
```
### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
Saving Order: Order { OrderId = 1 }
Getting Order: {"orderId":1}
Deleting Order: Order { OrderId = 1 }
Saving Order: Order { OrderId = 2 }
Getting Order: {"orderId":2}
Deleting Order: Order { OrderId = 2 }
Saving Order: Order { OrderId = 3 }
Getting Order: {"orderId":3}
Deleting Order: Order { OrderId = 3 }
Saving Order: Order { OrderId = 4 }
Getting Order: {"orderId":4}
Deleting Order: Order { OrderId = 4 }
Saving Order: Order { OrderId = 5 }
Getting Order: {"orderId":5}
Deleting Order: Order { OrderId = 5 }
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `DAPR_STORE_NAME` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

 <!-- Java -->
{{% tab "Java" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- Java JDK 17 (or greater):
  - [Oracle JDK](https://www.oracle.com/java/technologies/downloads), or
  - OpenJDK
- [Apache Maven](https://maven.apache.org/install.html), version 3.x.
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/java/sdk).

```bash
git clone https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `order-processor` directory.

```bash
cd state_management/java/sdk/order-processor
```

Install the dependencies:

```bash
mvn clean install
```

Run the `order-processor` service alongside a Dapr sidecar.

```bash
dapr run --app-id order-processor --resources-path ../../../resources -- java -jar target/OrderProcessingService-0.0.1-SNAPSHOT.jar
```

The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```java
try (DaprClient client = new DaprClientBuilder().build()) {
  for (int i = 1; i <= 10; i++) {
    int orderId = i;
    Order order = new Order();
    order.setOrderId(orderId);

    // Save state into the state store
    client.saveState(DAPR_STATE_STORE, String.valueOf(orderId), order).block();
    System.out.println("Saving Order: " + order.getOrderId());

    // Get state from the state store
    State<Order> response = client.getState(DAPR_STATE_STORE, String.valueOf(orderId), Order.class).block();
    System.out.println("Getting Order: " + response.getValue().getOrderId());

    // Delete state from the state store
    client.deleteState(DAPR_STATE_STORE, String.valueOf(orderId)).block();
    System.out.println("Deleting Order: " + orderId);
    TimeUnit.MILLISECONDS.sleep(1000);
  }
```
### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
Saving Order: 1
Getting Order: 1
Deleting Order: 1
Saving Order: 2
Getting Order: 2
Deleting Order: 2
Saving Order: 3
Getting Order: 3
Deleting Order: 3
Saving Order: 4
Getting Order: 4
Deleting Order: 4
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this Quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `DAPR_STATE_STORE` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

 <!-- Go -->
{{% tab "Go" %}}

### Pre-requisites

For this example, you will need:

- [Dapr CLI and initialized environment](https://docs.dapr.io/getting-started).
- [Latest version of Go](https://go.dev/dl/).
<!-- IGNORE_LINKS -->
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
<!-- END_IGNORE -->

### Step 1: Set up the environment

Clone the [sample provided in the Quickstarts repo](https://github.com/dapr/quickstarts/tree/master/state_management/go/sdk).

```bash
git clone https://github.com/dapr/quickstarts.git
```

### Step 2: Manipulate service state

In a terminal window, navigate to the `order-processor` directory.

```bash
cd state_management/go/sdk/order-processor
```

Install the dependencies and build the application:

```bash
go build .
```

Run the `order-processor` service alongside a Dapr sidecar.

```bash
dapr run --app-id order-processor --resources-path ../../../resources -- go run .
```

The `order-processor` service writes, reads, and deletes an `orderId` key/value pair to the `statestore` instance [defined in the `statestore.yaml` component]({{% ref "#statestoreyaml-component-file" %}}). As soon as the service starts, it performs a loop.

```go
  client, err := dapr.NewClient()

  // Save state into the state store
  _ = client.SaveState(ctx, STATE_STORE_NAME, strconv.Itoa(orderId), []byte(order), nil)
  log.Print("Saving Order: " + string(order))

  // Get state from the state store
  result, _ := client.GetState(ctx, STATE_STORE_NAME, strconv.Itoa(orderId), nil)
  fmt.Println("Getting Order: " + string(result.Value))

  // Delete state from the state store
  _ = client.DeleteState(ctx, STATE_STORE_NAME, strconv.Itoa(orderId), nil)
  log.Print("Deleting Order: " + string(order))
```

### Step 3: View the order-processor outputs

Notice, as specified in the code above, the code saves application state in the Dapr state store, reads it, then deletes it.

Order-processor output:
```
dapr client initializing for: 127.0.0.1:53689
2022/04/01 09:16:03 Saving Order: {"orderId":1}
Getting Order: {"orderId":1}
2022/04/01 09:16:03 Deleting Order: {"orderId":1}
2022/04/01 09:16:03 Saving Order: {"orderId":2}
Getting Order: {"orderId":2}
2022/04/01 09:16:03 Deleting Order: {"orderId":2}
2022/04/01 09:16:03 Saving Order: {"orderId":3}
Getting Order: {"orderId":3}
2022/04/01 09:16:03 Deleting Order: {"orderId":3}
2022/04/01 09:16:03 Saving Order: {"orderId":4}
Getting Order: {"orderId":4}
2022/04/01 09:16:03 Deleting Order: {"orderId":4}
2022/04/01 09:16:03 Saving Order: {"orderId":5}
Getting Order: {"orderId":5}
2022/04/01 09:16:03 Deleting Order: {"orderId":5}
```

##### `statestore.yaml` component file

When you run `dapr init`, Dapr creates a default Redis `statestore.yaml` and runs a Redis container on your local machine, located:

- On Windows, under `%UserProfile%\.dapr\components\statestore.yaml`
- On Linux/MacOS, under `~/.dapr/components/statestore.yaml`

With the `statestore.yaml` component, you can easily swap out the [state store](/reference/components-reference/supported-state-stores/) without making code changes.

The Redis `statestore.yaml` file included for this Quickstart contains the following:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: localhost:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```

In the YAML file:

- `metadata/name` is how your application talks to the component (called `STATE_STORE_NAME` in the code sample).
- `spec/metadata` defines the connection to the Redis instance used by the component.

{{% /tab %}}

{{< /tabpane >}}

## Inspect the state store with the Dapr Dev Dashboard

While the quickstart is running, you can use the [Dapr Dev Dashboard]({{% ref dapr-dev-dashboard.md %}}) to see the `order-processor` app and its `statestore` component. You can browse the order records the app saves in the state store, decode their values, and add or delete records to see how the app behaves.

## Tell us what you think!
We're continuously working to improve our Quickstart examples and value your feedback. Did you find this quickstart helpful? Do you have suggestions for improvement?

Join our [Discord Server](https://diagrid.ws/dapr-discord) and share your thoughts.

## Next steps

- Use Dapr State Management with HTTP instead of an SDK.
  - [Python](https://github.com/dapr/quickstarts/tree/master/state_management/python/http)
  - [JavaScript](https://github.com/dapr/quickstarts/tree/master/state_management/javascript/http)
  - [.NET](https://github.com/dapr/quickstarts/tree/master/state_management/csharp/http)
  - [Java](https://github.com/dapr/quickstarts/tree/master/state_management/java/http)
  - [Go](https://github.com/dapr/quickstarts/tree/master/state_management/go/http)
- Learn more about [State Management building block]({{% ref state-management %}})

{{< button text="Explore Dapr tutorials  >>" page="getting-started/tutorials/_index.md" >}}

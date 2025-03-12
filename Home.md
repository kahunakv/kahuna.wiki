# 🦎 Kahuna

Kahuna is an open-source solution designed to provide robust coordination for modern 
distributed systems by integrating three critical functionalities: 
**distributed locking, a distributed key/value store, and a distributed sequencer**. 
By ensuring synchronized access to shared resources, efficient data storage and retrieval, 
and globally ordered event sequencing, Kahuna offers a unified approach 
to managing distributed workloads. Built on a partitioned architecture coordinated via a **Raft Group**, 
it delivers **scalability, reliability, and simplicity**, making it an ideal choice for 
applications requiring strong consistency and high availability.

By seamlessly integrating these three functionalities, Kahuna provides a comprehensive 
foundation for building reliable and scalable distributed applications.

> _Kahuna_ is a Hawaiian word that refers to an expert in any field. Historically, it has been used to refer to doctors, surgeons and dentists, as well as priests, ministers, and sorcerers.

### **Distributed Locking**
Kahuna addresses the challenge of synchronizing access to shared resources across multiple 
nodes or processes, ensuring consistency and preventing race conditions. Its partitioned locking 
mechanism ensures efficient coordination for databases, files, and other shared services.

[See More](#distributed-locks)

### **Distributed Key/Value Store**
Beyond locking, Kahuna operates as a distributed key/value store, enabling fault-tolerant, 
high-performance storage and retrieval of structured data. This makes it a powerful tool 
for managing metadata, caching, and application state in distributed environments.

[See More](#distributed-keyvalue-store-1)

### **Distributed Sequencer**
Kahuna also functions as a distributed sequencer, ensuring a globally ordered execution 
of events or transactions. This capability is essential for use cases such as distributed 
databases, message queues, and event-driven systems that require precise ordering of 
operations.

[See More](#whats-a-distributed-sequencer)

---

## Distributed Locks

A distributed lock is a mechanism that ensures that a specific resource is accessed by only one node or process at a time in a distributed environment. This is crucial when:

- **Preventing race conditions:** Ensuring that multiple processes do not modify shared resources simultaneously.
- **Coordinating tasks:** Managing access to shared databases, files, or services across different nodes.
- **Maintaining data consistency:** Guaranteeing that concurrent operations do not result in inconsistent states.

By partitioning locks among nodes controlled by Raft Groups, Kahuna offers:

- **Consistency:** Data is replicated to 
- **Reliability:** Raft consensus ensures that partition data remains consistent even in the face of network failures.
- **Simplicity:** A straightforward API based on leases makes it easy to integrate distributed locking into your applications.

### API

Kahuna exposes a simple API for acquiring and releasing locks. The main functions are:

#### Lock

```csharp
(bool Locked, long FencingToken) TryLock(string resource, string owner, int expiresMs, Consistency consistency);
```

- **resource:** The identifier for the resource you want to lock.
- **owner:** A unique identifier for the lock, usually associated with the client or process requesting the lock.
- **expiresMs:** The expiration time for the lock in milliseconds.
- **consistency:** Linearizable (strong) or Ephemeral.

**Returns:**
- **Locked:** `true` if the lock was successfully acquired.
- **FencingToken:** A global counter indicating the number of times the lock has been acquired. 

#### Unlock

```csharp
(bool Unlocked) Unlock(string resource, string owner);
```

- **resource:** The identifier for the resource to unlock.
- **owner:** The unique identifier for the lock previously used to acquire the lock. 

**Returns:**
- **Unlocked:** `false` if the resource was successfully unlocked.

#### Extend

```csharp
(bool Extended, long FencingToken) Extend(string resource, string owner, int expiresMs);
```

- **resource:** The identifier for the resource you want to extend.
- **owner:** A unique identifier for the lock, usually associated with the client or process requesting the lock. It must be the current owner of the lock.
- **expiresMs:** The expiration time for the lock in milliseconds.

**Returns:**
- **Extended:** `true` if the lock was successfully extended.
- **FencingToken:** A global counter indicating the number of times the lock has been acquired. 

### Leases

Distributed locks in Kahuna are based on the paper [*"Leases: An Efficient
Fault-Tolerant Mechanism for Distributed File Cache Consistency"*](https://web.stanford.edu/class/cs240/readings/leases.pdf) by Michael N. Nelson, Brent B. Welch, and John K. Ousterhout.
It introduced the concept of **leases** as a way to manage distributed locks efficiently.
Leases act as time-bound locks that expire after a specified duration,
providing a balance between strong consistency and fault tolerance.

- **Automatic Lock Expiration**: Leases expire after a predefined time,
eliminating the need for manual lock release. This is particularly useful if a client holding a lock crashes or becomes unreachable, as the system can reclaim the resource once the lease expires.
- **No Need for Explicit Unlock**: Despite Kahuna clients sent explicit unlocks, clients
don't need to explicitly release them, which reduces the complexity of
handling failures and network partitions.
- **Reduced Lock Contention**: Since leases are time-bound, even if a client misbehaves or gets disconnected, other clients will eventually be able to acquire the lock after the lease expires.
- **Graceful Degradation**: In the event of partial failures (e.g., network partitions), the system can still make progress once the lease times out.

Do leases provide mutual exclusion? No, leases by themselves do not provide mutual exclusion.

While Kahuna leases help in expiring keys and releasing locks if a client fails, they don’t inherently protect against scenarios where:

- A client pauses (e.g., due to a long GC pause or network partition) and later resumes, believing it still holds the lock, even though the lease has expired.
- This could lead to split-brain where two clients believe they own the same lock.

### Fencing Tokens

A fencing token is a monotonically increasing number (e.g., version number) issued every time a lock is acquired.
It acts as a logical timestamp to resolve stale client operations.

How Leases + Fencing Tokens can provide Strong Mutual Exclusion:

#### Lock Acquisition:

A client tries to acquire a lock by creating a key in Kahuna (e.g., my-lock-resource) with a lease.
Along with the key, Kahuna maintains a fencing token — typically an incrementing counter.

#### Using the Fencing Token:

When a client successfully acquires the lock, it receives the fencing token.
All downstream services that the client interacts with must validate the fencing token.
These services should reject any operation with a stale fencing token (i.e., a token lower than the highest one they've seen).

#### Handling Client Failures:

If a client pauses or crashes and its lease expires, Kahuna deletes the lock key.
Another client can now acquire the lock with a new lease and gets a higher fencing token.
Even if the first client resumes and tries to perform actions, downstream systems will reject its operations because its fencing token is outdated.

Example Flow:

- Client A acquires the lock with fencing token #5.
- Client A writes to a resource, passing #5.
- Client A experiences a network partition or pause.
- Kahuna lease expires, and Client B acquires the lock with fencing token #6.
- Client B writes to the same resource, passing #6.
- Client A comes back online and tries to write again with fencing token #5, but downstream systems reject it because they've already processed token #6.

---

## Distributed Key/Value Store

A **distributed key/value store** is a type of **database system** designed to store, retrieve, and manage data across multiple nodes in a cluster or distributed environment. It follows a simple **key-value data model**, where **keys** are unique identifiers, and **values** are the associated data objects.

### **Key Characteristics**  
1. **Scalability** – The system distributes data across multiple machines, allowing it to scale horizontally as demand increases.  
2. **Fault Tolerance** – By replicating data across multiple nodes, it ensures resilience against failures.  
3. **High Availability** – Data is accessible even if some nodes go offline, minimizing downtime.  
4. **Strong Consistency** – Using the consensus protocol called **Raft**
5. **Low Latency** – Optimized for fast read/write operations, making it ideal for caching, real-time applications, and distributed computing.  

### **Use Cases**  
- **Configuration Management** – Storing dynamic settings for applications (e.g., feature flags).  
- **Metadata Storage** – Keeping track of distributed system metadata (e.g., leader election in Raft).  
- **Session Management** – Storing user sessions across distributed servers.  
- **Caching** – Speeding up data access by storing frequently used data.  
- **Distributed Coordination** – Managing distributed locks and leader election.  

In the context of **Kahuna**, its **distributed key/value store** capability allows applications to store and retrieve structured data efficiently, ensuring **strong consistency and high availability** while supporting distributed locking and sequencing.

### Revisions

In Kahuna, a revision is a monotonic, ever-increasing number that represents the global order of modifications in the key-value store. Every time a change (write, delete, or transaction) occurs in Kahuna, the revision number increases, ensuring strong consistency and strict ordering of operations. Each revision is a 64-bit cluster-wide counter.

### Compare-And-Swap (CAS)

A Compare-And-Swap (CAS) operation is critical in a distributed key-value store like Kahuna because it ensures atomic updates and prevents race conditions in environments where multiple clients may try to modify the same key simultaneously. CAS is an atomic operation that:

 - Compares a key’s current value (or version) against an expected value.
 - Only updates the key if the current value matches the expected value.
 - Fails safely if another process modified the key in the meantime.

| **Use Case** | **How CAS Helps** |
|-------------|------------------|
| **Leader Election** | Ensures only **one node** becomes leader. |
| **Distributed Locks** | Prevents multiple nodes from acquiring the same lock. |
| **Configuration Updates** | Prevents conflicting writes to shared config values. |
| **Rate Limiting** | Ensures atomic updates to request counters. |
| **Concurrent Transactions** | Avoids lost updates when multiple clients modify the same key. |

**Ensures atomic updates** in distributed stores.  
**Prevents race conditions** when multiple clients write to the same key.  
**Guarantees strong consistency** by checking versioning before updating.  
**Used in leader election, distributed locks, and state coordination.**  
**Prevents lost updates** and ensures correct data modifications.

### API

Kahuna provides an API for performing various operations on key/value pairs.

#### Set

Sets or overwrites key/value pairs. The behavior of the API is modified based on the provided flags, which determine whether the operation occurs depending on the key's existence, current value, or current revision.

```csharp
(bool Set, long Revision) TrySet(string key, byte[] value, Flags flags, Consistency consistency);
```

- **key:** A unique identifier for the key/value pair.
- **value:** The data object associated with the key.
- **expiresMs:** The expiration time of the key in milliseconds.
- **flags:**
  - If `Flags.SetIfExists` is specified, the value is set only if the key already exists.
  - If `Flags.SetIfNotExists` is specified, the value is set only if the key does not exist.
- **consistency:** Defines whether the key is **Ephemeral** or **Strongly Consistent**.

**Returns:**
- **Set:** `true` if the key's value was modified.
- **Revision:** A global counter indicating how many times the key has been modified.

#### Compare-Value-And-Set (CVAS)

Sets or overwrites key/value pairs, but only if the current value matches a specified comparison value.

```csharp
(bool Set, long Revision) TryCompareValueAndSet(string key, byte[] value, byte[] compareValue, Consistency consistency);
```

- **key:** A unique identifier for the key/value pair.
- **value:** The data object associated with the key.
- **compareValue:** If specified with `Flags.SetIfEqualToValue`, the value is changed only if the current value matches the provided one.
- **expiresMs:** The expiration time of the key in milliseconds.
- **consistency:** Defines whether the key is **Ephemeral** or **Strongly Consistent**.

**Returns:**
- **Set:** `true` if the key's value was modified.
- **Revision:** A global counter indicating how many times the key has been modified.

#### Compare-Revision-And-Set (CRAS)

Sets or overwrites key/value pairs, but only if the current revision matches a specified comparison revision.

```csharp
(bool Set, long Revision) TryCompareRevisionAndSet(string key, byte[] value, long compareRevision, Consistency consistency);
```

- **key:** A unique identifier for the key/value pair.
- **value:** The data object associated with the key.
- **compareRevision:** If specified with `Flags.SetIfEqualToRevision`, the value is changed only if the current revision matches the provided one.
- **expiresMs:** The expiration time of the key in milliseconds.
- **consistency:** Defines whether the key is **Ephemeral** or **Strongly Consistent**.

**Returns:**
- **Set:** `true` if the key's value was modified.
- **Revision:** A global counter indicating how many times the key has been modified.

#### Get

Retrieves the value of a key along with its revision. If the key does not exist, the special value `nil` is returned.

```csharp
(bool Found, byte[] Value, long Revision) TryGet(string key);
```

- **key:** A unique identifier for the key/value pair.

**Returns:**
- **Found:** `true` if the key exists.
- **Value:** The value associated with the key.
- **Revision:** A global counter indicating how many times the key has been modified.

#### Delete

Deletes a key and its associated value.

```csharp
(bool Deleted, long Revision) TryDelete(string key);
```

- **key:** A unique identifier for the key/value pair.
- **expiresMs:** The expiration time of the key in milliseconds.

**Returns:**
- **Deleted:** `true` if the key/value pair was deleted.
- **Revision:** The global counter indicating how many times the key was modified at the time of deletion. Deleting a key does **not** increment the revision counter.

---

### What's a Distributed Sequencer?

Kahuna's distributed sequencer enables clients to generate unique, sequential numbers. By connecting to the Kahuna cluster, clients can request sequences from either a single range or a pool of allowed ranges, ensuring flexibility in how numbers are allocated.

**Key Features:**

- **Strong Consistency & Durability:** Built with a focus on reliability, every generated sequence maintains strong consistency and durability. This guarantees that even in distributed environments, no sequence is ever duplicated or lost.
- **Efficient Load Distribution:** Leveraging Raft Groups, the system assigns sequences to different nodes. This strategy not only maximizes compute power across the cluster but also enhances performance and fault tolerance.
- **Seamless Integration:** The distributed sequencer is designed to be easily integrated into various applications, making it an ideal solution for systems requiring reliable, high-volume sequence generation.

In summary, this tool is a powerful asset for developers who need a highly available, fault-tolerant, and consistent sequence generation mechanism in a distributed architecture.

---

## Consistency Levels

Kahuna provides different consistency levels to meet the requirements of various applications:

| Consistency Level      | Replication Mechanism                                  | Leader Role                                         | Lock State Storage      | Use Case                                                                 | Failure Impact                                                   |
|------------------------|--------------------------------------------------------|-----------------------------------------------------|-------------------------|-------------------------------------------------------------------------|------------------------------------------------------------------|
| Strong Consistency    | Raft consensus replicates across all nodes             | Raft consensus ensures consistency                 | Persisted across nodes  | Locks with long-duration TTLs, where failures cause serious issues      | Critical – ensures state consistency across all nodes            |
| Ephemeral Consistency | Lock state kept in memory, not replicated              | Leaders manage lock state, Raft handles re-election | Only in leader memory  | Locks with short-duration TTLs (<10 sec), where failure recovery is quick | Minimal – recovery from persistence adds little value            |

---

## Server Installation

### Standalone server

You can build and run the Kahuna server using the following steps (it requires .NET 9.0 installed):

```bash
git clone https://github.com/kahunakv/kahuna
cd kahuna
export ASPNETCORE_URLS='http://*:2070'
dotnet run --project Kahuna.Server
```

### Local Docker container

Alternatively, you can run the Kahuna server in a local Docker container:

```bash
git clone https://github.com/kahunakv/kahuna
cd kahuna
docker build -f Dockerfile -t kahuna .
docker run -e ASPNETCORE_URLS='http://*:2070' -p 2070:2070 kahuna
```

### Local Docker Compose Cluster

To run a local cluster of Kahuna servers using Docker Compose:

```bash
git clone https://github.com/kahunakv/kahuna
cd kahuna
docker build -f Dockerfile -t kahuna .
docker compose up
```

---

## Client Installation

Kahuna Client for .NET is available as a NuGet package. You can install it via the .NET CLI:

```bash
dotnet add package Kahuna.Client --version 0.0.4
```

Or via the NuGet Package Manager:

```powershell
Install-Package Kahuna.Client -Version 0.0.4
```

---

## Usage & Examples

### Single attempt to acquire a lock

Below is a basic example to demonstrate how to use Kahuna in a C# project:

```csharp
using Kahuna.Client;

// Create a Kahuna client (it can be a global instance)
var client = new KahunaClient("http://localhost:2070");

// ...

public async Task UpdateBalance(KahunaClient client, string userId)
{
    // try to lock on a resource using a keyName composed of a prefix and the user's id,
    // if acquired then automatically release the lock after 5 seconds (if not extended),
    // it will give up immediately if the lock is not available,
    // if the lock is acquired it will prevent the same user from changing the same data concurrently

    await using KahunaLock myLock = await client.GetOrCreateLock("balance-" + userId, TimeSpan.FromSeconds(5));

    if (myLock.IsAcquired)
    {
        Console.WriteLine("Lock acquired!");

        // implement exclusive logic here
    }
    else
    {
        Console.WriteLine("Someone else has the lock!");
    }

    // myLock is automatically released after leaving the method
}
```

### Multiple attempts to acquire a lock

The following example shows how to make multiple attempts to
acquire a lock (lease) for 10 seconds, retrying every 100 ms:

```csharp
using Kahuna.Client;

public async Task UpdateBalance(KahunaClient client, string userId)
{
    // try to lock on a resource using a keyName composed of a prefix and the user's id,
    // if acquired then automatically release the lock after 5 seconds (if not extended),
    // if not acquired retry to acquire the lock every 100 milliseconds for 10 seconds,
    // it will give up after 10 seconds if the lock is not available,
    // if the lock is acquired it will prevent the same user from changing the same data concurrently

    await using KahunaLock myLock = await client.GetOrCreateLock(
        "balance-" + userId,
        expiry: TimeSpan.FromSeconds(5),
        wait: TimeSpan.FromSeconds(10),
        retry: TimeSpan.FromMilliseconds(100)
    );

    if (myLock.IsAcquired)
    {
        Console.WriteLine("Lock acquired!");

        // implement exclusive logic here
    }
    else
    {
        Console.WriteLine("Someone else has the lock!");
    }

    // myLock is automatically released after leaving the method
}
```

### Fencing Tokens

Whenever possible, it is also important to use the fencing tokens.
Even if a client thinks it holds the lock post-lease expiration, fencing tokens prevent stale writes.
In this example, the fencing token is used to perform optimistic locking:

```csharp
using Kahuna.Client;

public async Task IncreaseBalance(KahunaClient client, string userId, long amount)
{
    // try to lock on a resource holding the lease for 5 seconds
    // and prevent stale clients from modifying data after losing their lock.

    await using KahunaLock myLock = await client.GetOrCreateLock(
        "balance-" + userId,
        expiry: TimeSpan.FromSeconds(5)
    );

    if (myLock.IsAcquired)
    {
        Console.WriteLine("Lock acquired!");

        BalanceAccount account = await db.GetBalance(userId);

        if (account.FencingToken > myLock.FencingToken)
        {
            // Write rejected: Stale fencing token

            Console.WriteLine("Someone else had the lock!");
            return;
        }

        // Write successful: New balance saved with new fencing token

        account.Balance += amount;
        account.FencingToken = myLock.FencingToken;

        await db.Save(account);
    }
    else
    {
        Console.WriteLine("Someone else has the lock!");
    }

    // myLock is automatically released after leaving the method
}
```

### Periodically extend a lock

At times, it is useful to periodically extend the lock's expiration
time while a client holds it, for example, in a leader election scenario.
As long as the leader node is alive and healthy, it can extend the
lock duration to signal that it can continue acting as the leader:

```csharp
using Kahuna.Client;

public async Task TryChooseLeader(KahunaClient client, string groupId)
{
    await using KahunaLock myLock = await client.GetOrCreateLock(
        "group-leader-" + groupId,
        expiry: TimeSpan.FromSeconds(10)
    );

    if (!myLock.IsAcquired)
    {
        Console.WriteLine("Lock not acquired!");
        return;
    }
    
    long acquireFencingToken = myLock.FencingToken;

    while (true)
    {
        (bool isExtended, long fencingToken) = await myLock.TryExtend(TimeSpan.FromSeconds(10));
        if (!isExtended)
        {
            Console.WriteLine("Lock extension failed!");
            break;
        }
        
        if (fencingToken != acquireFencingToken)
        {
            Console.WriteLine("Lock fencing token changed! Someone else took the lock");
            break;
        }

        // wait 5 seconds to extend the lock
        await Task.Delay(5000);
    }
}
```

### Retrieve information about a lock

You can also retrieve information about a lock, such as the current lock's owner
and remaining time for the lock to expire:

```csharp
using Kahuna.Client;

public async Task TryChooseLeader(KahunaClient client, string groupId)
{
    await using KahunaLock myLock = await client.GetOrCreateLock(
        "group-leader-" + groupId,
        expiry: TimeSpan.FromSeconds(5)
    );

    if (!myLock.IsAcquired)
    {
        Console.WriteLine("Lock not acquired!");

        var lockInfo = await myLock.GetInfo();

        Console.WriteLine($"Lock owner: {lockInfo.Owner}");
        Console.WriteLine($"Expires: {lockInfo.Expires}");
    }
}
```

### Configure a pool of endpoints

If you want to configure a pool of Kahuna endpoints belonging to the
same cluster so that traffic is distributed in a round-robin manner:

```csharp
using Kahuna.Client;

// Create a Kahuna client with a pool of endpoints
var client = new KahunaClient([
    "http://localhost:8081",
    "http://localhost:8082",
    "http://localhost:8083"
]);

// ...
```

### Specify consistency level

You can also specify the desired consistency level when acquiring a lock:

```csharp
using Kahuna.Client;

public async Task UpdateBalance(KahunaClient client, string userId)
{
    // acquire a lock with strong consistency, ensuring that the lock state is
    // replicated across all nodes in the Kahuna cluster
    // in case of failure or network partition, the lock state is guaranteed to be consistent

    await using KahunaLock myLock = await client.GetOrCreateLock(
        "balance-" + userId,
        TimeSpan.FromSeconds(300), // lock for 5 mins
        consistency: LockConsistency.Linearizable
    );

    if (myLock.IsAcquired)
    {
        Console.WriteLine("Lock acquired with strong consistency!");

        // implement exclusive logic here
    }
    else
    {
        Console.WriteLine("Someone else has the lock!");
    }

    // myLock is automatically released after leaving the method
}
```

## Server Installation

### Standalone server

You can build and run the Kahuna server using the following steps (it requires .NET 9.0 installed):

```bash
git clone https://github.com/kahunakv/kahuna
cd kahuna
export ASPNETCORE_URLS='http://*:2070'
dotnet run --project Kahuna.Server
```

### Local Docker container

Alternatively, you can run the Kahuna server in a local Docker container:

```bash
git clone https://github.com/kahunakv/kahuna
cd kahuna
docker build -f Dockerfile -t kahuna .
docker run -e ASPNETCORE_URLS='http://*:2070' -p 2070:2070 kahuna
```

### Local Docker Compose Cluster

To run a local cluster of Kahuna servers using Docker Compose:

```bash
git clone https://github.com/kahunakv/kahuna
cd kahuna
docker build -f Dockerfile -t kahuna .
docker compose up
```

---

## Client Installation

Kahuna Client for .NET is available as a NuGet package. You can install it via the .NET CLI:

```bash
dotnet add package Kahuna.Client --version 0.0.3
```

Or via the NuGet Package Manager:

```powershell
Install-Package Kahuna.Client -Version 0.0.3
```

---

## Usage & Examples

### Single attempt to acquire a lock

Below is a basic example to demonstrate how to use Kahuna in a C# project:

```csharp
using Kahuna.Client;

// Create a Kahuna client (it can be a global instance)
var client = new KahunaClient("http://localhost:2070");

// ...

public async Task UpdateBalance(KahunaClient client, string userId)
{
    // try to lock on a resource using a keyName composed of a prefix and the user's id,
    // if acquired then automatically release the lock after 5 seconds (if not extended),
    // it will give up immediately if the lock is not available,
    // if the lock is acquired it will prevent the same user from changing the same data concurrently

    await using KahunaLock myLock = await client.GetOrCreateLock("balance-" + userId, TimeSpan.FromSeconds(5));

    if (myLock.IsAcquired)
    {
        Console.WriteLine("Lock acquired!");

        // implement exclusive logic here
    }
    else
    {
        Console.WriteLine("Someone else has the lock!");
    }

    // myLock is automatically released after leaving the method
}
```

### Multiple attempts to acquire a lock

The following example shows how to make multiple attempts to
acquire a lock (lease) for 10 seconds, retrying every 100 ms:

```csharp
using Kahuna.Client;

public async Task UpdateBalance(KahunaClient client, string userId)
{
    // try to lock on a resource using a keyName composed of a prefix and the user's id,
    // if acquired then automatically release the lock after 5 seconds (if not extended),
    // if not acquired retry to acquire the lock every 100 milliseconds for 10 seconds,
    // it will give up after 10 seconds if the lock is not available,
    // if the lock is acquired it will prevent the same user from changing the same data concurrently

    await using KahunaLock myLock = await client.GetOrCreateLock(
        "balance-" + userId,
        expiry: TimeSpan.FromSeconds(5),
        wait: TimeSpan.FromSeconds(10),
        retry: TimeSpan.FromMilliseconds(100)
    );

    if (myLock.IsAcquired)
    {
        Console.WriteLine("Lock acquired!");

        // implement exclusive logic here
    }
    else
    {
        Console.WriteLine("Someone else has the lock!");
    }

    // myLock is automatically released after leaving the method
}
```

### Fencing Tokens

Whenever possible, it is also important to use the fencing tokens.
Even if a client thinks it holds the lock post-lease expiration, fencing tokens prevent stale writes.
In this example, the fencing token is used to perform optimistic locking:

```csharp
using Kahuna.Client;

public async Task IncreaseBalance(KahunaClient client, string userId, long amount)
{
    // try to lock on a resource holding the lease for 5 seconds
    // and prevent stale clients from modifying data after losing their lock.

    await using KahunaLock myLock = await client.GetOrCreateLock(
        "balance-" + userId,
        expiry: TimeSpan.FromSeconds(5)
    );

    if (myLock.IsAcquired)
    {
        Console.WriteLine("Lock acquired!");

        BalanceAccount account = await db.GetBalance(userId);

        if (account.FencingToken > myLock.FencingToken)
        {
            // Write rejected: Stale fencing token

            Console.WriteLine("Someone else had the lock!");
            return;
        }

        // Write successful: New balance saved with new fencing token

        account.Balance += amount;
        account.FencingToken = myLock.FencingToken;

        await db.Save(account);
    }
    else
    {
        Console.WriteLine("Someone else has the lock!");
    }

    // myLock is automatically released after leaving the method
}
```

### Periodically extend a lock

At times, it is useful to periodically extend the lock's expiration
time while a client holds it, for example, in a leader election scenario.
As long as the leader node is alive and healthy, it can extend the
lock duration to signal that it can continue acting as the leader:

```csharp
using Kahuna.Client;

public async Task TryChooseLeader(KahunaClient client, string groupId)
{
    await using KahunaLock myLock = await client.GetOrCreateLock(
        "group-leader-" + groupId,
        expiry: TimeSpan.FromSeconds(5)
    );

    if (!myLock.IsAcquired)
    {
        Console.WriteLine("Lock not acquired!");
        return;
    }

    while (true)
    {
        bool isExtended = await myLock.TryExtend(TimeSpan.FromSeconds(5));
        if (!isExtended)
        {
            Console.WriteLine("Lock extension failed!");
            break;
        }

        // extend the lock every 5 seconds
        await Task.Delay(5000);
    }
}
```

### Retrieve information about a lock

You can also retrieve information about a lock, such as the current lock's owner
and remaining time for the lock to expire:

```csharp
using Kahuna.Client;

public async Task TryChooseLeader(KahunaClient client, string groupId)
{
    await using KahunaLock myLock = await client.GetOrCreateLock(
        "group-leader-" + groupId,
        expiry: TimeSpan.FromSeconds(5)
    );

    if (!myLock.IsAcquired)
    {
        Console.WriteLine("Lock not acquired!");

        var lockInfo = await myLock.GetInfo();

        Console.WriteLine($"Lock owner: {lockInfo.Owner}");
        Console.WriteLine($"Expires: {lockInfo.Expires}");
    }
}
```

### Configure a pool of endpoints

If you want to configure a pool of Kahuna endpoints belonging to the
same cluster so that traffic is distributed in a round-robin manner:

```csharp
using Kahuna.Client;

// Create a Kahuna client with a pool of endpoints
var client = new KahunaClient([
    "http://localhost:8081",
    "http://localhost:8082",
    "http://localhost:8083"
]);

// ...
```

### Specify consistency level

You can also specify the desired consistency level when acquiring a lock:

```csharp
using Kahuna.Client;

public async Task UpdateBalance(KahunaClient client, string userId)
{
    // acquire a lock with strong consistency, ensuring that the lock state is
    // replicated across all nodes in the Kahuna cluster
    // in case of failure or network partition, the lock state is guaranteed to be consistent

    await using KahunaLock myLock = await client.GetOrCreateLock(
        "balance-" + userId,
        TimeSpan.FromSeconds(300), // lock for 5 mins
        consistency: KahunaLockConsistency.Consistent
    );

    if (myLock.IsAcquired)
    {
        Console.WriteLine("Lock acquired with strong consistency!");

        // implement exclusive logic here
    }
    else
    {
        Console.WriteLine("Someone else has the lock!");
    }

    // myLock is automatically released after leaving the method
}
```

---

## Client SDK for .NET

Kahuna also provides a client tailored for .NET developers. This SDK simplifies the integration of distributed locking into your .NET applications by abstracting much of the underlying complexity. Documentation and samples for the client SDK can be found in the `docs/` folder or on our [GitHub repository](https://github.com/kahunakv/kahuna).

---

## Configuration

| Command Line Option(s)                              | Description                                                                                     | Default Value   |
|-----------------------------------------------------|-------------------------------------------------------------------------------------------------|-----------------|
| `-h`, `--host`                                      | Host to bind incoming connections to                                                          | "*"             |
| `-p`, `--http-ports`                                | Ports to bind incoming HTTP connections to                                                    | *None provided* |
| `--https-ports`                                     | Ports to bind incoming HTTPS connections to                                                   | *None provided* |
| `--https-certificate`                               | Path to the HTTPS certificate                                                                   | "" (empty)      |
| `--https-certificate-password`                      | Password for the HTTPS certificate                                                              | "" (empty)      |
| `--storage`                                         | Storage engine type (e.g., rocksdb, sqlite)                                                     | "rocksdb"       |
| `--storage-path`                                    | File system path for storage                                                                    | "" (empty)      |
| `--storage-revision`                                | Revision identifier for the storage configuration                                               | "" (empty)      |
| `--wal-storage`                                     | WAL (Write-Ahead Logging) storage engine (e.g., rocksdb, sqlite)                                | "rocksdb"       |
| `--wal-path`                                        | File system path for the WAL storage                                                            | "" (empty)      |
| `--wal-revision`                                    | Revision identifier for the WAL configuration                                                   | "v1"            |
| `--initial-cluster`                                 | Initial cluster configuration for static discovery                                              | *None provided* |
| `--initial-cluster-partitions`                      | Number of partitions for the initial cluster                                                    | 8               |
| `--raft-nodeid`                                     | Unique identifier to identify the node in the Raft cluster                                      | "" (empty)      |
| `--raft-host`                                       | Host to listen for Raft consensus and replication requests                                      | "localhost"     |
| `--raft-port`                                       | Port to bind incoming Raft consensus and replication requests                                   | 2070            |
| `--locks-workers`                                   | Number of ephemeral/consistent workers dedicated to lock management                             | 0               |
| `--persistence-workers`                             | Number of workers dedicated to persistence operations                                           | 0               |
| `--background-writer-workers`                       | Number of workers dedicated to background writing operations                                    | 0               |

---

## License

Kahuna is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---



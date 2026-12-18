# Spring Boot + MongoDB @Transactional
## Explained at 3 Levels: Beginner → Intermediate → Advanced

---

# 🟢 LEVEL 1: You Know Java + Basic Spring
### (Think of real-world objects, no jargon)

---

## What is a Database?

Think of a database like a **notebook**.
- You write things in it.
- You read things from it.
- You can erase things from it.

MongoDB is a special notebook where each page stores information in
a format that looks like this:

```
{
  "name": "Rahul",
  "age": 25,
  "city": "Mumbai"
}
```

Each "page" is called a **Document**.
All pages of the same type are kept together in a **Collection**
(like a chapter in the notebook).

---

## What is Spring Boot?

You know Java. You have written classes, objects, methods.

Spring Boot is a **helper framework** that:
- Connects your Java code to the database automatically.
- Handles repetitive things (opening DB connection, closing it) for you.
- Lets you focus on writing your actual logic.

Without Spring Boot, for EVERY database call you would write:
```
1. Open connection to MongoDB
2. Do your operation
3. Close the connection
4. Handle errors
```

With Spring Boot: You just write your logic. Spring handles 1, 3, 4 for you.

---

## What is a Transaction? (The Most Important Concept)

Imagine you are at a bank doing TWO things:
- Withdraw ₹500 from Account A
- Deposit ₹500 into Account B

What if the power cuts off AFTER the withdrawal but BEFORE the deposit?
- Account A lost ₹500.
- Account B never got ₹500.
- Money disappeared!

A **Transaction** says:
> "Do BOTH steps together. If ANY step fails — undo EVERYTHING.
> Either ALL happen or NOTHING happens."

This is called **All or Nothing**.

In MongoDB, `@Transactional` gives you this power for your database operations.

---

## What Does `@Transactional` Look Like in Code?

```java
@Transactional
public void saveUserAndLog(User user) {
    // Step 1: Save user document
    userRepository.save(user);

    // Step 2: Save audit log document
    auditRepository.save(new AuditLog("User created: " + user.getName()));
}
```

If Step 1 succeeds but Step 2 crashes:
- WITHOUT `@Transactional`: User is saved but no log. Data is messy.
- WITH `@Transactional`: BOTH are cancelled. Database stays clean.

---

## How Does Spring Do This? (Simple Explanation)

Imagine you have a method:

```java
public void saveUser(User user) {
    repository.save(user);
}
```

When you add `@Transactional`, Spring secretly wraps your method
like this (you never see this code, Spring writes it automatically):

```
BEFORE your method:
  → Spring says to MongoDB: "Hey, start a transaction. Remember everything I do next."

YOUR method runs:
  → repository.save(user)  ← MongoDB remembers this but does not save yet

AFTER your method:
  → If no error: Spring says "OK commit! Save everything permanently."
  → If error: Spring says "Cancel! Undo everything. Pretend nothing happened."
```

That wrapping Spring does is called a **Proxy**.

---

## Why Does MongoDB Need a Special Setup? (Replica Set)

For `@Transactional` to work with MongoDB, MongoDB must be running
in **Replica Set** mode.

Simple explanation:
- Normal MongoDB (standalone) = A notepad with no undo button.
- Replica Set MongoDB = A notepad WITH an undo button.

`@Transactional` needs the undo button. So we must enable Replica Set.

That is why earlier you ran `rs.initiate()` in mongosh.

---

## Summary for Beginners

```
1. MongoDB stores data as Documents (like JSON pages)
2. Spring Boot connects your Java code to MongoDB automatically
3. @Transactional = "All or Nothing" for your database operations
4. Spring creates an invisible Proxy around your method
5. The Proxy handles: Start transaction → Run your code → Commit or Rollback
6. MongoDB must be in Replica Set mode for this to work
```

---
---

# 🟡 LEVEL 2: You Have Some Spring Experience
### (Now we go into HOW Spring actually does it)

---

## The Spring Application Context

When your Spring Boot app starts, it creates something called the
**Application Context** — a container that holds all objects your
app needs. These objects are called **Beans**.

Spring reads your `application.properties`, scans your classes,
and creates beans in the correct dependency order.

For MongoDB, this is the order:

```
Step 1: Read URI from application.properties
            ↓
Step 2: Create MongoClient Bean
        (Holds a connection pool to MongoDB server)
            ↓
Step 3: Create MongoDatabaseFactory Bean
        (Wraps MongoClient + points to specific database)
            ↓
Step 4: Create MongoTemplate Bean
        (High-level API to run queries)
            ↓
Step 5: Scan @Document classes
        (Maps Java classes to MongoDB collections)
            ↓
Step 6: Generate Repository implementations
        (Spring writes the CRUD code for you at runtime)
```

Steps 2-6 are all **auto-configured** by Spring Boot.
The only bean you must create manually is `MongoTransactionManager`.

---

## What is MongoClient?

`MongoClient` is the actual physical connection manager.

It maintains a **Connection Pool** — a set of pre-opened connections
to MongoDB so your app does not waste time opening a new connection
every single time:

```
Your App
   │
   ▼
MongoClient (Connection Pool)
   ├── Connection 1 ──▶ MongoDB :27017
   ├── Connection 2 ──▶ MongoDB :27017
   ├── Connection 3 ──▶ MongoDB :27017
   └── Connection 4 ──▶ MongoDB :27017

When your code runs a query:
  Borrow a connection → Run query → Return connection to pool
```

---

## What is MongoDatabaseFactory?

`MongoClient` knows HOW to connect to MongoDB.
`MongoDatabaseFactory` knows WHICH database to connect to.

```
MongoClient = Key to the building
MongoDatabaseFactory = Key to a specific room (database: mydb)
```

When Spring needs a DB connection for your repository, it calls:
`MongoDatabaseFactory.getMongoDatabase()` → returns the `mydb` database handle.

---

## What is MongoTemplate?

`MongoTemplate` is a convenience wrapper around `MongoDatabaseFactory`.

It lets you do things like:
```java
mongoTemplate.save(document)
mongoTemplate.find(query, AuditLog.class)
mongoTemplate.remove(query, AuditLog.class)
```

Behind the scenes it:
1. Gets a connection from `MongoDatabaseFactory`.
2. Converts your Java object to BSON (MongoDB's binary JSON format).
3. Runs the MongoDB command.
4. Converts the BSON result back to your Java object.

Your Repositories use `MongoTemplate` internally — you just never see it.

---

## How Repositories Work Internally

When you write:

```java
public interface AuditLogRepository extends MongoRepository<AuditLog, String> { }
```

At startup, Spring does this:

```
Spring finds your interface
      ↓
Spring creates a class (at runtime, in memory) that implements it:

  class AuditLogRepositoryImpl implements AuditLogRepository {

      public AuditLog save(AuditLog doc) {
          mongoTemplate.save(doc);  // ← uses MongoTemplate internally
      }

      public Optional<AuditLog> findById(String id) {
          return mongoTemplate.findById(id, AuditLog.class);
      }
      // ... etc
  }
      ↓
Spring registers this generated class as a Bean
```

You never write this class. Spring generates it automatically.
This is called **Spring Data's Repository abstraction**.

---

## How @Transactional Proxy Works (Deeper Look)

When Spring sees `@Transactional` on your Service class, at startup
it does NOT register your Service bean directly. Instead:

```
Your Service class
      ↓
Spring wraps it in a CGLIB Proxy (a subclass generated at runtime)
      ↓
The Proxy is what gets registered as the Bean
```

CGLIB is a library that generates subclasses of your class at runtime.
The generated proxy looks like this conceptually:

```
class YourServiceProxy extends YourService {

    @Override
    public void saveUserAndLog(User user) {

        // 1. Get transaction from MongoTransactionManager
        TransactionStatus status = txManager.getTransaction(definition);

        try {
            // 2. Call YOUR actual method
            super.saveUserAndLog(user);

            // 3. Everything worked — commit
            txManager.commit(status);

        } catch (RuntimeException ex) {
            // 4. Something failed — rollback
            txManager.rollback(status);
            throw ex;
        }
    }
}
```

You never write this. Spring generates it automatically
because you wrote `@Transactional`.

---

## What MongoTransactionManager Does During a Transaction

When `txManager.getTransaction(definition)` is called:

```
MongoTransactionManager
      ↓
Calls MongoDatabaseFactory.getSession()
      ↓
MongoDB opens a Client Session
(a special object that tracks all operations in this transaction)
      ↓
All repository calls inside your method use this session
      ↓
txManager.commit(status)
      → session.commitTransaction()
      → MongoDB permanently saves all changes

OR

txManager.rollback(status)
      → session.abortTransaction()
      → MongoDB discards all changes as if they never happened
```

---

## @Document Mapping — How Java Becomes BSON

When you annotate a class with `@Document`:

```java
@Document(collection = "audit_logs")
public class AuditLog {
    @Id
    private String id;
    private String event;
    private Instant timestamp;
}
```

Spring Data creates a **MappingContext** that knows:
- `AuditLog.class` → collection `audit_logs`
- `id` field → `_id` in BSON
- `event` field → `event` in BSON
- `Instant timestamp` → converted to `BsonDateTime`

When you call `save(auditLog)`:
```
Java Object                BSON Document (stored in MongoDB)
──────────────             ──────────────────────────────────
id = "abc123"      →       { "_id": "abc123",
event = "LOGIN"    →         "event": "LOGIN",
timestamp = now    →         "timestamp": ISODate("2026-10-01") }
```

This conversion is done by `MongoConverter` (auto-created by Spring Boot).

---

## Summary for Intermediate Level

```
MongoClient         → Manages physical connections (connection pool)
MongoDatabaseFactory → Provides access to specific database
MongoTemplate       → Runs MongoDB operations (used by repositories internally)
MongoTransactionManager → Controls transaction lifecycle (YOU declare this)
CGLIB Proxy         → Spring-generated wrapper that adds @Transactional behaviour
Client Session      → MongoDB's "shopping cart" that holds uncommitted operations
MappingContext      → Converts Java objects ↔ BSON documents
```

---
---

# 🔴 LEVEL 3: 5 Years of Experience
### (Internals, design decisions, pitfalls, production concerns)

---

## Spring's Transaction Abstraction Layer

`@Transactional` works through Spring's `PlatformTransactionManager` interface.
This is an **abstraction** — Spring does not care if you are using:
- `JpaTransactionManager` (for relational DBs)
- `MongoTransactionManager` (for MongoDB)
- `JtaTransactionManager` (for XA/distributed transactions)
- `KafkaTransactionManager` (for Kafka)

The contract is the same:
```java
public interface PlatformTransactionManager {
    TransactionStatus getTransaction(TransactionDefinition definition);
    void commit(TransactionStatus status);
    void rollback(TransactionStatus status);
}
```

`MongoTransactionManager` implements this interface and maps these calls
to MongoDB's `ClientSession` API:
- `getTransaction()` → `client.startSession()` + `session.startTransaction()`
- `commit()` → `session.commitTransaction()`
- `rollback()` → `session.abortTransaction()`

---

## Transaction Synchronization and ThreadLocal

Spring's transaction infrastructure uses `TransactionSynchronizationManager`
which stores the active transaction state in a **ThreadLocal**.

```
Thread 1 (Request 1)                Thread 2 (Request 2)
────────────────────                ────────────────────
ThreadLocal: session = S1           ThreadLocal: session = S2
  │                                   │
  ▼                                   ▼
Repository uses S1                  Repository uses S2
(completely isolated)               (completely isolated)
```

This is how Spring ensures transaction isolation across concurrent requests
without you passing a session object around explicitly.

When `MongoTemplate` executes an operation inside a `@Transactional` method:
1. It checks `TransactionSynchronizationManager` for an active session.
2. If found: it uses that session (participates in existing transaction).
3. If not found: it executes without a session (no transaction context).

---

## Transaction Propagation — The Real Behaviour

`@Transactional` has a `propagation` attribute that controls what happens
when a transactional method calls another transactional method.

```java
// Default: REQUIRED
@Transactional(value = "mongoTxManager", propagation = Propagation.REQUIRED)
```

| Propagation | Behaviour |
|---|---|
| `REQUIRED` (default) | Join existing transaction. If none, create new one. |
| `REQUIRES_NEW` | Always create a NEW transaction. Suspend existing one. |
| `NESTED` | Create a savepoint within existing transaction. |
| `SUPPORTS` | Use existing transaction if present. Otherwise no transaction. |
| `NOT_SUPPORTED` | Always run without transaction. Suspend existing one. |
| `MANDATORY` | Must have existing transaction. Throw if none. |
| `NEVER` | Must NOT have existing transaction. Throw if one exists. |

**MongoDB-specific gotcha with `REQUIRES_NEW`:**
MongoDB does not support nested sessions on the same connection.
`REQUIRES_NEW` will suspend the outer session and create an independent
inner session — this works BUT the inner transaction commits independently.
If the outer transaction later rolls back, the inner transaction is NOT rolled back.

---

## The Self-Invocation Trap

The most common senior developer mistake:

```java
@Service
public class AuditService {

    public void processOrder(Order order) {
        // This calls another method IN THE SAME CLASS
        this.saveLog(order);  // ← @Transactional will NOT work here!
    }

    @Transactional("mongoTxManager")
    public void saveLog(Order order) {
        auditRepository.save(new AuditLog(order.getId()));
    }
}
```

**Why it fails:**
- Spring injects the CGLIB Proxy of `AuditService`, not the real class.
- When `processOrder` calls `this.saveLog()`, it is calling the REAL object's
  method, bypassing the proxy entirely.
- The proxy never intercepts the call → no transaction is opened.

**Fix options:**
1. Move `saveLog` to a different Service class.
2. Inject `AuditService` into itself via `@Autowired` (self-injection of proxy).
3. Use `AopContext.currentProxy()` (requires `exposeProxy = true` on `@EnableAspectJAutoProxy`).

---

## MongoDB Read Concern and Write Concern in Transactions

When a transaction is active, MongoDB uses specific read/write concerns:

```
Read Concern:  "snapshot"
  → Reads see data as of the transaction's start timestamp.
  → Prevents dirty reads and non-repeatable reads.

Write Concern: "majority"
  → Write is acknowledged only when majority of replica set nodes confirm.
  → Ensures durability even if primary fails.
```

You can customize this in `MongoTransactionManager`:
```java
@Bean
MongoTransactionManager mongoTxManager(MongoDatabaseFactory dbFactory) {
    TransactionOptions txOptions = TransactionOptions.builder()
        .readConcern(ReadConcern.SNAPSHOT)
        .writeConcern(WriteConcern.MAJORITY)
        .readPreference(ReadPreference.primary())
        .build();
    return new MongoTransactionManager(dbFactory, txOptions);
}
```

---

## Transaction Timeout and Oplog Window

MongoDB transactions have a **default maximum runtime of 60 seconds**
(controlled by `transactionLifetimeLimitSeconds` on the MongoDB server).

If your transaction runs longer than 60 seconds:
- MongoDB **automatically aborts** the transaction.
- Spring receives a `MongoCommandException` with code `290` (TransactionExceededLifetimeLimitSeconds).

You can configure timeout per transaction:
```java
@Transactional(value = "mongoTxManager", timeout = 30)  // 30 seconds
```

**Production concern — Oplog window:**
The replica set's oplog has a finite size. During high write load, old oplog
entries are overwritten. If a transaction reads data that has fallen out of
the oplog window, you get:
```
SnapshotTooOld: snapshot too old
```
Solution: Size your oplog appropriately (`--oplogSize` or `storage.oplogSizeMB`)
based on your peak write throughput × expected transaction duration.

---

## Multi-Database Transactions: Why MongoDB Cannot Join XA/2PC

When you add PostgreSQL + MongoDB together, developers often expect
`@Transactional` to cover both. It cannot — here is the architectural reason:

**XA (Two-Phase Commit) requires:**
1. A Resource Manager that speaks the XA protocol.
2. MongoDB's driver does NOT implement the XA interface.
3. MongoDB's transaction model is session-based, not XA-based.

**The consequence:**
```
@Transactional on a method that touches both PostgreSQL AND MongoDB:
  → Spring uses ONE transaction manager (the @Primary one, e.g., Postgres)
  → MongoDB operations run WITHOUT a transaction (no session opened)
  → If Postgres commits and then MongoDB save fails: data inconsistency
```

**Production-grade solutions:**
1. **Saga Pattern**: Compensating transactions for MongoDB operations.
2. **Transactional Outbox**: Write MongoDB payload to a Postgres `outbox` table
   in the same Postgres transaction. A separate worker reads the outbox and writes
   to MongoDB with retry logic.
3. **Event Sourcing**: Never mutate MongoDB directly; append events to an event
   store and rebuild MongoDB read models from events.

---

## Session Pinning and Performance Impact

Each MongoDB transaction pins to a **specific server session**.
In a sharded cluster, this means:
- All operations in a transaction must go to the same mongos/shard.
- Cross-shard transactions are supported since MongoDB 4.2 but are expensive.
- They require a two-phase commit at the MongoDB level (oplog-coordinated).

For high-throughput services:
- Keep transactions **short** (milliseconds, not seconds).
- Avoid network calls inside `@Transactional` methods.
- Do NOT perform heavy computation inside a transaction.

---

## Spring's ReactiveMongoTransactionManager (Bonus)

For reactive stacks (Spring WebFlux + Reactive MongoDB):
- ThreadLocal-based `TransactionSynchronizationManager` does not work
  because reactive pipelines switch threads.
- Spring provides `ReactiveMongoTransactionManager` which uses
  **Reactor's Context** instead of ThreadLocal to propagate transaction state.
- You use `@Transactional` the same way, but the underlying mechanism is
  completely different — context propagation through the reactive chain.

---

## Production Checklist for MongoDB Transactions in Spring Boot

```
Infrastructure:
  [ ] MongoDB running as Replica Set (NOT standalone)
  [ ] Oplog sized appropriately for peak write load
  [ ] MongoDB version 4.0+ (multi-document transactions supported)
  [ ] For sharded clusters: MongoDB 4.2+

Spring Configuration:
  [ ] MongoTransactionManager declared as a named Bean
  [ ] @Transactional always names the manager explicitly
  [ ] @Primary assigned to the most-used transaction manager
  [ ] No self-invocation of @Transactional methods

Transaction Design:
  [ ] Transactions are short (< 5 seconds ideally, hard limit 60s)
  [ ] No external HTTP calls inside @Transactional methods
  [ ] No Thread.sleep() or blocking calls inside transactions
  [ ] rollbackFor = Exception.class if you need checked exception rollback

Multi-DB Awareness:
  [ ] MongoDB does NOT participate in XA/JTA transactions
  [ ] Use Saga/Outbox pattern for cross-database consistency
  [ ] Each database has its own @Transactional manager qualifier
```

---

## The Complete Internal Call Stack (For Reference)

```
YourService.saveLog() called
      ↓
CglibAopProxy intercepts the call
      ↓
TransactionInterceptor.invoke()
      ↓
MongoTransactionManager.getTransaction()
      ↓
SimpleMongoClientDatabaseFactory.getSession()
      ↓
MongoClient.startSession()         [MongoDB Wire Protocol]
      ↓
ClientSession.startTransaction()   [MongoDB Wire Protocol]
      ↓
TransactionSynchronizationManager.bindResource(session)  [ThreadLocal]
      ↓
Your actual method body runs
      ↓
MongoTemplate.save(document)
      ↓
TransactionSynchronizationManager.getResource()  [Gets session from ThreadLocal]
      ↓
Uses session for the insert command  [MongoDB Wire Protocol]
      ↓
Method returns (no exception)
      ↓
MongoTransactionManager.commit()
      ↓
ClientSession.commitTransaction()   [MongoDB Wire Protocol]
      ↓
TransactionSynchronizationManager.unbindResource()  [ThreadLocal cleared]
      ↓
Session closed
```

---

## Final Summary Across All 3 Levels

| Concept | Beginner | Intermediate | Advanced |
|---|---|---|---|
| @Transactional | All or Nothing | CGLIB Proxy wraps method | AOP interceptor + PlatformTransactionManager abstraction |
| MongoClient | Connects to MongoDB | Connection pool manager | Wire protocol handler, session factory |
| Transaction | Undo button | MongoDB Client Session | Read/Write concern, snapshot isolation |
| Rollback | Cancels changes | abortTransaction() called | ThreadLocal cleared, session closed |
| Replica Set needed | Undo button requirement | oplog enables sessions | snapshot read concern requires oplog |
| Multi-DB | Not possible with one @Transactional | Each DB needs own manager | XA not supported; use Saga/Outbox pattern |

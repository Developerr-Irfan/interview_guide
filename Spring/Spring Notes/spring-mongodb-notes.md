# Spring Boot + MongoDB: How It Actually Works (Step by Step Notes)

---

## Chapter 1: The Big Picture — What Happens When Spring Boot Starts

When you press **Run** on your Spring Boot application, a sequence of events fires automatically:

```
You press Run
      │
      ▼
JVM starts → Spring Application Context boots up
      │
      ▼
Spring scans all your classes and configuration
      │
      ▼
Spring reads application.properties
      │
      ▼
Spring sees: "spring.data.mongodb.uri=..."
      │
      ▼
Spring Auto-Configuration kicks in
      │
      ├──▶ Creates MongoClient
      ├──▶ Creates MongoDatabaseFactory
      ├──▶ Creates MongoTemplate
      └──▶ Scans for @Document and Repository classes
```

> **Key Concept:** Spring Boot's Auto-Configuration is just a set of pre-written
> configuration classes that activate based on what dependencies and properties
> you have. When it sees `spring-boot-starter-data-mongodb` in pom.xml AND a
> MongoDB URI in properties — it auto-wires everything.

---

## Chapter 2: What is the Spring Application Context?

Think of the **Application Context** as a giant container (like a box) that holds
every object your application needs. Spring creates and manages these objects —
you never use `new SomeClass()` manually.

Every object inside this container is called a **Bean**.

```
┌─────────────────────────────────────────────┐
│         Spring Application Context          │
│                                             │
│  ┌────────────┐    ┌──────────────────────┐ │
│  │ MongoClient│    │ MongoDatabaseFactory │ │
│  └────────────┘    └──────────────────────┘ │
│                                             │
│  ┌──────────────┐  ┌──────────────────────┐ │
│  │ MongoTemplate│  │MongoTransactionManager│ │
│  └──────────────┘  └──────────────────────┘ │
│                                             │
│  ┌────────────────┐  ┌───────────────────┐  │
│  │ YourRepository │  │   YourService     │  │
│  └────────────────┘  └───────────────────┘  │
└─────────────────────────────────────────────┘
```

Spring creates these beans in the **correct order** based on their dependencies.
For example, `MongoDatabaseFactory` needs `MongoClient` first — Spring figures
this out automatically.

---

## Chapter 3: Step-by-Step — What Each Layer Does

### Layer 1: `MongoClient`

**What it is:** The actual connection to your MongoDB server.

**What Spring does:**
1. Reads `spring.data.mongodb.uri` from `application.properties`.
2. Parses the URI: host (`127.0.0.1`), port (`27017`), database (`mydb`),
   replica set name (`rs0`).
3. Creates a `MongoClient` object that holds a **connection pool**
   (a set of reusable connections to MongoDB).

**Connection Pool explained simply:**
- Instead of opening and closing a new connection every time you query MongoDB
  (which is slow), Spring keeps a pool of 10-20 connections ready.
- When your code queries MongoDB, it borrows a connection, uses it, and returns it.

```
Your Code
    │
    ▼
MongoClient (holds connection pool)
    │
    ├── Connection 1 ──▶ MongoDB Server (27017)
    ├── Connection 2 ──▶ MongoDB Server (27017)
    ├── Connection 3 ──▶ MongoDB Server (27017)
    └── ...
```

---

### Layer 2: `MongoDatabaseFactory`

**What it is:** A factory that gives you access to a specific database inside MongoDB.

**What Spring does:**
- Takes the `MongoClient` created above.
- Binds it to the specific database name from your URI (`mydb`).
- Every time something needs to talk to MongoDB, it asks the factory for a
  connection to that specific database.

**Simple analogy:**
- `MongoClient` = The key to the building (MongoDB server)
- `MongoDatabaseFactory` = The key to a specific room (your database)

---

### Layer 3: `MongoTemplate`

**What it is:** The main tool Spring gives you to run MongoDB operations manually
(insert, find, update, delete) without writing raw MongoDB commands.

**What Spring does:**
- Takes `MongoDatabaseFactory`.
- Wraps it in a higher-level API so you can do things like:
  `mongoTemplate.save(object)` instead of writing raw MongoDB commands.

**When do you use MongoTemplate vs Repository?**

| MongoTemplate | Repository |
|---|---|
| Complex custom queries | Simple CRUD operations |
| Aggregation pipelines | `findById`, `save`, `delete` |
| You write the query logic | Spring generates the query for you |

---

### Layer 4: `MongoTransactionManager` (You Create This)

**What it is:** The component that controls when a transaction starts, commits,
or rolls back in MongoDB.

**Why Spring does NOT auto-create it:**
Spring Boot is conservative. It auto-creates infrastructure beans (connections,
templates) but leaves transaction behaviour to **you** because:
- Not every app needs transactions.
- You may have multiple transaction managers and Spring does not know which one
  to make the default.

**What happens when you declare it in `MongoConfig.java`:**
1. Spring sees you declared a `MongoTransactionManager` bean.
2. When any method annotated with `@Transactional("mongoTxManager")` is called,
   Spring asks this manager to open a session.
3. The manager opens a **MongoDB Client Session** (a special object that groups
   operations into one transaction).
4. All MongoDB operations inside the method share that session.
5. At the end: manager calls `commitTransaction()` or `abortTransaction()`.

---

## Chapter 4: How `@Transactional` Actually Works Internally

This is the most important chapter. Most people use `@Transactional` without
understanding what Spring does behind the scenes.

### Step 1: Spring Creates a Proxy

When Spring sees `@Transactional` on your service class, it does NOT call your
class directly. It creates a **Proxy** — a wrapper around your class.

```
Your Code calls YourService.saveDocument()
          │
          ▼
    Spring Proxy (invisible wrapper)
          │
          ├──▶ Step A: Ask MongoTransactionManager to START transaction
          │              (opens a MongoDB session)
          │
          ├──▶ Step B: Call YOUR actual method
          │              (your code runs here)
          │
          └──▶ Step C: Did an exception happen?
                   │
                   ├── NO  ──▶ MongoTransactionManager.commit()
                   │              (saves all changes to MongoDB)
                   │
                   └── YES ──▶ MongoTransactionManager.rollback()
                                  (cancels ALL changes — nothing saved)
```

> **Key Learning:** You never write commit or rollback code yourself. The proxy
> does it for you based on whether your method threw an exception.

---

### Step 2: What a MongoDB Session Is

When a transaction starts, MongoDB creates a **Session** object. Think of it
like a shopping cart:
- Everything you add to the cart (insert, update, delete) is remembered but
  NOT confirmed yet.
- **Commit** = You check out (pay) → all changes are saved permanently.
- **Rollback** = You abandon the cart → nothing is saved, as if nothing happened.

```
Session starts
      │
      ├──▶ Insert Document A  (held in session, not saved yet)
      ├──▶ Update Document B  (held in session, not saved yet)
      ├──▶ Delete Document C  (held in session, not saved yet)
      │
      ▼
Exception? NO  →  COMMIT  →  A inserted, B updated, C deleted (all permanent)
Exception? YES →  ROLLBACK → Nothing happened. DB is unchanged.
```

---

### Step 3: Why Replica Set is Required for Sessions

MongoDB sessions (and therefore transactions) require a **replica set** because:

- In a standalone MongoDB: There is no **oplog** (operation log).
- The oplog is MongoDB's internal record of every change, used to coordinate
  commits and rollbacks across the session.
- Without the oplog, MongoDB cannot track what to undo during a rollback.
- The replica set creates and maintains the oplog automatically.

```
Standalone MongoDB:
  No oplog → No session support → @Transactional throws error

Replica Set MongoDB:
  oplog exists → Sessions work → @Transactional works ✅
```

This is exactly the error you saw in the logs earlier:
`Collection [local.oplog.rs] not found` — MongoDB was looking for the oplog
but could not find it because the replica set was not initialized yet.

---

## Chapter 5: The `@Document` Class — How Spring Maps Java to MongoDB

### What is a Document?

In MongoDB, data is stored as **JSON-like documents** inside **Collections**.

```
MongoDB Database (mydb)
      │
      └── Collection: audit_logs
              │
              ├── { "_id": "abc123", "event": "LOGIN", "time": "..." }
              ├── { "_id": "def456", "event": "LOGOUT", "time": "..." }
              └── { "_id": "ghi789", "event": "ORDER", "time": "..." }
```

### What `@Document` Does

When you annotate a Java class with `@Document(collection = "audit_logs")`:
- Spring Data MongoDB knows: *"This Java class maps to the `audit_logs` collection."*
- When you call `repository.save(auditLog)`, Spring serializes your Java object
  into a JSON document and inserts it into `audit_logs`.
- When you call `repository.findById("abc123")`, Spring fetches the JSON document
  and deserializes it back into your Java object.

### Field Mapping Rules

| Java Class Field | MongoDB Document Field |
|---|---|
| `String id` with `@Id` | `_id` (MongoDB's primary key) |
| `String event` | `event` |
| `Instant timestamp` | `timestamp` |
| `int count` | `count` |

Spring handles the conversion automatically. You never write JSON manually.

---

## Chapter 6: The Repository — How Spring Generates Queries

When you create an interface like:

```
YourRepository extends MongoRepository<AuditLog, String>
```

Spring does something remarkable at startup:
1. It finds your interface.
2. It creates a **real implementation class** for it at runtime (you never write this).
3. It registers that implementation as a Bean in the Application Context.

```
Your Interface (you write)
MongoRepository<AuditLog, String>
      │
      ▼
Spring Data generates implementation at runtime
      │
      ├── save(entity)       →  db.audit_logs.insertOne({...})
      ├── findById(id)       →  db.audit_logs.findOne({_id: id})
      ├── findAll()          →  db.audit_logs.find({})
      ├── deleteById(id)     →  db.audit_logs.deleteOne({_id: id})
      └── count()            →  db.audit_logs.countDocuments()
```

**The `<AuditLog, String>` generic types mean:**
- `AuditLog` = The document class this repository manages.
- `String` = The type of the `@Id` field (MongoDB uses String ObjectIds).

---

## Chapter 7: The Service Layer — Putting It All Together

The **Service** is where your business logic lives and where `@Transactional` is placed.

### The Rule: Where to Put `@Transactional`

| Layer | Put `@Transactional`? |
|---|---|
| Controller | ❌ No — controllers handle HTTP, not business logic |
| Service | ✅ Yes — this is where business operations happen |
| Repository | ❌ No — repositories handle single DB operations |

### How the Service Connects Everything

```
HTTP Request
      │
      ▼
Controller
      │  calls
      ▼
Service (has @Transactional)
      │         │
      │         ▼
      │   Spring Proxy opens MongoDB transaction (session starts)
      │         │
      │   Your method runs
      │         │
      ├──▶ Repository.save(doc1)   ─▶ MongoDB (held in session)
      ├──▶ Repository.save(doc2)   ─▶ MongoDB (held in session)
      │         │
      │   Method ends successfully
      │         │
      │   Spring Proxy commits (both docs saved)
      │
      ▼
Response returned to Controller
```

---

## Chapter 8: What Happens During a Rollback — Real Scenario

**Scenario:** You want to save 2 audit log documents. The second one fails.

```
WITHOUT @Transactional:
  save(doc1) → Saved ✅ (permanently in DB)
  save(doc2) → FAILS ❌
  Result: doc1 is in the DB, doc2 is not.
  Your data is INCONSISTENT.

WITH @Transactional:
  Session opens
  save(doc1) → Held in session (not committed yet)
  save(doc2) → FAILS ❌  Exception thrown!
  Spring Proxy catches exception → ROLLBACK
  Result: doc1 is also cancelled. DB is unchanged.
  Your data is CONSISTENT.
```

This is exactly why transactions exist — to guarantee **all or nothing**.

---

## Chapter 9: Full Flow Diagram — Everything Together

```
[application.properties]
         │
         │  Spring reads URI
         ▼
[MongoClient Bean]          ← Auto-created by Spring Boot
         │
         │  wraps
         ▼
[MongoDatabaseFactory Bean] ← Auto-created by Spring Boot
         │                │
         │                └──────────────────────────────────┐
         │  wraps                                             │
         ▼                                                    ▼
[MongoTemplate Bean]        ← Auto-created       [MongoTransactionManager]
         │                                            ← YOU create this in MongoConfig.java
         │
         ▼
[Repository Bean]           ← Spring generates implementation at runtime
         │
         │  used by
         ▼
[Service Bean]
  @Transactional("mongoTxManager")
         │
         │  When called
         ▼
[Spring Proxy]
  1. Opens MongoDB Session via MongoTransactionManager
  2. Calls your actual method
  3. Commits OR Rollbacks based on exception
```

---

## Chapter 10: Quick Reference — All Annotations Explained

| Annotation | Where Used | What Spring Does |
|---|---|---|
| `@Document(collection="name")` | Java class | Maps class to MongoDB collection |
| `@Id` | Field in document class | Maps field to MongoDB `_id` |
| `@Configuration` | Config class | Tells Spring this class declares Beans |
| `@Bean` | Method in config class | The return value becomes a Bean in Application Context |
| `@Transactional("txManager")` | Service method | Spring wraps method in proxy; opens/commits/rollbacks transaction |
| `@Service` | Service class | Marks class as a Spring Bean (business logic layer) |
| `@Repository` | Repository class | Marks class as a Spring Bean (data access layer) |

---

## Summary of the Complete Journey

```
1. You add dependency → Spring knows MongoDB is involved

2. You add URI to properties → Spring knows WHERE MongoDB is
                               and WHAT database to use

3. Spring Auto-Configuration → Creates MongoClient, MongoDatabaseFactory,
                                MongoTemplate automatically

4. You create MongoConfig.java → Creates MongoTransactionManager
                                  (Spring could not do this automatically)

5. You create @Document class → Defines your data shape
                                 Spring knows how to serialize/deserialize

6. You create Repository → Spring generates full CRUD implementation
                            at runtime (no code needed from you)

7. You create Service → Your business logic lives here
                         @Transactional("mongoTxManager") makes Spring
                         open/commit/rollback sessions automatically

8. You call the Service → Spring Proxy intercepts the call,
                           manages the transaction,
                           and guarantees all-or-nothing behaviour
```

---

> **The Most Important Takeaway:**
> Spring Boot does a LOT automatically — but it stops short of creating the
> `MongoTransactionManager` because that is a deliberate design decision about
> how your app handles transactions. That one bean is YOUR responsibility to
> declare. Everything else — Spring handles for you.

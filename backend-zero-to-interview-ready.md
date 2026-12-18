# Backend Developer: Zero to Advanced, Interview-Ready Master Guide

Goal: start as a complete beginner, finish able to clear senior backend and full-stack interviews (product companies, FAANG style, Gulf region, startups).

How this guide works
- 10 stages. Each stage builds on the previous one. Do not skip.
- Every topic has: What to learn, Why interviewers ask it, and Must-answer interview questions.
- Every stage ends with a Stage Gate: a small test. Pass it before moving on.
- Rule of mastery: you know a topic only when you can explain it simply, draw it, code it, and defend the tradeoffs.

---

## STAGE 0: Learning Foundations (Week 1)

### 0.1 How to Study Effectively
- Active recall: close the notes, write what you remember
- Spaced repetition: revise after 1 day, 3 days, 7 days, 21 days
- Feynman method: explain it to an imaginary beginner in plain words
- Build after every topic, even a tiny program
- Keep one notebook per stage and one mistakes list

### 0.2 Set Up Your Environment
- Install JDK 21, IntelliJ IDEA, Git, Docker Desktop, Postman, DBeaver
- Learn a Linux terminal (or WSL on Windows)
- Create a GitHub account and push everything you build
- Create a notes repository in Markdown

### 0.3 What is a Backend Developer?
- Frontend vs backend vs full stack
- What happens behind a button click: UI, API, service, database
- Responsibilities: APIs, business logic, data storage, security, performance, reliability
- Career ladder: junior, mid, senior, staff, and what changes at each step

---

## STAGE 1: Programming and Computer Science Basics (Weeks 2 to 6)

### 1.1 How a Computer Works
- CPU, RAM, disk, cache, operating system
- Binary, bytes, characters, Unicode and UTF-8
- Compiler vs interpreter vs virtual machine
- Stack memory vs heap memory
- Process vs thread

### 1.2 Programming Basics (using Java)
- Variables, data types, primitives vs objects
- Operators, type casting, overflow
- Conditions: if, switch
- Loops: for, while, do-while, enhanced for
- Methods: parameters, return types, overloading
- Arrays, strings, StringBuilder
- Pass by value in Java (a classic confusion)
- Reading input, printing output

### 1.3 Object Oriented Programming
- Class and object, constructor, this keyword
- Encapsulation, inheritance, polymorphism, abstraction with real examples
- Method overloading vs overriding
- Interface vs abstract class
- static, final, instance initializers
- Composition over inheritance
- Immutability and how to build an immutable class

Interview questions
1. Four pillars of OOP with a real project example for each.
2. Overloading vs overriding. Can you override a static method?
3. Abstract class vs interface, and when to choose which?
4. Why is String immutable? What is the String pool?
5. Why must you override hashCode when you override equals?
6. Is Java pass by value or pass by reference?

### 1.4 Data Structures (learn, implement, then use)
- Array and dynamic array (how ArrayList grows)
- Linked list: singly, doubly, reversing, cycle detection
- Stack and queue, deque
- Hash table: hash function, collision handling, load factor, rehashing
- Trees: binary tree, binary search tree, traversals (inorder, preorder, postorder, level order)
- Balanced trees: AVL, Red-Black tree idea
- B-tree and B+ tree (why databases use them)
- Heap and priority queue
- Graph: adjacency list, adjacency matrix
- Trie
- Bloom filter

### 1.5 Algorithms
- Time and space complexity: constant, logarithmic, linear, n log n, quadratic, exponential
- Searching: linear, binary search and its variations
- Sorting: bubble, insertion, selection, merge, quick, heap, counting
- Recursion and backtracking
- Two pointers, sliding window, prefix sum, fast and slow pointers
- Greedy approach
- Dynamic programming: memoization vs tabulation, knapsack, longest common subsequence
- Graph algorithms: BFS, DFS, topological sort, shortest path (Dijkstra), union find
- Bit manipulation basics

Practice plan
- Month 1: 40 easy problems (arrays, strings, hash maps)
- Month 2 to 3: 80 medium problems (two pointers, trees, graphs, binary search)
- Month 4 onward: 40 hard problems plus timed mock interviews
- Pattern list to cover: arrays and hashing, two pointers, sliding window, stack, binary search, linked list, trees, heap, backtracking, graphs, dynamic programming, intervals

Interview questions
1. HashMap vs TreeMap vs LinkedHashMap with complexities.
2. Reverse a linked list, detect a cycle, find the middle.
3. Explain quick sort and its worst case.
4. Find the top K frequent elements.
5. Design an LRU cache (HashMap plus doubly linked list).
6. Why are B+ trees used in database indexes?

### 1.6 Linux and Git
- Linux: ls, cd, cat, grep, find, awk, sed, tail -f, ps, top, kill, chmod, chown, curl, ssh, scp
- Permissions, users, processes, services (systemd), cron
- Shell scripting basics
- Git: init, add, commit, branch, merge, rebase, stash, cherry-pick, reset vs revert, reflog
- Branching strategies and pull request flow

Interview questions
1. Merge vs rebase.
2. Reset vs revert.
3. How do you find which process is using port 8080?
4. How do you search a pattern across log files and show the count?

### STAGE 1 GATE
- Implement HashMap, LRU cache, and a linked list from scratch
- Solve 40 problems without hints
- Explain Big O of any code you write

---

## STAGE 2: Networking and the Web (Weeks 7 to 10)

### 2.1 Networking Basics
- What is a network, client, server, host
- What is a protocol (agreed rules for communication), with analogies
- OSI model and TCP/IP model, encapsulation
- IP address, IPv4 vs IPv6, public vs private, NAT, subnet, CIDR
- Port, socket
- Latency, bandwidth, throughput

### 2.2 DNS
- Resolution flow, record types (A, AAAA, CNAME, MX, TXT, NS), TTL
- DNS caching and DNS load balancing

### 2.3 TCP and UDP
- Three way handshake, connection teardown
- Reliability, ordering, flow control, congestion control
- UDP use cases
- TIME_WAIT, keep-alive, connection reuse

### 2.4 HTTP in Depth
- What is HTTP, request and response structure
- URL anatomy
- Methods, safe and idempotent
- Status codes (all groups, the common ones in detail)
- Headers (Content-Type, Accept, Authorization, Cache-Control, ETag, CORS headers)
- Cookies and attributes (HttpOnly, Secure, SameSite)
- Caching and validation
- HTTP/1.1 vs HTTP/2 vs HTTP/3
- CORS and the preflight request

### 2.5 Encryption, HTTPS, and TLS
- Symmetric vs asymmetric encryption
- Hashing vs encryption vs encoding
- Digital signature, certificate, CA chain of trust
- What is HTTPS, HTTP vs HTTPS difference
- TLS handshake step by step, TLS 1.2 vs 1.3
- mTLS, HSTS, TLS termination

### 2.6 Infrastructure Around HTTP
- Forward proxy vs reverse proxy
- Load balancers (layer 4 vs layer 7, algorithms)
- CDN, API gateway
- Nginx basics
- WebSocket, Server-Sent Events, long polling

Interview questions
1. What happens when you type a URL and press Enter? (Answer fully: DNS, TCP, TLS, HTTP, server, response, rendering)
2. TCP vs UDP.
3. HTTP vs HTTPS and how TLS works.
4. Cookies vs sessions vs JWT.
5. What is CORS and why does the preflight happen?
6. PUT vs PATCH vs POST, idempotency.
7. HTTP/2 improvements over HTTP/1.1.
8. 401 vs 403, 502 vs 503 vs 504.
9. Forward vs reverse proxy, how load balancers work.

### STAGE 2 GATE
- Capture a request with curl -v and DevTools, explain every header
- Run Nginx as a reverse proxy in front of a small app
- Draw the TLS handshake from memory

---

## STAGE 3: Core Java to Advanced Java (Weeks 11 to 20)

### 3.1 Core Java Essentials
- Exceptions: checked vs unchecked, try-with-resources, custom exceptions, finally behavior
- Generics, bounded types, wildcards, type erasure
- Inner, nested, anonymous classes
- Enums, records, sealed classes
- Object class methods: equals, hashCode, toString, clone
- Wrapper classes, autoboxing, Integer cache
- Varargs, static and instance blocks
- File I/O, NIO, serialization and its dangers
- Reflection and annotations basics

Interview questions
1. final vs finally vs finalize.
2. Checked vs unchecked exceptions, best practices.
3. What is type erasure?
4. Why can a method with try and return still run finally?
5. Integer cache and comparison with double equals.
6. What is serialVersionUID?

### 3.2 Collections Framework
- Hierarchy: Collection, List, Set, Queue, Map
- ArrayList vs LinkedList vs Vector
- HashSet, LinkedHashSet, TreeSet
- HashMap internals: hash, index, bucket, linked list to tree conversion, resize
- ConcurrentHashMap internals (CAS and bin level locking)
- Hashtable vs synchronizedMap vs ConcurrentHashMap
- Comparable vs Comparator
- Fail-fast vs fail-safe iterators, ConcurrentModificationException
- CopyOnWriteArrayList, BlockingQueue types

Interview questions
1. How does HashMap work internally? What happens on collision?
2. What changed in HashMap in Java 8?
3. How does ConcurrentHashMap achieve thread safety?
4. What if you use a mutable object as a key?
5. Comparable vs Comparator.
6. How to make a collection read only?

### 3.3 Modern Java (8 to 21)
- Lambdas, functional interfaces (Predicate, Function, Consumer, Supplier, BiFunction)
- Method references
- Stream API: intermediate vs terminal operations, lazy evaluation, map, filter, flatMap, reduce, collect, groupingBy, partitioningBy
- Parallel streams and when not to use them
- Optional: correct usage and misuse
- CompletableFuture: supplyAsync, thenApply, thenCompose, thenCombine, allOf, exception handling
- Date and Time API
- var, text blocks, switch expressions, records, pattern matching, sealed types
- Virtual threads and structured concurrency (Java 21)

Interview questions
1. map vs flatMap.
2. Are streams lazy? What triggers execution?
3. Stream vs parallel stream, risks.
4. Optional dos and don'ts.
5. CompletableFuture chaining and error handling.
6. Virtual threads vs platform threads.
7. Write: group employees by department and find the highest salary in each.

### 3.4 Multithreading and Concurrency
- Thread lifecycle, Runnable vs Callable vs Thread
- synchronized (method, block, class level), intrinsic locks
- volatile and visibility, happens-before, Java Memory Model
- wait, notify, notifyAll
- Locks: ReentrantLock, ReadWriteLock, StampedLock
- Atomic classes and CAS
- ExecutorService, ThreadPoolExecutor parameters (core, max, queue, rejection policy), ForkJoinPool
- Synchronizers: CountDownLatch, CyclicBarrier, Semaphore, Phaser, Exchanger
- ThreadLocal and memory leaks
- Deadlock, livelock, starvation: causes and prevention
- Producer consumer implementation
- Thread safe singleton (double checked locking)

Interview questions
1. synchronized vs ReentrantLock.
2. What does volatile guarantee and not guarantee?
3. How does ThreadPoolExecutor decide to create a thread or queue a task?
4. How do you detect and avoid a deadlock?
5. Implement producer consumer with BlockingQueue and with wait notify.
6. CountDownLatch vs CyclicBarrier.
7. How would you size a thread pool for CPU bound vs I/O bound work?

### 3.5 JVM Internals and Performance
- JDK, JRE, JVM
- Class loading and loaders, delegation model
- Memory areas: heap (eden, survivor, old), metaspace, stack, PC register, native memory
- Garbage collectors: Serial, Parallel, CMS history, G1, ZGC, Shenandoah, when to use which
- GC roots, reachability, stop the world
- JIT: interpreter, C1, C2, tiered compilation
- Memory leak patterns in Java
- Tuning flags: Xms, Xmx, GC selection, reading GC logs
- Tools: jps, jstack, jmap, jstat, jcmd, JFR, VisualVM, Eclipse MAT
- Debugging OutOfMemoryError, high CPU, thread dumps

Interview questions
1. Explain JVM memory structure.
2. How does garbage collection work? G1 vs ZGC.
3. How do you debug a production OutOfMemoryError?
4. What is a memory leak in Java? Give examples.
5. How do you find which thread is using high CPU?
6. What is the difference between stack and heap?

### 3.6 Design Principles and Patterns
- SOLID with code examples
- DRY, KISS, YAGNI, law of Demeter
- Creational: Singleton, Factory, Abstract Factory, Builder, Prototype
- Structural: Adapter, Decorator, Proxy, Facade, Composite
- Behavioral: Strategy, Observer, Template Method, Command, Chain of Responsibility, State
- Dependency injection and inversion of control
- Low level design practice: parking lot, elevator, library system, BookMyShow, splitwise, LRU cache, rate limiter

Interview questions
1. Explain SOLID with examples.
2. Singleton: all ways to implement and break it.
3. Strategy vs State.
4. Where have you used a design pattern in a real project?
5. Design a parking lot (classes, relationships, extensibility).

### STAGE 3 GATE
- Write a custom thread pool and a thread safe cache
- Take a heap dump of a leaking app and find the leak
- Solve 3 low level design problems with clean code

---

EOF
wc -l /mnt/user-data/outputs/backend-zero-to-interview-ready.md## STAGE 4: Spring Ecosystem (Weeks 21 to 30)

### 4.1 Spring Core
- Why Spring exists: IoC and dependency injection
- IoC container: BeanFactory vs ApplicationContext
- Bean definition, scopes (singleton, prototype, request, session, application)
- Bean lifecycle: instantiation, population, Aware callbacks, BeanPostProcessor, init, destroy
- Injection types: constructor, setter, field, and why constructor injection is preferred
- Component scanning, stereotype annotations, Java based configuration, @Bean
- @Qualifier, @Primary, @Lazy, @DependsOn
- Circular dependency: why it happens and how to fix it
- Profiles, @Value, @ConfigurationProperties, Environment
- Events and listeners

Interview questions
1. Explain IoC and DI. Benefits?
2. Bean lifecycle step by step.
3. Singleton bean scope vs Singleton pattern.
4. Constructor vs field injection.
5. How does Spring resolve circular dependencies?
6. Injecting a prototype bean into a singleton: what happens?
7. BeanFactory vs ApplicationContext.

### 4.2 Spring AOP and Proxies
- Cross cutting concerns: logging, transactions, security, metrics
- Aspect, advice, pointcut, join point, weaving
- JDK dynamic proxy vs CGLIB
- How @Transactional, @Async, @Cacheable work through proxies
- Self invocation problem

Interview questions
1. How does @Transactional work internally?
2. Why does @Transactional not work on a private method or when called from the same class?
3. JDK proxy vs CGLIB, when does Spring use which?

### 4.3 Spring MVC
- DispatcherServlet flow: request, HandlerMapping, HandlerAdapter, controller, ViewResolver or message converter, response
- @Controller vs @RestController
- @RequestMapping family, @PathVariable, @RequestParam, @RequestBody, @RequestHeader
- ResponseEntity and status handling
- Bean Validation: @Valid, @Validated, custom validators
- Global exception handling: @ControllerAdvice, @ExceptionHandler
- Filters vs interceptors vs AOP
- Jackson: serialization, custom serializers, date handling
- File upload and download
- Content negotiation, CORS configuration
- Servlet container basics, thread per request model

Interview questions
1. Walk through the request flow of Spring MVC.
2. Filter vs interceptor.
3. @RequestParam vs @PathVariable.
4. How do you handle exceptions globally?
5. How does Spring convert JSON to an object?
6. What is a servlet? Lifecycle?

### 4.4 Spring Boot
- What Boot adds over Spring: starters, auto-configuration, embedded server
- How auto-configuration works: @SpringBootApplication, @EnableAutoConfiguration, spring.factories or imports file, @Conditional annotations
- Property sources and precedence, application.yml, profiles
- Actuator: health, metrics, info, custom health indicators
- Embedded Tomcat tuning: max threads, connection timeouts
- Logging with SLF4J and Logback, MDC, JSON logs
- Custom starter and custom auto-configuration
- Packaging: executable jar, layered jar, Docker image, GraalVM native basics
- Graceful shutdown, lifecycle hooks (CommandLineRunner)

Interview questions
1. How does Spring Boot auto-configuration work?
2. How do you override an auto-configured bean?
3. Property precedence order.
4. How do you create a custom starter?
5. How do you monitor a Boot app in production?

### 4.5 Spring Data JPA and Hibernate
- ORM idea, JPA vs Hibernate vs Spring Data JPA
- Entity lifecycle: transient, managed, detached, removed
- Persistence context, first level cache, dirty checking, flush modes
- Mappings: one to one, one to many, many to one, many to many, owning side, mappedBy
- Cascade types, orphan removal
- Lazy vs eager fetching, proxies, LazyInitializationException
- The N plus 1 problem and fixes: join fetch, entity graph, batch fetching, DTO projections
- Transactions: propagation levels, isolation, rollback rules, readOnly
- Optimistic locking with @Version, pessimistic locks
- Pagination, sorting, Specifications, @Query, native queries, projections
- Second level cache and query cache
- Schema migration with Flyway or Liquibase
- Equals and hashCode on entities

Interview questions
1. What is the N plus 1 problem and how do you fix it?
2. Lazy vs eager, and the pitfalls.
3. Transaction propagation types, explain REQUIRED vs REQUIRES_NEW.
4. What is the persistence context? Explain dirty checking.
5. save vs saveAndFlush vs persist vs merge.
6. How do you handle concurrent updates (optimistic vs pessimistic)?
7. Why can open session in view be harmful?

### 4.6 Spring Security
- Authentication vs authorization
- Filter chain, SecurityContext, AuthenticationManager, UserDetailsService
- Password encoding with BCrypt
- Session based auth vs token based auth
- JWT: structure, signing, expiry, refresh tokens, revocation problem
- OAuth2 and OpenID Connect: roles, grant types, authorization code with PKCE, client credentials
- Resource server setup, method level security (@PreAuthorize)
- CSRF and CORS in Spring Security
- Integrating Keycloak or another identity provider
- Role based vs permission based access control

Interview questions
1. Explain the Spring Security filter chain.
2. How would you implement JWT authentication?
3. OAuth2 vs OpenID Connect vs SAML.
4. How do you handle JWT logout and revocation?
5. Why store passwords with BCrypt rather than SHA-256?

### 4.7 Async, Scheduling, Messaging in Spring
- @Async and task executors, @Scheduled and distributed scheduling problems (ShedLock, Quartz)
- Spring Kafka, Spring AMQP
- Spring Batch: job, step, reader, processor, writer, chunking, restart

### 4.8 Spring WebFlux and Reactive
- Reactive streams, backpressure, Mono, Flux
- Event loop model with Netty
- When reactive is worth it and when it is not
- Virtual threads as an alternative

### 4.9 Spring Cloud and Microservice Toolkit
- Service discovery (Eureka or Kubernetes DNS), config server
- API gateway (Spring Cloud Gateway)
- OpenFeign, load balancing
- Resilience4j: circuit breaker, retry, bulkhead, rate limiter, time limiter
- Distributed tracing with Micrometer Tracing and OpenTelemetry

### 4.10 Testing
- JUnit 5, Mockito (mock vs spy, argument captors)
- @WebMvcTest, @DataJpaTest, @SpringBootTest, MockMvc
- Testcontainers for PostgreSQL, MongoDB, Kafka, Redis
- Test pyramid, contract tests, mutation testing
- Writing testable code

Interview questions
1. Unit vs integration test, how do you test a repository layer?
2. mock vs spy.
3. How do you test code that calls an external service?

### STAGE 4 GATE
- Build a full REST service: validation, global error handling, JPA with Flyway, security with JWT, tests with Testcontainers, Dockerized
- Reproduce and fix an N plus 1 problem and prove it with SQL logs
- Break and fix a @Transactional self invocation bug on purpose

---

## STAGE 5: Databases (Weeks 31 to 40)

### 5.1 Database Foundations
- What is a database and DBMS
- Relational concepts: tables, keys, constraints
- Normalization (1NF, 2NF, 3NF, BCNF) and when to denormalize
- ER modeling and schema design exercises (e-commerce, banking, booking)

### 5.2 SQL Mastery
- DDL, DML, DQL, DCL, TCL
- All joins, self joins, anti joins
- Aggregation, group by, having
- Window functions: row_number, rank, dense_rank, lag, lead, running totals, partition by
- Subqueries (correlated and uncorrelated), CTEs, recursive CTEs
- UNION vs UNION ALL, EXISTS vs IN, CASE
- Writing efficient queries, avoiding SELECT star
- Classic problems: second highest salary, nth highest, duplicates, running total, consecutive days, top N per group, gaps and islands

Interview questions
1. Inner vs left join with examples.
2. WHERE vs HAVING.
3. Find the second highest salary in three ways.
4. Delete duplicate rows keeping one.
5. EXISTS vs IN, UNION vs UNION ALL.
6. rank vs dense_rank vs row_number.
7. Top 3 earners per department.

### 5.3 Transactions and Concurrency Control
- ACID in depth
- Isolation levels and anomalies: dirty read, non repeatable read, phantom read, lost update, write skew
- MVCC, snapshot isolation
- Locking: row, table, shared, exclusive, SELECT FOR UPDATE, SKIP LOCKED, advisory locks
- Deadlocks in databases and how to avoid them
- Write ahead log, checkpoints, crash recovery
- Two phase commit

Interview questions
1. Explain ACID with an example.
2. Isolation levels and which anomalies each prevents.
3. How does MVCC work in PostgreSQL?
4. How do you implement a job queue in a table safely (SKIP LOCKED)?
5. How would you prevent double booking of a seat?

### 5.4 Indexing and Query Optimization
- How B-tree indexes work, clustered vs non clustered idea
- Composite indexes and column order, leftmost prefix rule
- Covering index, partial index, expression index
- Index types in PostgreSQL: B-tree, Hash, GIN, GiST, BRIN
- When indexes hurt: write cost, low selectivity, bloat
- EXPLAIN and EXPLAIN ANALYZE: seq scan, index scan, bitmap scan, join types (nested loop, hash, merge), cost and rows estimates
- Statistics, VACUUM, ANALYZE, autovacuum, table bloat
- Pagination: offset vs keyset
- Fixing a slow query step by step

Interview questions
1. A query on a million row table is slow. Walk through your investigation.
2. Composite index (a, b, c): which queries use it?
3. Why would the planner ignore an index?
4. Offset vs keyset pagination.
5. What does VACUUM do and why is it needed?

### 5.5 PostgreSQL Deep Dive
- Architecture: postmaster, backend processes, shared buffers, WAL, background writer
- Data types: JSONB, arrays, UUID, timestamptz, enums
- Partitioning: range, list, hash
- Replication: streaming, logical, replicas and lag
- Connection pooling: HikariCP sizing, PgBouncer
- Backups: pg_dump, base backups, point in time recovery
- High availability: Patroni concept, failover
- Extensions: pg_stat_statements, PostGIS, pgvector, full text search
- Monitoring slow queries and locks

Interview questions
1. Why does PostgreSQL need connection pooling?
2. JSONB vs normal columns, when to use each?
3. How does replication work, what is replication lag?
4. How would you migrate a large table with no downtime?

### 5.6 MongoDB Deep Dive
- Document model, BSON, collections vs tables
- Schema design: embed vs reference, patterns (bucket, subset, computed, outlier)
- CRUD, query and update operators, aggregation pipeline stages (match, group, lookup, project, unwind)
- Indexes: single, compound, multikey, text, TTL, partial, wildcard
- Reading explain output
- Replica sets, elections, read preference, write concern, read concern
- Sharding: shard key choice, chunks, balancer, hot shard problem
- Transactions and their limits
- Change streams

Interview questions
1. Embed vs reference: how do you decide?
2. How do you choose a shard key?
3. Explain write concern and read concern.
4. How does a replica set election work?
5. SQL vs MongoDB for a given scenario, justify.

### 5.7 Redis and Caching
- Data structures: string, hash, list, set, sorted set, stream, bitmap, HyperLogLog
- Caching patterns: cache aside, read through, write through, write behind
- TTL and eviction policies (LRU, LFU)
- Cache problems: stampede, penetration, avalanche, hot key and their fixes
- Cache invalidation strategies and consistency with the database
- Persistence: RDB vs AOF
- Replication, sentinel, cluster
- Distributed locks (SET NX with expiry, Redlock debate)
- Rate limiting and leaderboards using Redis
- Spring Cache abstraction

Interview questions
1. Why is Redis fast?
2. Cache aside vs write through.
3. How do you prevent a cache stampede?
4. How do you keep cache and database consistent?
5. Implement a rate limiter with Redis.

### 5.8 Choosing Data Stores
- Relational, document, key value, wide column (Cassandra), graph, search (Elasticsearch), time series
- Decision framework: access pattern, consistency, scale, query flexibility, team skill
- OLTP vs OLAP, data warehouse, columnar storage
- Search basics: inverted index, relevance
- Change data capture with Debezium

Interview questions
1. When would you pick Cassandra over PostgreSQL?
2. How would you add search to an existing PostgreSQL based product?

### STAGE 5 GATE
- Solve 50 SQL problems
- Take a slow query, read EXPLAIN ANALYZE, fix it, show before and after timing
- Reproduce two isolation anomalies with two psql sessions
- Design schemas for 3 systems in both SQL and MongoDB, justify each

---

## STAGE 6: API Design and Security (Weeks 41 to 46)

### 6.1 REST API Design
- REST constraints: client server, stateless, cacheable, uniform interface, layered system
- Resource naming, nesting, plural nouns
- Correct methods and status codes
- Pagination (offset vs cursor), filtering, sorting, field selection
- Versioning: URI, header, media type
- Idempotency keys for payment style POST requests
- Error format (RFC 7807 problem details)
- HATEOAS: know it, know why it is rarely used
- OpenAPI and Swagger
- Rate limiting, throttling, quotas, retry guidance headers
- Bulk operations and long running operations (202 Accepted and polling)

Interview questions
1. Design the REST API for an e-commerce order system.
2. How do you version an API without breaking clients?
3. How do you make a POST endpoint idempotent?
4. How do you design pagination for a feed that changes while the user scrolls?
5. REST vs GraphQL vs gRPC.

### 6.2 Other API Styles
- GraphQL: schema, resolvers, N plus 1 and dataloader, query cost control
- gRPC: protobuf, unary and streaming, deadlines
- WebSocket and SSE
- Webhooks: signatures, retries, ordering, idempotency

### 6.3 Application Security
- OWASP Top 10 and OWASP API Top 10
- SQL injection, XSS, CSRF, SSRF, XXE, insecure deserialization, broken access control, IDOR, mass assignment
- Authentication hardening: MFA, brute force protection, account lockout, password reset flows
- Authorization models: RBAC, ABAC
- Secrets management: Vault, cloud secret managers, never in git
- Dependency scanning, supply chain security
- Encryption at rest and in transit, key rotation
- Security logging and audit trails
- Compliance awareness: GDPR, PCI DSS

Interview questions
1. How do you prevent SQL injection? Is an ORM enough?
2. Explain CSRF and how tokens or SameSite cookies prevent it.
3. How do you secure service to service communication?
4. Where do you store JWTs on the client and what are the risks?
5. What is IDOR and how do you prevent it?

### STAGE 6 GATE
- Publish OpenAPI docs for your project
- Run OWASP ZAP against your API and fix findings
- Write a threat model for a login and payment flow

---

## STAGE 7: Messaging and Event Driven Architecture (Weeks 47 to 52)

### 7.1 Messaging Concepts
- Why queues: decoupling, buffering, async work, load leveling
- Queue vs topic, point to point vs publish subscribe
- Delivery semantics: at most once, at least once, exactly once and why it is hard
- Ordering guarantees, partitioning, consumer groups
- Retry with exponential backoff, dead letter queues, poison messages
- Idempotent consumers and deduplication

### 7.2 Apache Kafka
- Architecture: broker, topic, partition, offset, replica, leader, ISR, controller
- Producer: acks setting, batching, compression, idempotent producer, transactions
- Consumer: groups, rebalancing, offset commit strategies, lag
- Retention, log compaction
- Choosing partition count and keys
- Kafka Streams, Kafka Connect, schema registry, Avro
- Failure scenarios: broker down, consumer crash, duplicate processing
- Monitoring and capacity planning

Interview questions
1. How does Kafka guarantee ordering?
2. How do you achieve exactly once processing?
3. What happens in a consumer group rebalance?
4. How do you handle a poison message?
5. Kafka vs RabbitMQ vs SQS.
6. How do you decide the number of partitions?
7. A consumer is lagging badly. What do you do?

### 7.3 RabbitMQ
- Exchanges: direct, topic, fanout, headers
- Queues, bindings, acknowledgements, prefetch, durability, TTL, DLX
- When to choose it over Kafka

### 7.4 Event Driven Patterns
- Event notification, event carried state transfer
- Event sourcing and CQRS
- Outbox pattern and change data capture
- Saga: choreography vs orchestration, compensating actions
- Inbox pattern, exactly once effects with idempotency

Interview questions
1. How do you update the database and publish an event atomically?
2. Explain the saga pattern with an order and payment example.
3. Event sourcing: benefits and pains.

### STAGE 7 GATE
- Build an order service and a payment service communicating through Kafka with the outbox pattern, retries, DLQ, and idempotent consumer
- Kill a consumer mid processing and prove no data loss or duplicate side effects

---

## STAGE 8: Distributed Systems and System Design (Months 13 to 16)

### 8.1 Distributed Systems Theory
- Why hard: partial failure, unreliable networks, clock skew
- CAP and PACELC
- Consistency models: linearizable, sequential, causal, eventual, read your writes
- Replication: single leader, multi leader, leaderless, quorum
- Partitioning: range, hash, consistent hashing, rebalancing, hot spots
- Consensus: Raft, leader election, why ZooKeeper and etcd exist
- Distributed transactions: 2PC, saga, TCC
- Time: NTP, logical clocks, vector clocks
- Failure detection, heartbeats, gossip
- Book: Designing Data-Intensive Applications (read fully, make chapter notes)

Interview questions
1. Explain CAP with a real example. Why is it often misunderstood?
2. How does consistent hashing work and why is it used?
3. How does Raft elect a leader?
4. How do you handle a distributed transaction across services?
5. What consistency does your database give by default?

### 8.2 Microservices
- Monolith vs modular monolith vs microservices, tradeoffs
- Bounded contexts, domain driven design basics
- Sync vs async communication
- API gateway, service discovery, configuration management
- Resilience: timeouts, retries with jitter, circuit breaker, bulkhead, fallback, rate limiting
- Data ownership, database per service, cross service queries (API composition, CQRS views)
- Distributed tracing, correlation IDs, centralized logging
- Deployment independence, versioning, backward compatibility
- Anti patterns: distributed monolith, shared database, chatty calls

Interview questions
1. When should you not use microservices?
2. How do you split a monolith safely (strangler fig)?
3. How do you handle cascading failures?
4. How do services find each other?
5. How do you query data owned by multiple services?

### 8.3 Scalability and Reliability Toolkit
- Vertical vs horizontal scaling, stateless services
- Load balancing, caching layers, CDN
- Database scaling: indexes, read replicas, sharding, CQRS
- Async processing, queues, backpressure, load shedding
- Rate limiting algorithms: token bucket, leaky bucket, fixed window, sliding window
- Unique ID generation: UUID, snowflake style IDs
- Back of the envelope estimation: requests per second, storage per year, bandwidth, number of servers
- SLI, SLO, SLA, error budgets, the nines
- Graceful degradation, multi region, disaster recovery (RPO and RTO)

### 8.4 System Design Interview Framework
Use these 7 steps every time:
1. Clarify requirements: functional and non functional
2. Estimate scale
3. Define APIs and data model
4. Draw a high level design
5. Deep dive into the hardest component
6. Handle failures, bottlenecks, and scaling
7. Summarize tradeoffs and alternatives

### 8.5 System Design Problem List (design all, one per week, write each up)
1. URL shortener
2. Rate limiter
3. Notification service
4. Chat application
5. News feed or timeline
6. Payment system with ledger and idempotency
7. Ride hailing or food delivery
8. File storage and sharing
9. Video streaming
10. Distributed cache
11. Distributed job scheduler
12. Search autocomplete
13. Web crawler
14. Unique ID generator
15. API gateway
16. Hotel or ticket booking with no double booking
17. Distributed message queue
18. Metrics and logging pipeline
19. Online code judge
20. Leaderboard

Interview questions to practice aloud
1. Design a URL shortener for 100 million new URLs per month.
2. Design a rate limiter used by 1000 services.
3. Design WhatsApp style chat for 50 million daily users.
4. Design a payment system that never charges twice.
5. How would your design change if traffic grows ten times?

### STAGE 8 GATE
- Complete 20 system designs with diagrams and tradeoff notes
- Do 5 mock interviews with a friend or an online platform and record yourself

---

## STAGE 9: DevOps, Cloud, and Production Engineering (Months 16 to 18)

### 9.1 Docker
- Containers vs VMs, namespaces and cgroups idea
- Images, layers, Dockerfile best practices, multi stage builds
- Volumes, networks, Docker Compose
- Image security scanning, running as non root

### 9.2 Kubernetes
- Architecture: control plane, nodes, kubelet, etcd, scheduler
- Pod, ReplicaSet, Deployment, StatefulSet, DaemonSet, Job, CronJob
- Service types, Ingress, DNS
- ConfigMap, Secret, volumes, PersistentVolumeClaim
- Probes: liveness, readiness, startup
- Requests and limits, autoscaling (HPA), QoS classes
- Rolling updates, rollback, PodDisruptionBudget
- Helm basics
- Debugging: logs, describe, exec, events, CrashLoopBackOff, OOMKilled

Interview questions
1. Liveness vs readiness probe.
2. A pod is in CrashLoopBackOff. How do you debug?
3. How does a Service route traffic to pods?
4. Why do JVM apps need container aware memory settings?
5. Deployment vs StatefulSet.

### 9.3 CI/CD and Release Engineering
- Pipeline stages: build, unit test, static analysis, security scan, package, deploy, smoke test
- GitHub Actions, GitLab CI, Jenkins
- Deployment strategies: rolling, blue green, canary, feature flags
- Database migrations in CD without downtime (expand and contract)
- Infrastructure as code: Terraform basics
- GitOps basics

### 9.4 Cloud (learn AWS first, the concepts transfer)
- Compute: EC2, containers (ECS, EKS), serverless (Lambda)
- Storage: S3, EBS
- Databases: RDS, Aurora, DynamoDB, ElastiCache
- Networking: VPC, subnets, route tables, security groups, NAT, load balancers, Route 53
- IAM: users, roles, policies, least privilege
- Messaging: SQS, SNS, MSK, EventBridge
- Cost awareness and tagging
- Certification option: AWS Solutions Architect Associate (good for Gulf region job markets)

### 9.5 Observability
- Logs, metrics, traces
- Micrometer, Prometheus, Grafana
- OpenTelemetry, Jaeger or Tempo
- Log pipelines: ELK or Loki
- Four golden signals: latency, traffic, errors, saturation
- Alerting design: symptom based, actionable, runbooks

### 9.6 Performance Engineering
- Profiling CPU, memory, I/O
- Load testing with k6, JMeter, Gatling
- Latency percentiles p50, p95, p99, why averages lie
- Pool sizing: threads, DB connections
- Typical bottleneck hunt: DB first, then N plus 1, then locks, then GC, then network
- Capacity planning

Interview questions
1. Your API p99 latency doubled after a deploy. How do you investigate?
2. How do you load test and what do you measure?
3. How do you size a connection pool?

### 9.7 Incident Response
- On call practice, severity levels, runbooks
- Mitigate first, root cause later
- Blameless postmortems, action items
- Read 10 public postmortems from big companies

### STAGE 9 GATE
- Deploy your capstone project to Kubernetes or a cloud with CI/CD, dashboards, alerts, and a load test report
- Write a postmortem for an incident you deliberately cause

---

## STAGE 10: Senior Skills, Capstone, and Interview Execution (Months 18 to 20)

### 10.1 Engineering Maturity
- Clean code, refactoring, code smells
- Test strategy and technical debt management
- Writing design docs and ADRs
- Code review skills
- Estimation, planning, prioritization
- Mentoring, leading technical decisions, influencing without authority
- Understanding business impact and metrics

### 10.2 Capstone Project (must have for your resume)
Build a production style system, for example an e-commerce or ride booking backend:
- 4 or more services (user, catalog or listing, order, payment, notification)
- REST APIs plus Kafka events with outbox pattern
- PostgreSQL for transactions, MongoDB for catalog or logs, Redis for caching and rate limiting
- JWT or OAuth2 security through a gateway
- Resilience4j circuit breakers and retries
- Dockerized, Kubernetes deployed, CI/CD pipeline
- Prometheus and Grafana dashboards, distributed tracing
- Load test results and bottleneck fixes documented in the README
- Architecture diagram and ADRs in the repository

### 10.3 Behavioral Interview Preparation
Prepare 8 STAR stories (Situation, Task, Action, Result) with real numbers:
1. Biggest technical challenge you solved
2. A production incident you handled
3. A time you disagreed with a teammate or lead
4. A project you owned end to end
5. A mistake you made and what you learned
6. A time you improved performance or cost
7. A time you mentored someone
8. A time you dealt with unclear requirements

Common questions
- Tell me about yourself (60 to 90 second pitch)
- Why do you want to leave your current job?
- Why this company, why this country?
- Strengths and weaknesses
- Where do you see yourself in five years?
- Salary expectation (research the market first)

### 10.4 Resume and Profile
- One page, impact first, numbers on every bullet (for example: reduced API latency from 900 ms to 220 ms)
- Skills section matching the job description keywords
- GitHub with the capstone and clean READMEs
- LinkedIn optimized with target role titles and region

### 10.5 Job Search Execution
- Target list of companies by tier, apply in waves
- Referrals beat cold applications
- Track applications in a spreadsheet
- Practice mock interviews weekly in the last two months
- Negotiation: know your market range, compare total package

### 10.6 Interview Day Playbook
- Coding round: clarify, examples, brute force first, optimize, code, test with edge cases, state complexity
- Java and Spring round: answer with definition, internal working, example from your project, pitfall
- Database round: always mention indexes, isolation, and EXPLAIN
- System design round: follow the 7 step framework, talk tradeoffs, never silently pick a technology
- Behavioral round: STAR, be specific, own mistakes
- Always ask thoughtful questions at the end

---

## MASTER TIMELINE

You already work as a developer, so you can compress the early stages. Suggested pacing at 1.5 to 2 hours on weekdays plus 4 to 5 hours on weekends:

| Period | Focus |
|--------|-------|
| Weeks 1 to 6 | Stages 0 and 1 (fast revision of basics, start daily problem solving) |
| Weeks 7 to 10 | Stage 2 (networking, HTTP, HTTPS) |
| Weeks 11 to 20 | Stage 3 (Java deep dive) |
| Weeks 21 to 30 | Stage 4 (Spring ecosystem) |
| Weeks 31 to 40 | Stage 5 (databases) |
| Weeks 41 to 46 | Stage 6 (API design and security) |
| Weeks 47 to 52 | Stage 7 (messaging) |
| Months 13 to 16 | Stage 8 (distributed systems and system design) |
| Months 16 to 18 | Stage 9 (DevOps, cloud, production) |
| Months 18 to 20 | Stage 10 (capstone, behavioral, applications) |

Faster option (8 to 10 months): skip Stage 0 and most of Stage 1 theory, spend only one week per topic you already use at work, and apply for jobs from month 6 while continuing system design practice.

Daily problem solving runs through every stage: 1 or 2 problems per day on weekdays.

## WEEKLY RHYTHM
- Monday to Thursday: learn one subtopic, write notes in your own words
- Friday: solve interview questions for the week aloud
- Saturday: build or experiment hands on
- Sunday: revise old notes (spaced repetition), one system design or mock interview

## FINAL READINESS CHECKLIST
- [ ] 200 or more coding problems solved across all patterns
- [ ] Can explain HashMap, ConcurrentHashMap, GC, thread pools, and Spring internals without notes
- [ ] Can read EXPLAIN ANALYZE and fix a slow query
- [ ] Can explain TLS, OAuth2, and JWT flows end to end
- [ ] 20 system designs completed and rehearsed
- [ ] Capstone project deployed with metrics and load test report
- [ ] 8 STAR stories ready
- [ ] 10 or more mock interviews completed
- [ ] Resume, GitHub, and LinkedIn polished

## RESOURCES
- Books: Designing Data-Intensive Applications (Kleppmann), Effective Java (Bloch), Java Concurrency in Practice (Goetz), Clean Code and Clean Architecture (Martin), Release It (Nygard), System Design Interview volumes 1 and 2 (Alex Xu), Database Internals (Petrov)
- Docs: official Spring, PostgreSQL, MongoDB, Kafka, Kubernetes documentation
- Sites: Baeldung, Java Guides, High Scalability, ByteByteGo, engineering blogs of Netflix, Uber, Stripe, Cloudflare, Meta
- Practice: LeetCode (pattern based lists such as Blind 75 and NeetCode 150), mock interview platforms, personal projects

Consistency beats intensity. Finish each Stage Gate honestly before moving on, and you will be able to clear interviews at senior level.

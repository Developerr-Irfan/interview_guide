# Spring AOP — In-Depth Guide

## Table of Contents
1. [What is AOP?](#what-is-aop)
2. [Core Terminology](#core-terminology)
3. [Why Spring AOP?](#why-spring-aop)
4. [How Spring AOP Works Internally](#how-spring-aop-works-internally)
5. [Types of Advice](#types-of-advice)
6. [Pointcut Expressions](#pointcut-expressions)
7. [Complete Code Examples](#complete-code-examples)
8. [AOP vs AspectJ](#aop-vs-aspectj)
9. [Common Real-World Use Cases](#common-real-world-use-cases)
10. [Limitations](#limitations)

---

## 1. What is AOP?

**Aspect-Oriented Programming (AOP)** is a programming paradigm that aims to increase modularity by separating **cross-cutting concerns** from business logic.

A **cross-cutting concern** is functionality that cuts across multiple application layers and can't be cleanly separated using OOP alone. Examples:
- Logging
- Security / Authorization
- Transaction Management
- Caching
- Exception Handling
- Performance Monitoring

### The Problem Without AOP

```java
// WITHOUT AOP — logging + security pollute every method
public class OrderService {
    public void placeOrder(Order order) {
        logger.info("placeOrder called"); // cross-cutting
        securityCheck();                 // cross-cutting
        // actual business logic
        orderRepository.save(order);
        logger.info("placeOrder done");  // cross-cutting
    }

    public void cancelOrder(long id) {
        logger.info("cancelOrder called"); // repeated!
        securityCheck();                   // repeated!
        orderRepository.delete(id);
        logger.info("cancelOrder done");   // repeated!
    }
}
```

> [!WARNING]
> This violates the **Single Responsibility Principle** and **DRY**. With AOP, you move all of this out into a separate module (Aspect).

---

## 2. Core Terminology

| Term | Definition |
|------|-----------|
| **Aspect** | A module encapsulating a cross-cutting concern (a class annotated with `@Aspect`) |
| **Join Point** | A point in program execution where an aspect *can* be applied (e.g., a method call) |
| **Pointcut** | An expression that selects which Join Points an Advice should run at |
| **Advice** | The *action* taken at a matched Join Point — the actual code to execute |
| **Target Object** | The original bean whose method is being intercepted |
| **Proxy** | A wrapper around the Target Object that Spring creates to intercept calls |
| **Weaving** | The process of linking Aspects to the Target Object to create the Proxy |

### Visual Diagram

```
  Caller Code
      |
      v
  [PROXY OBJECT]  ←── Spring creates this automatically
      |
      |── @Before Advice runs
      |
      v
  [TARGET OBJECT].method() ←── actual business logic
      |
      |── @After / @AfterReturning / @AfterThrowing Advice runs
      |
      v
  Returns to Caller
```

---

## 3. Why Spring AOP?

Spring AOP is a **proxy-based** AOP framework built into Spring Core. It is:

- ✅ Easy to set up (just annotations)
- ✅ Works seamlessly with Spring beans
- ✅ Sufficient for most enterprise needs
- ⚠️ Limited to **method-level** interception on Spring beans only

Spring uses **two proxy strategies**:

| Strategy | When Used | Limitation |
|----------|-----------|-----------|
| **JDK Dynamic Proxy** | Target bean implements at least one interface | Only interface methods are intercepted |
| **CGLIB Proxy** | Target bean has no interface (or `proxyTargetClass=true`) | Class must not be `final` |

> [!IMPORTANT]
> Spring AOP only works on **Spring-managed beans**. It will NOT intercept calls made within the **same class** (self-invocation) because the call bypasses the proxy.

---

## 4. How Spring AOP Works Internally

### Step-by-Step Proxy Creation

```
1. Application starts → Spring scans for @Aspect beans
2. Spring's BeanPostProcessor (AnnotationAwareAspectJAutoProxyCreator) runs
3. For each bean, Spring checks: "Does any Aspect's Pointcut match this bean?"
4. If YES → Spring wraps the bean in a Proxy (JDK or CGLIB)
5. The Proxy is registered in ApplicationContext instead of the original bean
6. All method calls go through the Proxy → Advice code runs → delegates to Target
```

### Internal Architecture

```
ApplicationContext
    │
    ├── [OrderService PROXY]          ← what you get when you @Autowire
    │       │
    │       └── delegates to ──→ [OrderService TARGET]  ← real bean
    │
    └── [LoggingAspect]               ← woven into proxy
```

---

## 5. Types of Advice

### 5.1 `@Before`
Runs **before** the matched method. Cannot prevent the method from running (unless it throws an exception).

```java
@Before("execution(* com.example.service.*.*(..))")
public void logBefore(JoinPoint joinPoint) {
    System.out.println("About to call: " + joinPoint.getSignature().getName());
}
```

---

### 5.2 `@After` (Finally Advice)
Runs **after** the method — always, whether it returned normally or threw an exception. Like a `finally` block.

```java
@After("execution(* com.example.service.*.*(..))")
public void logAfter(JoinPoint joinPoint) {
    System.out.println("Method finished: " + joinPoint.getSignature().getName());
}
```

---

### 5.3 `@AfterReturning`
Runs **after** successful return. Can inspect the return value.

```java
@AfterReturning(
    pointcut = "execution(* com.example.service.OrderService.placeOrder(..))",
    returning = "result"
)
public void logReturn(JoinPoint joinPoint, Object result) {
    System.out.println("Returned: " + result);
}
```

---

### 5.4 `@AfterThrowing`
Runs only if the method **throws an exception**. Can inspect the exception.

```java
@AfterThrowing(
    pointcut = "execution(* com.example.service.*.*(..))",
    throwing = "ex"
)
public void logException(JoinPoint joinPoint, Exception ex) {
    System.out.println("Exception in " + joinPoint.getSignature() + ": " + ex.getMessage());
}
```

---

### 5.5 `@Around` ⭐ Most Powerful
Completely **wraps** the method. You control whether the target method executes at all and can modify arguments and return value.

```java
@Around("execution(* com.example.service.*.*(..))")
public Object timeMethod(ProceedingJoinPoint joinPoint) throws Throwable {
    long start = System.currentTimeMillis();

    Object result = joinPoint.proceed(); // ← MUST call this to invoke the actual method

    long elapsed = System.currentTimeMillis() - start;
    System.out.println(joinPoint.getSignature().getName() + " took " + elapsed + "ms");

    return result; // ← MUST return the result
}
```

> [!CAUTION]
> In `@Around`, if you forget to call `joinPoint.proceed()`, the actual method will **never execute**.

---

### Advice Execution Order

```
┌─────────────────────────────────────┐
│         @Around (before proceed)    │
│  ┌──────────────────────────────┐   │
│  │      @Before                 │   │
│  │  ┌────────────────────────┐  │   │
│  │  │   Target Method        │  │   │
│  │  └────────────────────────┘  │   │
│  │      @AfterReturning /        │   │
│  │      @AfterThrowing           │   │
│  │      @After                   │   │
│  └──────────────────────────────┘   │
│         @Around (after proceed)     │
└─────────────────────────────────────┘
```

---

## 6. Pointcut Expressions

Pointcuts use **AspectJ expression language** to match join points.

### `execution()` — Most Common

```
execution([modifiers] return-type [declaring-type].method-name(params) [throws])
```

| Expression | Matches |
|-----------|---------|
| `execution(* *(..))` | Any method, any class |
| `execution(public * *(..))` | Any public method |
| `execution(* com.example.service.*.*(..))` | Any method in any class in `service` package |
| `execution(* com.example..*.*(..))` | Any method in `com.example` or sub-packages |
| `execution(* com.example.OrderService.*(..))` | Any method in `OrderService` |
| `execution(* placeOrder(String, int))` | Method named `placeOrder` with exact params |
| `execution(* placeOrder(..))` | Method named `placeOrder` with any params |
| `execution(String com.example.*.*(..))` | Methods returning `String` |

### `@annotation()` — Match by Annotation

```java
// Custom annotation
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Loggable {}

// Pointcut matches any method annotated with @Loggable
@Before("@annotation(com.example.annotation.Loggable)")
public void logAnnotated(JoinPoint jp) { ... }
```

### `within()` — Match by Type

```java
// All methods within a package
@Before("within(com.example.service.*)")
public void serviceLayer(JoinPoint jp) { ... }
```

### `@within()` — Match by Class Annotation

```java
// All methods in classes annotated with @Service
@Before("@within(org.springframework.stereotype.Service)")
public void anyServiceBean(JoinPoint jp) { ... }
```

### `bean()` — Match by Bean Name

```java
@Before("bean(orderService)")
public void specificBean(JoinPoint jp) { ... }
```

### Combining Pointcuts

```java
@Pointcut("execution(* com.example.service.*.*(..))")
public void serviceLayer() {}

@Pointcut("execution(* com.example.repository.*.*(..))")
public void repositoryLayer() {}

// AND
@Before("serviceLayer() && repositoryLayer()")
// OR
@Before("serviceLayer() || repositoryLayer()")
// NOT
@Before("serviceLayer() && !repositoryLayer()")
```

---

## 7. Complete Code Examples

### Project Setup (`pom.xml`)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

Or for non-Boot:
```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-aspects</artifactId>
</dependency>
```

Enable AOP in config:
```java
@Configuration
@EnableAspectJAutoProxy  // enables AOP proxy creation
public class AppConfig { }
// In Spring Boot, this is auto-enabled
```

---

### Example 1: Logging Aspect

```java
@Aspect
@Component
public class LoggingAspect {

    private static final Logger log = LoggerFactory.getLogger(LoggingAspect.class);

    @Pointcut("within(com.example.service..*)")
    public void applicationServiceLayer() {}

    @Before("applicationServiceLayer()")
    public void logMethodEntry(JoinPoint jp) {
        String method = jp.getSignature().toShortString();
        Object[] args = jp.getArgs();
        log.info("ENTER: {} with args {}", method, Arrays.toString(args));
    }

    @AfterReturning(pointcut = "applicationServiceLayer()", returning = "result")
    public void logMethodExit(JoinPoint jp, Object result) {
        log.info("EXIT: {} returned {}", jp.getSignature().toShortString(), result);
    }

    @AfterThrowing(pointcut = "applicationServiceLayer()", throwing = "ex")
    public void logException(JoinPoint jp, Throwable ex) {
        log.error("EXCEPTION in {}: {}", jp.getSignature().toShortString(), ex.getMessage());
    }
}
```

---

### Example 2: Performance Monitoring with `@Around`

```java
@Aspect
@Component
public class PerformanceAspect {

    @Around("@annotation(com.example.annotation.TrackTime)")
    public Object trackExecutionTime(ProceedingJoinPoint pjp) throws Throwable {
        StopWatch watch = new StopWatch();
        watch.start();

        Object result = pjp.proceed();

        watch.stop();
        System.out.printf("Method [%s] executed in %d ms%n",
            pjp.getSignature().getName(), watch.getTotalTimeMillis());

        return result;
    }
}

// Usage:
@Service
public class ReportService {

    @TrackTime  // ← just annotate the method you want to monitor
    public Report generateReport(Long id) {
        // expensive operation
    }
}
```

---

### Example 3: Security / Authorization

```java
@Aspect
@Component
public class SecurityAspect {

    @Autowired
    private AuthService authService;

    @Before("@annotation(requiresRole)")
    public void checkRole(JoinPoint jp, RequiresRole requiresRole) {
        String requiredRole = requiresRole.value();
        if (!authService.currentUserHasRole(requiredRole)) {
            throw new AccessDeniedException("Role required: " + requiredRole);
        }
    }
}

// Custom annotation:
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RequiresRole {
    String value();
}

// Usage:
@RequiresRole("ADMIN")
public void deleteUser(Long userId) { ... }
```

---

### Example 4: Transaction-like Retry Logic

```java
@Aspect
@Component
public class RetryAspect {

    @Around("@annotation(retryable)")
    public Object retry(ProceedingJoinPoint pjp, Retryable retryable) throws Throwable {
        int maxAttempts = retryable.maxAttempts();
        Exception lastException = null;

        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                return pjp.proceed();
            } catch (Exception ex) {
                lastException = ex;
                System.out.println("Attempt " + attempt + " failed: " + ex.getMessage());
                Thread.sleep(retryable.delay());
            }
        }
        throw lastException;
    }
}
```

---

## 8. AOP vs AspectJ

| Feature | Spring AOP | AspectJ |
|---------|-----------|---------|
| Weaving | Runtime (proxy-based) | Compile-time or Load-time |
| Join Points | Method execution only | Method, constructor, field access, etc. |
| Target | Spring beans only | Any Java object |
| Self-invocation | ❌ Not intercepted | ✅ Works |
| Performance | Slight proxy overhead | Near zero overhead |
| Setup | Simple (annotations) | Requires AspectJ compiler/agent |
| Use Case | Most Spring apps | Advanced, non-Spring scenarios |

> [!TIP]
> Spring AOP covers 99% of enterprise use cases. Use AspectJ only when you need to intercept constructors, field access, or non-Spring objects.

---

## 9. Common Real-World Use Cases

### 1. Distributed Tracing / MDC
```java
@Around("within(com.example..*)")
public Object addTraceId(ProceedingJoinPoint pjp) throws Throwable {
    String traceId = UUID.randomUUID().toString();
    MDC.put("traceId", traceId);
    try {
        return pjp.proceed();
    } finally {
        MDC.clear();
    }
}
```

### 2. Caching
```java
// Spring's @Cacheable is itself implemented via AOP internally
@Cacheable("products")
public Product getProduct(Long id) { ... }
```

### 3. Audit Logging
```java
@AfterReturning("execution(* com.example.service.UserService.updateUser(..))")
public void auditUserUpdate(JoinPoint jp) {
    auditService.log("User updated by " + SecurityContextHolder.getContext()
        .getAuthentication().getName(), jp.getArgs());
}
```

### 4. Rate Limiting
```java
@Around("@annotation(rateLimited)")
public Object rateLimit(ProceedingJoinPoint pjp, RateLimited rateLimited) throws Throwable {
    if (rateLimiter.tryAcquire()) {
        return pjp.proceed();
    }
    throw new TooManyRequestsException("Rate limit exceeded");
}
```

---

## 10. Limitations

> [!WARNING]
> **Self-Invocation Problem**: If a bean calls its own method internally, AOP **will not intercept** it — the call bypasses the proxy.

```java
@Service
public class OrderService {

    public void placeOrder(Order order) {
        validateOrder(order);  // ← @Before on validateOrder WILL NOT fire
    }

    @Loggable  // ← This advice won't run on internal calls
    public void validateOrder(Order order) { ... }
}
```

**Solutions**:
- Restructure code to move method to another bean
- Inject self-reference via `@Autowired private OrderService self;` and call `self.validateOrder()`
- Use AspectJ with load-time weaving

---

## Summary Cheat Sheet

```
@Aspect + @Component   → Makes a class an Aspect
@EnableAspectJAutoProxy → Enables AOP (auto in Spring Boot)

@Before     → Before the method call
@After      → After the method (always — like finally)
@AfterReturning → After successful return (can see return value)
@AfterThrowing  → After an exception is thrown
@Around     → Full control — must call joinPoint.proceed()

JoinPoint         → Info about method (name, args, target)
ProceedingJoinPoint → JoinPoint + proceed() for @Around only

execution(* com.example.service.*.*(..))   → most common pointcut
@annotation(com.example.Loggable)          → annotation-based pointcut
bean(myService)                            → bean-name pointcut
```

# Cascading Failures

## 1. What is a Cascading Failure?

A **cascading failure** occurs when the failure or slowdown of one component spreads to other dependent components, eventually affecting a large portion of the system.

In distributed systems, services frequently depend on other services. When one service becomes unavailable or responds slowly, its dependent services may also start experiencing failures.

### Example: E-commerce Application

Consider an application with the following service architecture:

```text
    **API** Gateway
    |
    v
    Order Service
    |
    +----+----+
    |         |
    v         v
    Payment     Inventory
    Service     Service
```

Suppose the Payment Service becomes extremely slow.

## Order Service sends requests to Payment Service.

## Payment Service takes a long time to respond. ## Order Service keeps waiting for responses. ## Multiple requests accumulate, consuming threads and connections. ## Order Service eventually exhausts its available resources. ## API Gateway requests also start failing because Order Service cannot respond.

Although the initial problem occurred in Payment Service, the failure spreads to other services.

This is called a cascading failure.

## 2. Causes of Cascading Failures

### A. Slow Dependencies

When a dependent service responds slowly, upstream services keep waiting, consuming resources.

### B. Resource Exhaustion

A service may run out of:
- Threads
- Memory
- Database connections
- Network connections

### C. Uncontrolled Retries

When requests fail, clients repeatedly retry them.

If many clients retry simultaneously, they generate additional traffic against an already unhealthy service, making the situation worse.

### D. Dependency Chains

When multiple services depend on one another, a failure in a downstream service can affect several upstream services.

### E. High Request Volume

An overloaded service may become slower, causing more requests to remain pending and further increasing resource consumption.

## 3. How to Prevent Cascading Failures

| Mechanism | Purpose |
|---|---|
| Timeout | Prevent waiting indefinitely for a response |
| Circuit Breaker | Temporarily stop calls to an unhealthy service |
| Retry with Backoff | Retry transient failures with controlled delays |
| Bulkhead | Isolate resources between components |
| Rate Limiting | Restrict incoming request rates |
| Load Shedding | Reject excess work when overloaded |
| Fallback | Provide an alternative response when a dependency is unavailable |

These mechanisms work together to improve system resilience.

---

# Circuit Breaker Pattern

## 1. What is a Circuit Breaker?

A **Circuit Breaker** is a fault-tolerance design pattern that prevents an application from repeatedly calling a failing or unhealthy service.

It monitors failures when communicating with a dependency and temporarily blocks requests when the failure rate crosses a configured threshold.

Its primary purpose is to prevent failures in one service from spreading to dependent services.

The concept is inspired by electrical circuit breakers, which interrupt electrical flow when a fault is detected.

## 2. Three States of a Circuit Breaker

A circuit breaker generally has three states:

### A. Closed State

- Requests are allowed to reach the dependent service.
- The circuit breaker monitors the results.
- If failures cross the configured threshold, it transitions to Open.

```text
Application  --------->  Service
             Request
```

### B. Open State

- Requests are blocked immediately.
- The application does not call the unhealthy service.
- Requests may receive an error or a configured fallback response.
- After a configured waiting period, the circuit transitions to Half-Open.

```text Application  ---X----->  Service

       Request blocked
```

### C. Half-Open State

- After the waiting period, the circuit allows a limited number of test requests.
- These requests determine whether the dependent service has recovered.

Two possible outcomes:

- If the test requests succeed according to the recovery criteria, the circuit transitions to Closed.
- If they fail, the circuit transitions back to Open.

```text
Application  --------->  Service
              Test request
```

## 3. Circuit Breaker Lifecycle

```text
    **CLOSED**
    |
    | Failure threshold reached
    v
    **OPEN**
    |
    | Waiting period expires
    v
    **HALF**-**OPEN**
    /     \
    /       \
    Success         Failure
    |              |
    v              v
    **CLOSED**          **OPEN**
```

## 4. Practical Example

Consider an Order Service communicating with a Payment Service.

Assume the circuit breaker is configured with:

- Failure threshold: 5 qualifying failures.
- Open duration: 10 seconds.

### Step 1: Closed

The Order Service sends payment requests normally.

The circuit breaker monitors their outcomes.

### Step 2: Open

After 5 qualifying failures, the circuit breaker opens.

Now, subsequent requests are rejected locally instead of being sent to the Payment Service.

This prevents the Order Service from continuously waiting for an unhealthy dependency.

### Step 3: Half-Open

After 10 seconds, the circuit breaker allows a limited number of test requests.

- If the Payment Service responds successfully, the circuit closes.
- If the Payment Service continues failing, the circuit opens again.

## 5. Circuit Breaker Configuration Concepts

| Parameter | Meaning |
|---|---|
| Failure Threshold | Number or proportion of failures required to open the circuit |
| Open Duration | How long the circuit remains open before testing recovery |
| Half-Open Requests | Number of test requests allowed during recovery |
| Success Threshold | Successful test outcomes needed to close the circuit |
| Failure Window | Time interval over which failures are measured |

Actual implementations may use failure rates, sliding windows, minimum request counts and different recovery policies.

## 6. Benefits of Circuit Breakers

1. **Prevents cascading failures:** Stops repeated calls to unhealthy dependencies.
2. **Reduces resource exhaustion:** Avoids consuming threads and connections while waiting for failing services.
3. **Allows recovery:** Gives unhealthy services time to recover without continuous incoming requests.
4. **Improves fault isolation:** Prevents one service's failure from unnecessarily affecting other services.
5. **Enables fallback behavior:** Allows applications to return controlled responses when dependencies are unavailable.

## 7. Circuit Breaker vs Other Resilience Mechanisms

| Mechanism | Main Responsibility |
|---|---|
| Timeout | Limits how long a request can wait |
| Retry | Attempts a failed operation again |
| Exponential Backoff | Increases the delay between retries |
| Circuit Breaker | Temporarily blocks calls after repeated failures |
| Bulkhead | Isolates resources to limit failure propagation |
| Rate Limiter | Controls the rate of incoming requests |

**Important:** Circuit breakers and retries must be configured carefully. Aggressive retries can increase the load on an unhealthy service and make cascading failures worse.

---

# 8. Key Takeaways

- **Cascading Failure:** A failure in one component spreads to other dependent components.
- **Circuit Breaker:** A protection mechanism that temporarily stops requests to an unhealthy dependency.
- **Closed:** Requests are allowed.
- **Open:** Requests are blocked.
- **Half-Open:** Limited test requests check whether the service has recovered.

The relationship:

**Cascading Failures are a distributed-system reliability problem; Circuit Breakers are one mechanism used to prevent that problem.**
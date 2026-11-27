# Chain of Responsibility — Complete Notes

> A behavioral design pattern that lets you pass a request along a chain of handlers until one of them handles it.

---

## Table of Contents

1. [What is the Chain of Responsibility Pattern?](#1-what-is-the-chain-of-responsibility-pattern)
2. [What Problems Does It Solve?](#2-what-problems-does-it-solve)
3. [How to Design the Pattern](#3-how-to-design-the-pattern)
4. [UML Diagram — General](#4-uml-diagram--general)
5. [UML Diagram — ATM Use Case](#5-uml-diagram--atm-use-case)
6. [ATM Example — Code Walkthrough](#6-atm-example--code-walkthrough)
7. [Real-World Uses of the Pattern](#7-real-world-uses-of-the-pattern)
8. [Pros & Cons](#8-pros--cons)
9. [When to Use / When Not to Use](#9-when-to-use--when-not-to-use)
10. [Common Pitfalls](#10-common-pitfalls)
11. [Related Patterns](#11-related-patterns)
12. [Quick Cheat Sheet](#12-quick-cheat-sheet)

---

## 1. What is the Chain of Responsibility Pattern?

**Chain of Responsibility** is a **behavioral design pattern** that lets you pass a request along a chain of handlers. Each handler decides either to **process** the request or to **pass it to the next handler** in the chain.

> **Intent (GoF):** Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until an object handles it.

**Key idea:** The client does not know (or care) which handler will eventually process the request — it just hands the request to the first handler and lets the chain do its job.

**Analogy:** Think of a customer-support phone line. Your call first reaches a Level-1 agent. If they can't solve your issue, they escalate to Level-2, then Level-3, and so on — until someone resolves it.

---

## 2. What Problems Does It Solve?

The pattern primarily solves **three problems**:

### Problem 1 — Tight coupling between sender and receiver
Without the pattern, the client must know exactly which object will handle a request. This creates rigid, hard-coded references and makes the code fragile.

### Problem 2 — Monolithic `if-else` / `switch` logic
A common anti-pattern is stuffing all possible handlers into one method:

```java
// BAD: one giant method for all denominations
public void dispense(int amount) {
    if (amount >= 2000) {
        int notes = amount / 2000;
        System.out.println("2000 x " + notes);
        amount = amount % 2000;
    }
    if (amount >= 500) {
        int notes = amount / 500;
        System.out.println("500 x " + notes);
        amount = amount % 500;
    }
    if (amount >= 100) {
        int notes = amount / 100;
        System.out.println("100 x " + notes);
        amount = amount % 100;
    }
    // Adding a new denomination = modifying this method AGAIN
}
```

This violates the **Open/Closed Principle** — every new denomination requires editing an already-working method.

### Problem 3 — Rigid, hard-coded request flow
When the sequence of handlers is fixed in code, you can't easily change it, reorder it, or add a new step. The Chain of Responsibility pattern lets you build the chain **dynamically** at runtime.

---

## 3. How to Design the Pattern

There are **four participants**:

| Participant | Responsibility |
| :--- | :--- |
| **Handler** (interface or abstract class) | Declares a method to handle a request and a method to set the next handler |
| **ConcreteHandler** | Implements the handling logic; either processes the request or forwards it to the next handler |
| **Client** | Builds the chain and sends the request to the first handler |
| **Request** | The data being passed along the chain (e.g., `int amount` in the ATM case) |

### Design Steps

1. **Define a Handler interface** with:
   - a `handle(request)` method, and
   - a `setNext(Handler)` method to link the next handler.

2. **Create ConcreteHandler classes** — one per distinct processing step. Each decides: *do I handle this request, or do I pass it on?*

3. **In the client**, construct the chain by linking handlers in the desired order:
   ```java
   handler1.setNext(handler2).setNext(handler3);
   ```

4. **Send the request to the first handler only** — the client never touches the others directly.

### Two Common Variants

| Variant | Behavior |
| :--- | :--- |
| **Pure chain** | At most **one** handler processes the request, then the chain stops |
| **Impure chain** | Each handler processes **part** of the request and passes the remainder forward (this is how the ATM works) |

---

## 4. UML Diagram — General

### Mermaid (renders on GitHub)

```mermaid
classDiagram
    class Handler {
        <<interface>>
        +setNext(Handler) Handler
        +handle(Request) void
    }
    class ConcreteHandlerA {
        +handle(Request) void
    }
    class ConcreteHandlerB {
        +handle(Request) void
    }
    class ConcreteHandlerC {
        +handle(Request) void
    }
    class Client

    Handler <|.. ConcreteHandlerA
    Handler <|.. ConcreteHandlerB
    Handler <|.. ConcreteHandlerC
    Handler --> Handler : next
    Client --> Handler : starts chain
```

### ASCII fallback

```
             +-----------------------+
             |       Handler         |  <<interface>>
             |-----------------------|
             | + setNext(h): Handler |
             | + handle(req): void   |
             +-----------------------+
                        ^
                        |
        +---------------+---------------+
        |               |               |
+---------------+ +---------------+ +---------------+
| ConcreteA     | | ConcreteB     | | ConcreteC     |
|---------------| |---------------| |---------------|
| + handle(req) | | + handle(req) | | + handle(req) |
+---------------+ +---------------+ +---------------+

Each ConcreteHandler holds a reference to the next Handler,
forming a linked chain. The Client calls handle() on the FIRST
handler only.
```

---

## 5. UML Diagram — ATM Use Case

### Mermaid (renders on GitHub)

```mermaid
classDiagram
    class DispenseHandler {
        <<abstract>>
        #DispenseHandler next
        +setNext(DispenseHandler) DispenseHandler
        +handle(int amount) void
    }
    class TwoThousandDispenser {
        +handle(int amount) void
    }
    class FiveHundredDispenser {
        +handle(int amount) void
    }
    class HundredDispenser {
        +handle(int amount) void
    }
    class ATMClient {
        +main(String[]) void
    }

    DispenseHandler <|-- TwoThousandDispenser
    DispenseHandler <|-- FiveHundredDispenser
    DispenseHandler <|-- HundredDispenser
    DispenseHandler --> DispenseHandler : next
    ATMClient ..> DispenseHandler : builds chain & calls handle
```

### ASCII fallback

```
                       +---------------------------------+
                       |       DispenseHandler           |  <<abstract>>
                       |---------------------------------|
                       | - next: DispenseHandler         |
                       | + setNext(h): DispenseHandler   |
                       | + handle(amount: int): void     |
                       +---------------------------------+
                                     ^
                 +-------------------+-------------------+
                 |                   |                   |
      +-------------------+ +-------------------+ +-------------------+
      | TwoThousand       | | FiveHundred       | | Hundred           |
      | Dispenser         | | Dispenser         | | Dispenser         |
      |-------------------| |-------------------| |-------------------|
      | + handle(amount)  | | + handle(amount)  | | + handle(amount)  |
      +-------------------+ +-------------------+ +-------------------+

      Client builds:
      TwoThousand → FiveHundred → Hundred
      and calls handle(3700) on the first only.
```

---

## 6. ATM Example — Code Walkthrough

### The Scenario

A user requests **₹3,700** from an ATM. The machine should dispense notes using the fewest possible notes, using available denominations **₹2000, ₹500, ₹100**.

Expected output:
```
Dispensing 1 × ₹2000
Dispensing 3 × ₹500
Dispensing 2 × ₹100
```

### Step 1 — Abstract Handler

```java
public abstract class DispenseHandler {
    protected DispenseHandler next;

    // Set the next handler and return it (fluent chaining)
    public DispenseHandler setNext(DispenseHandler next) {
        this.next = next;
        return next;
    }

    // Default behaviour: forward to next if it exists
    public void handle(int amount) {
        if (next != null) {
            next.handle(amount);
        }
    }
}
```

**Why an abstract class (not an interface)?**
- It can hold the `next` reference directly and provide a default `handle()` implementation.
- Concrete handlers only need to override `handle()`.
- This is a common and convenient variant of the pattern.

### Step 2 — Concrete Handlers

```java
public class TwoThousandDispenser extends DispenseHandler {
    @Override
    public void handle(int amount) {
        int notes = amount / 2000;
        int remaining = amount % 2000;

        if (notes > 0) {
            System.out.println("Dispensing " + notes + " × ₹2000");
        }
        if (remaining > 0) {
            super.handle(remaining);   // pass remainder down the chain
        }
    }
}

public class FiveHundredDispenser extends DispenseHandler {
    @Override
    public void handle(int amount) {
        int notes = amount / 500;
        int remaining = amount % 500;

        if (notes > 0) {
            System.out.println("Dispensing " + notes + " × ₹500");
        }
        if (remaining > 0) {
            super.handle(remaining);
        }
    }
}

public class HundredDispenser extends DispenseHandler {
    @Override
    public void handle(int amount) {
        int notes = amount / 100;
        int remaining = amount % 100;

        if (notes > 0) {
            System.out.println("Dispensing " + notes + " × ₹100");
        }
        if (remaining > 0) {
            System.out.println("Cannot dispense ₹" + remaining + " (invalid amount)");
        }
    }
}
```

### Step 3 — Client (Builds the Chain)

```java
public class ATMClient {
    public static void main(String[] args) {
        // Build the chain
        DispenseHandler chain = new TwoThousandDispenser();
        chain.setNext(new FiveHundredDispenser())
             .setNext(new HundredDispenser());

        // Send the request to the FIRST handler only
        chain.handle(3700);
    }
}
```

### Step 4 — Trace of Execution

For **amount = 3700**:

| Handler | Notes dispensed | Remaining passed next |
| :--- | :--- | :--- |
| `TwoThousandDispenser` | 3700 / 2000 = **1** | 3700 % 2000 = **1700** |
| `FiveHundredDispenser` | 1700 / 500 = **3** | 1700 % 500 = **200** |
| `HundredDispenser` | 200 / 100 = **2** | 200 % 100 = **0** → stop |

**Result:**
```
Dispensing 1 × ₹2000
Dispensing 3 × ₹500
Dispensing 2 × ₹100
```

### Why This Design Is Better

- **Open/Closed Principle:** To add a ₹200 note dispenser, just create a new class and insert it into the chain — **no existing handler is modified**.
- **Single Responsibility:** Each handler knows how to dispense **only its denomination**.
- **Flexible:** The chain can be built in any order, and handlers can be added/removed at runtime.

---

## 7. Real-World Uses of the Pattern

The pattern is **everywhere** in modern frameworks — you've likely already used it without realizing:

| Framework / Domain | How It Uses the Pattern |
| :--- | :--- |
| **Servlet Filters** (`javax.servlet.Filter` / `jakarta.servlet.Filter`) | Each filter in the chain passes the request to `chain.doFilter()`. This is textbook Chain of Responsibility. |
| **Spring Security Filter Chain** | `SecurityFilterChain` is a pipeline of security filters (auth, CSRF, CORS, session, etc.). |
| **Spring MVC `HandlerInterceptor`** | `preHandle` / `postHandle` / `afterCompletion` flow through a chain. |
| **Logging frameworks** (Log4j, Logback) | Each logger in the hierarchy can process a log record before delegating to its parent. |
| **`java.util.logging.Logger`** | `log()` calls `filter()` and then propagates up to parent loggers. |
| **Spring's `OncePerRequestFilter`** | Extends the filter chain pattern with "once per request" guarantees. |
| **Express.js / Node middleware** | Middleware functions form a chain that calls `next()`. |
| **Exception handling pipelines** | Pluggable exception handlers tried in order. |
| **Validation pipelines** | A request passes through a series of validators, each checking one rule. |

> **Direct connection to your earlier Spring Boot learning:** the filter chain you studied **is** an implementation of Chain of Responsibility. `OncePerRequestFilter` is a Spring-flavored handler that calls `chain.doFilter()` — exactly the pattern covered here.

---

## 8. Pros & Cons

### ✅ Pros

- **Loose coupling** — sender doesn't know which handler processes the request.
- **Open/Closed Principle** — add/remove handlers without touching existing code.
- **Single Responsibility** — each handler focuses on one concern.
- **Flexible chain** — order and composition are configured at runtime.
- **Composable pipelines** — great for cross-cutting concerns like auth, logging, validation.

### ❌ Cons

- **Not guaranteed to be handled** — if no handler in the chain can process the request, it may be silently dropped. Needs a fallback (e.g., a catch-all handler at the end).
- **Harder to debug** — the request may travel several hops before being handled; tracing requires clear logging.
- **Possible performance cost** — a long chain adds overhead, especially if most handlers do nothing.
- **Risk of deep recursion** — very long chains can hit stack limits if implemented recursively.
- **Chain construction overhead** — you must set up the chain correctly in the client (or a factory).

---

## 9. When to Use / When Not to Use

### ✅ Use it when:

- Multiple objects can handle a request, and **which one is not known ahead of time**.
- The set of handlers is **dynamic** (can change at runtime).
- You want to **decouple** sender and receiver.
- You have a **multi-step pipeline** (middleware, filters, validation, auth).
- Adding a new processing step should **not require modifying existing code**.

### ❌ Avoid it when:

- **Exactly one** known object must handle the request — a plain `if` or strategy is simpler.
- Handlers are **not independent** (they depend on each other's internal state).
- **Debugging clarity is more important** than flexibility (e.g., small, fixed logic).
- The chain is **very long and most handlers do nothing** — performance may suffer.

---

## 10. Common Pitfalls

| Pitfall | Fix |
| :--- | :--- |
| **Request never handled** (silent drop) | Add a fallback / default handler at the end of the chain |
| **Broken chain** (a handler forgets to call `super.handle()` / `next.handle()`) | Always test end-to-end; add logging at each handler |
| **Circular chain** (`A → B → A`) | Build the chain once and validate; use immutable chain construction |
| **Shared mutable state** | Handlers should be stateless (except for config); don't store request state in fields |
| **Deep recursion** | Consider an iterative variant (loop over a `List<Handler>`) for very long chains |
| **Overusing the pattern** for trivial logic | Prefer a simple `if` / `switch` when there are only 1–2 branches |

---

## 11. Related Patterns

| Pattern | Relationship |
| :--- | :--- |
| **Decorator** | Both wrap a request, but Decorator **always** passes through and adds behaviour; Chain can **stop** the flow |
| **Composite** | A Composite handler can itself contain a chain of handlers |
| **Command** | The request can be encapsulated as a Command object and passed along the chain |
| **Strategy** | Strategy **selects one** algorithm; Chain tries **multiple** until one handles the request |
| **Template Method** | The abstract `Handler` is often implemented using Template Method (default `handle()` + overrides) |

---

## 12. Quick Cheat Sheet

| Question | Answer |
| :--- | :--- |
| **Category** | Behavioral |
| **One-line summary** | Pass a request along a chain until a handler deals with it |
| **Core participants** | Handler, ConcreteHandler, Client, Request |
| **Key method** | `handle(request)` + `setNext(handler)` |
| **Main benefit** | Loose coupling + Open/Closed |
| **Main risk** | Request may be silently dropped if no handler handles it |
| **Classic real-world example** | Servlet Filter chain, Spring Security filter chain, middleware |¯
| **Good for** | Multi-step pipelines, auth, validation, logging, request processing |
| **Not good for** | Single known handler, trivial logic, very long chains |
| **Variants** | Pure chain (one handler) vs. Impure chain (each handler passes remainder) |

---

## References

- *Design Patterns: Elements of Reusable Object-Oriented Software* — Gamma, Helm, Johnson, Vlissides (GoF)
- [Refactoring.Guru — Chain of Responsibility](https://refactoring.guru/design-patterns/chain-of-responsibility)
- [Baeldung — Chain of Responsibility Pattern in Java](https://www.baeldung.com/chain-of-responsibility-pattern)
- [Spring Security Filter Chain](https://docs.spring.io/spring-security/reference/servlet/architecture.html)

---

*Last updated: 2026-11-28*

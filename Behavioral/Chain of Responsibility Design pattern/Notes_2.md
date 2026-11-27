# Chain of Responsibility Design Pattern --- Complete Notes

> A practical Java + UML guide using an ATM cash-dispensing example.

## 1. What is the Chain of Responsibility pattern?

**Chain of Responsibility (CoR)** is a **behavioral design pattern** in
which a request is passed through a sequence of handler objects. Each
handler decides whether it can handle the request. If it can, it
processes it; otherwise, it forwards the request to the next handler in
the chain.

The sender of the request does not need to know which concrete handler
will process it.

### Simple analogy

Imagine calling a company's support desk:

1.  Level 1 support tries to solve the issue.
2.  If it cannot, it forwards the issue to Level 2.
3.  Level 2 tries.
4.  If necessary, it forwards the issue to Level 3.

The customer starts with one entry point and does not manually choose
every person in the escalation path.

### Important participants

  -----------------------------------------------------------------------
  Participant                         Responsibility
  ----------------------------------- -----------------------------------
  **Client**                          Creates or sends the request to the
                                      first handler

  **Handler**                         Defines the common handling
                                      operation and usually stores a
                                      reference to the next handler

  **Concrete Handler**                Implements the logic for its
                                      particular responsibility

  **Next handler**                    Receives the request when the
                                      current handler cannot or should
                                      not finish it
  -----------------------------------------------------------------------

A handler may: - Handle the request completely. - Handle part of the
request and pass the remainder onward. - Always pass the request
onward. - Reject or stop the request if no handler can process it.

The exact behavior depends on the design.

## 2. ATM cash-dispensing example

Suppose an ATM has notes of:

-   ₹500
-   ₹200
-   ₹100

A customer requests **₹1,700**.

The ATM can process the request using a chain of denomination handlers:

1.  The ₹500 handler calculates how many ₹500 notes can be dispensed: 3
    notes = ₹1,500.
2.  It passes the remaining ₹200 to the ₹200 handler.
3.  The ₹200 handler dispenses 1 note = ₹200.
4.  It passes the remaining ₹0 to the ₹100 handler.
5.  The ₹100 handler has nothing left to dispense.

The customer requested ₹1,700, and the handlers collectively fulfil that
request.

```{=html}
<details>
```
```{=html}
<summary>
```
Illustrative calculation
```{=html}
</summary>
```
  Handler     Amount received     Notes dispensed   Remaining amount
  --------- ----------------- ------------------- ------------------
  ₹500                 ₹1,700   3 × ₹500 = ₹1,500               ₹200
  ₹200                   ₹200     1 × ₹200 = ₹200                 ₹0
  ₹100                     ₹0       0 × ₹100 = ₹0                 ₹0

```{=html}
</details>
```
**Why is this Chain of Responsibility?** Each denomination handler has
one focused responsibility. It processes the part it can handle and
forwards the remaining amount to the next handler without the client
coordinating every denomination.

> Real ATMs have additional concerns: note inventory, cassette status,
> withdrawal limits, authentication, transaction authorization,
> rollback/reversal, and whether the requested amount can be fulfilled.
> The example below focuses on the design pattern, not a complete
> banking system.

## 3. What problems does it solve?

### Problem A: A large conditional block

Without CoR, an ATM service might contain logic like:

``` java
if (amount >= 500) {
    int count = amount / 500;
    // dispense 500 notes
    amount %= 500;
}

if (amount >= 200) {
    int count = amount / 200;
    // dispense 200 notes
    amount %= 200;
}

if (amount >= 100) {
    int count = amount / 100;
    // dispense 100 notes
    amount %= 100;
}
```

This is manageable for three denominations, but the service becomes
harder to maintain as more denominations or different handling rules are
introduced.

### Problem B: Tight coupling

The ATM service knows every denomination and the order in which each one
must be processed. If the denomination logic changes, the ATM service
may also need to change.

### Problem C: Hard to extend

Adding a new denomination or a new processing step can require editing a
central conditional block. This increases the chance of breaking
existing behavior.

### How CoR helps

-   **Reduces coupling:** the client communicates with the first
    handler, not every concrete handler.
-   **Separates responsibilities:** each handler owns one part of the
    processing logic.
-   **Makes the flow extensible:** handlers can be added, removed, or
    reordered by changing the chain configuration.
-   **Supports open/closed design:** new handler classes can often be
    introduced without changing existing handlers or the client.
-   **Makes individual handlers easier to test:** each handler can be
    tested independently.

### What it does not automatically solve

-   It does not guarantee that a request will be handled.
-   It does not decide the correct order of handlers for you.
-   It does not automatically make the code thread-safe.
-   It does not guarantee that the request is processed only once.
-   It does not make a poor chain design good. A very long chain can be
    difficult to debug.

## 4. How to design the pattern

Use this process when designing a Chain of Responsibility solution:

1.  **Identify the request.** What information must travel through the
    chain? In the ATM example, it is the remaining withdrawal amount.
2.  **Identify the independent responsibilities.** Here, each handler is
    responsible for one denomination.
3.  **Create a common handler abstraction.** It defines the operation
    and a way to connect the next handler.
4.  **Implement concrete handlers.** Each handler performs only its own
    work.
5.  **Forward what remains.** After handling its part, a handler passes
    the remaining request to the next handler.
6.  **Build the chain.** The client or a configuration/factory class
    connects the handlers in the intended order.
7.  **Define the end condition.** Decide what happens if the request
    reaches the end with work remaining.
8.  **Test the chain.** Test exact matches, combinations, zero, invalid
    amounts, and amounts that cannot be fulfilled.

### Design questions to answer

-   Can a handler process the whole request, or only part of it?
-   Does a handler stop the chain after processing?
-   What happens if no handler can process the request?
-   Who creates and configures the chain?
-   Is the chain order fixed or configurable?
-   Can handlers be reused safely across multiple requests?

For the ATM example, handlers process part of the amount and forward the
remainder. The chain is configured once in the intended denomination
order.

## 5. General UML class diagram

The following is the generic structure of the pattern.

``` mermaid
classDiagram
    class Client {
        +sendRequest()
    }

    class Handler {
        <<abstract>>
        -nextHandler: Handler
        +setNext(handler: Handler)
        +handle(request)
    }

    class ConcreteHandlerA {
        +handle(request)
    }

    class ConcreteHandlerB {
        +handle(request)
    }

    class ConcreteHandlerC {
        +handle(request)
    }

    Client --> Handler : sends request to
    Handler o--> Handler : next handler
    Handler <|-- ConcreteHandlerA
    Handler <|-- ConcreteHandlerB
    Handler <|-- ConcreteHandlerC
```

### How to read this diagram

-   `Client --> Handler`: the client starts the request at the handler
    abstraction.
-   `Handler o--> Handler`: a handler has a reference to the next
    handler. This is a self-association.
-   `ConcreteHandlerA/B/C` inherit from the common `Handler`.
-   The client does not need to know which concrete handler will
    ultimately process the request.

The `nextHandler` relationship is often represented as an association in
UML. The hollow diamond shown by `o-->` indicates shared aggregation in
Mermaid notation; the important idea is that a handler holds a reference
to another handler. Do not assume the next handler's lifecycle is owned
by the current handler.

## 6. ATM use-case UML class diagram

``` mermaid
classDiagram
    class ATMClient {
        +withdraw(amount: int)
    }

    class CashDispenser {
        <<abstract>>
        -next: CashDispenser
        +setNext(next: CashDispenser)
        +dispense(amount: int)
    }

    class Dispenser500 {
        +dispense(amount: int)
    }

    class Dispenser200 {
        +dispense(amount: int)
    }

    class Dispenser100 {
        +dispense(amount: int)
    }

    ATMClient --> CashDispenser : starts withdrawal
    CashDispenser o--> CashDispenser : forwards remainder to
    CashDispenser <|-- Dispenser500
    CashDispenser <|-- Dispenser200
    CashDispenser <|-- Dispenser100
```

### ATM sequence diagram

This sequence diagram shows how a ₹1,700 request travels through the
chain.

``` mermaid
sequenceDiagram
    actor Customer
    participant ATM as ATM Client
    participant H500 as ₹500 Handler
    participant H200 as ₹200 Handler
    participant H100 as ₹100 Handler

    Customer->>ATM: withdraw(1700)
    ATM->>H500: dispense(1700)
    H500->>H500: dispense 3 × ₹500
    H500->>H200: dispense(200)
    H200->>H200: dispense 1 × ₹200
    H200->>H100: dispense(0)
    H100-->>H200: nothing to dispense
    H200-->>H500: completed
    H500-->>ATM: completed
    ATM-->>Customer: dispense ₹1,700
```

The sequence diagram is a simplified illustration. A production
implementation would also report the notes dispensed and handle
failures.

## 7. Java implementation

This implementation uses plain Java and keeps the example focused on the
pattern.

### Project structure

``` text
chain-of-responsibility/
└── src/
    └── Main.java
```

### Step 1 --- Create the handler abstraction

``` java
abstract class CashDispenser {

    protected CashDispenser next;

    public CashDispenser setNext(CashDispenser next) {
        this.next = next;
        return next;
    }

    public abstract void dispense(int amount);

    protected void forward(int remainingAmount) {
        if (next != null) {
            next.dispense(remainingAmount);
        } else if (remainingAmount > 0) {
            System.out.println(
                "Unable to dispense remaining amount: ₹" + remainingAmount
            );
        }
    }
}
```

**Explanation:**

-   `CashDispenser` is the common handler abstraction.
-   `next` stores the next handler in the chain.
-   `setNext()` connects one handler to another.
-   `dispense()` is abstract because each denomination has its own
    processing logic.
-   `forward()` sends the remaining amount to the next handler.
-   If the chain ends and some amount remains, this simple example
    reports that it cannot dispense the remainder.

The method returns `CashDispenser`, allowing chain setup to be written
fluently.

### Step 2 --- Create the ₹500 handler

``` java
class Dispenser500 extends CashDispenser {

    @Override
    public void dispense(int amount) {
        int numberOfNotes = amount / 500;
        int remainingAmount = amount % 500;

        if (numberOfNotes > 0) {
            System.out.println(
                "Dispensing " + numberOfNotes + " note(s) of ₹500"
            );
        }

        forward(remainingAmount);
    }
}
```

**Explanation:**

For an amount of ₹1,700:

-   `1700 / 500` gives `3` notes.
-   `1700 % 500` gives `200` remaining.
-   The handler dispenses its ₹500 notes and forwards ₹200.

It does not need to know how ₹200 will be handled.

### Step 3 --- Create the ₹200 handler

``` java
class Dispenser200 extends CashDispenser {

    @Override
    public void dispense(int amount) {
        int numberOfNotes = amount / 200;
        int remainingAmount = amount % 200;

        if (numberOfNotes > 0) {
            System.out.println(
                "Dispensing " + numberOfNotes + " note(s) of ₹200"
            );
        }

        forward(remainingAmount);
    }
}
```

**Explanation:**

The ₹200 handler receives only the remainder from the previous handler.
It calculates how many ₹200 notes are needed and forwards what is left.

### Step 4 --- Create the ₹100 handler

``` java
class Dispenser100 extends CashDispenser {

    @Override
    public void dispense(int amount) {
        int numberOfNotes = amount / 100;
        int remainingAmount = amount % 100;

        if (numberOfNotes > 0) {
            System.out.println(
                "Dispensing " + numberOfNotes + " note(s) of ₹100"
            );
        }

        forward(remainingAmount);
    }
}
```

**Explanation:**

This is the last handler in our chain. If the remaining amount is
divisible by ₹100, it can dispense it. If there is still an amount left,
`forward()` reports that no further handler is available.

### Step 5 --- Configure the chain and send the request

``` java
public class Main {

    public static void main(String[] args) {

        CashDispenser dispenser500 = new Dispenser500();
        CashDispenser dispenser200 = new Dispenser200();
        CashDispenser dispenser100 = new Dispenser100();

        // Build the chain: 500 -> 200 -> 100
        dispenser500
            .setNext(dispenser200)
            .setNext(dispenser100);

        // Client starts the request at the first handler
        int withdrawalAmount = 1700;

        dispenser500.dispense(withdrawalAmount);
    }
}
```

**Explanation:**

1.  We create the three concrete handlers.
2.  We connect them in order: ₹500 → ₹200 → ₹100.
3.  The client starts the request only at `dispenser500`.
4.  Each handler processes its denomination and forwards the remainder.
5.  The client does not manually call the ₹200 or ₹100 handler.

### Complete expected output

``` text
Dispensing 3 note(s) of ₹500
Dispensing 1 note(s) of ₹200
```

The ₹100 handler receives `0`, so it does not print anything.

## 8. Trace the execution manually

For `dispenser500.dispense(1700)`:

  --------------------------------------------------------------------------------
  Step          Handler       Calculation          Action         Forwarded amount
  ------------- ------------- -------------------- ------------- -----------------
  1             ₹500          `1700 / 500 = 3`,    Dispense 3 ×               ₹200
                              `1700 % 500 = 200`   ₹500          

  2             ₹200          `200 / 200 = 1`,     Dispense 1 ×                 ₹0
                              `200 % 200 = 0`      ₹200          

  3             ₹100          `0 / 100 = 0`,       No notes                     ₹0
                              `0 % 100 = 0`                      
  --------------------------------------------------------------------------------

This is the central idea: **each handler processes what it can and
passes the remaining request forward.**

## 9. Important limitations in this simplified ATM example

The code demonstrates the pattern, but it is not safe to use as real ATM
software.

### A. Denomination validity

The example accepts any integer amount. A real ATM must validate that
the amount is positive and compatible with the available denominations.

For denominations ₹500, ₹200, and ₹100, an amount such as ₹1,750 cannot
be dispensed exactly. The system must reject it before dispensing any
notes.

### B. Greedy selection is not always enough

This example uses a greedy strategy: use as many larger notes as
possible, then move to smaller notes. That works for many common
denomination sets, but it is not guaranteed to find a solution for every
possible note inventory.

### C. Note inventory

A real ATM must check how many notes are actually available in each
cassette. If the ₹500 cassette has only two notes, the handler cannot
assume it can dispense three.

### D. Atomicity and rollback

A real withdrawal must avoid partial cash dispensing when the full
amount cannot be fulfilled. It needs a planning/reservation phase and
carefully designed failure handling, along with banking transaction
reversal where appropriate.

### E. Concurrency

If two withdrawals happen at the same time, the ATM must prevent both
requests from reserving the same physical notes. Inventory updates need
appropriate synchronization and transaction control.

### F. Error reporting

A production handler should return a structured result (for example,
success/failure, notes dispensed, and remaining amount) rather than only
printing messages.

## 10. When should you use Chain of Responsibility?

Use it when:

-   A request can be processed by one of several handlers.
-   A request needs to pass through multiple processing stages.
-   You want to decouple the sender from the specific receiver.
-   The processing order may change.
-   Each processing step has a distinct responsibility.

Common examples:

  -----------------------------------------------------------------------
  Use case                            Example chain
  ----------------------------------- -----------------------------------
  Customer support                    Level 1 → Level 2 → Level 3

  Web request processing              Authentication → Authorization →
                                      Rate limit → Controller

  Logging                             Debug logger → Info logger → Error
                                      logger

  Expense approval                    Manager → Department head →
                                      Director

  ATM cash dispensing                 ₹500 → ₹200 → ₹100 handlers

  Middleware                          Request handlers connected in
                                      sequence
  -----------------------------------------------------------------------

Not every pipeline is automatically a Chain of Responsibility. The key
idea is that a handler can decide whether or how to handle a request and
pass it to the next handler.

## 11. Chain of Responsibility vs. similar concepts

  -----------------------------------------------------------------------
  Concept                 Main idea               Difference from CoR
  ----------------------- ----------------------- -----------------------
  **Decorator**           Adds behavior around an Focuses on
                          object                  wrapping/enhancing
                                                  behavior, not passing a
                                                  request along handlers

  **Command**             Encapsulates a request  Focuses on representing
                          as an object            a request independently
                                                  of its execution

  **Observer**            Notifies multiple       Usually broadcasts to
                          subscribers about an    subscribers rather than
                          event                   forwarding to the next
                                                  handler

  **Strategy**            Encapsulates            Usually selects one
                          interchangeable         algorithm, rather than
                          algorithms              forming a chain of
                                                  handlers
  -----------------------------------------------------------------------

## 12. Advantages and disadvantages

### Advantages

-   Reduces direct coupling between the sender and concrete handlers.
-   Keeps each handler focused on one responsibility.
-   Makes it easier to add or reorder handlers.
-   Supports flexible request-processing flows.
-   Makes individual handlers easier to unit test.

### Disadvantages

-   A request may reach the end without being handled.
-   The flow can be harder to follow when the chain is long or
    configured dynamically.
-   Debugging can require tracing several handlers.
-   A badly configured chain may skip required processing or process
    requests in the wrong order.
-   There can be a small runtime cost from forwarding through multiple
    handlers.

## 13. Best practices

1.  Keep each handler focused on one responsibility.
2.  Make the chain order explicit and easy to inspect.
3.  Define what happens when no handler can process a request.
4.  Avoid putting all business logic into the base handler.
5.  Prefer structured return values over console printing in real
    applications.
6.  Validate requests before starting irreversible operations.
7.  Be careful when sharing handler instances across threads; avoid
    mutable per-request state in shared handlers.
8.  Unit-test each handler and integration-test the complete chain.
9.  Avoid creating a chain when a simple `if` statement or a
    straightforward loop is clearer.

## 14. Interview-ready summary

**Question: What is the Chain of Responsibility design pattern?**

Chain of Responsibility is a behavioral design pattern in which a
request is passed through a chain of handlers. Each handler either
processes the request (or part of it) and optionally forwards the
remaining request to the next handler. This decouples the sender from
the concrete handler that performs the work.

**Question: How does the ATM example demonstrate it?**

The ATM starts with the ₹500 handler. That handler dispenses as many
₹500 notes as possible and forwards the remainder to the ₹200 handler.
The ₹200 handler does the same and forwards the remaining amount to the
₹100 handler. The client knows only the first handler, not the entire
processing sequence.

**Question: What problem does it solve?**

It avoids tightly coupling the client to every possible handler and
avoids centralizing all handling logic in one large conditional block.
Each handler owns a specific responsibility, and the chain can be
extended or reordered.

**Question: What is the most important relationship in the UML?**

A handler has a reference to the next handler of the same abstraction.
This self-referential association is what allows the chain to be formed.

------------------------------------------------------------------------

#
**One-line memory hook:** The client sends the request to the first
handler; each handler does its part and passes the remaining work to the
next handler.

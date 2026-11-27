# Chain of Responsibility Pattern — E-commerce Refund Approval

## 1. Real-life problem

Imagine an e-commerce company with different refund approval levels:

- Support Agent can approve refunds up to ₹1,000.
- Team Lead can approve refunds up to ₹10,000.
- Operations Manager can approve refunds above ₹10,000.

A refund request should go to the first person in the approval chain who has enough authority.

### Without Chain of Responsibility

The request-handling code may become a long sequence of `if-else` statements:

```java
if (amount <= 1000) {
    // Support Agent approves
} else if (amount <= 10000) {
    // Team Lead approves
} else {
    // Operations Manager approves
}
```

As approval levels grow, this central code becomes harder to maintain. Adding or changing an approval level means modifying the same decision-making code.

## 2. How the pattern solves it

**Chain of Responsibility** passes a request through a sequence of handlers. Each handler either:

1. Handles the request, or
2. Passes it to the next handler.

The requester does not need to know which handler will finally approve the refund.

For this example:

`Support Agent → Team Lead → Operations Manager`

## 3. UML class diagram

```mermaid
classDiagram
    class RefundApprover {
        <<abstract>>
        -RefundApprover nextApprover
        +setNext(RefundApprover) RefundApprover
        +approve(double) void
        #canApprove(double) boolean
        #role() String
    }

    class SupportAgent {
        #canApprove(double) boolean
        #role() String
    }

    class TeamLead {
        #canApprove(double) boolean
        #role() String
    }

    class OperationsManager {
        #canApprove(double) boolean
        #role() String
    }

    RefundApprover <|-- SupportAgent
    RefundApprover <|-- TeamLead
    RefundApprover <|-- OperationsManager
    RefundApprover --> RefundApprover : nextApprover
```

## 4. Java implementation

### Step 1 — Create the base handler

Every approver has a reference to the next approver. The `approve()` method checks whether the current handler can approve the amount. If not, it forwards the request.

```java
abstract class RefundApprover {

    private RefundApprover nextApprover;

    public RefundApprover setNext(RefundApprover nextApprover) {
        this.nextApprover = nextApprover;
        return nextApprover;
    }

    public void approve(double amount) {
        if (canApprove(amount)) {
            System.out.println(role() + " approved refund of ₹" + amount);
        } else if (nextApprover != null) {
            nextApprover.approve(amount);
        } else {
            System.out.println("No approver available for ₹" + amount);
        }
    }

    protected abstract boolean canApprove(double amount);

    protected abstract String role();
}
```

### Step 2 — Create concrete handlers

Each handler defines its own approval limit.

```java
class SupportAgent extends RefundApprover {

    @Override
    protected boolean canApprove(double amount) {
        return amount <= 1000;
    }

    @Override
    protected String role() {
        return "Support Agent";
    }
}

class TeamLead extends RefundApprover {

    @Override
    protected boolean canApprove(double amount) {
        return amount > 1000 && amount <= 10000;
    }

    @Override
    protected String role() {
        return "Team Lead";
    }
}

class OperationsManager extends RefundApprover {

    @Override
    protected boolean canApprove(double amount) {
        return amount > 10000;
    }

    @Override
    protected String role() {
        return "Operations Manager";
    }
}
```

### Step 3 — Build and use the chain

```java
public class RefundApprovalDemo {

    public static void main(String[] args) {

        RefundApprover supportAgent = new SupportAgent();
        RefundApprover teamLead = new TeamLead();
        RefundApprover operationsManager = new OperationsManager();

        supportAgent
                .setNext(teamLead)
                .setNext(operationsManager);

        supportAgent.approve(500);
        supportAgent.approve(5000);
        supportAgent.approve(25000);
    }
}
```

### Output

```text
Support Agent approved refund of ₹500.0
Team Lead approved refund of ₹5000.0
Operations Manager approved refund of ₹25000.0
```

## 5. Understand the execution

For a refund of ₹5,000:

1. The request starts at `SupportAgent`.
2. Support Agent checks the amount. ₹5,000 is above its ₹1,000 limit.
3. The request moves to `TeamLead`.
4. Team Lead checks the amount. ₹5,000 is within its limit.
5. Team Lead approves it. The chain stops.

The client always calls `approve()` on the first handler. It does not need to choose the correct approver itself.

## 6. Final verdict

Use Chain of Responsibility when:

- A request may be handled by one of several handlers.
- The handler should be selected at runtime based on the request.
- You want to avoid a large central `if-else` or `switch` block.
- The order of handlers matters.

**Main benefit:** Each approver owns its own approval rule, and handlers can be added or rearranged without changing the client code.

**Trade-off:** A request may reach the end of the chain without being handled. The application must define what happens in that case.

> **Production note:** This is a learning example. Real refund approval should use `BigDecimal` rather than `double` for money, validate negative amounts, record audit details, and enforce authorization on the server. Approval limits may also come from configuration or a database.

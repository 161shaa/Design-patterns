# Chain of Responsibility — Real-Life Example (Email Spam Filtering)

> A short, practical note using a fresh, real-life scenario: how Gmail/Outlook-style spam filters work.

---

## 1. The Real-Life Problem

Every email that arrives must pass through a series of **spam checks** before it reaches your inbox:

| Check | What it looks for |
| :--- | :--- |
| **Blacklist Filter** | Sender is a known spammer |
| **Keyword Filter** | Subject/body contains spammy words ("FREE", "WIN", "Lottery") |
| **Attachment Filter** | Attachment is `.exe`, `.scr`, or a dangerous file type |
| **Link Filter** | Body contains links to known phishing domains |

**Rule:** The **first** filter that detects spam blocks the email. If all filters pass, the email is delivered to the inbox.

### The Naive Way (Bad)

```java
public void filterEmail(Email email) {
    if (isBlacklisted(email.getSender())) {
        System.out.println("Blocked: blacklisted sender");
    } else if (hasSpamKeywords(email.getSubject())) {
        System.out.println("Blocked: spam keywords");
    } else if (hasDangerousAttachment(email)) {
        System.out.println("Blocked: dangerous attachment");
    } else if (hasPhishingLink(email)) {
        System.out.println("Blocked: phishing link");
    } else {
        System.out.println("Delivered to inbox");
    }
}
```

**Problems:**
- One giant `if-else` — hard to read, test, and modify.
- Adding a new check (e.g., "AI-based spam score") means **editing working code**.
- The caller knows all the rules — **tight coupling**.
- Cannot reorder or enable/disable individual checks at runtime.

---

## 2. How Chain of Responsibility Solves It

- Each spam check becomes its **own class** (a handler / filter).
- Each handler asks: *"Is this email spam by my rule?"*
  - **Yes** → **block** the email and **stop** the chain.
  - **No** → pass the email to the **next** filter.
- If all filters pass → the final step is **deliver to inbox**.
- The client only talks to the **first filter** — it never knows which one blocks the email.

> This is the **pure chain** variant (first handler that detects a problem wins), unlike the ATM example where each handler passed the remainder forward.

---

## 3. UML Diagram

### Mermaid (renders on GitHub)

```mermaid
classDiagram
    class SpamFilter {
        <<abstract>>
        - next: SpamFilter
        + setNext(SpamFilter) SpamFilter
        + check(Email) void
        # isSpam(Email) boolean
    }
    class BlacklistFilter {
        # isSpam(Email) boolean
    }
    class KeywordFilter {
        # isSpam(Email) boolean
    }
    class AttachmentFilter {
        # isSpam(Email) boolean
    }
    class LinkFilter {
        # isSpam(Email) boolean
    }
    class Email
    class MailServer

    SpamFilter <|-- BlacklistFilter
    SpamFilter <|-- KeywordFilter
    SpamFilter <|-- AttachmentFilter
    SpamFilter <|-- LinkFilter
    SpamFilter --> SpamFilter : next
    MailServer ..> SpamFilter : builds chain & calls check()
```

### ASCII fallback

```
                +--------------------------+
                |       SpamFilter         |  <<abstract>>
                |--------------------------|
                | - next: SpamFilter       |
                | + setNext(h): SpamFilter |
                | + check(email): void     |
                | # isSpam(email): boolean |
                +--------------------------+
                           ^
        +------------------+------------------+
        |                  |                  |
  +-------------+  +--------------+  +-----------------+  +-----------+
  | Blacklist   |  | Keyword      |  | Attachment      |  | Link      |
  | Filter      |  | Filter       |  | Filter          |  | Filter    |
  +-------------+  +--------------+  +-----------------+  +-----------+

  MailServer builds:  Blacklist → Keyword → Attachment → Link
  Calls check() on Blacklist only.
```

---

## 4. Code Implementation

### 4.1 Request Object

```java
public class Email {
    private final String sender;
    private final String subject;
    private final String body;
    private final String attachmentType;   // e.g., ".pdf", ".exe", null if none

    public Email(String sender, String subject, String body, String attachmentType) {
        this.sender = sender;
        this.subject = subject;
        this.body = body;
        this.attachmentType = attachmentType;
    }
    public String getSender()         { return sender; }
    public String getSubject()        { return subject; }
    public String getBody()           { return body; }
    public String getAttachmentType() { return attachmentType; }
}
```

### 4.2 Abstract Handler

```java
public abstract class SpamFilter {
    private SpamFilter next;

    public SpamFilter setNext(SpamFilter next) {
        this.next = next;
        return next;   // fluent chaining
    }

    public void check(Email email) {
        if (isSpam(email)) {
            System.out.println("🚫 BLOCKED by " + getClass().getSimpleName()
                + "  [sender=" + email.getSender() + "]");
        } else if (next != null) {
            next.check(email);   // pass to next filter
        } else {
            System.out.println("✅ DELIVERED  [sender=" + email.getSender() + "]");
        }
    }

    protected abstract boolean isSpam(Email email);
}
```

### 4.3 Concrete Filters

```java
import java.util.Set;

public class BlacklistFilter extends SpamFilter {
    private static final Set<String> BLACKLIST = Set.of(
        "spam@lottery.com", "noreply@phishing.net"
    );
    @Override
    protected boolean isSpam(Email email) {
        return BLACKLIST.contains(email.getSender());
    }
}

public class KeywordFilter extends SpamFilter {
    private static final String[] SPAM_WORDS =
        { "FREE", "WIN", "LOTTERY", "URGENT CLAIM" };
    @Override
    protected boolean isSpam(Email email) {
        String text = (email.getSubject() + " " + email.getBody()).toUpperCase();
        for (String w : SPAM_WORDS) {
            if (text.contains(w)) return true;
        }
        return false;
    }
}

public class AttachmentFilter extends SpamFilter {
    @Override
    protected boolean isSpam(Email email) {
        String type = email.getAttachmentType();
        return type != null && (type.equals(".exe") || type.equals(".scr"));
    }
}

public class LinkFilter extends SpamFilter {
    @Override
    protected boolean isSpam(Email email) {
        return email.getBody().contains("http://bit.ly/");
    }
}
```

### 4.4 Client — Builds the Chain

```java
public class MailServer {
    public static void main(String[] args) {
        // Build the chain once
        SpamFilter chain = new BlacklistFilter();
        chain.setNext(new KeywordFilter())
             .setNext(new AttachmentFilter())
             .setNext(new LinkFilter());

        // Send every email to the FIRST filter only
        chain.check(new Email("spam@lottery.com", "Hi", "Hello", null));
        chain.check(new Email("friend@mail.com",  "WIN a FREE iPhone", "Click", null));
        chain.check(new Email("friend@mail.com",  "Invoice", "See attached", ".exe"));
        chain.check(new Email("friend@mail.com",  "Check this", "http://bit.ly/abc", null));
        chain.check(new Email("friend@mail.com",  "Meeting notes", "See you at 5", ".pdf"));
    }
}
```

### 4.5 Output

```
🚫 BLOCKED by BlacklistFilter  [sender=spam@lottery.com]
🚫 BLOCKED by KeywordFilter    [sender=friend@mail.com]
🚫 BLOCKED by AttachmentFilter [sender=friend@mail.com]
🚫 BLOCKED by LinkFilter       [sender=friend@mail.com]
✅ DELIVERED                   [sender=friend@mail.com]
```

---

## 5. Explanation — How the Flow Works

| Email # | Blacklist | Keyword | Attachment | Link | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 — spam@lottery.com | ❌ spam | — | — | — | **Blocked** |
| 2 — "WIN a FREE iPhone" | ✅ | ❌ spam | — | — | **Blocked** |
| 3 — attachment `.exe` | ✅ | ✅ | ❌ spam | — | **Blocked** |
| 4 — `http://bit.ly/...` | ✅ | ✅ | ✅ | ❌ spam | **Blocked** |
| 5 — clean email, `.pdf` | ✅ | ✅ | ✅ | ✅ | **Delivered** |

Each ✅ means "not spam, pass to next." Each ❌ means "spam detected, stop."

**Key observation:** Each email travels **only as far as needed**. Once a filter blocks it, the remaining filters are never touched — saving time and CPU.

---

## 6. Why This Design Wins

| Concern | Naive `if-else` | Chain of Responsibility |
| :--- | :--- | :--- |
| Adding a new check (AI spam score) | Edit the method | Add a new class, link it |
| Reordering checks | Rewrite the `if` order | Change one `setNext` line |
| Disabling a check | Delete code | Simply don't link it |
| Testing each rule | Hard (one big method) | Each filter tested in isolation |
| Adding a "monitor only" mode | Complicated | Wrap a filter, log, pass through |

**Real-world extension:** Gmail does exactly this. Each email passes through **hundreds** of small filters — blacklist, SPF/DKIM, ML classification, attachment scan, link reputation, etc. If any filter flags it, the rest may be skipped. New filters are added all the time **without rewriting the existing pipeline**.

---

## 7. Final Verdict

**Chain of Responsibility** shines in **pipeline-style problems** where:

- Multiple checks must run in sequence.
- The **first** check that finds a problem should short-circuit the rest.
- The set of checks evolves over time.
- Each rule should be **independently testable**.

**This spam filter example is the pure chain** — first handler that detects spam wins and stops.

**Remember:**
- ✅ Perfect for spam filters, auth pipelines, validation chains, request middleware.
- ⚠ Always end with a **fallback behaviour** ("deliver to inbox") — otherwise emails can vanish silently.
- ❌ Don't use it for trivial 1–2 checks — a plain `if` is clearer.

> **One-line summary:** *"Each filter asks — is this spam? If yes, stop. If no, pass it on. If it reaches the end, deliver."*

---

## Quick Cheat Sheet

| Question | Answer |
| :--- | :--- |
| Category | Behavioral |
| Handles how? | First filter that detects spam blocks; otherwise passes to next |
| Participants | `SpamFilter` (abstract), `BlacklistFilter`, `KeywordFilter`, `AttachmentFilter`, `LinkFilter`, `Email`, `MailServer` |
| Key methods | `setNext()`, `check()`, `isSpam()` |
| Main benefit | Add/remove/reorder checks without touching existing filters |
| Main risk | Email vanishes if chain ends with no fallback |
| Real-world link | Gmail/Outlook spam pipelines, Spring Security filter chain, servlet filters |

---

*Last updated: 2026-11-28*

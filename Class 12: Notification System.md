# Design a Notification System (LLD) — Interview & Revision Notes

> Source: CampusX LLD series — "Design a Notification System" (classic LLD interview problem).
> Design patterns combined: **Decorator + Observer + Strategy + Singleton**.
> Approach: **top-down** — build the small pieces first, then integrate with a bridge class (`NotificationService`).

---

## Table of Contents
1. [Problem Statement](#1-problem-statement)
2. [Requirements](#2-requirements)
3. [Pattern-to-Requirement Mapping (the "why")](#3-pattern-to-requirement-mapping)
4. [Step-by-Step Design Evolution](#4-step-by-step-design-evolution)
5. [Final UML Class Diagram](#5-final-uml-class-diagram)
6. [Runtime Flow (Sequence Diagram)](#6-runtime-flow)
7. [Reference Code (C++)](#7-reference-code-c)
8. [Problem in v1 and the Fix (Loose Coupling)](#8-problem-in-v1-and-the-fix)
9. [Comparison Tables](#9-comparison-tables)
10. [SOLID Mapping](#10-solid-mapping)
11. [Limitations & Possible Improvements](#11-limitations--possible-improvements)
12. [Interview Q&A](#12-interview-qa)
13. [How to Present This in an Interview](#13-how-to-present-this-in-an-interview)
14. [Revision Checklist](#14-revision-checklist)
15. [One-Page Cheat Sheet](#15-one-page-cheat-sheet)

---

## 1. Problem Statement

Many applications integrate a **notification service** to send messages to users/clients via **SMS, Email, WhatsApp, Pop-up**, etc.

In LLD we usually treat it as a **third-party black box** ("tell it to send and it sends"). The interview question is: **how would the notification service itself be designed internally?**

Why it is asked so often: it naturally combines **multiple design patterns** and tests whether you can pick the right one for each requirement.

---

## 2. Requirements

The interviewer-given requirements (the lecture mixes functional and non-functional; in a real interview, **clarify both explicitly** to lock the scope).

| # | Requirement | Type |
|---|-------------|------|
| 1 | **Plug-and-play** — integrate into any app with minimal code changes, without changing the app's architecture | Non-functional |
| 2 | **Highly extensible (channels)** — start with SMS, Email, Pop-up; later add WhatsApp etc. with little code change (follow SOLID / Open-Closed) | Non-functional |
| 3 | **Notification itself is dynamically extensible** — add header, footer, signature, timestamp at runtime | Functional |
| 4 | **Store all notifications** (history of what the app sent) | Functional |
| 5 | **Log all notifications** (console for now; extendable to a log file) | Functional |

> **Tip:** Ask the interviewer to separate functional vs non-functional requirements — it makes scope crystal clear.

---

## 3. Pattern-to-Requirement Mapping

| Requirement | Pattern | Why this pattern |
|-------------|---------|------------------|
| Add features (timestamp, signature, header) to a notification **dynamically** | **Decorator** | Adds responsibilities to an object at runtime by wrapping it, without subclass explosion |
| Notify many parties (logger, engine) when a notification is pushed | **Observer** | One-to-many publish/subscribe; observable pushes, observers react |
| Send via Email / SMS / Pop-up / future channels, interchangeable | **Strategy** | Encapsulates each delivery algorithm behind one interface; easily add new ones |
| Only one service / one history list | **Singleton** | A single `NotificationService` instance keeps a single notification history |
| Plug-and-play for the client | **Facade-like bridge** (`NotificationService`) | Client only calls `sendNotification()`; internals hidden |

```mermaid
flowchart LR
    R1[Dynamic notification features] --> D[Decorator]
    R2[Fan-out to logger + channels] --> O[Observer]
    R3[Multiple delivery channels] --> S[Strategy]
    R4[Single history / single service] --> SG[Singleton]
    D & O & S & SG --> SVC[NotificationService bridges all]
```

---

## 4. Step-by-Step Design Evolution

### Step 1 — Notification hierarchy
- `INotification` — abstract class acting as an **interface** (naming convention: prefix **`I`** for abstract classes used as pure interfaces).
  - One method: `getContent()`.
- `SimpleNotification` — concrete class.
  - Holds a `text` string; `getContent()` returns it.
  - Extensible later: `HTMLNotification` (HTML content, images, GIFs, videos) overriding `getContent()` differently.

### Step 2 — Decorator for dynamic extension
- `INotificationDecorator` (abstract) has **both relationships**:
  - **IS-A** `INotification` (inherits, so a decorated notification can be used anywhere a notification is expected)
  - **HAS-A** `INotification` (wraps the object being decorated)
- Concrete decorators:
  - `TimestampDecorator` — prepends a timestamp.
  - `SignatureDecorator` — appends a signature (e.g., company/"Customer Care").
- Each decorator's `getContent()` = **call wrapped notification's `getContent()` + add own feature**.
- Decorators can be **stacked**: `new Signature(new Timestamp(new Simple("...")))`.
  - Order matters: the outermost decorator wraps last.

### Step 3 — Observer: Observable
- `IObservable` (abstract): `add(observer)`, `remove(observer)`, `notify()`; holds a **list of observers**.
- `NotificationObservable` (concrete):
  - Holds `List<IObserver>` and a **`currentNotification`** (`INotification*`).
  - `setNotification(n)` → stores it, then calls `notifyObservers()`.
  - `getNotification()` → returns the current notification object.
  - `getNotificationContent()` → returns `currentNotification->getContent()` (string).
- **Why does the observable hold a notification reference?** Its job is only to *tell observers a notification arrived*. It does not care what they do with it (log, email, SMS...). Observers pull the data back via the getter.

### Step 4 — Observer: Observers
- `IObserver`: single method `update()`.
- On `update()`, observer asks its observable for the latest notification (**pull model**).
- Concrete observers:
  1. **`Logger`** — prints/logs the notification content (console now; file later).
  2. **`NotificationEngine`** — delivers via channels using strategies.

### Step 5 — Strategy: channels
- `INotificationStrategy` (interface): `sendNotification(String content)`.
- Concrete strategies: `EmailStrategy` (takes email in constructor), `SMSStrategy` (takes mobile number), `PopUpStrategy` (needs nothing).
- Each knows **how** to actually send via its channel (email client, SMS gateway, ...). In the lecture they only print "Sending X notification to ..." (simulation).
- `NotificationEngine` is the **Strategy "client"/context**; it does **not** know how to send, it delegates.

### Step 6 — Modified Strategy relationship (key twist)
- Classic Strategy: Context **HAS-A (one)** strategy.
- Here: **One-to-Many** — `NotificationEngine` holds a **list/vector of `INotificationStrategy`**.
- **Why?** A user may want the same notification on **Email AND SMS AND Pop-up** simultaneously (and future channels). A single strategy reference would only support one channel.
- `addNotificationStrategy(strategy)` adds to the list.
- Engine `update()`:
  1. Get content from observable.
  2. Loop over all strategies → `strategy.sendNotification(content)`.

### Step 7 — `NotificationService` (the bridge)
- Connects "how notifications are **created**" (Decorator hierarchy) with "how they are **sent**" (Observer + Strategy).
- Contains:
  - `NotificationObservable` instance (created in its constructor so the client doesn't need to).
  - `List<INotification*>` — **history** of all sent notifications.
  - Static `instance` (Singleton) + private constructor + `getInstance()`.
- `sendNotification(INotification* n)`:
  1. Push to history list.
  2. `observable.setNotification(n)` → triggers `notifyObservers()` → each observer's `update()`.
- **Singleton rationale:** a single service keeps **one** history. Multiple instances would mean multiple scattered histories.

---

## 5. Final UML Class Diagram

```mermaid
classDiagram
    direction TB

    %% ---- Notification + Decorator ----
    class INotification {
        <<abstract>>
        +getContent() string
    }
    class SimpleNotification {
        -text: string
        +getContent() string
    }
    class INotificationDecorator {
        <<abstract>>
        #notification: INotification*
    }
    class TimestampDecorator {
        +getContent() string
    }
    class SignatureDecorator {
        -signature: string
        +getContent() string
    }
    INotification <|-- SimpleNotification
    INotification <|-- INotificationDecorator
    INotificationDecorator o-- INotification : has-a
    INotificationDecorator <|-- TimestampDecorator
    INotificationDecorator <|-- SignatureDecorator

    %% ---- Observer ----
    class IObservable {
        <<abstract>>
        +add(IObserver)
        +remove(IObserver)
        +notifyObservers()
    }
    class NotificationObservable {
        -observers: List~IObserver~
        -currentNotification: INotification*
        +setNotification(INotification*)
        +getNotification() INotification*
        +getNotificationContent() string
    }
    class IObserver {
        <<abstract>>
        +update()
    }
    class Logger {
        -observable: NotificationObservable*
        +update()
    }
    class NotificationEngine {
        -observable: NotificationObservable*
        -strategies: List~INotificationStrategy~
        +addNotificationStrategy(INotificationStrategy)
        +update()
    }
    IObservable <|-- NotificationObservable
    IObserver <|-- Logger
    IObserver <|-- NotificationEngine
    NotificationObservable o-- IObserver : many
    NotificationObservable o-- INotification : current
    Logger --> NotificationObservable : observes
    NotificationEngine --> NotificationObservable : observes

    %% ---- Strategy ----
    class INotificationStrategy {
        <<abstract>>
        +sendNotification(content: string)
    }
    class EmailStrategy
    class SMSStrategy
    class PopUpStrategy
    INotificationStrategy <|-- EmailStrategy
    INotificationStrategy <|-- SMSStrategy
    INotificationStrategy <|-- PopUpStrategy
    NotificationEngine o-- INotificationStrategy : one-to-many

    %% ---- Singleton service ----
    class NotificationService {
        <<singleton>>
        -instance: NotificationService*$
        -observable: NotificationObservable*
        -notifications: List~INotification*~
        -NotificationService()
        +getInstance()$ NotificationService*
        +getObservable() NotificationObservable*
        +sendNotification(INotification*)
    }
    NotificationService o-- NotificationObservable
    NotificationService o-- INotification : history
    Logger ..> NotificationService : default ctor gets observable
    NotificationEngine ..> NotificationService : default ctor gets observable
```

**Reading the diagram in 3 zones (how the lecturer explains it):**
1. **Creation zone** — `INotification` + decorators (build the message).
2. **Delivery zone** — Observable/Observers + Strategies (send/log the message).
3. **Bridge** — `NotificationService` (singleton) connects zone 1 → zone 2.

---

## 6. Runtime Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as NotificationService (Singleton)
    participant O as NotificationObservable
    participant L as Logger (Observer)
    participant E as NotificationEngine (Observer)
    participant ST as Strategies (Email/SMS/PopUp)

    C->>C: n = new SimpleNotification("Your order has been shipped")
    C->>C: n = new TimestampDecorator(n)
    C->>C: n = new SignatureDecorator(n, "Customer Care")
    C->>S: sendNotification(n)
    S->>S: notifications.push_back(n)  (history)
    S->>O: setNotification(n)
    O->>O: notifyObservers()
    O->>L: update()
    L->>O: getNotificationContent()
    L-->>L: log to console
    O->>E: update()
    E->>O: getNotificationContent()
    loop each strategy
        E->>ST: sendNotification(content)
    end
```

**Sample output (lecture):**
```
Logging new notification: <timestamp> Your order has been shipped ... Customer Care
Sending EMAIL notification to <email>: ...
Sending SMS notification to <mobile>: ...
Sending POPUP notification: ...
```

---

## 7. Reference Code (C++)

> The lecture's code was shown on screen; this is a faithful reconstruction from the explanation. Concepts match: private singleton ctor, static instance initialised to `nullptr`, destructor deleting the notification, pointers used for polymorphism.

```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;

/* ================= 1. Notification + Decorators ================= */
class INotification {
public:
    virtual string getContent() = 0;
    virtual ~INotification() {}
};

class SimpleNotification : public INotification {
    string text;
public:
    SimpleNotification(const string& msg) : text(msg) {}
    string getContent() override { return text; }
};

class INotificationDecorator : public INotification {   // IS-A
protected:
    INotification* notification;                         // HAS-A
public:
    INotificationDecorator(INotification* n) : notification(n) {}
    virtual ~INotificationDecorator() { delete notification; }
};

class TimestampDecorator : public INotificationDecorator {
public:
    TimestampDecorator(INotification* n) : INotificationDecorator(n) {}
    string getContent() override {
        // static here; use a util to fetch current time in real code
        return "[2025-04-13 14:22:00] " + notification->getContent();
    }
};

class SignatureDecorator : public INotificationDecorator {
    string signature;
public:
    SignatureDecorator(INotification* n, const string& sig)
        : INotificationDecorator(n), signature(sig) {}
    string getContent() override {
        return notification->getContent() + "\n-- " + signature;
    }
};

/* ================= 2. Observer pattern ================= */
class IObserver {
public:
    virtual void update() = 0;
    virtual ~IObserver() {}
};

class IObservable {
public:
    virtual void add(IObserver* o) = 0;
    virtual void remove(IObserver* o) = 0;
    virtual void notifyObservers() = 0;
    virtual ~IObservable() {}
};

class NotificationObservable : public IObservable {
    vector<IObserver*> observers;
    INotification* currentNotification = nullptr;
public:
    void add(IObserver* o) override { observers.push_back(o); }   // no duplicate check (simplified)
    void remove(IObserver* o) override {
        for (auto it = observers.begin(); it != observers.end(); ++it)
            if (*it == o) { observers.erase(it); break; }
    }
    void notifyObservers() override {
        for (auto* o : observers) o->update();
    }
    void setNotification(INotification* n) {
        if (currentNotification != nullptr) delete currentNotification; // free old (lecture does this)
        currentNotification = n;
        notifyObservers();
    }
    INotification* getNotification() { return currentNotification; }
    string getNotificationContent() { return currentNotification->getContent(); }
    ~NotificationObservable() { delete currentNotification; }
};

/* ================= 3. Strategy pattern ================= */
class INotificationStrategy {
public:
    virtual void sendNotification(const string& content) = 0;
    virtual ~INotificationStrategy() {}
};

class EmailStrategy : public INotificationStrategy {
    string email;
public:
    EmailStrategy(const string& e) : email(e) {}
    void sendNotification(const string& content) override {
        cout << "Sending EMAIL notification to " << email << ": " << content << endl;
    }
};

class SMSStrategy : public INotificationStrategy {
    string mobile;
public:
    SMSStrategy(const string& m) : mobile(m) {}
    void sendNotification(const string& content) override {
        cout << "Sending SMS notification to " << mobile << ": " << content << endl;
    }
};

class PopUpStrategy : public INotificationStrategy {
public:
    void sendNotification(const string& content) override {
        cout << "Sending POPUP notification: " << content << endl;
    }
};

/* ================= 4. Singleton bridge ================= */
class NotificationService {
    NotificationObservable* observable;
    vector<INotification*> notifications;                // history
    static NotificationService* instance;
    NotificationService() { observable = new NotificationObservable(); }   // private ctor
public:
    static NotificationService* getInstance() {
        if (instance == nullptr) instance = new NotificationService();
        return instance;
    }
    NotificationObservable* getObservable() { return observable; }
    void sendNotification(INotification* n) {
        notifications.push_back(n);          // keep history
        observable->setNotification(n);      // triggers observers
    }
    ~NotificationService() { delete observable; }
};
NotificationService* NotificationService::instance = nullptr;

/* ================= 5. Concrete Observers ================= */
class Logger : public IObserver {
    NotificationObservable* observable;
public:
    Logger() {                                            // v2: loose coupling
        observable = NotificationService::getInstance()->getObservable();
        observable->add(this);                            // self-register
    }
    void update() override {
        cout << "Logging new notification: " << observable->getNotificationContent() << endl;
    }
};

class NotificationEngine : public IObserver {
    NotificationObservable* observable;
    vector<INotificationStrategy*> strategies;            // ONE-TO-MANY
public:
    NotificationEngine() {
        observable = NotificationService::getInstance()->getObservable();
        observable->add(this);
    }
    void addNotificationStrategy(INotificationStrategy* s) { strategies.push_back(s); }
    void update() override {
        string content = observable->getNotificationContent();
        for (auto* s : strategies) s->sendNotification(content);
    }
};

/* ================= 6. Client (v2 — plug & play) ================= */
int main() {
    NotificationService* service = NotificationService::getInstance();

    Logger logger;                                        // no observable passed!
    NotificationEngine engine;
    engine.addNotificationStrategy(new EmailStrategy("user@example.com"));
    engine.addNotificationStrategy(new SMSStrategy("9876543210"));
    engine.addNotificationStrategy(new PopUpStrategy());

    INotification* n = new SimpleNotification("Your order has been shipped");
    n = new TimestampDecorator(n);
    n = new SignatureDecorator(n, "Customer Care");

    service->sendNotification(n);
    return 0;
}
```

---

## 8. Problem in v1 and the Fix

### v1 client code (tightly coupled)
Client had to:
1. Get the `NotificationService` instance.
2. Fetch the `Observable` from it.
3. Create `new Logger(observable)` and `new NotificationEngine(observable)`.
4. Call `observable->add(logger)` and `observable->add(engine)` manually.

→ Too much internal knowledge leaks to the client. **Violates the plug-and-play goal.**

### v2 fix (one small change in observers)
Add a **default constructor** to each concrete observer that:
1. Gets the observable from `NotificationService::getInstance()->getObservable()`.
2. **Registers itself**: `observable->add(this)`.

```mermaid
flowchart LR
    subgraph v1[v1 — Client does everything]
      A1[get service] --> A2[get observable] --> A3[new Logger&#40;observable&#41;] --> A4[observable.add&#40;logger&#41;]
    end
    subgraph v2[v2 — Observer self-registers]
      B1[new Logger&#40;&#41;] --> B2[ctor fetches observable + add&#40;this&#41;]
    end
```

**Result:** Client just creates observers (empty constructors), builds/decorates the notification, and calls `sendNotification()`. No observable/observer plumbing visible.

**UML impact:** new relationship — each concrete observer **HAS-A / depends on `NotificationService`**.

**Key concept:** `this` = pointer to the current object. Passing `this` to `add()` registers the observer itself.

---

## 9. Comparison Tables

### 9.1 Classic Strategy vs Strategy in this design
| Aspect | Classic Strategy | This design |
|--------|------------------|-------------|
| Context → Strategy relation | One (HAS-A single strategy) | **One-to-many** (list of strategies) |
| Active strategies at once | 1 | Many (Email + SMS + PopUp) |
| Swap at runtime | Replace strategy | Add/remove from list |
| Why changed | — | User wants same notification on all channels |

### 9.2 Decorator IS-A vs HAS-A
| Relationship | Purpose |
|--------------|---------|
| **IS-A** (inherits `INotification`) | Decorated object is substitutable wherever a notification is expected; allows stacking |
| **HAS-A** (wraps `INotification*`) | Holds the wrapped object so it can call its `getContent()` and add behavior |

### 9.3 Roles of each component
| Component | Pattern | Role | Knows about delivery? |
|-----------|---------|------|----------------------|
| `INotification`, `SimpleNotification` | Decorator (component) | Message content | No |
| `TimestampDecorator`, `SignatureDecorator` | Decorator (concrete) | Add features to content | No |
| `NotificationObservable` | Observer (subject) | Announces new notification | No |
| `Logger` | Observer | Logs content | No (only logs) |
| `NotificationEngine` | Observer + Strategy context | Fans out to channels | Delegates |
| `Email/SMS/PopUpStrategy` | Strategy | Actually sends via a channel | **Yes** |
| `NotificationService` | Singleton / bridge | Stores history, entry point | No |

### 9.4 v1 vs v2 client
| Aspect | v1 | v2 |
|--------|----|----|
| Client creates observable | Yes (via `getObservable`) | No |
| Client passes observable to observers | Yes | No |
| Client calls `add()` | Yes | No (self-registration) |
| Coupling to internals | High | Low |
| Plug-and-play | Weak | Strong |

### 9.5 Push vs Pull in Observer (used here)
| Model | Description | Here |
|-------|-------------|------|
| Push | Observable sends data in `update(data)` | No |
| **Pull** | `update()` has no data; observer calls getter on observable | **Yes** (`getNotificationContent()`) |

---

## 10. SOLID Mapping

| Principle | Where it shows |
|-----------|----------------|
| **S** — Single Responsibility | Decorators only decorate; strategies only send; logger only logs; service only bridges/stores history |
| **O** — Open/Closed | New channel → new `INotificationStrategy`; new decoration → new decorator; new observer → new `IObserver`. No existing class modified |
| **L** — Liskov | Any decorator/strategy/observer substitutes its interface without breaking the flow |
| **I** — Interface Segregation | Tiny interfaces: `INotification`(1 method), `IObserver`(1), `INotificationStrategy`(1) |
| **D** — Dependency Inversion | Engine depends on `INotificationStrategy`, observers depend on `IObservable`/abstractions, decorators on `INotification` |

---

## 11. Limitations & Possible Improvements

**Acknowledged in the lecture (simplifications):**
- `add()` doesn't check for duplicate observers; `remove()` doesn't validate existence.
- Timestamp is **static/hard-coded** — fetch real current time from a utility.
- Email/SMS/PopUp only **print** to console (simulation); real impl would use email client / SMS gateway.
- Logging goes to **console**; extendable to a **log file** (new observer/new logger strategy).
- Notification only has `SimpleNotification`; `HTMLNotification` (images/GIFs/videos) is a natural extension.
- Memory: `setNotification` deletes the previous notification.

**Additional production-level ideas (good to mention as follow-ups, not from the lecture):**
- **Thread safety** for Singleton (double-checked locking / `std::call_once` / static local in C++11, `synchronized`/enum in Java).
- **Smart pointers** (`unique_ptr`/`shared_ptr`) instead of raw pointers to avoid ownership bugs (note: `NotificationService` history holds pointers that the observable may delete → dangling pointer risk in the lecture's design).
- **Async delivery** with a queue (Kafka/RabbitMQ) so slow channels don't block.
- **Retry / failure handling** per channel; **priority** levels; **rate limiting**; **user preferences** (per-user channel selection).
- **Templates** and localization.
- Persisting history in a DB instead of an in-memory list.

---

## 12. Interview Q&A

**Q1. Why is a notification system a good fit for the Observer pattern?**
A. Many parties (logger, delivery engine, future analytics) need to react when a notification is pushed. The observable only announces; it doesn't care what observers do. New reactions = new observers, with no change to existing code.

**Q2. Why use Decorator instead of subclassing (e.g., `TimestampedSignedNotification`)?**
A. Features must be added **dynamically** and in **combinations**. Subclassing leads to class explosion (2ⁿ combos). Decorators stack at runtime: `Signature(Timestamp(Simple))`.

**Q3. Why does the decorator both inherit and hold `INotification`?**
A. IS-A lets it be used anywhere an `INotification` is expected (and be wrapped again). HAS-A lets it delegate to the wrapped object and add behavior.

**Q4. Why Strategy for channels? Why not `if/else` on channel type?**
A. `if/else` violates Open/Closed — every new channel edits the engine. Strategy isolates each channel's delivery logic; adding WhatsApp = one new class + `addNotificationStrategy()`.

**Q5. Why did you change Strategy from one to one-to-many?**
A. The user may want the same notification on multiple channels at once. The engine keeps a list of strategies and loops over them.

**Q6. Why is `NotificationService` a Singleton?**
A. It maintains the **notification history**. Multiple instances → multiple fragmented histories. Single instance → single source of truth. (Also it owns the single observable.)

**Q7. How do you make Singleton thread-safe?**
A. Lecture shows the lazy `getInstance()` with null check (not thread-safe). Fix: mutex/double-checked locking, `std::call_once`, or C++11 function-local static; in Java use eager init, `synchronized`, holder idiom, or enum.

**Q8. Why does the Observable hold a reference to the notification?**
A. Its job: announce "a new notification arrived." Observers then **pull** the content via `getNotificationContent()`. The observable doesn't know what happens next.

**Q9. How is it "plug-and-play"?**
A. Client only: (1) instantiates observers with default constructors (self-registering), (2) builds/decorates a notification, (3) calls `sendNotification()`. No observable/observer wiring or architectural change in the host app.

**Q10. What does `observable->add(this)` do in the observer constructor?**
A. `this` is the pointer to the object being constructed; passing it registers the observer itself in the observable's list, so the client needn't.

**Q11. How would you add WhatsApp notifications?**
A. Create `WhatsAppStrategy : INotificationStrategy`, then `engine.addNotificationStrategy(new WhatsAppStrategy(number))`. No existing class changes → Open/Closed.

**Q12. How would you add an HTML/rich notification?**
A. New `HTMLNotification : INotification` overriding `getContent()`. Decorators still work since they depend on `INotification`.

**Q13. How would you log to a file instead of the console?**
A. Change `Logger.update()` target or add a `FileLogger` observer (or a logging strategy). Observer pattern makes this additive.

**Q14. Where else might the same design go wrong at scale?**
A. Synchronous fan-out blocks on slow channels; no retries; in-memory history; raw-pointer ownership. Fix with async queues, retry/backoff, DB persistence, smart pointers.

**Q15. Difference between Observer and Strategy here?**
A. Observer = *who gets informed* when something happens (decoupled fan-out). Strategy = *how* a specific task (sending) is performed (swappable algorithm). Engine is an observer **and** a strategy context.

**Q16. What's the order of decorators and does it matter?**
A. Yes. `Signature(Timestamp(Simple))` → timestamp prepended first, then signature appended → `[time] message -- signature`. Order changes output.

**Q17. Why did you build top-down / bottom-up?**
A. Built small components first (notification, observers, strategies), then the large service last so it integrates easily as a bridge.

**Q18. Why prefix `I` on class names?**
A. Naming convention (from earlier lectures): abstract classes serving as pure interfaces get an `I` prefix (e.g., `INotification`).

---

## 13. How to Present This in an Interview

1. **Clarify requirements** (functional + non-functional) — write them down.
2. **Map requirement → pattern** out loud (table in §3).
3. **Draw in this order:** Notification + Decorators → Observable/Observers → Strategies → NotificationService (Singleton).
4. **Explain the twist:** Strategy becomes one-to-many; observers self-register.
5. **Walk through the flow** (sequence diagram in §6) with one concrete example ("Your order has been shipped").
6. **Re-check requirements** against the design (plug-and-play ✔, extensible ✔, dynamic notification ✔, store ✔, log ✔).
7. **Mention limitations/extensions** (thread-safety, async, retries).

---

## 14. Revision Checklist

- [ ] Can I state all 5 requirements and tag functional vs non-functional?
- [ ] Can I map each requirement to its pattern (Decorator / Observer / Strategy / Singleton)?
- [ ] Can I explain **why** Decorator has both IS-A and HAS-A?
- [ ] Can I draw the Observer part: `IObservable`, `NotificationObservable`, `IObserver`, `Logger`, `NotificationEngine`?
- [ ] Do I remember why the observable stores `currentNotification` (pull model)?
- [ ] Can I explain why Strategy is **one-to-many** here?
- [ ] Can I explain what `NotificationService` does (history + bridge + singleton)?
- [ ] Can I explain the v1 → v2 refactor (default ctor + `add(this)`)?
- [ ] Can I list SOLID principles satisfied and give an example for each?
- [ ] Can I add WhatsApp / HTML notification / file logger without touching existing code?
- [ ] Can I list limitations and improvements (thread safety, smart pointers, async, retry)?
- [ ] Can I write the Singleton skeleton (private ctor, static instance = `nullptr`, `getInstance()`)?

---

## 15. One-Page Cheat Sheet

```
CREATE (Decorator)          BRIDGE (Singleton)            DELIVER (Observer + Strategy)
INotification               NotificationService           NotificationObservable
 ├─ SimpleNotification       - history list                 - observers[]
 └─ INotificationDecorator   - observable                   - currentNotification
     ├─ TimestampDecorator   + sendNotification(n)          IObserver.update()
     └─ SignatureDecorator      1. history.push(n)           ├─ Logger → console/file
                                2. observable.set(n)         └─ NotificationEngine
                                                                  └─ strategies[] (1..*)
                                                                      ├─ EmailStrategy
                                                                      ├─ SMSStrategy
                                                                      └─ PopUpStrategy
```

**Flow in one line:** `new Simple → wrap decorators → service.sendNotification → history.push → observable.setNotification → notifyObservers → Logger.update (log) + Engine.update (loop strategies → send)`.

**Golden lines:**
- *Decorator* → add features **dynamically**.
- *Observer* → **notify many** when something happens.
- *Strategy* → **swap/add** delivery algorithms (here: **many at once**).
- *Singleton* → **one** service, **one** history.
- *Self-registering observers* → **plug-and-play** client.

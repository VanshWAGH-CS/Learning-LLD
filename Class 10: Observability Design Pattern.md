# 👀 Observer Design Pattern

> CampusX LLD Series: revision and interview notes

## 📑 Contents
1. [The Problem](#1-the-problem)
2. [Polling vs Pushing](#2-polling-vs-pushing)
3. [Definition](#3-definition)
4. [Standard UML](#4-standard-uml)
5. [YouTube Example](#5-youtube-example)
6. [C++ Code](#6-c-code)
7. [SRP Trade-off](#7-srp-trade-off)
8. [Use Cases](#8-use-cases)
9. [Interview Q&A](#9-interview-qa)
10. [Revision Checklist](#10-revision-checklist)

---

## 1. The Problem

One object changes state, and many other objects want to know **when** it changed and **what** the new value is.

| Term | Meaning | YouTube analogy |
|---|---|---|
| **Observable / Subject** | Object being watched | Channel |
| **Observer** | Object that watches | Subscriber |
| **Relationship** | One-to-many | One channel, many subscribers |

## 2. Polling vs Pushing

```mermaid
flowchart LR
    subgraph Polling
        O1[Observer] -- "Changed? (repeatedly)" --> S1[Observable]
        S1 -- "No... No... Yes" --> O1
    end
    subgraph Pushing
        S2[Observable] -- "I changed!" --> A[Observer 1]
        S2 -- "I changed!" --> B[Observer 2]
    end
```

| Aspect | Polling | Pushing (Observer) |
|---|---|---|
| Who initiates | Observer | Observable |
| When | At some chosen frequency | Only on state change |
| Wasted requests | Many | No repeated "changed?" checks |
| Main difficulty | Choosing the frequency | Maintaining the observer list |

## 3. Definition

> **Define a one-to-many relationship between objects so that when one object changes state, all of its dependents are notified and updated automatically.**

## 4. Standard UML

```mermaid
classDiagram
    class IObservable {
        <<interface>>
        +add(IObserver o)
        +remove(IObserver o)
        +notify()
    }
    class IObserver {
        <<interface>>
        +update()
    }
    class ConcreteObservable {
        -List~IObserver~ observers
        +add(IObserver o)
        +remove(IObserver o)
        +notify()
        +getValue()
    }
    class ConcreteObserver {
        -ConcreteObservable observable
        +update()
    }
    IObservable <|.. ConcreteObservable
    IObserver <|.. ConcreteObserver
    ConcreteObservable "1" o-- "*" IObserver : notifies
    ConcreteObserver --> ConcreteObservable : has-a
```

**Naming convention:** the `I` prefix marks an interface. In C++ this is a class whose methods are all pure virtual. It acts as a contract.

| Method | Belongs to | Job |
|---|---|---|
| `add(o)` | Observable | Register an observer |
| `remove(o)` | Observable | Deregister an observer |
| `notify()` | Observable | Loop over observers and call `update()` |
| `update()` | Observer | Read the new value and react |

**Why does a concrete observer hold a concrete observable?** `update()` takes no parameters, so the observer needs a reference to know whom to read from. Depending on abstractions is the usual rule; this is a deliberate exception so that `getValue()` is directly accessible.

The collection can be a list, set or map. That is an implementation detail.

## 5. YouTube Example

| Generic | YouTube |
|---|---|
| `IObservable` | `IChannel` |
| `IObserver` | `ISubscriber` |
| `add` / `remove` | `subscribe` / `unsubscribe` |
| `notify` | `notifySubscribers` |
| `getValue` | `getVideoData` |

`getVideoData()` lives in the concrete `Channel`, not in `IChannel`, so other implementations can expose different data.

```mermaid
sequenceDiagram
    participant M as main
    participant C as Channel
    participant V as Varun
    participant T as Tarun
    M->>C: subscribe(Varun)
    M->>C: subscribe(Tarun)
    M->>C: uploadVideo(title)
    C->>C: notifySubscribers()
    C->>V: update()
    V->>C: getVideoData()
    C-->>V: latest video
    C->>T: update()
    T->>C: getVideoData()
    C-->>T: latest video
    M->>C: unsubscribe(Varun)
    M->>C: uploadVideo(title 2)
    C->>T: update()
    T->>C: getVideoData()
    C-->>T: latest video
```

## 6. C++ Code

Reconstructed from the lecture's walkthrough, so it may differ slightly from the on-screen code. Virtual destructors are added as good practice.

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>
using namespace std;

class ISubscriber {
public:
    virtual void update() = 0;
    virtual ~ISubscriber() = default;
};

class IChannel {
public:
    virtual void subscribe(ISubscriber* s) = 0;
    virtual void unsubscribe(ISubscriber* s) = 0;
    virtual void notifySubscribers() = 0;
    virtual ~IChannel() = default;
};

class Channel : public IChannel {
    vector<ISubscriber*> subscribers;   // observers (not owned)
    string name;
    string latestVideo;
public:
    Channel(const string& name) : name(name) {}

    void subscribe(ISubscriber* s) override {
        if (find(subscribers.begin(), subscribers.end(), s) == subscribers.end())
            subscribers.push_back(s);
    }

    void unsubscribe(ISubscriber* s) override {
        auto it = find(subscribers.begin(), subscribers.end(), s);
        if (it != subscribers.end()) subscribers.erase(it);
    }

    void notifySubscribers() override {
        for (ISubscriber* s : subscribers) s->update();
    }

    void uploadVideo(const string& title) {
        latestVideo = title;
        cout << "\n[" << name << " uploaded \"" << title << "\"]\n";
        notifySubscribers();
    }

    string getVideoData() const {
        return "Check out our new video: " + latestVideo;
    }
};

class Subscriber : public ISubscriber {
    string name;
    Channel* channel;                   // concrete subject, used to read state
public:
    Subscriber(const string& name, Channel* channel) : name(name), channel(channel) {}

    void update() override {
        cout << "Hey " << name << ", " << channel->getVideoData() << "\n";
    }
};

int main() {
    Channel channel("CoderArmy");
    Subscriber varun("Varun", &channel);
    Subscriber tarun("Tarun", &channel);

    channel.subscribe(&varun);
    channel.subscribe(&tarun);
    channel.uploadVideo("Observer Pattern Tutorial");

    channel.unsubscribe(&varun);
    channel.uploadVideo("Decorator Pattern Tutorial");
}
```

**Output**

```text

[CoderArmy uploaded "Observer Pattern Tutorial"]
Hey Varun, Check out our new video: Observer Pattern Tutorial
Hey Tarun, Check out our new video: Observer Pattern Tutorial

[CoderArmy uploaded "Decorator Pattern Tutorial"]
Hey Tarun, Check out our new video: Decorator Pattern Tutorial
```

## 7. SRP Trade-off

The concrete `Channel` has **two responsibilities**, so it breaks the Single Responsibility Principle:

1. Observer logic: `subscribe`, `unsubscribe`, `notifySubscribers`
2. Business logic: `uploadVideo`, `getVideoData`

**Possible fix:** make `IChannel` a class that holds the list and implements the three observer methods (so no longer a pure interface). `Channel` then keeps only business logic.

**Why the lecture accepts the violation:**
- The guiding idea is to separate what changes from what stays the same.
- The assumption here is that only the business logic will change; subscribe/unsubscribe/notify stay as they are.
- Splitting adds complexity for little benefit. Principles can be traded off deliberately.

## 8. Use Cases

| Use case | Observable | Observers |
|---|---|---|
| Notification service | Notification server | Recipients |
| News feed (Facebook / Instagram) | Account that posts | Followers / friends |
| Event handling (frontend) | Event source | Event listeners |

## 9. Interview Q&A

*Q1–Q6 follow the lecture. Q7–Q10 are extra preparation beyond it.*

**Q1. What is the Observer pattern?**
A one-to-many dependency where a state change in one object automatically notifies all its dependents.

**Q2. Why is it better than polling?**
Observers don't keep asking for changes. The observable informs them only when something changes, and nobody has to pick a polling frequency.

**Q3. Why does `update()` take no arguments here?**
The observer holds a reference to the observable and pulls the data it needs.

**Q4. Which SOLID principle can it break?**
SRP, because the concrete observable manages subscriptions and business logic.

**Q5. What does "subscribe" mean internally?**
The observable stores a reference to the observer so it can call it later.

**Q6. Where would you use it?**
Notifications, news feeds, event listeners.

**Q7. Push model vs pull model within Observer?**

| Model | Signature | Trade-off |
|---|---|---|
| Push | `update(data)` | Simple, but every observer gets the same payload |
| Pull | `update()` then read from subject | Flexible, but couples observer to subject |

The lecture's code notifies by push and reads data by pull.

**Q8. What is the lapsed listener problem?**
An observer that never unsubscribes stays referenced. This leaks memory in garbage-collected languages, or leaves a dangling raw pointer in C++ if it is destroyed. Unsubscribe in time, or use `weak_ptr`.

**Q9. What if an observer unsubscribes during notification?**
Modifying the `vector` while iterating over it can invalidate iterators. Iterate over a copy of the list.

**Q10. Observer vs Publish-Subscribe?**
In Observer, the subject calls its observers directly. In Pub-Sub, a broker or event bus sits between publishers and subscribers, so they need not know each other.

## 10. Revision Checklist

- [ ] Explain subject vs observer and the one-to-many relationship
- [ ] Compare polling and pushing
- [ ] State the definition
- [ ] Draw the UML with all four classes
- [ ] Explain why the concrete observer holds the concrete observable
- [ ] Code the YouTube example from scratch
- [ ] Explain the SRP violation, the fix and the trade-off
- [ ] Give three real-world use cases
- [ ] Answer the push/pull, lapsed listener and Pub-Sub questions

## ⚡ 30-Second Summary

**Observable keeps a list of observers → state changes → `notify()` → each `update()` → observer reads the new value.**

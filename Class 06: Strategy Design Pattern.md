# Strategy Design Pattern

> **Series:** LLD, Coder Army | **Topic:** First design pattern | **Code:** C++
> Notes follow the lecture. Items marked **➕ Added** go beyond it or tighten what was said.

## Contents

1. [What are design patterns?](#1-what-are-design-patterns)
2. [Problem: the robot simulator](#2-problem-the-robot-simulator)
3. [Why inheritance fails here](#3-why-inheritance-fails-here)
4. [Strategy pattern](#4-strategy-pattern)
5. [Applying it to the robots](#5-applying-it-to-the-robots)
6. [C++ code](#6-c-code)
7. [Removing inheritance completely](#7-removing-inheritance-completely)
8. [Standard UML](#8-standard-uml)
9. [Real-world examples](#9-real-world-examples)
10. [When to use it, and when not to](#10-when-to-use-it-and-when-not-to)
11. [Interview Q&A](#11-interview-qa)
12. [Revision checklist](#12-revision-checklist)

---

## 1. What are design patterns?

- **Design pattern:** a proven, reusable solution to a problem that keeps recurring in software design.
- Why use them: reuse the experience of developers who already solved the problem.
- Goal: a **flexible design**, where a new feature needs minimal code change and time.
- **Change is the only constant.** Applications keep evolving.
- There are **23 classic (Gang of Four) patterns**.

**Core idea:** separate **what changes** from **what stays the same**, so changes don't ripple into stable code.

> ➕ **Added:** The lecture says all patterns express this idea in different ways. Treat it as a strong common theme, not a formal definition of every pattern.

| Tool | Purpose |
|---|---|
| OOP concepts | Building blocks |
| SOLID principles | Guidelines for good design |
| Design patterns | Reusable solutions to recurring problems |

---

## 2. Problem: the robot simulator

We need to simulate different robots. Each can `walk()`, `talk()` and has its own look, `projection()` (abstract).

```mermaid
classDiagram
    class Robot {
        <<abstract>>
        +walk()
        +talk()
        +projection()*
    }
    Robot <|-- CompanionRobot
    Robot <|-- WorkerRobot
```

This works fine until new features arrive.

---

## 3. Why inheritance fails here

| Step | Change | Attempted fix | New problem |
|---|---|---|---|
| 1 | `SparrowRobot`, `CrowRobot` can fly | Add `fly()` to each | Duplicate code, breaks **DRY** |
| 2 | Remove duplication | Move `fly()` to `Robot` | **Every** robot can now fly |
| 3 | Only some should fly | `FlyableRobot` / `NonFlyableRobot` layer | Deeper hierarchy |
| 4 | `JetRobot` flies differently | Override `fly()` | Many jet robots duplicate the override |
| 5 | Remove duplication again | `FlyWithWings` / `FlyWithJet` layer | Even deeper |
| 6 | Non-walking, non-talking robots | More layers | **Class explosion** |

```mermaid
classDiagram
    Robot <|-- FlyableRobot
    Robot <|-- NonFlyableRobot
    FlyableRobot <|-- FlyWithWings
    FlyableRobot <|-- FlyWithJet
    FlyWithWings <|-- SparrowRobot
    FlyWithWings <|-- CrowRobot
    FlyWithJet <|-- JetRobot
    NonFlyableRobot <|-- CompanionRobot
    NonFlyableRobot <|-- WorkerRobot
```

### Problems seen

- Poor **code reuse** across sibling branches
- Many changes needed to add a feature
- Breaks the **Open/Closed Principle**
- Hierarchy grows with every combination of behaviours

> 💡 "The solution to inheritance is not more inheritance."

> ➕ **Added:** The lecture calls inheritance bad to make the point. More precisely, it is a poor tool for **behaviours that vary independently**. It is still fine for stable "is-a" relationships.

---

## 4. Strategy pattern

**Definition:** Define a family of algorithms, put each in its own class, and make them interchangeable, so the behaviour can be changed at runtime.

> ➕ **Added:** The GoF intent also stresses that the algorithm can vary **independently of the clients** that use it. It is a **behavioural** pattern.

| Phrase | In the robot example |
|---|---|
| Family of algorithms | Walk, talk and fly behaviours |
| Separate classes | `NormalWalk`, `NoWalk`, ... |
| Interchangeable at runtime | Pass in or swap any implementation |

**One-line summary: Favour composition over inheritance.**

| Term | Meaning | Here |
|---|---|---|
| Context (lecture says **Client**) | Class that uses a strategy | `Robot` |
| Strategy | Interface for the behaviour | `Walkable`, `Talkable`, `Flyable` |
| Concrete strategy | One implementation | `NormalFly`, `NoFly` |

---

## 5. Applying it to the robots

1. Find what varies: `walk`, `talk`, `fly`.
2. Move each into an interface (in C++, an abstract class with pure virtual methods).
3. Write concrete classes. "Doing nothing" (`NoFly`) is also a behaviour.
4. `Robot` **has-a** reference to each interface, injected through the constructor.
5. `Robot` **delegates** calls to them. Polymorphism picks the implementation at runtime.

```mermaid
classDiagram
    class Robot {
        <<abstract>>
        +walk()
        +talk()
        +fly()
        +projection()*
    }
    class Walkable {
        <<interface>>
        +walk()*
    }
    class Talkable {
        <<interface>>
        +talk()*
    }
    class Flyable {
        <<interface>>
        +fly()*
    }
    Robot o-- Walkable
    Robot o-- Talkable
    Robot o-- Flyable
    Walkable <|.. NormalWalk
    Walkable <|.. NoWalk
    Talkable <|.. NormalTalk
    Talkable <|.. NoTalk
    Flyable <|.. NormalFly
    Flyable <|.. NoFly
    Robot <|-- CompanionRobot
    Robot <|-- WorkerRobot
```

### Call flow

```mermaid
sequenceDiagram
    participant M as main
    participant R as Robot
    participant F as Flyable (NoFly)
    M->>R: fly()
    R->>F: fly()
    F-->>M: prints "Cannot fly"
```

`Robot` is a **"dumb" object**: it does none of this work itself, it only delegates.

### Inheritance vs composition

| Aspect | Inheritance | Composition (Strategy) |
|---|---|---|
| Relationship | is-a | has-a |
| Behaviour chosen | Compile time | Runtime |
| Code reuse | Only down the hierarchy | Any context can reuse a strategy |
| Adding a behaviour | May reshape the hierarchy | Add one class |
| Coupling | Tight (parent to child) | Loose (through an interface) |
| Open/Closed | Easily broken | Supported |

> ➕ **Added, class count:** With 3 behaviours and 2 choices each, subclassing every combination needs up to 2³ = **8** robot classes. Strategy needs 3 × 2 = **6** strategy classes. At 5 choices each it is **125 vs 15**. (Interfaces and the context are not counted.)

---

## 6. C++ code

```cpp
#include <iostream>
using namespace std;

// ---------- Strategy interfaces ----------
class Walkable {
public:
    virtual void walk() = 0;
    virtual ~Walkable() = default;
};
class Talkable {
public:
    virtual void talk() = 0;
    virtual ~Talkable() = default;
};
class Flyable {
public:
    virtual void fly() = 0;
    virtual ~Flyable() = default;
};

// ---------- Concrete strategies ----------
class NormalWalk : public Walkable {
public:
    void walk() override { cout << "Walking normally\n"; }
};
class NoWalk : public Walkable {
public:
    void walk() override { cout << "Cannot walk\n"; }
};
class NormalTalk : public Talkable {
public:
    void talk() override { cout << "Talking normally\n"; }
};
class NoTalk : public Talkable {
public:
    void talk() override { cout << "Cannot talk\n"; }
};
class NormalFly : public Flyable {
public:
    void fly() override { cout << "Flying normally\n"; }
};
class NoFly : public Flyable {
public:
    void fly() override { cout << "Cannot fly\n"; }
};

// ---------- Context ----------
class Robot {
    Walkable* walkBehavior;   // not owned by Robot
    Talkable* talkBehavior;
    Flyable*  flyBehavior;

public:
    Robot(Walkable* w, Talkable* t, Flyable* f)
        : walkBehavior(w), talkBehavior(t), flyBehavior(f) {}
    virtual ~Robot() = default;

    void walk() { walkBehavior->walk(); }   // delegate
    void talk() { talkBehavior->talk(); }
    void fly()  { flyBehavior->fly(); }

    // Added: swap behaviour on an existing object
    void setFlyBehavior(Flyable* f) { flyBehavior = f; }

    virtual void projection() = 0;
};

class CompanionRobot : public Robot {
public:
    using Robot::Robot;
    void projection() override { cout << "Companion robot\n"; }
};
class WorkerRobot : public Robot {
public:
    using Robot::Robot;
    void projection() override { cout << "Worker robot\n"; }
};

int main() {
    NormalWalk normalWalk;  NoWalk noWalk;
    NormalTalk normalTalk;  NoTalk noTalk;
    NormalFly  normalFly;   NoFly  noFly;

    CompanionRobot r1(&normalWalk, &normalTalk, &noFly);
    r1.projection(); r1.walk(); r1.talk(); r1.fly();

    WorkerRobot r2(&noWalk, &noTalk, &normalFly);
    r2.projection(); r2.walk(); r2.talk(); r2.fly();

    r1.setFlyBehavior(&normalFly);   // runtime swap
    r1.fly();
}
```

**Output**

```text
Companion robot
Walking normally
Talking normally
Cannot fly
Worker robot
Cannot walk
Cannot talk
Flying normally
Flying normally
```

> ➕ **Added:** Constructor injection picks a strategy when the object is created. To change it **during the object's life**, you need a setter like `setFlyBehavior`.

### Adding a new behaviour (OCP)

Add this class. `Robot` does not change.

```cpp
class FlyWithJet : public Flyable {
public:
    void fly() override { cout << "Flying with jet\n"; }
};
```

---

## 7. Removing inheritance completely

`CompanionRobot` and `WorkerRobot` exist only because `projection()` differs. Make that a strategy too. This fragment **replaces** the `Robot` hierarchy above.

```cpp
class Projectable {
public:
    virtual void projection() = 0;
    virtual ~Projectable() = default;
};
class CompanionProjection : public Projectable {
public:
    void projection() override { cout << "Companion robot\n"; }
};

class Robot {                 // now concrete, no subclasses
    Walkable* w;
    Talkable* t;
    Flyable* f;
    Projectable* p;
public:
    Robot(Walkable* w, Talkable* t, Flyable* f, Projectable* p)
        : w(w), t(t), f(f), p(p) {}
    void walk()       { w->walk(); }
    void talk()       { t->talk(); }
    void fly()        { f->fly(); }
    void projection() { p->projection(); }
};
```

Interface implementation (`Walkable` → `NormalWalk`) still uses inheritance syntax. What we removed is the **context hierarchy** built to share or vary behaviour.

---

## 8. Standard UML

```mermaid
classDiagram
    class Context {
        -Strategy s
        +execute()
    }
    class Strategy {
        <<interface>>
        +run()*
    }
    Context o-- Strategy : has-a
    Strategy <|.. ConcreteStrategy1
    Strategy <|.. ConcreteStrategy2
    Strategy <|.. ConcreteStrategy3
```

`execute()` simply calls `s.run()`.

---

## 9. Real-world examples

| System | Context method | Concrete strategies |
|---|---|---|
| Payment | `payNow()` | UPI, Credit/Debit card, Net banking |
| Sorting | `sort()` | Quick sort (normal, randomized), Merge sort (normal, in-place), Insertion sort |
| ➕ Navigation | `buildRoute()` | Car, Walking, Public transport |
| ➕ Compression | `compress()` | ZIP, GZIP |
| ➕ Pricing | `calculatePrice()` | Regular, Festive discount, Surge |

> 🎯 **Interview tip (from the lecture):** Strategy is one of the most useful patterns and fits into almost any application you are asked to design.

---

## 10. When to use it, and when not to

| ✅ Use when | ❌ Avoid when |
|---|---|
| Several ways to do one task | Only one algorithm, unlikely to change |
| Behaviour must be picked or swapped at runtime | A small, stable `if` is clearer |
| Large `if-else` / `switch` on type | Extra classes add more cost than value |
| Subclasses differ only in behaviour | Variants share almost everything and never combine |

| ➕ Pros | ➕ Cons |
|---|---|
| Open/Closed friendly | More classes |
| Strategies are reusable | Caller must know which strategy to choose |
| Easy to unit test and mock | Extra indirection |

---

## 11. Interview Q&A

**Q1. What is a design pattern?**
A reusable, proven solution to a recurring design problem. It is a template, not ready-made code.

**Q2. What is the Strategy pattern?**
A behavioural pattern that puts a family of algorithms in separate classes behind a common interface, so they are interchangeable at runtime.

**Q3. What problem does it solve?**
Duplicate code, rigid hierarchies and class explosion when behaviours vary independently.

**Q4. Why "composition over inheritance"?**
Composition is loosely coupled, lets behaviour change at runtime and allows mixing behaviours without a class per combination.

**Q5. Name the components.**
Context, Strategy interface, Concrete strategies.

**Q6. Which SOLID principles does it support?**
- **OCP:** add strategies without editing the context.
- **SRP:** each algorithm has its own class.
- **DIP:** the context depends on an abstraction.

**Q7. How does polymorphism help?**
The context calls an interface method; the actual object decides which implementation runs.

**Q8. Who chooses the strategy?**
Usually the calling code, which injects it into the context. A factory can also choose.

**Q9. Strategy vs State?**
Similar structure. In Strategy, the caller usually picks the algorithm and strategies don't know each other. In State, behaviour follows internal state, and transitions often happen from inside.

**Q10. Strategy vs Template Method?**
Template Method uses inheritance and overrides **steps** of a fixed algorithm. Strategy uses composition and swaps the **whole algorithm**.

**Q11. Strategy vs Factory?**
Factory is about **creating** objects. Strategy is about **how behaviour is performed**. They are often combined.

**Q12. How does it remove `if-else`?**
Each branch becomes a class. Selection may still need a condition or map in one place, but the context has none.

**Q13. Is a `NoFly` class acceptable? Doesn't it do nothing?**
Yes. It makes "no behaviour" explicit and avoids null checks (the **Null Object** idea).

**Q14. Can strategies be written without classes?**
Yes. In C++, use `std::function` with lambdas for small stateless behaviours.

**Q15. Why do the interfaces have virtual destructors in C++?**
Deleting a derived object through a base pointer without one is undefined behaviour.

---

## 12. Revision checklist

- [ ] Define design pattern and why we use it
- [ ] Explain "separate what changes from what stays the same"
- [ ] Walk through the robot problem and class explosion
- [ ] Name the principles broken (DRY, OCP)
- [ ] State the Strategy definition
- [ ] Explain Context, Strategy, Concrete strategy
- [ ] Draw the UML from memory
- [ ] Code the robot example with delegation
- [ ] Explain constructor injection vs setter
- [ ] Give two real-world examples
- [ ] Compare with State, Template Method and Factory
- [ ] State the trade-offs

---

## ⚡ 30-second recap

> Find the behaviour that **varies** → put it behind an **interface** → write one class per variant → the context **holds** a reference and **delegates** → **composition over inheritance**.

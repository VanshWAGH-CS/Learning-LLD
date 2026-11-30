# 🏭 Factory Design Pattern

> **Series:** LLD Playlist (Coder Army) · **Topic:** Creational Design Pattern
> **Covers:** Simple Factory → Factory Method → Abstract Factory
> Code is C++, reconstructed from the lecture narration (using `unique_ptr` in place of raw `new`). Points marked **➕** are additions beyond the lecture.

---

## 📑 Table of Contents

1. [Why do we need a Factory?](#1-why-do-we-need-a-factory)
2. [Types of Factory](#2-types-of-factory)
3. [Simple Factory](#3-simple-factory)
4. [Factory Method](#4-factory-method)
5. [Abstract Factory](#5-abstract-factory)
6. [Comparison Tables](#6-comparison-tables)
7. [Real-World Example: Notification System](#7-real-world-example-notification-system)
8. [Factory vs Strategy](#8-factory-vs-strategy)
9. [Interview Q&A](#9-interview-qa)
10. [Revision Checklist](#10-revision-checklist)

---

## 1. Why do we need a Factory?

A real-world factory produces products. In LLD, a **factory is a class that creates objects and returns them**.

### The gap left by Strategy Pattern

- In Strategy, `Robot` receives `Talkable`, `Walkable`, `Flyable` objects through its constructor (**Dependency Injection**).
- `Robot` assumes these objects **already exist** and only calls their methods.
- But somewhere in the code, someone has to write `new`. **Where should that logic live?**

### Core idea

> **Separate object creation logic from business logic.**

| Business Logic | Object Creation Logic |
|---|---|
| What the application is centred on | Deciding which object to create, and when |
| e.g. who gets a notification, which one, how | e.g. `new SmsNotification()` vs `new EmailNotification()` |

Mixing both makes code harder to read and understand. With a factory, the **client is decoupled** from how objects are created.

```mermaid
sequenceDiagram
    participant C as Client
    participant F as Factory
    participant P as Product
    C->>F: Give me an object (type)
    F->>P: new ConcreteProduct()
    F-->>C: return object
    C->>P: use it (prepare)
```

---

## 2. Types of Factory

| Type | Proper design pattern? | One-line idea |
|---|---|---|
| **Simple Factory** | ❌ (a design principle / idiom) | One factory class decides which product to create |
| **Factory Method** | ✅ | Factory is abstract; subclasses decide what to create |
| **Abstract Factory** | ✅ | Factory creates a **family** of related products |

```mermaid
flowchart LR
    A[Simple Factory] -->|abstract the factory too| B[Factory Method]
    B -->|create multiple related products| C[Abstract Factory]
```

---

## 3. Simple Factory

### 📖 Definition

> A factory class that decides which concrete class to instantiate.

### Example: Burger Shop

The customer chooses `basic`, `standard` or `premium`; the factory returns the matching burger.

```mermaid
classDiagram
    class Burger {
        <<abstract>>
        +prepare()*
    }
    class BasicBurger
    class StandardBurger
    class PremiumBurger
    class BurgerFactory {
        +createBurger(type) Burger
    }
    Burger <|-- BasicBurger
    Burger <|-- StandardBurger
    Burger <|-- PremiumBurger
    BurgerFactory ..> Burger : creates
```

> **➕ Note:** The lecture calls this relationship "has-a". Since the factory only creates and returns the burger without storing it, UML would normally show it as a **dependency** (dashed arrow).

### Code

```cpp
#include <iostream>
#include <memory>
#include <string>
using namespace std;

class Burger {
public:
    virtual void prepare() = 0;
    virtual ~Burger() = default;
};

class BasicBurger : public Burger {
public:
    void prepare() override { cout << "Preparing Basic Burger with bun, patty and ketchup\n"; }
};

class StandardBurger : public Burger {
public:
    void prepare() override { cout << "Preparing Standard Burger with bun, patty, cheese and lettuce\n"; }
};

class PremiumBurger : public Burger {
public:
    void prepare() override { cout << "Preparing Premium Burger with gourmet bun and extra toppings\n"; }
};

class BurgerFactory {
public:
    unique_ptr<Burger> createBurger(const string& type) {
        if (type == "basic")    return make_unique<BasicBurger>();
        if (type == "standard") return make_unique<StandardBurger>();
        if (type == "premium")  return make_unique<PremiumBurger>();
        cout << "Invalid burger type\n";
        return nullptr;
    }
};

int main() {
    BurgerFactory factory;
    auto burger = factory.createBurger("standard");
    if (burger) burger->prepare();
}
```

### Standard UML

```mermaid
classDiagram
    class Product {
        <<abstract>>
    }
    class ConcreteProduct
    class Factory {
        +createProduct(type) Product
    }
    Product <|-- ConcreteProduct
    Factory ..> Product : creates
```

---

## 4. Factory Method

### 📖 Definition

> Define an interface for creating objects, but let **subclasses decide** which class to instantiate.

### Example: Two franchises

| Factory | Makes |
|---|---|
| `SinghBurger` | Basic, Standard, Premium (normal) |
| `KingBurger` | Basic, Standard, Premium (**wheat**) |

The product side already had an abstraction layer. Now the **factory side gets one too**.

```mermaid
classDiagram
    class Burger {
        <<abstract>>
        +prepare()*
    }
    class BurgerFactory {
        <<abstract>>
        +createBurger(type)* Burger
    }
    class SinghBurger {
        +createBurger(type) Burger
    }
    class KingBurger {
        +createBurger(type) Burger
    }
    BurgerFactory <|-- SinghBurger
    BurgerFactory <|-- KingBurger
    Burger <|-- BasicBurger
    Burger <|-- StandardBurger
    Burger <|-- PremiumBurger
    Burger <|-- BasicWheatBurger
    Burger <|-- StandardWheatBurger
    Burger <|-- PremiumWheatBurger
    SinghBurger ..> BasicBurger : creates
    SinghBurger ..> StandardBurger : creates
    SinghBurger ..> PremiumBurger : creates
    KingBurger ..> BasicWheatBurger : creates
    KingBurger ..> StandardWheatBurger : creates
    KingBurger ..> PremiumWheatBurger : creates
```

### Code

> Reuses `Burger`, `BasicBurger`, `StandardBurger`, `PremiumBurger` from Section 3. Replace the old `BurgerFactory` and `main()`.

```cpp
class BasicWheatBurger : public Burger {
public:
    void prepare() override { cout << "Preparing Basic Wheat Burger with bun, patty and ketchup\n"; }
};

class StandardWheatBurger : public Burger {
public:
    void prepare() override { cout << "Preparing Standard Wheat Burger with bun, patty, cheese and lettuce\n"; }
};

class PremiumWheatBurger : public Burger {
public:
    void prepare() override { cout << "Preparing Premium Wheat Burger with gourmet bun and extra toppings\n"; }
};

class BurgerFactory {
public:
    virtual unique_ptr<Burger> createBurger(const string& type) = 0;
    virtual ~BurgerFactory() = default;
};

class SinghBurger : public BurgerFactory {
public:
    unique_ptr<Burger> createBurger(const string& type) override {
        if (type == "basic")    return make_unique<BasicBurger>();
        if (type == "standard") return make_unique<StandardBurger>();
        if (type == "premium")  return make_unique<PremiumBurger>();
        return nullptr;
    }
};

class KingBurger : public BurgerFactory {
public:
    unique_ptr<Burger> createBurger(const string& type) override {
        if (type == "basic")    return make_unique<BasicWheatBurger>();
        if (type == "standard") return make_unique<StandardWheatBurger>();
        if (type == "premium")  return make_unique<PremiumWheatBurger>();
        return nullptr;
    }
};

int main() {
    unique_ptr<BurgerFactory> factory = make_unique<KingBurger>();
    auto burger = factory->createBurger("basic");
    if (burger) burger->prepare();   // Basic Wheat Burger
}
```

Swap `KingBurger` for `SinghBurger` and you get the normal Basic Burger. The factory is chosen through **runtime polymorphism**.

### Standard UML

```mermaid
classDiagram
    class Product {
        <<abstract>>
    }
    class Factory {
        <<abstract>>
        +createProduct(type)* Product
    }
    Product <|-- ConcreteProductA
    Product <|-- ConcreteProductB
    Factory <|-- ConcreteFactoryA
    Factory <|-- ConcreteFactoryB
    ConcreteFactoryA ..> ConcreteProductA : creates
    ConcreteFactoryB ..> ConcreteProductB : creates
```

*Here `ConcreteProductA` and `ConcreteProductB` each stand for a group of products (normal / wheat).*

---

## 5. Abstract Factory

> **➕ Naming:** The lecture says "Abstract Factory Method". The standard (GoF) name is **Abstract Factory**.

### 📖 Definition

> Provide an interface for creating **families of related objects** without specifying their concrete classes.

### Example: Burger + Garlic Bread

Each franchise now makes more than one product, so the factory is renamed `MealFactory`.

| Factory | `createBurger()` | `createGarlicBread()` |
|---|---|---|
| `SinghBurger` | Normal burgers | Basic / Cheese garlic bread |
| `KingBurger` | Wheat burgers | Basic Wheat / Cheese Wheat garlic bread |

A **family** = products that belong together (here: all normal, or all wheat).

```mermaid
classDiagram
    class MealFactory {
        <<abstract>>
        +createBurger(type)* Burger
        +createGarlicBread(type)* GarlicBread
    }
    class Burger {
        <<abstract>>
        +prepare()*
    }
    class GarlicBread {
        <<abstract>>
        +prepare()*
    }
    MealFactory <|-- SinghBurger
    MealFactory <|-- KingBurger
    Burger <|-- NormalBurgers
    Burger <|-- WheatBurgers
    GarlicBread <|-- NormalGarlicBreads
    GarlicBread <|-- WheatGarlicBreads
    SinghBurger ..> NormalBurgers : creates
    SinghBurger ..> NormalGarlicBreads : creates
    KingBurger ..> WheatBurgers : creates
    KingBurger ..> WheatGarlicBreads : creates
```

*Plural class names group the concrete variants to keep the diagram readable.*

### Code

> Reuses all six burger classes from Sections 3 and 4. Replace the old factories and `main()`.

```cpp
class GarlicBread {
public:
    virtual void prepare() = 0;
    virtual ~GarlicBread() = default;
};

class BasicGarlicBread : public GarlicBread {
public:
    void prepare() override { cout << "Preparing Basic Garlic Bread with butter and garlic\n"; }
};

class CheeseGarlicBread : public GarlicBread {
public:
    void prepare() override { cout << "Preparing Cheese Garlic Bread with extra cheese\n"; }
};

class BasicWheatGarlicBread : public GarlicBread {
public:
    void prepare() override { cout << "Preparing Basic Wheat Garlic Bread with butter and garlic\n"; }
};

class CheeseWheatGarlicBread : public GarlicBread {
public:
    void prepare() override { cout << "Preparing Cheese Wheat Garlic Bread with extra cheese\n"; }
};

class MealFactory {
public:
    virtual unique_ptr<Burger> createBurger(const string& type) = 0;
    virtual unique_ptr<GarlicBread> createGarlicBread(const string& type) = 0;
    virtual ~MealFactory() = default;
};

class SinghBurger : public MealFactory {
public:
    unique_ptr<Burger> createBurger(const string& type) override {
        if (type == "basic")    return make_unique<BasicBurger>();
        if (type == "standard") return make_unique<StandardBurger>();
        if (type == "premium")  return make_unique<PremiumBurger>();
        return nullptr;
    }
    unique_ptr<GarlicBread> createGarlicBread(const string& type) override {
        if (type == "basic")  return make_unique<BasicGarlicBread>();
        if (type == "cheese") return make_unique<CheeseGarlicBread>();
        return nullptr;
    }
};

class KingBurger : public MealFactory {
public:
    unique_ptr<Burger> createBurger(const string& type) override {
        if (type == "basic")    return make_unique<BasicWheatBurger>();
        if (type == "standard") return make_unique<StandardWheatBurger>();
        if (type == "premium")  return make_unique<PremiumWheatBurger>();
        return nullptr;
    }
    unique_ptr<GarlicBread> createGarlicBread(const string& type) override {
        if (type == "basic")  return make_unique<BasicWheatGarlicBread>();
        if (type == "cheese") return make_unique<CheeseWheatGarlicBread>();
        return nullptr;
    }
};

int main() {
    unique_ptr<MealFactory> factory = make_unique<KingBurger>();
    auto burger = factory->createBurger("basic");
    auto bread  = factory->createGarlicBread("cheese");
    if (burger) burger->prepare();
    if (bread)  bread->prepare();
}
```

### Standard UML

```mermaid
classDiagram
    class AbstractFactory {
        <<abstract>>
        +createProductA()* ProductA
        +createProductB()* ProductB
    }
    class ProductA {
        <<abstract>>
    }
    class ProductB {
        <<abstract>>
    }
    AbstractFactory <|-- ConcreteFactory1
    AbstractFactory <|-- ConcreteFactory2
    ProductA <|-- ProductA1
    ProductA <|-- ProductA2
    ProductB <|-- ProductB1
    ProductB <|-- ProductB2
    ConcreteFactory1 ..> ProductA1 : creates
    ConcreteFactory1 ..> ProductB1 : creates
    ConcreteFactory2 ..> ProductA2 : creates
    ConcreteFactory2 ..> ProductB2 : creates
```

---

## 6. Comparison Tables

### Simple Factory vs Factory Method vs Abstract Factory

| Aspect | Simple Factory | Factory Method | Abstract Factory |
|---|---|---|---|
| Factory class | One concrete class | Abstract + subclasses | Abstract + subclasses |
| Products created | One product type | One product type | Multiple related product types |
| Creation methods | One | One | One per product type |
| Who decides the class | The single factory | The factory subclass | The factory subclass |
| Burger example | `BurgerFactory` | `SinghBurger` / `KingBurger` | `MealFactory` with burger + garlic bread |

### ➕ Extensibility (Open/Closed Principle)

| Change | Simple Factory | Factory Method | Abstract Factory |
|---|---|---|---|
| New variant (e.g. new burger) | Edit factory `if` chain | Edit relevant factories | Edit relevant factories |
| New franchise / family | Edit or add logic in factory | ✅ Add a new subclass | ✅ Add a new subclass |
| New product type (e.g. drink) | New method or factory | New factory hierarchy | ❌ Change interface and **all** factories |

### ➕ Pros and Cons

| Pros | Cons |
|---|---|
| Client is decoupled from concrete classes | More classes |
| Creation logic is in one place | Extra indirection |
| Easier to read and maintain | Overkill for simple, fixed object creation |
| Abstract Factory keeps families consistent | Adding product types is costly |

---

## 7. Real-World Example: Notification System

A factory takes a type (`sms`, `email`, `push`) and returns the matching notification object.

```mermaid
classDiagram
    class Notification {
        <<abstract>>
        +send()*
    }
    class NotificationFactory {
        +createNotification(type) Notification
    }
    Notification <|-- SmsNotification
    Notification <|-- EmailNotification
    Notification <|-- PushNotification
    NotificationFactory ..> Notification : creates
```

The same problem can also be modelled with **Strategy**: inject an `SmsStrategy` or `EmailStrategy` into the notification system and call `send()`.

---

## 8. Factory vs Strategy

| Question | Factory | Strategy |
|---|---|---|
| Intent | Separate object creation from business logic | Vary algorithms at runtime |
| Category ➕ | Creational | Behavioural |
| Object creation | The factory handles it | Assumed to happen elsewhere |
| Client does | Asks for an object | Receives an object and calls it |

```mermaid
flowchart TD
    Q{What is the problem?}
    Q -->|Vary behaviour at runtime| S[Strategy]
    Q -->|Separate creation logic| F{How many product types?}
    F -->|One, one creator| SF[Simple Factory]
    F -->|One, creators vary| FM[Factory Method]
    F -->|Related family| AF[Abstract Factory]
```

> 💡 Several patterns can solve the same problem. Choose by **intent**, and explain the trade-off in interviews. The two also work together: a factory can create the strategy that gets injected.

---

## 9. Interview Q&A

**Q1. What is the Factory pattern and why use it?**
It moves object creation into a dedicated class, separating it from business logic. The client asks for an object without knowing how it is built.

**Q2. Is Simple Factory a design pattern?**
Not formally. It is a design principle or idiom: one class decides which concrete class to instantiate.

**Q3. Define Factory Method.**
An interface for creating objects, where subclasses decide which class to instantiate.

**Q4. Define Abstract Factory.**
An interface for creating families of related objects without specifying their concrete classes.

**Q5. Factory Method vs Abstract Factory?**
Factory Method creates one product through one method. Abstract Factory groups several creation methods to produce a matching family.

**Q6. How does Dependency Injection relate to Factory?**
DI passes dependencies in from outside and does not say who creates them. A factory is one place that can do that creation.

**Q7. Factory or Strategy for notifications?**
Factory if the concern is *which object to create*. Strategy if the concern is *swapping send behaviour at runtime*. Both can be combined.

**Q8. ➕ Does Simple Factory follow OCP?**
No. A new type means editing the factory's `if-else` chain.

**Q9. ➕ Does Factory Method remove all `if-else`?**
No. This lecture's version still switches on `type` inside each factory. It lets you add a new factory without editing existing ones, but a new type still needs edits. A registry (`map<string, creator>`) can reduce this.

**Q10. ➕ Why does the base class need a virtual destructor?**
Objects are deleted through a base pointer. Without a virtual destructor, this is undefined behaviour in C++.

**Q11. ➕ Why return `unique_ptr`?**
It makes ownership clear and frees memory automatically.

**Q12. ➕ When should you *not* use a factory?**
When there is only one concrete class, or construction is trivial and unlikely to change.

---

## 10. Revision Checklist

- [ ] I can explain why creation logic is separated from business logic
- [ ] I can connect Factory to Strategy and Dependency Injection
- [ ] I can state all three definitions
- [ ] I know why Simple Factory is not a formal pattern
- [ ] I can draw the standard UML for all three
- [ ] I can code the Burger example in all three versions
- [ ] I can explain what a "family of related objects" means
- [ ] I can compare the three on extensibility
- [ ] I can justify Factory vs Strategy for a notification system

---

## ⚡ 30-Second Summary

| Pattern | Remember it as |
|---|---|
| Simple Factory | **One factory**, picks the product |
| Factory Method | **Many factories**, one product type |
| Abstract Factory | **Many factories**, product families |

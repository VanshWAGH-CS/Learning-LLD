# 🎨 Decorator Design Pattern: LLD Revision & Interview Notes

> **Source:** Coder Army LLD series, Decorator Pattern lecture
> **Category:** Structural design pattern
> **Note:** The C++ code is rebuilt from the spoken explanation, so names may differ slightly from the video. Sections marked ➕ go beyond the lecture.

## 📑 Contents
1. [Core idea](#1-core-idea)
2. [Why not inheritance?](#2-why-not-inheritance)
3. [How decoration works](#3-how-decoration-works)
4. [IS-A and HAS-A](#4-is-a-and-has-a)
5. [Standard UML and definition](#5-standard-uml-and-definition)
6. [Example 1: Mario power-ups](#6-example-1-mario-power-ups)
7. [Call flow](#7-call-flow)
8. [Example 2: Text editor](#8-example-2-text-editor)
9. [Example 3: Form validation](#9-example-3-form-validation)
10. [Pros, cons and comparisons](#10-pros-cons-and-comparisons)
11. [Interview Q&A](#11-interview-qa)
12. [Revision checklist](#12-revision-checklist)

---

## 1. Core idea

We have an object and want to give it **additional responsibilities at runtime**, not fix them at compile time.

**Solution:** wrap (decorate) the object inside another object of the **same type**. The wrapper calls the wrapped object, then adds its own behaviour.

```mermaid
sequenceDiagram
    participant C as Client
    participant D2 as Decorator 2
    participant D1 as Decorator 1
    participant O as Object
    C->>D2: doSomething()
    D2->>D1: doSomething()
    D1->>O: doSomething()
    O-->>D1: "I did something"
    D1-->>D2: "I did something amazing"
    D2-->>C: "I did something amazing today"
```

---

## 2. Why not inheritance?

Overriding a method lets us pick behaviour through a base reference:

```cpp
Base* b = new Child();   // or new Base()
b->run();                // resolved at runtime
```

This chooses **one predefined class**. It does not let us combine features freely.

### Class explosion with Mario

```mermaid
classDiagram
    Mario <|-- MarioWithHeight
    Mario <|-- MarioWithGun
    Mario <|-- MarioWithStar
    Mario <|-- MarioWithHeightGun
    Mario <|-- MarioWithFly
    Mario <|-- MarioWithFlyHeight
    Mario <|-- MarioWithFlyHeightGun
```

➕ With `n` independent power-ups (order ignored, no repeats):

| Power-ups | Subclasses for all combinations (2ⁿ − 1) | Decorator classes (n) |
|---|---|---|
| 3 | 7 | 3 |
| 4 | 15 | 4 |
| 10 | 1023 | 10 |

(The decorator column excludes the one abstract decorator.)

**Problems with inheritance here:** class explosion, deep hierarchies, changes to the hierarchy for new features, hard maintenance.

> 💡 **Favour composition over inheritance.** ➕ Inheritance is not always bad; it is a poor tool for mixing optional features.

---

## 3. How decoration works

```mermaid
flowchart TB
    subgraph S["StarPowerDecorator"]
        subgraph G["GunPowerDecorator"]
            subgraph H["HeightUpDecorator"]
                M["Mario (base object)"]
            end
        end
    end
```

- Decorators can be stacked in any number and any order.
- A new feature needs only **one new class**.
- The client treats a decorated object like a plain one.

---

## 4. IS-A and HAS-A

The decorator has **both** relationships with the component.

| Relationship | Meaning | Why it is needed |
|---|---|---|
| **IS-A** (inheritance) | Decorator is a `Character` | It can be used wherever a `Character` is expected, including inside another decorator |
| **HAS-A** (composition) | Decorator holds a `Character*` | It delegates to the wrapped object and extends the result |

> 🎯 **Interview line:** Inheritance is used to *match the type*; composition is used to *extend the behaviour*.

---

## 5. Standard UML and definition

> **Definition:** "Decorator Pattern attaches additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality."

```mermaid
classDiagram
    class IComponent {
        <<abstract>>
        +methodA()
        +methodB()
    }
    class ConcreteComponent {
        +methodA()
        +methodB()
    }
    class Decorator {
        <<abstract>>
        #IComponent component
    }
    class ConcreteDecoratorA {
        +methodA()
        +methodB()
    }
    class ConcreteDecoratorB {
        +methodA()
        +methodB()
    }
    IComponent <|-- ConcreteComponent
    IComponent <|-- Decorator
    Decorator o-- IComponent : has-a
    Decorator <|-- ConcreteDecoratorA
    Decorator <|-- ConcreteDecoratorB
```

| Participant | Role | Mario example |
|---|---|---|
| Component | Common interface | `ICharacter` |
| Concrete component | Base object | `Mario` (the lecture notes others, such as Sonic, could be added) |
| Decorator | Abstract wrapper | `CharacterDecorator` |
| Concrete decorator | Adds one feature | `HeightUp`, `GunPower`, `StarPower` |

---

## 6. Example 1: Mario power-ups

```cpp
#include <iostream>
#include <memory>
#include <string>
using namespace std;

// Component
class ICharacter {
public:
    virtual string getAbilities() const = 0;
    virtual ~ICharacter() = default;
};

// Concrete component
class Mario : public ICharacter {
public:
    string getAbilities() const override { return "Mario"; }
};

// Abstract decorator: IS-A and HAS-A ICharacter
class CharacterDecorator : public ICharacter {
protected:
    shared_ptr<ICharacter> character;
public:
    explicit CharacterDecorator(shared_ptr<ICharacter> c) : character(c) {}
};

class HeightUpDecorator : public CharacterDecorator {
public:
    using CharacterDecorator::CharacterDecorator;
    string getAbilities() const override {
        return character->getAbilities() + " with HeightUp";
    }
};

class GunPowerDecorator : public CharacterDecorator {
public:
    using CharacterDecorator::CharacterDecorator;
    string getAbilities() const override {
        return character->getAbilities() + " with Gun";
    }
};

class StarPowerDecorator : public CharacterDecorator {
public:
    using CharacterDecorator::CharacterDecorator;
    string getAbilities() const override {
        return character->getAbilities() + " with Star Power (limited time)";
    }
};

int main() {
    shared_ptr<ICharacter> mario = make_shared<Mario>();
    cout << mario->getAbilities() << endl;

    mario = make_shared<HeightUpDecorator>(mario);
    cout << mario->getAbilities() << endl;

    mario = make_shared<GunPowerDecorator>(mario);
    cout << mario->getAbilities() << endl;

    mario = make_shared<StarPowerDecorator>(mario);
    cout << mario->getAbilities() << endl;
}
```

**Output**
```
Mario
Mario with HeightUp
Mario with HeightUp with Gun
Mario with HeightUp with Gun with Star Power (limited time)
```

➕ `shared_ptr` frees the whole chain automatically. The star power label does not expire by itself; removing a decorator from the middle of a chain needs extra design.

---

## 7. Call flow

It behaves like **recursion across objects**: calls go down to the base case (`Mario`), and results are built on the way back.

```mermaid
flowchart LR
    C[Client] --> S[Star] --> G[Gun] --> H[HeightUp] --> M[Mario: base case]
    M -. "Mario" .-> H
    H -. "+ HeightUp" .-> G
    G -. "+ Gun" .-> S
    S -. "+ Star" .-> C
```

---

## 8. Example 2: Text editor

The lecture suggests this use case: plain text is the component; bold, italic and underline are decorators. ➕ Code:

```cpp
#include <iostream>
#include <memory>
#include <string>
using namespace std;

struct IText {
    virtual string render() const = 0;
    virtual ~IText() = default;
};

struct PlainText : IText {
    string value;
    explicit PlainText(string v) : value(v) {}
    string render() const override { return value; }
};

struct TagDecorator : IText {
    shared_ptr<IText> inner;
    string tag;
    TagDecorator(shared_ptr<IText> i, string t) : inner(i), tag(t) {}
    string render() const override {
        return "<" + tag + ">" + inner->render() + "</" + tag + ">";
    }
};

struct Bold : TagDecorator {
    explicit Bold(shared_ptr<IText> i) : TagDecorator(i, "b") {}
};

struct Italic : TagDecorator {
    explicit Italic(shared_ptr<IText> i) : TagDecorator(i, "i") {}
};

int main() {
    auto text = make_shared<Italic>(make_shared<Bold>(make_shared<PlainText>("Hello")));
    cout << text->render() << endl;   // <i><b>Hello</b></i>
}
```

---

## 9. Example 3: Form validation

The lecture suggests layering checks (email, injection attacks) on a basic form. ➕ Code:

```cpp
#include <iostream>
#include <memory>
#include <string>
using namespace std;

struct IValidator {
    virtual bool validate(const string& s) const = 0;
    virtual ~IValidator() = default;
};

struct RequiredField : IValidator {
    bool validate(const string& s) const override { return !s.empty(); }
};

struct ValidatorDecorator : IValidator {
    shared_ptr<IValidator> inner;
    explicit ValidatorDecorator(shared_ptr<IValidator> i) : inner(i) {}
};

struct EmailCheck : ValidatorDecorator {
    using ValidatorDecorator::ValidatorDecorator;
    bool validate(const string& s) const override {
        return inner->validate(s) && s.find('@') != string::npos;
    }
};

struct LengthCheck : ValidatorDecorator {
    using ValidatorDecorator::ValidatorDecorator;
    bool validate(const string& s) const override {
        return inner->validate(s) && s.size() <= 50;
    }
};

int main() {
    auto v = make_shared<LengthCheck>(make_shared<EmailCheck>(make_shared<RequiredField>()));
    cout << boolalpha << v->validate("a@b.com") << endl;  // true
    cout << v->validate("invalid") << endl;               // false
}
```

> ⚠️ These checks are simplified for learning. Prevent SQL injection with **parameterized queries** and XSS with **output encoding**, not validation alone.

---

## 10. Pros, cons and comparisons

| ✅ Pros | ❌ Cons |
|---|---|
| Adds behaviour at runtime | Many small classes and objects |
| Avoids class explosion | Long chains are harder to debug |
| Follows Open/Closed Principle | Order can change the result |
| One responsibility per decorator | Removing a middle layer is awkward |
| Features combine freely | Object identity differs from the wrapped object |

### Inheritance vs Decorator

| Aspect | Inheritance | Decorator |
|---|---|---|
| Behaviour fixed at | Compile time (class definition) | Runtime (object composition) |
| Combining features | New subclass per combination | Stack wrappers |
| Scope | All instances of the subclass | Only the wrapped object |
| Mechanism | IS-A | IS-A + HAS-A |

### ➕ Similar patterns

| Pattern | Intent | Interface |
|---|---|---|
| Decorator | Add responsibilities | Same |
| Proxy | Control access | Same |
| Adapter | Make incompatible interfaces work | Changes |
| Composite | Treat trees and leaves uniformly | Same, many children |
| Strategy | Swap an algorithm | Changes the object's internals |

---

## 11. Interview Q&A

**Q1. What is the Decorator Pattern?**
A structural pattern that attaches responsibilities to an object dynamically by wrapping it, as an alternative to subclassing.

**Q2. Why both IS-A and HAS-A?**
IS-A lets the decorator substitute for the component. HAS-A lets it delegate to and extend the wrapped object.

**Q3. What problem does it solve?**
Class explosion from creating a subclass for every feature combination.

**Q4. If it still uses inheritance, how is it composition over inheritance?**
Inheritance only provides type compatibility. New behaviour comes from composing objects.

**Q5. Does order matter?**
It can. `Italic(Bold(x))` and `Bold(Italic(x))` produce different nesting. Encrypt-then-compress also differs from compress-then-encrypt.

**Q6. Can the same decorator be applied twice?**
Structurally yes. Whether it makes sense is a business rule.

**Q7. Which SOLID principles does it support?**
OCP (extend without modifying), SRP (one feature per class), LSP (decorators substitute for components, if they keep the contract), DIP (depend on the abstraction).

**Q8. Real-world examples?**
Java I/O (`new BufferedReader(new InputStreamReader(System.in))`), text formatting, validation chains, logging or caching wrappers, pizza or coffee add-ons.

**Q9. Are Python decorators the same thing?**
Related idea of wrapping, but Python's `@decorator` syntax wraps functions or classes at definition time. The GoF pattern wraps objects.

**Q10. When should you avoid it?**
When there are only one or two fixed variations, or when you often need to inspect or remove specific layers.

**Q11. Decorator vs Chain of Responsibility?**
Decorators normally all delegate and add behaviour. In Chain of Responsibility, a handler may handle the request and stop it.

---

## 12. Revision checklist

- [ ] I can state the definition
- [ ] I can explain class explosion with Mario
- [ ] I can draw the UML with IS-A and HAS-A
- [ ] I can name all four participants
- [ ] I can write the Mario code from memory
- [ ] I can trace the recursive call flow
- [ ] I can give two more use cases
- [ ] I can compare Decorator with Proxy, Adapter and Strategy
- [ ] I can list the trade-offs

## ⚡ 30-second summary
**Decorator = wrapper that IS-A component and HAS-A component.** It delegates, then adds behaviour. Stack wrappers at runtime instead of creating a subclass for every combination.

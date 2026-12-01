# Singleton Design Pattern

> **Series:** Coder Army LLD | **Language:** C++ | **Category:** Creational design pattern

## Table of Contents
1. [Definition](#1-definition)
2. [What happens on `new`](#2-what-happens-on-new)
3. [Building a Singleton](#3-building-a-singleton)
4. [Thread safety](#4-thread-safety)
5. [Double-checked locking](#5-double-checked-locking)
6. [Eager initialization](#6-eager-initialization)
7. [Beyond the lecture: production C++](#7-beyond-the-lecture-production-c)
8. [Comparison](#8-comparison)
9. [When to use and avoid](#9-when-to-use-and-avoid)
10. [Interview Q&A](#10-interview-qa)
11. [Revision checklist](#11-revision-checklist)

---

## 1. Definition

A **Singleton** is a class that allows **only one instance**. Every later request returns that same instance.

Three ingredients:

| Ingredient | Purpose |
|---|---|
| Private constructor | Blocks `new Singleton()` from outside |
| Private static pointer `instance` | Holds the single object |
| Public static method `getInstance()` | Only access point; returns the object |

```mermaid
classDiagram
    class Singleton {
        -static Singleton* instance
        -Singleton()
        +static getInstance() Singleton*
    }
    Singleton --> Singleton : holds
```

---

## 2. What happens on `new`

```cpp
A* a = new A();
```

1. Memory for the object is reserved on the **heap** (size depends on the class's members, plus any padding).
2. The **constructor** is called to initialize it.
3. The address is stored in the pointer `a`, which, as a local variable, lives on the **stack**.

| Stack | Heap |
|---|---|
| Local variables, including pointers | Objects created with `new` |
| Freed automatically at end of scope | Freed with `delete` |

> ⚠️ **Correction to the lecture:** the lecture says "non-primitive" for both stack and heap, using `int`, `char` and `bool` as stack examples. Neither is defined by primitive vs non-primitive. Storage depends on *how* something is created. `A obj;` inside a function puts an object on the stack, and an `int` member of a heap object lives on the heap.

> ⚠️ **C++ note:** an implicit default constructor does **not** zero `int` or `char` members under `new A;`. Their values are indeterminate. Java does assign defaults.

**Constructor facts:** same name as the class, no return type, runs when an object is created. The compiler supplies a default one if you declare no constructor.

---

## 3. Building a Singleton

### Step 0: Normal class (many objects)
```cpp
Singleton* s1 = new Singleton();
Singleton* s2 = new Singleton();
cout << (s1 == s2);   // 0
```

### Step 1: Make the constructor private
`new Singleton()` outside the class is now a **compile error**. But nobody can create even one object.

### Step 2: Add a static `getInstance()`
It must be `static`: calling a non-static method needs an object, which we cannot create yet. Static members belong to the **class**, so we call `Singleton::getInstance()`.

### Step 3: Cache the object (lazy initialization)

```cpp
#include <iostream>
using namespace std;

class Singleton {
private:
    static Singleton* instance;
    Singleton() { cout << "Singleton constructor called" << endl; }

public:
    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }
};

// C++ (before C++17 inline variables): define static members outside the class
Singleton* Singleton::instance = nullptr;

int main() {
    Singleton* s1 = Singleton::getInstance();
    Singleton* s2 = Singleton::getInstance();
    cout << (s1 == s2) << endl;   // 1
}
```

Output:
```
Singleton constructor called
1
```

```mermaid
flowchart TD
    A["getInstance()"] --> B{"instance == nullptr?"}
    B -- Yes --> C["instance = new Singleton()"]
    C --> D["return instance"]
    B -- No --> D
```

❌ **Problem:** not thread safe.

---

## 4. Thread safety

Two threads can both see `instance == nullptr` and each create an object.

Fix: lock the **critical section** with a `mutex`.

```cpp
// needs <mutex>; declare `static mutex mtx;` and define `mutex Singleton::mtx;`
static Singleton* getInstance() {
    lock_guard<mutex> lock(mtx);   // unlocks automatically on return
    if (instance == nullptr) {
        instance = new Singleton();
    }
    return instance;
}
```

✅ Correct. ❌ Every call pays for the lock, even after the object exists.

---

## 5. Double-checked locking

**Idea:** lock only while the object might not exist yet.

### Broken: single check outside the lock
```cpp
if (instance == nullptr) {
    lock_guard<mutex> lock(mtx);
    instance = new Singleton();   // T2 runs this again after T1 releases
}
```

### Check, lock, check again
```cpp
static Singleton* getInstance() {
    if (instance == nullptr) {              // 1st check: avoid needless locking
        lock_guard<mutex> lock(mtx);
        if (instance == nullptr) {          // 2nd check: avoid second object
            instance = new Singleton();
        }
    }
    return instance;
}
```

```mermaid
sequenceDiagram
    participant T1
    participant T2
    participant S as Singleton
    T1->>S: 1st check (null)
    T2->>S: 1st check (null)
    T1->>S: acquire lock
    T2--xS: waits for lock
    T1->>S: 2nd check (null), create object
    T1->>S: release lock
    T2->>S: acquire lock
    T2->>S: 2nd check (not null), skip creation
    T2->>S: release lock
```

> ⚠️ **Interview trap (beyond the lecture):** with a raw pointer, the unlocked first check races with the write. This is a **data race**, so undefined behaviour in C++. Use `std::atomic<Singleton*>`, or simpler, a Meyers Singleton. In Java, the field must be `volatile`.

Correct atomic version (needs `<atomic>`):
```cpp
static atomic<Singleton*> instance;   // define: atomic<Singleton*> Singleton::instance{nullptr};

static Singleton* getInstance() {
    Singleton* p = instance.load(memory_order_acquire);
    if (p == nullptr) {
        lock_guard<mutex> lock(mtx);
        p = instance.load(memory_order_relaxed);
        if (p == nullptr) {
            p = new Singleton();
            instance.store(p, memory_order_release);
        }
    }
    return p;
}
```

---

## 6. Eager initialization

Create the object when the static member is initialized. No `if`, no lock.

```cpp
class Singleton {
private:
    static Singleton* instance;
    Singleton() {}
public:
    static Singleton* getInstance() { return instance; }
};

Singleton* Singleton::instance = new Singleton();   // normally before main()
```

| ✅ Pros | ❌ Cons |
|---|---|
| Very simple | Object is created even if never used |
| No locking needed | Wasteful for heavy objects |
| | Static initialization order across `.cpp` files is not guaranteed *(beyond the lecture)* |

Use it only for **lightweight** objects.

---

## 7. Beyond the lecture: production C++

### Meyers Singleton (preferred since C++11)
```cpp
class Singleton {
private:
    Singleton() = default;

public:
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;

    static Singleton& getInstance() {
        static Singleton instance;   // thread-safe, created on first call
        return instance;
    }
};
```

- Lazy and thread safe, with no manual mutex and no `new`.
- **Delete the copy constructor and assignment operator.** Otherwise `Singleton copy = *Singleton::getInstance();` creates a second object, even with a private constructor. Add these two lines to the earlier versions too.
- Thread-safe *creation* does not make the object's other methods thread safe.

---

## 8. Comparison

| Approach | Lazy? | Thread safe? | Lock cost | Verdict |
|---|---|---|---|---|
| Basic lazy | Yes | No | None | Single-threaded only |
| Lock every call | Yes | Yes | Every call | Correct but slower |
| DCL, raw pointer | Yes | **No** (data race) | Mostly first calls | Explains the concept only |
| DCL, atomic | Yes | Yes | Mostly first calls | Correct, verbose |
| Eager | No | Yes for creation | None | Lightweight objects |
| Meyers | Yes | Yes (C++11) | No manual lock | **Preferred** |

---

## 9. When to use and avoid

### Real-world uses

| Use case | Why one instance |
|---|---|
| **Logging system** | Shared logger for all services; coordinated output; fewer objects (the logger still needs internal synchronization) |
| **Database connection manager** | Connections are expensive; share one manager. Real apps usually share a connection **pool** |
| **Configuration manager** | Single source of truth for settings such as API keys |

```mermaid
flowchart LR
    P[Payment Service] --> L((Logger Singleton))
    N[Notification Service] --> L
    A[Auth Service] --> L
    L --> F[(Log file)]
```

### Avoid when
- You need **multiple instances** (e.g. each player in a game).
- Testability matters: global shared state makes **unit testing** and mocking harder.
- Multithreading makes the added synchronization complexity unjustified.
- It gives no real benefit (memory savings or a single source of truth).

---

## 10. Interview Q&A

<details><summary><b>Q1. What is the Singleton pattern?</b></summary>

A creational pattern ensuring a class has one instance and a global access point to it.
</details>

<details><summary><b>Q2. Why is the constructor private?</b></summary>

So outside code cannot create objects. All access goes through `getInstance()`.
</details>

<details><summary><b>Q3. Why is <code>getInstance()</code> static?</b></summary>

It must be callable before any object exists.
</details>

<details><summary><b>Q4. Why is the instance variable static?</b></summary>

It belongs to the class, persists across calls, and is accessible from a static method.
</details>

<details><summary><b>Q5. Lazy vs eager initialization?</b></summary>

Lazy creates on first request. Eager creates during static initialization, even if unused.
</details>

<details><summary><b>Q6. Why is the basic version not thread safe?</b></summary>

Several threads can pass the null check together and each create an object.
</details>

<details><summary><b>Q7. Why two checks in double-checked locking?</b></summary>

The first avoids locking once the object exists. The second stops a waiting thread from creating another object.
</details>

<details><summary><b>Q8. Is raw-pointer DCL safe in C++?</b></summary>

No. It is a data race. Another thread may see the pointer without properly seeing the constructed object. Use `std::atomic` or a function-local static.
</details>

<details><summary><b>Q9. How can a Singleton be broken?</b></summary>

C++: copying, if copy operations are not deleted. Java: reflection, serialization or cloning, if unguarded (an `enum` singleton resists these).
</details>

<details><summary><b>Q10. Disadvantages?</b></summary>

Hidden global state, tight coupling, harder testing, concurrency concerns, and it mixes lifecycle management with the class's main job (an SRP concern).
</details>

<details><summary><b>Q11. Singleton vs static class?</b></summary>

A Singleton is an object: it can implement interfaces and be passed around. A class with only static members cannot be used that way.
</details>

---

## 11. Revision checklist

- [ ] Define Singleton in one line
- [ ] Explain the three ingredients
- [ ] Describe what `new` does
- [ ] Write the lazy version from memory
- [ ] Show the race condition with T1 and T2
- [ ] Write double-checked locking and justify both checks
- [ ] Explain why raw-pointer DCL needs `atomic`
- [ ] Write eager initialization and state its trade-off
- [ ] Write the Meyers Singleton with deleted copy operations
- [ ] Give three use cases and two cases to avoid it

### 30-second summary
> Private constructor + static instance + static `getInstance()`. Basic lazy creation is not thread safe. Fix with a lock, optimise with double-checked locking (atomic in C++), or use eager initialization. In modern C++, prefer a function-local static.

# Command Design Pattern (LLD)

> Source: CampusX LLD series. Topic: Behavioral design pattern. Running example: Smart Home Remote.
> Tags: `LLD` `Design Patterns` `Behavioral` `Command` `Undo/Redo` `SOLID`

---

## Table of Contents

1. [One-Line Summary](#1-one-line-summary)
2. [Core Intuition](#2-core-intuition)
3. [Problem: Smart Home Remote Without the Pattern](#3-problem-smart-home-remote-without-the-pattern)
4. [Solution: Command Pattern](#4-solution-command-pattern)
5. [UML Class Diagram](#5-uml-class-diagram)
6. [Sequence Diagram](#6-sequence-diagram)
7. [Participants (Roles)](#7-participants-roles)
8. [Adding Undo and Multiple Buttons](#8-adding-undo-and-multiple-buttons)
9. [Code (C++)](#9-code-c)
10. [Common Doubts](#10-common-doubts)
11. [Real-World Use Cases](#11-real-world-use-cases)
12. [Standard Definition](#12-standard-definition)
13. [Comparison Tables](#13-comparison-tables)
14. [Interview Q&A](#14-interview-qa)
15. [Revision Checklist](#15-revision-checklist)
16. [Cheat Sheet](#16-cheat-sheet)

---

## 1. One-Line Summary

**Command pattern turns a request/action into an object**, so the sender (Invoker) and the doer (Receiver) are **loosely coupled**, and you get **undo, queue, log, and dynamic reassignment** almost for free.

---

## 2. Core Intuition

Normally, the Source calls a method directly on the Receiver:

```mermaid
flowchart LR
    S[Source] -- "receiver.walk() / talk() / run()" --> R[Receiver]
```

With Command, the request itself becomes an **object** sitting in the middle:

```mermaid
flowchart LR
    S[Source / Invoker] -- "execute()" --> C[Command object]
    C -- "action()" --> R[Receiver]
    R -. result .-> C
    C -. result .-> S
```

**Why add the extra object?**
Source and Receiver become **loosely coupled**. The Source only knows "I have a command; I call `execute()`". It does not know what happens or who does it.

> Remember: Request / Command / Action all mean the same thing here: "ask something to do something".

---

## 3. Problem: Smart Home Remote Without the Pattern

**Scenario:** A remote has buttons. Each button controls a smart appliance (Light, Fan, AC, Heater...).

**Naive design:** `Remote` directly holds `Light`, `Fan`, `AC` objects.

```cpp
class Remote {
    Light* light;
    Fan* fan;
public:
    void pressLightButton() { light->on(); }
    void pressFanButton()   { fan->on(); }
};
```

```mermaid
classDiagram
    class Remote {
        -Light light
        -Fan fan
        -AC ac
        +pressLightButton()
        +pressFanButton()
    }
    Remote --> Light
    Remote --> Fan
    Remote --> AC
```

### Problems

| Problem | Why it hurts |
|---|---|
| **Tight coupling** | Remote is hard-wired to Light/Fan/AC |
| **Breaks Open/Closed Principle (OCP)** | Buying a new Heater means opening and editing `Remote` |
| **No dynamic reassignment** | A button controlling Light today cannot control Fan tomorrow without a code change |
| **No undo** | Nothing records how to reverse an action |

---

## 4. Solution: Command Pattern

**Idea:** The Remote must **not** link to appliances. It links to a **Command** and says "go do something". The Command knows which appliance to talk to.

Delegation chain:

```
User presses button
  -> Remote.pressButton() calls command.execute()
     -> LightCommand.execute() calls light.on()
        -> Light.on() turns the bulb on
```

**Result:** To change what a button does, just **swap the command**. The Remote class is never edited (OCP respected).

---

## 5. UML Class Diagram

```mermaid
classDiagram
    class ICommand {
        <<interface>>
        +execute()* void
        +undo()* void
    }

    class LightCommand {
        -Light* light
        +LightCommand(Light*)
        +execute() void
        +undo() void
    }

    class FanCommand {
        -Fan* fan
        +FanCommand(Fan*)
        +execute() void
        +undo() void
    }

    class Light {
        +on() void
        +off() void
    }

    class Fan {
        +on() void
        +off() void
    }

    class RemoteController {
        -ICommand*[] buttons
        -bool[] buttonPressed
        +setCommand(index, ICommand*) void
        +pressButton(index) void
    }

    ICommand <|.. LightCommand
    ICommand <|.. FanCommand
    LightCommand --> Light : has-a
    FanCommand --> Fan : has-a
    RemoteController o--> ICommand : has many (1..*)
```

**Key points on the diagram**
- `has-a` is drawn from the **concrete command** to the **receiver**, not from `ICommand`.
- `RemoteController -> ICommand` is **one-to-many** (array/vector of commands).
- `RemoteController` depends only on the **abstraction** `ICommand` (DIP).

---

## 6. Sequence Diagram

Toggle behavior (press twice):

```mermaid
sequenceDiagram
    participant U as User
    participant R as RemoteController
    participant C as LightCommand
    participant L as Light

    U->>R: pressButton(0)
    Note over R: buttonPressed[0] == false
    R->>C: execute()
    C->>L: on()
    L-->>U: Light is ON
    Note over R: buttonPressed[0] = true

    U->>R: pressButton(0)
    Note over R: buttonPressed[0] == true
    R->>C: undo()
    C->>L: off()
    L-->>U: Light is OFF
    Note over R: buttonPressed[0] = false
```

---

## 7. Participants (Roles)

| Role | Class in example | Responsibility |
|---|---|---|
| **Command** (interface) | `ICommand` | Declares `execute()` and `undo()` |
| **Concrete Command** | `LightCommand`, `FanCommand` | Holds a Receiver reference; implements `execute()`/`undo()` by calling Receiver methods |
| **Receiver** | `Light`, `Fan` | Knows how to do the real work (`on()`, `off()`) |
| **Invoker** | `RemoteController` | Holds commands; triggers `execute()`/`undo()`; knows nothing about receivers |
| **Client** | `main()` | Creates receivers, commands, wires them to invoker |

---

## 8. Adding Undo and Multiple Buttons

### Undo
- Add `undo()` to `ICommand`. It does the **exact opposite** of `execute()`.
- `LightCommand`: `execute()` -> `light.on()`, `undo()` -> `light.off()`.
- This makes the button a **proper toggle**.

### Multiple buttons
- Replace a single `ICommand` with an **array / vector of `ICommand*`**.
- `setCommand(index, command)` assigns a command to a specific button.
- `pressButton(index)` runs the command at that index.

### Tracking ON/OFF state
- Keep a `bool buttonPressed[]`, all `false` initially.
- On `pressButton(i)`:
  - if `false` -> call `execute()`, set `true`
  - if `true` -> call `undo()`, set `false`

---

## 9. Code (C++)

```cpp
#include <iostream>
using namespace std;

// ---------- Command interface ----------
class ICommand {
public:
    virtual void execute() = 0;
    virtual void undo() = 0;
    virtual ~ICommand() {}
};

// ---------- Receivers ----------
class Light {
public:
    void on()  { cout << "Light is ON"  << endl; }
    void off() { cout << "Light is OFF" << endl; }
};

class Fan {
public:
    void on()  { cout << "Fan is ON"  << endl; }
    void off() { cout << "Fan is OFF" << endl; }
};

// ---------- Concrete Commands ----------
class LightCommand : public ICommand {
    Light* light;
public:
    LightCommand(Light* l) : light(l) {}
    void execute() override { light->on(); }
    void undo() override    { light->off(); }
};

class FanCommand : public ICommand {
    Fan* fan;
public:
    FanCommand(Fan* f) : fan(f) {}
    void execute() override { fan->on(); }
    void undo() override    { fan->off(); }
};

// ---------- Invoker ----------
class RemoteController {
    static const int numButtons = 4;
    ICommand* buttons[numButtons];
    bool buttonPressed[numButtons];

public:
    RemoteController() {
        for (int i = 0; i < numButtons; i++) {
            buttons[i] = nullptr;        // no command assigned yet
            buttonPressed[i] = false;    // all buttons OFF
        }
    }

    void setCommand(int index, ICommand* cmd) {
        if (index >= 0 && index < numButtons) {
            if (buttons[index] != nullptr) {
                delete buttons[index];   // replace old command
            }
            buttons[index] = cmd;
            buttonPressed[index] = false;
        }
    }

    void pressButton(int index) {
        if (index >= 0 && index < numButtons && buttons[index] != nullptr) {
            if (!buttonPressed[index]) buttons[index]->execute();
            else                       buttons[index]->undo();
            buttonPressed[index] = !buttonPressed[index];   // toggle state
        } else {
            cout << "No command assigned at button " << index << endl;
        }
    }

    ~RemoteController() {
        for (int i = 0; i < numButtons; i++) delete buttons[i];
    }
};

// ---------- Client ----------
int main() {
    Light* livingRoomLight = new Light();
    Fan*   ceilingFan      = new Fan();

    RemoteController* remote = new RemoteController();
    remote->setCommand(0, new LightCommand(livingRoomLight));
    remote->setCommand(1, new FanCommand(ceilingFan));

    remote->pressButton(0);  // Light is ON
    remote->pressButton(0);  // Light is OFF
    remote->pressButton(1);  // Fan is ON
    remote->pressButton(1);  // Fan is OFF
    remote->pressButton(2);  // No command assigned at button 2 (expected)

    delete remote;
    delete livingRoomLight;
    delete ceilingFan;
    return 0;
}
```

**Expected output**
```
Light is ON
Light is OFF
Fan is ON
Fan is OFF
No command assigned at button 2
```

> Tip: `numButtons` is hardcoded to 4 here. For a dynamic remote, use `std::vector<ICommand*>`.

---

## 10. Common Doubts

### Doubt 1: Why does the *concrete* command hold the has-a relation to the receiver, not the abstract `ICommand`?

**Answer: Intent.**
- `ICommand` only says "I can `execute()` something and `undo()` it". It does not know *what*.
- The **concrete command** decides *what* is executed and on *whom* (e.g., `LightCommand` calls `light.on()`).
- So the has-a relation belongs to the class whose job it is to know the receiver.

### Doubt 2: Why not create an abstract `Appliance` class and let one `Command` hold an `Appliance*` (instead of `LightCommand`, `FanCommand`...)?

**Answer: It breaks the Liskov Substitution Principle (LSP).**
- An `Appliance` base class could only contain methods common to **all** appliances, which is basically `on()` and `off()`.
- Real appliances differ: Fan has speed, AC has temperature and timer, Heater has its own features, and so on.
- No single parent can represent all of them without forcing unrelated methods onto children, so children are not cleanly substitutable.
- Hence the simpler choice: **one concrete command per concrete receiver**.

---

## 11. Real-World Use Cases

| Use case | How Command is used |
|---|---|
| **Undo/Redo in text editors, Photoshop** (Ctrl/Cmd + Z) | Every action (bold, italic, paint stroke) is a Command with `execute()` and `undo()`. History kept in a **stack** |
| **Keyboard shortcuts** | A key is bound to a Command (e.g., brightness up/down, minimize). Rebinding = just assigning a different command |
| **Smart home / remote controls** | Button -> Command -> Appliance |
| **Task queues / job schedulers** | Commands queued and executed later |
| **Logging / macro recording** | Commands logged and replayed |

**Rule of thumb:** If you see "undo", "dynamic assignment of actions", or "queue/log requests", think **Command**.

---

## 12. Standard Definition

> **Command Pattern encapsulates a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.**

Break it down:
- **Encapsulates a request as an object**: action becomes a class instance.
- **Parameterize clients with different requests**: swap commands at runtime.
- **Queue and log requests**: store commands in a queue or history.
- **Support undoable operations**: `undo()` plus a history stack.

**Undo implementation idea:** keep a `Stack<Command>`. On execute, push the command. On undo, pop it and call `undo()`.

---

## 13. Comparison Tables

### With vs Without Command

| Aspect | Without Command | With Command |
|---|---|---|
| Coupling | Remote tightly coupled to appliances | Remote coupled only to `ICommand` |
| Adding a new appliance | Modify Remote (violates OCP) | Add a new Command class only |
| Changing button behavior | Code change in Remote | `setCommand()` at runtime |
| Undo support | Hard / ad hoc | Natural via `undo()` |
| Queue / log requests | Not possible directly | Easy (commands are objects) |
| Number of classes | Fewer | More (one per command) |

### Command vs Strategy (frequent interview comparison)

| Aspect | Command | Strategy |
|---|---|---|
| Intent | Encapsulate a **request/action** | Encapsulate an **algorithm** |
| Typical method | `execute()` (+ `undo()`) | `doAlgorithm()` / single behavior method |
| Holds a receiver? | Yes (does work on a receiver) | Usually no, it is the behavior itself |
| Supports undo/queue/log | Yes, core strength | Not a purpose |
| Example | Remote button -> Light on | Payment method: Card / UPI / Wallet |

### Roles mapping

| Pattern role | Smart home | Text editor |
|---|---|---|
| Invoker | RemoteController | Editor's toolbar / shortcut handler |
| Command | LightCommand | BoldCommand, PasteCommand |
| Receiver | Light | Document |
| Client | `main()` | Application setup code |

---

## 14. Interview Q&A

**Q1. What is the Command design pattern?**
A behavioral pattern that wraps a request as an object, decoupling the sender (invoker) from the receiver, and enabling undo, queue, and logging.

**Q2. Why introduce a Command object between source and receiver?**
To loosely couple them. The invoker only calls `execute()`; it never needs to know who the receiver is or what the action does.

**Q3. Which SOLID principle does the naive remote design violate? Which does Command satisfy?**
Violates **OCP** (must edit Remote for each new appliance). Command satisfies **OCP** and **DIP** (Remote depends on `ICommand` abstraction).

**Q4. Name the participants.**
Command, ConcreteCommand, Receiver, Invoker, Client.

**Q5. How do you implement undo?**
Add `undo()` to the Command interface, implemented as the opposite of `execute()`. For multi-level undo, push executed commands on a **stack** and pop to undo.

**Q6. How do you implement toggle on a button?**
Maintain a `buttonPressed[]` boolean array. If `false` call `execute()`, else call `undo()`, then flip the flag.

**Q7. How do you add a new appliance (e.g., Heater)?**
Create `Heater` (receiver) and `HeaterCommand` (concrete command). No change to `RemoteController`.

**Q8. How can the same button control a different device later?**
Call `setCommand(index, newCommand)`. Behavior is reassigned dynamically.

**Q9. Why does the has-a relationship go from the concrete command, not the interface?**
The interface does not know what it will act on; the concrete command encapsulates the receiver and the specific action.

**Q10. Why not one generic `Appliance` abstraction for all receivers?**
Appliances have different features (fan speed, AC temperature), so a common base would be forced to expose only `on()`/`off()` or violate LSP. One concrete command per receiver keeps it simple.

**Q11. Real-world examples of Command?**
Undo/redo in editors and Photoshop, keyboard shortcuts, remote controls, job queues, macro recording.

**Q12. How does Command support queueing and logging?**
Requests are objects, so they can be stored in a queue, serialized to logs, and replayed later.

**Q13. Command vs Strategy?**
Command encapsulates *a request* (with a receiver, undo, queue); Strategy encapsulates *an interchangeable algorithm*.

**Q14. Drawbacks?**
More classes (one per command), which adds boilerplate; very simple actions may not justify the pattern.

**Q15. What happens if a button has no command assigned?**
`buttons[index]` is `nullptr`; `pressButton` checks this and prints "No command assigned at this button".

---

## 15. Revision Checklist

- [ ] I can define Command in one sentence (request as an object).
- [ ] I can explain *why* the extra object exists (loose coupling).
- [ ] I can list the 5 roles: Command, ConcreteCommand, Receiver, Invoker, Client.
- [ ] I can draw the UML: `ICommand` <|-- `LightCommand` --> `Light`, `Remote o--> ICommand`.
- [ ] I can write `ICommand` with `execute()` and `undo()`.
- [ ] I can write `LightCommand` (ctor takes `Light*`, `execute` -> `on`, `undo` -> `off`).
- [ ] I can write `RemoteController` with `setCommand(index, cmd)` and `pressButton(index)`.
- [ ] I know why `buttonPressed[]` exists (toggle state).
- [ ] I can explain why has-a is on the concrete command (intent).
- [ ] I can explain why not an `Appliance` base class (LSP).
- [ ] I know which SOLID principles are involved: OCP, DIP, (LSP in doubt 2).
- [ ] I can name 3+ real-world uses (undo/redo, shortcuts, remotes, queues).
- [ ] I can explain how a stack enables multi-level undo.
- [ ] I can compare Command vs Strategy.
- [ ] I can state the standard definition from memory.

---

## 16. Cheat Sheet

```
Invoker --has--> ICommand <|-- ConcreteCommand --has--> Receiver

Invoker.press()          -> command.execute()
ConcreteCommand.execute  -> receiver.action()
ConcreteCommand.undo     -> receiver.reverseAction()
```

- **Why:** loose coupling, OCP, dynamic reassignment
- **Gives you:** undo, redo, queue, log, macros
- **Cost:** extra classes
- **Trigger words in interviews:** "undo", "redo", "queue requests", "rebind buttons/shortcuts", "decouple sender and receiver"

---

*Next in series: continue with the next CampusX LLD lecture.*

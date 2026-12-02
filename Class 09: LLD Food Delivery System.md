# 🍅 LLD: Design a Food Delivery App (Tomato / Swiggy-Zomato Clone)

> CampusX LLD Series: full mock-interview walkthrough: Requirements → Happy Flow → UML → Code → Extensions.
> Patterns used: **Singleton, Strategy, Factory Method, Orchestrator (Facade-like)**.

---

## 📑 Table of Contents
1. [How to run this as an interview](#1-how-to-run-this-as-an-interview)
2. [Requirements gathering](#2-requirements-gathering)
3. [Happy flow](#3-happy-flow)
4. [Bottom-up vs Top-down](#4-bottom-up-vs-top-down)
5. [Building the UML step by step](#5-building-the-uml-step-by-step)
6. [Final class diagram](#6-final-class-diagram)
7. [Design patterns used and why](#7-design-patterns-used-and-why)
8. [Animated checkout flow](#8-animated-checkout-flow)
9. [Sequence diagram](#9-sequence-diagram-checkout--payment--notify)
10. [Code (C++ skeleton)](#10-code-c-skeleton)
11. [Design trade-offs (SRP / Least Knowledge)](#11-design-trade-offs)
12. [Further extensions](#12-further-extensions)
13. [Interview Q&A](#13-interview-qa)
14. [Revision checklist](#14-revision-checklist)

---

## 1. How to run this as an interview

```mermaid
flowchart LR
    A[Problem statement] --> B[Gather requirements<br/>Functional + Non-functional]
    B --> C[Narrow scope<br/>counter-questions]
    C --> D[Discuss happy flow<br/>same page as interviewer]
    D --> E[Draw UML<br/>bottom-up]
    E --> F[Write working code]
    F --> G[Discuss extensions / trade-offs]
```

**What the interviewer actually expects (not a full product in 1 hour):**
- How well you **think through a flow**
- How well you **describe it in UML**
- **Clean code**: OOP principles, design principles, design patterns
- Can you **draw relationships** between objects?
- A **working** code skeleton (structure matters more than complete logic)

> 💡 Treat the interviewer as a **friend/manager**. Keep asking, discussing, adjusting. LLD questions are **subjective**, not yes/no.

---

## 2. Requirements gathering

| Type | Meaning | For Tomato |
|---|---|---|
| **Functional** | Product / business logic | Search restaurants by location, add items to cart, checkout, pay, get notified |
| **Non-functional** | Scalability, multithreading, etc. (not tied to business logic) | Usually narrowed out in this question |

### Counter-questions asked (and the assumed answers)

| Question to interviewer | Assumed answer | Why it matters |
|---|---|---|
| Order types? | **Delivery** and **Pickup** | Leads to Order inheritance |
| Build payment service ourselves? | **No, third party**, just integrate | Payment is a full LLD problem on its own |
| Delivery-agent side too? | **No, user side only** | Scope cut in half |
| Build notification service? | **No, assume it exists** | Another full LLD problem |
| Order timing? | **Now** and **Scheduled** | Leads to two Order Factories |

> ✅ **Rule:** Your main job is to **narrow the scope**. Assuming a third-party service exists is never wrong.

---

## 3. Happy flow

```mermaid
flowchart TD
    U([User opens platform]) --> R[Sees multiple Restaurants<br/>search by location]
    R --> M[Opens a Restaurant → Menu]
    M --> C[Adds MenuItems to Cart]
    C --> O[Places Order<br/>Delivery or Pickup]
    O --> P[Pays via PaymentStrategy<br/>UPI / Card / NetBanking]
    P --> N[Notification sent to user]
    N --> E([Done])
```

---

## 4. Bottom-up vs Top-down

| | **Bottom-up** | **Top-down** |
|---|---|---|
| Start with | Small objects first | Big objects first |
| Then | Define relationships among small ones → build larger ones containing them | Break big objects into smaller ones |
| Use when | **Most LLD interviews** (this one too) | Specific problems where it gives better design |
| Benefit | Easier to link small → big | Clear high-level structure first |

---

## 5. Building the UML step by step

### 5.1 Entity-by-entity (bottom-up order used in the video)

| # | Class | Role | Notes |
|---|---|---|---|
| 1 | `MenuItem` | **Model class** (code, name, price) | Plain getters/setters |
| 2 | `Restaurant` | **Model class** (id, name, location, `List<MenuItem> menu`) | Auto-increment id via `static nextRestaurantId` |
| 3 | `RestaurantManager` | **Singleton manager**: CRUD + `searchByLocation()` | Single point of contact for restaurants |
| 4 | `Cart` | restaurant + `List<MenuItem> items`, `addItem`, `getTotalCost`, `isEmpty`, `clear` | |
| 5 | `User` | **Model**: id, name, address, `Cart` | 1:1 with Cart |
| 6 | `PaymentStrategy` | **Strategy interface**: `pay(amount)` | `UPIPayment`, `CreditCardPayment`, `NetBankingPayment` |
| 7 | `Order` | **Abstract**: id, user, restaurant, items, payment, total, scheduled; `getType()` abstract | Subclasses: `DeliveryOrder`, `PickupOrder` |
| 8 | `OrderFactory` | **Factory interface**: `createOrder(...)` | `NowOrderFactory`, `ScheduledOrderFactory` |
| 9 | `OrderManager` | **Singleton manager**: `List<Order>`, `addOrder`, `listOrders` | |
| 10 | `NotificationService` | Third-party (assumed): `notify(order)` | |
| 11 | `Tomato` | **Orchestrator**: single point of contact for the client | |

### 5.2 Relationship decisions (and the reasoning to say out loud)

| Relationship | Type | Cardinality | Reasoning |
|---|---|---|---|
| `Restaurant` → `MenuItem` | **Composition** ◆ | 1 : many | A menu item doesn't exist without its restaurant *(subjective! Could argue dish exists independently, so state your assumption)* |
| `RestaurantManager` → `Restaurant` | **Aggregation** ◇ | 1 : many | Restaurant can exist without the manager |
| `User` → `Cart` | **Composition** ◆ | 1 : 1 | Cart can't exist without a user; a user has one cart |
| `Cart` → `Restaurant` | Association | 1 : 1 | Independent lifecycles |
| `Cart` → `MenuItem` | Association | 1 : many | Independent lifecycles |
| `Order` → `User / Restaurant / MenuItem / PaymentStrategy` | Association | | All can exist independently |
| `Order` ◁ `DeliveryOrder`, `PickupOrder` | **Inheritance** | | Override `getType()` |
| `OrderManager` → `Order` | **Aggregation** ◇ | 1 : many | Same logic as restaurant manager |
| `OrderFactory` ◁ `NowOrderFactory`, `ScheduledOrderFactory` | **Inheritance** | | Factory Method pattern |
| `NotificationService` → `Order` | Association | | Gets user from order, no direct User link needed |

### 5.3 Composition vs Aggregation vs Association (quick compare)

| | Association | Aggregation | Composition |
|---|---|---|---|
| Strength | Weakest | Medium | Strongest |
| Lifecycle | Independent | Part can live without whole | Part dies with whole |
| UML | ──► | ◇──► | ◆──► |
| Tomato example | Order → Restaurant | RestaurantManager ◇ Restaurant | User ◆ Cart |

---

## 6. Final class diagram

```mermaid
classDiagram
    direction TB

    class Tomato {
        -NotificationService notificationService
        +initializeRestaurants()
        +searchRestaurants(location) List~Restaurant~
        +selectRestaurant(user, restaurant)
        +addToCart(user, itemCode)
        +checkoutNow(user, paymentStrategy, orderType) Order
        +checkoutScheduled(user, paymentStrategy, orderType, time) Order
        +payForOrder(user, order) bool
        +printUserCart(user)
    }

    class RestaurantManager {
        -List~Restaurant~ restaurants
        -static RestaurantManager instance
        +getInstance()$ RestaurantManager
        +addRestaurant(r)
        +searchByLocation(loc) List~Restaurant~
    }

    class Restaurant {
        -int id
        -string name
        -string location
        -List~MenuItem~ menu
    }

    class MenuItem {
        -string code
        -string name
        -double price
    }

    class User {
        -int id
        -string name
        -string address
        -Cart cart
    }

    class Cart {
        -Restaurant restaurant
        -List~MenuItem~ items
        +addItem(item)
        +getTotalCost() double
        +isEmpty() bool
        +clear()
    }

    class Order {
        <<abstract>>
        -int id
        -User user
        -Restaurant restaurant
        -List~MenuItem~ items
        -PaymentStrategy paymentStrategy
        -double total
        -string scheduled
        +getType()* string
        +processPayment() bool
    }

    class DeliveryOrder {
        -string userAddress
        +getType() string
    }

    class PickupOrder {
        -string restaurantAddress
        +getType() string
    }

    class OrderFactory {
        <<interface>>
        +createOrder(user, cart, restaurant, items, payment, total, type)* Order
    }

    class NowOrderFactory {
        +createOrder(...) Order
    }

    class ScheduledOrderFactory {
        -string scheduleTime
        +createOrder(...) Order
    }

    class OrderManager {
        -List~Order~ orders
        -static OrderManager instance
        +getInstance()$ OrderManager
        +addOrder(order)
        +listOrders()
    }

    class PaymentStrategy {
        <<interface>>
        +pay(amount)*
    }

    class UPIPayment {
        -string mobile
        +pay(amount)
    }

    class CreditCardPayment {
        -string cardNo
        +pay(amount)
    }

    class NetBankingPayment {
        +pay(amount)
    }

    class NotificationService {
        +notify(order)
    }

    class TimeUtils {
        +getCurrentTime()$ string
    }

    %% Composition
    Restaurant "1" *-- "many" MenuItem : menu
    User "1" *-- "1" Cart : owns

    %% Aggregation
    RestaurantManager "1" o-- "many" Restaurant
    OrderManager "1" o-- "many" Order

    %% Associations
    Cart --> Restaurant
    Cart --> "many" MenuItem
    Order --> User
    Order --> Restaurant
    Order --> "many" MenuItem
    Order --> PaymentStrategy
    NotificationService --> Order

    %% Inheritance / realization
    Order <|-- DeliveryOrder
    Order <|-- PickupOrder
    OrderFactory <|.. NowOrderFactory
    OrderFactory <|.. ScheduledOrderFactory
    PaymentStrategy <|.. UPIPayment
    PaymentStrategy <|.. CreditCardPayment
    PaymentStrategy <|.. NetBankingPayment

    %% Factory creates product
    NowOrderFactory ..> Order : creates
    ScheduledOrderFactory ..> Order : creates

    %% Orchestrator
    Tomato ..> RestaurantManager
    Tomato ..> OrderManager
    Tomato ..> OrderFactory
    Tomato ..> NotificationService
    Tomato ..> User
    NowOrderFactory ..> TimeUtils
```

### 6.1 Simplified layered view (easier to explain in an interview)

```mermaid
flowchart TB
    Client[Client / Frontend]
    Client --> T[Tomato<br/>Orchestrator]

    subgraph Managers
        RM[RestaurantManager<br/>Singleton]
        OM[OrderManager<br/>Singleton]
    end

    subgraph Factories
        NF[NowOrderFactory]
        SF[ScheduledOrderFactory]
    end

    subgraph Strategies
        UPI[UPIPayment]
        CC[CreditCardPayment]
        NB[NetBankingPayment]
    end

    subgraph Models
        R[Restaurant]
        MI[MenuItem]
        U[User]
        C[Cart]
        O[Order<br/>Delivery / Pickup]
    end

    NS[NotificationService<br/>3rd party]

    T --> RM
    T --> OM
    T --> NF
    T --> SF
    T --> NS
    T --> C
    RM --> R --> MI
    U --> C
    NF --> O
    SF --> O
    O --> UPI
    O --> CC
    O --> NB
```

---

## 7. Design patterns used and why

| Pattern | Where | Why (interview one-liner) |
|---|---|---|
| **Singleton** | `RestaurantManager`, `OrderManager` | Managers hold a list. Multiple instances = multiple inconsistent lists. We want **one list across the app** |
| **Strategy** | `PaymentStrategy` (UPI / Card / NetBanking) | Client (`Order`) calls `pay()` and **doesn't know which algorithm**. A new payment mode can be added without touching the client |
| **Factory Method** | `OrderFactory` → `NowOrderFactory`, `ScheduledOrderFactory` | Separates **creation** from **management**; new order-creation style = new factory, no changes elsewhere |
| **Orchestrator** (Facade-like) | `Tomato` | **Single point of contact** for the client; delegates to managers/services |
| **Manager objects** | `RestaurantManager`, `OrderManager` | Single point of contact for a model → **loose coupling** |
| **Model classes** | `User`, `Restaurant`, `MenuItem`, `Cart` | Plain getters/setters. Map directly to DB tables (store `cartId`, not the object) |

### Why separate Manager and Factory for Order?

```mermaid
flowchart LR
    subgraph "Separation of concerns"
        OF[OrderFactory<br/>only CREATES orders]
        OMg[OrderManager<br/>only MANAGES orders<br/>store, list, fetch, DB]
    end
    OF -- "returns Order" --> Tomato
    Tomato -- "addOrder(order)" --> OMg
```

> The video kept `RestaurantManager` creating restaurants itself (no separate factory) because a factory had no real benefit there. For `Order`, there are multiple creation strategies, so a factory makes sense.

### Choosing delivery vs pickup inside a factory

```text
createOrder(..., orderType):
    if orderType == "Delivery": order = new DeliveryOrder(); order.setUserAddress(user.address)
    else:                       order = new PickupOrder();   order.setRestaurantAddress(restaurant.location)
    order.setUser / setRestaurant / setItems / setPaymentStrategy / setTotal / setScheduled(...)
    return order
```
`NowOrderFactory` sets `scheduled = TimeUtils.getCurrentTime()`; `ScheduledOrderFactory` sets the **given future time**.

---

## 8. Animated checkout flow

> Read these frames top to bottom like a flipbook. In each frame the **highlighted node** is where the request currently is. Every request goes **Client → Tomato → component → back to Tomato** (orchestrator pattern in action).

**Frame 1: Search restaurants**
```mermaid
flowchart LR
    C([Client]) -->|1. searchRestaurants| T[Tomato]
    T ==>|2. searchByLocation| RM[RestaurantManager]
    T -.-> CA[Cart]
    T -.-> OF[OrderFactory]
    T -.-> OM[OrderManager]
    T -.-> PS[PaymentStrategy]
    T -.-> NS[NotificationService]
    style RM fill:#facc15,stroke:#000,stroke-width:3px,color:#000
    style T fill:#fca5a5,stroke:#000,color:#000
```

**Frame 2: Select restaurant and add items**
```mermaid
flowchart LR
    C([Client]) -->|1. selectRestaurant / addToCart| T[Tomato]
    T -.-> RM[RestaurantManager]
    T ==>|2. setRestaurant / addItem| CA[Cart]
    T -.-> OF[OrderFactory]
    T -.-> OM[OrderManager]
    T -.-> PS[PaymentStrategy]
    T -.-> NS[NotificationService]
    style CA fill:#facc15,stroke:#000,stroke-width:3px,color:#000
    style T fill:#fca5a5,stroke:#000,color:#000
```

**Frame 3: Checkout creates the order**
```mermaid
flowchart LR
    C([Client]) -->|1. checkoutNow| T[Tomato]
    T -.-> RM[RestaurantManager]
    T -->|2. read cart: restaurant, items, total| CA[Cart]
    T ==>|3. createOrder| OF[NowOrderFactory]
    OF -->|returns| O[Delivery / Pickup Order]
    T -.-> OM[OrderManager]
    style OF fill:#facc15,stroke:#000,stroke-width:3px,color:#000
    style T fill:#fca5a5,stroke:#000,color:#000
```

**Frame 4: Store the order**
```mermaid
flowchart LR
    C([Client]) -->|order returned| T[Tomato]
    T ==>|4. addOrder| OM[OrderManager]
    OM --- L[(orders list)]
    T -.-> OF[OrderFactory]
    T -.-> PS[PaymentStrategy]
    T -.-> NS[NotificationService]
    style OM fill:#facc15,stroke:#000,stroke-width:3px,color:#000
    style T fill:#fca5a5,stroke:#000,color:#000
```

**Frame 5: Pay (Strategy picks the algorithm)**
```mermaid
flowchart LR
    C([Client]) -->|1. payForOrder| T[Tomato]
    T -->|2. processPayment| O[Order]
    O ==>|3. pay amount| PS{{PaymentStrategy}}
    PS --> U[UPI]
    PS --> CC[CreditCard]
    PS --> NB[NetBanking]
    style PS fill:#facc15,stroke:#000,stroke-width:3px,color:#000
    style U fill:#c4b5fd,stroke:#000,color:#000
```

**Frame 6: Notify and clear cart**
```mermaid
flowchart LR
    T[Tomato] ==>|1. notify order| NS[NotificationService]
    T -->|2. clear| CA[Cart]
    NS -->|message| U([User])
    CA --> E[Cart is empty]
    style NS fill:#facc15,stroke:#000,stroke-width:3px,color:#000
    style T fill:#fca5a5,stroke:#000,color:#000
```

### Same steps as a table

| Frame | Client calls | Tomato delegates to | Result |
|---|---|---|---|
| 1 | `searchRestaurants("Delhi")` | `RestaurantManager.searchByLocation` | List of restaurants |
| 2 | `selectRestaurant(user, r)` | `user.getCart().setRestaurant(r)` | Cart bound to restaurant |
| 3 | `addToCart(user, "C1")` | Loops `restaurant.menu`, `cart.addItem` | Item in cart |
| 4 | `checkoutNow(user, upi, "Delivery")` | Reads cart → `NowOrderFactory.createOrder` → `OrderManager.addOrder` | `Order` returned |
| 5 | `payForOrder(user, order)` | `order.processPayment()` → `strategy.pay(total)` | `true` |
| 6 | (internal) | `NotificationService.notify(order)`, `cart.clear()` | User notified, cart emptied |

---

## 9. Sequence diagram: checkout → payment → notify

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client/Frontend
    participant T as Tomato
    participant RM as RestaurantManager
    participant U as User / Cart
    participant OF as NowOrderFactory
    participant OM as OrderManager
    participant O as Order
    participant PS as PaymentStrategy (UPI)
    participant NS as NotificationService

    Client->>T: searchRestaurants("Delhi")
    T->>RM: searchByLocation("Delhi")
    RM-->>T: List<Restaurant>
    T-->>Client: restaurants

    Client->>T: selectRestaurant(user, restaurant)
    T->>U: cart.setRestaurant(restaurant)

    Client->>T: addToCart(user, itemCode)
    T->>U: cart.addItem(menuItem)

    Client->>T: checkoutNow(user, UPI, "Delivery")
    T->>U: cart.isEmpty()?
    U-->>T: false
    T->>U: get restaurant, items, totalCost
    T->>OF: createOrder(user, restaurant, items, payment, total, type)
    OF-->>T: DeliveryOrder
    T->>OM: addOrder(order)
    T-->>Client: order

    Client->>T: payForOrder(user, order)
    T->>O: processPayment()
    O->>PS: pay(total)
    PS-->>O: paid
    O-->>T: true
    T->>NS: notify(order)
    T->>U: cart.clear()
    T-->>Client: success
```

### State of an order (conceptual)

```mermaid
stateDiagram-v2
    [*] --> Created: checkoutNow / checkoutScheduled
    Created --> Stored: OrderManager.addOrder
    Stored --> PaymentPending
    PaymentPending --> Paid: strategy.pay() OK
    PaymentPending --> Failed: pay() fails
    Paid --> Notified: NotificationService.notify
    Notified --> [*]
    Failed --> [*]
```

---

## 10. Code (C++ skeleton)

> Folder layout used in the video: `models/ managers/ factories/ strategies/ services/ utils/ main.cpp`

### Models

```cpp
// models/MenuItem.h
class MenuItem {
    string code, name; double price;
public:
    MenuItem(string c, string n, double p) : code(c), name(n), price(p) {}
    string getCode() const { return code; }
    string getName() const { return name; }
    double getPrice() const { return price; }
};

// models/Restaurant.h
class Restaurant {
    static int nextRestaurantId;           // auto-increment ID
    int restaurantId; string name, location;
    vector<MenuItem> menu;
public:
    Restaurant(string n, string loc) : name(n), location(loc) { restaurantId = ++nextRestaurantId; }
    void addMenuItem(const MenuItem& item) { menu.push_back(item); }
    const vector<MenuItem>& getMenu() const { return menu; }
    string getLocation() const { return location; }
    string getName() const { return name; }
};
int Restaurant::nextRestaurantId = 0;

// models/Cart.h
class Cart {
    Restaurant* restaurant = nullptr;
    vector<MenuItem> items;
public:
    void addItem(const MenuItem& item) {
        if (!restaurant) { cout << "Select restaurant first\n"; return; }
        items.push_back(item);
    }
    double getTotalCost() const { double t = 0; for (auto& i : items) t += i.getPrice(); return t; }
    bool isEmpty() const { return restaurant == nullptr || items.empty(); }
    void clear() { items.clear(); restaurant = nullptr; }
    void setRestaurant(Restaurant* r) { restaurant = r; }
    Restaurant* getRestaurant() const { return restaurant; }
    const vector<MenuItem>& getItems() const { return items; }
};

// models/User.h
class User {
    int userId; string name, address; Cart* cart;     // composition 1:1
public:
    User(int id, string n, string a) : userId(id), name(n), address(a) { cart = new Cart(); }
    ~User() { delete cart; }
    Cart* getCart() const { return cart; }
    string getAddress() const { return address; }
    string getName() const { return name; }
};
```

### Order hierarchy

```cpp
// models/Order.h
class Order {
protected:
    static int nextOrderId;
    int orderId; User* user; Restaurant* restaurant;
    vector<MenuItem> items; PaymentStrategy* paymentStrategy;
    double total; string scheduled;
public:
    Order() { orderId = ++nextOrderId; }
    virtual ~Order() {}
    virtual string getType() const = 0;             // overridden by subclasses
    bool processPayment() {
        if (paymentStrategy) { paymentStrategy->pay(total); return true; }
        cout << "Please choose the payment mode first\n";
        return false;
    }
    // getters/setters ...
};
int Order::nextOrderId = 0;

class DeliveryOrder : public Order {
    string userAddress;
public:
    string getType() const override { return "Delivery"; }
    void setUserAddress(string a) { userAddress = a; }
};

class PickupOrder : public Order {
    string restaurantAddress;
public:
    string getType() const override { return "Pickup"; }
    void setRestaurantAddress(string a) { restaurantAddress = a; }
};
```

### Managers (Singletons)

```cpp
class RestaurantManager {
    vector<Restaurant*> restaurants;
    static RestaurantManager* instance;
    RestaurantManager() {}                                  // private ctor
public:
    static RestaurantManager* getInstance() {
        if (!instance) instance = new RestaurantManager();
        return instance;
    }
    void addRestaurant(Restaurant* r) { restaurants.push_back(r); }
    vector<Restaurant*> searchByLocation(string loc) {
        vector<Restaurant*> result;
        for (auto r : restaurants) if (r->getLocation() == loc) result.push_back(r);
        return result;
    }
};
RestaurantManager* RestaurantManager::instance = nullptr;

class OrderManager {
    vector<Order*> orders;
    static OrderManager* instance;
    OrderManager() {}
public:
    static OrderManager* getInstance() { if (!instance) instance = new OrderManager(); return instance; }
    void addOrder(Order* o) { orders.push_back(o); }
    void listOrders() { for (auto o : orders) cout << "Order " << o->getId() << "\n"; }   // logging hook
};
OrderManager* OrderManager::instance = nullptr;
```

### Strategy (payments)

```cpp
class PaymentStrategy {
public:
    virtual void pay(double amount) = 0;
    virtual ~PaymentStrategy() {}
};
class UPIPayment : public PaymentStrategy {
    string mobile;
public:
    UPIPayment(string m) : mobile(m) {}
    void pay(double amt) override { cout << "Paid ₹" << amt << " using UPI (" << mobile << ")\n"; }
};
class CreditCardPayment : public PaymentStrategy {
    string cardNo;
public:
    CreditCardPayment(string c) : cardNo(c) {}
    void pay(double amt) override { cout << "Paid ₹" << amt << " using Credit Card\n"; }
};
```

### Factory Method (order creation)

```cpp
class OrderFactory {
public:
    virtual Order* createOrder(User* user, Restaurant* rest, const vector<MenuItem>& items,
                               PaymentStrategy* pay, double total, const string& orderType) = 0;
    virtual ~OrderFactory() {}
};

class NowOrderFactory : public OrderFactory {
public:
    Order* createOrder(User* user, Restaurant* rest, const vector<MenuItem>& items,
                       PaymentStrategy* pay, double total, const string& orderType) override {
        Order* order = nullptr;
        if (orderType == "Delivery") {
            auto d = new DeliveryOrder(); d->setUserAddress(user->getAddress()); order = d;
        } else {
            auto p = new PickupOrder(); p->setRestaurantAddress(rest->getLocation()); order = p;
        }
        order->setUser(user); order->setRestaurant(rest); order->setItems(items);
        order->setPaymentStrategy(pay); order->setScheduled(TimeUtils::getCurrentTime());
        order->setTotal(total);
        return order;
    }
};
// ScheduledOrderFactory: same, but takes scheduleTime in ctor and uses it for setScheduled()
```

### Orchestrator: `Tomato`

```cpp
class Tomato {
    NotificationService* notificationService;
public:
    Tomato() { initializeRestaurants(); notificationService = new NotificationService(); }

    vector<Restaurant*> searchRestaurants(const string& loc) {
        return RestaurantManager::getInstance()->searchByLocation(loc);   // delegate
    }
    void selectRestaurant(User* user, Restaurant* r) { user->getCart()->setRestaurant(r); }

    void addToCart(User* user, const string& itemCode) {
        Restaurant* r = user->getCart()->getRestaurant();
        if (!r) { cout << "Please select a restaurant first\n"; return; }
        for (auto& item : r->getMenu())
            if (item.getCode() == itemCode) { user->getCart()->addItem(item); break; }
    }

    Order* checkoutNow(User* user, const string& orderType, PaymentStrategy* pay) {
        return checkout(user, orderType, pay, new NowOrderFactory());
    }
    Order* checkoutScheduled(User* user, const string& orderType, PaymentStrategy* pay, const string& time) {
        return checkout(user, orderType, pay, new ScheduledOrderFactory(time));
    }

    bool payForOrder(User* user, Order* order) {
        bool ok = order->processPayment();                      // delegate to order → strategy
        if (ok) {
            notificationService->notify(order);
            user->getCart()->clear();
        }
        return ok;
    }
private:
    Order* checkout(User* user, const string& type, PaymentStrategy* pay, OrderFactory* factory) {
        if (user->getCart()->isEmpty()) return nullptr;         // can't checkout empty cart
        Cart* cart = user->getCart();
        Order* order = factory->createOrder(user, cart->getRestaurant(), cart->getItems(),
                                            pay, cart->getTotalCost(), type);
        OrderManager::getInstance()->addOrder(order);
        return order;
    }
};
```

### `main.cpp` (simulating the happy flow)

```cpp
int main() {
    Tomato* tomato = new Tomato();
    User* user = new User(1001, "Aditya", "Delhi");

    auto restaurants = tomato->searchRestaurants("Delhi");
    if (restaurants.empty()) { cout << "No restaurants found\n"; return 0; }

    tomato->selectRestaurant(user, restaurants[0]);   // mimic UI selection
    tomato->addToCart(user, "C1");
    tomato->addToCart(user, "S1");

    Order* order = tomato->checkoutNow(user, "Delivery", new UPIPayment("9876543210"));
    tomato->payForOrder(user, order);
    // cleanup: delete objects
}
```

**Sample output (as shown in the video):** user active → restaurant found (Bikaner) → items added (Chole Bhature ₹120, Samosa ₹15; total ₹135) → paid via UPI → notification *"New Delivery Order Placed"* with order id, restaurant, items, price, scheduled time.

---

## 11. Design trade-offs

### Why `OrderFactory.createOrder()` takes *so many* params

| Approach | What it means | Principle effect |
|---|---|---|
| **Pass only `User` (+ payment + type)** | Factory digs into `user → cart → restaurant / items / total` | ❌ Breaks **Principle of Least Knowledge** (factory must know User's internals); ❌ tightly couples factory to `User` and `Cart` |
| **✅ Pass everything needed (video's choice)** | `Tomato` extracts values and hands them over | ✅ Factory stays a **dumb object**: it only knows *how to build an Order* |

> The same idea was applied to **total cost**: pass `totalCost` to the factory instead of letting it read the cart.
> Even so, `getAddress()` and `getLocation()` are still read inside the factory (could also be passed in).

### Tomato orchestrator: honest trade-off

| Good | Bad |
|---|---|
| ✅ **Single point of contact** for client | ❌ Breaks **SRP** (many responsibilities) |
| ✅ Client unaware of Cart, Order, Manager, etc. | ❌ Breaks **Principle of Least Knowledge** (knows too many objects) |
| ✅ Easy to explain, simple flow | ❌ Can become a "God class" as features grow |

> 📌 **Design principles are guidelines, not exact rules.** Sometimes you take a **trade-off**, and the key is to *explain it* to the interviewer.

### Why Order notification takes an `Order`

`NotificationService.notify(order)` reads user, restaurant, and items from the order. Notification doesn't need a separate `User` param (the order already has it). Practical balance: it's acceptable for it to know how to extract from `Order`.

---

## 12. Further extensions

```mermaid
mindmap
  root((Tomato extensions))
    Payment
      PaymentStrategyFactory
      Factory + Strategy combined
      Main no longer picks strategy
    Notification
      NotificationService interface
      PushNotification
      EmailNotification
      WhatsAppNotification
      Strategy pattern
    Architecture
      Drop Orchestrator
      Controller / API layer
      Service layer
      Spring Boot / Django style
      /search-restaurant?location=Delhi
    Business
      Delivery-agent side
      Order status tracking
      Persist orders in DB
```

| Extension | How |
|---|---|
| **PaymentStrategyFactory** | Factory decides which strategy (UPI / card / net banking) to pick, so `main` just passes it on. Combines Factory + Strategy |
| **Multiple notification channels** | `NotificationService` becomes an interface; `Push`, `Email`, `WhatsApp` implement `notifyUser()` |
| **Decentralized (no orchestrator)** | Split into **API/Controller layer** and **Service layer** (like Spring Boot/Django). e.g. `GET /search-restaurant/Delhi` → controller → `RestaurantManager` |
| **DB storage** | `OrderManager` handles fetch/store; models map to tables (store `cartId` instead of the object) |

---

## 13. Interview Q&A

**Q1. Why did you ask counter-questions before designing?**
To narrow scope. No one expects a full Zomato in an hour. The interviewer wants to see flow thinking, UML, clean OOP/design principles, and working code.

**Q2. Functional vs non-functional requirements?**
Functional = product/business logic (search, cart, checkout, pay, notify). Non-functional = scalability, multithreading, etc., not directly tied to business logic.

**Q3. Why bottom-up approach here?**
Create small objects (MenuItem, Restaurant...), relate them, then build bigger ones (Manager, Orchestrator). Linking small → big is easier in most LLD problems.

**Q4. Why is `Restaurant → MenuItem` composition, not aggregation?**
In our assumption, a menu item has no meaning without a restaurant. (Subjective. If the app lets users search *dishes* independently, aggregation could be argued. **State your assumption.**)

**Q5. Why are `RestaurantManager` and `OrderManager` Singletons?**
They maintain a list. Multiple instances would mean multiple divergent lists. We need **one shared list across the application**.

**Q6. Why have a Manager at all?**
It's the **single point of contact** for a model class. Clients talk to the manager, never directly to Restaurant/Order → **loose coupling**.

**Q7. Where and why did you use Strategy?**
For payments. `Order` holds a `PaymentStrategy` and calls `pay()`. It doesn't know if it's UPI, card, or net banking. A new method is a new subclass; nothing else changes.

**Q8. Where and why Factory Method?**
`OrderFactory` → `NowOrderFactory` / `ScheduledOrderFactory`. Each concrete factory creates concrete products (`DeliveryOrder`/`PickupOrder`). New order type/timing = new factory, minimal change.

**Q9. Why separate `OrderFactory` and `OrderManager`?**
**Separation of concerns:** factory *creates*, manager *manages* (store, list, fetch, DB later).

**Q10. Why no `RestaurantFactory`?**
No real benefit; there's one way to create a restaurant. Can be added later if scaling demands it.

**Q11. Why does `createOrder()` take so many parameters?**
To keep the factory a **dumb object** and respect the **Principle of Least Knowledge**. Otherwise, it'd need to know `User → Cart → Restaurant/Items`.

**Q12. Which principles does `Tomato` break?**
**SRP** (many responsibilities) and **Least Knowledge** (knows many objects). It's a **conscious trade-off** for a single point of contact.

**Q13. Alternative to the orchestrator?**
Layered architecture: **Controller/API layer** + **Service layer** (Spring Boot/Django style), one endpoint per operation.

**Q14. How would you add a new payment method?**
Create `NewPayment : PaymentStrategy`, override `pay()`. No client changes.

**Q15. How would you support both Delivery and Pickup?**
Abstract `Order` with `getType()`; `DeliveryOrder` (has `userAddress`) and `PickupOrder` (has `restaurantAddress`) override it.

**Q16. How do you support scheduled orders?**
`ScheduledOrderFactory` takes a schedule time, which becomes the order's `scheduled` field. Tomato exposes `checkoutScheduled`.

**Q17. Why a `TimeUtils` class?**
Utility methods used across the app (e.g. `getCurrentTime()`) live in a `utils` module for reuse.

**Q18. Why auto-increment IDs with `static nextId`?**
So no one enters IDs manually; each new object gets a unique id from the constructor.

**Q19. Is a model class mapped to DB?**
Yes, models map to tables. You'd store `cartId` instead of embedding the `Cart` object.

**Q20. What happens on checkout with an empty cart?**
`Tomato` checks `cart.isEmpty()` and refuses (returns null / throws).

---

## 14. Revision checklist

### Process
- [ ] Gather **functional** + **non-functional** requirements
- [ ] Ask counter-questions (order types, payment, notification, delivery agent, scheduling)
- [ ] Discuss the **happy flow** with the interviewer
- [ ] Draw **UML bottom-up**, then code
- [ ] Discuss **extensions & trade-offs** at the end

### Classes to remember (11)
- [ ] `MenuItem`, `Restaurant`, `User`, `Cart` (models)
- [ ] `RestaurantManager`, `OrderManager` (Singletons)
- [ ] `PaymentStrategy` + UPI / CreditCard / NetBanking (Strategy)
- [ ] `Order` (abstract) + `DeliveryOrder`, `PickupOrder`
- [ ] `OrderFactory` + `NowOrderFactory`, `ScheduledOrderFactory` (Factory Method)
- [ ] `NotificationService` (assumed 3rd party)
- [ ] `Tomato` (Orchestrator) + `TimeUtils` (util)

### Relationships to remember
- [ ] Restaurant ◆ MenuItem (composition)
- [ ] User ◆ Cart (composition, 1:1)
- [ ] RestaurantManager ◇ Restaurant, OrderManager ◇ Order (aggregation)
- [ ] Order ◁ Delivery/Pickup (inheritance)
- [ ] Factory ◁ Now/Scheduled; Strategy ◁ UPI/Card/NetBanking

### Talking points
- [ ] Why Singleton for managers
- [ ] Why Strategy for payment
- [ ] Why Factory for orders, and Factory vs Manager split
- [ ] Why `createOrder` takes many params (Least Knowledge)
- [ ] Admit **Tomato breaks SRP + Least Knowledge**: trade-off, with alternatives (API + service layers)
- [ ] Extensions: PaymentStrategyFactory, multi-channel notification strategy, DB persistence

---

*Notes from CampusX LLD Series: Design a Food Delivery App (Tomato).*

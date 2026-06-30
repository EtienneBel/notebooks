# The Software Development Landscape: A Complete Map of Architectures, Patterns, and Practices

> Every concept you encounter in real-world app development — what it is, why it exists, when to use it, how it works, its tradeoffs, common mistakes, and what it pairs with.

---

If you've spent any time in software development, you've probably felt the overwhelm. MVC, DDD, TDD, SOLID, Hexagonal Architecture, Clean Architecture, microservices, CQRS, event sourcing… The terms keep coming, and nobody agrees on how they relate to each other.

This article is the map I wish I had. It organizes every major concept into four levels of abstraction, and treats each one with the same depth: **what** it is, **why** it exists, **when** to use it, **how** it works, its **tradeoffs**, **common mistakes**, and what it **pairs with**.

These concepts are not competing alternatives. They operate at different zoom levels. You don't choose between DDD and TDD — you might use both simultaneously for completely different purposes.

```mermaid
mindmap
  root((Software Development))
    Strategic
      Architecture Styles
        Monolith
        Microservices
        Event-Driven
        Serverless
      Paradigms
        OOP
        Functional
        Reactive
      Principles
        SOLID
        DRY / KISS / YAGNI
        Separation of Concerns
    Structural
      Layering Styles
        MVC / MVP / MVVM
        Clean Architecture
        Hexagonal
        N-Tier
      Domain Modelling
        DDD
        Bounded Contexts
        Aggregates
      API and Integration
        REST / GraphQL / gRPC
        Message Queues
        BFF
    Tactical
      GoF Patterns
        Creational
        Structural
        Behavioral
      Data Patterns
        Repository
        CQRS
        Event Sourcing
      Wiring Patterns
        Dependency Injection
        Circuit Breaker
        Saga
    Practice
      Testing
        TDD / BDD / ATDD
        Testing Pyramid
      Delivery
        Agile / Scrum / Kanban
        CI/CD
        Trunk-Based Dev
      Engineering
        Code Review
        Refactoring
        Observability
```

---

## Overview: The Complete Landscape at a Glance

Before going deep, here is every concept covered in this article, grouped by level, with a one-line summary of what each one does. Use this as your orientation map — and as a reference to jump back to when you forget where something fits.

---

### Strategic Level — The Big Decisions

These are made before writing a single line of code. They are hard to reverse and affect everything that comes after.

**Architecture Styles** — the overall shape of the system:
| Concept | One-line summary |
|---|---|
| **Monolith** | One deployable unit. The right default. |
| **Modular monolith** | Monolith with enforced internal boundaries. Best of both worlds. |
| **Microservices** | Independent services per business capability. Use only at scale. |
| **Event-driven architecture** | Components communicate via events, not direct calls. Loose coupling. |
| **Serverless** | Deploy functions, not servers. Great for bursty workloads. |
| **SOA** | Enterprise predecessor to microservices, using a central service bus. |

**Programming Paradigms** — how you think about writing code:
| Concept | One-line summary |
|---|---|
| **Object-oriented (OOP)** | Organize code around objects that combine data and behavior. |
| **Functional (FP)** | Pure functions, immutable data, no side effects. Highly testable. |
| **Reactive** | Async data streams. React to events rather than polling. |
| **Procedural** | Sequential instructions. The oldest paradigm, still valid for scripts. |

**Principles** — universal rules applied everywhere:
| Concept | One-line summary |
|---|---|
| **SOLID** | Five OOP design rules (Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion). |
| **DRY** | Every piece of knowledge has one authoritative representation. |
| **KISS** | Prefer the simplest solution that works. |
| **YAGNI** | Don't implement things until you actually need them. |
| **Separation of Concerns** | Different responsibilities live in different parts of the system. |
| **Law of Demeter** | Only talk to your immediate neighbors — avoid long chains of calls. |

---

### Structural Level — How Code Is Organized Inside the App

Chosen per project. Defines the skeleton everything else hangs from.

**Layering Styles** — how the internal layers are arranged:
| Concept | One-line summary |
|---|---|
| **MVC** | Model (data/logic), View (UI), Controller (orchestration). The universal default. |
| **MVP** | Like MVC but the View is passive — the Presenter drives everything. Common in Android. |
| **MVVM** | View binds to a ViewModel that exposes data streams. Common in frontend frameworks. |
| **Clean Architecture** | Concentric rings — domain at center, dependencies point inward only. |
| **Hexagonal (Ports & Adapters)** | App core defines ports; adapters plug in from outside. Same idea as Clean, different metaphor. |
| **Onion Architecture** | Same idea as Clean/Hexagonal, Jeffrey Palermo's formulation. |
| **N-Tier / Layered** | Classic Presentation → Business Logic → Data Access stack. Simple, widely understood. |
| **Modular monolith** | Monolith divided into enforced modules — each owns its data and API. |

**Domain Modelling** — how the business problem is captured in code:
| Concept | One-line summary |
|---|---|
| **DDD — Ubiquitous Language** | Shared vocabulary between developers and domain experts, reflected in the code. |
| **DDD — Bounded Context** | A boundary within which one domain model applies. One model per context. |
| **DDD — Context Map** | Diagram showing how bounded contexts relate and integrate. |
| **DDD — Entity** | Object defined by identity, not attributes. Persists through state changes. |
| **DDD — Value Object** | Object defined entirely by its attributes. Immutable. No identity. |
| **DDD — Aggregate** | Cluster of entities/value objects with a root. The consistency boundary. |
| **DDD — Domain Event** | Something that happened in the domain. Past tense. Immutable fact. |
| **DDD — Repository** | Collection-like abstraction for storing and retrieving aggregates. |
| **DDD — Domain Service** | Business logic that doesn't belong to any single entity. |
| **DDD — Factory** | Encapsulates creation of complex aggregates or value objects. |

**API & Integration Styles** — how parts communicate:
| Concept | One-line summary |
|---|---|
| **REST** | HTTP resources + verbs + status codes. The universal default for APIs. |
| **GraphQL** | Client specifies exactly what data it needs. Solves over/under-fetching. |
| **gRPC** | Binary RPC over HTTP/2. Fast, typed, great for internal service communication. |
| **Message queues** | Async communication via broker (Kafka, RabbitMQ). Decouples producer from consumer. |
| **Event bus / pub-sub** | Many consumers react to the same event independently. |
| **BFF (Backend for Frontend)** | Dedicated backend per client type (web, mobile). Shapes data for each consumer. |

---

### Tactical Level — Specific Implementation Solutions

Chosen per feature or problem as you're writing code.

**GoF Design Patterns — Creational** (how objects are created):
| Pattern | One-line summary |
|---|---|
| **Factory Method** | Let subclasses decide which class to instantiate. |
| **Abstract Factory** | Create families of related objects without specifying concrete classes. |
| **Builder** | Construct complex objects step by step. |
| **Singleton** | Ensure only one instance exists. (Use with caution.) |
| **Prototype** | Create objects by cloning an existing one. |

**GoF Design Patterns — Structural** (how objects are composed):
| Pattern | One-line summary |
|---|---|
| **Adapter** | Make incompatible interfaces work together. |
| **Decorator** | Add behavior to an object dynamically by wrapping it. |
| **Facade** | Simplify a complex subsystem behind a single interface. |
| **Proxy** | Control access to another object (caching, auth, lazy init). |
| **Composite** | Treat individual objects and groups uniformly (tree structures). |
| **Bridge** | Separate abstraction from implementation so both can vary independently. |
| **Flyweight** | Share state across many fine-grained objects for efficiency. |

**GoF Design Patterns — Behavioral** (how objects communicate):
| Pattern | One-line summary |
|---|---|
| **Observer** | One-to-many notification when state changes. The basis of all event systems. |
| **Strategy** | Swap algorithms at runtime by encapsulating them behind an interface. |
| **Command** | Encapsulate a request as an object — enables undo, queuing, logging. |
| **Template Method** | Define the algorithm skeleton; let subclasses fill in the steps. |
| **Iterator** | Traverse a collection without exposing its internal structure. |
| **Chain of Responsibility** | Pass a request along a chain of handlers until one handles it. |
| **State** | Change behavior based on internal state — replaces switch statements. |
| **Mediator** | Centralize complex communication between many objects. |
| **Memento** | Capture and restore an object's state (undo/redo, snapshots). |
| **Visitor** | Add operations to objects without modifying them. |
| **Interpreter** | Define a grammar and interpret sentences in it (DSLs, parsers). |

**Data & State Patterns** (how data flows and persists):
| Concept | One-line summary |
|---|---|
| **Repository** | Collection-like abstraction over the database. Domain doesn't know about SQL. |
| **Unit of Work** | Track all changes in a transaction, flush once. Atomicity. |
| **CQRS** | Separate read model from write model. Optimize each independently. |
| **Event Sourcing** | Store state as a sequence of events, not a current snapshot. |
| **Active Record** | Object wraps a DB row and knows how to save itself. Simple but coupled. |
| **DAO** | Low-level data access object, one per table. The older cousin of Repository. |

**Wiring & Runtime Patterns** (how components connect and behave):
| Concept | One-line summary |
|---|---|
| **Dependency Injection (DI)** | Dependencies are provided from outside, not created internally. |
| **IoC Container** | Framework that manages the dependency graph automatically. |
| **Middleware pipeline** | Chain of functions processing a request — auth, logging, rate limiting. |
| **Circuit Breaker** | Stop calling a failing service; fail fast and prevent cascade. |
| **Retry + Backoff** | Automatically retry transient failures with increasing delays. |
| **Saga** | Manage distributed transactions via compensating actions. |
| **Actor Model** | Concurrency via message-passing actors with no shared state. |

---

### Practice Level — How Teams Work Day to Day

These cut across all three levels above. They're about people, process, and craft.

**Testing Methodologies:**
| Concept | One-line summary |
|---|---|
| **TDD** | Write a failing test first, then code to pass it. Red → Green → Refactor. |
| **BDD** | Specify behavior in Given/When/Then language business can read. |
| **ATDD** | Define acceptance criteria collaboratively before any code is written. |
| **Testing Pyramid** | Many unit tests, fewer integration tests, few E2E tests. |
| **Contract Testing** | Verify API contracts between services without full integration environments. |

**Delivery Methodologies:**
| Concept | One-line summary |
|---|---|
| **Agile** | Values and principles: short feedback loops, collaboration, responding to change. |
| **Scrum** | Agile framework: sprints, roles (PO, SM, team), ceremonies. |
| **Kanban** | Visual board, WIP limits, continuous flow. No fixed iterations. |
| **XP (Extreme Programming)** | Agile with strong engineering practices: TDD, pair programming, CI. |
| **Shape Up** | 6-week cycles, shaped problems, full team autonomy. Basecamp's model. |
| **Trunk-Based Development** | All code goes to main frequently. Always releasable. |
| **Feature Flags** | Deploy code hidden behind a flag. Decouple deployment from release. |

**Engineering Practices:**
| Concept | One-line summary |
|---|---|
| **Code Review** | Another developer reviews changes before merge. Catches bugs, spreads knowledge. |
| **Refactoring** | Improve internal structure without changing external behavior. Continuously. |
| **CI/CD** | Every commit triggers automated build + test. Every green commit is deployable. |
| **Infrastructure as Code (IaC)** | Manage servers, networks, databases through version-controlled code. |
| **Observability** | Understand your system via logs, metrics, and distributed traces. |
| **Pair Programming** | Two developers, one keyboard. Real-time review and knowledge sharing. |

---

### How They Relate

Three things worth internalizing before reading the detail sections:

**1. They answer different questions, not competing ones.**
Choosing DDD doesn't mean not using TDD. Using microservices doesn't mean not using MVC inside each service. They operate at different zoom levels simultaneously.

**2. Dependencies flow downward.**
Strategic choices constrain structural choices. Structural choices constrain tactical ones. If you pick microservices (strategic), your API style (structural) and your Saga pattern needs (tactical) follow. You can't pick CQRS meaningfully without first knowing your structural organization.

**3. Most apps only need a fraction of this.**
The universal baseline — MVC, REST, Repository, DI, CI/CD, tests, code review — covers 80% of what ships in production. Everything else is additive. Add complexity only when the simpler approach genuinely stops working.

---

## The Four Levels of Abstraction

Before diving into individual concepts, here's the organizing framework:

| Level | Question it answers | Changes how often |
|---|---|---|
| **Strategic** | What shape is the system? | Rarely — founding decisions |
| **Structural** | How is code organized inside the app? | Per project / major refactor |
| **Tactical** | What's the solution to this specific problem? | Per feature / sprint |
| **Practice** | How does the team work and ship? | Per team / culture |

```mermaid
graph TD
    S["Strategic<br/>Architecture · Paradigm · Principles<br/><i>Decided once, hard to reverse</i>"]
    ST["Structural<br/>Layering · Domain modelling · API design<br/><i>Decided per project</i>"]
    T["Tactical<br/>Design patterns · Data patterns · Wiring<br/><i>Decided per feature</i>"]
    P["Practice<br/>Testing · Delivery · Engineering habits<br/><i>Active every day</i>"]

    S -->|constrains| ST
    ST -->|constrains| T
    P -->|wraps around| S
    P -->|wraps around| ST
    P -->|wraps around| T

    style S fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style ST fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style T fill:#FAEEDA,stroke:#854F0B,color:#412402
    style P fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

> **Key insight:** Most confusion in software teams happens when people argue at the wrong level — debating a tactical pattern when the real disagreement is architectural, or vice versa.

---

# Part 1 — Strategic Level

*The big decisions made before writing a single line of code. Hard to reverse. Affect everything downstream.*

---

## Architecture Styles

```mermaid
graph LR
    subgraph Monolith["Monolith — one deployable unit"]
        UI1[UI] --> BL1[Business Logic] --> DB1[(Database)]
    end

    subgraph Microservices["Microservices — independent services"]
        GW[API Gateway] --> SvcA[Order Service]
        GW --> SvcB[Payment Service]
        GW --> SvcC[User Service]
        SvcA --> DBA[(Orders DB)]
        SvcB --> DBB[(Payments DB)]
        SvcC --> DBC[(Users DB)]
    end

    subgraph EDA["Event-Driven — via message broker"]
        Producer[Producer] --> Broker[[Message Broker]]
        Broker --> ConsA[Consumer A]
        Broker --> ConsB[Consumer B]
        Broker --> ConsC[Consumer C]
    end

    style Monolith fill:#E1F5EE,stroke:#0F6E56
    style Microservices fill:#EEEDFE,stroke:#534AB7
    style EDA fill:#FAEEDA,stroke:#854F0B
```

### Monolith

**What it is**
A single deployable unit where all components — UI, business logic, data access — run in the same process and are deployed together.

**Why it exists**
It's the natural starting point. No network overhead between components, simpler to develop and debug, one codebase to reason about.

**When to use it**
- Starting a new product (always start here)
- Small to medium teams (< ~15 engineers)
- When the domain is not yet well-understood
- When speed of iteration matters more than scale

**How it works**
All modules share the same process, memory, and database. Communication between modules is a function call, not a network request. Deployment means deploying the whole thing.

**Variants**
- *Modular monolith*: the codebase is divided into well-defined modules with enforced boundaries, but still deployed as one unit. Best of both worlds for most teams.
- *Majestic monolith*: DHH's term for a monolith that is well-structured, well-tested, and deliberately kept simple.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Simple to develop and debug | Scaling requires scaling the whole app |
| No distributed systems complexity | Large team coordination gets harder |
| Easy to refactor across modules | Long build/test cycles at scale |
| One deployment | Technology lock-in across modules |

**Common mistakes**
- Dismissing it as "legacy" — most successful products ran on a monolith for years (Shopify, Stack Overflow, Basecamp still do)
- Jumping to microservices before the domain is understood
- Not enforcing module boundaries, letting it become a "big ball of mud"

**Pairs with:** Modular architecture principles, DDD (to define module boundaries), CI/CD

---

### Microservices

**What it is**
An architecture where the system is broken into small, independently deployable services, each responsible for a specific business capability, communicating over the network.

**Why it exists**
To allow large teams to work independently, deploy separately, and scale individual parts of a system without affecting others.

**When to use it**
- Large organizations with multiple teams needing independent deployment
- When specific parts of the system have radically different scaling needs
- When you have well-understood domain boundaries (bounded contexts)
- When you already have a working monolith you're extracting from

**How it works**
Each service owns its own data store, exposes an API, and is deployed independently. Services communicate via REST, gRPC, or message queues. An API gateway often sits in front routing requests.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Independent deployment per service | Enormous operational complexity |
| Technology diversity per service | Network latency between services |
| Independent scaling | Distributed transactions are hard |
| Team autonomy | Debugging across services is painful |

**Common mistakes**
- Building microservices from day one (the distributed monolith trap)
- Making services too small ("nanoservices") — if two services always change together, they're one service
- Ignoring data consistency — each service owns its data, cross-service queries are hard
- Underestimating infrastructure: you now need service discovery, distributed tracing, circuit breakers, etc.

**The honest take**
Most apps that use microservices would have been simpler and faster as a well-structured modular monolith. Sam Newman, who wrote the book on microservices, explicitly warns against starting with them.

**Pairs with:** DDD (bounded contexts map to services), event-driven communication, CQRS, API gateway pattern, service mesh

---

### Event-Driven Architecture

**What it is**
Components communicate by producing and consuming events rather than calling each other directly. A producer emits "something happened"; consumers react independently.

**Why it exists**
To decouple producers from consumers. The order service doesn't need to know that email, inventory, and analytics all care about a new order — it just emits `OrderPlaced`.

**When to use it**
- When you need loose coupling between services
- When multiple systems need to react to the same thing
- When processing can be asynchronous (notifications, analytics, background jobs)
- When you need to integrate with external systems without tight coupling

**How it works**
A message broker (Kafka, RabbitMQ, AWS SQS/SNS) sits between producers and consumers. Producers publish events; consumers subscribe to topics. Processing is asynchronous.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Loose coupling | Hard to trace a request end-to-end |
| Easy to add new consumers | Eventual consistency, not immediate |
| Resilient — producers don't wait | Harder to test |
| Natural audit log | Message ordering and deduplication complexity |

**Common mistakes**
- Using events for everything, including synchronous request-response flows
- Not designing for idempotency (the same event processed twice should be safe)
- Ignoring event schema evolution — once consumers depend on an event shape, changing it is breaking
- No dead-letter queue for failed messages

**Pairs with:** Microservices, CQRS, Event Sourcing, message queues (Kafka, RabbitMQ)

---

### Serverless

**What it is**
You deploy functions, not servers. The cloud provider runs your code in response to triggers, scales automatically, and you pay only for execution time.

**Why it exists**
To eliminate server management, auto-scale instantly, and reduce cost for bursty or unpredictable workloads.

**When to use it**
- Event-driven processing (image resizing, webhook handlers, background jobs)
- APIs with variable traffic (spiky, not constant)
- Prototypes and MVPs (zero infrastructure setup)
- Scheduled tasks (cron jobs)

**How it works**
You write a function, deploy it to a provider (AWS Lambda, Vercel, Cloudflare Workers). It runs when triggered (HTTP request, queue message, schedule), scales to zero when idle.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Zero infrastructure management | Cold starts (latency on first invocation) |
| Scales to zero (low idle cost) | Hard to test locally |
| Auto-scales infinitely | Vendor lock-in |
| Pay per execution | Execution time limits |

**Common mistakes**
- Using serverless for long-running processes (there are execution time limits)
- Ignoring cold starts for latency-sensitive endpoints
- Making functions too large — they should do one thing
- Not handling idempotency for retried invocations

**Pairs with:** Event-driven architecture, API gateway, managed databases (DynamoDB, PlanetScale)

---

### SOA (Service-Oriented Architecture)

**What it is**
An enterprise predecessor to microservices. Services communicate via a central Enterprise Service Bus (ESB), often using SOAP/XML protocols.

**Why it exists**
Born in the 2000s to integrate large enterprise systems (ERP, CRM, legacy mainframes) that couldn't otherwise talk to each other.

**When to use it**
Mainly in large enterprises integrating legacy systems. New projects rarely choose SOA — microservices or event-driven architecture fill this role today.

**How it differs from microservices**
SOA typically uses a central ESB (creating a bottleneck and coupling point); microservices use "dumb pipes, smart endpoints". SOA services tend to be large; microservices tend to be small.

---

## Programming Paradigms

### Object-Oriented Programming (OOP)

**What it is**
Organizing code around objects — units that combine data (fields) and behavior (methods). Objects interact by sending messages to each other.

**Why it exists**
To model real-world entities naturally, encapsulate complexity, and make large codebases easier to reason about through abstraction and modularity.

**When to use it**
- Modeling complex domains with rich behavior (DDD pairs naturally)
- Building frameworks and libraries (extensibility through inheritance/interfaces)
- Most enterprise applications

**Core concepts**
- *Encapsulation*: hide internal state, expose only what's needed
- *Inheritance*: a class derives from another, reusing and extending behavior
- *Polymorphism*: the same interface, different implementations
- *Abstraction*: expose what matters, hide implementation detail

**Tradeoffs**
| Pros | Cons |
|---|---|
| Natural domain modeling | Inheritance hierarchies become fragile |
| Strong tooling support | Shared mutable state causes bugs |
| Great for large teams | Can lead to over-engineering |

**Common mistakes**
- Deep inheritance hierarchies (prefer composition over inheritance)
- Anemic domain model (objects that are just data bags — putting all logic in services)
- God objects (one class that does everything)

**Pairs with:** SOLID principles, Design Patterns (GoF), DDD

---

### Functional Programming (FP)

**What it is**
Organizing code around pure functions — functions with no side effects that always return the same output for the same input. Data is immutable.

**Why it exists**
To eliminate a huge class of bugs caused by shared mutable state. Pure functions are trivially testable, parallelizable, and composable.

**When to use it**
- Data transformation pipelines
- Concurrent/parallel systems (no shared state = no race conditions)
- Any time you want highly testable code
- Frontend state management (React's model is functional)

**Core concepts**
- *Pure functions*: same input → same output, no side effects
- *Immutability*: data is never changed, new values are created
- *First-class functions*: functions as values, passed as arguments
- *Higher-order functions*: map, filter, reduce
- *Function composition*: combining small functions into larger ones

**Tradeoffs**
| Pros | Cons |
|---|---|
| Highly testable | Learning curve |
| No shared state bugs | I/O and side effects need special handling |
| Easy to parallelize | Can be less intuitive for domain modeling |
| Composable | Performance overhead from immutability |

**Common mistakes**
- Trying to avoid all side effects (you can't — I/O is a side effect; the goal is to isolate them)
- Over-abstracting with category theory terms (monad, functor) before they're needed
- Ignoring FP concepts when using OOP languages — most modern languages support both

**Pairs with:** Immutable data structures, event sourcing, React/Redux state model

---

### Reactive Programming

**What it is**
Programming with asynchronous data streams. Instead of pulling data when you need it, you subscribe to streams and react when data arrives.

**Why it exists**
To handle inherently asynchronous systems (UI events, real-time data, network responses) without callback hell or complex state management.

**When to use it**
- Real-time UIs (live search, dashboards, notifications)
- Systems with multiple async data sources that need combining
- Event-driven backend processing

**How it works**
Everything is a stream (clicks, HTTP responses, timer ticks). You transform, filter, merge, and combine streams using operators. Libraries: RxJS, Reactor (Java), RxSwift.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Elegant async handling | Steep learning curve |
| Easy stream composition | Hard to debug (stack traces are useless) |
| Declarative | Overkill for simple async |

**Common mistakes**
- Using reactive for everything, including simple request-response
- Not managing subscriptions (memory leaks from unsubscribed streams)
- Nesting operators instead of composing flat chains

---

## Principles

### SOLID

```mermaid
graph TD
    S["S — Single Responsibility\nOne class, one reason to change"]
    O["O — Open / Closed\nOpen for extension, closed for modification"]
    L["L — Liskov Substitution\nSubtypes must honour the contract of their base type"]
    I["I — Interface Segregation\nMany focused interfaces beat one fat interface"]
    D["D — Dependency Inversion\nDepend on abstractions, not concretions"]

    S -->|prevents| GC["God classes\n(doing too much)"]
    O -->|prevents| BRK["Fragile changes\n(modifying working code)"]
    L -->|prevents| BUG["Surprise bugs\nfrom inheritance"]
    I -->|prevents| FAT["Forced implementation\nof unused methods"]
    D -->|prevents| LOCK["Technology lock-in\nand untestable code"]

    style S fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style O fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style L fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style I fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style D fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style GC fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    style BRK fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    style BUG fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    style FAT fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    style LOCK fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

Five principles for object-oriented design, coined by Robert C. Martin.

**S — Single Responsibility Principle**
*What:* A class should have only one reason to change — one job.
*Why:* Classes with multiple responsibilities become tangled. A change for one reason breaks something unrelated.
*Example:* A `UserService` that handles authentication, sends emails, and generates reports has three responsibilities. Split it.
*Mistake:* Interpreting "one responsibility" too literally — a class can have many methods as long as they serve one cohesive purpose.

**O — Open/Closed Principle**
*What:* Software entities should be open for extension but closed for modification.
*Why:* Modifying existing code risks breaking it. New behavior should come from adding new code, not changing existing code.
*How:* Use interfaces and abstractions. Add new payment methods by implementing a `PaymentProvider` interface — don't modify the existing switch statement.
*Mistake:* Over-applying it — not everything needs an abstraction. Apply when you've seen the variation point twice.

**L — Liskov Substitution Principle**
*What:* Subtypes must be substitutable for their base types without breaking the program.
*Why:* Inheritance that violates this creates bugs — you think you can use a `Square` where a `Rectangle` is expected, but `Square` breaks the rectangle's behavior.
*How:* Ask: if I replace this base class with a subclass, does every caller still work correctly?
*Mistake:* Assuming that "is-a" in English means Liskov-safe. A square is a rectangle geometrically, but not in code terms.

**I — Interface Segregation Principle**
*What:* Clients should not be forced to depend on interfaces they don't use.
*Why:* Fat interfaces create coupling — a class that only needs `read()` shouldn't have to implement `write()` and `delete()` too.
*How:* Split large interfaces into smaller, focused ones. Clients depend only on what they use.
*Mistake:* Creating one interface per class — that's too granular. Group by client need.

**D — Dependency Inversion Principle**
*What:* High-level modules should not depend on low-level modules. Both should depend on abstractions.
*Why:* If `OrderService` directly creates a `PostgresOrderRepository`, you can't test `OrderService` without a database, and you can't swap databases.
*How:* Define an `OrderRepository` interface. `OrderService` depends on the interface. `PostgresOrderRepository` implements it. Inject the concrete via DI.
*Mistake:* Confusing this with "never use concrete classes" — you still use them, just not in the high-level module directly.

---

### DRY — Don't Repeat Yourself

**What it is**
Every piece of knowledge should have a single, authoritative representation in the system.

**Why it exists**
Duplication means that when something changes, you have to change it in multiple places — and you'll miss one.

**Important nuance**
DRY is about *knowledge*, not *code*. Two pieces of code that look similar but represent different business concepts should NOT be merged just to reduce lines — that creates false coupling. Ask: "if this business rule changes, would both pieces change together?" If no, they're not duplicates.

**Common mistakes**
- Premature DRY: abstracting too early before you understand the pattern ("Rule of Three" — wait until you've seen it three times)
- DRYing up code that looks the same but represents different concepts (coincidental duplication)

---

### KISS — Keep It Simple, Stupid

**What it is**
Prefer the simplest solution that works. Avoid unnecessary complexity.

**Why it exists**
Complex systems are harder to understand, debug, change, and hand off. Most of the time the simpler solution is also the correct one.

**In practice**
Before adding a pattern, abstraction, or framework: ask if a straightforward function or class would solve it just as well. Usually it would.

**Common mistakes**
- Confusing simple with easy — sometimes the simple solution requires more upfront thinking
- Using complexity as a signal of sophistication

---

### YAGNI — You Aren't Gonna Need It

**What it is**
Don't implement features or abstractions until you actually need them.

**Why it exists**
Speculative features cost time to build, add complexity, and often end up unused or wrong because requirements change.

**In practice**
Don't add a plugin system because "we might need plugins someday." Don't add a caching layer before you've measured a performance problem. Don't abstract until you've seen the variation twice.

**Common mistakes**
- Confusing with "never think ahead" — YAGNI is about implementation, not about thinking. Think ahead, implement just what's needed now.
- Over-applying to infrastructure (some things are genuinely hard to add later — security, multi-tenancy)

---

### Separation of Concerns

**What it is**
Different concerns (responsibilities, aspects of behavior) should live in different parts of the system and not be mixed.

**Why it exists**
When concerns are mixed, changes to one affect the other. Database logic mixed with business logic means a schema change could break business rules.

**In practice**
This principle underlies MVC (UI separated from logic from data), Hexagonal Architecture (domain separated from infrastructure), and CSS/HTML/JS separation in frontend.

**Common mistakes**
- Separating concerns by technical layer only (all DTOs in one folder) rather than by feature/domain

---

### Law of Demeter (Principle of Least Knowledge)

**What it is**
A method should only talk to its immediate neighbors — not to strangers reached through a chain of calls.

**Why it exists**
`order.getCustomer().getAddress().getCity()` couples your code to the internal structure of Order, Customer, and Address. Change any of them and this breaks.

**In practice**
If you find yourself writing long chains of dot notation to reach data, it's a sign the data should be exposed more directly, or the method should be moved closer to where the data lives.

**Common mistakes**
- Applying it so strictly that you create "forwarding methods" everywhere — that's just moving the problem

---

# Part 2 — Structural Level

*How code is organized inside the app. Chosen per project, sometimes per module.*

---

## Layering Styles

### MVC — Model-View-Controller

```mermaid
sequenceDiagram
    actor User
    participant Controller
    participant Model
    participant View

    User->>Controller: HTTP request
    Controller->>Model: fetch / mutate data
    Model-->>Controller: domain data
    Controller->>View: pass data
    View-->>User: rendered HTML / JSON
```

**What it is**
A structural pattern dividing an application into three interconnected roles: Model (data and business logic), View (presentation), and Controller (input handling and orchestration).

**Why it exists**
To separate the concerns of displaying data, reacting to user input, and managing business rules. Invented at Xerox PARC in the 1970s for Smalltalk GUI applications.

**When to use it**
- Web applications (it's the default in most frameworks)
- Any app with a clear separation between UI and business logic
- When your team is familiar with it (which they almost certainly are)

**How it works**
1. User sends an HTTP request → **Controller** receives it
2. Controller calls the **Model** to fetch or modify data
3. Model returns data to Controller
4. Controller passes data to the **View**
5. View renders HTML and sends it back to the user

**Variants**
- *MVP (Model-View-Presenter)*: View is passive, Presenter handles all UI logic. Common in Android.
- *MVVM (Model-View-ViewModel)*: ViewModel exposes data streams the View binds to. Common in frontend (Angular, Vue, WPF).
- *MVC in APIs*: Views become serializers/response formatters. Controllers return JSON, not HTML.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Universal — every developer knows it | Fat controllers as apps grow |
| Framework support everywhere | Views can leak business logic |
| Clear separation of UI and logic | Model can become anemic (logic in controllers) |

**Common mistakes**
- Fat controllers: business logic creeping into controllers instead of the Model
- Anemic models: Model is just a data class, all logic is in the Controller
- Fat views: business logic in templates
- Not distinguishing between the domain Model and the ORM Model

**Pairs with:** Repository pattern (for the Model layer), DI, service layer pattern

---

### Clean Architecture

```mermaid
graph TD
    subgraph outer["Frameworks and Drivers (outermost)"]
        subgraph adapters["Interface Adapters"]
            subgraph usecases["Use Cases"]
                subgraph domain["Entities — Domain (innermost)"]
                    E[Business Rules<br/>Enterprise Logic]
                end
                UC[Application<br/>Use Cases]
            end
            CTRL[Controllers]
            PRES[Presenters]
            GW[Gateways]
        end
        DB[(Database)]
        WEB[Web Framework]
        UI[UI]
    end

    CTRL --> UC
    UC --> E
    GW --> UC
    DB -.->|implements| GW
    WEB -.->|implements| CTRL
    UI -.->|implements| PRES

    style domain fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style usecases fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style adapters fill:#FAEEDA,stroke:#854F0B,color:#412402
    style outer fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

> **The Dependency Rule:** source code dependencies can only point inward. Nothing in an inner ring can know anything about an outer ring.

**What it is**
A set of concentric rings where the innermost ring is the domain (enterprise business rules), surrounded by use cases (application business rules), surrounded by interface adapters (controllers, presenters, gateways), surrounded by frameworks and drivers (the outermost ring).

**Why it exists**
Robert C. Martin synthesized Hexagonal Architecture, Onion Architecture, and other similar ideas into one coherent model. The goal: make your system independent of frameworks, databases, and UIs. Those are details — the business rules are what matter.

**When to use it**
- Applications with complex business logic that need to survive infrastructure changes
- Systems that need to be highly testable
- Long-lived applications that will outlast their frameworks
- When the domain is more valuable than the technology stack

**How it works**
The **Dependency Rule**: source code dependencies can only point inward. Nothing in an inner ring can know anything about an outer ring.

- *Entities*: enterprise-wide business rules (pure domain objects — no framework dependencies)
- *Use Cases*: application-specific business rules — orchestrate entities to fulfill a use case
- *Interface Adapters*: convert data from the format most convenient for use cases to the format most convenient for external agencies (controllers, presenters, gateways)
- *Frameworks & Drivers*: the outermost layer — databases, web frameworks, UI frameworks

**In practice**
```
src/
  domain/          ← entities, value objects, domain events
  application/     ← use cases, ports (interfaces)
  infrastructure/  ← adapters: database, HTTP, email, etc.
  presentation/    ← controllers, serializers
```

**Tradeoffs**
| Pros | Cons |
|---|---|
| Highly testable (no framework needed for domain tests) | More files, more boilerplate |
| Framework-independent domain | Steeper learning curve |
| Database-swappable | Overkill for simple CRUD apps |
| Survives major refactors | Initial setup takes longer |

**Common mistakes**
- Putting framework annotations in the domain layer (JPA `@Entity` on a domain object, for example)
- Skipping the use case layer and calling repositories directly from controllers
- Adding layers for their own sake without understanding their purpose
- Applying it to a 3-table CRUD app

**Pairs with:** DDD (entities and value objects map directly), Dependency Injection, Repository pattern, Hexagonal Architecture (they're siblings)

---

### Hexagonal Architecture (Ports and Adapters)

```mermaid
graph LR
    subgraph outside_left["Driving side (primary adapters)"]
        HTTP[HTTP Controller]
        CLI[CLI]
        TEST[Test Suite]
    end

    subgraph hex["Application Core"]
        PP["Primary Port<br/>(interface)"]
        APP[Domain +<br/>Use Cases]
        SP["Secondary Port<br/>(interface)"]
    end

    subgraph outside_right["Driven side (secondary adapters)"]
        PG[(PostgreSQL<br/>Adapter)]
        EMAIL[Email<br/>Adapter]
        CACHE[Redis<br/>Adapter]
    end

    HTTP --> PP
    CLI  --> PP
    TEST --> PP
    PP   --> APP
    APP  --> SP
    SP -.->|implements| PG
    SP -.->|implements| EMAIL
    SP -.->|implements| CACHE

    style hex fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style outside_left fill:#EEEDFE,stroke:#534AB7
    style outside_right fill:#FAEEDA,stroke:#854F0B
```

**What it is**
The application core (domain + use cases) sits in the center, surrounded by *ports* (interfaces it defines) and *adapters* (implementations that plug into those ports). Coined by Alistair Cockburn.

**Why it exists**
To allow the application to be driven equally by users, automated tests, or other programs, and to be developed and tested in isolation from the eventual devices (databases, UIs, external systems) it will use.

**When to use it**
Same as Clean Architecture — they solve the same problem. Use Hexagonal when you prefer its spatial metaphor (inside vs. outside) over Clean Architecture's ring metaphor.

**How it works**
- *Primary ports* (driving side): interfaces the application exposes to the outside world — `OrderService` interface a controller calls
- *Secondary ports* (driven side): interfaces the application defines for external dependencies — `OrderRepository` interface
- *Adapters*: concrete implementations of ports — `HttpOrderController`, `PostgresOrderRepository`
- The application core depends only on ports, never on adapters

**The key insight**
Your domain and use cases don't know whether they're being called by a web request, a CLI, a test, or a message queue. They just implement the port.

**Tradeoffs**
Same as Clean Architecture — they're the same idea, different metaphors.

**Common mistakes**
- Putting ports in the wrong layer (ports belong to whoever defines the contract — primary ports belong to the app, secondary ports belong to the app too, adapters belong to the outside)
- Creating adapters that do business logic

**Pairs with:** Clean Architecture, DDD, Dependency Injection

---

### Onion Architecture

```mermaid
graph TD
    subgraph infra["Infrastructure (outermost)"]
        subgraph appsvc["Application Services"]
            subgraph domsvc["Domain Services"]
                subgraph dommodel["Domain Model (innermost)"]
                    ENT[Entities\nValue Objects]
                end
                DS[Domain Services\nRepositories interfaces]
            end
            AS[Application Services\nUse case orchestration]
        end
        INF[Infrastructure\nDB · Email · HTTP · UI]
    end

    style dommodel fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style domsvc fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style appsvc fill:#FAEEDA,stroke:#854F0B,color:#412402
    style infra fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

**What it is**
Proposed by Jeffrey Palermo. Another variation of the same core idea as Clean/Hexagonal. Domain model in the center, surrounded by domain services, then application services, then infrastructure at the edge.

**How it differs**
Onion Architecture explicitly places the domain model (entities) and domain services in the innermost rings, before application services. Clean Architecture calls the innermost ring "Entities" and the next "Use Cases." Hexagonal uses the in/out metaphor. They're all the same principle.

---

### N-Tier / Layered Architecture

```mermaid
graph TD
    P["Presentation Layer\nControllers · Views · Serializers"]
    B["Business Logic Layer\nServices · Domain Rules · Validation"]
    D["Data Access Layer\nRepositories · ORM · SQL"]
    DB[("Database")]

    P -->|calls| B
    B -->|calls| D
    D -->|queries| DB

    P -.->|cannot skip to| D
    P -.->|cannot skip to| DB

    style P fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style B fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style D fill:#FAEEDA,stroke:#854F0B,color:#412402
    style DB fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

**What it is**
The classic three-layer (or four-layer) architecture: Presentation → Business Logic → Data Access (→ Database). Each layer only talks to the one directly below it.

**Why it exists**
It was the dominant pattern for enterprise apps throughout the 2000s and 2010s. Simple, easy to explain, widely understood.

**When to use it**
Still valid for many applications, especially when Clean/Hexagonal is overkill. A good choice for straightforward CRUD-heavy applications.

**How it differs from Clean Architecture**
In classic layered architecture, dependencies flow top-down: Presentation depends on BLL, BLL depends on DAL. This means business logic depends on the database. Clean Architecture inverts this — business logic defines what it needs (via interfaces); infrastructure implements those interfaces.

**Common mistakes**
- Logic leaking between layers (SQL in the presentation layer, business rules in the data layer)
- Adding more layers than needed ("lasagna architecture")

---

### Modular Monolith

```mermaid
graph TD
    subgraph deploy["Single Deployable Unit"]
        subgraph orders["Orders Module"]
            O_API[Orders API]
            O_SVC[Orders Service]
            O_DB[(Orders DB schema)]
        end
        subgraph payments["Payments Module"]
            P_API[Payments API]
            P_SVC[Payments Service]
            P_DB[(Payments DB schema)]
        end
        subgraph users["Users Module"]
            U_API[Users API]
            U_SVC[Users Service]
            U_DB[(Users DB schema)]
        end
        O_SVC -->|event / public interface only| P_API
        O_SVC -->|event / public interface only| U_API
    end

    style orders fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style payments fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style users fill:#FAEEDA,stroke:#854F0B,color:#412402
```

**What it is**
A monolith where the codebase is structured into well-defined, loosely coupled modules with enforced boundaries — but deployed as a single unit.

**Why it exists**
The best of both worlds: the simplicity of a monolith with the organizational clarity of microservices. You can later extract modules into services if needed.

**When to use it**
- When a monolith is the right deployment model but microservices-style organization makes sense
- As the step between "unstructured monolith" and "microservices"
- As a deliberate long-term architecture for teams that don't need microservices

**How it works**
Modules are enforced through access modifiers, package structure, or tooling (ArchUnit, NestJS modules, Rails engines). Each module owns its own data — they don't share database tables.

**Common mistakes**
- Modules that share database tables (they're not really modules then)
- Modules that call each other freely (defeats the purpose)

---

## Domain Modelling

### Domain-Driven Design (DDD)

```mermaid
graph TD
    subgraph BC1["Bounded Context: Sales"]
        UL1[Ubiquitous Language:<br/>Order, Customer, Discount]
        subgraph AGG1["Order Aggregate"]
            AR1["Order (Root Entity)"]
            LI["OrderLine (Entity)"]
            PR["Price (Value Object)"]
        end
        DS1[Order Domain Service]
        DE1[OrderPlaced Event]
        REP1[OrderRepository]
    end

    subgraph BC2["Bounded Context: Fulfillment"]
        UL2[Ubiquitous Language:<br/>Shipment, Package, Route]
        subgraph AGG2["Shipment Aggregate"]
            AR2["Shipment (Root Entity)"]
        end
        DE2[ShipmentCreated Event]
    end

    AR1 --> LI
    AR1 --> PR
    AR1 --> DS1
    AR1 -->|emits| DE1
    REP1 -.->|stores| AR1
    DE1 -->|triggers| BC2

    style BC1 fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style BC2 fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style AGG1 fill:#CECBF6,stroke:#534AB7
    style AGG2 fill:#9FE1CB,stroke:#0F6E56
```

**What it is**
A software development approach, pioneered by Eric Evans in his 2003 book, built around modeling the business domain. It's both a set of strategic tools (for large-scale design) and tactical building blocks (for code-level modeling).

**Why it exists**
Most software complexity comes from the domain — the business rules, not the technology. DDD says: invest in deeply understanding the domain and make your code reflect that understanding.

**When to use it**
- Complex domains with intricate, changing business rules
- When close collaboration with domain experts is possible
- Long-lived applications that need to evolve with the business
- **Not for:** simple CRUD apps, short-lived projects, or domains where the problem is solved by off-the-shelf software

**Core strategic concepts**

*Ubiquitous Language*
A shared vocabulary between developers and domain experts, used consistently in conversations, documentation, and code. If the business calls it an "invoice," your class is called `Invoice`, not `BillingDocument`.

*Bounded Context*
A boundary within which a particular domain model applies. The same word can mean different things in different contexts — "Order" in the sales context and "Order" in the fulfillment context are different objects with different behaviors. Each bounded context has its own model, its own ubiquitous language, its own codebase.

*Context Map*
A diagram showing how bounded contexts relate and integrate. Defines relationships: Shared Kernel, Customer-Supplier, Conformist, Anti-Corruption Layer, Open Host Service, etc.

**Core tactical building blocks**

*Entity*
An object defined by its identity, not its attributes. Two customers with the same name are still different customers. Identity persists through state changes.
```
Customer(id=42, name="Alice") ≠ Customer(id=99, name="Alice")
```

*Value Object*
An object defined entirely by its attributes, with no identity. Two money objects with the same amount and currency are identical. Value objects are immutable.
```
Money(100, "USD") == Money(100, "USD")
```

*Aggregate*
A cluster of entities and value objects treated as a single unit for data changes. Has a root entity (the Aggregate Root) through which all external access goes. Enforces consistency boundaries.

*Domain Event*
Something that happened in the domain that domain experts care about. `OrderPlaced`, `PaymentFailed`, `InventoryReserved`. Past tense. Immutable fact.

*Repository*
An abstraction for accessing aggregates. Looks like a collection — you `find`, `save`, `delete` aggregates. Hides all persistence details.

*Domain Service*
Business logic that doesn't naturally belong to an entity or value object. `TransferService.transfer(from, to, amount)` — the transfer logic doesn't belong to either account.

*Factory*
Creates complex aggregates or value objects, encapsulating the creation logic.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Code mirrors the business | High upfront investment |
| Ubiquitous language reduces miscommunication | Requires access to domain experts |
| Scales well with complexity | Overkill for simple domains |
| Natural fit with Clean/Hexagonal | Learning curve for developers |

**Common mistakes**
- Applying DDD to every project (CRUD apps don't need it)
- Anemic domain model: entities are just data bags, all logic in services
- Sharing a domain model across bounded contexts
- Skipping the strategic layer and jumping straight to tactical patterns

**Pairs with:** Clean/Hexagonal Architecture (structure), CQRS (read/write separation), Event Sourcing (state via events), Event-Driven Architecture (domain events)

---

### Anemic Domain Model

**What it is**
A domain model where objects contain only data (fields and getters/setters) but no business logic. All the actual behaviour lives in separate service classes. The term was coined by Martin Fowler, who called it an anti-pattern.

```mermaid
graph LR
    subgraph anemic["Anemic Domain Model (anti-pattern)"]
        OA["Order\n─────────────\nid\ncustomerId\nitems\nstatus\n─────────────\ngetId()\ngetStatus()\nsetStatus()"]
        SA["OrderService\n─────────────\nconfirmOrder()\ncancelOrder()\ncalculateTotal()\napplyDiscount()\nvalidateItems()"]
        SA -->|manipulates| OA
    end

    subgraph rich["Rich Domain Model (correct)"]
        OR["Order\n─────────────\nid\ncustomerId\nitems\nstatus\n─────────────\nconfirm()\ncancel()\ncalculateTotal()\napplyDiscount()\nvalidateItems()"]
        SR["OrderService\n─────────────\nplaceOrder()\n(orchestration only)"]
        SR -->|orchestrates| OR
    end

    style anemic fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    style rich fill:#E1F5EE,stroke:#0F6E56,color:#04342C
```

**Why it happens**
It's the path of least resistance. Developers coming from procedural or transaction-script backgrounds naturally put logic in services. ORMs encourage it too — when your `Order` class is generated by an ORM, adding business methods to it feels wrong. So the entity becomes a data container and the service balloons.

It also happens when teams adopt DDD vocabulary (entities, repositories, services) without adopting the mindset — they rename their existing classes without changing the design.

**Why it's a problem**
- Business rules are scattered across service classes instead of living with the data they govern
- The domain model no longer protects its own invariants — an `Order` can be put into an invalid state by anyone calling `setStatus()` directly
- Services become procedural scripts disguised as objects — hard to test, hard to understand, hard to extend
- You lose the primary benefit of OOP: encapsulation
- Fowler describes it as getting "the worst of both worlds" — the overhead of OOP without its benefits

**How to recognise it**
```
// Anemic — the object is just data
order.setStatus("CONFIRMED");

// Rich — the object owns its behaviour and enforces invariants
order.confirm(); // throws if already cancelled, validates items internally
```

If your entities have only getters/setters and your service methods read like a list of steps operating on those fields, you have an anemic model.

**How to fix it**
Move behaviour back into the entity where it belongs. Ask: *"Who knows the most about this data?"* That's where the method should live.

- `order.confirm()` instead of `orderService.confirmOrder(order)`
- `order.applyDiscount(discount)` instead of `orderService.applyDiscount(order, discount)`
- `order.calculateTotal()` instead of `orderService.calculateTotal(order)`

The service layer should contain *orchestration* — coordinating between aggregates, calling repositories, publishing events — not business logic.

**The nuance**
Not every method belongs on the entity. Domain Services exist precisely for logic that spans multiple aggregates or requires external input. `TransferService.transfer(from, to, amount)` makes sense as a service because the transfer doesn't belong to either account alone. The mistake is putting logic that *does* belong on the entity into a service instead.

**Tradeoffs**
| Pros of anemic (why people do it) | Cons (why Fowler calls it anti-pattern) |
|---|---|
| Easy to start — feels natural | No encapsulation — invariants unprotected |
| Simple to read line by line | Logic scattered across many service classes |
| ORM-friendly | Hard to test business rules in isolation |
| Familiar to procedural thinkers | Grows into an unmaintainable service layer |

**Common mistakes**
- Confusing Domain Services with anemic services — a Domain Service handles cross-aggregate logic; an anemic service handles logic that should be on the entity
- Adding a single method to an entity and calling it a "rich model" — it needs to consistently own all its invariants
- Believing that thin entities are a sign of good separation of concerns (they're not — they're a sign of misplaced logic)

**Pairs with:** DDD tactical patterns (the fix), SOLID — Single Responsibility (often misapplied to justify anemic models)

---

```mermaid
graph TD
    subgraph REST["REST — resource-based"]
        R_C[Client] -->|"GET /orders/42"| R_S[Server]
        R_S -->|"200 OK + full order"| R_C
    end

    subgraph GQL["GraphQL — query-based"]
        G_C[Client] -->|"query { order(id:42) { id, total } }"| G_S[Server]
        G_S -->|"{ id, total } only"| G_C
    end

    subgraph GRPC["gRPC — binary RPC"]
        P_C[Client] -->|"GetOrder(id=42) via HTTP/2 + protobuf"| P_S[Server]
        P_S -->|binary response| P_C
    end

    subgraph MQ["Message Queue — async"]
        MQ_P[Producer] -->|OrderPlaced event| BRK[[Broker]]
        BRK --> MQ_C1[Consumer A]
        BRK --> MQ_C2[Consumer B]
    end

    style REST fill:#E1F5EE,stroke:#0F6E56
    style GQL fill:#EEEDFE,stroke:#534AB7
    style GRPC fill:#FAEEDA,stroke:#854F0B
    style MQ fill:#FAECE7,stroke:#993C1D
```

### REST

**What it is**
Representational State Transfer — an architectural style for distributed hypermedia systems. In practice: HTTP APIs that use resources (URLs), HTTP verbs (GET, POST, PUT, DELETE), and status codes to communicate.

**Why it exists**
Roy Fielding defined it in his 2000 dissertation. It leverages HTTP's existing infrastructure (caching, proxies, CDNs) and is stateless — each request contains all information needed.

**When to use it**
- Public APIs (familiarity and tooling are unmatched)
- CRUD-heavy services
- When browser clients need to interact directly
- When simplicity matters more than performance

**How it works**
- Resources identified by URLs: `/orders/42`
- Verbs define the operation: `GET` (read), `POST` (create), `PUT`/`PATCH` (update), `DELETE` (delete)
- Status codes communicate result: `200 OK`, `201 Created`, `404 Not Found`, `422 Unprocessable Entity`
- Stateless: no session state on server between requests

**Tradeoffs**
| Pros | Cons |
|---|---|
| Universal understanding | Over-fetching/under-fetching data |
| Excellent tooling | Multiple round trips for related data |
| Cacheable | Versioning is painful |
| Stateless = scalable | Not ideal for real-time |

**Common mistakes**
- Treating REST as RPC (`/getOrder`, `/createOrder` — those are not resources)
- Ignoring HTTP semantics (using POST for everything, ignoring status codes)
- Not versioning (`/v1/orders`)
- Inconsistent naming (`/orders` vs `/getOrders` vs `/order`)

---

### GraphQL

**What it is**
A query language for APIs where clients specify exactly what data they need. One endpoint, flexible queries.

**Why it exists**
Facebook built it to solve REST's over-fetching/under-fetching problem for mobile apps with bandwidth constraints and complex UIs needing data from many sources.

**When to use it**
- Complex frontends needing flexible data fetching
- Mobile apps (bandwidth-sensitive)
- Aggregating multiple backend services into one API
- When different clients need different shapes of the same data

**How it works**
Client sends a query describing exactly what fields it needs. Server validates against a schema and returns only that data. Mutations for writes. Subscriptions for real-time.

**Tradeoffs**
| Pros | Cons |
|---|---|
| No over/under-fetching | Complex caching (no URL to cache) |
| Strongly typed schema | N+1 query problem (requires DataLoader) |
| Great for complex UIs | Overkill for simple APIs |
| Self-documenting | Harder to debug than REST |

**Common mistakes**
- Using it for simple CRUD (REST is easier)
- Ignoring N+1 queries (each list item triggering a separate DB query)
- Exposing the database schema directly as the GraphQL schema — GraphQL schema should reflect the domain

---

### gRPC

**What it is**
A high-performance RPC (Remote Procedure Call) framework using Protocol Buffers for serialization and HTTP/2 for transport.

**Why it exists**
For high-performance, low-latency service-to-service communication — especially in microservices. Protocol Buffers are much smaller and faster than JSON.

**When to use it**
- Internal service-to-service communication (microservices)
- When performance and low latency matter
- Polyglot environments (code generation in every language)
- Streaming scenarios (bidirectional streaming)

**Tradeoffs**
| Pros | Cons |
|---|---|
| Very fast (binary protocol) | Not human-readable |
| Streaming support | Not browser-native without a proxy |
| Strong typing via .proto files | Schema changes require coordination |

---

### Message Queues and Event Buses

**What it is**
Infrastructure for asynchronous communication between services. A producer puts a message on a queue; a consumer picks it up and processes it independently.

**Why it exists**
To decouple services in time — the producer doesn't wait for the consumer. Handles load spikes by buffering work. Enables retry on failure.

**When to use it**
- Background processing (email, notifications, report generation)
- Workload distribution across multiple workers
- Integrating services that have different availability/reliability requirements
- Event-driven architectures

**Key technologies**
- *RabbitMQ*: traditional message broker, routing rules, acknowledgments
- *Kafka*: distributed event log, high throughput, message replay, consumer groups
- *AWS SQS/SNS*: managed queues and pub/sub

**Tradeoffs**
| Pros | Cons |
|---|---|
| Decouples services | Eventual consistency |
| Handles load spikes | Harder to debug |
| Retry on failure | Ordering guarantees are complex |
| Enables async workflows | Operational overhead |

**Common mistakes**
- Not handling idempotency (messages can be delivered more than once)
- No dead-letter queue for failed messages
- Using queues for synchronous request-response (adds latency with no benefit)

---

### BFF — Backend for Frontend

**What it is**
A dedicated backend service per frontend type (web, mobile, third-party). Each BFF aggregates and shapes data specifically for its client.

**Why it exists**
Different frontends have different data needs. A mobile app needs lighter payloads than a web app. A BFF prevents the main API from being pulled in multiple directions by different client requirements.

**When to use it**
- Multiple frontends with substantially different data needs
- When mobile clients need significantly different payloads than web clients
- When you want to isolate frontend teams' ability to evolve their API independently

---

# Part 3 — Tactical Level

*Specific implementation-level solutions. Chosen per feature or problem.*

---

## GoF Design Patterns

```mermaid
mindmap
  root((GoF Patterns))
    Creational
      Factory Method
      Abstract Factory
      Builder
      Singleton
      Prototype
    Structural
      Adapter
      Decorator
      Facade
      Proxy
      Composite
      Bridge
      Flyweight
    Behavioral
      Observer
      Strategy
      Command
      Template Method
      Iterator
      Chain of Responsibility
      State
      Mediator
      Memento
      Visitor
      Interpreter
```

The 23 patterns from "Design Patterns: Elements of Reusable Object-Oriented Software" (1994). Grouped into three families.

### Creational Patterns

**Factory Method**
*What:* Defines an interface for creating an object, but lets subclasses decide which class to instantiate.
*When:* When you don't know ahead of time what class you need to instantiate, or when subclasses should control creation.
*How:* A `NotificationFactory.create(type)` returns `EmailNotification`, `SMSNotification`, or `PushNotification` based on type — the caller doesn't know which.
*Mistake:* Using it when a simple constructor or if-statement suffices.

**Abstract Factory**
*What:* Creates families of related objects without specifying concrete classes.
*When:* When the system needs to be independent of how its products are created — e.g., a UI toolkit that can render different OS themes.
*Mistake:* Overusing it — it adds complexity. Use when you genuinely have families of related objects.

**Builder**
*What:* Separates the construction of a complex object from its representation, allowing the same construction process to create different representations.
*When:* When constructing an object requires many steps, optional parameters, or multiple valid configurations.
*How:* `new QueryBuilder().select("name").from("users").where("active = true").limit(10).build()`
*Mistake:* Using it for objects with 2-3 parameters — a constructor is fine.

**Singleton**
*What:* Ensures a class has only one instance and provides a global access point.
*When:* Configuration, connection pools, loggers — things where exactly one instance makes sense.
*Mistake:* Overusing it. Singletons are essentially global state, making code harder to test. Dependency Injection solves the same problem better.

**Prototype**
*What:* Creates new objects by copying an existing object (the prototype).
*When:* When object creation is expensive and a copy is cheaper than creating from scratch.

---

### Structural Patterns

**Adapter**
*What:* Converts the interface of a class into another interface clients expect. Lets incompatible interfaces work together.
*When:* Integrating a third-party library with an incompatible interface, or wrapping legacy code.
*How:* Your code expects `PaymentProvider.charge(amount)`. Stripe's SDK has `Stripe.createCharge(params)`. Write a `StripeAdapter` that implements `PaymentProvider` and calls Stripe internally.
*Mistake:* Putting business logic in the adapter — it should only translate.

**Decorator**
*What:* Attaches additional behavior to an object dynamically by wrapping it.
*When:* When you need to add behavior without modifying the original class, or when inheritance would create an explosion of subclasses.
*How:* `LoggingOrderRepository` wraps `PostgresOrderRepository`, logging every call. Both implement `OrderRepository`.
*Mistake:* Deep decorator stacks that become hard to trace.

**Facade**
*What:* Provides a simplified interface to a complex subsystem.
*When:* When a subsystem has many moving parts and clients need a simple interface.
*How:* A `VideoConverter` facade hides the complexity of codec selection, format parsing, and encoding configuration behind a single `convert(file, format)` method.
*Mistake:* The facade becoming a god class that accumulates all logic.

**Proxy**
*What:* Provides a surrogate that controls access to another object.
*When:* Lazy initialization, access control, logging, caching.
*How:* A `CachingProxy` wraps an expensive service call, returning cached results if available.

**Composite**
*What:* Composes objects into tree structures to represent part-whole hierarchies.
*When:* When you need to treat individual objects and groups of objects uniformly — file systems, UI component trees, organizational hierarchies.

**Bridge**
*What:* Separates an abstraction from its implementation so the two can vary independently.
*When:* When both the abstraction and the implementation should be extensible through subclassing.

**Flyweight**
*What:* Uses sharing to efficiently support a large number of fine-grained objects.
*When:* When you need a huge number of objects that share most of their state (character rendering in a document, particles in a game).

---

### Behavioral Patterns

**Observer**
*What:* Defines a one-to-many dependency so that when one object changes state, all dependents are notified automatically.
*When:* Event systems, UI updates, domain events, anything where one thing changing should trigger reactions.
*How:* `EventEmitter` in Node.js, DOM events in browsers, `@EventListener` in Spring.
*Mistake:* Not unsubscribing observers (memory leaks), or creating "observer chains" that make cause-and-effect impossible to trace.

**Strategy**
*What:* Defines a family of algorithms, encapsulates each one, and makes them interchangeable.
*When:* When you have multiple algorithms for the same task and want to switch between them at runtime.
*How:* `SortingContext` takes a `SortStrategy`. You can swap `BubbleSort`, `QuickSort`, or `MergeSort` without changing the context.
*Mistake:* Using it when a simple if-statement or configuration would suffice.

**Command**
*What:* Encapsulates a request as an object, allowing parameterization, queuing, logging, and undoable operations.
*When:* Undo/redo systems, task queues, audit logging, macro recording.
*How:* Each user action is a `Command` object with `execute()` and `undo()`. Stored in a history stack.

**Template Method**
*What:* Defines the skeleton of an algorithm in a base class, deferring some steps to subclasses.
*When:* When the overall algorithm structure is fixed but individual steps vary.
*How:* `DataMigration` defines `validate()`, `transform()`, `load()` steps. Subclasses implement the specific logic.
*Mistake:* Overusing inheritance — prefer Strategy if you want to vary behavior by composition.

**Iterator**
*What:* Provides a way to access elements of a collection sequentially without exposing the underlying structure.
*When:* Built into most modern languages (for-each loops, generators). Implement when you need custom iteration behavior.

**Chain of Responsibility**
*What:* Passes a request along a chain of handlers, each deciding whether to handle it or pass it on.
*When:* Middleware pipelines, event bubbling, approval workflows.
*How:* HTTP middleware in Express/Laravel — each middleware can handle the request, modify it, or pass it to the next.

**State**
*What:* Allows an object to alter its behavior when its internal state changes.
*When:* When an object must change behavior based on state, and that state has distinct transitions.
*How:* An `Order` with states `Pending`, `Confirmed`, `Shipped`, `Delivered` — each state defines what operations are valid.
*Mistake:* Using switch statements for state — the State pattern replaces them with polymorphism.

**Mediator**
*What:* Defines an object that encapsulates how a set of objects interact.
*When:* When many objects communicate in complex ways, creating tight coupling.
*How:* Chat room as mediator — users don't reference each other, they send to the room, which distributes.

**Memento**
*What:* Captures and externalizes an object's internal state so it can be restored later.
*When:* Undo/redo, snapshots, save-game state.

**Visitor**
*What:* Lets you add further operations to objects without modifying them.
*When:* When you need to perform many distinct and unrelated operations on an object structure.

**Interpreter**
*What:* Defines a grammar for a language and interprets sentences in that language.
*When:* SQL parsers, expression evaluators, configuration DSLs.

---

## Data and State Patterns

### Repository Pattern

```mermaid
graph LR
    subgraph domain["Domain Layer"]
        SVC[OrderService]
        IFACE["OrderRepository (interface)"]
    end

    subgraph infra["Infrastructure Layer"]
        PG[PostgresOrderRepository]
        MONGO[MongoOrderRepository]
        FAKE[InMemoryOrderRepository<br/>used in tests]
    end

    SVC --> IFACE
    PG -.->|implements| IFACE
    MONGO -.->|implements| IFACE
    FAKE -.->|implements| IFACE

    style domain fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style infra fill:#FAEEDA,stroke:#854F0B,color:#412402
```

**What it is**
An abstraction layer between the domain model and the data access layer. The domain talks to a repository as if it were an in-memory collection — `find`, `save`, `delete`. The repository hides all SQL, ORM, or API calls.

**Why it exists**
To isolate the domain from persistence concerns. Your `OrderService` shouldn't know whether orders are stored in PostgreSQL, MongoDB, or a remote API. It asks the `OrderRepository` for orders, and the repository figures it out.

**When to use it**
- When you want to keep business logic independent of persistence technology
- When you want to test business logic without a real database
- In Clean/Hexagonal/DDD architectures

**How it works**
```
// Domain code
class OrderService {
  constructor(private orders: OrderRepository) {}

  confirmOrder(id: string) {
    const order = this.orders.findById(id);  // no SQL here
    order.confirm();
    this.orders.save(order);
  }
}

// Infrastructure code
class PostgresOrderRepository implements OrderRepository {
  findById(id: string): Order {
    // SQL here
  }
}
```

**Tradeoffs**
| Pros | Cons |
|---|---|
| Domain stays clean | Extra layer of abstraction |
| Swappable persistence | Can leak persistence concerns if not careful |
| Easily mockable in tests | ORM already provides some of this |

**Common mistakes**
- Returning database entities (ORM models) instead of domain objects from the repository
- Making repositories too generic (`findAll`, `findById`) and then adding complex query logic in the service
- One repository per table instead of one repository per aggregate

---

### Unit of Work

**What it is**
Tracks all changes made to objects during a business transaction, then flushes them all at once in a single database transaction.

**Why it exists**
To ensure consistency — either all changes within a use case succeed together, or none do. Prevents partial updates.

**When to use it**
In most applications, your ORM implements this automatically (Hibernate's Session, Entity Framework's DbContext). You explicitly implement it when you need fine-grained control.

**How it works**
You tell the Unit of Work what changed (or it tracks changes automatically). At the end of the use case, you call `commit()` — it writes everything in one transaction. If anything fails, nothing is persisted.

---

### CQRS — Command Query Responsibility Segregation

```mermaid
graph TD
    CLIENT[Client]

    subgraph write["Write Side (Commands)"]
        CMD[PlaceOrderCommand]
        CH[CommandHandler]
        DOM[Domain Model]
        WDB[(Write DB<br/>normalized)]
    end

    subgraph read["Read Side (Queries)"]
        QRY[GetOrderSummaryQuery]
        QH[QueryHandler]
        RDB[(Read DB<br/>denormalized / optimized)]
    end

    EVT[[Domain Events]]

    CLIENT -->|writes| CMD
    CLIENT -->|reads| QRY
    CMD --> CH --> DOM --> WDB
    WDB -->|project events| EVT
    EVT -->|update| RDB
    QRY --> QH --> RDB

    style write fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style read fill:#E1F5EE,stroke:#0F6E56,color:#04342C
```

**What it is**
Separates read operations (queries) from write operations (commands) into different models — sometimes different classes, sometimes different services, sometimes different databases.

**Why it exists**
Coined by Greg Young, based on Bertrand Meyer's Command-Query Separation principle. Read and write workloads often have different shapes: writes need consistency and validation; reads need performance and denormalized views.

**When to use it**
- When read and write patterns diverge significantly
- When different scaling requirements apply to reads vs writes
- When you need highly optimized read models (dashboards, reports)
- **Not for:** simple CRUD apps where read and write models are identical

**How it works**
*Simple CQRS (same database):*
Write side: `PlaceOrderCommand` → `OrderCommandHandler` → writes to normalized tables
Read side: `GetOrderSummaryQuery` → `OrderQueryHandler` → reads from a denormalized view

*Full CQRS (separate databases):*
Write side → events → read model projections in a read-optimized database (e.g., Redis, Elasticsearch)

**Tradeoffs**
| Pros | Cons |
|---|---|
| Optimized read models | Significant complexity |
| Independent scaling | Eventual consistency (if separate databases) |
| Clear separation of concerns | More code to maintain |
| Pairs naturally with Event Sourcing | Hard to justify for simple domains |

**Common mistakes**
- Jumping to full CQRS (separate databases) when simple CQRS (separate models, same database) suffices
- Using CQRS everywhere — most of your app may not need it
- Ignoring eventual consistency implications in the UI

**Pairs with:** Event Sourcing, DDD, Event-Driven Architecture

---

### Event Sourcing

```mermaid
graph LR
    subgraph events["Event Store (append-only)"]
        E1[OrderCreated<br/>t=0]
        E2[PaymentReceived<br/>t=1]
        E3[OrderShipped<br/>t=2]
        E1 --> E2 --> E3
    end

    subgraph projections["Read Projections"]
        P1[Current Order State]
        P2[Customer History View]
        P3[Analytics Dashboard]
    end

    E3 -->|replay all| P1
    E3 -->|replay all| P2
    E3 -->|replay all| P3

    style events fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style projections fill:#E1F5EE,stroke:#0F6E56,color:#04342C
```

**What it is**
Instead of storing the current state of an object, you store the full sequence of events that led to that state. Current state is derived by replaying events.

**Why it exists**
Greg Young introduced it alongside CQRS. Gives you a complete audit trail, the ability to replay history, and the ability to project the same events into multiple read models.

**When to use it**
- Financial systems (every transaction must be traceable)
- Audit-critical systems (healthcare, legal, compliance)
- Collaborative systems needing conflict resolution
- When you need to rebuild read models from scratch
- **Not for:** most apps. The operational overhead is significant.

**How it works**
```
events = [
  OrderCreated(orderId, customerId, items),
  PaymentReceived(orderId, amount),
  OrderShipped(orderId, trackingNumber)
]

// Current state = replay of events
currentOrder = events.reduce(apply, initialState)
```

**Tradeoffs**
| Pros | Cons |
|---|---|
| Complete audit trail | Complex — not a drop-in replacement |
| Time travel / replay | Schema evolution of events is hard |
| Multiple read projections | Querying current state requires projection |
| Natural fit with domain events | Operational overhead (event store, projections) |

**Common mistakes**
- Storing events that are too granular (field-level changes instead of domain events)
- Not planning for event schema evolution
- Storing events that mix domain concerns
- Using it without CQRS (they're technically independent but work together)

**Pairs with:** CQRS (almost always used together), DDD (domain events are natural event store entries)

---

### Active Record

**What it is**
A pattern where an object wraps a database row, contains the data of that row, and also includes database access logic. The object knows how to save itself.

**Why it exists**
Martin Fowler defined it. It's simple and fast to use, and maps naturally to database tables.

**When to use it**
- Simple CRUD applications
- When the domain model is close to the database model
- Rails apps (ActiveRecord is Rails's default ORM pattern)

**Tradeoffs**
| Pros | Cons |
|---|---|
| Simple, fast to develop | Mixes persistence and domain logic |
| Less boilerplate | Hard to test without a database |
| Great for CRUD | Breaks down in complex domains |

**Contrast with Repository + Domain Object:** In Active Record, `User.save()` — the user saves itself. In Repository pattern, `userRepository.save(user)` — persistence is separate from the domain object.

---

### DAO — Data Access Object

**What it is**
An object that provides an abstract interface to a database, hiding the details of persistence. Similar to Repository but typically at a lower level — one DAO per table.

**When to use it**
In Java enterprise applications. Repository is the modern DDD-aligned equivalent.

---

## Wiring and Runtime Patterns

### Dependency Injection (DI)

```mermaid
graph TD
    subgraph without["Without DI (tightly coupled)"]
        OS1[OrderService] -->|creates internally| PG1[PostgresOrderRepository]
        PG1 --> DB1[(PostgreSQL)]
    end

    subgraph with["With DI (loosely coupled)"]
        CONT[IoC Container]
        OS2[OrderService] -->|depends on interface| IFACE[OrderRepository]
        CONT -->|injects| PG2[PostgresOrderRepository]
        PG2 -.->|implements| IFACE
        PG2 --> DB2[(PostgreSQL)]
        FAKE[InMemoryRepo] -.->|implements in tests| IFACE
    end

    style without fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    style with fill:#E1F5EE,stroke:#0F6E56,color:#04342C
```

**What it is**
Instead of a class creating its own dependencies, dependencies are provided to it from the outside. "Don't call us, we'll call you."

**Why it exists**
Classes that create their own dependencies are tightly coupled to those implementations. You can't test `OrderService` without a real database if it creates its own `PostgresOrderRepository`. DI makes dependencies explicit and swappable.

**When to use it**
Always. In almost every application. Virtually every major framework makes DI the default.

**How it works**
Three forms:
- *Constructor injection* (preferred): dependencies passed in constructor — explicit, immutable
- *Setter injection*: dependencies set after construction — useful for optional dependencies
- *Interface injection*: dependency provides an injector method — rare

**IoC Container**
A framework that manages the wiring: Spring (Java), .NET DI, NestJS, Laravel's Container. You declare what needs what; the container builds the dependency graph and creates objects.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Testable (swap real deps for fakes) | Can feel like magic (especially IoC containers) |
| Decoupled from implementations | Over-injection: injecting too many things |
| Flexible configuration | Configuration complexity in large apps |

**Common mistakes**
- Service Locator (anti-pattern): calling a global container to get dependencies instead of injecting them — hides dependencies
- Constructor over-injection: a class needing 8+ injected dependencies is a sign it does too much

---

### Middleware Pipeline

```mermaid
graph LR
    REQ[HTTP Request]
    LOG[Logger\nmiddleware]
    AUTH[Auth\nmiddleware]
    RATE[Rate Limiter\nmiddleware]
    CTRL[Controller\nhandler]
    RES[HTTP Response]

    REQ --> LOG --> AUTH --> RATE --> CTRL --> RES

    AUTH -->|401 Unauthorized\nshort-circuit| RES
    RATE -->|429 Too Many Requests\nshort-circuit| RES

    style CTRL fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style AUTH fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style RATE fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style LOG fill:#EEEDFE,stroke:#534AB7,color:#26215C
```

**What it is**
A chain of functions/objects that process a request sequentially. Each middleware can: handle the request, modify it, pass it to the next, or short-circuit the chain.

**Why it exists**
To compose cross-cutting concerns (authentication, logging, rate limiting, CORS, error handling) without embedding them in business logic.

**When to use it**
HTTP request handling (Express, ASP.NET Core, Laravel), message processing pipelines, command buses.

**How it works**
```
request → [Logger] → [Auth] → [RateLimiter] → [Controller] → response
                                                    ↑
                                               short-circuit
                                               if rate exceeded
```

**Common mistakes**
- Putting business logic in middleware
- Ordering middleware incorrectly (auth before logging = unauthenticated requests aren't logged)

---

### Circuit Breaker

```mermaid
stateDiagram-v2
    [*] --> Closed

    Closed --> Open : failure threshold exceeded
    Open --> HalfOpen : timeout elapsed
    HalfOpen --> Closed : probe request succeeds
    HalfOpen --> Open : probe request fails

    Closed : Closed\nRequests pass through normally
    Open : Open\nRequests fail immediately — no call made
    HalfOpen : Half-Open\nOne probe request allowed through
```

**What it is**
A pattern that detects when a downstream service is failing and stops calling it for a period, returning an immediate error instead of waiting for timeouts.

**Why it exists**
In microservices, a slow or failing dependency can cascade — your service waits for timeouts, threads pile up, your service fails too. The circuit breaker stops the cascade.

**How it works**
Three states:
- *Closed*: normal operation, requests pass through
- *Open*: failures exceeded threshold — requests fail immediately without calling the service
- *Half-open*: after a timeout, lets one request through to test if the service recovered

**When to use it**
In microservices calling external or downstream services. Libraries: Resilience4j (Java), Polly (.NET), Hystrix (deprecated but influential).

---

### Retry Pattern

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service

    C->>S: Attempt 1
    S-->>C: FAIL (transient)
    Note over C: Wait 1s

    C->>S: Attempt 2
    S-->>C: FAIL (transient)
    Note over C: Wait 2s (backoff)

    C->>S: Attempt 3
    S-->>C: FAIL (transient)
    Note over C: Wait 4s (backoff + jitter)

    C->>S: Attempt 4
    S-->>C: SUCCESS
```

**What it is**
Automatically retry a failed operation a certain number of times before giving up, optionally with exponential backoff.

**When to use it**
Transient failures (network blips, temporary unavailability). Not for failures that won't resolve with a retry (invalid input, unauthorized).

**Exponential backoff:** Wait 1s, then 2s, then 4s, then 8s — prevents thundering herd when a service recovers.

**Jitter:** Add randomness to backoff intervals so all clients don't retry simultaneously.

---

### Saga Pattern

```mermaid
sequenceDiagram
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service
    participant N as Notification Service

    O->>I: ReserveInventory
    I-->>O: InventoryReserved

    O->>P: ChargePayment
    P-->>O: PaymentFailed

    Note over O: Compensate — roll back
    O->>I: ReleaseInventory
    I-->>O: InventoryReleased

    O->>N: NotifyFailure
```

**What it is**
A way to manage distributed transactions across multiple services. A saga is a sequence of local transactions, each publishing events that trigger the next step. If a step fails, compensating transactions undo previous steps.

**Why it exists**
Distributed transactions (2-phase commit) don't work well in microservices. Sagas provide eventual consistency without a distributed lock.

**Two implementations:**
- *Choreography*: each service listens for events and decides what to do — decentralized, harder to understand
- *Orchestration*: a central saga orchestrator tells each service what to do — easier to understand, central point of failure

**When to use it**
Multi-service business processes that need to stay consistent: order placement (reserve inventory → charge payment → confirm order).

---

### Actor Model

```mermaid
graph TD
    subgraph sys["Actor System"]
        A1["Actor A\n[state] [mailbox]"]
        A2["Actor B\n[state] [mailbox]"]
        A3["Actor C\n[state] [mailbox]"]
        A4["Actor D\n[state] [mailbox]"]
    end

    A1 -->|message| A2
    A1 -->|message| A3
    A2 -->|message| A4
    A3 -->|message| A4

    note["No shared state.\nActors never access each other's memory.\nAll communication is via messages."]

    style A1 fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style A2 fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style A3 fill:#FAEEDA,stroke:#854F0B,color:#412402
    style A4 fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

**What it is**
A concurrency model where the fundamental unit is an "actor" — an object with its own state and mailbox. Actors communicate only by sending messages; they never share state.

**Why it exists**
Shared mutable state + concurrency = bugs. Actors eliminate shared state, making concurrent code safer and more scalable.

**When to use it**
High-concurrency, real-time, or distributed systems. Frameworks: Akka (Scala/Java), Erlang/Elixir OTP, Microsoft Orleans.

---

# Part 4 — Practice Level

*How teams work day to day. Cut across all three levels above.*

---

## Testing Methodologies

### TDD — Test-Driven Development

```mermaid
graph LR
    RED["RED\nWrite a failing test\nfor the next small behaviour"]
    GREEN["GREEN\nWrite the minimum code\nto make it pass"]
    REFACTOR["REFACTOR\nImprove the code\nwithout breaking the test"]

    RED -->|test fails — good| GREEN
    GREEN -->|test passes| REFACTOR
    REFACTOR -->|clean code, tests still pass| RED

    style RED fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    style GREEN fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style REFACTOR fill:#EEEDFE,stroke:#534AB7,color:#26215C
```

**What it is**
A development practice where you write a failing test before writing any production code. The cycle: Red (write failing test) → Green (make it pass) → Refactor (improve the code).

**Why it exists**
Kent Beck popularized it as part of Extreme Programming (XP). The insight: writing tests first forces you to think about your API before implementing it, resulting in more usable, more modular designs.

**When to use it**
- When building complex business logic
- When working on code that will need heavy refactoring
- When you want to use tests to drive design decisions
- **Less valuable for:** UI code, glue code, exploratory prototyping

**How it works**
1. Write the smallest possible failing test
2. Write the minimum code to make it pass (no more)
3. Refactor — improve the code without breaking the test
4. Repeat

**Tradeoffs**
| Pros | Cons |
|---|---|
| Forces testable design | Slower initially |
| Safety net for refactoring | Hard to apply to UI, infrastructure, exploratory code |
| Catches regressions immediately | Tests can become brittle if overspecified |
| Documents behavior | Not all developers maintain the discipline |

**Common mistakes**
- Testing implementation details instead of behavior (tests break on every refactor)
- 100% coverage as the goal (coverage measures quantity, not quality)
- Writing tests that are hard to understand
- Abandoning the Red phase (writing green tests from the start defeats the purpose)

**Pairs with:** Clean Architecture (makes units naturally small and testable), Refactoring, CI/CD

---

### BDD — Behavior-Driven Development

```mermaid
graph TD
    COLLAB["Collaboration\n(Business + Dev + QA)"]
    GIVEN["Given\nthe starting context\nor preconditions"]
    WHEN["When\na specific action\nor event occurs"]
    THEN["Then\nthe observable\noutcome is..."]
    SPEC["Executable\nSpecification\n(Cucumber / SpecFlow)"]
    CODE["Production\nCode"]

    COLLAB --> GIVEN --> WHEN --> THEN --> SPEC
    SPEC -->|drives| CODE
    SPEC -->|documents| COLLAB

    style GIVEN fill:#FAEEDA,stroke:#854F0B,color:#412402
    style WHEN fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style THEN fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style SPEC fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

**What it is**
An extension of TDD that shifts the focus from "testing code" to "specifying behavior" using a language domain experts can read. Tests are written in Given/When/Then format.

**Why it exists**
Dan North created it to bridge the communication gap between technical and non-technical team members. Tests become executable specifications.

**When to use it**
- When collaboration with non-technical stakeholders is close
- For acceptance testing of user-facing features
- When you want a living documentation of system behavior

**How it works**
```gherkin
Feature: Place an order
  Scenario: Successful order placement
    Given a customer with items in their cart
    When they complete checkout
    Then an order is created
    And a confirmation email is sent
```
Tools: Cucumber, SpecFlow, Behave, Behat.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Business-readable specifications | Additional tooling and maintenance |
| Living documentation | Scenario explosion in large projects |
| Reduces miscommunication | Non-technical stakeholders rarely write scenarios in practice |

**Common mistakes**
- Writing scenarios that test implementation details (`Given the database has a row...`)
- Too many scenarios — BDD is for key behaviors, not exhaustive coverage
- Scenarios written only by developers without business input (defeats the purpose)

---

### ATDD — Acceptance Test-Driven Development

**What it is**
Start from acceptance criteria — defined collaboratively by business, testers, and developers — before any code is written. Acceptance tests are automated and drive development.

**How it differs from BDD**
ATDD emphasizes the process of defining acceptance criteria together; BDD emphasizes the language (Given/When/Then) used to express them. In practice they overlap significantly.

---

### Testing Pyramid

```mermaid
graph TD
    subgraph pyramid["Testing Pyramid"]
        E2E["End-to-End Tests\nFew — slow, brittle, expensive\nTest critical user journeys only"]
        INT["Integration Tests\nModerate — test component interactions\nService + DB, Service + Queue"]
        UNIT["Unit Tests\nMany — fast, isolated, cheap\nTest one class or function at a time"]
    end

    UNIT -->|foundation| INT
    INT -->|supports| E2E

    style UNIT fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style INT fill:#FAEEDA,stroke:#854F0B,color:#412402
    style E2E fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

**What it is**
A model for how to balance different types of tests: many unit tests (fast, isolated), fewer integration tests (test interactions), even fewer end-to-end tests (test the whole system).

**The layers:**
- *Unit tests*: test one class or function in isolation, all dependencies mocked. Fast, reliable, cheap.
- *Integration tests*: test interactions between components (service + database, service + queue). Slower, more realistic.
- *End-to-end tests*: test the full system as a user would. Slow, brittle, expensive to maintain. Write few, focus on critical paths.

**Common mistakes**
- The inverted pyramid: more E2E tests than unit tests — slow, fragile test suite
- Mocking everything in integration tests (removes the point of integration testing)
- No integration tests at all — unit tests pass but the system breaks when components connect

---

### Contract Testing

```mermaid
sequenceDiagram
    participant C as Consumer Service
    participant PB as Pact Broker
    participant P as Provider Service

    C->>PB: Publish consumer contract\n(what I expect from the API)
    P->>PB: Fetch consumer contracts
    P->>P: Run verification\nagainst real code
    P->>PB: Publish verification result
    PB-->>C: Contract verified — safe to deploy
```

**What it is**
Testing that the API contract between a consumer and a provider is met — without deploying both together. The consumer defines what it expects; the provider verifies it can fulfill those expectations.

**Why it exists**
In microservices, how do you know your service's API change won't break another team's service? Contract tests catch this without full integration environments.

**Tools:** Pact, Spring Cloud Contract.

---

## Delivery Methodologies

### Agile

**What it is**
A set of values and principles for software development, defined in the Agile Manifesto (2001). Emphasizes: individuals and interactions over processes, working software over documentation, customer collaboration over contract negotiation, responding to change over following a plan.

**Why it exists**
A reaction to heavyweight "waterfall" processes that delivered late, over-budget, and often wrong. Agile shortens feedback loops.

**Important nuance**
Agile is a philosophy, not a process. Scrum and Kanban are frameworks that implement Agile values.

---

### Scrum

```mermaid
graph LR
    PB["Product Backlog\n(prioritized by PO)"]
    SP["Sprint Planning\n(team selects items)"]
    SB["Sprint Backlog\n(committed work)"]
    DEV["2-week Sprint\nDaily Standups"]
    REV["Sprint Review\n(demo to stakeholders)"]
    RETRO["Retrospective\n(improve the process)"]

    PB --> SP --> SB --> DEV --> REV --> RETRO
    RETRO -->|next sprint| SP
    REV -->|feedback refines| PB

    style DEV fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style RETRO fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style REV fill:#FAEEDA,stroke:#854F0B,color:#412402
```

**What it is**
An Agile framework structuring work into short iterations (Sprints, typically 2 weeks). Defines roles (Product Owner, Scrum Master, Development Team) and ceremonies (Sprint Planning, Daily Standup, Sprint Review, Retrospective).

**When to use it**
Teams building products iteratively with evolving requirements. Works best with cross-functional teams of 5-9 people.

**Common mistakes**
- "Zombie Scrum": going through the motions without the collaborative intent
- Not doing retrospectives (the primary mechanism for improvement)
- Product Owner not available (backlog becomes a wish list nobody owns)

---

### Kanban

```mermaid
graph LR
    subgraph board["Kanban Board"]
        subgraph todo["To Do\n(unlimited)"]
            T1[Task A]
            T2[Task B]
            T3[Task C]
        end
        subgraph inprog["In Progress\nWIP limit: 3"]
            P1[Task D]
            P2[Task E]
            P3[Task F]
        end
        subgraph review["Review\nWIP limit: 2"]
            R1[Task G]
        end
        subgraph done["Done"]
            D1[Task H]
            D2[Task I]
        end
    end

    T1 -->|pull when capacity| P1
    P1 -->|done coding| R1
    R1 -->|approved| D1

    style inprog fill:#FAEEDA,stroke:#854F0B,color:#412402
    style review fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style done fill:#E1F5EE,stroke:#0F6E56,color:#04342C
```

**What it is**
A method for managing work using a visual board with columns (To Do → In Progress → Done). Limits Work in Progress (WIP) to prevent bottlenecks. Focuses on flow, not iterations.

**When to use it**
Maintenance work, support teams, operations — any team with continuous flow of heterogeneous tasks rather than planned feature batches.

**How it differs from Scrum**
Scrum has fixed iterations; Kanban is continuous. Scrum has defined roles; Kanban doesn't prescribe roles. Scrum plans upfront what goes into the sprint; Kanban pulls work when capacity is available.

---

### XP — Extreme Programming

**What it is**
An Agile methodology with strong engineering practices: pair programming, TDD, continuous integration, collective code ownership, simple design, refactoring, small releases.

**Why it matters**
XP is where most of the engineering practices that are now mainstream came from. CI/CD, TDD, pair programming, refactoring — all XP practices.

---

### Shape Up

**What it is**
Basecamp's alternative to Scrum. 6-week work cycles (instead of 2-week sprints), with teams having full autonomy over how to solve a "shaped" problem within the cycle. No backlog — work that isn't scheduled in the next cycle is dropped.

**When to use it**
Product teams that find Scrum's overhead frustrating and want more team autonomy. Works best for product development, not maintenance.

---

### Trunk-Based Development

```mermaid
gitGraph
   commit id: "feat: login"
   commit id: "fix: session bug"
   branch short-lived-feature
   checkout short-lived-feature
   commit id: "wip: payments"
   checkout main
   merge short-lived-feature id: "merge < 1 day"
   commit id: "feat: checkout"
   commit id: "fix: price calc"
```

> **Contrast — GitFlow:** long-lived `develop`, `feature/*`, `release/*`, `hotfix/*` branches. Integration happens late, merge conflicts are painful, deployment is an event not a routine.

**What it is**
All developers integrate their changes directly into a single main branch (trunk) multiple times per day, keeping it always releasable. Short-lived feature branches (< 1 day) if any.

**Why it exists**
Long-lived feature branches cause painful merges and delay integration feedback. Trunk-based development forces continuous integration and catches conflicts immediately.

**When to use it**
Teams with good test coverage and CI infrastructure. Required for true continuous deployment.

**Contrast with GitFlow:** GitFlow has long-lived develop/feature/release branches. Easier to understand, but integration happens late, causing merge pain.

---

### Feature Flags

```mermaid
graph LR
    subgraph deploy["Deployment (continuous)"]
        COMMIT[Code committed\nwith new feature]
        CI[CI pipeline passes]
        PROD[Deployed to production\nflag = OFF]
    end

    subgraph release["Release (controlled)"]
        FLAG{Feature Flag}
        USERS_5["5% of users\nsee new feature"]
        USERS_100["100% of users\nonce stable"]
        ROLLBACK["Instant rollback\nflag = OFF"]
    end

    COMMIT --> CI --> PROD --> FLAG
    FLAG -->|gradual rollout| USERS_5
    USERS_5 -->|no issues| USERS_100
    FLAG -->|problem detected| ROLLBACK

    style deploy fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style release fill:#EEEDFE,stroke:#534AB7,color:#26215C
```

**What it is**
A technique to enable or disable features at runtime without deploying new code. Code for the new feature ships but is hidden behind a flag.

**Why it exists**
To decouple deployment from release. You can deploy code continuously (trunk-based development), and control when features are visible to users independently.

**When to use it**
- Continuous deployment environments
- A/B testing
- Gradual rollouts (release to 5% of users first)
- Emergency kill switches for risky features

---

## Engineering Practices

### Code Review

**What it is**
Having another developer (or multiple) review code changes before they're merged. Can be formal (pull request process) or informal (over-the-shoulder review).

**Why it exists**
Catches bugs, spreads knowledge, maintains code consistency, enforces standards, prevents knowledge silos.

**When to use it**
Always in professional settings. The form varies — pair programming replaces async PR review for many teams.

**Best practices**
- Review the code, not the author
- Small PRs (< 400 lines) are reviewed better than large ones
- Automated checks (linting, tests) before human review
- Comment on the why of a suggestion, not just the what

**Common mistakes**
- Rubber-stamping (approving without reading)
- Code reviews as gatekeeping (blocking progress vs. sharing knowledge)
- Reviewing only for style instead of correctness

---

### Refactoring

**What it is**
Improving the internal structure of code without changing its external behavior. Martin Fowler's book defines a catalog of refactoring operations (Extract Method, Rename Variable, Move Class, etc.).

**Why it exists**
Code degrades over time as requirements change. Refactoring keeps the codebase clean and easy to change — the "campsite rule": leave the code better than you found it.

**When to use it**
Continuously, in small increments, guided by tests. Not in a "refactoring sprint" (that's a sign you've let it go too long).

**Common mistakes**
- Refactoring without tests (you don't know if you broke something)
- Big-bang rewrites marketed as refactoring (a rewrite is not a refactor)
- Refactoring and adding features simultaneously (blurs what caused a bug)

**Pairs with:** TDD (tests make refactoring safe), Clean Code principles

---

### CI/CD — Continuous Integration / Continuous Delivery

```mermaid
graph LR
    COMMIT[git push\nto main]
    LINT[Lint\nstyle checks]
    TEST[Unit +\nIntegration tests]
    BUILD[Build\nartifact / image]
    STAGING[Deploy to\nStaging]
    SMOKE[Smoke\ntests]
    PROD[Deploy to\nProduction]
    MONITOR[Monitor\nlogs + metrics]

    COMMIT --> LINT --> TEST --> BUILD --> STAGING --> SMOKE --> PROD --> MONITOR

    LINT -->|fail| NOTIFY[Notify developer]
    TEST -->|fail| NOTIFY
    SMOKE -->|fail| NOTIFY

    style PROD fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style NOTIFY fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    style MONITOR fill:#EEEDFE,stroke:#534AB7,color:#26215C
```

**What it is**
*Continuous Integration (CI)*: every developer's code is merged to the main branch frequently, and every merge triggers an automated build and test run.

*Continuous Delivery (CD)*: every commit that passes CI is automatically deployed to a staging environment and is ready to deploy to production with one click.

*Continuous Deployment*: every commit that passes CI is automatically deployed to production — no human click required.

**Why it exists**
To shorten the feedback loop between writing code and knowing it works. To make deployment routine rather than an event.

**How it works**
A pipeline (GitHub Actions, GitLab CI, Jenkins, CircleCI) runs on every push: install dependencies → run linter → run tests → build artifact → deploy to staging.

**Tradeoffs**
| Pros | Cons |
|---|---|
| Fast feedback on breakage | Requires good test coverage to be safe |
| Deployment is routine, not scary | Infrastructure investment upfront |
| Forces small, deployable increments | Flaky tests block everyone |

**Common mistakes**
- Slow pipelines (> 10 minutes kills the feedback value)
- Flaky tests in CI (erodes trust, gets ignored)
- CI without CD (missing half the value)

---

### Infrastructure as Code (IaC)

**What it is**
Managing and provisioning infrastructure (servers, databases, networks) through code and configuration files rather than manual processes.

**Why it exists**
Manual infrastructure is unrepeatable, hard to audit, and error-prone. IaC makes infrastructure reproducible, version-controlled, and reviewable like application code.

**Tools:** Terraform (multi-cloud), AWS CloudFormation, Pulumi, Ansible (configuration management), Kubernetes (container orchestration).

**When to use it**
Any non-trivial infrastructure. Even a small app benefits from having its infrastructure defined in code.

---

### Observability

```mermaid
graph TD
    subgraph pillars["The Three Pillars of Observability"]
        LOGS["Logs\nTimestamped records\nof discrete events\n\nTools: ELK, Loki, CloudWatch"]
        METRICS["Metrics\nNumeric measurements\nover time\n\nTools: Prometheus, Grafana, Datadog"]
        TRACES["Distributed Traces\nEnd-to-end journey\nof a single request\n\nTools: Jaeger, OpenTelemetry, Zipkin"]
    end

    REQ[Incoming request] --> SVC_A[Service A] --> SVC_B[Service B] --> SVC_C[Service C]

    SVC_A -->|emits| LOGS
    SVC_A -->|emits| METRICS
    SVC_A -->|emits| TRACES
    SVC_B -->|emits| TRACES
    SVC_C -->|emits| TRACES

    LOGS & METRICS & TRACES --> ALERT[Alerting\n+ Dashboards]

    style LOGS fill:#FAEEDA,stroke:#854F0B,color:#412402
    style METRICS fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style TRACES fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style ALERT fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

**What it is**
The ability to understand what's happening inside your system from its outputs. Built on three pillars:
- *Logs*: timestamped records of events
- *Metrics*: numeric measurements over time (request rate, error rate, latency)
- *Traces*: end-to-end view of a request as it moves through services

**Why it exists**
You can't fix what you can't see. In production, especially in distributed systems, issues are often invisible without proper instrumentation.

**Tools:** Prometheus + Grafana (metrics), ELK Stack (logs), Jaeger / OpenTelemetry (tracing), Datadog / New Relic (all-in-one).

**Common mistakes**
- Logging everything (noise drowns signal) or logging nothing (blind in production)
- No alerting on metrics (observability without action is decoration)
- Not correlating logs, metrics, and traces with a trace ID

---

### Pair Programming

```mermaid
graph LR
    subgraph pair["Pair Programming Session"]
        DRV["Driver\nWrites the code\nfocused on implementation"]
        NAV["Navigator\nReviews in real time\nthinks ahead, spots issues"]
        KB[("Keyboard\n+ Screen")]
    end

    DRV -->|types at| KB
    NAV -->|guides| DRV
    DRV <-->|switch roles every 15-30 min| NAV

    OUTCOME["Outcomes:\nReal-time code review\nKnowledge sharing\nFewer bugs\nBetter design"]
    pair --> OUTCOME

    style DRV fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style NAV fill:#E1F5EE,stroke:#0F6E56,color:#04342C
```

**What it is**
Two developers working together at one machine: one "driver" writes code, one "navigator" reviews and thinks ahead. They switch roles frequently.

**Why it exists**
From XP. Combines real-time code review with knowledge sharing and reduces the need for async PR reviews.

**When to use it**
- Complex problems benefiting from two perspectives
- Onboarding new team members
- Knowledge transfer for critical systems
- When PR review quality is low

**Variants**
- *Mob programming*: the whole team working on one thing together
- *Async pair programming*: working with AI assistants (the modern variant)

---

# What Belongs Together in a Real-World App

These concepts don't live in isolation. Here's how they combine in practice:

**The pragmatic modern backend** (covers 80% of production apps):

```mermaid
graph TD
    subgraph stack1["Pragmatic Backend Stack"]
        CLIENT[Client]
        MW[Middleware Pipeline\nauth · logging · validation]
        CTRL[MVC Controller]
        SVC[Service Layer]
        REPO[Repository Pattern]
        DI_IOC[DI / IoC Container]
        DB[(Database)]
        CI[CI/CD Pipeline]
        TESTS[Unit + Integration Tests]
    end

    CLIENT --> MW --> CTRL --> SVC --> REPO --> DB
    DI_IOC -.->|wires| SVC
    DI_IOC -.->|wires| REPO
    CI --> TESTS

    style stack1 fill:#E1F5EE,stroke:#0F6E56,color:#04342C
```

- Monolith (or modular monolith to start)
- MVC or layered structure
- REST API
- Repository pattern + DI
- Unit + integration tests
- CI/CD pipeline
- Code review

**The DDD stack** (complex domain, 15-20% of apps):

```mermaid
graph TD
    subgraph stack2["DDD Stack"]
        subgraph bc1["Bounded Context: Orders"]
            CTRL2[Controller]
            UC[Use Case / App Service]
            subgraph agg["Order Aggregate"]
                ENT[Order Entity]
                VO[Value Objects]
            end
            DE[Domain Events]
            REPO2[Repository]
        end
        subgraph bc2["Bounded Context: Payments"]
            EVT_H[Event Handler]
            PAY_SVC[Payment Service]
        end
        CQRS_R[Read Model\nCQRS query side]
        DB2[(Write DB)]
        RDB2[(Read DB\ndenormalized)]
    end

    CTRL2 --> UC --> ENT --> DE
    ENT --> VO
    UC --> REPO2 --> DB2
    DE -->|domain event| EVT_H --> PAY_SVC
    DB2 -->|project| CQRS_R --> RDB2

    style bc1 fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style bc2 fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style agg fill:#CECBF6,stroke:#534AB7
    style CQRS_R fill:#FAEEDA,stroke:#854F0B,color:#412402
```

- Modular monolith or microservices (bounded contexts)
- Clean / Hexagonal Architecture
- DDD tactical patterns (Entities, Value Objects, Aggregates, Domain Events)
- Repository pattern
- CQRS (optional, for read/write divergence)
- Event-driven communication (via domain events)
- TDD for the domain layer

**The event-driven distributed system** (high scale, < 10% of apps):

```mermaid
graph TD
    subgraph stack3["Event-Driven Distributed Stack"]
        GW3[API Gateway]

        subgraph svc_a["Order Service"]
            CMD[Command Handler]
            ES[Event Store\nEvent Sourcing]
        end

        subgraph svc_b["Inventory Service"]
            INV[Inventory Handler]
            INV_DB[(Inventory DB)]
        end

        subgraph svc_c["Payment Service"]
            PAY[Payment Handler]
            PAY_DB[(Payment DB)]
        end

        BROKER[[Kafka\nMessage Broker]]
        SAGA[Saga Orchestrator]
        CB[Circuit Breaker]
        CQRS3[CQRS Read Model]
        OBS[Observability\nlogs · metrics · traces]
    end

    GW3 --> CMD --> ES
    ES -->|OrderPlaced| BROKER
    BROKER --> INV & PAY
    SAGA -->|coordinates| INV & PAY
    INV -->|InventoryReserved / Failed| SAGA
    PAY -->|PaymentCharged / Failed| SAGA
    CB -.->|wraps| PAY
    ES -->|project events| CQRS3
    svc_a & svc_b & svc_c --> OBS

    style svc_a fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style svc_b fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style svc_c fill:#FAEEDA,stroke:#854F0B,color:#412402
    style BROKER fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    style OBS fill:#F5F5F5,stroke:#777,color:#333
```

- Microservices
- Event-Driven Architecture (Kafka or similar)
- CQRS + Event Sourcing
- Saga pattern for distributed transactions
- Circuit Breaker + Retry for resilience
- Full observability (logs + metrics + traces)

---

# The Honest Priority Order

If you're building your skills, here's what to learn first based on real-world impact:

```mermaid
graph TD
    L1["1. MVC · REST · Basic Layering\nYou will use this every single day"]
    L2["2. SOLID Principles\nShapes how you write every class"]
    L3["3. Repository + Dependency Injection\nMakes everything testable"]
    L4["4. CI/CD + Code Review\nMakes you a professional"]
    L5["5. Core GoF Patterns\nFactory · Observer · Strategy · Decorator"]
    L6["6. Clean / Hexagonal Architecture\nThe step up from MVC"]
    L7["7. DDD Tactical Patterns\nWhen your domain gets complex"]
    L8["8. TDD\nChanges how you design code"]
    L9["9. CQRS\nWhen reads and writes diverge"]
    L10["10. Microservices + Event-Driven\nWhen scale genuinely requires it"]
    L11["11. Event Sourcing + Saga\nWhen you truly need them"]

    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7 --> L8 --> L9 --> L10 --> L11

    style L1 fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style L2 fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style L3 fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style L4 fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    style L5 fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style L6 fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style L7 fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style L8 fill:#EEEDFE,stroke:#534AB7,color:#26215C
    style L9 fill:#FAEEDA,stroke:#854F0B,color:#412402
    style L10 fill:#FAEEDA,stroke:#854F0B,color:#412402
    style L11 fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
```

1. **MVC + REST + basic layering** — you'll use this every day
2. **SOLID principles** — shapes how you write every class
3. **Repository + DI** — makes everything testable
4. **CI/CD + code review** — makes you a professional
5. **GoF patterns (at least: Factory, Observer, Strategy, Decorator)** — vocabulary and solutions
6. **Clean/Hexagonal Architecture** — the step up from MVC
7. **DDD tactical patterns** — when your domain gets complex
8. **TDD** — changes how you design code
9. **CQRS** — when reads and writes diverge
10. **Microservices + Event-Driven** — when scale requires it
11. **Event Sourcing + Saga** — when you genuinely need them

Everything in this list is worth knowing. The order reflects when you're likely to need each one.

---

*No single book covers all of this — the landscape evolved over decades from different communities. But the combination of "Fundamentals of Software Architecture" (Richards & Ford), "Clean Architecture" (Martin), "Domain-Driven Design" (Evans), "Architecture Patterns with Python" (Percival & Gregory), and "Accelerate" (Forsgren) will take you through most of it.*

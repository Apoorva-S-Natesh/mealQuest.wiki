# Clean Architecture

**Clean Architecture** is a software design philosophy introduced by **Robert C. Martin (Uncle Bob)**.  
The main idea is to create systems that are:

- **Independent of frameworks** – your business logic shouldn’t depend on any particular framework.
- **Testable** – core business rules can be tested without external dependencies.
- **Independent of UI** – you can swap out the user interface without changing the business rules.
- **Independent of databases** – business rules don’t care if data comes from SQL, NoSQL, or files.
- **Independent of external agencies** – like APIs or libraries.

---

## The Core Concept

Clean Architecture organizes code into **layers**, where **dependencies always point inward** (toward the business rules).  


```mermaid
flowchart TD
    A[Frameworks & Drivers<br/>UI, DB, External Services] --> B[Interface Adapters<br/>Controllers, Gateways, Presenters]
    B --> C[Application Business Rules<br/>Use Cases]
    C --> D[Enterprise Business Rules<br/>Entities]
```

![Clean architecture](https://res.cloudinary.com/jerrick/image/upload/v1706623537/65b90231280314001d8f99be.png)

---

## The Layers in Detail

### 1. Entities (Enterprise Business Rules)
- The most inner layer.  
- Contains core domain models and business logic.  
- Independent of anything else.  
- Example: `User`, `Order`, `PaymentPolicy`.

### 2. Use Cases (Application Business Rules)
- Orchestrates business logic for specific application actions.  
- Defines how entities interact to achieve a goal.  
- Example: `RegisterUser`, `PlaceOrder`, `TransferMoney`.

### 3. Interface Adapters
- Converts data between external systems (DB, UI, APIs) and the use cases/entities.  
- Example: Repositories, Controllers, Presenters, DTOs.

### 4. Frameworks & Drivers (Outer Layer)
- Actual implementations of DB, web frameworks, UI, etc.  
- Example: Spring Boot, Django, Express.js, PostgreSQL.

---

# Core Principles

### 1. Keep Options Open
- Never commit to technologies for life — you can like a library/database but should be able to easily swap, add, or remove components.  
- Postpone infrastructure decisions until later in development.  
- Make your system adaptable to change without major rewrites.  

### 2. Minimize Regression Risks
- Use **Use Cases** instead of traditional services.  
- Isolate code based on **user actions** rather than sharing methods.  
- Changes in one use case shouldn’t affect others.  

---

# Architecture Layers (Onion Structure)

## Core Layer (Inner)

**Rules:**
- Contains **all business logic**  
- **No external dependencies** (only Kotlin/Java language)  
- External libraries must be injected through **interfaces**  
- Changes propagate **from inner → outer layers** (never reverse)  

### Two Sub-layers:
- **Domain**: Data classes, POJOs, both read & write models  
- **Use Cases**: Business logic, independent of infrastructure  

---

## Infrastructure Layer (Middle)

**Purpose:** Handle connections to external components  

**Sub-modules by technology:**
- **Data Providers**: Database access, API calls (REST, GraphQL)  
- **Other**: File system access, external services  

---

## Configuration Layer (Outer)

**Purpose:** "Glue" that wires everything together
- Choose which infrastructure to use  
- Select use cases to expose  
- Define endpoints (REST, GraphQL, gRPC)  
- Framework decisions (Spring Boot, Quarkus)  

---

# Application

### Use Cases Structure
```

Core/UseCases/
├── User Management
│   ├── CreateUserUseCase
│   ├── AuthenticateUserUseCase
│   └── UpdateUserProfileUseCase
├── Order Management
│   ├── CreateOrderUseCase
│   ├── AddItemToCartUseCase
│   ├── ProcessPaymentUseCase
│   └── TrackOrderStatusUseCase
├── Meal Scheduling
│   ├── ScheduleMealUseCase
│   ├── UpdateScheduledMealUseCase
│   └── GetScheduledMealsUseCase
├── Gamification
│   ├── UpdateChallengeProgressUseCase
│   ├── CheckBingoCompletionUseCase
│   └── ApplyRewardUseCase
└── Notifications
├── SendMealReminderUseCase
└── SendOrderConfirmationUseCase

```

### Domain Models
```

Core/Domain/
├── User
├── Order
├── MenuItem
├── Restaurant
├── ScheduledMeal
├── Challenge
├── Reward
└── Notification

```

### Infrastructure Data Providers
```

Infrastructure/DataProviders/
├── database/
│   ├── UserRepository (PostgreSQL)
│   ├── OrderRepository (PostgreSQL)
│   └── MenuRepository (MongoDB)
├── external-apis/
│   ├── PaymentGatewayClient
│   └── RestaurantApiClient
└── notification/
└── PushNotificationService

```

### Configuration Modules
```

Configuration/
├── monolith-springboot/
├── monolith-quarkus/
├── microservice-user/
├── microservice-order/
├── microservice-gamification/
└── serverless-notifications/

```

---

# Key Benefits for the Project

1. **Technology Flexibility**  
   - Start with a monolith, extract microservices later.  
   - Switch from Spring Boot to Quarkus without core changes.  
   - Change databases without touching business logic.  

2. **Feature Evolution**  
   - Begin with basic ordering, add meal scheduling later.  
   - Add gamification features without affecting existing code.  
   - Implement serverless notifications independently.  

3. **Testing Strategy**  
   - Run integration tests on monolith (simpler).  
   - Test microservices in test environment.  
   - Core business logic remains testable regardless of infrastructure.  

---

# Implementation Steps

### 1. Start Simple
- Build as clean architecture **monolith** first.  
- Focus on core use cases: **user management, ordering**.  
- Use simple data providers (in-memory or single database).  

### 2. Add Features Incrementally
- Implement **meal scheduling** use cases.  
- Add **gamification logic**.  
- Integrate **notification system**.  

### 3. Extract When Needed
- Split into **microservices** based on usage patterns.  
- Consider **serverless** for notifications (event-driven).  
- Keep data providers modular for easy swapping.  

---

# Important Rules to Follow

- Core layer never depends on outer layers.  
- Use **interfaces** for all external dependencies.  
- Name data interfaces as **Repository** regardless of implementation.  
- Each use case handles **one specific user action**.  
- Infrastructure changes shouldn’t require core changes.  

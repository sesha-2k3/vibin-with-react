### Notes and thoughts on designing the project architeture.
(Resource: [Layers in software architecture](https://medium.com/@sagar.hudge/layers-in-software-architecture-c8cc16329ff6))
(Resource: [Software Architecture Patterns](https://www.redhat.com/en/blog/14-software-architecture-patterns))

Layered architecture approach:
1. Presentation Layer (UI/UX)
2. Application Layer (API)
3. Business Logic Layer (Domain)
4. Data Access Layer (DB + any Caching, etc)

- By layering, we ensure that each component has a single responsibility, hence leading to modularity and maintainability. (Also, an advantage in separation of concerns, scalability, ease of testing, security, and deployment.)

The options that I have: 
1. Hexagonal Architecture (aka Ports and Adapters):
    - Core: pure business logic, independent of tech stack.
    - Ports: abstract interfaces defining interactions (e.g., `IWorkoutRepository`).
    - Adapters: concrete implementations (e.g., `PostgresWorkoutRepo`, `S3ImageStorage`).
2. Microservices Architecture:
    - Split the app into small, independent services (e.g., `auth-service`, `workout-service`, `diet-service`).
    - Each service has its own database and can be deployed independently.
3. Event-Driven Architecture:
    - App communicates through events instead of direct calls.
    - Ideal for real-time updates and decoupling services.
4. CQRS (Command Query Responsibility Segregation):
    - Separate models for reading and writing data.
    - Ideal for read-heavy applications.
5. Onion Architecture:
    - Business logic in the center, with dependencies pointing inwards.
    - Presentation -> Application -> Domain -> Infrastructure.

The architectural approach and evolution that I am going to follow is:
(Resources: [Layered monolith](https://microservices.io/articles/draftZZZ/monolith-patterns/layered-monolith.html))

```mermaid
Architectural evolution:
    A[Layered Monolith] --> B[Modular Monolith]
    B --> C[Domain-Oriented Architecture]
    C --> D[Selective Microservices (if needed)]
```

Hence, I will start with a layered monolith architecture and gradually evolve it into a modular monolith architecture as the project grows and scales. 
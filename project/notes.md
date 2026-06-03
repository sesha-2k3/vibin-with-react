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
graph TD
    A[Layered Monolith] --> B[Modular Monolith]
    B --> C[Domain-Oriented Architecture]
    C --> D["Selective Microservices (if needed)"]
```

Hence, I will start with a layered monolith architecture and gradually evolve it into a modular monolith architecture as the project grows and scales.

## LiftLoop architecture (Layered Monolith Approach):

(A rough overview of the directory structure, might change later as per requirement)

```
foodnreps/
│
├── backend/
│   ├── domain/
│   │   ├── entities/
│   │   │   ├── user.py          # User dataclass, Role enum
│   │   │   ├── workout.py       # WorkoutPlan, WorkoutEntry
│   │   │   └── diet.py          # DietPlan, DietEntry
│   │   └── interfaces/
│   │       ├── repositories.py  # IUserRepo, IWorkoutRepo, IDietRepo (abstractions)
│   │       └── services.py      # IAuthService, IWorkoutService, etc. (abstractions)
│   │
│   ├── application/
│   │   ├── services/
│   │   │   ├── auth_service.py
│   │   │   ├── client_service.py
│   │   │   ├── admin_service.py
│   │   │   ├── workout_service.py
│   │   │   └── diet_service.py
│   │   └── factories/
│   │       ├── workout_factory.py
│   │       └── diet_factory.py
│   │
│   ├── infrastructure/
│   │   ├── db/
│   │   │   ├── models.py        # SQLAlchemy ORM models (NOT domain entities)
│   │   │   ├── session.py       # Async session singleton
│   │   │   └── migrations/      # Alembic versions/
│   │   └── repositories/
│   │       ├── user_repository.py
│   │       ├── workout_repository.py
│   │       └── diet_repository.py
│   │
│   ├── presentation/
│   │   ├── api/
│   │   │   ├── routes/
│   │   │   │   ├── auth.py
│   │   │   │   ├── client.py
│   │   │   │   └── admin.py
│   │   │   ├── schemas/
│   │   │   │   ├── workout_schema.py
│   │   │   │   └── diet_schema.py
│   │   │   └── dependencies.py  # FastAPI Depends() wiring
│   │   └── middleware/
│   │       ├── auth_guard.py    # JWT decode + role check
│   │       └── cors.py
│   │
│   ├── core/
│   │   ├── config.py            # pydantic-settings (reads env vars.)
│   │   ├── security.py          # JWT encode/decode
│   │   └── exceptions.py        # Custom exception hierarchy
│   │
│   ├── tests/
│   │   ├── unit/                # Services and factories, no DB
│   │   └── integration/         # Routes with test DB
│   │
│   ├── main.py                  # FastAPI app + router registration
│   ├── alembic.ini
│   └── pyproject.toml
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── table/
│   │   │   │   ├── FitnessTable.tsx   # Facade component
│   │   │   │   ├── types.ts           # FitnessTableProps (your API)
│   │   │   │   └── _tanstack.tsx      # TanStack wiring (private, never imported elsewhere)
│   │   │   └── ui/                    # Shared UI (Button, Badge, etc.)
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   ├── client/
│   │   │   │   ├── Dashboard.tsx
│   │   │   │   ├── WorkoutView.tsx    # uses FitnessTable
│   │   │   │   └── DietView.tsx       # uses FitnessTable
│   │   │   └── admin/
│   │   │       ├── Dashboard.tsx
│   │   │       └── ClientEditor.tsx
│   │   ├── services/
│   │   │   ├── api.ts                 # Axios instance, JWT interceptors
│   │   │   └── auth.ts
│   │   └── main.tsx
│   └── package.json
│
└── docker-compose.yml
```

```mermaid
flowchart TD
    React["React\nVite · TanStack"]

    subgraph PRES["Presentation — Strategy (role-based access)"]
        direction LR
        Routes
        Schemas
        Middleware
    end

    subgraph APP["Application — Service layer · Factory"]
        direction LR
        Services["Services (5)"]
        Factories
        UseCaseLogic["Use-case logic"]
    end

    subgraph DOM["Domain — Pure Python · zero external deps"]
        direction LR
        Entities
        Interfaces["Interfaces / contracts"]
    end

    subgraph INFRA["Infrastructure — Repository · Singleton"]
        direction LR
        Repositories
        ORMModels["ORM models"]
        SessionAlembic["Session · Alembic"]
    end

    PostgreSQL[("PostgreSQL\nDocker · Alembic")]

    React         -->|"REST / JWT"| PRES
    PRES          -->              APP
    APP           -->              DOM
    DOM           -->              INFRA
    INFRA         -.->|"impl. ↑"| DOM
    INFRA         -->              PostgreSQL
```


#### Database notes:
(Resource: [Database Design Patterns: The Complete Developer’s Guide to Modern Data Architecture](https://medium.com/@artemkhrenov/database-design-patterns-the-complete-developers-guide-to-modern-data-architecture-c4e891875001))
- Usage of UUID's instead of auto increment integers.
- 
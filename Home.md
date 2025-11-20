<!-- ...existing code... -->
# Acme Bank — Wiki

> Project documentation for Acme Bank (Spring Boot + Spring Data JPA + Clean Architecture). Page ready for commit.

---

## Table of Contents
- Overview
- Architecture & Modules
- Layers and Responsibilities
- Domain Models
- Use Cases
- REST API (endpoints)
- Persistence & Infrastructure
- Transactions & Concurrency
- Build & Run
- Tests
- Contribution
- License
- Quick Links
- Diagrams

---

## Overview
Acme Bank is a sample banking system demonstrating Clean Architecture using Java 21, Spring Boot and Spring Data JPA. It supports basic operations: account creation, deposit, withdraw and statement. Designed for transactional consistency and concurrent access.

---

## Architecture & Modules
Maven modules:
- acme-bank-core — domain and use cases
- acme-bank-infra-persistence-jpa — JPA/Hibernate adapter
- acme-bank-app-rest-api — Spring Boot application (controllers + presenters)

Flow: controllers (input adapters) → use cases (application) → ports (interfaces) → adapters/infra (JPA) → presenters (HTTP output).

Configuration and wiring under:
- acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/config

---

## Layers and Responsibilities
- Domain: immutable records (Account, AccountTransaction).
- Use Cases: application rules (CreateAccount, Deposit, Withdraw, GetAccountStatement).
- Ports: interfaces for persistence and transactions.
- Adapters:
  - Persistence: JPA entities, repositories, gateway adapter.
  - Web: controllers and presenters converting outputs to HTTP responses.

---

## Domain Models
Key files:
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/Account.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/AccountTransaction.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/TransactionType.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/gateway/AccountEntityGateway.java

---

## Use Cases
Primary use cases and locations:
- CreateAccountUseCase
- DepositUseCase
- WithdrawUseCase
- GetAccountStatementUseCase

Path:
- acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase

Pattern: input → execute inside Transaction/ReadOnlyTransaction → present result.

---

## REST API (endpoints)
Implemented in acme-bank-app-rest-api (controllers + presenters).

Endpoints:
- POST /api/accounts
  - Controller: CreateAccountController
  - Accepts: accountNumber (current implementation uses request param)
- POST /api/accounts/{accountNumber}/deposit
  - Controller: DepositController
  - Param: amount
- POST /api/accounts/{accountNumber}/withdraw
  - Controller: WithdrawController
  - Param: amount
- GET /api/accounts/{accountNumber}/statement
  - Controller: GetAccountStatementController

Responses: ViewModel; presenters write to HttpServletResponse.

---

## Persistence & Infrastructure
- JPA entities and repositories:
  - acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa/entity
  - AccountRepository (findByNumber, findByNumberForUpdate with pessimistic lock)
- Adapter:
  - AccountEntityGatewayAdapter (domain ↔ entity)
- Transaction implementations:
  - TransactionImpl, ReadOnlyTransactionImpl (Spring @Transactional)

---

## Transactions & Concurrency
- Read/write transaction implementations integrate with Spring `@Transactional`.
- Pessimistic locking used for critical write operations (findByNumberForUpdate).
- Design goal: atomic updates of balances under concurrency.

---

## Build & Run

Requirements:
- Java 21+
- Maven (wrapper included)

Commands:
```
./mvnw clean install -DskipTests
./mvnw -pl acme-bank-app-rest-api -am spring-boot:run
```

Example curl:
```
curl --location 'http://localhost:8080/api/accounts' --form 'accountNumber="<accountNumber>"'
curl --location 'http://localhost:8080/api/accounts/<accountNumber>/deposit' --form 'amount="<amount>"'
curl --location 'http://localhost:8080/api/accounts/<accountNumber>/withdraw' --form 'amount="<amount>"'
curl --location 'http://localhost:8080/api/accounts/<accountNumber>/statement'
```

---

## Tests
Testing stack: JUnit 5, Spring Test, Mockito. Contains unit and integration tests (H2).

Run tests:
```
./mvnw test
```

---

## Contribution
- Follow project conventions.
- Run tests before submitting changes.
- Document API changes.

---

## License
MIT License — see LICENSE and README.md.

---

## Quick Links
- README: README.md
- Main class: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/AcmeBankRestApi.java
- Controllers: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/controller
- Presenters: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/presenter
- ViewModel: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/view/ViewModel.java
- Use cases: acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase
- Domain entities: acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity
- JPA infra: acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa
- Tests: check `src/test` in each module

---

## Diagrams

### Component diagram (Mermaid)
```mermaid
%%{init:{'theme':'default'}}%%
flowchart TB
  subgraph App
    Controllers["Controllers (REST)"]
    Presenters["Presenters (HTTP)"]
    UseCases["Use Cases"]
    Domain["Domain (records)"]
  end

  subgraph Infra
    GatewayAdapter["AccountEntityGatewayAdapter"]
    Repositories["Spring Data Repositories"]
    Entities["JPA Entities"]
    TransactionImpl["TransactionImpl / ReadOnlyTransactionImpl"]
  end

  Controllers -->|calls| UseCases
  UseCases -->|uses ports| Domain
  UseCases -->|calls| GatewayAdapter
  GatewayAdapter --> Repositories
  Repositories --> Entities
  Presenters -->|writes response| Controllers
  UseCases --> TransactionImpl
```

### Sequence diagram: Deposit (Mermaid)
```mermaid
sequenceDiagram
  participant Client
  participant Controller
  participant UseCase
  participant Gateway
  participant Repo
  Client->>Controller: POST /accounts/{id}/deposit
  Controller->>UseCase: deposit(request)
  UseCase->>UseCase: validate & start transaction
  UseCase->>Gateway: findByNumberForUpdate(id)
  Gateway->>Repo: query with PESSIMISTIC_WRITE
  Repo-->>Gateway: AccountEntity
  Gateway-->>UseCase: Domain Account
  UseCase->>UseCase: update balance
  UseCase->>Gateway: save(account)
  Gateway->>Repo: save(entity)
  Repo-->>Gateway: saved entity
  UseCase-->>Controller: result
  Controller-->>Client: HTTP 200 / 201
```

<!-- ...existing code... -->
```// filepath: /Users/giba/Code/acme-bank/WIKI.md
<!-- ...existing code... -->
# Acme Bank — Wiki

> Project documentation for Acme Bank (Spring Boot + Spring Data JPA + Clean Architecture). Page ready for commit.

---

## Table of Contents
- Overview
- Architecture & Modules
- Layers and Responsibilities
- Domain Models
- Use Cases
- REST API (endpoints)
- Persistence & Infrastructure
- Transactions & Concurrency
- Build & Run
- Tests
- Contribution
- License
- Quick Links
- Diagrams

---

## Overview
Acme Bank is a sample banking system demonstrating Clean Architecture using Java 21, Spring Boot and Spring Data JPA. It supports basic operations: account creation, deposit, withdraw and statement. Designed for transactional consistency and concurrent access.

---

## Architecture & Modules
Maven modules:
- acme-bank-core — domain and use cases
- acme-bank-infra-persistence-jpa — JPA/Hibernate adapter
- acme-bank-app-rest-api — Spring Boot application (controllers + presenters)

Flow: controllers (input adapters) → use cases (application) → ports (interfaces) → adapters/infra (JPA) → presenters (HTTP output).

Configuration and wiring under:
- acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/config

---

## Layers and Responsibilities
- Domain: immutable records (Account, AccountTransaction).
- Use Cases: application rules (CreateAccount, Deposit, Withdraw, GetAccountStatement).
- Ports: interfaces for persistence and transactions.
- Adapters:
  - Persistence: JPA entities, repositories, gateway adapter.
  - Web: controllers and presenters converting outputs to HTTP responses.

---

## Domain Models
Key files:
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/Account.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/AccountTransaction.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/TransactionType.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/gateway/AccountEntityGateway.java

---

## Use Cases
Primary use cases and locations:
- CreateAccountUseCase
- DepositUseCase
- WithdrawUseCase
- GetAccountStatementUseCase

Path:
- acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase

Pattern: input → execute inside Transaction/ReadOnlyTransaction → present result.

---

## REST API (endpoints)
Implemented in acme-bank-app-rest-api (controllers + presenters).

Endpoints:
- POST /api/accounts
  - Controller: CreateAccountController
  - Accepts: accountNumber (current implementation uses request param)
- POST /api/accounts/{accountNumber}/deposit
  - Controller: DepositController
  - Param: amount
- POST /api/accounts/{accountNumber}/withdraw
  - Controller: WithdrawController
  - Param: amount
- GET /api/accounts/{accountNumber}/statement
  - Controller: GetAccountStatementController

Responses: ViewModel; presenters write to HttpServletResponse.

---

## Persistence & Infrastructure
- JPA entities and repositories:
  - acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa/entity
  - AccountRepository (findByNumber, findByNumberForUpdate with pessimistic lock)
- Adapter:
  - AccountEntityGatewayAdapter (domain ↔ entity)
- Transaction implementations:
  - TransactionImpl, ReadOnlyTransactionImpl (Spring @Transactional)

---

## Transactions & Concurrency
- Read/write transaction implementations integrate with Spring `@Transactional`.
- Pessimistic locking used for critical write operations (findByNumberForUpdate).
- Design goal: atomic updates of balances under concurrency.

---

## Build & Run

Requirements:
- Java 21+
- Maven (wrapper included)

Commands:
```
./mvnw clean install -DskipTests
./mvnw -pl acme-bank-app-rest-api -am spring-boot:run
```

Example curl:
```
curl --location 'http://localhost:8080/api/accounts' --form 'accountNumber="<accountNumber>"'
curl --location 'http://localhost:8080/api/accounts/<accountNumber>/deposit' --form 'amount="<amount>"'
curl --location 'http://localhost:8080/api/accounts/<accountNumber>/withdraw' --form 'amount="<amount>"'
curl --location 'http://localhost:8080/api/accounts/<accountNumber>/statement'
```

---

## Tests
Testing stack: JUnit 5, Spring Test, Mockito. Contains unit and integration tests (H2).

Run tests:
```
./mvnw test
```

---

## Contribution
- Follow project conventions.
- Run tests before submitting changes.
- Document API changes.

---

## License
MIT License — see LICENSE and README.md.

---

## Quick Links
- README: README.md
- Main class: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/AcmeBankRestApi.java
- Controllers: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/controller
- Presenters: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/presenter
- ViewModel: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/view/ViewModel.java
- Use cases: acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase
- Domain entities: acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity
- JPA infra: acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa
- Tests: check `src/test` in each module

---

## Diagrams

### Component diagram (Mermaid)
```mermaid
%%{init:{'theme':'default'}}%%
flowchart TB
  subgraph App
    Controllers["Controllers (REST)"]
    Presenters["Presenters (HTTP)"]
    UseCases["Use Cases"]
    Domain["Domain (records)"]
  end

  subgraph Infra
    GatewayAdapter["AccountEntityGatewayAdapter"]
    Repositories["Spring Data Repositories"]
    Entities["JPA Entities"]
    TransactionImpl["TransactionImpl / ReadOnlyTransactionImpl"]
  end

  Controllers -->|calls| UseCases
  UseCases -->|uses ports| Domain
  UseCases -->|calls| GatewayAdapter
  GatewayAdapter --> Repositories
  Repositories --> Entities
  Presenters -->|writes response| Controllers
  UseCases --> TransactionImpl
```

### Sequence diagram: Deposit (Mermaid)
```mermaid
sequenceDiagram
  participant Client
  participant Controller
  participant UseCase
  participant Gateway
  participant Repo
  Client->>Controller: POST /accounts/{id}/deposit
  Controller->>UseCase: deposit(request)
  UseCase->>UseCase: validate & start transaction
  UseCase->>Gateway: findByNumberForUpdate(id)
  Gateway->>Repo: query with PESSIMISTIC_WRITE
  Repo-->>Gateway: AccountEntity
  Gateway-->>UseCase: Domain Account
  UseCase->>UseCase: update balance
  UseCase->>Gateway: save(account)
  Gateway->>Repo: save(entity)
  Repo-->>Gateway: saved entity
  UseCase-->>Controller: result
  Controller-->>Client: HTTP 200 / 201
```

<!
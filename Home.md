## Table of Contents
- Overview
- Architecture & Modules
- Layers and Responsibilities
- Domain Models
- Use Cases
- REST API (endpoints)
- Persistence & Infrastructure
- Transactions & Concurrency
- Validation & Error Handling (recommendations)
- Build & Run
- Tests
- Contribution
- License
- Quick Links

---

## Overview
Acme Bank is a sample banking system demonstrating Clean Architecture principles using Java 21, Spring Boot and Spring Data JPA. It supports basic operations: account creation, deposit, withdraw and statement. Designed for transactional consistency and safety under concurrent access.

---

## Architecture & Modules
The project is modularized using Maven and follows ports-and-adapters (Clean Architecture):

- acme-bank-core — domain and use cases
- acme-bank-infra-persistence-jpa — JPA/Hibernate adapter
- acme-bank-app-rest-api — Spring Boot application (controllers + presenters)

Flow: controllers (input adapters) → use cases (application) → ports (interfaces) → adapters/infra (JPA) → presenters (HTTP output).

Wiring/configuration is under:
- acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/config

---

## Layers and Responsibilities
- Domain: immutable records representing Account and AccountTransaction.
- Use Cases: application rules (CreateAccount, Deposit, Withdraw, GetAccountStatement).
- Ports: interfaces for persistence and transactions.
- Adapters:
  - Persistence: JPA entities, repositories, gateway adapter.
  - Web: controllers expose HTTP; presenters convert use case outputs to HTTP responses.

---

## Domain Models
Main domain types:
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/Account.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/AccountTransaction.java
- TransactionType enum and domain gateway interfaces.

---

## Use Cases
Primary use cases:
- CreateAccountUseCase
- DepositUseCase
- WithdrawUseCase
- GetAccountStatementUseCase

Located at:
- acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase

Pattern: input validation → execute inside Transaction/ReadOnlyTransaction → deliver result to Presenter.

---

## REST API (endpoints)
Implemented in acme-bank-app-rest-api (controllers + presenters).

Current endpoints:
- POST /api/accounts
  - Controller: CreateAccountController
  - Currently accepts `accountNumber` as request param (recommend moving to JSON)
- POST /api/accounts/{accountNumber}/deposit
  - Controller: DepositController
  - Param: amount (BigDecimal)
- POST /api/accounts/{accountNumber}/withdraw
  - Controller: WithdrawController
  - Param: amount (BigDecimal)
- GET /api/accounts/{accountNumber}/statement
  - Controller: GetAccountStatementController

Responses use a ViewModel and presenters write directly to HttpServletResponse.

Recommendations:
- Migrate to DTOs with `@RequestBody` + `@Valid`.
- Prefer controllers returning `ResponseEntity` for clear status handling (e.g., 201 Created).

---

## Persistence & Infrastructure
- JPA entities and repositories are in:
  - acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa
- AccountRepository provides findByNumber and findByNumberForUpdate (pessimistic lock).
- AccountEntityGatewayAdapter maps between domain and entity.
- Transaction implementations (TransactionImpl, ReadOnlyTransactionImpl) integrate with Spring `@Transactional`.

---

## Transactions & Concurrency
- Write and read transactions use Spring `@Transactional`.
- Pessimistic locking is used for critical write operations (findByNumberForUpdate).
- Design goal: maintain atomicity for balance updates under high concurrency.

Best practices:
- Keep transactions short.
- Add concurrency integration tests (H2 or testcontainers).
- Consider optimistic strategies for high-contention scenarios if required.

---

## Validation & Error Handling (recommendations)
Current observations:
- Controllers use `@RequestParam` and lack full bean validation.
- Presenters write responses directly and BasePresenter may rethrow RuntimeException on IO errors.

Suggestions:
- Create DTOs with jakarta.validation annotations (e.g., `@NotBlank`, `@NotNull`, `@DecimalMin`).
- Use `@Valid` in controllers and a `@ControllerAdvice` to map validation/business exceptions to consistent HTTP responses.
- Avoid rethrowing raw RuntimeExceptions in web adapters; log and return 500 with friendly message.

---

## Build & Run

Requirements:
- Java 21+
- Maven (wrapper included)

Commands:
- Build:
  ```
  ./mvnw clean install -DskipTests
  ```
- Run REST module:
  ```
  ./mvnw -pl acme-bank-app-rest-api -am spring-boot:run
  ```

Example curl (consider migrating to JSON payloads):
- Create account:
  ```
  curl --location 'http://localhost:8080/api/accounts' --form 'accountNumber="<accountNumber>"'
  ```
- Deposit:
  ```
  curl --location 'http://localhost:8080/api/accounts/<accountNumber>/deposit' --form 'amount="<amount>"'
  ```
- Withdraw:
  ```
  curl --location 'http://localhost:8080/api/accounts/<accountNumber>/withdraw' --form 'amount="<amount>"'
  ```
- Statement:
  ```
  curl --location 'http://localhost:8080/api/accounts/<accountNumber>/statement'
  ```

---

## Tests
Testing stack: JUnit 5, Spring Test, Mockito. Includes unit and integration tests.

Run tests:
```
./mvnw test
```

Recommendations:
- Add integration tests for HTTP endpoints (MockMvc / WebTestClient).
- Add concurrency tests for deposit/withdraw workflows.

---

## Contribution
- Follow the project's Clean Architecture approach.
- Run `./mvnw test` before submitting PRs.
- Document API changes (consider adding OpenAPI/springdoc).
- Include tests for new behaviors.

---

## License
MIT License — see LICENSE and README.md for details.

---

## Quick Links
- README: README.md
- Main class (REST API): acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/AcmeBankRestApi.java
- Controllers: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/controller
- Presenters: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/presenter
- ViewModel: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/view/ViewModel.java
- Use cases: acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase
- Domain entities: acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity
- JPA infra: acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa
- Tests: check `src/test` in each module

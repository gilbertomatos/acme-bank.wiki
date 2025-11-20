**[en-us]***
---

## ✨ Overview

**Acme Bank** is a small yet production-like banking system that demonstrates how to apply **Clean Architecture principles** in a modern Java application.

It provides basic banking operations:

- 📓 Create account
- 💰 Deposit
- 💸 Withdraw
- 🧾 Transaction history (statement)

All operations are designed to be **thread-safe** and **transactionally consistent**, even under **high concurrency** (many users transferring money simultaneously).

---

## 🧱 Architecture

This project follows the **Clean Architecture** pattern to achieve separation of concerns and high testability.

---

## 🧩 Tech Stack

| Category    | Technology                    |
|-------------|-------------------------------|
| 🧠 Language | Java 21                       |
| ⚙️ Framework | Spring Boot 3                 |
| 💾 Persistence | Spring Data JPA (Hibernate)   |
| 🧱 Database | H2 (in-memory)                |
| 🧰 Build Tool | Maven                         |
| 🧪 Testing  | JUnit 5, Spring Test, Mockito |

---

## 💡 Key Features

✅ **Immutability** with Java **Records** in the domain layer  
✅ **Pessimistic locking** for critical operations  
✅ **Transactional consistency**  
✅ **Spring Data JPA repositories** for persistence

---

## 🧠 Key Learnings

- Applying **Clean Architecture** in a real-world scenario  
- Designing **immutable domain models** using Records  
- Using **pessimistic locking** with Spring Data JPA  
- Ensuring **data consistency** under high concurrency

---

## 🚀 Running the Application — Prerequisites

- Java 21+
- Maven 3.9+

Steps

#### How to run
```bash
./mvnw clean install -DskipTests
./mvnw -pl acme-bank-app-rest-api -am spring-boot:run
```

#### How to create an account:
```bash
curl --location 'http://localhost:8080/api/accounts' --form 'accountNumber="<accountNumber>"'
```

#### How to make a deposit:
```bash
curl --location 'http://localhost:8080/api/accounts/<account number>/deposit' --form 'amount="<amount>"'
```

#### How to get the account statement:
```bash
curl --location 'http://localhost:8080/api/accounts/<account number>/statement'
```

#### How to make a withdrawal:
```bash
curl --location 'http://localhost:8080/api/accounts/<account number>/withdraw' --form 'amount="<amount>"'
```

---

📜 License

This project is open-source under the MIT License.  
Feel free to use, modify, and share it.

“Clean architecture is about independence: from frameworks, databases, UI, and external changes.”  
— Robert C. Martin (Uncle Bob)

---

[![Java CI with Maven](https://github.com/gilbertomatos/acme-bank/actions/workflows/maven.yml/badge.svg)](https://github.com/gilbertomatos/acme-bank/actions/workflows/maven.yml)

---
**[pt-br]**
---

## Sumário
- Visão Geral
- Arquitetura & Módulos
- Camadas e Responsabilidades
- Modelos de Domínio
- Casos de Uso (Use Cases)
- API REST (endpoints)
- Persistência e Infraestrutura
- Transações e Concorrência
- Validação e Tratamento de Erros (recomendações)
- Execução e Build
- Testes
- Contribuição
- Licença
- Links rápidos

---

## Visão Geral
Acme Bank é um exemplo de sistema bancário que demonstra princípios de Clean Architecture usando Java 21, Spring Boot e Spring Data JPA. Oferece operações básicas: criação de conta, depósito, saque e extrato. Projetado para consistência transacional e segurança em cenários concorrentes.

---

## Arquitetura & Módulos
O projeto é modularizado com Maven e segue separação em camadas (ports/adapters):

- acme-bank-core — domínio e use cases
- acme-bank-infra-persistence-jpa — adapter JPA/Hibernate
- acme-bank-app-rest-api — aplicação Spring Boot (controllers + presenters)

Arquitetura: controllers (adapters de entrada) → use cases (aplicação) → portas (interfaces) → adaptadores/infraestrutura (JPA) → presenters (adapters de saída para HTTP).

Configuração de wiring (use cases, adapters) em:
- acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/config

---

## Camadas e Responsabilidades
- Domain: Entidades imutáveis (records) que representam Account e AccountTransaction.
- Use Cases: Regras de aplicação (CreateAccount, Deposit, Withdraw, GetAccountStatement).
- Ports: Interfaces que definem operações de persistência e transação.
- Adapters:
  - Persistence: AccountEntity, TransactionEntity, AccountRepository, AccountEntityGatewayAdapter.
  - Web: Controllers e Presenters que expõem HTTP e convertem para ViewModel.

---

## Modelos de Domínio
Principais classes/records:
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/Account.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/AccountTransaction.java
- acme-bank-core/.../TransactionType.java
- Porta: acme-bank-core/src/main/java/dev/giba/acmebank/domain/gateway/AccountEntityGateway.java

---

## Casos de Uso (Use Cases)
Principais use cases:
- CreateAccountUseCase
- DepositUseCase
- WithdrawUseCase
- GetAccountStatementUseCase

Localização: acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase

Padrão: validação de entrada → execução dentro de uma Transaction/ReadOnlyTransaction → resultado entregue a um Presenter.

---

## API REST (endpoints)
Implementação em acme-bank-app-rest-api (controllers + presenters).

Endpoints atuais (exemplos):
- POST /api/accounts
  - Controller: CreateAccountController
  - Payload: atualmente usa request param `accountNumber` (recomendado migrar para JSON)
- POST /api/accounts/{accountNumber}/deposit
  - Controller: DepositController
  - Param: amount (BigDecimal)
- POST /api/accounts/{accountNumber}/withdraw
  - Controller: WithdrawController
  - Param: amount (BigDecimal)
- GET /api/accounts/{accountNumber}/statement
  - Controller: GetAccountStatementController

Formato de resposta: ViewModel (acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/view/ViewModel.java). Presenters escrevem diretamente no HttpServletResponse.

Recomendações:
- Migrar para DTOs via `@RequestBody` com `@Valid`.
- Retornar `ResponseEntity` do controller para clareza em status e headers (e.g., 201 Created).

---

## Persistência e Infraestrutura
- Entities JPA:
  - acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa/entity
- Repositório:
  - AccountRepository (findByNumber, findByNumberForUpdate com pessimistic lock)
- Adapter:
  - AccountEntityGatewayAdapter — converte domain ↔ entity.
- Configuração JPA e properties localizados nos módulos relevantes.

---

## Transações e Concorrência
- TransactionImpl e ReadOnlyTransactionImpl usam @Transactional (infração jpa module).
- Uso de pessimistic locking para operações de escrita críticas (findByNumberForUpdate).
- Conceito: garantir atomicidade nas atualizações de saldo em alto throughput.

Boas práticas:
- Testar cenários concorrentes com integração (H2 ou teste contêiner).
- Evitar longas transações; manter operações pequenas e idempotentes quando possível.

---

## Validação e Tratamento de Erros (recomendações)
Observações atuais:
- Controllers aceitam parametros via @RequestParam e não aplicam validação Bean Validation completa.
- Presenters escrevem diretamente no HttpServletResponse e BasePresenter relança RuntimeException em IOExceptions.

Sugestões:
- Criar DTOs com javax.validation (jakarta.validation) — ex.: CreateAccountDto { @NotBlank accountNumber } / AmountDto { @NotNull @DecimalMin("0.01") BigDecimal amount }.
- Usar `@Valid` nos controllers e `@ControllerAdvice` para mapear erros de validação/exceções de negócio para respostas HTTP consistentes.
- Evitar relançar RuntimeException em camadas web; logar e retornar 500 com mensagem amigável.

---

## Execução e Build

Requisitos:
- Java 21+
- Maven (uso do wrapper)

Comandos:
- Build:
  ```
  ./mvnw clean install -DskipTests
  ```
- Rodar módulo web:
  ```
  ./mvnw -pl acme-bank-app-rest-api -am spring-boot:run
  ```

Exemplos curl (recomenda-se migrar para JSON-based payloads):
- Criar conta:
  ```
  curl --location 'http://localhost:8080/api/accounts' --form 'accountNumber="<accountNumber>"'
  ```
- Depositar:
  ```
  curl --location 'http://localhost:8080/api/accounts/<accountNumber>/deposit' --form 'amount="<amount>"'
  ```
- Sacar:
  ```
  curl --location 'http://localhost:8080/api/accounts/<accountNumber>/withdraw' --form 'amount="<amount>"'
  ```
- Extrato:
  ```
  curl --location 'http://localhost:8080/api/accounts/<accountNumber>/statement'
  ```

---

## Testes
Stack: JUnit 5, Spring Test, Mockito. Existem testes unitários e de integração (H2).

Executar todos os testes:
```
./mvnw test
```

Recomenda-se:
- Adicionar testes de integração para endpoints (MockMvc / WebTestClient).
- Testes de concorrência para operações de transferência/depósito/saque.

---

## Contribuição
- Siga o estilo de Clean Architecture do projeto.
- Execute `./mvnw test` antes de abrir PR.
- Documente mudanças de API e contratos (OpenAPI/springdoc recomendado).
- Adicione testes cobrindo novos comportamentos.

---

## Licença
MIT License — ver arquivo LICENSE / README.md para detalhes.

---

## Links rápidos (arquivos importantes)
- README: README.md
- Classe principal (REST API): acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/AcmeBankRestApi.java
- Controllers: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/controller
- Presenters: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/presenter
- ViewModel: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/view/ViewModel.java
- Use cases: acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase
- Domain entities: acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity
- JPA infra: acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa
- Tests: procurar `src/test` em cada módulo


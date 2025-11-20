## Sumário
- Visão Geral
- Arquitetura & Módulos
- Camadas e Responsabilidades
- Modelos de Domínio
- Casos de Uso
- API REST (endpoints)
- Persistência & Infraestrutura
- Transações & Concorrência
- Build & Execução
- Testes
- Contribuição
- Licença
- Links Rápidos
- Diagramas

---

## Visão Geral
Acme Bank é um sistema bancário de exemplo que demonstra princípios de Clean Architecture usando Java 21, Spring Boot e Spring Data JPA. Suporta operações básicas: criação de conta, depósito, saque e extrato. Projetado para consistência transacional e acesso concorrente.

---

## Arquitetura & Módulos
Módulos Maven:
- acme-bank-core — domínio e casos de uso
- acme-bank-infra-persistence-jpa — adaptador JPA/Hibernate
- acme-bank-app-rest-api — aplicação Spring Boot (controllers + presenters)

Fluxo: controllers (adapters de entrada) → use cases (aplicação) → ports (interfaces) → adapters/infra (JPA) → presenters (saída HTTP).

Configuração e wiring em:
- acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/config

---

## Camadas e Responsabilidades
- Domínio: records imutáveis (Account, AccountTransaction).
- Casos de Uso: regras de aplicação (CreateAccount, Deposit, Withdraw, GetAccountStatement).
- Ports: interfaces para persistência e transações.
- Adaptadores:
  - Persistência: entidades JPA, repositórios, gateway adapter.
  - Web: controllers e presenters que convertem saída para HTTP.

---

## Modelos de Domínio
Arquivos principais:
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/Account.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/AccountTransaction.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity/TransactionType.java
- acme-bank-core/src/main/java/dev/giba/acmebank/domain/gateway/AccountEntityGateway.java

---

## Casos de Uso
Casos de uso primários e localização:
- CreateAccountUseCase
- DepositUseCase
- WithdrawUseCase
- GetAccountStatementUseCase

Caminho:
- acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase

Padrão: entrada → execução dentro de Transaction/ReadOnlyTransaction → apresentação do resultado.

---

## API REST (endpoints)
Implementado em acme-bank-app-rest-api (controllers + presenters).

Endpoints:
- POST /api/accounts
  - Controller: CreateAccountController
  - Aceita: accountNumber (implementação atual usa request param)
- POST /api/accounts/{accountNumber}/deposit
  - Controller: DepositController
  - Parâmetro: amount
- POST /api/accounts/{accountNumber}/withdraw
  - Controller: WithdrawController
  - Parâmetro: amount
- GET /api/accounts/{accountNumber}/statement
  - Controller: GetAccountStatementController

Respostas utilizam ViewModel; presenters escrevem no HttpServletResponse.

---

## Persistência & Infraestrutura
- Entidades JPA e repositórios:
  - acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa/entity
  - AccountRepository (findByNumber, findByNumberForUpdate com lock pessimista)
- Adapter:
  - AccountEntityGatewayAdapter (domain ↔ entity)
- Implementações de transação:
  - TransactionImpl, ReadOnlyTransactionImpl (Spring `@Transactional`)

---

## Transações & Concorrência
- Implementações de leitura/escrita integram com Spring `@Transactional`.
- Lock pessimista usado em operações críticas de escrita (findByNumberForUpdate).
- Objetivo: atualizações atômicas de saldo em cenários concorrentes.

---

## Build & Execução

Requisitos:
- Java 21+
- Maven (wrapper incluído)

Comandos:
```
./mvnw clean install -DskipTests
./mvnw -pl acme-bank-app-rest-api -am spring-boot:run
```

Exemplos curl:
```
curl --location 'http://localhost:8080/api/accounts' --form 'accountNumber="<accountNumber>"'
curl --location 'http://localhost:8080/api/accounts/<accountNumber>/deposit' --form 'amount="<amount>"'
curl --location 'http://localhost:8080/api/accounts/<accountNumber>/withdraw' --form 'amount="<amount>"'
curl --location 'http://localhost:8080/api/accounts/<accountNumber>/statement'
```

---

## Testes
Stack de testes: JUnit 5, Spring Test, Mockito. Contém testes unitários e de integração (H2).

Executar testes:
```
./mvnw test
```

---

## Contribuição
- Siga as convenções do projeto.
- Execute os testes antes de submeter alterações.
- Documente mudanças de API.

---

## Licença
MIT License — ver LICENSE e README.md para detalhes.

---

## Links Rápidos
- README: README.md
- Classe principal (REST API): acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/AcmeBankRestApi.java
- Controllers: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/controller
- Presenters: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/presenter
- ViewModel: acme-bank-app-rest-api/src/main/java/dev/giba/acmebank/view/ViewModel.java
- Use cases: acme-bank-core/src/main/java/dev/giba/acmebank/application/usecase
- Entidades de domínio: acme-bank-core/src/main/java/dev/giba/acmebank/domain/entity
- Infra JPA: acme-bank-infra-persistence-jpa/src/main/java/dev/giba/acmebank/infra/persistence/jpa
- Tests: ver `src/test` em cada módulo

---

## Diagramas

### Diagrama de componentes (Mermaid)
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

  Controllers -->|chama| UseCases
  UseCases -->|usa ports| Domain
  UseCases -->|chama| GatewayAdapter
  GatewayAdapter --> Repositories
  Repositories --> Entities
  Presenters -->|escreve resposta| Controllers
  UseCases --> TransactionImpl
```

### Diagrama de sequência: Depósito (Mermaid)
```mermaid
sequenceDiagram
  participant Cliente
  participant Controller
  participant UseCase
  participant Gateway
  participant Repo
  Cliente->>Controller: POST /accounts/{id}/deposit
  Controller->>UseCase: deposit(request)
  UseCase->>UseCase: validação & início de transação
  UseCase->>Gateway: findByNumberForUpdate(id)
  Gateway->>Repo: consulta com PESSIMISTIC_WRITE
  Repo-->>Gateway: AccountEntity
  Gateway-->>UseCase: Account (domínio)
  UseCase->>UseCase: atualiza saldo
  UseCase->>Gateway: save(account)
  Gateway->>Repo: save(entity)
  Repo-->>Gateway: entidade salva
  UseCase-->>Controller: resultado
  Controller-->>Cliente: HTTP 200 / 201
```
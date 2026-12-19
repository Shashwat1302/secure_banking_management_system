# Secure Banking System Backend

A REST backend for core banking operations, built with **Java 17 and Spring Boot 4**. It covers JWT authentication, account management, deposits, withdrawals and transfers, a transaction ledger with rule-based fraud flagging, card-style payments with a 2% cashback, and a top-spenders report.

---

## Table of contents

1. [Features](#1-features)
2. [Technical specification](#2-technical-specification)
3. [Project structure](#3-project-structure)
4. [Local setup (end to end)](#4-local-setup-end-to-end)
5. [API reference](#5-api-reference)
6. [High-level design (HLD)](#6-high-level-design-hld)
7. [Low-level design (LLD)](#7-low-level-design-lld)
8. [Application flow diagram](#8-application-flow-diagram)
9. [Known limitations](#9-known-limitations)
10. [Future improvements](#10-future-improvements)
11. [Author](#11-author)

---

## 1. Features

| Area | What it does |
|---|---|
| Authentication | Register and log in. Passwords are hashed with BCrypt. Every login returns a signed JWT (HS384, 1 hour by default). |
| Security | Stateless Spring Security filter chain. Everything except `/api/auth/**` needs a `Bearer` token. 401 and 403 errors come back as JSON. |
| Accounts | Create an account, fetch one, list all. |
| Money movement | Deposit, withdraw, transfer between two accounts, with amount and balance checks. |
| Transactions | Every deposit, withdrawal and transfer is written to a ledger. History can be fetched per account. |
| Fraud detection | Each new transaction is checked against two rules: a large transfer (≥ 10,000) and high velocity (an account already has 3 or more transactions in the last minute). Matches are flagged, not blocked. |
| Payments and cashback | Pay from an account, get a payment id, look up its status. A 2% cashback (rounded down) is computed per payment. |
| Analytics | Top N accounts by total completed payment amount. |
| Error handling | `@RestControllerAdvice` turns exceptions into a consistent JSON error body. |

---

## 2. Technical specification

### 2.1 Stack

| Layer | Technology | Version (from `pom.xml`) |
|---|---|---|
| Language | Java | 17 (source/target). Builds and runs on 17+; verified on JDK 21. |
| Framework | Spring Boot (`spring-boot-starter-parent`) | 4.0.4 |
| Web | `spring-boot-starter-webmvc` (embedded Tomcat) | managed by Boot |
| Security | `spring-boot-starter-security` | managed by Boot |
| JWT | `io.jsonwebtoken:jjwt-api / jjwt-impl / jjwt-jackson` | 0.12.7 |
| Persistence | `spring-boot-starter-data-jpa` (Hibernate ORM) | managed by Boot |
| Database | MySQL (`com.mysql:mysql-connector-j`) | MySQL 8.x recommended |
| Boilerplate | Lombok | managed by Boot |
| Build | Maven, via the bundled wrapper (`mvnw`) | Maven 3.9.14 |
| Tests | `spring-boot-starter-*-test` (JUnit 5) | managed by Boot |

### 2.2 Runtime characteristics

| Property | Value |
|---|---|
| Server port | `8080` (Spring default) |
| Session model | Stateless (`SessionCreationPolicy.STATELESS`), CSRF disabled, form login and HTTP Basic disabled |
| Token | JWT signed with HMAC (key from `app.jwt.secret`), claims: `sub` = username, `role`, `iat`, `exp` |
| Token lifetime | `app.jwt.expiration` = 3,600,000 ms (1 hour) |
| Password hashing | `BCryptPasswordEncoder` (strength 10) |
| Schema management | `spring.jpa.hibernate.ddl-auto=update`. Hibernate creates and updates tables on startup. No migration tool. |
| Background jobs | `@EnableScheduling`, two cashback jobs (every 10 s and every 60 s) |
| Money type | `double` |

### 2.3 Configuration (`src/main/resources/application.properties`)

| Key | Default | Meaning |
|---|---|---|
| `spring.datasource.url` | `jdbc:mysql://localhost:3306/banking_system` | JDBC URL. The database must exist before startup. |
| `spring.datasource.username` | `root` | DB user |
| `spring.datasource.password` | `root` | DB password |
| `spring.jpa.hibernate.ddl-auto` | `update` | Auto-create and update tables |
| `spring.jpa.show-sql` | `true` | Log every SQL statement |
| `app.jwt.secret` | a long plain-text string | HMAC key. Base64 is tried first, then raw UTF-8 bytes. Must be at least 48 bytes for HS384. |
| `app.jwt.expiration` | `3600000` | Token lifetime in ms |
| `app.fraud.large-transfer-threshold` | `10000` | Transfers at or above this are flagged |
| `app.fraud.max-transactions-per-minute` | `3` | An account with this many transactions in the last 60 s gets its next one flagged |

Any key can be overridden without editing the file, using Spring's relaxed binding, for example `SPRING_DATASOURCE_PASSWORD=secret` or `--app.jwt.expiration=600000`.

---

## 3. Project structure

```
Secure_banking_System/
├── README.md
└── banking-system/                     ← Maven project root (run all commands here)
    ├── mvnw, mvnw.cmd, .mvn/           ← Maven wrapper
    ├── pom.xml
    └── src/
        ├── main/java/net/javalearn/banking/
        │   ├── BankingSystemApplication.java   ← entry point, @EnableScheduling
        │   ├── config/        SecurityConfig, ApplicationConfig (auth provider, BCrypt)
        │   ├── security/      JwtService, JwtAuthenticationFilter, CustomUserDetailsService,
        │   │                  JwtAuthenticationEntryPoint (401), JwtAccessDeniedHandler (403)
        │   ├── controller/    AuthController, AccountController, TransactionController, PaymentController
        │   ├── service/       AuthService, AccountService, TransactionService, PaymentService
        │   ├── service/impl/  *ServiceImpl, CashbackScheduler
        │   ├── scheduler/     PaymentScheduler
        │   ├── repository/    UserRepository, AccountRepository, TransactionRepository, PaymentRepository
        │   ├── entity/        User, Account, Transaction, Payment
        │   ├── dto/           AuthRequest, RegisterRequest, AuthResponse, AccountDto, ApiErrorResponse
        │   ├── mapper/        AccountMapper
        │   ├── enums/         PaymentStatus
        │   └── exception/     GlobalExceptionHandler, ResourceNotFoundException
        ├── main/resources/application.properties
        └── test/java/.../BankingSystemApplicationTests.java   ← context-load test
```

---

## 4. Local setup (end to end)

These steps were run against this codebase: the build, the test, startup and every `curl` call in 4.6 behave as shown.

### 4.1 Prerequisites

| Tool | Version | Check |
|---|---|---|
| JDK | 17 or newer | `java -version` |
| MySQL | 8.x (or MariaDB 10.6+) running locally, **or** Docker | `mysql --version` / `docker --version` |
| Git | any | `git --version` |
| curl or Postman | any | for calling the API |

Maven does not need to be installed. The project ships with the Maven wrapper.

### 4.2 Clone

```bash
git clone https://github.com/Shashwat1302/secure_banking_management_system.git
cd secure_banking_management_system
```

### 4.3 Start MySQL and create the database

The JDBC URL does not create the database for you, so `banking_system` must exist before the app starts. Tables are created by Hibernate.

**Option A: Docker (quickest)**

```bash
docker run -d --name banking-mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=banking_system \
  -p 3306:3306 \
  mysql:8.4
# wait ~20 s for the first start, then check:
docker exec banking-mysql mysqladmin -uroot -proot ping
```

**Option B: MySQL installed locally**

```bash
mysql -u root -p
```

```sql
CREATE DATABASE IF NOT EXISTS banking_system;
-- optional: a dedicated user instead of root
CREATE USER 'bank'@'localhost' IDENTIFIED BY 'bankpass';
GRANT ALL PRIVILEGES ON banking_system.* TO 'bank'@'localhost';
FLUSH PRIVILEGES;
```

### 4.4 Configure

The defaults in `application.properties` match Option A (`root` / `root` on `localhost:3306`). If yours differ, either edit the file or export environment variables before running:

```bash
export SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/banking_system
export SPRING_DATASOURCE_USERNAME=bank
export SPRING_DATASOURCE_PASSWORD=bankpass
# recommended: your own JWT key (≥ 48 bytes), e.g.
export APP_JWT_SECRET=$(openssl rand -base64 64 | tr -d '\n')
```

On Windows PowerShell use `$env:SPRING_DATASOURCE_PASSWORD="bankpass"`.

### 4.5 Build, test and run

```bash
# macOS / Linux
./mvnw clean package          # compiles and runs the test (needs MySQL up)
./mvnw spring-boot:run        # or: java -jar target/banking-system-0.0.1-SNAPSHOT.jar

# Windows
mvnw.cmd clean package
mvnw.cmd spring-boot:run
```

To build without a database, skip the test: `./mvnw clean package -DskipTests`.

You should see `Started BankingSystemApplication in … seconds` and Tomcat on port 8080. A warning about "Global AuthenticationManager configured with an AuthenticationProvider bean" is expected and harmless.

### 4.6 Smoke test the whole flow

```bash
BASE=http://localhost:8080

# 1. Register (role is optional, defaults to ROLE_USER)
curl -s -X POST $BASE/api/auth/register -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"secret123"}'

# 2. Log in and keep the token
TOKEN=$(curl -s -X POST $BASE/api/auth/login -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"secret123"}' | sed -E 's/.*"token":"([^"]+)".*/\1/')
AUTH="Authorization: Bearer $TOKEN"

# 3. Without a token you get 401
curl -s $BASE/api/accounts
# {"status":401,"error":"Unauthorized","message":"Authentication required. Please provide a valid Bearer token.","path":"/api/accounts"}

# 4. Create two accounts
curl -s -X POST $BASE/api/accounts -H "$AUTH" -H 'Content-Type: application/json' \
  -d '{"accountHolderName":"Alice","balance":20000}'      # {"id":1,...,"balance":20000.0}
curl -s -X POST $BASE/api/accounts -H "$AUTH" -H 'Content-Type: application/json' \
  -d '{"accountHolderName":"Bob","balance":500}'          # {"id":2,...}

# 5. Deposit, withdraw, transfer
curl -s -X PUT $BASE/api/accounts/1/deposit  -H "$AUTH" -H 'Content-Type: application/json' -d '{"amount":1000}'
curl -s -X PUT $BASE/api/accounts/1/withdraw -H "$AUTH" -H 'Content-Type: application/json' -d '{"amount":200}'
curl -s -X PUT $BASE/api/accounts/transfer   -H "$AUTH" -H 'Content-Type: application/json' \
  -d '{"sourceId":1,"targetId":2,"amount":12000}'

# 6. Ledger and fraud flags (the 12,000 transfer is flagged "Large transfer detected")
curl -s $BASE/api/transactions/1 -H "$AUTH"
curl -s $BASE/api/transactions/fraud/flagged -H "$AUTH"

# 7. Pay, then look up the payment
PID=$(curl -s -X POST "$BASE/api/payments/pay?accountId=1&amount=1000" -H "$AUTH")
curl -s $BASE/api/payments/$PID -H "$AUTH"

# 8. Top spenders
curl -s "$BASE/api/accounts/top-spenders?n=5" -H "$AUTH"   # ["account1(1000.00)","account2(0.00)"]
```

### 4.7 Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Communications link failure` at startup | MySQL is not running or not on `localhost:3306`. Start it, or set `SPRING_DATASOURCE_URL`. |
| `Unknown database 'banking_system'` | Create it (4.3), or append `?createDatabaseIfNotExist=true` to the JDBC URL. |
| `Access denied for user 'root'@'localhost'` | Wrong credentials. Set `SPRING_DATASOURCE_USERNAME` / `PASSWORD`. |
| `Public Key Retrieval is not allowed` | Add `?allowPublicKeyRetrieval=true&useSSL=false` to the JDBC URL (local dev only). |
| `Port 8080 was already in use` | Run with `--server.port=8081`, or stop the other process. |
| `WeakKeyException` on login | `app.jwt.secret` is shorter than 48 bytes. Use a longer key. |
| 401 on every call | Token missing, malformed, expired (1 h), or the header is not exactly `Authorization: Bearer <token>`. |
| Build fails with `release version 17 not supported` | Your JDK is older than 17. Point `JAVA_HOME` to 17+. |

---

## 5. API reference

All endpoints except `/api/auth/**` need `Authorization: Bearer <token>`. Request and response bodies are JSON unless stated.

### 5.1 Auth

| Method | Path | Body | Success | Errors |
|---|---|---|---|---|
| POST | `/api/auth/register` | `{"username","password","role?"}` | 200 `{token, username, role, message}` | 400 missing field, 409 username taken |
| POST | `/api/auth/login` | `{"username","password"}` | 200 `{token, username, role, message}` | 400 missing field, 401 bad credentials |

`role` is normalised to upper case with a `ROLE_` prefix (`admin` becomes `ROLE_ADMIN`). Default is `ROLE_USER`.

### 5.2 Accounts and money movement

| Method | Path | Body / params | Success | Errors |
|---|---|---|---|---|
| POST | `/api/accounts` | `{"accountHolderName","balance"}` | 201 `AccountDto` | |
| GET | `/api/accounts` | | 200 `AccountDto[]` | |
| GET | `/api/accounts/{id}` | | 200 `AccountDto` | 404 |
| PUT | `/api/accounts/{id}/deposit` | `{"amount"}` | 200 updated `AccountDto` | 400 amount ≤ 0, 404 |
| PUT | `/api/accounts/{id}/withdraw` | `{"amount"}` | 200 updated `AccountDto` | 400 amount ≤ 0 or insufficient balance, 404 |
| PUT | `/api/accounts/transfer` | `{"sourceId","targetId","amount"}` | 200 source `AccountDto` | 400 amount ≤ 0, same account, insufficient balance; 404 |
| GET | `/api/accounts/top-spenders?n=5` | `n` query param | 200 `["account1(1000.00)", ...]` | |

`AccountDto` = `{ "id": 1, "accountHolderName": "Alice", "balance": 20000.0 }`

### 5.3 Transactions

| Method | Path | Success |
|---|---|---|
| GET | `/api/transactions/{accountId}` | 200 `Transaction[]` where the account is source or target |
| GET | `/api/transactions/fraud/flagged` | 200 all flagged transactions |
| GET | `/api/transactions/fraud/flagged/{accountId}` | 200 flagged transactions for one account |

`Transaction` = `{id, type: DEPOSIT|WITHDRAW|TRANSFER, amount, sourceAccountId, targetAccountId, timestamp, fraudFlagged, fraudReason}`

### 5.4 Payments

| Method | Path | Params | Success | Errors |
|---|---|---|---|---|
| POST | `/api/payments/pay` | query: `accountId`, `amount` | 200 plain text payment id, e.g. `payment1797693534095` | 400 insufficient balance, 404 account |
| GET | `/api/payments/{paymentId}` | | 200 `Payment` | 404 `{"message":"Payment not found"}` |

`Payment` = `{id, paymentId, accountId, amount, cashbackAmount, cashbackTime, status: PENDING|COMPLETED}`

### 5.5 Error format

```json
{
  "timestamp": "2026-12-19T15:18:54.032",
  "status": 400,
  "error": "Bad Request",
  "message": "Insufficient balance",
  "path": "/api/accounts/1/withdraw"
}
```

| Exception | HTTP status |
|---|---|
| `ResourceNotFoundException` | 404 |
| `IllegalArgumentException`, `IllegalStateException` | 400 |
| `ResponseStatusException` | its own status (400 / 401 / 409) |
| no or invalid token (entry point) | 401 |
| access denied (handler) | 403 |
| anything else | 500 "Unexpected server error" |

---

## 6. High-level design (HLD)

### 6.1 System context

```mermaid
flowchart LR
    Client["Client<br/>(Postman, curl, web or mobile app)"]
    subgraph App["Banking System (Spring Boot, port 8080)"]
        API["REST API"]
        Jobs["Scheduled jobs<br/>(cashback)"]
    end
    DB[("MySQL<br/>banking_system")]

    Client -- "HTTPS / JSON<br/>Bearer JWT" --> API
    API -- "JPA / JDBC" --> DB
    Jobs -- "JPA / JDBC" --> DB
```

### 6.2 Layered architecture

```mermaid
flowchart TB
    C([HTTP request]) --> SEC

    subgraph SEC["Security layer"]
        F["JwtAuthenticationFilter"] --> SC["SecurityContext"]
        EP["JwtAuthenticationEntryPoint (401)"]
        AD["JwtAccessDeniedHandler (403)"]
    end

    SEC --> CTRL

    subgraph CTRL["Controller layer"]
        AC["AuthController<br/>/api/auth"]
        ACC["AccountController<br/>/api/accounts"]
        TC["TransactionController<br/>/api/transactions"]
        PC["PaymentController<br/>/api/payments"]
    end

    CTRL --> SVC

    subgraph SVC["Service layer"]
        AS["AuthService"]
        ACS["AccountService"]
        TS["TransactionService<br/>+ fraud rules"]
        PS["PaymentService"]
        JS["JwtService"]
    end

    subgraph SCH["Schedulers"]
        S1["PaymentScheduler (10 s)"]
        S2["CashbackScheduler (60 s)"]
    end

    SVC --> REPO
    SCH --> REPO

    subgraph REPO["Repository layer (Spring Data JPA)"]
        UR["UserRepository"]
        AR["AccountRepository"]
        TR["TransactionRepository"]
        PR["PaymentRepository"]
    end

    REPO --> DB[("MySQL")]

    GEH["GlobalExceptionHandler"] -. "maps exceptions to JSON" .- CTRL
```

### 6.3 Components and responsibilities

| Component | Responsibility |
|---|---|
| Security layer | Reads the `Authorization` header, validates the JWT, loads the user and puts it in the `SecurityContext`. Rejects unauthenticated calls with JSON 401. |
| Controllers | Map HTTP to service calls, parse path, body and query params, set status codes. No business logic. |
| `AuthService` | Validates input, checks for duplicate usernames, hashes passwords, issues tokens. |
| `AccountService` | Account CRUD, deposit, withdraw, transfer rules (amount > 0, sufficient balance, distinct accounts), top-spenders report. Records each movement through `TransactionService`. |
| `TransactionService` | Writes ledger rows and runs the fraud rules before saving. Serves history and flagged lists. |
| `PaymentService` | Debits the account, computes 2% cashback, stores a `Payment`, returns its id. |
| Schedulers | Poll for `PENDING` payments whose cashback time has passed, credit the cashback, mark them `COMPLETED`. |
| Repositories | Spring Data JPA interfaces. Queries are derived from method names. |
| `GlobalExceptionHandler` | One place that turns exceptions into the standard error body. |

### 6.4 Deployment view (local)

```mermaid
flowchart LR
    subgraph Dev["Developer machine"]
        JVM["JVM 17+<br/>banking-system-0.0.1-SNAPSHOT.jar<br/>Tomcat :8080"]
        MySQL[("MySQL 8 :3306<br/>(local or Docker)")]
        Tool["Postman / curl"]
    end
    Tool -->|HTTP :8080| JVM
    JVM -->|JDBC :3306| MySQL
```

The app holds no session state, so several instances can run behind a load balancer against one database. The cashback schedulers would then run on every instance (see section 9).

---

## 7. Low-level design (LLD)

### 7.1 Data model (ER diagram)

Tables are generated by Hibernate from the entities. There are no foreign-key constraints: accounts are referenced by plain `Long` ids, and users are not linked to accounts.

```mermaid
erDiagram
    USERS {
        BIGINT id PK
        VARCHAR username UK "not null"
        VARCHAR password "BCrypt hash, not null"
        VARCHAR role "ROLE_USER / ROLE_ADMIN, not null"
    }
    ACCOUNTS {
        BIGINT id PK
        VARCHAR account_holder_name
        DOUBLE balance
    }
    TRANSACTIONS {
        BIGINT id PK
        VARCHAR type "DEPOSIT / WITHDRAW / TRANSFER"
        DOUBLE amount
        BIGINT source_account_id "logical ref to accounts.id"
        BIGINT target_account_id "logical ref, null unless TRANSFER"
        DATETIME timestamp
        BIT fraud_flagged
        VARCHAR fraud_reason
    }
    PAYMENTS {
        BIGINT id PK
        VARCHAR payment_id "payment + epoch millis"
        BIGINT account_id "logical ref to accounts.id"
        DOUBLE amount
        DOUBLE cashback_amount
        DATETIME cashback_time
        VARCHAR status "PENDING / COMPLETED"
    }

    ACCOUNTS ||--o{ TRANSACTIONS : "source of"
    ACCOUNTS |o--o{ TRANSACTIONS : "target of"
    ACCOUNTS ||--o{ PAYMENTS : "pays"
```

### 7.2 Class diagram

```mermaid
classDiagram
    direction LR

    class AuthController {
        +register(RegisterRequest) AuthResponse
        +login(AuthRequest) AuthResponse
    }
    class AccountController {
        +addAccount(AccountDto)
        +getAccountByID(Long)
        +getAllAccounts()
        +deposit(Long, Map)
        +withdraw(long, Map)
        +transfer(Map)
        +getTopSpenders(int)
    }
    class TransactionController {
        +getTransactionsByAccountId(Long)
        +getFlaggedTransactions()
        +getFlaggedTransactionsByAccountId(Long)
    }
    class PaymentController {
        +pay(Long, double) String
        +getStatus(String)
    }

    class AuthService {
        <<interface>>
        +register(RegisterRequest) AuthResponse
        +login(AuthRequest) AuthResponse
    }
    class AccountService {
        <<interface>>
        +createAccount(AccountDto) AccountDto
        +getAccountbyId(Long) AccountDto
        +deposit(Long, double) AccountDto
        +withdraw(Long, double) AccountDto
        +transfer(Long, Long, double) AccountDto
        +getAllAccounts() List~AccountDto~
        +getTopSpenders(int) List~String~
    }
    class TransactionService {
        <<interface>>
        +saveTransaction(String, double, Long, Long)
        +getTransactionsByAccountId(Long)
        +getFlaggedTransactions()
        +getFlaggedTransactionsByAccountId(Long)
    }
    class PaymentService {
        <<interface>>
        +pay(Long, double) String
        +getPaymentStatus(String) Optional~Payment~
    }

    class AuthServiceImpl {
        -validateCredentials(String, String)
        -resolveRole(String) String
    }
    class AccountServiceImpl
    class TransactionServiceImpl {
        -double largeTransferThreshold
        -long maxTransactionsPerMinute
        -evaluateFraudRules(...) List~String~
    }
    class PaymentServiceImpl

    class JwtService {
        +generateToken(User) String
        +extractUsername(String) String
        +isTokenValid(String, UserDetails) boolean
    }
    class JwtAuthenticationFilter {
        #doFilterInternal(req, res, chain)
    }
    class CustomUserDetailsService {
        +loadUserByUsername(String) UserDetails
    }
    class PaymentScheduler {
        +processCashback()
    }
    class CashbackScheduler {
        +processCashback()
    }

    AuthController --> AuthService
    AccountController --> AccountService
    TransactionController --> TransactionService
    PaymentController --> PaymentService

    AuthService <|.. AuthServiceImpl
    AccountService <|.. AccountServiceImpl
    TransactionService <|.. TransactionServiceImpl
    PaymentService <|.. PaymentServiceImpl

    AuthServiceImpl --> UserRepository
    AuthServiceImpl --> JwtService
    AccountServiceImpl --> AccountRepository
    AccountServiceImpl --> PaymentRepository
    AccountServiceImpl --> TransactionService
    TransactionServiceImpl --> TransactionRepository
    PaymentServiceImpl --> AccountRepository
    PaymentServiceImpl --> PaymentRepository

    JwtAuthenticationFilter --> JwtService
    JwtAuthenticationFilter --> CustomUserDetailsService
    CustomUserDetailsService --> UserRepository

    PaymentScheduler --> PaymentRepository
    PaymentScheduler --> AccountRepository
    CashbackScheduler --> PaymentRepository
    CashbackScheduler --> AccountRepository
```

### 7.3 Sequence: register and login

```mermaid
sequenceDiagram
    autonumber
    actor U as Client
    participant AC as AuthController
    participant AS as AuthServiceImpl
    participant UR as UserRepository
    participant PE as BCryptPasswordEncoder
    participant JS as JwtService

    U->>AC: POST /api/auth/register {username, password, role?}
    AC->>AS: register(request)
    AS->>AS: validateCredentials()  (400 if blank)
    AS->>UR: findByUsername(username)
    alt username exists
        AS-->>U: 409 Username already exists
    else new user
        AS->>PE: encode(password)
        AS->>AS: resolveRole() → ROLE_USER by default
        AS->>UR: save(user)
        AS->>JS: generateToken(user)
        AS-->>U: 200 {token, username, role}
    end

    U->>AC: POST /api/auth/login {username, password}
    AC->>AS: login(request)
    AS->>UR: findByUsername(username)
    AS->>PE: matches(raw, hash)
    alt user missing or password wrong
        AS-->>U: 401 Invalid username or password
    else ok
        AS->>JS: generateToken(user)  (sub, role, iat, exp)
        AS-->>U: 200 {token, ...}
    end
```

### 7.4 Sequence: authenticated request through the JWT filter

```mermaid
sequenceDiagram
    autonumber
    actor U as Client
    participant F as JwtAuthenticationFilter
    participant JS as JwtService
    participant UDS as CustomUserDetailsService
    participant SC as SecurityContext
    participant AZ as Authorization (anyRequest().authenticated())
    participant C as Controller

    U->>F: GET /api/accounts  Authorization: Bearer <jwt>
    alt header missing or not "Bearer "
        F->>AZ: continue unauthenticated
        AZ-->>U: 401 JSON (JwtAuthenticationEntryPoint)
    else header present
        F->>JS: extractUsername(jwt)  (verifies signature)
        alt bad signature / malformed / expired
            F->>AZ: continue unauthenticated
            AZ-->>U: 401 JSON
        else valid
            F->>UDS: loadUserByUsername(username)
            F->>JS: isTokenValid(jwt, userDetails)
            F->>SC: setAuthentication(token with authorities)
            F->>AZ: continue
            AZ->>C: authenticated → handler method
            C-->>U: 200 JSON
        end
    end
```

### 7.5 Sequence: transfer with fraud evaluation

```mermaid
sequenceDiagram
    autonumber
    actor U as Client
    participant AC as AccountController
    participant AS as AccountServiceImpl
    participant AR as AccountRepository
    participant TS as TransactionServiceImpl
    participant TR as TransactionRepository

    U->>AC: PUT /api/accounts/transfer {sourceId, targetId, amount}
    AC->>AS: transfer(sourceId, targetId, amount)
    AS->>AS: amount > 0 and sourceId != targetId, else 400
    AS->>AR: findById(sourceId) / findById(targetId), else 404
    AS->>AS: source.balance >= amount, else 400 Insufficient balance
    AS->>AR: save(source with balance - amount)
    AS->>AR: save(target with balance + amount)
    AS->>TS: saveTransaction("TRANSFER", amount, sourceId, targetId)
    TS->>TS: Rule 1: TRANSFER and amount >= 10000 → "Large transfer detected"
    TS->>TR: count transactions for sourceId in last 60 s
    TS->>TS: Rule 2: count >= 3 → "Multiple transactions detected within one minute"
    TS->>TR: save(transaction, fraudFlagged, fraudReason)
    AS-->>U: 200 source AccountDto
```

Deposit and withdraw follow the same path with a single account, type `DEPOSIT` or `WITHDRAW`, and `targetAccountId = null`.

### 7.6 Fraud rules

```mermaid
flowchart TD
    S([saveTransaction called]) --> R1{type == TRANSFER<br/>and amount ≥ large-transfer-threshold?}
    R1 -- yes --> A1[add reason:<br/>Large transfer detected]
    R1 -- no --> R2
    A1 --> R2{earlier transactions for this account<br/>in the last 60 s ≥ max-transactions-per-minute?}
    R2 -- yes --> A2[add reason:<br/>Multiple transactions detected within one minute]
    R2 -- no --> D
    A2 --> D{any reasons?}
    D -- yes --> FL["fraudFlagged = true<br/>fraudReason = reasons joined by semicolons"]
    D -- no --> OK[fraudFlagged = false]
    FL --> SAVE[(save transaction)]
    OK --> SAVE
```

The monitored account is `sourceId`, or `targetId` when there is no source. Flagging is for review only: the money has already moved.

### 7.7 Sequence: payment and cashback

```mermaid
sequenceDiagram
    autonumber
    actor U as Client
    participant PC as PaymentController
    participant PS as PaymentServiceImpl
    participant AR as AccountRepository
    participant PR as PaymentRepository
    participant SCH as PaymentScheduler / CashbackScheduler

    U->>PC: POST /api/payments/pay?accountId=1&amount=1000
    PC->>PS: pay(accountId, amount)
    PS->>AR: findById(accountId), else 404
    PS->>PS: balance >= amount, else 400
    PS->>AR: save(balance - amount)
    PS->>PS: cashback = floor(amount × 0.02)<br/>paymentId = "payment" + epochMillis<br/>cashbackTime = now + 10 s
    PS->>PR: save(payment, status COMPLETED)
    PS-->>U: 200 "payment1797693534095"

    loop every 10 s and every 60 s
        SCH->>PR: findByStatus(PENDING)
        SCH->>SCH: cashbackTime passed?
        SCH->>AR: credit cashbackAmount to account
        SCH->>PR: status = COMPLETED
    end
```

Note: `pay()` currently saves the payment as `COMPLETED` straight away, so the schedulers never find it and the cashback is never credited. See section 9.

### 7.8 Top spenders algorithm

1. Load all accounts and seed a map `accountId → 0.0`.
2. Load all payments with status `COMPLETED` and add each `amount` to its account.
3. Sort by total descending, then by account id ascending on ties.
4. Return the first `n` as strings `account<id>(<total, 2 decimals>)`. `n ≤ 0` returns an empty list.

This runs in memory over all rows: O(A + P log P).

---

## 8. Application flow diagram

The whole user journey, from sign-up to analytics:

```mermaid
flowchart TD
    Start([Client]) --> HasAcc{Has a user?}
    HasAcc -- no --> Reg["POST /api/auth/register"]
    Reg --> RegOK{valid and unique?}
    RegOK -- no --> E400409[400 / 409 error]
    RegOK -- yes --> Tok
    HasAcc -- yes --> Login["POST /api/auth/login"]
    Login --> LoginOK{credentials match?}
    LoginOK -- no --> E401[401 error]
    LoginOK -- yes --> Tok[JWT issued, valid 1 h]

    Tok --> Call["Call a protected endpoint<br/>with Authorization: Bearer token"]
    Call --> Filter{JWT valid?}
    Filter -- no --> E401b[401 JSON]
    Filter -- yes --> Op{Which operation?}

    Op --> Create["Create / view accounts"]
    Op --> Move["Deposit / withdraw / transfer"]
    Op --> Pay["Make a payment"]
    Op --> View["Transaction history / fraud list"]
    Op --> Top["Top spenders"]

    Move --> Valid{amount > 0,<br/>accounts exist,<br/>enough balance?}
    Valid -- no --> E4xx[400 / 404 error]
    Valid -- yes --> Bal[Update balances in MySQL]
    Bal --> Ledger[Write transaction row]
    Ledger --> Fraud{Fraud rules match?}
    Fraud -- yes --> Flag[Flag transaction with reason]
    Fraud -- no --> Clean[Store as normal]
    Flag --> Resp[200 updated account]
    Clean --> Resp

    Pay --> PValid{account exists,<br/>enough balance?}
    PValid -- no --> E4xx
    PValid -- yes --> Debit[Debit account, store payment<br/>with 2% cashback amount]
    Debit --> PID[200 payment id]
    PID -.-> Sched[[Schedulers: credit cashback for<br/>PENDING payments after cashbackTime]]

    Create --> DB[(MySQL)]
    View --> DB
    Top --> DB
```

---

## 9. Known limitations

These come from reading the code and running it. They matter before using this beyond a demo.

| # | Issue | Effect | Where |
|---|---|---|---|
| 1 | Payments are saved as `COMPLETED` immediately (`setStatus(PENDING)` is overwritten on the next line). | Cashback is never credited: in the smoke test, balance stayed at 7,800 instead of 7,820. | `PaymentServiceImpl.pay` |
| 2 | Two schedulers do the same cashback job (`PaymentScheduler` every 10 s, `CashbackScheduler` every 60 s). | Once #1 is fixed, a payment could be credited twice. Keep one. | `scheduler/`, `service/impl/` |
| 3 | `pay()` does not reject zero or negative amounts. | A negative payment **adds** money: paying −500 raised an account from 12,500 to 13,000 in testing. | `PaymentServiceImpl.pay` |
| 4 | No `@Transactional` on transfer, withdraw, deposit or pay; no locking. | A failure between the two saves can leave money debited but not credited, and concurrent requests can overdraw. | `AccountServiceImpl`, `PaymentServiceImpl` |
| 5 | Accounts are not linked to users, and there is no ownership check. | Any logged-in user can read, debit or transfer from any account. | whole account API |
| 6 | Users choose their own role at registration (`"role":"admin"`), and roles are never checked. | Role field gives no protection today. | `AuthServiceImpl.resolveRole`, `SecurityConfig` |
| 7 | Money is stored as `double`. | Rounding errors. Use `BigDecimal` / `DECIMAL(19,2)`. | entities |
| 8 | DB password and JWT secret are committed in `application.properties`. | Override them with environment variables everywhere except local dev. | config |
| 9 | Fraud rules flag but never block, and the velocity rule only counts the monitored account's earlier rows. | Detection only. | `TransactionServiceImpl` |
| 10 | `POST /api/accounts` accepts any opening balance, including negative. | No validation (`@Valid`) on request bodies. | `AccountController` |
| 11 | The only test is a context-load test, and it needs a live MySQL. | No unit or integration coverage. Testcontainers or H2 would fix the DB dependency. | `src/test` |

---

## 10. Future improvements

* Fix the cashback flow (#1 to #3) and add `@Transactional` with pessimistic locking on balance changes
* Link accounts to users, enforce ownership, and add role-based access (`@PreAuthorize`) with admin-only fraud endpoints
* `BigDecimal` money, Bean Validation on all request DTOs
* Flyway or Liquibase migrations instead of `ddl-auto=update`
* Refresh tokens, logout and token revocation
* Email or OTP verification
* Unit tests with Mockito, integration tests with Testcontainers
* OpenAPI / Swagger UI (`springdoc-openapi`)
* Dockerfile and `docker-compose.yml` (app + MySQL)
* Cloud deployment (AWS, Render)

---

## 11. Author

**Shashwat Upadhyay**
Backend Developer | Java | Spring Boot

# Banking System — NestJS Backend

A modular banking backend built with **NestJS and TypeScript** that focuses on clean architecture and **object-oriented design patterns**. It supports multiple account types, pluggable account features, grouped accounts, interest calculation, and secure authentication.

![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Features

- **Account types:** Savings, Checking, Loan and Investment
- **Core operations:** create accounts, deposit, withdraw, check balance
- **Account features you can add or remove at runtime:** Overdraft Protection, Insurance, Premium Service
- **Composite accounts:** group several accounts and treat them as one (for example, a combined balance)
- **Interest engine:** calculate and apply interest per account type, compare interest across types, or apply interest to all accounts in one call
- **Authentication:** sign-up with **email OTP verification**, sign-in, sign-out, and **JWT access + refresh tokens with rotation** (refresh-token IDs stored in Redis)
- **Security:** Argon2 password hashing, role-based authorization (`CUSTOMER`, `TELLER`, `MANAGER`, `ADMIN`), global exception filters (HTTP, Zod and Prisma errors)
- **Background jobs:** emails are sent through a **BullMQ queue on Redis**, so API requests never wait for the mail server
- **Validation:** environment variables and request bodies validated with **Zod**
- **API docs:** Swagger UI
- **Containerized:** Dockerfile and Docker Compose (API + PostgreSQL + Redis)

## Design Patterns

This project was built to apply design patterns to a realistic domain:

| Pattern | Where | Purpose |
|---|---|---|
| **Strategy** | `accounts/strategies/` | Each account type has its own interest strategy (`SavingsInterestStrategy`, `CheckingInterestStrategy`, `LoanInterestStrategy`, `InvestmentInterestStrategy`). New account types can be added without changing existing code. |
| **Decorator** | `accounts/decorators/` | Features such as `OverdraftProtectionDecorator`, `InsuranceDecorator` and `PremiumServiceDecorator` wrap an account and change its behavior (for example, allowing withdrawals below zero) without modifying the account class. |
| **Composite** | `accounts/model/composite-account.model.ts` | A `CompositeAccount` holds child accounts and exposes the same interface as a single account. |
| **Repository** | `accounts/repositories/` | Separates data access (Prisma) from business logic. |
| **Dependency Injection** | Throughout | NestJS modules and providers keep components loosely coupled and testable. |

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | NestJS, TypeScript |
| Database / ORM | PostgreSQL, Prisma |
| Cache & queues | Redis, BullMQ, cache-manager |
| Auth | JWT (access + refresh), Argon2 |
| Validation | Zod (`nestjs-zod`) |
| Email | Nodemailer via a BullMQ worker |
| Docs | Swagger / OpenAPI |
| DevOps | Docker, Docker Compose, pnpm |

## Project Structure

```
src/
├── accounts/
│   ├── strategies/      # Strategy pattern: interest calculation per account type
│   ├── decorators/      # Decorator pattern: overdraft, insurance, premium features
│   ├── model/           # Account models, incl. CompositeAccount
│   ├── repositories/    # Repository pattern: data access
│   ├── services/        # Interest calculator
│   └── accounts.controller.ts
├── iam/
│   ├── authentication/  # Sign-up, OTP verification, sign-in, refresh tokens
│   ├── authorization/   # Roles decorator + guard
│   └── hashing/         # Argon2 hashing service
├── mailing/             # BullMQ email queue consumer
├── common/              # Filters, interceptors, decorators, env validation
├── prisma/              # Prisma service and error filter
└── main.ts
prisma/
├── schema.prisma
├── migrations/
└── seeds/
```

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/authentication/signup` | Register and receive an email OTP |
| POST | `/authentication/verify` | Verify email with the OTP |
| POST | `/authentication/signin` | Sign in, returns access + refresh tokens |
| POST | `/authentication/refresh-tokens` | Rotate tokens |
| POST | `/authentication/signout` | Sign out (invalidates the refresh token) |
| POST | `/accounts` | Create an account |
| POST | `/accounts/composite` | Create a composite (grouped) account |
| GET | `/accounts/:id/balance` | Get balance |
| POST | `/accounts/:id/deposit` · `/withdraw` | Deposit or withdraw |
| POST / DELETE | `/accounts/:id/features` | Add or remove a feature (decorator) |
| GET | `/accounts/:id/with-features` | Account with its active features |
| POST | `/accounts/:id/deposit-with-features` · `/withdraw-with-features` | Transactions that apply the account's features |
| POST | `/accounts/:id/apply-interest` | Apply interest to one account |
| GET | `/accounts/:id/interest-rate` | Interest rate for the account's type |
| GET | `/accounts/compare-interest` | Compare interest across account types |
| POST | `/accounts/apply-interest-all` | Apply interest to all accounts |

Full interactive documentation is available at **`/swagger`** when `ENABLE_SWAGGER=true`.

## Getting Started

### Option 1: Docker (recommended)

```bash
git clone https://github.com/Saleem-ALShalabi/Banking-System-main.git
cd Banking-System-main
# create .docker.env (see the variables below)
docker compose up --build
```

The API runs on `http://localhost:3000`, with PostgreSQL and Redis started automatically.

### Option 2: Run locally

Prerequisites: Node.js 20+, pnpm, PostgreSQL, Redis.

```bash
pnpm install
pnpm run db:migrate      # apply migrations
pnpm run db:generate     # generate the Prisma client
pnpm run start:dev       # start in watch mode
```

Use `pnpm run reset:dev` to reset the database and load seed data.

### Environment variables

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://postgres:password@localhost:5432/banking
REDIS_DATABASE_URL=redis://localhost:6379

JWT_SECRET=your_jwt_secret
JWT_AUDIENCE=localhost:3000
JWT_ISSUER=localhost:3000
JWT_TTL=1h
JWT_REFRESH_TTL=7d

APP_EMAIL_HOST=smtp.gmail.com
APP_EMAIL_User=your_email@gmail.com
APP_EMAIL_Password=your_email_app_password

ENABLE_SWAGGER=true
ENABLE_Devtools=false
```

## Author

**Saleem Al-Shalabi** — Software Engineer
GitHub: [@Saleem-ALShalabi](https://github.com/Saleem-ALShalabi)
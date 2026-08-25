# NestJS Setup Guide

Personal setup notes and conventions for starting a NestJS backend project — CLI setup, module architecture, validation, config, Prisma integration, exception handling, middleware, guards, and Passport-based auth.

## Table of Contents

- [Full Project Bootstrap (ordered, agent-friendly)](#full-project-bootstrap-ordered-agent-friendly)
- [Installation & Project Setup](#installation--project-setup)
- [Module & Architecture](#module--architecture)
- [Validation](#validation)
- [Config](#config)
- [Prisma Setup (NestJS way)](#prisma-setup-nestjs-way)
- [Exception Handling](#exception-handling)
- [Middleware](#middleware)
- [Guards](#guards)
- [Passport.js (Authentication)](#passportjs-authentication)
- [Quick Reference: Express → NestJS Mental Map](#quick-reference-express--nestjs-mental-map)

---

## Full Project Bootstrap (ordered, agent-friendly)

This section exists for one purpose: hand this whole file to an agent (or follow it yourself top-to-bottom) and get a working NestJS + Prisma + JWT auth skeleton, in the correct order. Every other section below is the reference/explanation — this section is the executable sequence.

### Step 0 — Prerequisites

- Node.js 18+ and PostgreSQL running locally or accessible via connection string
- Decide the project name (referred to as `projectName` below)

### Step 1 — Scaffold the project

```bash
npm i -g @nestjs/cli
nest new projectName
cd projectName
```

### Step 2 — Install all dependencies up front

```bash
# Core
npm install @nestjs/config class-validator class-transformer

# Prisma
npm install prisma@6 --save-dev
npm install @prisma/client@6

# Auth
npm install @nestjs/passport passport passport-local
npm install @nestjs/jwt passport-jwt
npm install bcrypt
npm install -D @types/passport-local @types/passport-jwt @types/bcrypt
```

### Step 3 — Create `.env` and `.env.example`

Create both files at the project root with identical keys (`.env.example` has placeholder values, `.env` has real ones — and `.env` must be in `.gitignore`, which `nest new` already handles):

```bash
# .env.example
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/your_db_name?schema=public"

JWT_ACCESS_SECRET="replace-with-a-long-random-string"
JWT_ACCESS_EXPIRY="15m"
JWT_REFRESH_SECRET="replace-with-a-different-long-random-string"
JWT_REFRESH_EXPIRY="7d"

BCRYPT_SALT_ROUNDS=10

PORT=3000
NODE_ENV=development
```

### Step 4 — Initialize Prisma

```bash
npx prisma init --datasource-provider postgresql
```

Set the real `DATABASE_URL` in `.env`. Confirm `prisma.config.ts` and `prisma/schema.prisma` look like the examples in the [Prisma Setup](#prisma-setup-nestjs-way) section below.

Define at least a `User` model in `prisma/schema.prisma` before migrating:

```prisma
model User {
  id            String   @id @default(uuid())
  fullName      String
  email         String   @unique
  password      String
  phoneNumber   String?
  profileImage  String?
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
}
```

Then run:

```bash
npx prisma migrate dev --name init
```

### Step 5 — Create the target folder structure

```
src/
├── main.ts
├── app.module.ts
├── app.controller.ts
├── app.service.ts
│
├── prisma/
│   ├── prisma.service.ts
│   └── prisma.module.ts
│
├── common/
│   └── filters/
│       └── prisma-exception.filter.ts
│
├── user/
│   ├── user.module.ts
│   ├── user.service.ts
│   ├── user.controller.ts
│   └── dto/
│       └── create-user.dto.ts
│
└── auth/
    ├── auth.module.ts
    ├── auth.service.ts
    ├── auth.controller.ts
    ├── dto/
    │   └── login.dto.ts
    ├── strategies/
    │   ├── local.strategy.ts
    │   └── jwt.strategy.ts
    └── guards/
        ├── local-auth.guard.ts
        └── jwt-auth.guard.ts
```

### Step 6 — Build in this exact order

Each step below depends on the one before it — this is the order that avoids "cannot find module" errors:

1. `prisma/prisma.service.ts` + `prisma/prisma.module.ts` — see [Prisma Setup](#prisma-setup-nestjs-way)
2. `common/filters/prisma-exception.filter.ts` — see [Exception Handling](#exception-handling)
3. `user/dto/create-user.dto.ts` — DTO with `class-validator` decorators
4. `user/user.service.ts` + `user/user.module.ts` + `user/user.controller.ts`
5. `auth/dto/login.dto.ts`
6. `auth/strategies/local.strategy.ts` + `auth/strategies/jwt.strategy.ts` — see code below
7. `auth/guards/local-auth.guard.ts` + `auth/guards/jwt-auth.guard.ts` — see code below
8. `auth/auth.service.ts` + `auth/auth.module.ts` + `auth/auth.controller.ts`
9. Wire `ConfigModule`, `PrismaModule`, `UserModule`, `AuthModule` into `app.module.ts`
10. Register `ValidationPipe` and the exception filter globally in `main.ts`

### Step 7 — Passport strategy code

```typescript
// src/auth/strategies/local.strategy.ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { Strategy } from 'passport-local';
import { AuthService } from '../auth.service';

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
  constructor(private readonly authService: AuthService) {
    super({ usernameField: 'email' }); // default field is "username", override to "email"
  }

  async validate(email: string, password: string) {
    const user = await this.authService.validateUser(email, password);
    if (!user) {
      throw new UnauthorizedException('Invalid email or password');
    }
    return user; // attached to req.user
  }
}
```

```typescript
// src/auth/strategies/jwt.strategy.ts
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: config.get<string>('JWT_ACCESS_SECRET'),
    });
  }

  async validate(payload: { sub: string; email: string }) {
    // Whatever this returns becomes req.user in protected routes
    return { userId: payload.sub, email: payload.email };
  }
}
```

```typescript
// src/auth/guards/local-auth.guard.ts
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class LocalAuthGuard extends AuthGuard('local') {}
```

```typescript
// src/auth/guards/jwt-auth.guard.ts
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

Usage on a protected route:

```typescript
@UseGuards(JwtAuthGuard)
@Get('profile')
getProfile(@Request() req) {
  return req.user;
}
```

### Step 8 — Final wiring checklist

Before running the app, confirm:

- [ ] `ConfigModule.forRoot({ isGlobal: true })` is in `app.module.ts` imports
- [ ] `PrismaModule` is `@Global()` and imported once in `app.module.ts`
- [ ] `UserModule` and `AuthModule` are imported in `app.module.ts`
- [ ] `AuthModule` registers `JwtModule`, `PassportModule`, both strategies, and both guards as providers
- [ ] `main.ts` calls `app.useGlobalPipes(new ValidationPipe())`
- [ ] `main.ts` calls `app.useGlobalFilters(new PrismaExceptionFilter())`
- [ ] `.env` has real values for every key in `.env.example`
- [ ] `.env` is listed in `.gitignore`

### Step 9 — Run it

```bash
npm run start:dev
```

If it boots without errors, hit `POST /auth/register`, then `POST /auth/login`, then `GET /auth/profile` with the returned access token in `Authorization: Bearer <token>` — that confirms the whole chain (Prisma → DTO validation → password hashing → JWT issuing → guard verification) works end to end.

---

## Installation & Project Setup

Install NestJS CLI globally:

```bash
npm i -g @nestjs/cli
```

Initialize a new project:

```bash
nest new projectName

# if you already created a folder with the project name
nest new ./
```

---

## Module & Architecture

Every NestJS app is organized around **modules**. Each feature module usually follows a 3-file pattern:

1. **Controller** → handles incoming requests
2. **Service** → contains business logic
3. **Module file** → wires controller + service together and registers them with Nest

Generate all three at once:

```bash
nest g module nameOfTheModule
nest g controller nameOfTheModule
nest g service nameOfTheModule
```

### Why use a class for DTOs instead of an interface?

Interfaces disappear at compile time (TypeScript-only construct, no runtime representation). Classes exist at runtime, so `class-validator`/`class-transformer` can actually inspect and validate them. That's why NestJS DTOs are always classes, never interfaces.

### Dependency Injection (DI)

```typescript
constructor(private readonly userService: UserService) {}
```

This single line does three things:
- Declares a property (`userService`)
- Makes it `private` and `readonly`
- Injects the singleton instance of `UserService` provided by Nest's DI container

**Key mental model:** Nest providers are singleton-scoped by default. Every class that injects `UserService` via the constructor gets the exact same instance — same as how Express achieved a singleton via Node's module cache, just done through Nest's IoC container instead.

---

## Validation

Install packages:

```bash
npm install class-validator class-transformer
```

Enable globally in `main.ts`:

```typescript
import { ValidationPipe } from '@nestjs/common';

app.useGlobalPipes(new ValidationPipe());
```

This automatically validates incoming DTOs against their `class-validator` decorators (`@IsEmail()`, `@MinLength()`, etc.) before the request even reaches your controller logic.

---

## Config

`@nestjs/config` is Nest's package for managing environment variables and configuration cleanly across environments (dev/test/prod).

It loads configuration from:
1. `.env` file
2. Environment variables
3. Custom configuration files
4. Makes them available app-wide via `ConfigService`

Install:

```bash
npm install @nestjs/config
```

### Basic setup

```typescript
// app.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({
      envFilePath: '.env',
      isGlobal: true, // makes ConfigService injectable everywhere, no re-importing needed
      cache: true,    // caches env vars for performance
    }),
  ],
})
export class AppModule {}
```

### Custom configuration files (optional, for larger apps)

```typescript
// config/configuration.ts
export default () => ({
  port: parseInt(process.env.PORT, 10) || 3000,
  database: {
    url: process.env.DATABASE_URL,
  },
  jwt: {
    secret: process.env.JWT_SECRET,
    expiresIn: process.env.JWT_EXPIRES_IN || '7d',
  },
});
```

```typescript
// app.module.ts
ConfigModule.forRoot({
  load: [configuration],
  isGlobal: true,
});
```

### Using it in a service

```typescript
constructor(private readonly config: ConfigService) {}

const secret = this.config.get<string>('JWT_SECRET');
```

---

## Prisma Setup (NestJS way)

> The Express approach was a manually exported singleton (`export default prisma` from `db.js`). NestJS achieves the same singleton guarantee through its DI container instead — you wrap `PrismaClient` in an `@Injectable()` service and let Nest inject that one instance everywhere. No file does `new PrismaClient()` more than once.

### 1. Install Prisma

```bash
npm install prisma@6 --save-dev
npm install @prisma/client@6
```

> Note: use two hyphens (`--save-dev`), not an em-dash. Smart quotes/dashes from copy-pasting out of Notion or Word will silently break terminal commands.

### 2. Initialize Prisma

```bash
npx prisma init --datasource-provider postgresql
```

This generates three things: a `prisma/` folder with `schema.prisma`, a `.env` file, and a `prisma.config.ts` file at the project root.

`prisma.config.ts` — **note the `.ts` extension, not `.js`.** Prisma 6+ generates this as a TypeScript file (it uses `import`/`export` syntax), so it must be `.ts` to compile correctly in a Node project without `"type": "module"` set:

```typescript
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
  },
  engine: "classic",
  datasource: {
    url: env("DATABASE_URL"),
  },
});
```

`schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

### 3. Set the database URL

```
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/your_db_name?schema=public"
```

### 4. Run your first migration

```bash
npx prisma migrate dev --name init
```

This creates the actual tables in Postgres and generates the type-safe Prisma Client based on your schema.

### 5. Create the PrismaService (this replaces `db.js`)

```typescript
// src/prisma/prisma.service.ts
import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  constructor() {
    super({
      log:
        process.env.NODE_ENV === 'development'
          ? ['query', 'error', 'warn']
          : ['error'],
    });
  }

  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

`OnModuleInit` / `OnModuleDestroy` are Nest lifecycle hooks — they tie the DB connection to the application's actual startup/shutdown, instead of connecting "whenever the file happens to load first" like in Express.

### 6. Create the PrismaModule and mark it global

```typescript
// src/prisma/prisma.module.ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global()
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

`@Global()` means you only import `PrismaModule` once (in `AppModule`), and every other module can inject `PrismaService` without importing `PrismaModule` again.

### 7. Register it in AppModule

```typescript
// app.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { PrismaModule } from './prisma/prisma.module';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    PrismaModule,
    // ...feature modules
  ],
})
export class AppModule {}
```

### 8. Use it in any service via constructor injection

```typescript
@Injectable()
export class UserService {
  constructor(private readonly prisma: PrismaService) {}

  async findAll() {
    return this.prisma.user.findMany();
  }
}
```

**Never do `new PrismaClient()` inside a controller/service.** Every class should receive the same instance via DI — that's the whole point of wrapping it in `PrismaService`.

### 9. After any schema change

```bash
npx prisma migrate dev --name description_of_change
npx prisma generate
```

---

## Exception Handling

### Interceptors (for transforming responses)

```bash
nest g interceptor utils/transform --flat
```

### Exception Filters (for translating errors into HTTP responses)

Nest already catches every thrown error automatically and returns a response — you don't need `try/catch` for safety like Express's `catchAsync`. Exception filters exist to **translate** a specific error type into a specific, nicer response, centrally, across the whole app — this is the real NestJS-native equivalent of `catchAsync`.

```typescript
// src/common/filters/prisma-exception.filter.ts
import { ExceptionFilter, Catch, ArgumentsHost, HttpStatus } from '@nestjs/common';
import { Prisma } from '@prisma/client';
import { Response } from 'express';

@Catch(Prisma.PrismaClientKnownRequestError)
export class PrismaExceptionFilter implements ExceptionFilter {
  catch(exception: Prisma.PrismaClientKnownRequestError, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();

    switch (exception.code) {
      case 'P2002': // unique constraint violation
        return response.status(HttpStatus.CONFLICT).json({
          statusCode: HttpStatus.CONFLICT,
          message: `A record with this ${exception.meta?.target ?? 'value'} already exists`,
        });

      case 'P2025': // record not found
        return response.status(HttpStatus.NOT_FOUND).json({
          statusCode: HttpStatus.NOT_FOUND,
          message: 'Record not found',
        });

      case 'P2003': // foreign key constraint failed
        return response.status(HttpStatus.BAD_REQUEST).json({
          statusCode: HttpStatus.BAD_REQUEST,
          message: 'Invalid reference to a related record',
        });

      default:
        return response.status(HttpStatus.INTERNAL_SERVER_ERROR).json({
          statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
          message: 'Something went wrong',
        });
    }
  }
}
```

Register it globally in `main.ts`:

```typescript
app.useGlobalFilters(new PrismaExceptionFilter());
```

**Rule of thumb:**

| Situation | Use |
|---|---|
| Errors just shouldn't crash the app | Nothing — Nest handles it by default |
| Turning ONE error into a nicer message in ONE place | `try/catch` |
| Same translation needed across the whole app | Exception Filter (preferred by most teams/enterprises) |

---

## Middleware

```bash
nest g middleware middleware/api-key --flat
```

Good for:
- Logging
- Request transformation
- Global checks (runs *before* guards)

---

## Guards

Runs after middleware, before the controller — has full execution context. Used for access control, authentication, and authorization.

```bash
nest g guard path/fileName --flat
```

---

## Passport.js (Authentication)

Passport is authentication middleware for Node.js. It doesn't decide how users are stored or how your business logic works — it provides **strategies** (rules for authenticating a request), while your app supplies the logic for finding/validating the user.

**Common strategies:**
- **Local** → email + password → find user → compare password → authenticated
- **JWT** → `Authorization: Bearer <token>` → extract token → verify → authenticated
- **Google OAuth** → Google authenticates → returns identity info → your app accepts the user

### Install packages

```bash
npm install @nestjs/passport passport passport-local
npm install @nestjs/jwt passport-jwt
npm install bcrypt

npm install -D @types/passport-local @types/passport-jwt @types/bcrypt
```

### Generate strategy guards

```bash
nest g guard auth/strategy/local-auth --flat
```

### Resulting folder structure

```
auth/
├── auth.controller.ts
├── auth.module.ts
├── auth.service.ts
│
├── strategies/
│   ├── local.strategy.ts
│   └── jwt.strategy.ts
│
└── guards/
    ├── local-auth.guard.ts
    └── jwt-auth.guard.ts
```

---

## Quick Reference: Express → NestJS Mental Map

| Express pattern | NestJS equivalent |
|---|---|
| `export default prisma` singleton via module cache | `PrismaService` singleton via DI container (`@Global()` module) |
| `catchAsync` wrapper | Built-in automatic error catching + `ExceptionFilter` for custom translation |
| Manual middleware for auth checks | Guards (`@UseGuards()`) |
| Manual `.env` loading | `ConfigModule.forRoot({ isGlobal: true })` |
| Interfaces for request bodies | Classes (DTOs) + `class-validator` decorators |

# DEVELOPER_GUIDE.md

This guide is written for both human developers and AI agents (e.g., GitHub Copilot, Claude). It documents the full architecture, conventions, and step-by-step workflows for this Nuxt 4 full-stack repository. Use it as the primary reference when adding features, fixing bugs, or onboarding new contributors.

---

## Table of Contents

1. [Project Overview & Tech Stack](#1-project-overview--tech-stack)
2. [Complete Directory Structure](#2-complete-directory-structure)
3. [Naming Conventions](#3-naming-conventions)
4. [Backend Architecture Deep Dive](#4-backend-architecture-deep-dive)
    - [4.1 Domain-Driven Design Pattern](#41-domain-driven-design-pattern)
    - [4.2 Singleton Container / Bootstrap](#42-singleton-container--bootstrap)
    - [4.3 Request Context (AsyncLocalStorage)](#43-request-context-asynclocalstorage)
    - [4.4 Error Handling](#44-error-handling)
    - [4.5 Configuration](#45-configuration)
5. [Frontend Architecture Deep Dive](#5-frontend-architecture-deep-dive)
    - [5.1 Atomic Design](#51-atomic-design)
    - [5.2 Layouts](#52-layouts)
    - [5.3 Pages](#53-pages)
    - [5.4 State Management (Pinia)](#54-state-management-pinia)
    - [5.5 Composables](#55-composables)
    - [5.6 Styling](#56-styling)
6. [Step-by-Step: Adding a New Backend Feature](#6-step-by-step-adding-a-new-backend-feature)
7. [Step-by-Step: Adding a New Frontend Feature](#7-step-by-step-adding-a-new-frontend-feature)
8. [Database Migrations](#8-database-migrations)
9. [Environment Setup](#9-environment-setup)
10. [Git Workflow](#10-git-workflow)
11. [Key Patterns & Rules Summary](#11-key-patterns--rules-summary)

---

## 1. Project Overview & Tech Stack

This is a **Nuxt 4 full-stack** application using Nuxt's unified frontend + backend model (SSR disabled / SPA mode). The Nitro server powers the API layer, while Vue 3 drives the client-side SPA.

### Frontend
| Library | Version | Purpose |
|---|---|---|
| Nuxt 4 | `^4.2.1` | Full-stack framework (SSR disabled) |
| Vue 3 | `^3.5.25` | UI framework |
| TypeScript | — | Type safety |
| Tailwind CSS v4 | `^4.1.17` | Utility-first styling (via `@tailwindcss/vite`) |
| Pinia | `^0.11.3` | State management |
| Leaflet | `^1.9.4` | Interactive maps |
| @nuxt/icon | — | Icon system (Lucide + SVG Spinners, CSS mode) |
| @nuxt/fonts | — | Font loading |
| @nuxt/image | — | Image optimization |
| @nuxt/hints | — | Developer hints |
| @nuxt/eslint | — | ESLint integration |
| dayjs | `^1.11.19` | Date manipulation |

### Backend
| Library | Version | Purpose |
|---|---|---|
| Nitro | (bundled with Nuxt) | Server engine |
| PostgreSQL (`pg`) | `^8.16.3` | Primary database |
| Redis (`redis`) | `^5.10.0` | Token caching |
| bcrypt | `^6.0.0` | Password hashing |
| jsonwebtoken | `^9.0.3` | JWT auth (access + refresh tokens) |
| Joi | `^18.0.2` | Request validation (service layer) |
| Winston | `^3.18.3` | Structured logging |
| uuid (v7) | `^13.0.0` | ID generation |
| @dogulabs/sql-migrator | — | Database migration runner |

---

## 2. Complete Directory Structure

```
project-root/
├── app/                              # Frontend (Nuxt 4 app directory)
│   ├── app.vue                       # Root component: <NuxtLayout> + <NuxtPage>
│   ├── assets/
│   │   ├── css/
│   │   │   └── main.css              # Global Tailwind CSS entry + custom theme
│   │   └── img/                      # Static images
│   ├── components/
│   │   ├── atom/                     # Atomic Design: atoms
│   │   │   ├── Button.vue            # Reusable button with variants + sizes
│   │   │   └── Search.vue            # Search input with emit + i18n
│   │   └── molecule/                 # Atomic Design: molecules
│   │       ├── Toast.vue             # Notification toasts (uses toaster store)
│   │       └── ProgressRadial.vue    # SVG circular progress indicator
│   ├── composables/
│   │   ├── i18n/
│   │   │   ├── en.json               # English translations
│   │   │   ├── fr.json               # French translations
│   │   │   └── id.json               # Indonesian translations
│   │   └── use-i18n.ts               # i18n composable
│   ├── layouts/
│   │   └── dashboard.vue             # Dashboard layout: nav, content slot, Toast
│   ├── pages/                        # File-based routing
│   │   ├── index.vue                 # Root page → redirects to /dashboard
│   │   ├── auth/
│   │   │   └── index.vue             # Login/register page
│   │   └── dashboard/
│   │       ├── index.vue             # Analytics (Leaflet map)
│   │       ├── farmers/
│   │       │   ├── index.vue         # Farmer list (grid/list toggle, search, pagination)
│   │       │   ├── productions/
│   │       │   │   └── index.vue     # Farmer production overview
│   │       │   └── [id]/
│   │       │       └── index.vue     # Farmer detail page
│   │       └── plantations/
│   │           ├── index.vue         # Plantation list
│   │           └── [id]/
│   │               └── index.vue     # Plantation detail (Leaflet polygon map)
│   ├── stores/
│   │   ├── toaster.ts                # Toast notifications (Pinia)
│   │   └── user.ts                   # User session data (Pinia)
│   └── utils/
│       └── route-name.ts             # Named route constants
├── server/                           # Backend (Nitro server)
│   ├── api/                          # API route handlers (file-based, HTTP method suffix)
│   │   └── farmers/
│   │       └── index.get.ts          # GET /api/farmers
│   ├── app/
│   │   ├── bootstrap/
│   │   │   ├── container.ts          # Singleton DI container
│   │   │   └── bootstrap.ts          # Wires repos → services → controllers
│   │   ├── configs/
│   │   │   └── config.config.ts      # Typed env var config (envConfig)
│   │   ├── controllers/              # Grouped by domain
│   │   │   ├── auth/
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── login.controller.ts
│   │   │   │   └── register.controller.ts
│   │   │   ├── farmer/
│   │   │   │   ├── farmer.controller.ts
│   │   │   │   ├── post-farmer.controller.ts
│   │   │   │   └── get-list-farmers.controller.ts
│   │   │   └── plantations/
│   │   │       └── plantation.controller.ts
│   │   ├── infrastructures/
│   │   │   ├── pg.infrastructure.ts   # PostgreSQL Pool wrapper
│   │   │   └── redis.infrastructure.ts # Redis client wrapper
│   │   ├── models/
│   │   │   └── entity/                # DB row types (snake_case matching DB columns)
│   │   │       ├── common.entity.ts   # PaginationEntity
│   │   │       ├── farmer.entity.ts
│   │   │       └── uploaded-file.entity.ts
│   │   ├── repositories/              # Grouped by domain
│   │   │   ├── auth/
│   │   │   │   ├── auth-query.repository.ts
│   │   │   │   ├── auth.repository.ts
│   │   │   │   ├── upsert-access-token.repository.ts
│   │   │   │   ├── upsert-refresh-token.repository.ts
│   │   │   │   ├── validate-access-token.repository.ts
│   │   │   │   ├── validate-refresh-token.repository.ts
│   │   │   │   ├── delete-access-token.repository.ts
│   │   │   │   └── delete-refresh-token.repository.ts
│   │   │   ├── farmer/
│   │   │   │   ├── farmer-query.repository.ts
│   │   │   │   ├── farmer.repository.ts
│   │   │   │   ├── create-farmer.repository.ts
│   │   │   │   └── find-farmers-by-location-ids-name.repository.ts
│   │   │   └── user/
│   │   │       ├── user-query.repository.ts
│   │   │       ├── user.repository.ts
│   │   │       ├── create-user.repository.ts
│   │   │       └── get-user-by-email.repository.ts
│   │   ├── services/                  # Grouped by domain
│   │   │   ├── auth/
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── login.service.ts
│   │   │   │   └── register.service.ts
│   │   │   └── farmer/
│   │   │       ├── farmer.service.ts
│   │   │       ├── create-farmer.service.ts
│   │   │       └── find-farmers.service.ts
│   │   └── utils/
│   │       ├── constants/
│   │       │   ├── role.constant.ts   # ROLE_SUPER_USER_ID
│   │       │   └── time.constant.ts   # Time helpers (seconds)
│   │       ├── error.util.ts          # AppError + standardErrorResponse
│   │       ├── logger.util.ts         # Winston logger
│   │       ├── local-storage.util.ts  # AsyncLocalStorage for request context
│   │       └── pg-tx.util.ts          # PostgreSQL transaction wrapper (withTx)
│   ├── middleware/
│   │   └── default-storage.ts         # Initializes AsyncLocalStorage per request
│   └── plugins/
│       └── bootstrap.server.ts        # Runs bootstrap() on server start
├── db/
│   └── postgres/
│       └── migration/                 # SQL migration files (managed by sql-migrator)
├── shared/                            # Shared component between Frontend (Vue App) and Backend (Nitro server)
│   └── dto/                           # Data Transfer Objects (camelCase)
│       ├── auth.dto.ts
│       ├── common.dto.ts              # PaginationQuery, PaginationResponse, MessageResponse
│       └── farmer.dto.ts
├── public/                            # Static public assets
├── .env.example                       # Required environment variables
├── nuxt.config.ts
├── package.json
├── tsconfig.json
├── eslint.config.mjs
├── AGENTS.md                          # Compact guide for AI agents
└── DEVELOPER_GUIDE.md                 # This file
```

---

## 3. Naming Conventions

| Category | Convention | Examples |
|---|---|---|
| Functions & variables | `camelCase` | `loginService`, `farmerRepo`, `userId`, `getListFarmers` |
| Classes | `PascalCase` | `AuthController`, `FarmerService`, `UserRepository`, `PgInfrastructure` |
| Constants | `UPPER_SNAKE_CASE` | `ROLE_SUPER_USER_ID` |
| Files | `kebab-case` | `login.controller.ts`, `create-farmer.service.ts`, `farmer-query.repository.ts` |
| Vue components | `PascalCase` | `Button.vue`, `Toast.vue`, `Search.vue`, `ProgressRadial.vue` |
| Composables | `use-{name}.ts` | `use-i18n.ts` |
| Pinia stores | `{name}.ts` | `toaster.ts`, `user.ts` |
| API routes | `index.{method}.ts` | `index.get.ts`, `index.post.ts`, `index.delete.ts` |

### File Suffix Conventions

Each layer has a mandatory file suffix:

| Layer | Suffix | Example |
|---|---|---|
| Controller class | `.controller.ts` | `farmer.controller.ts` |
| Controller method | `.controller.ts` | `post-farmer.controller.ts` |
| Service class | `.service.ts` | `farmer.service.ts` |
| Service method | `.service.ts` | `create-farmer.service.ts` |
| Repository class | `.repository.ts` | `farmer.repository.ts` |
| Repository method | `.repository.ts` | `create-farmer.repository.ts` |
| Query constants | `-query.repository.ts` | `farmer-query.repository.ts` |
| DTO types | `.dto.ts` | `farmer.dto.ts` |
| Entity types | `.entity.ts` | `farmer.entity.ts` |
| Infrastructure | `.infrastructure.ts` | `pg.infrastructure.ts` |
| Utility | `.util.ts` | `error.util.ts` |

### DTO vs Entity: Case Convention

- **DTOs** (`shared/dto/`) use **camelCase** — these are the request/response shapes for API consumers.
- **Entities** (`server/app/models/entity/`) use **snake_case** — these mirror the actual PostgreSQL column names.

```ts
// DTO: camelCase
export type PostFarmerRequest = {
  name: string;
  locationId: string;       // camelCase
  addressDetails?: string;  // camelCase
  familySize: number;
};

// Entity: snake_case (matches DB columns)
export type FarmerEntity = {
  id: string;
  name: string;
  location_id: string;      // snake_case
  address_details?: string; // snake_case
  family_size: number;
};
```

---

## 4. Backend Architecture Deep Dive

### 4.1 Domain-Driven Design Pattern

The backend is organized into **domains** (e.g., `auth`, `farmer`, `user`). Each domain has:
- A **Controller** — handles HTTP events, delegates to service
- A **Service** — contains business logic + Joi validation
- A **Repository** — contains all database/Redis queries for one table or key
- A **Query file** — contains all raw SQL strings for a domain

#### The Class-with-Bound-Methods Pattern

Every domain object (controller/service/repository) is a **class**. However, the methods are **standalone exported functions** in separate files, bound to the class in the constructor using `.bind(this)`. The standalone functions use `this: ClassName` as the first (typed) parameter so they can access the class's `protected` properties.

This enables:
- **File-level organization**: each method lives in its own file
- **Type safety**: `this` is typed correctly in every function
- **Testability**: functions can be tested in isolation

---

**Controller Class** (`server/app/controllers/farmer/farmer.controller.ts`):

```ts
import type { FarmerService } from "../../services/farmer/farmer.service";
import type { Logger } from "winston";
import { getListFarmersController } from "./get-list-farmers.controller";
import { postFarmerController } from "./post-farmer.controller";

export class FarmerController {
  constructor(
    protected readonly farmerService: FarmerService,
    protected readonly logger: Logger,
  ) {}

  postFarmer = postFarmerController.bind(this);
  getListFarmers = getListFarmersController.bind(this);
  getFarmerDetails = () => {};
}
```

**Controller Method** (`server/app/controllers/farmer/post-farmer.controller.ts`):

```ts
import type { H3Event, EventHandlerRequest } from 'h3';
import type { FarmerController } from "./farmer.controller";
import { standardErrorResponse } from '../../utils/error.util';

export async function postFarmerController(this: FarmerController, ev: H3Event<EventHandlerRequest>) {
  try {
    const param = await readBody(ev);
    const result = await this.farmerService.createFarmers(param);

    setResponseStatus(ev, 201);
    return result;
  } catch (err) {
    this.logger.error((err as Error).message, { caller: postFarmerController.name });
    throw standardErrorResponse(err as Error);
  }
}
```

**Controller Method with Query Params** (`server/app/controllers/farmer/get-list-farmers.controller.ts`):

```ts
import type { H3Event, EventHandlerRequest } from 'h3';
import type { GetFarmersRequest } from "#shared/dto/farmer.dto";
import type { FarmerController } from "./farmer.controller";
import { standardErrorResponse } from "../../utils/error.util";
import { PaginationQuery } from '#shared/dto/common.dto';

export async function getListFarmersController(this: FarmerController, ev: H3Event<EventHandlerRequest>) {
  try {
    const param = getQuery(ev);
    const queryParam = new PaginationQuery({ page: param.page as string, limit: param.limit as string });
    const paramWithPaging = {
      ...param,
      ...queryParam.getPagination(),
    };
    const result = await this.farmerService.findFarmers(paramWithPaging as GetFarmersRequest);

    setResponseStatus(ev, 200);
    return result;
  } catch (err) {
    this.logger.error((err as Error).message, { caller: getListFarmersController.name });
    throw standardErrorResponse(err as Error);
  }
}
```

---

**Service Class** (`server/app/services/farmer/farmer.service.ts`):

```ts
import type { PgInfrastructure } from "../../infrastructures/pg.infrastructure";
import type { FarmerRepository } from "../../repositories/farmer/farmer.repository";
import type { Logger } from "winston";
import { createFarmersService } from "./create-farmer.service";
import { findFarmersService } from "./find-farmers.service";

export class FarmerService {
  constructor(
    protected readonly db: PgInfrastructure,
    protected readonly farmerRepository: FarmerRepository,
    protected readonly logger: Logger,
  ) {}

  findFarmers = findFarmersService.bind(this);
  createFarmers = createFarmersService.bind(this);
}
```

**Service Method with Joi Validation** (`server/app/services/farmer/create-farmer.service.ts`):

```ts
import type { PostFarmerRequest } from "#shared/dto/farmer.dto";
import type { FarmerService } from "./farmer.service";
import Joi from "joi";

export async function createFarmersService(this: FarmerService, params: PostFarmerRequest): Promise<{id: string}> {
  const schema = Joi.object({
    name: Joi.string().required().max(100),
    locationId: Joi.string().required().uuid(),
    district: Joi.string().optional().max(100),
    subdistrict: Joi.string().optional().max(100),
    addressDetails: Joi.string().optional().max(1000),
    familySize: Joi.number().required().min(1),
    code: Joi.string().optional(),
    imageUploadedFileId: Joi.string().optional().uuid(),
  });

  try {
    await schema.validateAsync(params);
    const id = await this.farmerRepository.createFarmer(params);
    return { id };
  } catch (e) {
    this.logger.error((e as Error).message, { caller: createFarmersService.name });
    throw e;
  }
}
```

**Service Method with Pagination** (`server/app/services/farmer/find-farmers.service.ts`):

```ts
import type { PaginationResponse } from "#shared/dto/common.dto";
import type { GetFarmersRequest, GetFarmersResponse } from "#shared/dto/farmer.dto";
import { PaginationEntity } from "../../models/entity/common.entity";
import type { FarmerService } from "./farmer.service";
import Joi from "joi";

export async function findFarmersService(this: FarmerService, param: GetFarmersRequest): Promise<PaginationResponse<GetFarmersResponse>> {
  const schema = Joi.object({
    search: Joi.string().optional(),
    locationIds: Joi.array().items(Joi.string().uuid()).optional(),
    page: Joi.number().required(),
    limit: Joi.number().required(),
  });

  try {
    await schema.validateAsync(param);
    const pagination = new PaginationEntity(param.page, param.limit);
    const res = await this.farmerRepository.findFarmersByLocationIdsName(param.search, param.locationIds, pagination);
    const data: GetFarmersResponse[] = res.data.map((farmer) => ({
      id: farmer.id,
      name: farmer.name,
      locationId: farmer.location_id,
      district: farmer.district || null,
      subdistrict: farmer.subdistrict || null,
      addressDetails: farmer.address_details || null,
      familySize: farmer.family_size,
      code: farmer.code || null,
      imageUploadedFileId: farmer.image_uploaded_file_id || null,
    }));

    return pagination.buildResponse(data, res.total);
  } catch (e) {
    this.logger.error((e as Error).message, { caller: findFarmersService.name });
    throw e;
  }
}
```

---

**Repository Class** (`server/app/repositories/farmer/farmer.repository.ts`):

```ts
import type { Logger } from "winston";
import { createFarmerRepository } from "./create-farmer.repository";
import { findFarmersByLocationIdsNameRepository } from "./find-farmers-by-location-ids-name.repository";
import type { Pool } from "pg";

export class FarmerRepository {
  constructor(
    protected readonly db: Pool,
    protected readonly logger: Logger,
  ) {}

  findFarmersByLocationIdsName = findFarmersByLocationIdsNameRepository.bind(this);
  createFarmer = createFarmerRepository.bind(this);
}
```

**Query File** (`server/app/repositories/farmer/farmer-query.repository.ts`):

```ts
export const queryCreateFarmer = `-- farmer:queryCreateFarmer
  INSERT INTO admin_users (id, name, location_id, district, subdistrict, address_details, family_size, code, image_uploaded_file_id, created_at, updated_at)
  VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $10)
`;

export const queryFindFarmers = `-- farmer:queryFindFarmers
  SELECT
    COUNT(id) OVER() AS total,
    id, name, location_id, district, subdistrict, address_details,
    family_size, code, image_uploaded_file_id, created_at, updated_at
  FROM admin_users
  WHERE name ILIKE '%' || $1 || '%'
    AND (location_id = ANY($2::uuid[]) OR $2::uuid[] = '{}')
    AND deleted_at IS NULL
  ORDER BY created_at DESC
  LIMIT $3 OFFSET $4
`;
```

**Repository Method** (`server/app/repositories/farmer/create-farmer.repository.ts`):

```ts
import type { FarmerRepository } from "./farmer.repository";
import type { PostFarmerRequest } from "#shared/dto/farmer.dto";
import dayjs from "dayjs";
import * as uuid from 'uuid';
import { getAsyncLocalStorage } from "../../utils/local-storage.util";
import { queryCreateFarmer } from "./farmer-query.repository";

export async function createFarmerRepository(this: FarmerRepository, param: PostFarmerRequest) {
  try {
    const db = getAsyncLocalStorage('pgTx') ?? this.db;   // use tx client if available
    const now = getAsyncLocalStorage('timeNow') ?? dayjs().startOf('second');
    const id = uuid.v7();
    const args = [
      id,
      param.name,
      param.locationId,
      param.district,
      param.subdistrict,
      param.addressDetails,
      param.familySize,
      param.code,
      param.imageUploadedFileId,
      now.toDate(),
    ];

    await db.query(queryCreateFarmer, args);
    return id;
  } catch (e) {
    this.logger.error((e as Error).message, { caller: createFarmerRepository.name });
    throw e;
  }
}
```

---

**DTO Types** (`server/app/models/dto/farmer.dto.ts`):

```ts
import type { PaginationQuery } from "./common.dto";

// Request
export type PostFarmerRequest = {
  name: string;
  locationId: string;
  district?: string;
  subdistrict?: string;
  addressDetails?: string;
  familySize: number;
  code?: string;
  imageUploadedFileId?: string;
};

export type GetFarmersRequest = PaginationQuery & { locationIds: string[] };

// Response
export type GetFarmersResponse = {
  id: string;
  name: string;
  locationId: string;
  district: string | null;
  subdistrict: string | null;
  addressDetails: string | null;
  familySize: number;
  code: string | null;
  imageUploadedFileId: string | null;
};
```

**Entity Types** (`server/app/models/entity/farmer.entity.ts`):

```ts
export type FarmerEntity = {
  id: string;
  name: string;
  location_id: string;        // snake_case matching DB column
  district?: string;
  subdistrict?: string;
  address_details?: string;   // snake_case matching DB column
  family_size: number;        // snake_case matching DB column
  code?: string;
  image_uploaded_file_id?: string;
  created_at: Date;
  updated_at: Date;
  deleted_at?: Date;
};
```

**Common Pagination DTO** (`server/app/models/dto/common.dto.ts`):

```ts
export class PaginationQuery {
  public page: number;
  public limit: number;
  public search: string;

  constructor(paging: { page?: string; limit?: string; search?: string }) {
    this.page = parseInt(paging.page ?? '1');
    this.limit = parseInt(paging.limit ?? '10');
    this.search = paging.search ?? '';
  }

  getPagination() {
    return { page: this.page, limit: this.limit };
  }

  calculateOffset() {
    return (this.page - 1) * this.limit;
  }

  buildResponse<T>(data: T[], total: number): PaginationResponse<T> {
    return {
      data,
      meta: {
        page: this.page,
        limit: this.limit,
        totalData: total,
        totalPage: Math.ceil(total / this.limit),
      },
    };
  }
}

export type PaginationResponse<T> = {
  data: T[];
  meta: {
    page: number;
    limit: number;
    totalData: number;
    totalPage: number;
  };
};

export type MessageResponse = { message: string };
```

---

### 4.2 Singleton Container / Bootstrap

The app uses a **manual dependency injection container** for wiring all backend classes. This avoids Nuxt-level global singletons and keeps the server code portable.

**Container** (`server/app/bootstrap/container.ts`):

```ts
type Factory<T> = () => T;

class Container {
  private singletons = new Map<string, unknown>();
  private factories = new Map<string, Factory<unknown>>();

  register<T>(key: string, factory: Factory<T>) {
    this.factories.set(key, factory);
  }

  resolve<T>(key: string): T {
    if (this.singletons.has(key)) {
      return this.singletons.get(key) as T;
    }
    const factory = this.factories.get(key);
    if (!factory) throw new Error(`No provider for ${key}`);
    const instance = factory();
    this.singletons.set(key, instance);
    return instance as T;
  }
}

export const container = new Container();
```

**Bootstrap** (`server/app/bootstrap/bootstrap.ts`):

```ts
import { AuthController } from '../controllers/auth/auth.controller';
import { FarmerController } from '../controllers/farmer/farmer.controller';
import { PgInfrastructure } from '../infrastructures/pg.infrastructure';
import { RedisInfrastrucutre } from '../infrastructures/redis.infrastructure';
import { AuthRepository } from '../repositories/auth/auth.repository';
import { FarmerRepository } from '../repositories/farmer/farmer.repository';
import { UserRepository } from '../repositories/user/user.repository';
import { AuthService } from '../services/auth/auth.service';
import { FarmerService } from '../services/farmer/farmer.service';
import { Logger } from '../utils/logger.util';
import { container } from './container';

export async function bootstrap() {
  const l = new Logger('./log/logfile');
  const pg = await PgInfrastructure.init(l.log);
  const rds = new RedisInfrastrucutre();

  await rds.init(l.log);

  // Repositories
  const farmerRepo = new FarmerRepository(pg.pg, l.log);
  const authRepo = new AuthRepository(rds.client, l.log);
  const userRepo = new UserRepository(pg.pg, l.log);

  // Services
  const farmerSvc = new FarmerService(pg, farmerRepo, l.log);
  const authSvc = new AuthService(pg.pg, authRepo, userRepo, l.log);

  // Controllers (registered as factories, lazily instantiated on first resolve)
  container.register('FarmerController', () => new FarmerController(farmerSvc, l.log));
  container.register('AuthController', () => new AuthController(authSvc, l.log));
}
```

**Plugin** (`server/plugins/bootstrap.server.ts`) — runs `bootstrap()` once on server start:

```ts
import { bootstrap } from "../app/bootstrap/bootstrap";

export default defineNitroPlugin(() => {
  bootstrap();
});
```

**API Route** (`server/api/farmer/index.get.ts`) — resolves controller from container:

```ts
import type { FarmerController } from "~~/server/app/controllers/farmer/farmer.controller";
import { container } from "~~/server/app/bootstrap/container";

export default defineEventHandler(async (event) => {
  const controller: FarmerController = container.resolve('FarmerController');
  return controller.getListFarmers(event);
});
```

---

### 4.3 Request Context (AsyncLocalStorage)

Every request has a scoped context stored in Node.js `AsyncLocalStorage`. This allows repositories to access per-request data (like the current transaction client) without threading it through function parameters.

**Store Shape** (`server/app/utils/local-storage.util.ts`):

```ts
export type Store = {
  pgTx?: PoolClient;   // active transaction client (set by withTx)
  userId?: string;     // authenticated user ID
  endpoint: string;    // "[METHOD] /path"
  timeNow: Dayjs;      // request start time (consistent for DB timestamps)
  requestId: string;   // UUID v7 for tracing
};
```

**Available Functions:**
- `runWithStore(store, fn)` — runs `fn` inside a new store context
- `getAsyncLocalStorage(key)` — read a value from the current store
- `setAsyncLocalStorage(key, value)` — write a value into the current store
- `getAllAsyncLocalStorage()` — read the whole store

**Middleware** (`server/middleware/default-storage.ts`) — initializes the store for every request:

```ts
import dayjs from "dayjs";
import { runWithStore } from "../app/utils/local-storage.util";
import * as uuid from 'uuid';

export default defineEventHandler((ev) => {
  runWithStore({
    timeNow: dayjs().startOf('second'),
    endpoint: `[${ev.method}] ${ev.path}`,
    requestId: uuid.v7(),
  }, () => {});
});
```

**Transaction Usage** (`server/app/utils/pg-tx.util.ts`):

```ts
import type { Pool } from "pg";
import { setAsyncLocalStorage } from "./local-storage.util.js";

export async function withTx<T>(pool: Pool, fn: () => Promise<T>): Promise<T> {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    setAsyncLocalStorage('pgTx', client);  // injects client into request context
    const result = await fn();
    await client.query("COMMIT");
    return result;
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

In repositories, always use `getAsyncLocalStorage('pgTx') ?? this.db` to participate in transactions automatically:

```ts
const db = getAsyncLocalStorage('pgTx') ?? this.db;
await db.query(queryCreateFarmer, args);
```

---

### 4.4 Error Handling

All controller methods follow the same try/catch pattern, using `standardErrorResponse` to map any error into a standardized H3 error response.

**AppError** (`server/app/utils/error.util.ts`) — custom error with HTTP status code:

```ts
export class AppError extends Error {
  public readonly statusCode: number;
  public readonly data: unknown;

  constructor(message: string, statusCode = 500, data: unknown = {}) {
    super(message);
    this.statusCode = statusCode;
    this.data = data;
    Object.setPrototypeOf(this, new.target.prototype);
  }
}
```

**standardErrorResponse** — maps errors to H3 `createError` with the correct status code:

| Error type | HTTP status |
|---|---|
| `AppError` with `"not found"` in message | 404 |
| `AppError` with `statusCode === 401` | 401 |
| `AppError` with `402 <= statusCode < 500` | matches `statusCode` |
| `AppError` otherwise | 500 |
| `Joi.ValidationError` | 400 (with field-level details) |
| Any other `Error` | 500 (with stack trace in dev) |

All error responses include the `requestId` from the async local storage for traceability.

**Usage in controller methods:**

```ts
} catch (err) {
  this.logger.error((err as Error).message, { caller: postFarmerController.name });
  throw standardErrorResponse(err as Error);
}
```

---

### 4.5 Configuration

All environment variables are loaded in a single typed config object.

**`server/app/configs/config.config.ts`** — exports `envConfig`:

```ts
export const envConfig: EnvConfig = {
  nodeEnv: process.env.NODE_ENV || 'development',
  app: {
    port: Number(process.env.APP_PORT) || 3000,
    name: process.env.APP_NAME || '',
    jwtSecret: process.env.APP_JWT_SECRET || '',
    jwtRefreshSecret: process.env.APP_JWT_REFRESH_SECRET || '',
  },
  pg: {
    user: process.env.PG_USER || '',
    password: process.env.PG_PASS || '',
    host: process.env.PG_HOST || 'localhost',
    port: Number(process.env.PG_PORT) || 5432,
    database: process.env.PG_DB || '',
    queryTimeout: process.env.PG_QUERY_TIMEOUT ? parseInt(process.env.PG_QUERY_TIMEOUT) : undefined,
    lockTimeout: process.env.PG_LOCK_TIMEOUT ? parseInt(process.env.PG_LOCK_TIMEOUT) : undefined,
    connectionTimeout: process.env.PG_CONN_TIMEOUT ? parseInt(process.env.PG_CONN_TIMEOUT) : undefined,
    idleInTransactionSessionTimeout: process.env.PG_IDLE_TX_TIMEOUT ? parseInt(process.env.PG_IDLE_TX_TIMEOUT) : undefined,
  },
  redis: {
    user: process.env.REDIS_USER || '',
    password: process.env.REDIS_PASS || '',
    host: process.env.REDIS_HOST || 'localhost',
    port: Number(process.env.REDIS_PORT) || 6379,
    database: Number(process.env.REDIS_DB) || 0,
    ssl: process.env.REDIS_SSL === 'true',
  },
};
```

Import with: `import { envConfig } from "../../configs/config.config";`

---

## 5. Frontend Architecture Deep Dive

### 5.1 Atomic Design

Components live in `app/components/` and follow the **Atomic Design** methodology. Nuxt auto-imports them with a prefix matching their folder name:

| Folder | Usage in template | Example |
|---|---|---|
| `atom/Button.vue` | `<AtomButton>` | Basic button with variants |
| `atom/Search.vue` | `<AtomSearch>` | Search input with emit |
| `molecule/Toast.vue` | `<MoleculeToast>` | Multi-toast notification |
| `molecule/ProgressRadial.vue` | `<MoleculeProgressRadial>` | SVG circular progress |

**`app/components/atom/Button.vue`** — full code:

```vue
<script lang="ts" setup>
  interface Props {
    type?: "button" | "submit" | "reset"
    variant?: "primary" | "secondary" | "primary-outline" | "send"
    size?: "sm" | "md" | "lg"
    disabled?: boolean
  }

  const props = withDefaults(defineProps<Props>(), {
    type: "button",
    variant: "primary",
    size: "md",
    disabled: false,
  })

  const variantClasses: Record<NonNullable<Props["variant"]>, string> = {
    primary: "button-primary text-white",
    secondary: "border border-soft-200 bg-white",
    "primary-outline": "button-primary-outline",
    send: "bg-weak-100 rounded-xl"
  }

  const sizeClasses: Record<NonNullable<Props["size"]>, string> = {
    sm: "px-3 py-2 text-xs",
    md: "px-4 py-3 text-sm",
    lg: "px-6 py-4 text-sm",
  }

  const buttonClasses = computed(() => [
    sizeClasses[props.size],
    props.disabled ? "bg-weak-100 text-disabled-300" : variantClasses[props.variant],
  ])
</script>

<template>
  <button
    class="flex justify-center items-center gap-2 rounded-lg transition duration-200 hover:opacity-90 cursor-pointer disabled:cursor-not-allowed"
    :disabled="props.disabled"
    :class="buttonClasses"
  >
    <slot />
  </button>
</template>

<style scoped>
  .button-primary {
    background: radial-gradient(75.19% 100% at 45.85% 100%, #80bfb7 0%, #007E6E 100%);
    box-shadow: 0 0.125rem #FFFFFF33 inset;
  }
  .button-primary-outline {
    border: 1px solid transparent;
    background:
      linear-gradient(to right, #f6f8fa, #f6f8fa),
      linear-gradient(180deg, rgba(0, 126, 110, 0.5) 0%, rgba(0, 126, 110, 0.3) 100%);
    background-clip: padding-box, border-box;
    background-origin: padding-box, border-box;
  }
</style>
```

**`app/components/molecule/Toast.vue`** — uses toaster store:

```vue
<script setup lang="ts">
  const toaster = useToaster()
  const noties = computed(() => toaster.toasts)
</script>

<template>
  <section class="fixed top-5 right-5 left-5 z-100 font-medium">
    <div
      v-for="(noty, key) in noties"
      :key="key"
      class="toaster relative bg-white w-full max-w-125 sm:w-125 sm:max-w-none ml-auto rounded-xl border border-soft-200 p-4 my-4 flex items-center justify-between"
    >
      <div class="flex items-center gap-3">
        <div v-if="noty.type === 'SUCCESS'" class="text-white rounded-full bg-success-600 w-4 h-4 flex items-center justify-center">
          <Icon name="lucide:check" class="w-3 h-3" />
        </div>
        <div v-else-if="noty.type === 'ERR'" class="text-white rounded-full bg-error-600 w-4 h-4 flex items-center justify-center">
          <Icon name="lucide:x" class="w-3 h-3" />
        </div>
        <div v-else-if="noty.type === 'WARN'" class="text-white rounded-full bg-warning-700 w-4 h-4 flex items-center justify-center">!</div>
        <div v-else-if="noty.type === 'INFO'" class="text-white rounded-full bg-info-600 w-4 h-4 flex items-center justify-center">!</div>
        <p>{{ noty.message }}</p>
      </div>
      <CloseSvg class="w-4 h-4 cursor-pointer" @click="toaster.delNoty(noty.id)" />
    </div>
  </section>
</template>
```

---

### 5.2 Layouts

Layouts live in `app/layouts/`. Pages opt into a layout via `definePageMeta`.

**`app/layouts/dashboard.vue`** — navigation bar + content slot + Toast:

```vue
<script setup lang="ts">
  const { i18n } = useI18n();
</script>

<template>
  <section>
    <nav class="bg-white text-sub-500 w-full flex justify-center shadow-lg">
      <section class="flex items-center justify-between px-20 max-w-[1440px] w-full">
        <div class="flex gap-6 py-7 text-lg font-medium">
          <NuxtLink :to="routeName.ANALYTICS">{{ i18n('NAVBAR.ANALYTICS') }}</NuxtLink>
          <NuxtLink :to="routeName.FARMER">{{ i18n('NAVBAR.FARMER') }}</NuxtLink>
          <NuxtLink :to="routeName.SALES">{{ i18n('NAVBAR.SALES') }}</NuxtLink>
          <NuxtLink :to="routeName.REPORT">{{ i18n('NAVBAR.REPORT') }}</NuxtLink>
        </div>
        <!-- icons + user profile -->
      </section>
    </nav>
    <section class="mt-10 max-w-[1440px] w-full px-10 mx-auto">
      <slot />
    </section>
    <MoleculeToast />
  </section>
</template>
```

Use in a page:

```vue
<script setup lang="ts">
  definePageMeta({ layout: "dashboard" })
</script>
```

---

### 5.3 Pages

Pages live in `app/pages/` with file-based routing. Dynamic routes use `[id]` folder names.

Route examples:
- `app/pages/index.vue` → `/`
- `app/pages/auth/index.vue` → `/auth`
- `app/pages/dashboard/index.vue` → `/dashboard`
- `app/pages/dashboard/farmers/index.vue` → `/dashboard/farmers`
- `app/pages/dashboard/farmers/[id]/index.vue` → `/dashboard/farmers/:id`

Named route constants are defined in `app/utils/route-name.ts`:

```ts
const routeName = {
  ANALYTICS: "/dashboard",
  FARMER: "/dashboard/farmers",
  FARMER_PRODUCTION: "/dashboard/farmer/production",
  PLANTATION: "/dashboard/plantation",
  REPORT: "/dashboard/report",
  SALES: "/dashboard/sales",
};

export default routeName;
```

---

### 5.4 State Management (Pinia)

Stores use the **composition API** pattern with `defineStore`.

**`app/stores/toaster.ts`** — toast notification manager:

```ts
import { defineStore } from "pinia";
import { computed, ref } from "vue";

type NewToastArgType = {
  type: "ERR" | "WARN" | "INFO" | "SUCCESS";
  message: string;
};
type ToastType = NewToastArgType & { id: number };

export const useToaster = defineStore("toaster", () => {
  const toaster = ref<ToastType[]>([]);
  const toasts = computed(() => toaster.value);

  function newNoty(arg: NewToastArgType) {
    const id = new Date().getTime();
    if (typeof arg.message === "object") arg.message = Object.values(arg.message)[0] as string;
    if (toaster.value.length > 2) toaster.value.shift();
    toaster.value.push({ ...arg, id });
    setTimeout(() => {
      toaster.value = toaster.value.filter((item) => item.id !== id);
    }, 3000);
  }

  function notyErr(message: string) { newNoty({ type: "ERR", message }); }
  function notyWarn(message: string) { newNoty({ type: "WARN", message }); }
  function notyInfo(message: string) { newNoty({ type: "INFO", message }); }
  function notySuccess(message: string) { newNoty({ type: "SUCCESS", message }); }
  function delNoty(id: number) { toaster.value = toaster.value.filter((item) => item.id !== id); }

  return { toasts, notyErr, notyWarn, notyInfo, notySuccess, delNoty };
});
```

Usage in a component: `const toaster = useToaster()` then `toaster.notySuccess('Saved!')`.

---

### 5.5 Composables

Composables live in `app/composables/` and follow the `use-{name}.ts` naming convention. They are auto-imported by Nuxt.

**`app/composables/use-i18n.ts`** — internationalization:

```ts
import enJson from "./i18n/en.json";
import frJson from "./i18n/fr.json";
import idJson from "./i18n/id.json";

export type Language = "EN" | "ID" | "FR";

export default function () {
  const userdata = useUserdataStore();

  function i18n(key: string): string {
    switch (userdata.lang) {
      case "FR": return parseI18nJson(frJson, key);
      case "EN": return parseI18nJson(enJson, key);
      default:   return parseI18nJson(idJson, key);
    }
  }

  return { i18n };
}
```

Add translation keys to `app/composables/i18n/en.json` (and `fr.json`, `id.json`) using dot-notation keys like `"NAVBAR.ANALYTICS"`.

Usage: `const { i18n } = useI18n();` then `i18n('NAVBAR.ANALYTICS')`.

---

### 5.6 Styling

- **Tailwind CSS v4** is integrated via the `@tailwindcss/vite` Vite plugin (not PostCSS).
- Global styles and custom theme tokens are in `app/assets/css/main.css`:

```css
@import "tailwindcss";

@theme {
  --color-primary-500: #007E6E;
  --color-primary-200: #80BFB7;
  /* ... success, error, warning, info, neutral, soft, strong, weak ... */
  --font-family-sans: 'Public Sans', sans-serif;
}
```

- Component-level custom CSS uses `<style scoped>` in `.vue` files.
- Icons are served from `@nuxt/icon` in CSS mode. Use `<Icon name="lucide:check" />` or `<Icon name="svg-spinners:ring-resize" />`.

---

## 6. Step-by-Step: Adding a New Backend Feature

The following is a complete walkthrough for adding a **Product** domain. Replace `product`/`Product` with your actual domain name.

### Step 1 — Create DTO Types

**`server/app/models/dto/product.dto.ts`**

```ts
import type { PaginationQuery } from "./common.dto";

// Request
export type PostProductRequest = {
  name: string;
  farmerId: string;
  area: number;
  description?: string;
};

export type GetProductsRequest = PaginationQuery & { farmerId?: string };

// Response
export type GetProductsResponse = {
  id: string;
  name: string;
  farmerId: string;
  area: number;
  description: string | null;
  createdAt: Date;
};
```

### Step 2 — Create Entity Type

**`server/app/models/entity/product.entity.ts`**

```ts
export type ProductEntity = {
  id: string;
  name: string;
  farmer_id: string;     // snake_case matching DB column
  area: number;
  description?: string;
  created_at: Date;
  updated_at: Date;
  deleted_at?: Date;
};
```

### Step 3 — Create Query File

**`server/app/repositories/product/product-query.repository.ts`**

```ts
export const queryCreateProduct = `-- product:queryCreateProduct
  INSERT INTO products (id, name, farmer_id, area, description, created_at, updated_at)
  VALUES ($1, $2, $3, $4, $5, $6, $6)
`;

export const queryFindProducts = `-- product:queryFindProducts
  SELECT
    COUNT(*) OVER() AS total,
    id, name, farmer_id, area, description, created_at, updated_at
  FROM products
  WHERE ($1::uuid IS NULL OR farmer_id = $1)
    AND deleted_at IS NULL
  ORDER BY created_at DESC
  LIMIT $2 OFFSET $3
`;
```

### Step 4 — Create Repository Methods

**`server/app/repositories/product/create-product.repository.ts`**

```ts
import type { ProductRepository } from "./product.repository";
import type { PostProductRequest } from "#shared/dto/product.dto";
import dayjs from "dayjs";
import * as uuid from 'uuid';
import { getAsyncLocalStorage } from "../../utils/local-storage.util";
import { queryCreateProduct } from "./product-query.repository";

export async function createProductRepository(this: ProductRepository, param: PostProductRequest) {
  try {
    const db = getAsyncLocalStorage('pgTx') ?? this.db;
    const now = getAsyncLocalStorage('timeNow') ?? dayjs().startOf('second');
    const id = uuid.v7();
    const args = [id, param.name, param.farmerId, param.area, param.description, now.toDate()];

    await db.query(queryCreateProduct, args);
    return id;
  } catch (e) {
    this.logger.error((e as Error).message, { caller: createProductRepository.name });
    throw e;
  }
}
```

**`server/app/repositories/product/find-products.repository.ts`**

```ts
import type { ProductRepository } from "./product.repository";
import type { ProductEntity } from "../../models/entity/product.entity";
import type { PaginationEntity } from "../../models/entity/common.entity";
import { getAsyncLocalStorage } from "../../utils/local-storage.util";
import { queryFindProducts } from "./product-query.repository";

export async function findProductsRepository(
  this: ProductRepository,
  farmerId: string | undefined,
  pagination: PaginationEntity,
): Promise<{ data: ProductEntity[]; total: number }> {
  try {
    const db = getAsyncLocalStorage('pgTx') ?? this.db;
    const res = await db.query<ProductEntity & { total: number }>(
      queryFindProducts,
      [farmerId ?? null, pagination.limit, pagination.calculateOffset()],
    );

    return { data: res.rows, total: res.rows[0]?.total ?? 0 };
  } catch (e) {
    this.logger.error((e as Error).message, { caller: findProductsRepository.name });
    throw e;
  }
}
```

### Step 5 — Create Repository Class

**`server/app/repositories/product/product.repository.ts`**

```ts
import type { Pool } from "pg";
import type { Logger } from "winston";
import { createProductRepository } from "./create-product.repository";
import { findProductsRepository } from "./find-products.repository";

export class ProductRepository {
  constructor(
    protected readonly db: Pool,
    protected readonly logger: Logger,
  ) {}

  createProduct = createProductRepository.bind(this);
  findProducts = findProductsRepository.bind(this);
}
```

### Step 6 — Create Service Methods

**`server/app/services/product/create-product.service.ts`**

```ts
import type { PostProductRequest } from "#shared/dto/product.dto";
import type { ProductService } from "./product.service";
import Joi from "joi";

export async function createProductService(this: ProductService, params: PostProductRequest): Promise<{ id: string }> {
  const schema = Joi.object({
    name: Joi.string().required().max(200),
    farmerId: Joi.string().required().uuid(),
    area: Joi.number().required().min(0),
    description: Joi.string().optional().max(1000),
  });

  try {
    await schema.validateAsync(params);
    const id = await this.productRepository.createProduct(params);
    return { id };
  } catch (e) {
    this.logger.error((e as Error).message, { caller: createProductService.name });
    throw e;
  }
}
```

**`server/app/services/product/find-products.service.ts`**

```ts
import type { PaginationResponse } from "#shared/dto/common.dto";
import type { GetProductsRequest, GetProductsResponse } from "#shared/dto/product.dto";
import { PaginationEntity } from "../../models/entity/common.entity";
import type { ProductService } from "./product.service";
import Joi from "joi";

export async function findProductsService(
  this: ProductService,
  param: GetProductsRequest,
): Promise<PaginationResponse<GetProductsResponse>> {
  const schema = Joi.object({
    farmerId: Joi.string().uuid().optional(),
    page: Joi.number().required(),
    limit: Joi.number().required(),
    search: Joi.string().optional(),
  });

  try {
    await schema.validateAsync(param);
    const pagination = new PaginationEntity(param.page, param.limit);
    const res = await this.productRepository.findProducts(param.farmerId, pagination);
    const data: GetProductsResponse[] = res.data.map((p) => ({
      id: p.id,
      name: p.name,
      farmerId: p.farmer_id,
      area: p.area,
      description: p.description || null,
      createdAt: p.created_at,
    }));

    return pagination.buildResponse(data, res.total);
  } catch (e) {
    this.logger.error((e as Error).message, { caller: findProductsService.name });
    throw e;
  }
}
```

### Step 7 — Create Service Class

**`server/app/services/product/product.service.ts`**

```ts
import type { PgInfrastructure } from "../../infrastructures/pg.infrastructure";
import type { ProductRepository } from "../../repositories/product/product.repository";
import type { Logger } from "winston";
import { createProductService } from "./create-product.service";
import { findProductsService } from "./find-products.service";

export class ProductService {
  constructor(
    protected readonly db: PgInfrastructure,
    protected readonly productRepository: ProductRepository,
    protected readonly logger: Logger,
  ) {}

  createProduct = createProductService.bind(this);
  findProducts = findProductsService.bind(this);
}
```

### Step 8 — Create Controller Methods

**`server/app/controllers/product/post-product.controller.ts`**

```ts
import type { H3Event, EventHandlerRequest } from 'h3';
import type { ProductController } from "./product.controller";
import { standardErrorResponse } from '../../utils/error.util';

export async function postProductController(this: ProductController, ev: H3Event<EventHandlerRequest>) {
  try {
    const param = await readBody(ev);
    const result = await this.productService.createProduct(param);

    setResponseStatus(ev, 201);
    return result;
  } catch (err) {
    this.logger.error((err as Error).message, { caller: postProductController.name });
    throw standardErrorResponse(err as Error);
  }
}
```

**`server/app/controllers/product/get-list-products.controller.ts`**

```ts
import type { H3Event, EventHandlerRequest } from 'h3';
import type { GetProductsRequest } from "#shared/dto/product.dto";
import type { ProductController } from "./product.controller";
import { standardErrorResponse } from "../../utils/error.util";
import { PaginationQuery } from '#shared/dto/common.dto';

export async function getListProductsController(this: ProductController, ev: H3Event<EventHandlerRequest>) {
  try {
    const param = getQuery(ev);
    const queryParam = new PaginationQuery({ page: param.page as string, limit: param.limit as string });
    const paramWithPaging = { ...param, ...queryParam.getPagination() };
    const result = await this.productService.findProducts(paramWithPaging as GetProductsRequest);

    setResponseStatus(ev, 200);
    return result;
  } catch (err) {
    this.logger.error((err as Error).message, { caller: getListProductsController.name });
    throw standardErrorResponse(err as Error);
  }
}
```

### Step 9 — Create Controller Class

**`server/app/controllers/product/product.controller.ts`**

```ts
import type { ProductService } from "../../services/product/product.service";
import type { Logger } from "winston";
import { postProductController } from "./post-product.controller";
import { getListProductsController } from "./get-list-products.controller";

export class ProductController {
  constructor(
    protected readonly productService: ProductService,
    protected readonly logger: Logger,
  ) {}

  postProduct = postProductController.bind(this);
  getListProducts = getListProductsController.bind(this);
}
```

### Step 10 — Register in Bootstrap

Update **`server/app/bootstrap/bootstrap.ts`** to add the new domain:

```ts
import { ProductController } from '../controllers/product/product.controller';
import { ProductRepository } from '../repositories/product/product.repository';
import { ProductService } from '../services/product/product.service';

// inside bootstrap():
const productRepo = new ProductRepository(pg.pg, l.log);
const productSvc = new ProductService(pg, productRepo, l.log);
container.register('ProductController', () => new ProductController(productSvc, l.log));
```

### Step 11 — Create API Routes

**`server/api/products/index.get.ts`**

```ts
import type { ProductController } from "~~/server/app/controllers/product/product.controller";
import { container } from "~~/server/app/bootstrap/container";

export default defineEventHandler(async (event) => {
  const controller: ProductController = container.resolve('ProductController');
  return controller.getListProducts(event);
});
```

**`server/api/products/index.post.ts`**

```ts
import type { ProductController } from "~~/server/app/controllers/product/product.controller";
import { container } from "~~/server/app/bootstrap/container";

export default defineEventHandler(async (event) => {
  const controller: ProductController = container.resolve('ProductController');
  return controller.postProduct(event);
});
```

### Step 12 — Create DB Migration

```bash
npm run migrate:new
# Enter migration name: create_products_table
```

This creates a new file in `db/postgres/migration/`. Fill in the SQL:

```sql
-- Up
CREATE TABLE products (
  id UUID PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  farmer_id UUID NOT NULL REFERENCES admin_users(id),
  area NUMERIC(10, 2) NOT NULL DEFAULT 0,
  description TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMPTZ
);

-- Down
DROP TABLE IF EXISTS products;
```

Apply the migration:

```bash
npm run migrate:up
```

---

## 7. Step-by-Step: Adding a New Frontend Feature

Complete walkthrough for adding a **Products** section to the dashboard.

### Step 1 — Create an Atom (if needed)

**`app/components/atom/Badge.vue`**

```vue
<script lang="ts" setup>
  interface Props {
    variant?: "success" | "error" | "warning" | "info" | "neutral"
  }

  const props = withDefaults(defineProps<Props>(), {
    variant: "neutral",
  })

  const variantClasses: Record<NonNullable<Props["variant"]>, string> = {
    success: "bg-success-100 text-success-700",
    error:   "bg-error-100 text-error-700",
    warning: "bg-warning-100 text-warning-700",
    info:    "bg-info-100 text-info-700",
    neutral: "bg-soft-100 text-sub-500",
  }

  const badgeClass = computed(() => variantClasses[props.variant])
</script>

<template>
  <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium" :class="badgeClass">
    <slot />
  </span>
</template>
```

Usage: `<AtomBadge variant="success">Active</AtomBadge>`

### Step 2 — Create a Molecule

**`app/components/molecule/ProductCard.vue`**

```vue
<script lang="ts" setup>
  interface Props {
    id: string
    name: string
    farmerId: string
    area: number
    description?: string | null
  }

  defineProps<Props>()
  const emit = defineEmits<{ (e: "click", id: string): void }>()
</script>

<template>
  <article
    class="bg-white rounded-xl border border-soft-200 p-4 cursor-pointer hover:shadow-md transition-shadow"
    @click="emit('click', id)"
  >
    <div class="flex items-center justify-between mb-2">
      <h3 class="font-semibold text-strong-900 truncate">{{ name }}</h3>
      <AtomBadge variant="info">{{ area }} ha</AtomBadge>
    </div>
    <p v-if="description" class="text-sm text-sub-500 line-clamp-2">{{ description }}</p>
  </article>
</template>
```

### Step 3 — Create a Pinia Store (if needed)

**`app/stores/product.ts`**

```ts
import { defineStore } from "pinia";
import { ref } from "vue";

type Product = {
  id: string;
  name: string;
  farmerId: string;
  area: number;
  description: string | null;
  createdAt: Date;
};

export const useProductStore = defineStore("product", () => {
  const products = ref<Product[]>([]);
  const isLoading = ref(false);

  async function fetchProducts(farmerId?: string) {
    isLoading.value = true;
    try {
      const query = farmerId ? `?farmerId=${farmerId}` : '';
      const res = await $fetch<{ data: Product[] }>(`/api/products${query}`);
      products.value = res.data;
    } finally {
      isLoading.value = false;
    }
  }

  return { products, isLoading, fetchProducts };
});
```

### Step 4 — Create a Composable (if needed)

**`app/composables/use-product.ts`**

```ts
export default function () {
  const store = useProductStore();
  const toaster = useToaster();

  async function loadProducts(farmerId?: string) {
    try {
      await store.fetchProducts(farmerId);
    } catch {
      toaster.notyErr("Failed to load products");
    }
  }

  return { products: store.products, isLoading: store.isLoading, loadProducts };
}
```

### Step 5 — Create a Page

**`app/pages/dashboard/products/index.vue`**

```vue
<script setup lang="ts">
  definePageMeta({ layout: "dashboard" });

  const { products, isLoading, loadProducts } = useProduct();
  const router = useRouter();

  onMounted(() => loadProducts());

  function goToProduct(id: string) {
    router.push(`/dashboard/products/${id}`);
  }
</script>

<template>
  <div>
    <div class="flex items-center justify-between mb-6">
      <h1 class="text-2xl font-bold text-strong-900">Products</h1>
      <AtomButton variant="primary" @click="router.push('/dashboard/products/new')">
        <Icon name="lucide:plus" class="w-4 h-4" />
        Add Product
      </AtomButton>
    </div>

    <div v-if="isLoading" class="flex justify-center py-20">
      <Icon name="svg-spinners:ring-resize" class="w-8 h-8 text-primary-500" />
    </div>

    <div v-else-if="products.length === 0" class="text-center py-20 text-sub-500">
      No products yet.
    </div>

    <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
      <MoleculeProductCard
        v-for="product in products"
        :key="product.id"
        v-bind="product"
        @click="goToProduct"
      />
    </div>
  </div>
</template>
```

### Step 6 — Add Route Constant

Update `app/utils/route-name.ts`:

```ts
const routeName = {
  // ... existing routes
  PRODUCT: "/dashboard/products",
};

export default routeName;
```

---

## 8. Database Migrations

Migrations are managed with `@dogulabs/sql-migrator`.

```bash
# Create a new migration file
npm run migrate:new
# Prompts for migration name; creates a file in db/postgres/migration/

# Apply all pending migrations
npm run migrate:up

# Roll back the last migration
npm run migrate:down
```

Migration files are stored in `db/postgres/migration/` and are run in chronological order based on the filename prefix (timestamp or sequential number).

---

## 9. Environment Setup

### Prerequisites

- Node.js 20+
- PostgreSQL 14+
- Redis 7+

### Local Setup

```bash
# 1. Clone and install
git clone https://github.com/moons-id/ts-nuxt-ska.git
cd ts-nuxt-ska
npm install

# 2. Configure environment
cp .env.example .env
# Edit .env with your local database credentials

# 3. Apply database migrations
npm run migrate:up

# 4. Start dev server
npm run dev
# App available at http://localhost:3000
```

### Environment Variables (`.env.example`)

```bash
APP_PORT=3000
APP_NAME=Citrus
APP_JWT_SECRET=appJwtSecret
APP_JWT_REFRESH_SECRET=AppJwtRefreshSecret

PG_HOST=localhost
PG_PORT=5432
PG_DB=citrus
PG_USER=postgres
PG_PASS=postgres
PG_QUERY_TIMEOUT=15000
PG_LOCK_TIMEOUT=30000
PG_CONN_TIMEOUT=60000
PG_IDLE_TX_TIMEOUT=15000

REDIS_USER=
REDIS_PASS=
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0
REDIS_SSL=false
```

### Build for Production

```bash
npm run build
# Output in .output/
```

---

## 10. Git Workflow

- **Feature branches**: `feature/add-product-module`
- **Bugfix branches**: `bugfix/fix-farmer-pagination`
- **Atomic commits**: each commit should represent one logical change
- **Never push directly to `main`/`master`**: always open a pull request
- **Branch naming**: lowercase, kebab-case, prefixed with `feature/`, `bugfix/`, `chore/`, or `hotfix/`

---

## 11. Key Patterns & Rules Summary

| Rule | Detail |
|---|---|
| **Validation location** | Always in the **service layer** using Joi (`schema.validateAsync`) |
| **One repository per table/Redis key** | `FarmerRepository` → `admin_users` table; `AuthRepository` → Redis tokens |
| **All SQL in query file** | Every SQL string for a domain lives in `*-query.repository.ts` |
| **Transaction support** | Repositories use `getAsyncLocalStorage('pgTx') ?? this.db` |
| **ID generation** | Use `uuid.v7()` for all entity IDs |
| **Timestamps** | Use `getAsyncLocalStorage('timeNow') ?? dayjs().startOf('second')` in repositories |
| **Controller try/catch** | Every controller method wraps in try/catch + `standardErrorResponse` |
| **Logger caller** | Always pass `{ caller: functionName.name }` to `this.logger.error(...)` |
| **DTO casing** | camelCase (for API in/out) |
| **Entity casing** | snake_case (matches DB column names) |
| **Container keys** | Use `'PascalCaseControllerName'` strings as container keys |
| **Auto-import prefixes** | Atoms → `Atom*`; Molecules → `Molecule*` |
| **Store access** | Use `useToaster()` / `useUserdataStore()` in components/composables |
| **i18n** | Add keys to `app/composables/i18n/{en,fr,id}.json`, access via `useI18n()` |
# AGENTS.md — AI Agent Reference Guide

Self-contained guide for AI coding agents (GitHub Copilot, Claude, Cursor, etc.). Read this file instead of scanning the codebase. For deep dives and full examples, see `DEVELOPER_GUIDE.md`.

---

## 1. Project Identity

**Nuxt 4 full-stack app** — SSR disabled (SPA mode), Nitro server for API, Vue 3 SPA client, TypeScript throughout.

| Category | Key Dependencies |
|---|---|
| Frontend | Nuxt 4, Vue 3, TypeScript, Tailwind CSS v4 (`@tailwindcss/vite`), Pinia, Leaflet, `@nuxt/icon` (CSS mode — Lucide + SVG Spinners), dayjs |
| Backend | Nitro (bundled), PostgreSQL (`pg`), Redis (`redis`), bcrypt, jsonwebtoken (JWT access + refresh), Joi validation, Winston logging, uuid v7, dayjs |
| DB/Infra | `@dogulabs/sql-migrator` for migrations, `pg` Pool for queries, Redis for token caching |

---

## 2. Directory Structure

```
project-root/
├── app/                              # Frontend (Nuxt 4 app directory)
│   ├── app.vue                       # Root: <NuxtLayout> + <NuxtPage>
│   ├── assets/
│   │   ├── css/main.css              # Global Tailwind CSS entry + custom theme tokens
│   │   └── img/                      # Static images
│   ├── components/
│   │   ├── atom/                     # Atomic Design: atoms (auto-imported as <AtomX>)
│   │   │   ├── Button.vue
│   │   │   └── Search.vue
│   │   └── molecule/                 # Atomic Design: molecules (auto-imported as <MoleculeX>)
│   │       ├── Toast.vue
│   │       └── ProgressRadial.vue
│   ├── composables/
│   │   ├── i18n/
│   │   │   ├── en.json               # English translations
│   │   │   ├── fr.json               # French translations
│   │   │   └── id.json               # Indonesian translations
│   │   └── use-i18n.ts               # i18n composable (auto-imported)
│   ├── layouts/
│   │   └── dashboard.vue             # Dashboard layout: nav + <slot> + <MoleculeToast>
│   ├── pages/                        # File-based routing
│   │   ├── index.vue                 # / → redirects to /dashboard
│   │   ├── auth/index.vue            # /auth — login/register
│   │   └── dashboard/
│   │       ├── index.vue             # /dashboard — analytics (Leaflet map)
│   │       ├── farmers/
│   │       │   ├── index.vue         # /dashboard/farmers — list
│   │       │   ├── productions/index.vue
│   │       │   └── [id]/index.vue    # /dashboard/farmers/:id — detail
│   │       └── plantations/
│   │           ├── index.vue
│   │           └── [id]/index.vue
│   ├── stores/
│   │   ├── toaster.ts                # Toast notifications (Pinia)
│   │   └── user.ts                   # User session (Pinia)
│   └── utils/
│       └── route-name.ts             # Named route constants
├── server/                           # Backend (Nitro server)
│   ├── api/                          # API route handlers (file-based, HTTP method suffix)
│   │   └── farmers/index.get.ts      # GET /api/farmers
│   ├── app/
│   │   ├── bootstrap/
│   │   │   ├── container.ts          # Singleton DI container (register/resolve)
│   │   │   └── bootstrap.ts          # Wires infra → repos → services → controllers
│   │   ├── configs/
│   │   │   └── config.config.ts      # Typed env config (envConfig)
│   │   ├── controllers/              # Grouped by domain
│   │   │   ├── auth/
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── login.controller.ts
│   │   │   │   └── register.controller.ts
│   │   │   └── farmer/
│   │   │       ├── farmer.controller.ts
│   │   │       ├── post-farmer.controller.ts
│   │   │       └── get-list-farmers.controller.ts
│   │   ├── infrastructures/
│   │   │   ├── pg.infrastructure.ts  # PostgreSQL Pool wrapper
│   │   │   └── redis.infrastructure.ts # Redis client wrapper
│   │   ├── models/
│   │   │   └── entity/               # DB row types (snake_case = DB column names)
│   │   │       ├── common.entity.ts  # PaginationEntity
│   │   │       ├── farmer.entity.ts
│   │   │       └── uploaded-file.entity.ts
│   │   ├── repositories/             # Grouped by domain
│   │   │   ├── auth/
│   │   │   │   ├── auth-query.repository.ts
│   │   │   │   ├── auth.repository.ts
│   │   │   │   └── *.repository.ts   # one file per method
│   │   │   ├── farmer/
│   │   │   │   ├── farmer-query.repository.ts
│   │   │   │   ├── farmer.repository.ts
│   │   │   │   └── *.repository.ts
│   │   │   └── user/
│   │   │       ├── user-query.repository.ts
│   │   │       ├── user.repository.ts
│   │   │       └── *.repository.ts
│   │   ├── services/                 # Grouped by domain
│   │   │   ├── auth/
│   │   │   │   ├── auth.service.ts
│   │   │   │   └── *.service.ts      # one file per method
│   │   │   └── farmer/
│   │   │       ├── farmer.service.ts
│   │   │       └── *.service.ts
│   │   └── utils/
│   │       ├── constants/
│   │       │   ├── role.constant.ts  # ROLE_SUPER_USER_ID
│   │       │   └── time.constant.ts
│   │       ├── error.util.ts         # AppError + standardErrorResponse
│   │       ├── logger.util.ts        # Winston logger
│   │       ├── local-storage.util.ts # AsyncLocalStorage helpers
│   │       └── pg-tx.util.ts         # withTx transaction wrapper
│   ├── middleware/
│   │   └── default-storage.ts        # Initializes AsyncLocalStorage per request
│   └── plugins/
│       └── bootstrap.server.ts       # Runs bootstrap() on server start
├── db/
│   └── postgres/migration/           # SQL migration files
├── shared/                           # Shared between frontend and backend
│   └── dto/                          # Data Transfer Objects (camelCase)
│       ├── auth.dto.ts
│       ├── common.dto.ts             # PaginationQuery, PaginationResponse, MessageResponse
│       └── farmer.dto.ts
├── public/                           # Static public assets
├── nuxt.config.ts
├── package.json
├── tsconfig.json
└── eslint.config.mjs
```

---

## 3. Naming Conventions

| Category | Convention | Examples |
|---|---|---|
| Functions & variables | `camelCase` | `loginService`, `farmerRepo`, `getListFarmers` |
| Classes | `PascalCase` | `AuthController`, `FarmerService`, `UserRepository` |
| Constants | `UPPER_SNAKE_CASE` | `ROLE_SUPER_USER_ID` |
| Files | `kebab-case` | `login.controller.ts`, `create-farmer.service.ts` |
| Vue components | `PascalCase` | `Button.vue`, `Toast.vue` |
| Composables | `use-{name}.ts` | `use-i18n.ts`, `use-product.ts` |
| Pinia stores | `{name}.ts` | `toaster.ts`, `user.ts` |
| API routes | `index.{method}.ts` | `index.get.ts`, `index.post.ts` |

---

## 4. File Suffix Conventions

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

---

## 5. DTO vs Entity Casing Rule

- **DTOs** (`shared/dto/`) — **camelCase**: API request/response shapes consumed by frontend and API routes.
- **Entities** (`server/app/models/entity/`) — **snake_case**: mirror PostgreSQL column names exactly.

```ts
// DTO (shared/dto/farmer.dto.ts) — camelCase
export type PostFarmerRequest = {
  locationId: string;       // camelCase
  addressDetails?: string;
  familySize: number;
};

// Entity (server/app/models/entity/farmer.entity.ts) — snake_case
export type FarmerEntity = {
  location_id: string;      // snake_case = DB column
  address_details?: string;
  family_size: number;
};
```

---

## 6. Backend Architecture — Class-with-Bound-Methods Pattern

**This is the core pattern of the entire backend.** Every domain has a Controller, Service, and Repository. Each is a **class** whose methods are **standalone exported functions** in separate files, bound to the class in the constructor via `.bind(this)`. The standalone functions use `this: ClassName` as the typed first parameter to access `protected` class properties.

### Class file — imports and binds methods

```ts
// server/app/controllers/farmer/farmer.controller.ts
import { getListFarmersController } from "./get-list-farmers.controller";
import { postFarmerController } from "./post-farmer.controller";
import type { FarmerService } from "../../services/farmer/farmer.service";
import type { Logger } from "winston";

export class FarmerController {
  constructor(
    protected readonly farmerService: FarmerService,
    protected readonly logger: Logger,
  ) {}

  postFarmer = postFarmerController.bind(this);
  getListFarmers = getListFarmersController.bind(this);
}
```

### Method file — standalone function with typed `this`

```ts
// server/app/controllers/farmer/post-farmer.controller.ts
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

The same pattern applies to Service classes (bound to `FarmerService`) and Repository classes (bound to `FarmerRepository`).

---

## 7. Backend Flow: Controller → Service → Repository → Query

| Layer | Responsibility | Key APIs |
|---|---|---|
| **Controller** | Handle H3 event, read body/query, call service, set response status | `readBody(ev)`, `getQuery(ev)`, `setResponseStatus(ev, 201)`, `standardErrorResponse` |
| **Service** | Joi validation, business logic, call repository | `schema.validateAsync(params)`, `this.repository.method()` |
| **Repository** | Execute SQL/Redis, use tx-aware db client, generate IDs | `getAsyncLocalStorage('pgTx') ?? this.db`, `uuid.v7()`, `getAsyncLocalStorage('timeNow')` |
| **Query file** | Raw SQL strings only — no logic | exported `const queryXxx = \`...\`` |

### Repository method pattern

```ts
// server/app/repositories/farmer/create-farmer.repository.ts
export async function createFarmerRepository(this: FarmerRepository, param: PostFarmerRequest) {
  try {
    const db = getAsyncLocalStorage('pgTx') ?? this.db;          // transaction-aware
    const now = getAsyncLocalStorage('timeNow') ?? dayjs().startOf('second');
    const id = uuid.v7();
    await db.query(queryCreateFarmer, [id, param.name, param.locationId, now.toDate()]);
    return id;
  } catch (e) {
    this.logger.error((e as Error).message, { caller: createFarmerRepository.name });
    throw e;
  }
}
```

### Query file pattern

```ts
// server/app/repositories/farmer/farmer-query.repository.ts
// Note: farmer data is stored in the `admin_users` table (actual DB table name)
export const queryCreateFarmer = `-- farmer:queryCreateFarmer
  INSERT INTO admin_users (id, name, location_id, created_at, updated_at)
  VALUES ($1, $2, $3, $4, $4)
`;
```

---

## 8. Singleton Container & Bootstrap

Manual DI container — avoids Nuxt globals and keeps server code portable.

```ts
// server/app/bootstrap/container.ts (simplified)
class Container {
  register<T>(key: string, factory: () => T) { ... }
  resolve<T>(key: string): T { ... }   // lazy singleton on first resolve
}
export const container = new Container();
```

```ts
// server/app/bootstrap/bootstrap.ts — wiring order: infra → repo → service → controller
export async function bootstrap() {
  const pg = await PgInfrastructure.init(l.log);
  const farmerRepo = new FarmerRepository(pg.pg, l.log);
  const farmerSvc  = new FarmerService(pg, farmerRepo, l.log);
  container.register('FarmerController', () => new FarmerController(farmerSvc, l.log));
}
```

```ts
// server/plugins/bootstrap.server.ts — runs once on server start
export default defineNitroPlugin(() => { bootstrap(); });
```

```ts
// server/api/farmers/index.get.ts — API route resolves from container
export default defineEventHandler(async (event) => {
  const controller: FarmerController = container.resolve('FarmerController');
  return controller.getListFarmers(event);
});
```

> **Container keys are PascalCase strings** matching the class name: `'FarmerController'`, `'AuthController'`.

---

## 9. Request Context (AsyncLocalStorage)

Every request gets a scoped store initialized in `server/middleware/default-storage.ts` via `runWithStore`.

### Store shape

```ts
type Store = {
  pgTx?: PoolClient;   // active transaction client (set by withTx)
  userId?: string;     // authenticated user ID
  endpoint: string;    // "[METHOD] /path"
  timeNow: Dayjs;      // request start time — use for all DB timestamps
  requestId: string;   // uuid v7 — included in all error responses
};
```

### Helper functions (`server/app/utils/local-storage.util.ts`)

| Function | Usage |
|---|---|
| `runWithStore(store, fn)` | Initialize store for a request (middleware) |
| `getAsyncLocalStorage(key)` | Read value from current request store |
| `setAsyncLocalStorage(key, value)` | Write value into current request store |
| `getAllAsyncLocalStorage()` | Read entire store |

### Transaction wrapper (`server/app/utils/pg-tx.util.ts`)

```ts
// Injects pgTx into store; repositories pick it up automatically
await withTx(pool, async () => {
  await repo.createFarmer(params);
  await repo.createPlantation(params);
});
```

---

## 10. Error Handling

```ts
// server/app/utils/error.util.ts
export class AppError extends Error {
  constructor(message: string, public readonly statusCode = 500, public readonly data: unknown = {}) { ... }
}
```

### `standardErrorResponse(err)` mapping

| Error type | HTTP status |
|---|---|
| `AppError` with `"not found"` in message | 404 |
| `AppError` with `statusCode === 401` | 401 |
| `AppError` with `402 <= statusCode < 500` | matches `statusCode` |
| `AppError` otherwise | 500 |
| `Joi.ValidationError` | 400 with field-level details |
| Any other `Error` | 500 |

All error responses include `requestId` from the async local storage for tracing.

### Controller try/catch template

```ts
} catch (err) {
  this.logger.error((err as Error).message, { caller: methodFunctionName.name });
  throw standardErrorResponse(err as Error);
}
```

---

## 11. Frontend Architecture — Atomic Design

### Components

| Folder | Auto-import prefix | Example usage |
|---|---|---|
| `app/components/atom/` | `<Atom*>` | `<AtomButton variant="primary">` |
| `app/components/molecule/` | `<Molecule*>` | `<MoleculeToast />` |

### Layouts

Pages opt in via `definePageMeta({ layout: "dashboard" })`. Available layouts: `dashboard.vue`.

### Pages & Routing

File-based routing in `app/pages/`. Dynamic routes use `[id]` folder names.

```
app/pages/dashboard/farmers/[id]/index.vue  →  /dashboard/farmers/:id
```

Route constants in `app/utils/route-name.ts` — always use these instead of hardcoded strings.

### State (Pinia)

Stores in `app/stores/` use composition API:

```ts
export const useToaster = defineStore("toaster", () => {
  const toasts = ref<ToastType[]>([]);
  function notySuccess(message: string) { ... }
  return { toasts, notySuccess, notyErr, notyWarn, notyInfo, delNoty };
});
```

Usage: `const toaster = useToaster(); toaster.notySuccess('Saved!')`.

### Composables

`app/composables/use-{name}.ts` — auto-imported by Nuxt.

```ts
// app/composables/use-i18n.ts
export default function () {
  function i18n(key: string): string { ... }   // e.g. i18n('NAVBAR.ANALYTICS')
  return { i18n };
}
```

Usage: `const { i18n } = useI18n(); i18n('NAVBAR.ANALYTICS')`.

### Icons

```html
<Icon name="lucide:check" class="w-4 h-4" />
<Icon name="svg-spinners:ring-resize" class="w-8 h-8 text-primary-500" />
```

### i18n

Add keys to **all three** locale files: `app/composables/i18n/en.json`, `fr.json`, `id.json`.

---

## 12. Step-by-Step: Adding a New Backend Feature

Replace `{domain}` / `{Domain}` with your actual domain name (e.g., `product` / `Product`).

1. **DTO** — `shared/dto/{domain}.dto.ts`
    - `camelCase` fields; export `Post{Domain}Request`, `Get{Domain}sRequest`, `Get{Domain}sResponse`

2. **Entity** — `server/app/models/entity/{domain}.entity.ts`
    - `snake_case` fields matching DB column names; export `{Domain}Entity`

3. **Query file** — `server/app/repositories/{domain}/{domain}-query.repository.ts`
    - Export `const queryCreate{Domain}` and `const queryFind{Domain}s` (raw SQL strings only)

4. **Repository methods** — `server/app/repositories/{domain}/create-{domain}.repository.ts`, `find-{domain}s.repository.ts`
    - Use `getAsyncLocalStorage('pgTx') ?? this.db`, `uuid.v7()`, `getAsyncLocalStorage('timeNow')`

5. **Repository class** — `server/app/repositories/{domain}/{domain}.repository.ts`
    - `constructor(protected readonly db: Pool, protected readonly logger: Logger)`
    - Bind all methods: `create{Domain} = create{Domain}Repository.bind(this);`

6. **Service methods** — `server/app/services/{domain}/create-{domain}.service.ts`, `find-{domain}s.service.ts`
    - Joi validation via `schema.validateAsync(params)` before calling repository

7. **Service class** — `server/app/services/{domain}/{domain}.service.ts`
    - `constructor(protected readonly db: PgInfrastructure, protected readonly {domain}Repository: {Domain}Repository, protected readonly logger: Logger)`
    - Bind all methods

8. **Controller methods** — `server/app/controllers/{domain}/post-{domain}.controller.ts`, `get-list-{domain}s.controller.ts`
    - `readBody(ev)` or `getQuery(ev)`, call service, `setResponseStatus`, try/catch + `standardErrorResponse`

9. **Controller class** — `server/app/controllers/{domain}/{domain}.controller.ts`
    - `constructor(protected readonly {domain}Service: {Domain}Service, protected readonly logger: Logger)`
    - Bind all methods

10. **Bootstrap** — update `server/app/bootstrap/bootstrap.ts`
    - Add: `const {domain}Repo = new {Domain}Repository(pg.pg, l.log);`
    - Add: `const {domain}Svc = new {Domain}Service(pg, {domain}Repo, l.log);`
    - Add: `container.register('{Domain}Controller', () => new {Domain}Controller({domain}Svc, l.log));`

11. **API routes** — `server/api/{domain}s/index.get.ts`, `index.post.ts`
    ```ts
    export default defineEventHandler(async (event) => {
      const controller: {Domain}Controller = container.resolve('{Domain}Controller');
      return controller.getList{Domain}s(event);
    });
    ```

12. **DB migration** — `npm run migrate:new` → fill SQL in `db/postgres/migration/` → `npm run migrate:up`

---

## 13. Step-by-Step: Adding a New Frontend Feature

1. **Atom** (if needed) — `app/components/atom/{Name}.vue`
    - Simple, reusable UI primitive; used as `<Atom{Name}>`

2. **Molecule** (if needed) — `app/components/molecule/{Name}.vue`
    - Composed of atoms + local logic; used as `<Molecule{Name}>`

3. **Pinia store** (if needed) — `app/stores/{name}.ts`
    - Use composition API (`defineStore("name", () => { ... })`), export as `use{Name}Store`

4. **Composable** (if needed) — `app/composables/use-{name}.ts`
    - Wraps store + error toasts; auto-imported by Nuxt

5. **Page** — `app/pages/dashboard/{feature}/index.vue`
   ```vue
   <script setup lang="ts">
     definePageMeta({ layout: "dashboard" });
   </script>
   ```

6. **Route constant** — add to `app/utils/route-name.ts`
   ```ts
   const routeName = { ..., FEATURE: "/dashboard/{feature}" };
   ```

7. **i18n keys** — add to `app/composables/i18n/en.json`, `fr.json`, and `id.json`

---

## 14. Key Rules Summary

| Rule | Detail |
|---|---|
| Validation location | Service layer only — use Joi `schema.validateAsync` |
| One repo per table/Redis key | `FarmerRepository` → `admin_users`; `AuthRepository` → Redis |
| All SQL in query file | Every SQL string lives in `*-query.repository.ts` |
| Transaction support | `getAsyncLocalStorage('pgTx') ?? this.db` in every repository method |
| ID generation | `uuid.v7()` for all entity IDs |
| Timestamps | `getAsyncLocalStorage('timeNow') ?? dayjs().startOf('second')` in repositories |
| Controller try/catch | Always use `standardErrorResponse(err as Error)` — never throw raw errors |
| Logger caller | Always pass `{ caller: functionName.name }` to `this.logger.error(...)` |
| DTO casing | `camelCase` — API in/out shapes |
| Entity casing | `snake_case` — matches DB column names |
| Container keys | PascalCase strings: `'FarmerController'`, `'AuthController'` |
| Auto-import prefixes | Atoms → `<Atom*>`; Molecules → `<Molecule*>` |
| i18n | Always add keys to all 3 locale files (`en`, `fr`, `id`) |
| Shared DTO path | Import via `#shared/dto/{domain}.dto` (alias configured in `nuxt.config.ts`) |

---

## 15. Git Workflow

- **Branch naming**: `feature/`, `bugfix/`, `chore/`, `hotfix/` prefix + kebab-case description
    - Examples: `feature/add-product-module`, `bugfix/fix-farmer-pagination`
- **Commits**: atomic — one logical change per commit
- **Never push directly to `main`/`master`** — always open a pull request

---

## 16. Commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start development server (http://localhost:3000) |
| `npm run build` | Production build (output in `.output/`) |
| `npm run migrate:new` | Create a new migration file in `db/postgres/migration/` |
| `npm run migrate:up` | Apply all pending migrations |
| `npm run migrate:down` | Roll back the last migration |

---

> For full code examples, deep-dive explanations, and step-by-step walkthroughs with complete file listings, see **DEVELOPER_GUIDE.md**.
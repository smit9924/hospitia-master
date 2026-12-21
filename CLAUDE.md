# Hospitia — Project Overview

Hospitia is a **Guest House Management System for NGOs**.

## Workspace

`hospitia-master` is an umbrella workspace containing two separate Git repositories:

```text
hospitia-master/
├── frontend/       # Angular frontend repository
├── backend/        # FastAPI backend repository
├── .devcontainer/  # Development environment configuration
├── jenkins/        # Top-level CI/CD configuration
├── server-setup/   # Server/deployment configuration
└── README.md

# Architectural Principles

- **Multi-repo**: `frontend/` and `backend/` are separate Git repositories under `hospitia-master`.
- **Multiple frontend apps**: New Angular applications belong under `frontend/clients/`.
- **Service-oriented backend**: Backend domains are separated into independent services.
- **Layered Auth API**: Follow `API → Services → Repositories → Database`; keep business and persistence logic out of route handlers.
- **Messaging abstraction**: Use the project's MQ abstraction; keep RabbitMQ-specific code inside its implementation layer.
- **Centralized exceptions**: Follow the existing service-level exception definition/handler/registration pattern.
- **Configuration separation**: Keep environment-specific configuration outside business logic; never hardcode secrets or environment-specific values.
- **Existing patterns first**: Before introducing a new pattern, inspect and follow the closest existing implementation.
- **Internal APIs**: Internal-only endpoints must validate the request source
  as a loopback address (`127.0.0.0/8` or `::1`) and must not require JWT or
  role validation. `UserType.INTERNALE` is reserved for internal
  service-account data and must not be included in public role lists or
  assigned through public signup/user-provisioning flows.

# Coding Standards

## Agent defaults

- Follow existing patterns in the file/service you touch; match naming, layout, and error style.
- Respect architectural layering (see architectural-principles and scoped backend/frontend rules).
- Do not commit secrets, `.env` values, credentials, or paste them into rules/docs.
- Prefer small, focused changes; avoid drive-by refactors unrelated to the request.
- When adding cross-cutting behavior (auth, messaging, errors), extend existing abstractions instead of inventing parallel ones.
- In Angular HTML templates, add concise review comments for identifiable UI elements and sections, following the existing convention (for example, `<!-- TEXT FIELD: Email -->`, `<!-- BUTTON: Login -->`, and `<!-- Form: Login -->`).
- Every SQLModel/SQLAlchemy `Relationship()` field must have an explicit scalar
  foreign-key column on the same model (for example, `organization_id:
  int = Field(foreign_key="organizations.id", ...)` alongside
  `organization: Organization = Relationship()`). Keep the scalar column
  available for direct filtering/navigation, configure its nullability and
  delete behavior to match the relationship, and include the constraint in the
  corresponding Alembic migration. Never rely on `Relationship()` alone to
  enforce referential integrity.

## Team conventions

<!-- Add project-specific naming, PR prefs, domain workflows, etc. below -->

# Backend — Auth Service

Applies to: `backend/services/auth/**/*`

FastAPI service at `backend/services/auth/`. App package: `auth/auth/`.

## Package map

```text
auth/
├── api/           # HTTP layer
│   ├── routes/    # Endpoints
│   ├── services/  # Business logic
│   ├── repositories/
│   └── datamodels/
├── core/          # Config, security, settings
├── database/      # Alembic + SQLAlchemy models
├── exceptions/    # definitions/, handlers/, registry
├── messaging/     # base abstraction + rabbitmq/
├── schemas/       # Pydantic request/response schemas
└── types/         # Shared types, enums, error codes
```

## Layering

```text
API routes → Services → Repositories → SQLAlchemy models → PostgreSQL
```

- Routes validate input, call services, return responses—no heavy business or DB logic in routes.
- Repositories own persistence; services own business rules.
- Schema changes go through **Alembic** under `database/`.

## Cross-cutting

- **Exceptions**: define in `exceptions/definitions/`, handle in `exceptions/handlers/`, register via registry at startup.
- **Messaging**: publish/consume through the MQ abstraction (`messaging/`), not RabbitMQ clients in business code.
- **Schemas/types**: Pydantic in `schemas/`; shared constants/enums in `types/`.

# Backend — Notification Service

Applies to: `backend/services/notification/**/*`

Service at `backend/services/notification/`. App package: `notification/notification/`.

**No direct HTTP API today.** Entry points are message handlers consuming RabbitMQ (via the messaging abstraction).

## Flow

```text
Auth/Other services → RabbitMQ → Handlers → Services → Jinja templates → Email/channel
```

## Package map

```text
notification/
├── core/          # Config / settings
├── handlers/      # Queue consumers / message entry points
├── services/      # Business helpers for notification processing
├── messaging/     # base abstraction + rabbitmq/
├── channels/      # Delivery channels (e.g. email)
├── exceptions/    # definitions (+ handlers as needed)
├── schemas/       # Message/payload schemas
├── templates/     # Jinja templates for notification content
└── types/         # Shared types / enums
```

## Conventions

- Add new message flows as handlers that delegate to `services/`; keep queue wiring out of business logic.
- Render content with Jinja under `templates/`; do not hardcode large email bodies in Python.
- Use the messaging abstraction—do not scatter RabbitMQ-specific calls in handlers/services.
- Keep exception definitions centralized under `exceptions/`.

# Frontend — Angular (`clients/main`)

Applies to: `frontend/**/*.{ts,html,scss}`

Primary app: `frontend/clients/main/`. Future apps also go under `frontend/clients/`.

## Source layout

```text
src/
├── app/           # Core application code
├── assets/        # fonts, icons, images, logos
├── environments/  # env-specific config (API URLs, etc.)
├── locale/        # i18n localization files
└── styles/        # global, utils, colors, Material overrides
```

## `src/app`

| Area | Role |
|------|------|
| `components/` | UI by feature (`auth`, `common`, dashboards, `errors`, landing, loaders, `profile`, `reset-password`, `settings`, `style-guide`, …) |
| `data/` | Centralized constants (API endpoints, routes, icons, localStorage keys) |
| `directives/` | Reusable DOM/UI behavior |
| `guards/` | Authn/authz and route access control |
| `services/` | Shared logic (auth, dialog, icon, layout, local storage, profile, snackbar, …) |
| `types/` | Interfaces, models, enums, shared TS definitions |

## App conventions

- Put reusable UI in `components/common/` or style-guide patterns; avoid duplicating Material wrappers—use existing services (e.g. dialog, snackbar, icon).
- Keep static definitions in `data/`; keep shared types in `types/`.
- Protect routes with guards; do not scatter ad-hoc auth checks in components when a guard fits.
- Use `environments/` for environment-dependent values; do not hardcode API bases in components.

---

# UI / HTML & SCSS

When writing HTML/SCSS, follow this order:

1. **Reuse first** — Check `src/styles/global.scss` and `src/styles/_utils.scss` for an existing generic/reusable class and use it.
2. **Promote if reusable** — If the styling should be generic and useful elsewhere, add a reusable class to the appropriate global/utils stylesheet and use that.
3. **Otherwise component-scoped** — Write styles in the component's own SCSS only when they are truly component-specific.
4. **Material overrides** — Global Material component styling goes in dedicated files under `src/styles/` (e.g. `_material-buttons-override.scss`, `_material-dialog-override.scss`, `_material-snackbar-override.scss`, `_material-toolbar-override.scss`, `_material-theme-config.scss`). Do not dump Material overrides into component SCSS or `global.scss`.
5. **No hardcoded colors** — Define colors in `src/styles/colors.scss`. Prefer **Angular Material color palette / theme tokens** over raw hex/rgb values.
6. **Themes** — The app supports **light and dark** themes; styles must work in both (use theme tokens / CSS variables, not light-only assumptions).
7. **Responsive** — Layouts and UI must work across viewports (mobile, tablet, desktop).
8. **Utility classes over repeated SCSS** — Do not repeat in component SCSS a declaration that a `_utils.scss` class already provides (e.g. `display: flex`, `flex-direction: column`, `align-items: center`, `gap: 16px`, `border-radius: 16px`, `width: 100%`, `margin: 0`, `position: relative`, `overflow: hidden`); add the class (`d-flex flex-column align-center gap-16 rounded-16 w-100 m-0 …`) to the element in the template instead. Styles for the component's own root element go in a `:host { … }` block in the component's SCSS file, not on the parent's `<app-foo>` tag. Keep a declaration in component SCSS only when it has no exact utility, sits in a media query or state (`:hover`, `:empty`, …), is overridden by one, or targets a pseudo-element.
9. **Only existing utility classes; spacing scale** — Use only classes defined in `src/styles/_utils.scss` (or other global stylesheets); never invent ones like `gap-12`. Gaps use multiples of 8 (`gap-8`, `gap-16`, `gap-24`, `gap-32`, `gap-40`, `gap-48`; `gap-4` only for tight icon/text pairs). Border radii use multiples of 4 (or 2), preferring the `rounded-*` classes (`rounded-4/8/12/16/24/full`).
10. **No styling in TypeScript** — Do not put styles or utility classes in a component's `.ts` (no `host: { class: … }` / `host: { style: … }`, no inline `styles`). Styles belong in the template (utility classes) or the component's SCSS file; `:host` styles are written in the SCSS file.
11. **Keep component SCSS files** — Never delete a component's `.scss` file or its `styleUrl`, even when all its styles move to utility classes; leave the file empty.
12. **Typography through classes, not raw font declarations** — Do not write `font-weight`, `font-size`, `font-family` or a `font: var(--mat-sys-…)` shorthand in component or global SCSS to style text. Use the typography system from `src/styles/_fonts.scss` (shown in the style guide at `components/style-guide/typography/`): a size class (`heading-ultra-large`, `heading-extra-large`, `heading-large`, `heading-medium`, `heading-small`, `heading-extra-small`, `heading-tiny`, `body-large`, `body-medium`, `body-small`) plus, when the weight differs from that class's default, a `font-weight-*` class (`font-weight-regular`, `-medium`, `-semi-bold`, `-bold`, `-extra-bold`, …), for example `class="heading-small font-weight-bold"`. Remove the `font` shorthand together with the weight, since the shorthand resets `font-weight`. Keep `line-height`, `letter-spacing`, `text-transform` and `font-variant-numeric` in SCSS when needed. A raw font declaration is allowed only where a class cannot apply it, such as inside a media query (e.g. a smaller title size on phones) or on a pseudo-element.

---

# Angular & TypeScript (LLM guide)

You are an expert in TypeScript, Angular, and scalable web application development. Write functional, maintainable, performant, and accessible code following Angular and TypeScript best practices.

## TypeScript Best Practices

- Use strict type checking
- Prefer type inference when the type is obvious
- Avoid the `any` type; use `unknown` when type is uncertain

## Angular Best Practices

- Always use standalone components over NgModules
- Create new components, services, guards, directives, pipes, interceptors etc. with the Angular CLI first (`npx ng generate <schematic> <path/name>`, run from `frontend/clients/main`), then edit the generated files. Do not hand-write the initial files.
- Must NOT set `standalone: true` inside Angular decorators. It's the default in Angular v20+.
- Do NOT set `changeDetection: ChangeDetectionStrategy.OnPush` explicitly. `OnPush` is the default in Angular v22+.
- Use signals for state management
- Implement lazy loading for feature routes
- Do NOT use the `@HostBinding` and `@HostListener` decorators. Put host bindings inside the `host` object of the `@Component` or `@Directive` decorator instead
- Use `NgOptimizedImage` for all static images.
  - `NgOptimizedImage` does not work for inline base64 images.

## Accessibility Requirements

- It MUST pass all AXE checks.
- It MUST follow all WCAG AA minimums, including focus management, color contrast, and ARIA attributes.

### Components

- Keep components small and focused on a single responsibility
- Use `input()` and `output()` functions instead of decorators
- Use `model()` for two-way bound properties with `[(prop)]` syntax instead of pairing `input()` with `output()`
- Use `computed()` for derived state
- Use `linkedSignal()` for state derived from multiple reactive sources that must stay synchronized
- Prefer inline templates for small components
- Prefer Signal Forms (`@angular/forms/signals`) for new forms. They are stable in Angular v22+ and provide signal-based state, type-safe field access, and schema-based validation
- When not using Signal Forms, prefer Reactive forms instead of Template-driven ones
- Do NOT use `ngClass`, use `class` bindings instead
- Do NOT use `ngStyle`, use `style` bindings instead
- When using external templates/styles, use paths relative to the component TS file.

## State Management

- Use signals for local component state
- Use `computed()` for derived state
- Keep state transformations pure and predictable
- Do NOT use `mutate` on signals, use `update` or `set` instead

## Templates

- Keep templates simple and avoid complex logic
- Use native control flow (`@if`, `@for`, `@switch`) instead of `*ngIf`, `*ngFor`, `*ngSwitch`
- Use the async pipe to handle observables
- Do not assume globals like (`new Date()`) are available.

## Services

- Design services around a single responsibility
- Use the `providedIn: 'root'` option for singleton services
- Prefer the `@Service` decorator over `@Injectable({providedIn: 'root'})` for new singleton services (Angular v22+)
- Use the `inject()` function instead of constructor injection

# Cloud sessions (claude.ai/code)

Applies when `CLAUDE_CODE_REMOTE=true`. Repos are cloned as siblings (`hospitia-master/`, `hospitia-frontend/`, `hospitia-backend/`); there is no devcontainer, and the VM itself is the workspace.

- **First, every session:** when `CLAUDE_CODE_REMOTE=true`, run `bash hospitia-master/scripts/cloud_bootstrap.sh` (from the parent folder) before any other work. Run it again after a session is reopened following expiry, since the fresh VM has no running dockerd or containers. It's safe to re-run. It symlinks `hospitia-master/frontend` and `hospitia-master/backend` to the sibling repos, creates missing `.env` files from `.sample.cloud-dev.env` (`.devcontainer` and each backend service), starts dockerd, runs postgres/pgadmin/rabbitmq/mailpit via `.devcontainer/docker-compose.yml` plus nginx and cloud-only settings from the `docker-compose.cloud.yml` override, waits until every service responds, runs `uv sync --locked` and the Alembic migrations (`upgrade head`) for every service that has `<svc>/database/alembic.ini` (auth, booking, dashboard, payment), and maps the `*.localhost` hostnames to `127.0.0.1` in `/etc/hosts`. It fails loudly (exit 1, with container logs) on a missing required command, a port held by another process, a service that crashes or doesn't respond, or a failed dependency install or migration. Treat any non-zero exit as a broken setup and report it; don't work around it. Hooks don't run in multi-repo sessions, so run it yourself.
- **Node:** the project uses Node 20, so run `export PATH=/opt/node20/bin:$PATH` before any `npm`/`ng` command.
- **Python:** 3.13 via uv (`uv sync`, `uv run …`).
- **Cloud env samples:** `.sample.env` is for local development only and is never changed for the cloud. Cloud differences live in `.sample.cloud-dev.env` next to it, which the bootstrap copies to `.env`, so the cloud environment needs no env vars:
  - backend services: Postgres/RabbitMQ/SMTP hosts are `localhost` instead of dev-net Docker hostnames;
  - `.devcontainer`: Mailpit's `MP_DATABASE`/`MP_LOG_FILE` are absolute `/data/...` paths.

  Keep each one in sync with its `.sample.env` when you add or change keys.

| Service | Endpoint | Credentials |
|---|---|---|
| Postgres | `localhost:5432` (DBs: `auth`, `booking`, `payment`, `dashboard`); use `docker exec webapp-postgres psql -U postgres …`, since the VM's `psql` 16 doesn't fully work with server 17 (e.g. `\l` fails) | `postgres` / `password` |
| RabbitMQ | `localhost:5672`, UI `http://localhost:15672` | `developer` / `password` |
| Mailpit | SMTP `localhost:1025`, UI `http://localhost:8025` | `developer` / `password` (UI and SMTP) |
| PgAdmin | `http://localhost:8080` | `developer@domain.com` / `password` |

**Backend** (per service under `backend/services/<svc>`; `<svc>` is `auth`, `booking`, `dashboard`, `payment` or `notification`):

```bash
uv sync
uv run alembic -c ./<svc>/database/alembic.ini upgrade head   # the bootstrap already did this; re-run after adding a migration (not for notification: no DB)
uv run uvicorn <svc>.main:app --reload --reload-dir <svc> --port <port>  # auth 8000, notification 8003, booking 8004, dashboard 8005, payment 8006
uv run pytest                                                 # tests use in-memory SQLite
```

**Frontend** (`frontend/clients/main`): `npm ci`, then `npm start` (ng serve on `0.0.0.0:8001`).

**Routing:** the nginx container (host network, same `.devcontainer/nginx/conf.d` as the devcontainer) routes these hostnames on port 80, as locally. Use them for browser and API testing, since `environment.ts` and CORS expect them. A route returns 502 until its dev server is running.

| URL | Target |
|---|---|
| `http://main-client.localhost` | frontend `:8001` |
| `http://auth.localhost` / `booking.localhost` / `dashboard.localhost` / `payment.localhost` | services `:8000` / `:8004` / `:8005` / `:8006` |
| `http://mailpit.localhost` | Mailpit UI `:8025` |
| `http://files.localhost` | local file storage folder `/srv/hospitia-files`, read-only (`FILE_STORAGE_TYPE=local`); created by the bootstrap |

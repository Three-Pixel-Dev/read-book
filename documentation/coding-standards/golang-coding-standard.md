# Go Coding Standard — Read-Book Backend

> The reference implementation is **CMM-backend** (`CMM-backend/app/*`). This document
> distills its conventions so every module in the Read-Book backend looks like it was
> written by the same hand. When in doubt, open a CMM service (e.g. `user-service`)
> and copy the shape.

**Stack:** Go 1.22 · Fiber v2 · GORM v2 + PostgreSQL · logrus · google/uuid ·
go-playground/validator · golang-jwt/v5 · go-redis · godotenv.

---

## 1. Project layout

The backend is a **modular monolith**. Each feature module lives under `app/<module>/`
with an identical internal layout:

```
app/<module>/
├─ cmd/
│  └─ main.go                 # composition root: wire config→db→repo→service→handler→routes
├─ internal/
│  ├─ config/                 # env loading into a typed Config struct
│  ├─ database/               # gorm connection, migrations, seed
│  ├─ models/                 # GORM entities (embed models.Base)
│  ├─ repository/             # data access; one interface + impl per aggregate
│  ├─ request/                # inbound DTOs + validate tags
│  ├─ response/               # outbound DTOs + the APIResponse envelope
│  ├─ mapper/                 # model → response DTO conversion (pure functions)
│  ├─ service/                # business logic; one interface + impl per aggregate
│  ├─ handler/                # Fiber handlers: parse → validate → call service → respond
│  ├─ middleware/             # auth/RBAC/gateway guards
│  └─ routes/                 # route registration
└─ pkg/                       # reusable, module-agnostic helpers (utils, sso, email, redis…)
```

**Rule:** dependencies point **inward and downward** only:
`handler → service → repository → models`. `mapper`, `request`, `response`, `config` are
leaf packages. A `repository` never imports a `service`; a `model` imports nothing from
the module.

### Module path

The module is rooted at `backend/go.mod`:

```
module github.com/laconic-smart-solution/read_book/backend
```

Imports are absolute from that root, e.g.
`github.com/laconic-smart-solution/read_book/backend/app/identity-service/internal/service`.

---

## 2. Import grouping

Exactly three groups, separated by a blank line, in this order:

```go
import (
	"context"
	"errors"

	"github.com/gofiber/fiber/v2"
	"github.com/google/uuid"
	"github.com/sirupsen/logrus"
	"gorm.io/gorm"

	"github.com/laconic-smart-solution/read_book/backend/app/identity-service/internal/models"
	"github.com/laconic-smart-solution/read_book/backend/app/identity-service/internal/repository"
)
```

1. Standard library. 2. Third-party. 3. This repository. `gofmt`/`goimports` enforces it.

---

## 3. The interface + impl + constructor pattern

Every service and repository is an **exported interface** with an **unexported struct
implementation** and a `New…` constructor that returns the **interface**. Dependencies
are injected through the constructor — never package-level globals, never created inside.

```go
type UserService interface {
	Create(ctx context.Context, req request.CreateUserRequest, actor *uuid.UUID) (*response.UserResponse, error)
	GetByAuthServerID(ctx context.Context, authServerUserID string) (*response.UserResponse, error)
}

type userServiceImpl struct {
	logger *logrus.Logger
	cfg    *config.Config
	repo   repository.UserRepository
	sso    *sso.Client
}

// Compile-time assurance the impl satisfies the interface.
var _ UserService = (*userServiceImpl)(nil)

func NewUserService(logger *logrus.Logger, cfg *config.Config, repo repository.UserRepository, sso *sso.Client) UserService {
	return &userServiceImpl{logger: logger, cfg: cfg, repo: repo, sso: sso}
}
```

- Impl struct named `<thing>Impl` (e.g. `userServiceImpl`, `userRepository`).
- Constructor field order matches struct field order.
- Add `var _ Iface = (*impl)(nil)` for every service (cheap, catches drift).
- The receiver is a short letter: `s` for service, `r` for repository, `h` for handler.

---

## 4. Models

- Embed `models.Base` (the seven audit columns) in **every** table. Never redefine
  `ID/CreatedAt/CreatedBy/UpdatedAt/UpdatedBy/IsEnable/DeletedAt/DeletedBy`.
- UUID primary keys, `default:gen_random_uuid()`. IDs are `uuid.UUID`; nullable owner
  references are `*uuid.UUID`.
- Declare an explicit `func (T) TableName() string`.
- Column tags carry type + constraints; sensitive fields are hidden from JSON with `json:"-"`.
- Relations use GORM `foreignKey`/`references`; join tables that carry their own audit
  columns are marked `gorm:"-"` and resolved manually in the repository.

```go
type User struct {
	Base
	RoleID           uuid.UUID `gorm:"type:uuid;not null;index" json:"role_id"`
	Email            string    `gorm:"type:varchar(255);uniqueIndex:users_email_key;not null" json:"email"`
	AuthServerUserID string    `gorm:"type:varchar(128);uniqueIndex;not null" json:"auth_server_user_id"`

	Role *Role `gorm:"foreignKey:RoleID;references:ID" json:"role,omitempty"`
}

func (User) TableName() string { return "users" }
```

---

## 5. Repository

- One interface + impl per aggregate; holds only `db *gorm.DB`.
- Methods take/return models and primitives — **no Fiber, no DTOs, no HTTP**.
- Return raw GORM errors (incl. `gorm.ErrRecordNotFound`); the **service** translates them.
- `Preload` relations the caller needs. Paginated `List` returns `([]T, total int64, error)`
  and clamps `page`/`limit` defensively.

```go
func (r *userRepository) GetByAuthServerUserID(authServerUserID string) (*models.User, error) {
	var u models.User
	if err := r.db.Preload("Role").First(&u, "auth_server_user_id = ?", authServerUserID).Error; err != nil {
		return nil, err
	}
	return &u, nil
}
```

Soft delete: write `deleted_by` then `db.Delete(...)`; treat `RowsAffected == 0` as not-found.

---

## 6. Service (business logic)

- The only layer with business rules. Receives `request.*` DTOs and an `actor *uuid.UUID`,
  returns `response.*` DTOs.
- Translate persistence errors into **user-safe** errors here:

```go
u, err := s.repo.GetByAuthServerUserID(id)
if err != nil {
	if errors.Is(err, gorm.ErrRecordNotFound) {
		return nil, errors.New("user not found")
	}
	return nil, err
}
```

- **Error style:**
  - User-facing / expected → `errors.New("email already exists")` (lowercase, no punctuation).
  - Internal failure → log with context, return a generic message:
    `s.logger.WithError(err).Error("create user")` then `return nil, errors.New("failed to create user")`.
  - Wrapping for internal propagation → `fmt.Errorf("open db: %w", err)`.
  - Sentinel errors for branchable conditions → `var ErrInvalidCurrentPassword = errors.New(...)`,
    compared upstream with `errors.Is`.
- Never leak raw DB/driver errors or `err.Error()` of an internal failure to the client.
- Multi-step writes that span an external call use a **compensating rollback** (e.g.
  delete the just-created SSO user if the local save fails) — see identity-service.
- Convert to DTOs via the `mapper` package, never hand-build response structs in the service.

---

## 7. Handler (HTTP boundary)

Thin and uniform. The body of almost every handler is: **parse → validate → call service
→ map error to status → respond**. No business logic, no DB.

```go
func (h *UserHandler) Create(c *fiber.Ctx) error {
	var req request.CreateUserRequest
	if err := c.BodyParser(&req); err != nil {
		return utils.BadRequest(c, err)
	}
	if err := utils.ValidateStruct(req); err != nil {
		return utils.BadRequest(c, err)
	}

	res, err := h.svc.Create(c.Context(), req, utils.ActorID(c))
	if err != nil {
		return utils.BadRequest(c, err)
	}
	return utils.Created(c, res)
}
```

- Path params parsed with `uuid.Parse(c.Params("id"))`; failure → `utils.BadRequest`.
- Map errors to the right helper: validation/conflict → `BadRequest`, missing → `NotFound`,
  auth → `Unauthorized`, unexpected → `Internal`. Branch on sentinels with `errors.Is`.
- Handler struct holds only its service(s); `New…Handler` returns the **concrete pointer**
  (`*UserHandler`), unlike services/repos which return interfaces.

---

## 8. Response envelope & helpers

Every response is the single `response.APIResponse` envelope, produced via `pkg/utils`
helpers — handlers never call `c.JSON` directly for domain responses.

```go
// response/common.go
type APIResponse struct {
	Success bool        `json:"success"`
	Message string      `json:"message,omitempty"`
	Data    interface{} `json:"data,omitempty"`
	Error   string      `json:"error,omitempty"`
}
```

Helpers: `utils.OK(c, data, msg…)`, `utils.Created(c, data)`, `utils.BadRequest`,
`utils.NotFound`, `utils.Unauthorized`, `utils.Internal`, `utils.TooManyRequests`.

Pagination uses the generic `response.PagedResponse[T]` + `response.PageMeta`.

---

## 9. Request DTOs & validation

- Inbound payloads are dedicated `request.*` structs with `json` + `validate` tags.
- Create requests use value fields with `required`; update/"me" requests use **pointers**
  (`*string`) so "absent" is distinguishable from "set to empty", and deliberately **omit
  privilege fields** (no `role_id`/`is_enable` on self-service edits).
- Query params bind with `query:"…"` tags and are validated the same way.
- Validate in the handler with `utils.ValidateStruct`, which returns a human-readable message.

---

## 10. Mapper

Pure, dependency-free functions converting models → response DTOs. Provide a single and a
slice form; guard nil relations.

```go
func ToUserResponse(u models.User) response.UserResponse { /* … */ }
func ToUserResponses(us []models.User) []response.UserResponse {
	out := make([]response.UserResponse, 0, len(us))
	for _, u := range us {
		out = append(out, ToUserResponse(u))
	}
	return out
}
```

---

## 11. Routes

A `routes.Handlers` struct aggregates handler pointers; `routes.Register(app, h)` wires
groups under `/api/v1`. Conventions:

- Always expose `GET /healthz` (unguarded).
- Register **literal** self-service routes (`/me`, `/me/...`) **before** `/:id` so `me` is
  never parsed as an id.
- Attach per-route guards inline: `group.Post("/x", middleware.RequireModule("p2p"), h.X)`.

---

## 12. Config

- A typed `config.Config` struct populated by `config.Load()` which calls `godotenv.Load()`
  then reads env with `getEnv/getEnvInt/getEnvBool` helpers (each with a fallback).
- No `os.Getenv` scattered through the code — everything funnels through `Config`.
- Secrets default to empty and are asserted at startup (fail fast in `main`).

---

## 13. Database

- `database.Connect(cfg, log)` opens GORM with the Postgres driver, sets pool limits
  (`SetMaxOpenConns/SetMaxIdleConns/SetConnMaxLifetime`), and pings.
- `autoMigrate(db)` lists every model explicitly; gate it behind `cfg.DBAutoMigrate`.
- Optional `seed.go` for default rows (e.g. roles, admin), invoked from `main` and
  tolerant of "already exists".

---

## 14. main.go (composition root)

Fixed sequence:

1. `cfg := config.Load()` → `log := newLogger(cfg.LogLevel)` (logrus JSON, RFC3339).
2. Assert required secrets (`log.Fatal` if missing).
3. `database.Connect` → optional seed → optional external clients (redis, sso, mailer).
4. Construct **repositories → services → handlers** (in that order).
5. `fiber.New` with timeouts + `AppName`; `Use(recover, logger, cors)`; then auth/gateway
   middleware; then `routes.Register`.
6. `app.Listen` in a goroutine; block on `SIGINT/SIGTERM`; `app.ShutdownWithContext` with a
   10s timeout (graceful shutdown).

---

## 15. Logging

- One `*logrus.Logger`, JSON formatter, injected into services.
- Internal errors: `s.logger.WithError(err).Error("short lowercase action")` — the message
  is the *operation* ("create user", "sign supabase url"), not a sentence.
- Don't log expected/user errors (e.g. "email already exists"); just return them.
- Never log secrets, passwords, tokens, or full PII.

---

## 16. Context

- Service methods that perform I/O take `ctx context.Context` as the **first** parameter.
- Handlers pass `c.Context()`. Propagate `ctx` to outbound HTTP (SSO) and storage calls.

---

## 17. Naming & style

| Thing | Convention | Example |
|-------|-----------|---------|
| Files | `snake_case.go`, named after the aggregate | `user_repository.go` |
| Packages | short, lowercase, no underscores | `repository`, `mapper` |
| Interfaces | noun, exported | `UserService` |
| Impl structs | `<iface>Impl` or domain noun, unexported | `userServiceImpl`, `userRepository` |
| Constructors | `New<Thing>` | `NewUserService` |
| Receivers | 1 letter by layer | `s`, `r`, `h` |
| Errors | lowercase, no trailing punctuation | `errors.New("user not found")` |
| Sentinels | `Err…`, package-level `var` | `ErrInvalidCurrentPassword` |

- Run `gofmt`/`goimports`; tabs for indentation (Go default).
- Exported identifiers get a doc comment starting with the identifier name.
- Keep handlers/services small; extract unexported helpers (e.g. `buildObjectPath`) for
  reusable bits, documented with a one-line comment on *why*.

---

## 18. Security defaults (carried from CMM)

- Guard the app with auth/gateway middleware before `routes.Register`; leave only `/healthz`
  open. Use `crypto/subtle.ConstantTimeCompare` for secret comparison.
- Hidden columns (`Password`, tokens) use `json:"-"`; never return them in a DTO.
- Validate every inbound payload; clamp pagination; whitelist CORS via config.
- Resolve the actor from a trusted source (gateway header / verified token) via
  `utils.ActorID(c)`; stamp `CreatedBy/UpdatedBy/DeletedBy` from it.

---

## 19. Checklist before opening a PR

- [ ] Package placement respects the inward/downward dependency rule.
- [ ] Service/repo expose an interface + `New…`; `var _ Iface = (*impl)(nil)` present.
- [ ] Errors: user-safe messages out, internal errors logged + wrapped, sentinels where branched.
- [ ] Handler only parses/validates/maps; no business logic.
- [ ] All responses go through `utils.*` helpers (envelope).
- [ ] Inbound DTOs validated; update DTOs use pointers and omit privilege fields.
- [ ] New models embed `Base`, declare `TableName`, hide secrets, listed in `autoMigrate`.
- [ ] `gofmt`/`goimports` clean; imports in the three-group order.

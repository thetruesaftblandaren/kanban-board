![CI](https://github.com/thetruesaftblandaren/kanban-board/actions/workflows/ci.yml/badge.svg)

# Realtime Kanban Board

A Kanban board with real-time collaboration. When a user moves, creates, or edits a card, every other user viewing the same board will see the update instantly via SignalR, with no page refresh required.

![Two browser windows showing a card created, moved and assigned in one window appearing live in the other](docs/demo.gif)

> **Project status: feature-complete MVP.** Boards, columns and cards with categories and assignees, board members with roles, and live collaboration over SignalR all work end to end. The domain logic has unit tests and CI runs on every push. See [Known limitations](#known-limitations) and the [Roadmap](#roadmap) for what is missing.

## Why this project

Built as a portfolio project to demonstrate fullstack development skills as a junior developer, with a deliberate focus on real-time communication (SignalR), clean architecture, and a technology stack broader than what I've used professionally so far.

## Tech Stack

**Backend:** C# / ASP.NET Core Web API, Entity Framework Core, SignalR  
**Frontend:** React, TypeScript, dnd-kit  
**Database:** PostgreSQL  
**Auth:** JWT-based authentication (ASP.NET Core Identity)  
**Infrastructure:** Docker Compose

## Features

**Implemented:**
- User registration and login (JWT-based, via ASP.NET Core Identity)
- Data model and PostgreSQL database with migrations (Board, Column, Card, User, BoardMember)
- `Board` modeled as an Aggregate Root: Column/Card are only ever created or mutated through Board
- Full Board/Column/Card create, read, update, and delete, scoped to the authenticated user (`BoardMember` membership required)
- Move a card between columns (or reorder within a column), with consistent ordering enforced by the `Board` aggregate
- Drag and drop a column to change order
- React frontend: login, register, logout, board list, board detail view, and create/edit/delete forms for boards, columns, and cards
- Drag-and-drop for cards and columns (dnd-kit). The UI updates when the server's SignalR broadcast arrives, so every client, including the one dragging, goes through the same path
- Card categories (Task, Bug, Feature), selectable when creating or editing a card and shown as a badge on the card, synced live via SignalR
- Board members with roles: the owner can invite registered users by email as Editor or Viewer, change their role and remove them. Roles are enforced on the server, and the UI hides editing controls from viewers
- Assign a card to a board member, shown as an avatar on the card
- Real-time updates via SignalR: card and column changes (create, update, delete, move) and board rename/delete are broadcast live to everyone viewing the same board. On the board page, SignalR is the single source of truth for UI state: components only call the REST API and never update state themselves, which avoids duplicate-update bugs.
- Sessions stay alive while the user is active: short-lived access tokens (15 min) are renewed automatically using rotating refresh tokens stored server-side as hashes. Logout revokes the refresh token.
- Error handling: Validation in the domain layer, surfaced as error messages in the UI
- Unit tests (xUnit) for domain logic
- CI pipeline via GitHub Actions (build + test on push)
- Local development scripts: `setup.sh` (first-time setup) and `dev.sh` (starts everything)

### Stretch goals

- Comments on cards
- Basic notifications (e.g. "X moved card Y")

## Architecture

**Planned end state:**
```
React (TypeScript) ──HTTP──▶ ASP.NET Core Web API ──▶ PostgreSQL
        │                          (EF Core)
        │
        └──WebSocket──▶ SignalR Hub ──▶ broadcasts updates
                          to all clients in the same board group
```

Board mutations (create/move/edit) go through the REST API, persist to PostgreSQL via EF Core, and then broadcast to all clients connected to that board's SignalR group. SignalR was chosen over polling to avoid unnecessary request overhead and to get genuinely instant updates across clients.

**Currently implemented:** REST API with EF Core + PostgreSQL, JWT authentication via ASP.NET Core Identity, and Board/Column endpoints. `Board` is modeled as an **Aggregate Root**: `Column` and `Card` are only ever created or modified through `Board` (e.g. `board.AddColumn(...)`), never directly via their own repositories. This keeps invariants, such as every board having exactly one owner, or card ordering staying consistent, enforced in one place rather than scattered across services.

Backend solution structure:
```
backend/
├── src/
│   ├── Kanban.Api/            → Controllers, Program.cs
│   ├── Kanban.Application/    → Use cases, service interfaces, DTOs — depends only on Domain
│   ├── Kanban.Domain/         → Entities (Board, Column, Card, User, BoardMember), no external dependencies
│   └── Kanban.Infrastructure/ → EF Core DbContext, Identity, implementations of Application interfaces, SignalR hub and notification service
└── tests/
    └── Kanban.Domain.Tests/   → xUnit tests for the `Board` aggregate
```

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/)
- [Node.js](https://nodejs.org/) (LTS)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Bash for the scripts (on Windows, use Git Bash). Without Bash, follow the manual setup below.

Clone the repository:

```bash
git clone https://github.com/thetruesaftblandaren/kanban-board.git
cd kanban-board
```

### Quick start

```bash
./scripts/setup.sh   # first time only
./scripts/dev.sh
```

`setup.sh` creates `.env` with a generated password, configures the backend secrets, installs frontend dependencies, starts the database and applies migrations. `dev.sh` starts the database, backend and frontend. Ctrl+C stops all three; the database content is kept in a Docker volume.

The database password is set when the Docker volume is first created. If `.env` is later deleted or changed, the database keeps the old password and the backend fails to connect until the volume is recreated with `docker compose down -v` (this deletes the data).

The app runs at `http://localhost:5173` and the API at `http://localhost:5093`.

### Manual setup

#### 1. Database

```bash
cp .env.example .env    # then set POSTGRES_PASSWORD in .env
docker compose up -d
```

#### 2. Backend secrets

The project uses .NET user-secrets for local development, so no password or JWT key is stored in the repo. Use the same password as in `.env`:

```bash
cd backend/src/Kanban.Api
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=kanban;Username=kanban;Password=<same password as in .env>"
dotnet user-secrets set "Jwt:Key" "<at least 32 random characters>"
```

#### 3. Backend

```bash
dotnet tool install --global dotnet-ef    # once
cd backend/src/Kanban.Api
dotnet ef database update
dotnet run
```

#### 4. Frontend

In a second terminal, with the backend running:

```bash
cd frontend
npm ci
npm run dev
```

### Run the tests

```bash
dotnet test backend
```

## Technical Decisions

- **PostgreSQL over SQL Server**: chosen to demonstrate stack flexibility beyond my prior SQL Server experience, and because it's easier to host for free when deploying a portfolio project.
- **Guid primary keys**: used across all entities for consistency and to avoid coupling to any single database's auto-increment mechanics.
- **`ApplicationUser` (Infrastructure) kept separate from the domain `User` entity**: a deliberate departure from letting ASP.NET Core Identity's `IdentityUser` be the domain entity directly. This keeps `Kanban.Domain` free of framework dependencies and testable in isolation, at the cost of some mapping code (e.g. registration creates both an `ApplicationUser` and a domain `User` with the same Id) and losing automatic EF Core navigation between them.
- **Dedicated `Kanban.Application` layer**: application logic (e.g. `AuthService`) lives here as interfaces + implementations, depending only on `Domain`. `Infrastructure` implements those interfaces (`IIdentityService`, `IUserRepository`), keeping the dependency direction pointing inward: `Api → Application → Domain`, with `Infrastructure` also depending on `Application` rather than the other way around. This makes application logic testable without a database or ASP.NET Identity.
- **Composite-key-eligible `BoardMember` given its own `Id` instead**: `(UserId, BoardId)` is already a natural unique key, but a surrogate `Id` was chosen for simplicity and consistency with the rest of the model, backed by a unique index on `(UserId, BoardId)` to preserve the actual constraint.
- **`Board` as an Aggregate Root**: `Column` and `Card` have no public setters and no standalone repositories; all mutation happens through `Board` (`AddColumn`, `AddCard`, `MoveCard`), using `internal` methods on the child entities so only `Kanban.Domain` code can bypass the root. This was introduced specifically because card-move operations need to keep `Order` consistent within a column, which is easier to guarantee in one place than to re-validate in every service that touches cards.
- **dnd-kit over react-beautiful-dnd**: actively maintained and has better TypeScript support. Cards and columns use `useSortable`, with a vertical `SortableContext` per column and a horizontal one around the columns.
- **SignalR groups per board**: each board has its own group `(board-{id})`. BoardHub validates board membership when clients call JoinBoard, ensuring that only authorized users can join. After reconnecting, clients rejoin the relevant groups and refetch the board to ensure their state is up to date.
- **SignalR connection tracking and board list notifications**: `ConnectionTracker` tracks connections and handles group cleanup when a user's board membership is revoked. Each user also has a dedicated group for board-list change notifications, allowing updates to be targeted independently of board-specific groups.
- **SignalR connection tracking**: `ConnectionTracker` maintains a thread-safe mapping between SignalR connection IDs and user IDs. This allows the application to find all active connections belonging to a specific user, for example when sending notifications or managing group membership. Connections are added when registered and removed when disconnected.
- **User-specific board list notifications**: each user has a dedicated SignalR group for board-list change notifications, allowing updates to be sent to that user's active connections independently of board-specific groups.
- **Access and refresh tokens**: the access token is a JWT that lives for 15 minutes, and an axios interceptor renews it automatically. Refresh tokens are random strings stored only as SHA-256 hashes, valid for 7 days, single-use (rotated on every renewal), and revoked on logout. Because each renewal extends the session, an active user is never logged out. They are kept in `localStorage` for simplicity; `httpOnly` cookies would protect better against XSS but add CORS complexity and constrain hosting.
- **`INotificationService` abstraction**: the interface lives in `Kanban.Application` and the SignalR implementation (`SignalRNotificationService`, `BoardHub`) in `Kanban.Infrastructure`, so the application layer has no dependency on SignalR.
- **`Column` sorts its cards by `Order` before mutating them**: EF Core returns child collections in no guaranteed order, so removing and inserting by index put cards in the wrong place until the list was sorted by `Order` first. `Board` uses the same approach for columns.
- **Local development setup and secrets**: setup.sh is designed to be idempotent, preserving existing configuration and secrets across repeated runs. Secrets are generated locally and never committed to version control. dev.sh manages the development processes and cleans them up when stopped with Ctrl+C.
- **Fixed CardCategory enum**: categories are defined as a fixed enum, stored as text in the database, and serialized as strings over REST and SignalR. Validation happens in the domain using Enum.IsDefined. The default (Task) is applied only in CreateCardRequest; updates require the category to be specified explicitly, preventing a missing field from silently resetting it.
- **Roles enforced in the aggregate**: `Board.CanEdit` and `Board.GetRole` are used by every mutating service method, so permissions cannot be bypassed from a controller. The domain also guards invariants such as "exactly one owner" and "only members can be assigned to cards".

## What I Learned

This was my first project with SignalR and one of the most extensive I've done with TypeScript. The problems that taught me the most are below.

**Aggregates need a reason, and the reason came from a bug.** I first modelled `Column` and `Card` as independent entities with their own repositories. When I added drag-and-drop, keeping `Order` consistent turned out to be the real problem, because every service that touched cards had to remember the rules. Making `Board` an aggregate root, with `internal` methods on the children, put those rules in one place and made them unit-testable without a database.

**EF Core gives no guarantee about the order of loaded children.** Cards sometimes landed in the wrong position after a move, but only sometimes. The domain code removed and inserted by index in a list that EF Core had filled in no guaranteed order. I found it by comparing the database rows with what the screen showed, and fixed it by sorting by `Order` before every mutation. The unit tests cannot catch this class of bug, since an in-memory list is always in insertion order, so it is listed under Known limitations.

**Two update paths produce visual duplicates.** A newly created card showed up twice, and a reorder looked random. The UI updated state itself *and* handled the SignalR broadcast, which the sender also receives. I made the broadcast the only way state changes: components call the API and nothing else. The cost is a small delay before the screen updates, which I accepted for consistency.

**Real-time is more than `SendAsync`.** I had to learn the connection lifecycle: React StrictMode starts effects twice, a reconnected connection has lost its group memberships, and a removed member stays in the group (and keeps receiving updates) unless the server removes their connections. I also found that anyone could join any board's group, because `JoinBoard` did not check membership, and that browsers send the JWT in the query string for WebSockets.

**Short-lived tokens need a refresh flow.** Users were logged out after an hour of use, so I added 15-minute access tokens and rotating refresh tokens stored only as hashes. Concurrent requests that all fail with 401 must share one refresh call, because a refresh token works once. The tradeoff, `localStorage` instead of `httpOnly` cookies, is documented above.

**Model and schema drift.** I made `Card.Description` nullable in C# but never added a migration, so the column stayed `NOT NULL` and saving a card without a description returned a 500. Changing a property does not change the database. A migration does, so I now run `dotnet ef migrations add` after every entity change and read what EF wants to do.

**Check the thing you are actually running.** Several of my "bugs" were a stale backend build or a payload that did not contain what I assumed. Logging the real payload before guessing saved a lot of time.

### What I would do differently

- Decide on roles and permissions before building the mutations, instead of retrofitting `CanEdit` afterwards.
- Add an integration test project early, since the worst bugs lived between the domain and the database.
- Put API addresses and the CORS origin in configuration from the start.

## Roadmap / Not Yet Implemented

- [x] Data model + PostgreSQL database + migrations
- [x] User registration and login (JWT)
- [x] Board refactored into an Aggregate Root (Column/Card only mutable via Board)
- [x] Board create, read, update, and delete, scoped to authenticated user
- [x] Column create, read, update, and delete
- [x] Card create, read, update, and delete
- [x] Move a card between columns (or reorder within a column)
- [x] Change column order by dragging and dropping
- [x] React frontend: login, board/column/card creation and editing, board detail view with drag-and-drop
- [x] SignalR real-time updates for all card operations (create, update, delete, move), single source of truth for card state
- [x] Error handling
- [x] Register new user
- [x] Logout
- [x] Session renewal with refresh tokens
- [x] Unit tests (implemented functionality only)
- [x] CI pipeline
- [x] Styling
- [x] Card categories (bug / feature / task)
- [x] Board member add, remove, and change role
- [x] Role based permissions
- [x] Assign cards to board members (requires invitations)
- [ ] Filter by assignee or category
- [ ] Application-layer tests

This section is kept up to date as the project progresses, rather than implying the project is further along than it is.

## Known Limitations

- Expired and revoked refresh tokens are not cleaned out of the database.
- The unit tests cover domain logic only. They cannot catch bugs that depend on the order EF Core loads data in, which would need an integration test against a real database.
- The API address (`localhost:5093`) and the allowed CORS origin (`localhost:5173`) are hardcoded for local development and need to become configuration before deploying.
- Card categories are predefined and cannot be configured for each `Board`.
- `ConnectionTracker` stores connection information in memory, so it only works reliably with a single server instance. A multi-instance deployment would require shared connection tracking or a distributed approach.
- Automatic reconnection gives up after approximately 40 seconds, so clients may need to reconnect manually if the connection cannot be restored within that period.
- Unauthorized access to boards returns `404 Not Found` rather than `403 Forbidden`, intentionally avoiding disclosure of whether the resource exist or is accessible.
- The invitation flow reveals whether an email address is registered, which could allow someone to discover registered accounts.
- Members cannot leave a board themselves, and ownership cannot be transferred.
- A card has at most one assignee, and there is no way to filter by assignee or category.
- Tokens are kept in `localStorage`; `httpOnly` cookies would be safer against XSS.
- The database password is set when the Docker volume is first created; if `.env` changes afterwards, recreate the volume with `docker compose down -v` (this deletes the data).

## License

MIT

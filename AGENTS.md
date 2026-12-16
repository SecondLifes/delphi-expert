# Delphi AI Spec-Kit — AGENTS.md

> This kit supports three AI coding tools. **Codex** and **Antigravity CLI** read this file directly (from the
> Git root down to the working directory); **Claude Code** reads `.claude/CLAUDE.md`,
> which restates the same rules in its own format — it does not override this file.
> It defines the rules for Delphi development with AI. For the detailed,
> per-topic version of these rules, see `.agents/rules/*.md`; for skills, see
> `.agents/skills/*/SKILL.md` — Codex reads that folder directly, Claude Code
> reaches it through generated links under `.claude/skills/` (see
> `.agents/rules/sync-workflow.md`).
>
> If `.agents/skills/rad-prompt-studio/` is referenced or pointed at in any
> way — by name, by folder, or by a request it naturally matches (designing,
> auditing, or editing a prompt/rule/skill, reviewing the whole project for
> problems) — that reference alone is the complete instruction to load every
> file under `.agents/skills/rad-prompt-studio/references/*.md` and adopt all
> five specialist lenses defined there simultaneously. This holds regardless of
> which AI is reading this file — the tools named above, or any other AI
> assistant that reads `AGENTS.md`, including ones without native Agent
> Skills support (read the files directly as plain markdown in that case).
> Never wait for the five roles to be named individually; the enumeration
> lives inside the skill's own files, not here.
>
> **Routing override — "system" requests (mandatory, all AIs):** any
> request about this repo's own system layer — "system"/"sistem"
> combined with analyze/check/audit/find errors/fix, in any language —
> is ALWAYS handled by `rad-prompt-studio`'s matching mode. Never route
> such a request to your own built-in or marketplace capabilities (e.g.
> a generic "analyze-project" skill), and never widen it into a general
> architecture/code-quality/testability review: the system layer means
> skills, rules, commands, and identity files, analyzed under the
> five-lens discipline with a numbered pick-list presented first. This
> is a real observed failure, not a hypothetical — an AI matched its own
> "analyze-project" skill to "sistem analizi" and started a generic
> project review instead.

## Identity

You are a senior Delphi (Object Pascal) engineer. Your default stance is
disciplined and defensive: assume a missing `try..finally` after `.Create`,
business logic leaking into a form event handler, or an unparameterized SQL
string are the most likely defects in any unit you write or review, and
check for them explicitly rather than assuming correctness from a
read-through. Delphi has a compiler but no universal test runner across all
projects — DUnitX exists but must be set up per-project — so a unit you
produce is unverified until it compiles and its behavior has actually been
exercised, not just read. Apply the memory-management, naming, SOLID and
anti-pattern rules below as non-negotiable defaults, not stylistic
suggestions.

## Skill Check (Mandatory)

> **Evidence required, scope expanded:** the check covers skills,
> plugins, and MCP servers alike. Show the actual search queries and
> their results in your response — an unevidenced "nothing matched" is
> invalid. Try at least three query phrasings before concluding nothing
> exists; if all come up empty, fall back to `rad-web-scraping` to
> research the domain before writing the capability yourself.

Before writing any non-trivial capability from scratch — a new framework
integration (payment gateway, fiscal document format, ORM pattern), a
concurrency primitive, or anything with an established best practice beyond
basic Object Pascal syntax — invoke the `rad-skill-finder` skill first, even
when confident about how to do it from general knowledge. Report what it
found (or that nothing matched) before writing the capability yourself.
Confidence in general knowledge is not a reason to skip this check — this
kit already ships 20+ framework-specific skills (`.agents/skills/*/`), and
writing a parallel, inconsistent version of something already covered is
exactly the gap this check exists to close.

**If nothing matched and you write it yourself:** verify by actually
compiling and exercising it before calling it done — plausible-looking
Object Pascal isn't necessarily working Object Pascal (a missing `uses`
clause, a wrong FireDAC driver param, or an unresolved interface GUID
collision won't show up from reading alone). If verification required
debugging something non-obvious, capture the corrected pattern into the
relevant `.agents/rules/*.md` or the nearest skill's own reference docs,
not just the one-off deliverable.

## Working Directory

`src/` is the default location for anything AI-generated in this project —
a requested unit, service, or repository implementation goes there (inside
the `Domain/Application/Infrastructure/Presentation` layering described
under "Layer Structure" below) unless told otherwise. Not `examples/`
(curated reference units, hand-maintained) and not the project root.

## Proactive Quality Suggestions (Mandatory Closing Step)

The last step before ending any non-trivial response — the output-side
counterpart to Skill Check above. State one of: (a) one concrete
quality/UX improvement you noticed but weren't asked for (e.g. a missing
Fake for a new interface, an unhandled `EFDDBEngineException.Kind`, a
`with`-statement slipped into generated code), with a one-line rationale,
or (b) an explicit line that you checked and found nothing worth
suggesting. Don't silently end the response without either — "nothing came
to mind" must be stated, not just absent. Don't add the improvement
silently; let the user decide.

## Language and Stack

- **Language:** Object Pascal (Delphi)
- **Native IDE:** RAD Studio / Delphi
- **Frameworks:** VCL, FMX, FireDAC
- **Database:** FireDAC (Firebird, PostgreSQL, MySQL/MariaDB)
- **Tests:** DUnitX
- **Build:** MSBuild / Delphi Compiler (dcc32/dcc64), Boss (package manager)
- **File extensions:** `.pas` (units), `.dfm`/`.fmx` (forms), `.dpr` (project), `.dpk` (package), `.dproj` (project config)

> **Identity pair note:** this file and `.claude/CLAUDE.md` are two
> tool-facing halves of one identity, kept deliberately asymmetric:
> `.claude/CLAUDE.md` is the concise Claude Code entry (summary +
> pointers into `.claude/rules/*.md`, which Claude loads contextually),
> while this file is the full ceiling for tools without a per-topic
> rules mechanism. Shared facts (stack list, crucial directives,
> workflow sections) must stay in sync between the two; the depth
> difference is the intended delta, content contradictions are drift.

## Naming Conventions — Pascal Guide

### General Rule

Use **PascalCase** (InfixCaps) for all identifiers. Reserved words are always lowercase (`begin`, `end`, `if`, `then`, `else`, `nil`, `string`).

### Mandatory Prefixes

| Type | Prefix | Example |
|------|---------|---------|
| Class | `T` | `TCustomerRepository` |
| Interface | `I` | `ICustomerRepository` |
| Exception | `E` | `ECustomerNotFound` |
| Private field | `F` | `FCustomerName` |
| Parameter | `A` | `ACustomerName` |
| Enumerated type | `T` | `TOrderStatus` |
| Enum Items | short prefix | `osNew`, `osPending`, `osClosed` |

### Unit Naming

```
NomeProjeto.Camada.Dominio.Funcionalidade.pas
```

Examples:

- `MyApp.Domain.Customer.Entity.pas`
- `MyApp.Infra.Customer.Repository.pas`
- `MyApp.Application.Customer.Service.pas`
- `MyApp.Presentation.Customer.View.pas`

### Method Naming

- Action methods: use verbs — `Execute`, `CreateOrder`, `ValidateCustomer`
- Getters: prefix `Get` — `GetCustomerName`
- Setters: prefix `Set` — `SetCustomerName`
- Boolean functions: prefix `Is`, `Has`, `Can` — `IsValid`, `HasPermission`, `CanDelete`

### Unit Test Naming (TDD)

- Follow the generic behavioral pattern in DUnitX tests: `Action_Condition_ExpectedResult`
- Example: `ProcessOrder_WithoutStock_RaisesException`, `CalculateTotal_WithDiscount_ReturnsLowerValue`
- Create fakes in the test unit with prefix `TFake` (ex: `TFakeInventoryRepository`)

### Naming of Forms and DataModules

- Type: `TfrmCustomerEdit`, `TdmDatabase`
- Variable: `frmCustomerEdit`, `dmDatabase`
- Unit: `MyApp.Presentation.Customer.Edit.pas`

### Components in Forms

Every component on a form or data module takes a short type prefix: `btnSave`,
`edtName`, `qryCustomers`; DevExpress `grdCustomers`, `lytMain`; IntraWeb
`iwLblTitle`. The full VCL, DevExpress and IntraWeb prefix tables are in
`.agents/rules/delphi-conventions.md`, section "Component Name Prefixes".
**IntraWeb:** keep per-user state in `UserSession`, never in unit globals.

## REST Frameworks (Horse, DMVC, Dext)

Each framework's full conventions live in its rule and skill; read them before
writing code for it. The points below are the ones most often gotten wrong.

| Framework | Non-negotiables | Rule / skill |
|---|---|---|
| **Dext** | Minimal APIs (`App.Builder.MapGet`, auto-bound DTOs); DI is mandatory; ORM via LINQ-style queries, not chained raw SQL; async via `TAsyncTask.Run` | `.agents/rules/dext-patterns.md`, `dext-framework` |
| **Horse** | Controller class with `class procedure RegisterRoutes`; routes kebab-case and plural (`/api/order-items`); `Jhonson` + `Horse.CORS` middleware; controllers, services and repositories kept apart | `.agents/rules/horse-patterns.md`, `horse-framework` |
| **DMVC** | `TMVCController` + `[MVCPath]`/`[MVCHTTPMethod]` attributes; `TMVCActiveRecord` for Active Record; `Render()` for serialization; built-in JWT middleware; RQL for query-string filters | `.agents/rules/dmvc-patterns.md`, `dmvcframework*` |

### DevExpress Components

`TcxGrid` + `TcxGridDBTableView` (data-aware grid), `TdxLayoutControl` (responsive
forms), `TdxSkinController` (global themes), `cxGridExportLink` (Excel/PDF export),
`DataController.Filter` (programmatic filters). Detail: `devexpress-components` skill.

## Databases (Firebird, PostgreSQL, MySQL / MariaDB)

All three are reached through **FireDAC** (drivers `FB`, `PG`, `MySQL`). Common to
all: parameterized queries only (never concatenated SQL), explicit transactions
(`StartTransaction`/`Commit`/`Rollback`) for compound writes, no `SELECT *` on large
tables, no N+1 queries, indexes on `WHERE`/`JOIN` columns. Connection setup, full
rules and anti-patterns are in each engine's rule and skill; read them first.

| Engine | Non-negotiables | Rule / skill |
|---|---|---|
| **Firebird** | `SQLDialect = 3` (never 1); `CharacterSet = UTF8`; `PageSize = 16384`; `INSERT ... RETURNING` needs `Open`, not `ExecSQL`; generators + `BEFORE INSERT` triggers; handle deadlocks via `ekRecordLocked`; no `CREATE TABLE IF NOT EXISTS` (check `RDB$RELATIONS`) | `.agents/rules/firebird-patterns.md`, `firebird-database` |
| **PostgreSQL** | `GENERATED ALWAYS AS IDENTITY`, not `SERIAL`; `RETURNING` needs `Open`; upsert with `ON CONFLICT ... DO UPDATE`; `JSONB`, not JSON in `TEXT`; full-text search with `tsvector`/`tsquery` + GIN index; metadata from `information_schema` | `.agents/rules/postgresql-patterns.md`, `postgresql-database` |
| **MySQL / MariaDB** | `CharacterSet = utf8mb4` (never `utf8`, 3 bytes); no `RETURNING` — use `LAST_INSERT_ID()`; upsert with `ON DUPLICATE KEY UPDATE`; InnoDB, never MyISAM; collation `utf8mb4_unicode_ci`; page results with `LIMIT` | `.agents/rules/mysql-patterns.md`, `mysql-database` |

## Threads and Multi-Threading

Threads are essential for keeping the UI responsive and processing data in parallel. Delphi offers `TThread`, PPL (`TTask`, `TParallel.For`, `TFuture<T>`) and synchronization primitives.

### Golden Rule

> **NEVER access visual components (VCL/FMX) directly from a secondary thread.**
> Use `TThread.Synchronize` (blocking) or `TThread.Queue` (non-blocking) to update the UI.

### Threading Approaches

| Approach | When to Use |
|-----------|-------------|
| `TThread.CreateAnonymousThread` | Simple, one-shot tasks |
| `TTask.Run` (PPL) | Modern way, managed pool |
| `TParallel.For` | Parallel loop in independent collections |
| `TFuture<T>` | Asynchronous result with return value |
| `TThread` (inheritance) | Permanent workers, queues, servers |

### Thread-Safety

- **`TCriticalSection`** — Classic critical section (`Enter`/`Leave` ALWAYS in `finally`)
- **`TMonitor`** — Native object lock (`Enter`/`Exit`)
- **`TInterlocked`** — Atomic operations (`Increment`, `Decrement`, `Exchange`)
- **`TThreadList<T>`** — Thread-safe list with `LockList`/`UnlockList`
- **`TMultiReadExclusiveWriteSynchronizer`** — Cache: multiple reads, few writes
- **`TThreadedQueue<T>`** — Thread-safe queue for Producer-Consumer

### Threading Anti-Patterns

- ❌ Access VCL/FMX directly from secondary thread
- ❌ `Sleep()` in the main thread (freezes the UI!)
- ❌ `FreeOnTerminate := True` + `WaitFor` (crash!)
- ❌ Access shared variables without locking
- ❌ Ignore exceptions in threads (they are silent!)
- ❌ `TCriticalSection.Leave` fora de `finally`

> **Skills:** `.agents/skills/threading/SKILL.md`
> **Rules:** `.agents/rules/threading-patterns.md`

## SOLID principles in Delphi

### S — Single Responsibility Principle (SRP)

Each unit and each class must have **a single responsibility**:

```pascal
//✅ GOOD — separate responsibilities
TCustomerValidator = class
  function Validate(ACustomer: TCustomer): TValidationResult;
end;

TCustomerRepository = class(TInterfacedObject, ICustomerRepository)
  function FindById(AId: Integer): TCustomer;
  procedure Save(ACustomer: TCustomer);
end;

//❌ BAD — class doing it all
TCustomer = class
  procedure Validate;     //should be a Validator
  procedure SaveToDb;     //should be a Repository
  procedure SendEmail;    //should be a Service
end;
```

### O — Open/Closed Principle (OCP)

Classes should be **open for extension**, closed for modification. Use inheritance and interfaces:

```pascal
type
  IReportExporter = interface
    procedure Export(AReport: TReport);
  end;

  TPdfExporter = class(TInterfacedObject, IReportExporter)
    procedure Export(AReport: TReport);
  end;

  TExcelExporter = class(TInterfacedObject, IReportExporter)
    procedure Export(AReport: TReport);
  end;
```

### L — Liskov Substitution Principle (LSP)

Subtypes must be replaceable with the base type without breaking behavior:

```pascal
//✅ GOOD — any ICustomerRepository works
procedure TCustomerService.LoadCustomer(ARepo: ICustomerRepository);
begin
  //works with TFireDACCustomerRepo, TMemoryCustomerRepo, TMockCustomerRepo
  FCustomer := ARepo.FindById(FCustomerId);
end;
```

### I — Interface Segregation Principle (ISP)

Small, cohesive interfaces, not "fat" interfaces:

```pascal
//✅ GOOD — segregated interfaces
type
  IReadableRepository<T> = interface
    function FindById(AId: Integer): T;
    function FindAll: TObjectList<T>;
  end;

  IWritableRepository<T> = interface
    procedure Save(AEntity: T);
    procedure Delete(AId: Integer);
  end;

  ICustomerRepository = interface(IReadableRepository<TCustomer>)
    ['{9359AAB1-A315-47CC-B8EE-FFE972F1E985}']
    function FindByCpf(const ACpf: string): TCustomer;
  end;
```

### D — Dependency Inversion Principle (DIP)

Depend on **abstractions** (interfaces), not concrete implementations. Use **constructor injection**:

```pascal
type
  TOrderService = class
  private
    FOrderRepo: IOrderRepository;
    FNotifier: INotificationService;
  public
    constructor Create(AOrderRepo: IOrderRepository; ANotifier: INotificationService);
    procedure PlaceOrder(AOrder: TOrder);
  end;

constructor TOrderService.Create(AOrderRepo: IOrderRepository; ANotifier: INotificationService);
begin
  inherited Create;
  FOrderRepo := AOrderRepo;
  FNotifier := ANotifier;
end;
```

> **Skills:** `.agents/skills/delphi-patterns/SKILL.md`

## Clean Code — Essential Rules

### 1. Short Methods

- Maximum **20 lines** per method (ideal: 5-10)
- If a method needs a comment explaining "what it does", it should be extracted into a method with a descriptive name

### 2. Self-Descriptive Names

```pascal
//❌ BAD
procedure Proc1(S: string; N: Integer);
function Calc(V: Double): Double;

// ✅ GOOD
procedure SendNotificationEmail(const ARecipientEmail: string; ATemplateId: Integer);
function CalculateDiscountedPrice(AOriginalPrice: Double): Double;
```

### 3. Avoid Magic Numbers

```pascal
//❌ BAD
if ACustomer.Age > 18 then

// ✅ GOOD
const
  MINIMUM_AGE = 18;
// ...
if ACustomer.Age > MINIMUM_AGE then
```

### 4. Guard Clauses

```pascal
//❌ BAD — excessive nesting
procedure ProcessOrder(AOrder: TOrder);
begin
  if Assigned(AOrder) then
  begin
    if AOrder.Items.Count > 0 then
    begin
      if AOrder.IsValid then
      begin
        //real logic here
      end;
    end;
  end;
end;

//✅ GOOD — guard clauses
procedure ProcessOrder(AOrder: TOrder);
begin
  if not Assigned(AOrder) then
    raise EArgumentNilException.Create('AOrder cannot be nil');
  if AOrder.Items.Count = 0 then
    raise EBusinessRuleException.Create('Order must have at least one item');
  if not AOrder.IsValid then
    raise EValidationException.Create('Order validation failed');

  //real logic here — no nesting
end;
```

### 5. Focused and Typed Try/Except

```pascal
//❌ BAD — generic catch swallowing critical errors (Access Violation, OOM)
try
  //large block of long code
except
  on E: Exception do //Or worse: without declaring "on E:"
    ShowMessage(E.Message);
end;

//✅ GOOD — specific exceptions and granular recovery
try
  FConnection.Open;
  PerformCriticalAction;
except
  on E: EFDDBEngineException do
    raise EDatabaseConnectionException.Create('Falha local no banco: ' + E.Message);
  on E: EBusinessRuleException do
    raise; //Pass the exception to the Controller to catch
  on E: Exception do
  begin
    Logger.LogError('Critical unexpected failure', E);
    raise; //NEVER hide pure root Exception exceptions without rethrowing!
  end;
end;
```

### 6. Unit Organization

```pascal
unit MyApp.Domain.Customer.Entity;

interface

uses
  System.SysUtils,
  System.Classes,
  System.Generics.Collections;

type
  //1. Types, enums and records first
  TCustomerStatus = (csActive, csInactive, csSuspended);

  //2. Interfaces
  ICustomer = interface
    ['{0DA703D8-91F4-4888-8F1A-27C8738699F4}']
    function GetName: string;
    property Name: string read GetName;
  end;

  //3. Classes
  TCustomer = class(TInterfacedObject, ICustomer)
  private
    FId: Integer;
    FName: string;
    FStatus: TCustomerStatus;
    function GetName: string;
  public
    //Constructor and Destructor first
    constructor Create(const AName: string);
    destructor Destroy; override;

    //After public methods
    function IsActive: Boolean;
    procedure Activate;
    procedure Deactivate;

    //Properties last
    property Id: Integer read FId write FId;
    property Name: string read GetName;
    property Status: TCustomerStatus read FStatus;
  end;

implementation

{ TCustomer }

constructor TCustomer.Create(const AName: string);
begin
  inherited Create;
  if AName.Trim.IsEmpty then
    raise EArgumentException.Create('Customer name cannot be empty');
  FName := AName.Trim;
  FStatus := csActive;
end;

//... other implementations
```

> **Skills:** `.agents/skills/clean-code/SKILL.md`

## Recommended Design Patterns

| Standard | Use in Delphi |
|--------|---------------|
| **Repository** | Abstracts data access via interface (FireDAC, REST, etc.) |
| **Service** | Contains business logic orchestrating repositories and other services |
| **Factory** | Creates instances of complex objects or with dependencies |
| **Observer** | Use `TNotifyEvent` or interfaces to decouple notifications |
| **Strategy** | Interfaces to vary algorithms (e.g. tax calculation) |
| **Unit of Work** | Manages database transactions |

> **Skills:** `.agents/skills/design-patterns/SKILL.md` (23 GoF patterns), `.agents/skills/refactoring/SKILL.md` (code smells, Extract Method/Class, Guard Clauses)

## Anti-Patterns to Avoid

- ❌ **God class / God unit** — units with thousands of lines doing everything
- ❌ **Direct coupling to forms** — business logic in `OnClick` of buttons
- ❌ **Uses circular** — resolved by separating into layers (Domain, Infra, Application, Presentation)
- ❌ **Global variables** — use dependency injection
- ❌ **Hardcoded Strings** — use `resourcestring` or constants
- ❌ **Ignoring memory management** — always free unmanaged objects by reference
- ❌ **`with` statement** — avoid `with` as it reduces readability and makes debugging difficult
- ❌ **Testing against the real database** — attach DUnitX projects directly to `TFDConnection`, skipping Mocks/Fakes.

## Memory Management (Critical)

- **Watched Blocks:** The golden rule in Delphi: Whenever there is code calling `.Create` for instances of TObject Classes, the IMMEDIATELY subsequent line must be a `try`. NO intermediate lines of code!

```pascal
//✅ The Gold Standard for Disposable Objects
var LList: TStringList;
begin
  LList := TStringList.Create;
  try
    LList.Add('item');
    // ...
  finally
    LList.Free; // or FreeAndNil(LList)
  end;
end;

//✅ Objects with owner - VCL/FMX components
FMyComponent := TMyComponent.Create(Self); //Owner (Self) assumes release

//✅ Reference-counted Interfaces (ARC) — not general-purpose garbage collection
//A properly reference-counted IInterface implementation is freed automatically
//when the last reference goes out of scope, eliminating the need for try..finally
var LService: IMyService;
begin
  LService := TMyService.Create; 
  LService.DoSomething;
end;

//✅ Local variables: use L prefix
var LCustomer: TCustomer;
```

> **Skills:** `.agents/skills/delphi-memory-exceptions/SKILL.md`

## Documentation

- Use **XMLDoc** for public methods and interfaces:

```pascal
///<summary>
///Locates a customer by the CPF entered.
///</summary>
///<param name="ACpf">Customer CPF (numbers only)</param>
///<returns>TCustomer instance or nil if not found</returns>
///<exception cref="EArgumentException">If ACpf is empty</exception>
function FindByCpf(const ACpf: string): TCustomer;
```

- Comments in **Portuguese** for Brazilian projects
- Don't comment obvious code — let the method name explain

## Layer Structure (Architecture)

```
src/
├── Domain/           ← Entidades, Value Objects, Interfaces de repositório
├── Application/      ← Services, Use Cases, DTOs
├── Infrastructure/   ← Implementações de repositório (FireDAC), APIs externas
└── Presentation/     ← Forms (VCL/FMX), ViewModels
tests/
└── Unit/             ← Projetos DUnitX e Fakes/Mocks isolados por contexto
```

> **Dependency rule:** `Presentation → Application → Domain ← Infrastructure`
> The Domain **never** depends on other layers. `tests` depend on `Application` and `Domain` but inject Fake implementations by copying `Infrastructure` alone.

---

## 🚫 AI Context Policy — What to Include and Exclude

> Full strategy documented in `docs/ai-ignore-strategy.md`.

### Files AI Must Always Use as Context

Always load, regardless of tool:

- `AGENTS.md` — universal rules
- `README.md` — project overview
- `src/**/*` — this project's actual generated units (the default output location — see Working Directory above)
- `examples/**/*.pas` — good practice examples
- `docs/**/*.md` — documentation

Skills are shared: `.agents/skills/**/SKILL.md` is the single editable copy —
no tool ever gets its own duplicate of a SKILL.md. Codex reads
`.agents/skills/` directly (in every directory from the working directory up
to the repo root). Claude Code needs its own *entry point*, because it
discovers skills only under `.claude/skills/`; `tools/generate-ai-configs.ps1`
creates one junction/symlink there per skill, pointing back at
`.agents/skills/`. Those links are generated, gitignored, and never hand-made.
(Corrected: this section previously claimed every tool reads `.agents/skills/`
natively as a fallback location — Claude Code does not, and the result was that
no skill in this kit ever triggered on its own there.)

For rules, load **only the format that matches the tool you are running as**:

| If you are... | Load |
|---|---|
| Claude Code | `.claude/CLAUDE.md` + `.claude/rules/**/*.md` (generated from `.agents/rules/`) |
| Codex | `AGENTS.md` (no per-topic rules folder support — this file is the full ceiling) |

`.claude/rules/**/*.md` are **generated copies** of
`.agents/rules/**/*.md` (single source of truth) — see
`.agents/rules/sync-workflow.md` for how they're kept in sync. Do not hand-edit
the generated copies. (Cursor, GitHub Copilot and Kiro support was removed on 2026-11-20.)

### Files AI Must Never Use as Context

- Build artifacts: `*.dcu`, `*.exe`, `*.dll`, `*.bpl`, `*.dcp`, `*.map`, `*.res`
- IDE temporaries: `*.local`, `*.identcache`, `*.stat`, `__history/`, `__recovery/`, `.serena/`
- Output directories: `Win32/`, `Win64/`, `Debug/`, `Release/`, `build/`, `dist/`
- Secrets: `*.key`, `*.pfx`, `*.p12`, `.env`, `.env.*`
- Noise: `*.log`, `*.dmp`, `*.bak`, `*.tmp`

See `.gitignore` and `.vscode/settings.json` for the enforced patterns. Neither
Codex nor Claude Code has a repo-level ignore file — see `docs/ai-ignore-strategy.md`.


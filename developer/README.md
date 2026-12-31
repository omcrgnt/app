# app — developer guide

Status: draft. Generated for org-wide developer automation; review before converting the PR.

## Purpose

Orchestrator for omcrgnt application startup: wires resource catalog, ecfg configuration, materialization, unique.Merge, sdi.Resolve and process lifecycle. The catalog describes only main; the package owns the full lifecycle (env → config → build → dependency injection → StandBy → Start → graceful shutdown).

Pipeline: fill → ecfg.LoadEnv → materialize → unique.Merge → Transform → sdi.Resolve → (Run: Serve → runner.Run).

## Core types

| Entity | Role |
| --- | --- |
| `Pipeline` | Configuration struct: `Registry`, `EnvPrefix`, `Transforms` — all fields set explicitly (except Transforms) |
| `Bootstrap` | Entry point: fill → env → materialize → merge → transform → resolve; does not start StandBy/Start |
| `Run` | Entry point: Bootstrap + signal.NotifyContext(SIGINT/SIGTERM) + Serve(ctx) |
| `App` | Root resource: `Serve(ctx)` runs runner in goroutine, waits for cancellation, then graceful stop |
| `Spec` | Config spec with `ShutdownTimeout`; `Build()` returns `*App` (zero → default 5s) |
| `ShutdownTimeout` | ecfg-configurable duration (Usage/Validate) |
| `Configurable` | Slot interface: `BuildConfig() (Materializer, error)` |
| `Config spec interface` | Slot interface: `Build() (any, error)` |
| `ResourceFactory` | Slot interface: `NewResource() (any, error)` |
| `use` | Blank-import `app/use` registers `DefaultApp()` in unique.Global |

## Usage

Blank-import to register the default app resource:

```go
import _ "github.com/omcrgnt/app/use"
```

Define catalog with nil-slots (type + ecfg segment only):

```go
type AppResources struct {
    App  *app.App     `ecfg:"APP"`
    HTTP *http.Resource
}
```

Run with explicit Pipeline:

```go
func main() {
    reg := unique.New()
    reg.MustAddFixed(...)
    app.Run(&AppResources{}, app.Pipeline{Registry: reg, EnvPrefix: "MYAPP"})
}
```

Bootstrap without signal handling (suitable for testing):

```go
a, err := app.Bootstrap(&AppResources{}, app.Pipeline{Registry: reg, EnvPrefix: "MYAPP"})
```

## Rules

1. Set all Pipeline fields explicitly except `Transforms`; Registry and EnvPrefix are required.
2. Every exported catalog field must implement exactly one of Configurable or ResourceFactory; unexported fields are skipped.
3. Add `ecfg` tags to catalog fields to declare config segments (default tag key is `ecfg`, customizable via `ecfg.SetTagKey`).
4. Registration order determines Inject order; read other resource state in Inject only when that resource was registered earlier.
5. Reading state in StandBy is safe (after complete Resolve).
6. Normal starters run concurrently in Start; expect data races within the wave — read other starters' state in StandBy or as `runner.LastStarter` instead.
7. Runner requires a gateOpener resource with an `Open()` method; the `runner` package's init registers a `*Gate` in unique.Global, so registries merged with Global get one for free — an isolated registry (e.g. `unique.New()`) must add its own gateOpener.

## Integration

Pipeline position: fill → ecfg.LoadEnv → materialize → unique.Merge → Transform → sdi.Resolve → Serve (runner.Run).

Direct dependencies:
- `github.com/omcrgnt/ecfg` v0.21.2 — environment configuration
- `github.com/omcrgnt/res` v0.22.0 — resource registry
- `github.com/omcrgnt/runner` v0.24.0 — starter lifecycle (StandBy, Start)
- `github.com/omcrgnt/sdi` v0.21.0 — dependency injection

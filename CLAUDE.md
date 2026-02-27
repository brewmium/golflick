# CLAUDE.md — Golflick

## Project Overview

Golflick is a physics-based 2D game demo built with Go. It renders bouncing balls with gravity, collisions, and boundary walls using a Box2D physics engine and the Ebiten game framework. The project includes mobile (Android) build support via gomobile.

## Tech Stack

- **Language:** Go 1.17
- **Game Engine:** [Ebiten v2](https://github.com/hajimehoshi/ebiten) (v2.2.3) — 2D game library
- **Physics:** [ByteArena/box2d](https://github.com/ByteArena/box2d) (v1.0.2) — Go port of Box2D
- **Mobile:** gomobile for Android builds

## Project Structure

```
golflick/
├── cmd/golflick/          # Main application
│   ├── main.go            # Game logic, physics, rendering (single-file app)
│   ├── ball1.png          # Ball sprite asset
│   ├── ball2.png          # Ball sprite asset
│   └── grass.jpg          # Background texture
├── golflick.pkg           # Mobile wrapper for gomobile (Android/iOS)
├── golflick.aar           # Compiled Android Archive
├── xgolflick.aar          # Alternative Android Archive
├── golflick-sources.jar   # Java sources archive
├── go.mod                 # Module definition
└── go.sum                 # Dependency checksums
```

## Build & Run Commands

```bash
# Run the game
go run ./cmd/golflick

# Build binary
go build ./cmd/golflick

# Download dependencies
go mod download

# Tidy dependencies
go mod tidy
```

### Mobile Build (Android)

Uses `gomobile` via the wrapper in `golflick.pkg`. The `.aar` files are pre-built Android archives.

```bash
gomobile bind -target android -o golflick.aar
```

## Architecture

### Game Loop (Ebiten Pattern)

The game implements `ebiten.Game` with three methods:

- **`Update()`** — Steps the Box2D physics simulation at 60 FPS (`1.0/60.0` timestep)
- **`Draw()`** — Renders background and balls with position/rotation/scale transforms
- **`Layout()`** — Returns fixed resolution of 1080x640

### Physics World

- Coordinate origin is screen center (540, 320)
- Y-axis is inverted between physics space (up = positive) and screen space (down = positive)
- Gravity: -100.0 (downward)
- Bounded by four static edge walls (ground, ceiling, left, right)
- Balls are dynamic bodies with friction=1.0, density=20.0, restitution=0.6

### Key Types

- **`Game`** — Main game state: Box2D world + slice of balls
- **`ball`** — Entity wrapping a Box2D body with radius, sprite image, and scale

### Asset Embedding

Images are compiled into the binary using Go's `//go:embed` directive. Sprite files live alongside `main.go` in `cmd/golflick/`.

## Code Conventions

- **Module path:** `golflick` (no domain prefix)
- **Naming:** snake_case for embedded byte vars (`ball1_png`), camelCase for everything else
- **Struct exports:** `Game` is exported (needed for mobile wrapper); `ball` is unexported
- **Error handling:** `log.Fatal` on startup errors; no error returns from game loop
- **Formatting:** Standard `gofmt`
- **No tests, linting, or CI/CD** are currently configured

## Coordinate System

The rendering uses a center-origin coordinate transform:

```
Screen X = physics_x + 540.0
Screen Y = 320.0 - physics_y
```

Physics world bounds: x ∈ [-540, 540], y ∈ [-320, 320]

## Notes for AI Assistants

- This is a single-file application — all game logic lives in `cmd/golflick/main.go`
- No `.gitignore` exists; the `.aar` and `.jar` build artifacts are checked in
- The `golflick.pkg` file is a gomobile wrapper, not a standard Go package in the module
- Go version is 1.17 — do not use generics or other features from later Go versions
- There are no tests; if adding functionality, consider adding `_test.go` files
- The `Game` struct must remain exported for the mobile wrapper to reference it

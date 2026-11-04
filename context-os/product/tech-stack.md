# Technology Stack: Bit

## Core Technologies

### Language & Runtime
- **Language:** Go
- **Runtime:** Go 1.25+
- **Package Manager:** go mod

### Framework
**Backend:** Bubbletea (TUI framework)

**Frontend:** Terminal UI (no web frontend)

## Database & Storage

**Primary Database:** File-based storage (no database)

**ORM/Query Builder:** N/A - uses Go's standard file I/O

**Caching:** N/A - fonts are lazy-loaded and cached in memory

## Testing & Quality

**Test Framework:** Go testing framework (built-in)

**Linting:** TODO: Document linting tools (golangci-lint recommended)

**Code Coverage:** TODO: Document coverage tools (go test -cover)

## Deployment & Infrastructure

**Hosting:** TODO: Document hosting platform (GitHub Releases for binaries)

**CI/CD:** TODO: Document CI/CD pipeline (GitHub Actions for releases)

**Monitoring:** TODO: Document monitoring and logging (if applicable)

## Third-Party Services

- **Charm Bracelet Ecosystem:**
  - **bubbletea** (v1.3.6): TUI framework for interactive terminal applications
  - **bubbles** (v0.21.0): UI components for Bubbletea (textinput, etc.)
  - **lipgloss** (v1.1.0): Styling library for terminal UI

- **Go Standard Libraries:**
  - **golang.org/x/text** (v0.29.0): Text processing utilities

## Other Tools & Libraries

- **Go Standard Library:**
  - `os` - File operations and environment access
  - `path/filepath` - Path manipulation
  - `regexp` - ANSI code stripping
  - `strings` - String manipulation
  - `slices` - Slice operations
  - `time` - Timestamp generation for favorites

## Architecture Patterns

- **Model-View-Update (MVU):** Via Bubbletea framework
- **Manager Pattern:** For export and favorites operations
- **Separation of Concerns:** Library (ansifonts) independent from TUI (internal/ui)
- **Feature-based Modules:** Organized by functionality (ui, export, favorites, ansifonts)

## Build & Distribution

**Build Tool:** Go compiler (go build)

**Distribution:** 
- Single binary with embedded fonts (via go:embed)
- Cross-platform binaries (Linux, macOS, Windows)
- Architecture support: x86_64, arm64

**Installation:** 
- Direct binary download from GitHub Releases
- Install script for Linux/macOS
- Manual installation instructions

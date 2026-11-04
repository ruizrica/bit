# Feature Map: Existing Features → Potential Specs

This document maps your existing implemented features to potential Context-OS spec names.

## Existing Features

### Interactive Terminal UI
**Status:** Implemented
**Files:** internal/ui/app.go, internal/ui/view_renderers.go, internal/ui/update_handlers.go, internal/ui/ui_layout.go
**Routes:** N/A (Terminal UI)
**Potential Spec Name:** `2025-12-19-interactive-terminal-ui`

**Description:** Full-featured TUI built with Bubbletea for creating ANSI art with real-time preview, 6 control panels (text input, font selection, spacing, colors, scale, shadows)

**If you want to create a spec for this feature:**
- **Document Only:** Create spec as reference documentation (already implemented)
- **Enhance:** Create spec to add new capabilities (e.g., additional panels, keyboard shortcuts, themes)
- **Refactor:** Create spec to modernize or improve implementation

---

### Font Rendering Library
**Status:** Implemented
**Files:** ansifonts/render.go, ansifonts/loader.go, ansifonts/alignment.go, ansifonts/scaling.go, ansifonts/kerning.go
**Routes:** N/A (Library)
**Potential Spec Name:** `2025-12-19-font-rendering-library`

**Description:** Standalone Go library for rendering text with 100+ bitmap fonts, supports ANSI colors, gradients, shadows, scaling, and alignment

**If you want to create a spec for this feature:**
- **Document Only:** Create spec as reference documentation (already implemented)
- **Enhance:** Create spec to add new capabilities (e.g., additional text effects, font metrics API, performance optimizations)
- **Refactor:** Create spec to modernize or improve implementation

---

### Multi-Format Export
**Status:** Implemented
**Files:** internal/export/manager.go, internal/export/png.go, internal/export/types.go
**Routes:** N/A (CLI/TUI feature)
**Potential Spec Name:** `2025-12-19-multi-format-export`

**Description:** Export rendered art to multiple formats: PNG (with transparent background), TXT, Go, JavaScript, Python, Rust, and Bash code

**If you want to create a spec for this feature:**
- **Document Only:** Create spec as reference documentation (already implemented)
- **Enhance:** Create spec to add new export formats (SVG, HTML, etc.)
- **Refactor:** Create spec to modernize or improve implementation

---

### Favorites Management
**Status:** Implemented
**Files:** internal/favorites/manager.go, internal/favorites/storage.go, internal/favorites/types.go
**Routes:** N/A (CLI/TUI feature)
**Potential Spec Name:** `2025-12-19-favorites-management`

**Description:** Save and load favorite text configurations with persistent storage

**If you want to create a spec for this feature:**
- **Document Only:** Create spec as reference documentation (already implemented)
- **Enhance:** Create spec to add new capabilities (e.g., import/export favorites, favorites organization, sharing)
- **Refactor:** Create spec to modernize or improve implementation

---

### CLI Mode
**Status:** Implemented
**Files:** cmd/bit/main.go
**Routes:** N/A (CLI application)
**Potential Spec Name:** `2025-12-19-cli-mode`

**Description:** Command-line interface for quick text rendering with flags for fonts, colors, gradients, shadows, spacing, and alignment

**If you want to create a spec for this feature:**
- **Document Only:** Create spec as reference documentation (already implemented)
- **Enhance:** Create spec to add new CLI capabilities (e.g., batch processing, piping support, additional flags)
- **Refactor:** Create spec to modernize or improve implementation

---

### Text Effects
**Status:** Implemented
**Files:** ansifonts/render.go, internal/ui/colors.go
**Routes:** N/A (Library/TUI feature)
**Potential Spec Name:** `2025-12-19-text-effects`

**Description:** Advanced text effects including color gradients (4 directions), shadows (horizontal/vertical with 3 styles), and scaling (0.5x-4x)

**If you want to create a spec for this feature:**
- **Document Only:** Create spec as reference documentation (already implemented)
- **Enhance:** Create spec to add new effects (e.g., animations, blur effects, outline effects)
- **Refactor:** Create spec to modernize or improve implementation

---

### Font Collection
**Status:** Implemented
**Files:** ansifonts/fonts/
**Routes:** N/A (Embedded resources)
**Potential Spec Name:** `2025-12-19-font-collection`

**Description:** 100+ embedded bitmap fonts in .bit format (JSON) covering classic terminal, retro gaming, modern pixel, and decorative styles

**If you want to create a spec for this feature:**
- **Document Only:** Create spec as reference documentation (already implemented)
- **Enhance:** Create spec to add new fonts or font management features (e.g., font editor, font marketplace)
- **Refactor:** Create spec to modernize or improve implementation

---

## Quick Reference Table

| Feature | Status | Suggested Spec Name |
|---------|--------|---------------------|
| Interactive Terminal UI | Implemented | 2025-12-19-interactive-terminal-ui |
| Font Rendering Library | Implemented | 2025-12-19-font-rendering-library |
| Multi-Format Export | Implemented | 2025-12-19-multi-format-export |
| Favorites Management | Implemented | 2025-12-19-favorites-management |
| CLI Mode | Implemented | 2025-12-19-cli-mode |
| Text Effects | Implemented | 2025-12-19-text-effects |
| Font Collection | Implemented | 2025-12-19-font-collection |

## Usage

To create a spec for an existing feature:

1. Run `/write-spec`
2. When asked for the feature idea, describe the existing feature
3. In requirements, note: "This feature is already implemented. Creating spec for [documentation|enhancement|refactoring]"
4. The spec can serve as reference or guide for improvements

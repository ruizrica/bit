# Product Roadmap: Bit

## Current State

### Completed Features
- Interactive Terminal UI with real-time preview
- Font Rendering Library with 100+ bitmap fonts
- Multi-Format Export (PNG, TXT, Go, JS, Python, Rust, Bash)
- Favorites Management with persistent storage
- CLI Mode for quick text rendering
- Advanced Text Effects (gradients, shadows, scaling)
- Font Collection with embedded fonts

### In Progress
TODO: Review codebase for incomplete features
- [ ] Additional export formats (if any planned)
- [ ] Font collection expansion (ongoing)

## Planned Features

### Phase 1: Foundation (Current)
**Status:** Completed (2025-12-19)

**Core Functionality:**
- ✅ Interactive Terminal UI - Full-featured TUI with 6 control panels (text input, font selection, spacing, colors, scale, shadows)
- ✅ Font Rendering Library - Standalone Go library for programmatic ANSI text rendering
- ✅ Multi-Format Export - Export to PNG (transparent background), TXT, Go, JavaScript, Python, Rust, and Bash
- ✅ Favorites Management - Save and load favorite text configurations
- ✅ CLI Mode - Command-line interface for quick rendering with comprehensive flags
- ✅ Text Effects - Color gradients (4 directions), shadows (horizontal/vertical, 3 styles), scaling (0.5x-4x)
- ✅ Font Collection - 100+ embedded bitmap fonts covering classic terminal, retro gaming, modern pixel, and decorative styles

**Infrastructure:**
- ✅ Model-View-Update architecture via Bubbletea framework
- ✅ Feature-based module organization
- ✅ File-based persistence for favorites
- ✅ Lazy font loading for memory efficiency

### Phase 2: Enhancement
**Status:** Planned

TODO: Define Phase 2 features based on:
- Technical debt identified
- Missing capabilities in current features
- Common patterns that could be extended

Suggested enhancements:
- [ ] Font editor/creator tool for adding custom fonts
- [ ] Batch export functionality
- [ ] Font preview gallery in TUI
- [ ] Import/export favorites as JSON
- [ ] Additional export formats (SVG, HTML)
- [ ] Animation support for terminal art
- [ ] Font metadata display (author, license)
- [ ] Search/filter fonts by category

### Phase 3: Expansion
**Status:** Future

TODO: Define Phase 3 future expansion
- [ ] Web-based UI version
- [ ] Font marketplace/community sharing
- [ ] Plugin system for custom export formats
- [ ] Integration with popular terminal emulators
- [ ] Font conversion tools (from other formats)
- [ ] API server for remote rendering
- [ ] Mobile app for font browsing

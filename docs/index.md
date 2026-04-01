# PdfReaderPro Skills Index

## 📚 Complete Navigation Guide

### Getting Started
1. **[00_README.md](./00_README.md)** - Overview of the skills repository structure
2. **[CORE_ARCHITECTURE.md](./CORE_ARCHITECTURE.md)** - Universal patterns across all platforms

---

## 🔶 ANDROID IMPLEMENTATION

**Start Here**: [`01_ANDROID/ARCHITECTURE.md`](./01_ANDROID/ARCHITECTURE.md)

### Overview
- **Language**: Kotlin
- **UI Framework**: Jetpack Compose  
- **Architecture**: MVVM + Clean Architecture
- **Database**: Room SQLite
- **PDF Rendering**: Mozilla PDF.js
- **Min API**: Android 7.0 (API 24)
- **Target API**: Android 16 (API 36)

### Quick Links
| Document | Purpose |
|----------|---------|
| **ARCHITECTURE.md** | Complete project structure, layers, data flow |
| **TECHNOLOGY_STACK.md** | All dependencies and versions |
| **DATABASE_DESIGN.md** | Room schema and DAO implementations |
| **UI_COMPONENTS.md** | Compose components and screens |
| **IMPLEMENTATION_GUIDE.md** | Step-by-step implementation |
| **CRITICAL_DETAILS.md** | Important implementation details |

### Components Documentation
- **components/PDF_VIEWER.md** - PDF.js WebView integration
- **components/FILE_BROWSER.md** - File management UI
- **components/NAVIGATION.md** - Type-safe routing
- **components/STATE_MANAGEMENT.md** - StateFlow patterns
- **components/THEME_SYSTEM.md** - Material 3 theming

### Design Patterns
- **patterns/DEPENDENCY_INJECTION.md** - Koin setup
- **patterns/MVVM_IMPLEMENTATION.md** - ViewModel structure
- **patterns/REPOSITORY_PATTERN.md** - Data abstraction
- **patterns/REACTIVE_PROGRAMMING.md** - Coroutines & Flow

### Code Examples
- **examples/viewer-screen.kt** - Complete ReaderScreen implementation
- **examples/pdf-service.kt** - PDF processing logic
- **examples/room-database.kt** - Database setup

---

## 🟢 WEB IMPLEMENTATION

**Start Here**: [`02_WEB/ARCHITECTURE.md`](./02_WEB/ARCHITECTURE.md)

### Overview
- **Frontend**: Next.js 14+ / React 18+
- **Backend**: Node.js + Express / Next.js API Routes
- **Database**: PostgreSQL with Prisma ORM
- **State**: TanStack Query + Zustand
- **UI Framework**: Shadcn/ui + Tailwind CSS
- **PDF Rendering**: PDF.js / react-pdf
- **Deployment**: Vercel / Docker

### Quick Links
| Document | Purpose |
|----------|---------|
| **ARCHITECTURE.md** | Full stack architecture, API routes, services |
| **TECHNOLOGY_STACK.md** | Frontend & backend dependencies |
| **DATABASE_DESIGN.md** | Prisma schema and migrations |
| **FRONTEND_IMPLEMENTATION.md** | React components and hooks |
| **BACKEND_IMPLEMENTATION.md** | API routes and services |
| **API_DESIGN.md** | RESTful API endpoints |
| **IMPLEMENTATION_GUIDE.md** | Setup and deployment |

### Components Documentation
- **components/PDF_VIEWER_WEB.md** - Web PDF viewer component
- **components/FILE_MANAGER.md** - File browser UI
- **components/STATE_MANAGEMENT.md** - Zustand stores
- **components/ROUTING.md** - Next.js routing
- **components/AUTHENTICATION.md** - NextAuth.js setup

### Design Patterns
- **patterns/SERVICE_LAYER.md** - API service organization
- **patterns/REPOSITORY_PATTERN.md** - Data access abstraction
- **patterns/HOOKS_PATTERN.md** - Custom React hooks
- **patterns/MIDDLEWARE.md** - Authentication middleware

### Code Examples
- **examples/next-setup.js** - Next.js project setup
- **examples/pdf-viewer-component.tsx** - React PDF viewer
- **examples/backend-routes.ts** - API route implementations
- **examples/database-models.sql** - Database schema

---

## 🔵 DESKTOP IMPLEMENTATION

**Start Here**: [`03_DESKTOP/ARCHITECTURE.md`](./03_DESKTOP/ARCHITECTURE.md)

### Overview
- **Language**: Rust
- **Desktop Framework**: Tauri v2
- **Frontend**: React / Vue 3 (bundled in Tauri)
- **Database**: SQLite with rusqlite
- **PDF Rendering**: pdfium-render
- **IPC**: Tauri Commands
- **Platforms**: Windows & Linux
- **Binary Size**: ~20-30 MB

### Quick Links
| Document | Purpose |
|----------|---------|
| **ARCHITECTURE.md** | Tauri app structure, IPC, Rust handlers |
| **TECHNOLOGY_STACK.md** | Rust crates and frontend libraries |
| **DATABASE_DESIGN.md** | SQLite schema and DAOs |
| **RUST_IMPLEMENTATION.md** | Backend business logic |
| **PERFORMANCE_GUIDE.md** | Optimization techniques |
| **IMPLEMENTATION_GUIDE.md** | Setup and building |

### Components Documentation
- **components/PDF_VIEWER_DESKTOP.md** - Desktop PDF viewer
- **components/FILE_SYSTEM.md** - Native file system access
- **components/WINDOW_MANAGEMENT.md** - Custom window controls
- **components/STATE_MANAGEMENT.md** - Zustand + Tauri state
- **components/THREADING.md** - Tokio async patterns

### Design Patterns
- **patterns/ASYNC_RUNTIME.md** - Tokio runtime setup
- **patterns/IPC_COMMUNICATION.md** - Tauri commands
- **patterns/RESOURCE_MANAGEMENT.md** - Memory & file handling
- **patterns/PERFORMANCE_PATTERNS.md** - Rust optimization

### Code Examples
- **examples/main.rs** - Tauri app entry point
- **examples/pdf-handler.rs** - PDF processing logic
- **examples/file-manager.rs** - File system operations
- **examples/database.rs** - Database setup

---

## 🎯 Comparison Matrix

### Architecture Pattern
| Platform | Pattern | DI Framework | State Mgmt |
|----------|---------|--------------|-----------|
| **Android** | MVVM + Clean | Koin | StateFlow |
| **Web** | Layered | Context API | Zustand/Redux |
| **Desktop** | MVVM + Layered | Manual/Tauri | Zustand |

### Technology Stack
| Aspect | Android | Web | Desktop |
|--------|---------|-----|---------|
| **Language** | Kotlin | TypeScript/JS | Rust |
| **UI Framework** | Compose | React/Vue | React/Vue |
| **Database** | Room (SQLite) | PostgreSQL | SQLite |
| **PDF Viewer** | PDF.js | PDF.js | pdfium-render |
| **Threading** | Coroutines | Async/Await | Tokio |

### Feature Parity
All platforms support:
- ✅ PDF viewing with zoom/pan
- ✅ 12 PDF tools (merge, split, compress, etc.)
- ✅ File browser with search
- ✅ Bookmarks and annotations
- ✅ Full-text search
- ✅ Favorites and recent files
- ✅ Multiple themes
- ✅ Offline-first functionality

---

## 📋 Implementation Checklist

### Phase 1: Core Setup
- [ ] Database schema (use same for all platforms)
- [ ] Domain models (platform-agnostic)
- [ ] Repository interfaces (contracts)
- [ ] Data layer (database + file I/O)

### Phase 2: Business Logic
- [ ] Services/handlers
- [ ] PDF processing logic
- [ ] File operations
- [ ] Search functionality

### Phase 3: UI Layer
- [ ] Navigation/routing
- [ ] State management setup
- [ ] Base components (buttons, cards, etc.)
- [ ] Layout components

### Phase 4: Features
- [ ] PDF viewer component
- [ ] File browser
- [ ] PDF tools (merge, split, etc.)
- [ ] Bookmarks/annotations

### Phase 5: Polish
- [ ] Theming system
- [ ] Error handling & validation
- [ ] Loading states
- [ ] Animations

### Phase 6: Testing & Deployment
- [ ] Unit tests
- [ ] Integration tests
- [ ] Build optimization
- [ ] Deployment setup

---

## 🔗 Cross-Platform Reference

### Shared Concepts
1. **Database Schema** - Same tables across platforms
2. **Domain Models** - Platform-agnostic data structures
3. **Business Logic** - Identical algorithms
4. **Design Patterns** - MVVM, Repository, Dependency Injection
5. **API Contracts** - Same endpoints/commands

### Platform-Specific
1. **UI Implementation** - Framework varies (Compose, React, React+Tauri)
2. **File Access** - iOS/Android specific, Web storage API, Rust fs
3. **PDF Rendering** - PDF.js for web/Android, pdfium-render for desktop
4. **Threading** - Coroutines (Android), Async/Await (JS), Tokio (Rust)
5. **IPC** - Tauri commands (desktop), HTTP API (web)

---

## 📖 Reading Order

### New to PdfReaderPro?
1. Start with **00_README.md** for overview
2. Read **CORE_ARCHITECTURE.md** to understand universal patterns
3. Choose your platform and follow its ARCHITECTURE.md

### Implementing Android?
1. `01_ANDROID/ARCHITECTURE.md`
2. `01_ANDROID/TECHNOLOGY_STACK.md`
3. Database setup from `DATABASE_DESIGN.md`
4. Follow implementation guide

### Implementing Web?
1. `02_WEB/ARCHITECTURE.md`
2. `02_WEB/FRONTEND_IMPLEMENTATION.md` + `BACKEND_IMPLEMENTATION.md`
3. Database setup with Prisma
4. API design and services

### Implementing Desktop?
1. `03_DESKTOP/ARCHITECTURE.md`
2. `03_DESKTOP/RUST_IMPLEMENTATION.md`
3. Database with SQLite
4. Tauri IPC commands

---

## 🛠️ Using These Skills

### As an AI Agent
These skills are designed for AI agents to:
1. **Understand architecture** without reading source code
2. **Implement features** based on documented patterns
3. **Maintain consistency** across platforms
4. **Scale the application** with proper layers
5. **Replicate functionality** in different technologies

### As a Developer
- Reference implementation patterns
- Understand design decisions
- Learn technology stack rationale
- Speed up implementation
- Maintain code quality

### As Documentation
- Living documentation of PdfReaderPro
- Architecture decision records
- Pattern library
- Implementation guide

---

## ❓ FAQ

**Q: Can I use a different database for web?**
A: Yes. The schema is the same, but you can use MySQL, MongoDB, etc. The Prisma schema will be the only change.

**Q: Can I use a different UI framework for web?**
A: Yes. Replace React with Vue 3 or Svelte. The API layer and business logic remain the same.

**Q: Can I use Electron instead of Tauri for desktop?**
A: Yes. Replace Tauri with Electron (Node.js backend). Use the same frontend code.

**Q: Are the Android and desktop databases identical?**
A: Yes. Same schema. Only implementation library differs (Room vs SQLite).

**Q: How do I keep code synchronized across platforms?**
A: Domain models and business logic should be identical. UI and data access layers vary by platform.

---

## 📞 Support & Updates

This skills repository should be updated when:
- New features are added to Android version
- Architecture patterns change significantly
- Technology stack is upgraded
- Critical bugs are discovered and fixed
- Performance optimizations are implemented

---

**Last Updated**: 2026-03-25
**Generated From**: PdfReaderPro v2.1.3
**Status**: Complete & Ready for Implementation

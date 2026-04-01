# PdfReaderPro - Skills Repository for Multi-Platform Implementation

## Overview

This `.skills` folder contains comprehensive documentation, patterns, and guidelines extracted from the **PdfReaderPro Android application** to enable building equivalent applications across multiple platforms:

- **Android** (Kotlin, Jetpack Compose)
- **Web** (Next.js, Laravel, React, Vue)
- **Desktop** (Rust, Electron, Tauri)

## Structure

```
.skills/
├── 00_README.md (this file)
├── CORE_ARCHITECTURE.md (Universal architecture patterns)
│
├── 01_ANDROID/
│   ├── ARCHITECTURE.md
│   ├── DESIGN_PATTERNS.md
│   ├── TECHNOLOGY_STACK.md
│   ├── DATABASE_DESIGN.md
│   ├── UI_COMPONENTS.md
│   ├── IMPLEMENTATION_GUIDE.md
│   ├── CRITICAL_DETAILS.md
│   ├── components/
│   │   ├── PDF_VIEWER.md
│   │   ├── FILE_BROWSER.md
│   │   ├── NAVIGATION.md
│   │   ├── STATE_MANAGEMENT.md
│   │   └── THEME_SYSTEM.md
│   ├── patterns/
│   │   ├── DEPENDENCY_INJECTION.md
│   │   ├── MVVM_IMPLEMENTATION.md
│   │   ├── REPOSITORY_PATTERN.md
│   │   └── REACTIVE_PROGRAMMING.md
│   └── examples/
│       ├── viewer-screen.kt
│       ├── pdf-service.kt
│       └── room-database.kt
│
├── 02_WEB/
│   ├── ARCHITECTURE.md
│   ├── TECHNOLOGY_STACK.md
│   ├── DATABASE_DESIGN.md
│   ├── FRONTEND_IMPLEMENTATION.md
│   ├── BACKEND_IMPLEMENTATION.md
│   ├── API_DESIGN.md
│   ├── IMPLEMENTATION_GUIDE.md
│   ├── components/
│   │   ├── PDF_VIEWER_WEB.md
│   │   ├── FILE_MANAGER.md
│   │   ├── STATE_MANAGEMENT.md
│   │   ├── ROUTING.md
│   │   └── AUTHENTICATION.md
│   ├── patterns/
│   │   ├── SERVICE_LAYER.md
│   │   ├── REPOSITORY_PATTERN.md
│   │   ├── HOOKS_PATTERN.md
│   │   └── MIDDLEWARE.md
│   └── examples/
│       ├── next-setup.js
│       ├── pdf-viewer-component.tsx
│       ├── backend-routes.ts
│       └── database-models.sql
│
└── 03_DESKTOP/
    ├── ARCHITECTURE.md
    ├── TECHNOLOGY_STACK.md
    ├── DATABASE_DESIGN.md
    ├── RUST_IMPLEMENTATION.md
    ├── PERFORMANCE_GUIDE.md
    ├── IMPLEMENTATION_GUIDE.md
    ├── components/
    │   ├── PDF_VIEWER_DESKTOP.md
    │   ├── FILE_SYSTEM.md
    │   ├── WINDOW_MANAGEMENT.md
    │   ├── STATE_MANAGEMENT.md
    │   └── THREADING.md
    ├── patterns/
    │   ├── ASYNC_RUNTIME.md
    │   ├── IPC_COMMUNICATION.md
    │   ├── RESOURCE_MANAGEMENT.md
    │   └── PERFORMANCE_PATTERNS.md
    └── examples/
        ├── main.rs
        ├── pdf-handler.rs
        ├── file-manager.rs
        └── database.rs
```

## Getting Started

### For Android Developers
Start with: `01_ANDROID/ARCHITECTURE.md` → `TECHNOLOGY_STACK.md` → `IMPLEMENTATION_GUIDE.md`

### For Web Developers
Start with: `02_WEB/ARCHITECTURE.md` → `TECHNOLOGY_STACK.md` → `FRONTEND_IMPLEMENTATION.md` + `BACKEND_IMPLEMENTATION.md`

### For Desktop Developers
Start with: `03_DESKTOP/ARCHITECTURE.md` → `TECHNOLOGY_STACK.md` → `RUST_IMPLEMENTATION.md`

## Core Principles (All Platforms)

### 1. **Clean Architecture**
```
Presentation Layer (UI/Screens) 
    ↓
Business Logic Layer (ViewModels/Services)
    ↓
Domain Layer (Models/Interfaces)
    ↓
Data Layer (Repositories/Database)
```

### 2. **Reactive Programming**
- Observable/Reactive data flows
- Automatic UI updates on state changes
- Decoupled state management

### 3. **Dependency Injection**
- Service locator or DI container
- Constructor injection for testability
- Singleton pattern for shared services

### 4. **Repository Pattern**
- Abstract data sources behind interfaces
- Enable testing with mock repositories
- Single source of truth for data

### 5. **Design Patterns Used**
- **MVVM** for UI state management
- **Repository** for data abstraction
- **Factory** for object creation
- **Strategy** for varying algorithms
- **Observer** for reactive updates
- **State Machine** for complex flows

## Feature Set (All Platforms)

### Core Features
- ✅ PDF viewing with smooth zoom/pan
- ✅ 12 PDF manipulation tools (merge, split, compress, etc.)
- ✅ File browser with search/sort
- ✅ Favorites and recent files tracking
- ✅ Full-text search in PDFs
- ✅ Bookmarks and table of contents
- ✅ Password protection for PDFs
- ✅ Multiple themes (light/dark/AMOLED)
- ✅ 100% offline functionality
- ✅ No ads, no tracking

### Platform-Specific Features
- **Android**: Material 3, dynamic colors, scoped storage
- **Web**: Responsive design, browser storage, sync across devices
- **Desktop**: Multi-window, system integration, local file access

## Technology Stack Summary

| Aspect | Android | Web | Desktop |
|--------|---------|-----|---------|
| **Language** | Kotlin | TypeScript/JavaScript | Rust |
| **UI Framework** | Jetpack Compose | React/Vue/Next.js | Tauri/Egui/Leptos |
| **State Mgmt** | StateFlow/Flow | Redux/Zustand/Pinia | Tauri State/Actor Model |
| **Database** | Room (SQLite) | PostgreSQL/MySQL | SQLite/Rust SQL libs |
| **API** | REST/Local | REST/GraphQL | IPC/Local API |
| **PDF Handling** | Mozilla PDF.js | pdfjs-dist / pdf-lib | pdfium-render / mupdf |

## Implementation Priority

1. **Database Schema** (same across all platforms)
2. **Domain Models** (core business logic)
3. **Repository Interfaces** (data abstraction)
4. **Data Layer** (database + file I/O)
5. **Business Logic** (services, use cases)
6. **UI Components** (screens/pages)
7. **Navigation** (routing system)
8. **PDF Handling** (viewer + processing)
9. **Advanced Features** (search, tools)
10. **Polish** (theming, animations)

## Notes

- All platforms share the **same database schema** and **domain models**
- **Business logic is platform-agnostic** and can be shared
- **UI implementations vary** per platform but follow same patterns
- **PDF rendering approaches differ** due to platform capabilities
- **File I/O approaches differ** due to OS-level constraints

## Maintenance

This skills repository should be updated whenever:
- Architecture changes significantly
- New features are added to Android version
- Design patterns are refined
- Technology stack is upgraded

---

**Generated from**: PdfReaderPro v2.1.3
**Last Updated**: 2026-03-25

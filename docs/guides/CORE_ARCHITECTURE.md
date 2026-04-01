# Core Architecture - Universal Patterns

This document describes the **universal architectural principles** used in PdfReaderPro that apply across all platforms (Android, Web, Desktop).

## Architecture Overview

### Layered Architecture

```
┌─────────────────────────────────────────────┐
│        PRESENTATION LAYER (UI)              │
│  ┌──────────────────────────────────────┐   │
│  │  Screens/Pages/Views                 │   │
│  │  • Home                               │   │
│  │  • PDFReader                          │   │
│  │  • ToolsScreen                        │   │
│  │  • FileBrowser                        │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│      BUSINESS LOGIC LAYER (State Mgmt)      │
│  ┌──────────────────────────────────────┐   │
│  │  ViewModels/Services                 │   │
│  │  • HomeViewModel                      │   │
│  │  • ReaderViewModel                    │   │
│  │  • ToolsViewModel                     │   │
│  │  • State Management (StateFlow/etc)   │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│         DOMAIN LAYER (Models & Rules)       │
│  ┌──────────────────────────────────────┐   │
│  │  Domain Models                        │   │
│  │  • PdfFile                            │   │
│  │  • RecentFile                         │   │
│  │  • Bookmark                           │   │
│  │  • Repository Interfaces (Contracts)  │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│          DATA LAYER (Repositories)          │
│  ┌──────────────────────────────────────┐   │
│  │  Repository Implementations           │   │
│  │  • PdfFileRepository                  │   │
│  │  • RecentRepository                   │   │
│  │  • Database (SQLite)                  │   │
│  │  • File System Operations             │   │
│  │  • Preferences/Settings               │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

### Data Flow Pattern

```
User Action (Button Click, File Selection, etc.)
    ↓
ViewModel/Service Method Called
    ↓
Calls Repository Interface
    ↓
Repository Implementation Executes Logic
    ├─ Queries Database
    ├─ File I/O Operations
    └─ Returns Result
    ↓
Result flows back as Observable/Reactive Stream
    ↓
ViewModel collects data
    ↓
State is updated (StateFlow/Observable)
    ↓
UI re-renders based on new state
```

### Example: Opening a PDF File

```
User clicks file in FileBrowser
    ↓
FileBrowserViewModel.openFile(filePath)
    ↓
pdfRepository.getPdfMetadata(filePath)
    ↓
Database query → File I/O → Extract metadata
    ↓
Returns Flow<PdfFile>
    ↓
ViewModel collects → Updates currentPdf state
    ↓
ReaderScreen observes currentPdf
    ↓
PDF Viewer component re-renders with new PDF
```

## Core Architectural Principles

### 1. Dependency Inversion
**Rule**: High-level modules don't depend on low-level modules. Both depend on abstractions.

**Bad** (Tightly Coupled):
```
ViewModel directly uses DatabaseService
ViewModel directly creates Repository instances
```

**Good** (DI + Interface):
```
interface PdfRepository {
    suspend fun getPdfs(): Flow<List<PdfFile>>
}

class ReaderViewModel(
    private val pdfRepository: PdfRepository  // Injected
)
```

### 2. Single Responsibility
Each component has ONE reason to change:
- **ViewModel**: Only manages state and coordinates business logic
- **Repository**: Only handles data operations
- **Database**: Only stores/retrieves data
- **UI Component**: Only renders UI based on state

### 3. Open/Closed Principle
Classes should be open for extension, closed for modification:
```
abstract class PdfTool {
    abstract fun execute(pdfPath: String): Result
}

class MergePdfTool : PdfTool() { /* ... */ }
class SplitPdfTool : PdfTool() { /* ... */ }
class CompressPdfTool : PdfTool() { /* ... */ }
```

### 4. Interface Segregation
Don't force classes to implement interfaces they don't use:
```
// Good: Specific interfaces
interface PdfViewer {
    fun loadPdf(uri: String)
    fun zoomIn()
    fun zoomOut()
}

interface PdfProcessor {
    fun mergePdfs(files: List<String>): Result
    fun splitPdf(file: String, pages: List<Int>): Result
}

// Bad: Generic interface forcing unused methods
interface PdfManager {
    fun loadPdf(uri: String)
    fun zoomIn()
    fun mergePdfs(files: List<String>): Result
    fun splitPdf(file: String, pages: List<Int>): Result
    // ... more unrelated methods
}
```

## State Management Pattern

All platforms implement **reactive state management**:

```
State = Observable/Reactive<T>

User Action → ViewModel.method() 
    → Emit new State 
    → UI observes State 
    → UI re-renders
```

### State Flow Characteristics
1. **Hot Streams**: Always emit current value to new subscribers
2. **Single Source of Truth**: One ViewModel owns state for a screen
3. **Immutable**: State objects never change (create new instances)
4. **Reactive**: Changes automatically propagate to UI

### State Example
```
data class ReaderState(
    val currentPdfPath: String? = null,
    val currentPage: Int = 1,
    val totalPages: Int = 0,
    val isLoading: Boolean = false,
    val zoomLevel: Float = 1.0f,
    val bookmarks: List<Bookmark> = emptyList(),
    val error: String? = null
)

private val _state = MutableStateFlow(ReaderState())
val state: StateFlow<ReaderState> = _state.asStateFlow()
```

## Repository Pattern Implementation

### Interface (Domain Layer)
```
interface PdfRepository {
    suspend fun getPdfFile(path: String): Result<PdfFile>
    fun getAllPdfs(): Flow<List<PdfFile>>
    suspend fun savePdfMetadata(pdf: PdfFile): Result<Unit>
    suspend fun deletePdf(path: String): Result<Unit>
}
```

### Implementation (Data Layer)
```
class PdfRepositoryImpl(
    private val pdfDatabase: PdfDatabase,
    private val fileSystem: FileSystem,
    private val pdfProcessor: PdfProcessor
) : PdfRepository {
    
    override suspend fun getPdfFile(path: String): Result<PdfFile> {
        return try {
            val file = File(path)
            val metadata = pdfProcessor.extractMetadata(file)
            val dbEntry = pdfDatabase.pdfDao.getPdfByPath(path)
            
            Result.success(PdfFile(
                path = path,
                name = file.name,
                size = file.length(),
                pages = metadata.pageCount,
                // ...
            ))
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
    
    override fun getAllPdfs(): Flow<List<PdfFile>> {
        return pdfDatabase.pdfDao.getAllPdfs()
            .map { entities -> entities.map { it.toDomain() } }
    }
}
```

## Dependency Injection Pattern

### Pattern: Service Locator / DI Container

All platforms implement a **service locator** for dependency injection:

**Android (Koin)**:
```kotlin
val appModule = module {
    single { PdfDatabase.getInstance(androidContext()) }
    single { PdfRepositoryImpl(get(), get(), get()) }
    viewModel { ReaderViewModel(get()) }
}
```

**Web (Next.js Context/Provider)**:
```typescript
export const AppContext = createContext<AppServices | null>(null);

export function AppProvider({ children }) {
    const services = {
        pdfRepository: new PdfRepository(),
        readerService: new ReaderService(),
    };
    return (
        <AppContext.Provider value={services}>
            {children}
        </AppContext.Provider>
    );
}
```

**Desktop (Rust)**:
```rust
struct AppServices {
    pdf_repository: Arc<dyn PdfRepository>,
    reader_service: Arc<dyn ReaderService>,
}

impl AppServices {
    fn new() -> Self {
        Self {
            pdf_repository: Arc::new(PdfRepositoryImpl::new()),
            reader_service: Arc::new(ReaderServiceImpl::new()),
        }
    }
}
```

## Feature Modules

The app is organized by **feature/domain**:

```
features/
├── pdf_viewer/
│   ├── domain/
│   │   └── models (PdfFile, Bookmark, etc.)
│   ├── data/
│   │   └── repositories, database
│   └── presentation/
│       └── screen, components, viewmodel
│
├── file_browser/
│   ├── domain/
│   ├── data/
│   └── presentation/
│
├── tools/
│   ├── domain/
│   ├── data/
│   └── presentation/
│
└── search/
    ├── domain/
    ├── data/
    └── presentation/
```

Each feature is **self-contained** with its own layers, making them independently testable and reusable.

## Error Handling Strategy

### Pattern: Result<T> Type

All operations return Result types for safe error handling:

```
Result.success(value)        // Operation succeeded
Result.failure(exception)    // Operation failed with error
```

### Propagation
```
Repository Layer (handles IO errors) 
    → ViewModel (catches, shows error UI) 
    → View/Screen (displays error message)
```

### Example
```
suspend fun openPdf(path: String) {
    _state.update { it.copy(isLoading = true, error = null) }
    
    pdfRepository.getPdfFile(path)
        .onSuccess { pdfFile ->
            _state.update { it.copy(
                currentPdf = pdfFile,
                isLoading = false
            )}
        }
        .onFailure { error ->
            _state.update { it.copy(
                error = error.message,
                isLoading = false
            )}
        }
}
```

## Database Schema (Universal)

Same schema across all platforms:

### Tables
1. **PDFs** - Core PDF files
2. **Recent Files** - Recently accessed PDFs
3. **Favorites** - Bookmarked/starred PDFs  
4. **Bookmarks** - Page bookmarks within PDFs
5. **Annotations** - User annotations/notes
6. **Preferences** - App settings

See: `02_DATABASE_SCHEMA.md`

## Navigation Pattern

### Type-Safe Navigation

All platforms implement **type-safe, serializable navigation**:

```
// Define routes as sealed classes/enums
sealed class Route {
    object Home : Route()
    data class Reader(val pdfPath: String) : Route()
    data class Tools(val selectedTool: String? = null) : Route()
    object Settings : Route()
}

// Navigate
navController.navigate(Route.Reader(pdfPath = "/sdcard/file.pdf"))

// Handle navigation in screen
when (route) {
    is Route.Reader -> ReaderScreen(path = route.pdfPath)
    is Route.Tools -> ToolsScreen(selectedTool = route.selectedTool)
    // ...
}
```

## Testing Strategy

All layers support testing:

```
Domain Layer         → Test business logic (no mocks needed)
Repository Layer     → Test with mock databases
ViewModel Layer      → Test with mock repositories
UI Layer            → Test with snapshots/UI testing
```

---

**Next**: Read platform-specific architecture documents:
- `01_ANDROID/ARCHITECTURE.md`
- `02_WEB/ARCHITECTURE.md`
- `03_DESKTOP/ARCHITECTURE.md`

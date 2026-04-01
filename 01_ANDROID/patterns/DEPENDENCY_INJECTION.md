# Android - Dependency Injection with Koin

## Overview

PdfReaderPro utiliza **Koin** como service locator para manejar la inyección de dependencias. Es un framework ligero de DI sin reflexión, ideal para aplicaciones Android.

## Architecture

```
Koin Module Definitions
    ↓
Application onCreate()
    ↓
koinViewModel() in Composables
    ↓
Injected Services & Repositories
```

## Setup

### 1. Add Dependency (build.gradle.kts)

```kotlin
dependencies {
    implementation("io.insert-koin:koin-android:3.5.3")
    implementation("io.insert-koin:koin-androidx-compose:3.5.3")
}
```

### 2. Define Modules

```kotlin
// di/DataModule.kt
val dataModule = module {
    single {
        Room.databaseBuilder(
            androidContext(),
            PdfDatabase::class.java,
            "pdf_reader.db"
        ).build()
    }
    
    single { get<PdfDatabase>().recentDao }
    single { get<PdfDatabase>().favoriteDao }
    single { get<PdfDatabase>().bookmarkDao }
    
    single { PreferencesManager(androidContext()) }
}

// di/RepositoryModule.kt
val repositoryModule = module {
    single<RecentRepository> { 
        RecentRepositoryImpl(get()) 
    }
    single<FavoriteRepository> { 
        FavoriteRepositoryImpl(get()) 
    }
    single<BookmarkRepository> { 
        BookmarkRepositoryImpl(get()) 
    }
}

// di/ViewModelModule.kt
val viewModelModule = module {
    viewModel { HomeViewModel(get(), get(), get()) }
    viewModel { (pdfPath: String) -> 
        ReaderViewModel(get(), get(), get(), get(), pdfPath) 
    }
    viewModel { ToolsViewModel(get()) }
}
```

### 3. Initialize in Application Class

```kotlin
class PdfReaderApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@PdfReaderApplication)
            modules(dataModule, repositoryModule, viewModelModule)
        }
    }
}
```

### 4. Declare in AndroidManifest.xml

```xml
<application
    android:name=".appClasses.PdfReaderApplication"
    ...>
</application>
```

## Usage

### In ViewModels

```kotlin
class HomeViewModel(
    private val pdfRepository: PdfRepository,  // Auto-injected
    private val recentRepository: RecentRepository,
    private val favoriteRepository: FavoriteRepository
) : ViewModel() {
    // ViewModel logic
}
```

### In Compose Screens

```kotlin
@Composable
fun HomeScreen(navController: NavController) {
    val viewModel: HomeViewModel = koinViewModel()  // Auto-injected
    val state by viewModel.state.collectAsState()
    
    // Use viewModel...
}
```

### Named Instances

```kotlin
// Define named instance
val dataModule = module {
    single(named("primary")) { 
        PdfRepositoryImpl(get()) 
    }
    single(named("backup")) { 
        PdfRepositoryBackupImpl(get()) 
    }
}

// Inject by name
class MyViewModel(
    @Named("primary") val primary: PdfRepository,
    @Named("backup") val backup: PdfRepository
) : ViewModel()
```

## Best Practices

### 1. Use Interfaces

```kotlin
// Good
val repositoryModule = module {
    single<PdfRepository> { PdfRepositoryImpl(get()) }
}

// Bad
val repositoryModule = module {
    single { PdfRepositoryImpl(get()) }
}
```

### 2. Separate Modules

```kotlin
// Good: Separate concerns
val dataModule = module { /* Database */ }
val repositoryModule = module { /* Repositories */ }
val viewModelModule = module { /* ViewModels */ }

// Use in app
startKoin {
    modules(dataModule, repositoryModule, viewModelModule)
}

// Bad: All in one module
val appModule = module { /* Everything */ }
```

### 3. Scoping

```kotlin
// Singleton (shared across app)
single { DatabaseService() }

// Factory (new instance each time)
factory { SomeService() }

// Scoped (created/destroyed with scope)
scoped { ScopedService() }
```

## Testing

```kotlin
@RunWith(AndroidJUnit4::class)
class KoinTestRule {
    @get:Rule
    val koinTestRule = KoinTestRule.create {
        modules(testModule)
    }
    
    private val testModule = module {
        single { 
            mockk<PdfRepository>() 
        }
    }
}
```

## Common Patterns

### Lazy Loading

```kotlin
val dataModule = module {
    single(createdAtStart = false) { 
        ExpensiveService()  // Created on first access
    }
}
```

### Fallback Instances

```kotlin
val repositoryModule = module {
    single<DataRepository> { 
        PrimaryRepository(get()) 
    }
    
    single<DataRepository>(qualifier = named("fallback")) { 
        FallbackRepository()
    }
}
```

## Related

- ARCHITECTURE.md - Overall app architecture
- examples/dependency-injection.kt - Full example
- patterns/MVVM_IMPLEMENTATION.md - MVVM with Koin

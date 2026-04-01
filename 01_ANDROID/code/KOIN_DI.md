# Koin Dependency Injection - PdfReaderPro

## Koin Modules

### 1. DatabaseModule
```kotlin
val databaseModule = module {
    single {
        Room.databaseBuilder(androidContext(), PdfDatabase::class.java, "pdf_reader_db")
            .addMigrations(*PdfDatabase.migrations)
            .fallbackToDestructiveMigrationOnDowngrade(dropAllTables = true)
            .build()
    }
    
    single { get<PdfDatabase>().recentDao() }
    single { get<PdfDatabase>().favoriteDao() }
    single { get<PdfDatabase>().bookmarkDao() }
    single { get<PdfDatabase>().annotationDao() }
}
```

### 2. ViewModelModule
```kotlin
val viewModelModule = module {
    viewModelOf(::HomeViewModel)
    viewModelOf(::FolderDetailViewModel)
    viewModelOf(::SearchViewModel)
    viewModelOf(::SettingsViewModel)
    viewModelOf(::OnboardingViewModel)
    viewModel { params -> ReaderViewModel(get(), get(), get(), get(), androidContext(), params.get()) }
    viewModel { MergeViewModel(get(), androidContext()) }
    viewModel { SplitViewModel(get(), androidContext()) }
    // ... 10+ PDF tool ViewModels
}
```

### 3. DataStoreModule
```kotlin
val dataStoreModule = module {
    single { androidContext().dataStore }
}
```

### 4. RepositoryModule
```kotlin
val repositoryModule = module {
    single { PdfRepository(get(), get(), get(), get()) }
    single { SettingsRepository(get()) }
}
```

### 5. NetworkModule
```kotlin
val networkModule = module {
    single {
        HttpClient(Android) {
            install(ContentNegotiation) {
                json(Json { ignoreUnknownKeys = true })
            }
        }
    }
    single { GitHubApiService(get()) }
}
```

## App Initialization

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        startKoin {
            androidContext(this@MyApplication)
            modules(
                databaseModule,
                dataStoreModule,
                repositoryModule,
                networkModule,
                viewModelModule
            )
        }
        
        if (BuildConfig.ENABLE_LOGGING) {
            Timber.plant(Timber.DebugTree())
        }
    }
}
```

## 🌐 Web Equivalent (React Context/Zustand)

```typescript
// lib/stores/useAppStore.ts
import create from 'zustand';

export const useAppStore = create((set) => ({
  recentPdfs: [],
  favorites: [],
  bookmarks: {},
  addRecent: (pdf) => set((state) => ({ 
    recentPdfs: [pdf, ...state.recentPdfs] 
  })),
  toggleFavorite: (pdfPath) => set((state) => ({
    favorites: state.favorites.includes(pdfPath)
      ? state.favorites.filter(p => p !== pdfPath)
      : [...state.favorites, pdfPath]
  }))
}));

// app/providers.tsx
export function Providers({ children }) {
  return (
    <QueryClientProvider client={queryClient}>
      <ThemeProvider>
        {children}
      </ThemeProvider>
    </QueryClientProvider>
  );
}
```

## 🖥️ Desktop Equivalent (Tauri State)

```rust
// src-tauri/src/state.rs
use tauri::State;
use std::sync::Mutex;

pub struct AppState {
    pub db_pool: Mutex<SqlitePool>,
    pub settings: Mutex<Settings>,
}

#[tauri::command]
async fn get_recent_pdfs(state: State<'_, AppState>) -> Result<Vec<Recent>, String> {
    let pool = state.db_pool.lock().unwrap();
    let recents = sqlx::query_as!(Recent, "SELECT * FROM recent ORDER BY last_opened DESC")
        .fetch_all(&*pool)
        .await
        .map_err(|e| e.to_string())?;
    Ok(recents)
}

// src-tauri/src/main.rs
fn main() {
    let app_state = AppState {
        db_pool: Mutex::new(init_db().await.unwrap()),
        settings: Mutex::new(Settings::load()),
    };
    
    tauri::Builder::default()
        .manage(app_state)
        .invoke_handler(tauri::generate_handler![get_recent_pdfs])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

## Usage in Compose

```kotlin
@Composable
fun HomeScreen(viewModel: HomeViewModel = koinViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    // ...
}

// With parameters
@Composable
fun ReaderScreen(pdfPath: String) {
    val viewModel = koinViewModel<ReaderViewModel>(
        parameters = { parametersOf(pdfPath) }
    )
}
```

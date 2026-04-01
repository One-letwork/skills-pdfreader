# Android Implementation - Complete Architecture Guide

## Quick Reference

| Aspect | Technology | Version |
|--------|------------|---------|
| **Language** | Kotlin | 2.3.10 |
| **Min API** | Android 7.0 | API 24 |
| **Target API** | Android 16 | API 36 |
| **UI Framework** | Jetpack Compose | 2026.02.01 |
| **Architecture** | MVVM + Clean | Latest |
| **DI** | Koin | 4.1.1 |
| **Database** | Room | 2.8.4 |
| **PDF Rendering** | Mozilla PDF.js | Custom |
| **PDF Processing** | iText 7 Core | 9.5.0 |
| **State Management** | Kotlin Coroutines + StateFlow | 1.10.2 |

## Project Structure

```
PdfReaderPro/
├── app/src/main/
│   ├── java/com/rejowan/pdfreaderpro/
│   │   ├── appClasses/
│   │   │   ├── PdfReaderApplication.kt       # App initialization
│   │   │   └── DependencyInjection.kt       # Koin modules
│   │   │
│   │   ├── data/
│   │   │   ├── local/
│   │   │   │   ├── database/
│   │   │   │   │   ├── PdfDatabase.kt       # Room database
│   │   │   │   │   ├── dao/
│   │   │   │   │   │   ├── RecentDao.kt
│   │   │   │   │   │   ├── FavoriteDao.kt
│   │   │   │   │   │   ├── BookmarkDao.kt
│   │   │   │   │   │   └── AnnotationDao.kt
│   │   │   │   │   └── entity/
│   │   │   │   │       ├── RecentFileEntity.kt
│   │   │   │   │       ├── FavoriteFileEntity.kt
│   │   │   │   │       ├── BookmarkEntity.kt
│   │   │   │   │       └── AnnotationEntity.kt
│   │   │   │   └── preferences/
│   │   │   │       └── PreferencesManager.kt # DataStore
│   │   │   │
│   │   │   └── repository/
│   │   │       ├── PdfFileRepositoryImpl.kt
│   │   │       ├── RecentRepositoryImpl.kt
│   │   │       ├── FavoriteRepositoryImpl.kt
│   │   │       ├── BookmarkRepositoryImpl.kt
│   │   │       ├── AnnotationRepositoryImpl.kt
│   │   │       └── PreferencesRepositoryImpl.kt
│   │   │
│   │   ├── domain/
│   │   │   ├── model/
│   │   │   │   ├── PdfFile.kt
│   │   │   │   ├── RecentFile.kt
│   │   │   │   ├── FavoriteFile.kt
│   │   │   │   ├── Bookmark.kt
│   │   │   │   ├── Annotation.kt
│   │   │   │   ├── AppPreferences.kt
│   │   │   │   └── SearchResult.kt
│   │   │   │
│   │   │   └── repository/
│   │   │       ├── PdfRepository.kt (interface)
│   │   │       ├── RecentRepository.kt (interface)
│   │   │       └── ...more interfaces
│   │   │
│   │   ├── presentation/
│   │   │   ├── screens/
│   │   │   │   ├── home/
│   │   │   │   │   ├── HomeScreen.kt
│   │   │   │   │   └── HomeViewModel.kt
│   │   │   │   ├── reader/
│   │   │   │   │   ├── ReaderScreen.kt
│   │   │   │   │   └── ReaderViewModel.kt
│   │   │   │   ├── tools/
│   │   │   │   │   ├── ToolsScreen.kt
│   │   │   │   │   └── ToolsViewModel.kt
│   │   │   │   ├── filebrowser/
│   │   │   │   │   ├── FileBrowserScreen.kt
│   │   │   │   │   └── FileBrowserViewModel.kt
│   │   │   │   └── settings/
│   │   │   │       ├── SettingsScreen.kt
│   │   │   │       └── SettingsViewModel.kt
│   │   │   │
│   │   │   ├── components/
│   │   │   │   ├── PdfViewerComponent.kt
│   │   │   │   ├── NavigationBar.kt
│   │   │   │   ├── FileListItem.kt
│   │   │   │   ├── ToolCard.kt
│   │   │   │   └── ...more components
│   │   │   │
│   │   │   ├── navigation/
│   │   │   │   ├── NavGraph.kt
│   │   │   │   ├── Routes.kt
│   │   │   │   └── NavigationController.kt
│   │   │   │
│   │   │   └── theme/
│   │   │       ├── Color.kt
│   │   │       ├── Typography.kt
│   │   │       ├── Shape.kt
│   │   │       └── Theme.kt
│   │   │
│   │   ├── util/
│   │   │   ├── FileOperations.kt
│   │   │   ├── PdfProcessor.kt
│   │   │   ├── Constants.kt
│   │   │   ├── Extensions.kt
│   │   │   ├── Logger.kt
│   │   │   └── ErrorHandler.kt
│   │   │
│   │   └── MainActivity.kt
│   │
│   ├── res/
│   │   ├── values/
│   │   │   ├── colors.xml
│   │   │   ├── strings.xml
│   │   │   ├── dimens.xml
│   │   │   └── themes.xml
│   │   ├── drawable/
│   │   ├── mipmap/ (app icons)
│   │   └── font/ (custom fonts)
│   │
│   └── assets/
│       └── pdf.js/ (Mozilla PDF.js library)
│
├── build.gradle.kts
├── proguard-rules.pro
│
└── src/test/ & src/androidTest/
    ├── RepositoryTests.kt
    ├── ViewModelTests.kt
    ├── DatabaseTests.kt
    └── UITests.kt
```

## Architecture Layers (Detailed)

### Layer 1: Data Layer (`data/`)

**Responsibility**: Manage all data operations (database, file I/O, preferences)

#### Database (Room)
```kotlin
@Database(
    entities = [
        RecentFileEntity::class,
        FavoriteFileEntity::class,
        BookmarkEntity::class,
        AnnotationEntity::class
    ],
    version = 1
)
abstract class PdfDatabase : RoomDatabase() {
    abstract val recentDao: RecentDao
    abstract val favoriteDao: FavoriteDao
    abstract val bookmarkDao: BookmarkDao
    abstract val annotationDao: AnnotationDao
    
    companion object {
        fun getInstance(context: Context): PdfDatabase {
            return Room.databaseBuilder(
                context,
                PdfDatabase::class.java,
                "pdf_reader_db"
            ).build()
        }
    }
}
```

#### Repositories
```kotlin
// Interface (Domain Layer)
interface RecentRepository {
    fun getRecentFiles(): Flow<List<RecentFile>>
    suspend fun addRecentFile(file: RecentFile)
    suspend fun removeRecentFile(path: String)
    suspend fun updateProgress(path: String, currentPage: Int, totalPages: Int)
}

// Implementation (Data Layer)
class RecentRepositoryImpl(
    private val recentDao: RecentDao
) : RecentRepository {
    override fun getRecentFiles(): Flow<List<RecentFile>> {
        return recentDao.getAll()
            .map { entities -> entities.map { it.toDomain() } }
    }
    
    override suspend fun addRecentFile(file: RecentFile) {
        recentDao.insert(file.toEntity())
    }
    
    override suspend fun updateProgress(path: String, currentPage: Int, totalPages: Int) {
        recentDao.updateProgress(path, currentPage, totalPages)
    }
}
```

#### Preferences (DataStore)
```kotlin
class PreferencesManager(context: Context) {
    private val dataStore = PreferenceDataStoreFactory.create(
        corruptionHandler = ReplaceFileCorruptionHandler(
            produceNewData = { AppPreferences() }
        ),
        migrations = listOf(),
        scope = CoroutineScope(Dispatchers.IO + Job()),
        produceFile = { context.preferencesDataStoreFile("app_preferences") }
    )
    
    val preferences: Flow<AppPreferences> = dataStore.data
        .map { preferences ->
            AppPreferences(
                themeMode = preferences[THEME_MODE] ?: ThemeMode.SYSTEM,
                isDarkMode = preferences[IS_DARK_MODE] ?: false,
                hasCompletedOnboarding = preferences[HAS_COMPLETED_ONBOARDING] ?: false
            )
        }
}
```

### Layer 2: Domain Layer (`domain/`)

**Responsibility**: Define business models and repository interfaces (no Android dependencies)

```kotlin
// Models
data class PdfFile(
    val path: String,
    val name: String,
    val size: Long,
    val pages: Int,
    val createdDate: Long,
    val modifiedDate: Long,
    val isFavorite: Boolean = false
)

data class RecentFile(
    val path: String,
    val name: String,
    val currentPage: Int = 1,
    val totalPages: Int = 0,
    val lastAccessDate: Long = System.currentTimeMillis()
)

data class Bookmark(
    val id: String,
    val pdfPath: String,
    val pageNumber: Int,
    val createdDate: Long = System.currentTimeMillis(),
    val title: String? = null
)

// Repository Interfaces
interface PdfRepository {
    fun getAllPdfs(): Flow<List<PdfFile>>
    suspend fun getPdfFile(path: String): Result<PdfFile>
    suspend fun searchPdfs(query: String): Flow<List<SearchResult>>
    suspend fun deletePdf(path: String): Result<Unit>
}

interface BookmarkRepository {
    fun getBookmarks(pdfPath: String): Flow<List<Bookmark>>
    suspend fun addBookmark(bookmark: Bookmark)
    suspend fun removeBookmark(id: String)
    suspend fun updateBookmark(bookmark: Bookmark)
}
```

### Layer 3: Business Logic Layer (ViewModels)

**Responsibility**: Manage UI state and coordinate between repositories

```kotlin
class ReaderViewModel(
    private val pdfRepository: PdfRepository,
    private val bookmarkRepository: BookmarkRepository,
    private val annotationRepository: AnnotationRepository,
    private val preferencesRepository: PreferencesRepository,
    savedStateHandle: SavedStateHandle
) : ViewModel() {
    
    private val pdfPath: String = savedStateHandle["pdfPath"] ?: ""
    
    // State
    data class ReaderState(
        val pdfPath: String = "",
        val currentPage: Int = 1,
        val totalPages: Int = 0,
        val zoomLevel: Float = 1.0f,
        val isLoading: Boolean = false,
        val bookmarks: List<Bookmark> = emptyList(),
        val error: String? = null,
        val isDarkMode: Boolean = false
    )
    
    private val _state = MutableStateFlow(ReaderState(pdfPath = pdfPath))
    val state: StateFlow<ReaderState> = _state.asStateFlow()
    
    // Events
    sealed class Event {
        data class ShowError(val message: String) : Event()
        data class NavigateToPage(val page: Int) : Event()
        object ClosePdf : Event()
    }
    
    private val _events = Channel<Event>()
    val events: Flow<Event> = _events.receiveAsFlow()
    
    init {
        loadPdf()
        observeBookmarks()
        observePreferences()
    }
    
    private fun loadPdf() {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true) }
            
            pdfRepository.getPdfFile(pdfPath)
                .onSuccess { pdfFile ->
                    _state.update { it.copy(
                        totalPages = pdfFile.pages,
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
    }
    
    fun goToPage(pageNumber: Int) {
        if (pageNumber in 1.._state.value.totalPages) {
            _state.update { it.copy(currentPage = pageNumber) }
            
            viewModelScope.launch {
                _events.send(Event.NavigateToPage(pageNumber))
            }
        }
    }
    
    fun addBookmark(pageNumber: Int, title: String? = null) {
        viewModelScope.launch {
            val bookmark = Bookmark(
                id = UUID.randomUUID().toString(),
                pdfPath = pdfPath,
                pageNumber = pageNumber,
                title = title
            )
            bookmarkRepository.addBookmark(bookmark)
        }
    }
    
    private fun observeBookmarks() {
        viewModelScope.launch {
            bookmarkRepository.getBookmarks(pdfPath)
                .collect { bookmarks ->
                    _state.update { it.copy(bookmarks = bookmarks) }
                }
        }
    }
}
```

### Layer 4: Presentation Layer (UI - Compose)

**Responsibility**: Render UI based on state, handle user interactions

```kotlin
@Composable
fun ReaderScreen(
    navController: NavController,
    pdfPath: String
) {
    val viewModel: ReaderViewModel = koinViewModel()
    val state by viewModel.state.collectAsState()
    val events = viewModel.events.collectAsFlow()
    
    LaunchedEffect(Unit) {
        events.collect { event ->
            when (event) {
                is ReaderViewModel.Event.ShowError -> {
                    // Show error snackbar
                }
                is ReaderViewModel.Event.NavigateToPage -> {
                    // Update viewer to show page
                }
                ReaderViewModel.Event.ClosePdf -> {
                    navController.popBackStack()
                }
            }
        }
    }
    
    Scaffold(
        topBar = { ReaderTopBar(title = state.pdfPath) },
        bottomBar = { ReaderBottomBar(
            currentPage = state.currentPage,
            totalPages = state.totalPages,
            onPageChanged = { viewModel.goToPage(it) }
        )}
    ) { paddingValues ->
        Column(modifier = Modifier.padding(paddingValues)) {
            if (state.isLoading) {
                CircularProgressIndicator()
            } else {
                PdfViewerComponent(
                    pdfPath = state.pdfPath,
                    currentPage = state.currentPage,
                    zoomLevel = state.zoomLevel,
                    bookmarks = state.bookmarks,
                    onBookmarkClick = { viewModel.addBookmark(it) }
                )
            }
            
            state.error?.let {
                ErrorMessage(it)
            }
        }
    }
}
```

## Dependency Injection (Koin)

```kotlin
// In appClasses/DependencyInjection.kt

val dataModule = module {
    single {
        Room.databaseBuilder(
            androidContext(),
            PdfDatabase::class.java,
            "pdf_reader_db"
        ).build()
    }
    
    single { get<PdfDatabase>().recentDao }
    single { get<PdfDatabase>().favoriteDao }
    single { get<PdfDatabase>().bookmarkDao }
    single { get<PdfDatabase>().annotationDao }
    
    single { PreferencesManager(androidContext()) }
}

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
    // ... more repositories
}

val viewModelModule = module {
    viewModel { HomeViewModel(get(), get(), get()) }
    viewModel { (pdfPath: String) -> 
        ReaderViewModel(get(), get(), get(), get(), pdfPath)
    }
    viewModel { ToolsViewModel(get()) }
    // ... more viewmodels
}

// In PdfReaderApplication.kt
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

## Key Implementation Details

### 1. Intent Handling (Opening PDFs)
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        val splashScreen = installSplashScreen()
        super.onCreate(savedInstanceState)
        
        splashScreen.setKeepOnScreenCondition { !isReady }
        
        lifecycleScope.launch {
            val intentPdfPath = handleIncomingIntent(intent)
            // Navigate to Reader screen with intent PDF
        }
        
        setContent {
            PdfReaderProApp()
        }
    }
    
    private suspend fun handleIncomingIntent(intent: Intent?): String? {
        val uri: Uri? = when (intent?.action) {
            Intent.ACTION_VIEW -> intent.data
            Intent.ACTION_SEND -> intent.getParcelableExtra(Intent.EXTRA_STREAM)
            else -> null
        }
        
        return uri?.let { FileOperations.resolveUriToPath(this, it) }
    }
}
```

### 2. Scoped Storage (File Access)
```kotlin
// Check if has MANAGE_EXTERNAL_STORAGE permission
private fun hasStoragePermission(): Boolean {
    return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
        Environment.isExternalStorageManager()
    } else {
        ContextCompat.checkSelfPermission(
            this,
            Manifest.permission.READ_EXTERNAL_STORAGE
        ) == PackageManager.PERMISSION_GRANTED
    }
}

// Request in onboarding if needed
if (!hasStoragePermission()) {
    val intent = Intent(Settings.ACTION_MANAGE_APP_ALL_FILES_ACCESS_PERMISSION)
    startActivity(intent)
}

// File access works after permission granted
File("/sdcard/Documents/file.pdf").exists()
```

### 3. PDF.js WebView Integration
```kotlin
class PdfViewerComponent(
    pdfPath: String,
    modifier: Modifier = Modifier
) {
    AndroidView(
        factory = { context ->
            WebView(context).apply {
                webViewClient = PdfWebViewClient()
                webChromeClient = PdfWebChromeClient()
                
                settings.apply {
                    javaScriptEnabled = true
                    domStorageEnabled = true
                    mixedContentMode = WebSettings.MIXED_CONTENT_ALWAYS_ALLOW
                }
                
                // Load PDF.js viewer with PDF path
                loadUrl("file:///android_asset/pdf.js/viewer.html?file=${pdfPath}")
            }
        }
    )
}

private class PdfWebViewClient : WebViewClient() {
    override fun shouldInterceptRequest(
        view: WebView?,
        request: WebResourceRequest
    ): WebResourceResponse? {
        // Intercept PDF requests, load from file system
        return resourceLoaders
            .firstOrNull { it.canHandle(request.url) }
            ?.shouldInterceptRequest(request.url)
    }
}
```

### 4. Dark Mode & Theme Switching
```kotlin
@Composable
fun PdfReaderProApp() {
    val preferences by preferencesRepository.preferences.collectAsState(
        initial = AppPreferences()
    )
    
    val isDarkMode = when (preferences.themeMode) {
        ThemeMode.LIGHT -> false
        ThemeMode.DARK -> true
        ThemeMode.SYSTEM -> isSystemInDarkTheme()
    }
    
    PdfReaderProTheme(
        darkTheme = isDarkMode,
        dynamicColor = Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
    ) {
        Surface(
            modifier = Modifier.fillMaxSize(),
            color = MaterialTheme.colorScheme.background
        ) {
            PdfReaderNavGraph()
        }
    }
}
```

## Testing

### Unit Tests (ViewModels)
```kotlin
class HomeViewModelTest {
    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()
    
    private val pdfRepository = mockk<PdfRepository>()
    private val recentRepository = mockk<RecentRepository>()
    private lateinit var viewModel: HomeViewModel
    
    @Before
    fun setup() {
        viewModel = HomeViewModel(pdfRepository, recentRepository, /* ... */)
    }
    
    @Test
    fun loadFiles_success() = runTest {
        val mockFiles = listOf(
            PdfFile(path = "/file1.pdf", name = "File 1", /* ... */),
            PdfFile(path = "/file2.pdf", name = "File 2", /* ... */)
        )
        
        coEvery { pdfRepository.getAllPdfs() } returns flowOf(mockFiles)
        
        advanceUntilIdle()
        
        assert(viewModel.state.value.files == mockFiles)
    }
}
```

### Database Tests (DAO)
```kotlin
@RunWith(AndroidJUnit4::class)
class RecentDaoTest {
    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()
    
    private lateinit var database: PdfDatabase
    private lateinit var recentDao: RecentDao
    
    @Before
    fun createDb() {
        database = Room.inMemoryDatabaseBuilder(
            InstrumentationRegistry.getInstrumentation().targetContext,
            PdfDatabase::class.java
        ).build()
        recentDao = database.recentDao
    }
    
    @Test
    fun insertAndRetrieve() = runTest {
        val recentFile = RecentFileEntity(
            path = "/file.pdf",
            name = "test.pdf",
            currentPage = 5,
            totalPages = 100,
            lastAccessDate = System.currentTimeMillis()
        )
        
        recentDao.insert(recentFile)
        val result = recentDao.getAll().first()
        
        assert(result.first().path == "/file.pdf")
    }
}
```

## Build Configuration (Gradle)

```kotlin
// build.gradle.kts
android {
    namespace = "com.rejowan.pdfreaderpro"
    compileSdk = 36
    
    defaultConfig {
        applicationId = "com.rejowan.pdfreaderpro"
        minSdk = 24
        targetSdk = 36
        versionCode = 25
        versionName = "2.1.3"
    }
    
    buildFeatures {
        compose = true
    }
    
    composeOptions {
        kotlinCompilerExtensionVersion = "2.0.10"
    }
}

dependencies {
    // Compose
    implementation("androidx.compose.ui:ui:2026.02.01")
    implementation("androidx.compose.material3:material3:latest")
    
    // Architecture
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.10.0")
    implementation("androidx.navigation:navigation-compose:2.9.7")
    
    // Database
    implementation("androidx.room:room-runtime:2.8.4")
    implementation("androidx.room:room-ktx:2.8.4")
    kapt("androidx.room:room-compiler:2.8.4")
    
    // Preferences
    implementation("androidx.datastore:datastore-preferences:1.2.0")
    
    // DI
    implementation("io.insert-koin:koin-android:4.1.1")
    implementation("io.insert-koin:koin-androidx-compose:4.1.1")
    
    // PDF Processing
    implementation("com.itextpdf:itext-core:9.5.0")
    implementation("org.bouncycastle:bcprov-jdk15on:1.83")
    
    // Networking
    implementation("io.ktor:ktor-client-android:3.4.1")
    
    // Other
    implementation("io.coil-kt.coil3:coil-compose:2.7.0")
    implementation("com.airbnb.android:lottie-compose:6.7.1")
}
```

---

## QUICK SETUP GUIDE (5 Steps)

### Step 1: Create New Android Project
```bash
# Using Android Studio
File → New → New Android Project

# Select:
- Name: PdfReaderPro
- Package: com.example.pdfreaderpro
- Min SDK: API 24
- Language: Kotlin
- Template: Empty Activity (Compose)
```

### Step 2: Add Dependencies (build.gradle.kts)
```kotlin
dependencies {
    // Compose
    implementation("androidx.compose.ui:ui:2026.02.01")
    implementation("androidx.compose.material3:material3:1.2.1")
    
    // Lifecycle & ViewModel
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.7.0")
    
    // Navigation
    implementation("androidx.navigation:navigation-compose:2.7.7")
    
    // Room Database
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    kapt("androidx.room:room-compiler:2.6.1")
    
    // DataStore
    implementation("androidx.datastore:datastore-preferences:1.0.0")
    
    // Koin DI
    implementation("io.insert-koin:koin-android:3.5.3")
    implementation("io.insert-koin:koin-androidx-compose:3.5.3")
    
    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
    
    // PDF Processing
    implementation("com.itextpdf:itext-core:9.5.0")
    
    // Other utilities
    implementation("io.coil-kt.coil3:coil-compose:2.5.0")
}
```

### Step 3: Initialize Koin in Application Class
```kotlin
// appClasses/PdfReaderApplication.kt
class PdfReaderApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@PdfReaderApplication)
            modules(
                dataModule,
                repositoryModule,
                viewModelModule
            )
        }
    }
}
```

### Step 4: Create Database Schema
```kotlin
// data/local/database/PdfDatabase.kt
@Database(
    entities = [
        RecentFileEntity::class,
        FavoriteFileEntity::class,
        BookmarkEntity::class
    ],
    version = 1
)
abstract class PdfDatabase : RoomDatabase() {
    abstract val recentDao: RecentDao
    abstract val favoriteDao: FavoriteDao
    abstract val bookmarkDao: BookmarkDao
    
    companion object {
        fun getInstance(context: Context): PdfDatabase {
            return Room.databaseBuilder(
                context,
                PdfDatabase::class.java,
                "pdf_reader.db"
            ).build()
        }
    }
}
```

### Step 5: Set Up Navigation
```kotlin
// presentation/navigation/NavGraph.kt
@Composable
fun PdfReaderNavGraph() {
    val navController = rememberNavController()
    
    NavHost(
        navController = navController,
        startDestination = Home
    ) {
        composable<Home> {
            HomeScreen(navController)
        }
        composable<Reader> { backStackEntry ->
            val reader: Reader = backStackEntry.toRoute()
            ReaderScreen(
                pdfPath = reader.path,
                navController = navController
            )
        }
    }
}

@Serializable
object Home

@Serializable
data class Reader(val path: String)
```

---

## VISUAL ARCHITECTURE DIAGRAM

```
┌─────────────────────────────────────────────────────────┐
│                    ANDROID APP LAYERS                    │
└─────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────┐
│         PRESENTATION LAYER (UI - Compose)             │
│                                                        │
│  HomeScreen    ReaderScreen   FileBrowser   Settings  │
│      │              │              │            │     │
│      └──────────────┬──────────────┴────────────┘     │
│                     │                                  │
│            Collects StateFlow                         │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│    BUSINESS LOGIC LAYER (ViewModels)                │
│                                                     │
│  HomeViewModel  ReaderViewModel  FileViewModel     │
│                                                     │
│  ├─ State Management (StateFlow)                    │
│  ├─ Event Handling                                  │
│  └─ Repository Calls                               │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│         DOMAIN LAYER (Models & Interfaces)          │
│                                                     │
│  PdfFile    RecentFile    Bookmark    Annotation   │
│  RecentRepository (interface)                       │
│  FavoriteRepository (interface)                     │
│  BookmarkRepository (interface)                     │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│         DATA LAYER (Repositories & DB)              │
│                                                     │
│  RecentRepositoryImpl                                │
│  FavoriteRepositoryImpl                              │
│  BookmarkRepositoryImpl                              │
│           │                                         │
│      ┌────┴────┬────────────┬──────────────┐       │
│      │         │            │              │       │
│    Room      DataStore    FileSystem     Cache     │
│    Database                                        │
└────────────────────────────────────────────────────┘
```

---

## COMPLETE CODE EXAMPLE: Home Screen

```kotlin
// presentation/screens/home/HomeScreen.kt
@Composable
fun HomeScreen(
    navController: NavController,
    viewModel: HomeViewModel = koinViewModel()
) {
    val state by viewModel.state.collectAsState()
    val events = viewModel.events.collectAsFlow()
    
    // Handle events (navigation, toasts, etc)
    LaunchedEffect(Unit) {
        events.collect { event ->
            when (event) {
                is HomeViewModel.Event.NavigateToReader -> {
                    navController.navigate(Reader(path = event.pdfPath))
                }
                is HomeViewModel.Event.ShowError -> {
                    // Show error toast
                }
            }
        }
    }
    
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("PDF Reader Pro") },
                actions = {
                    IconButton(onClick = { /* settings */ }) {
                        Icon(Icons.Default.Settings, "Settings")
                    }
                }
            )
        }
    ) { padding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(padding)
        ) {
            // Recent Files Section
            if (state.recentFiles.isNotEmpty()) {
                Text(
                    "Recent Files",
                    style = MaterialTheme.typography.headlineSmall,
                    modifier = Modifier.padding(16.dp)
                )
                
                LazyRow(
                    modifier = Modifier.padding(horizontal = 16.dp),
                    horizontalArrangement = Arrangement.spacedBy(8.dp)
                ) {
                    items(state.recentFiles) { file ->
                        RecentFileCard(
                            file = file,
                            onClick = {
                                viewModel.openPdf(file.path)
                            }
                        )
                    }
                }
            }
            
            // Favorites Section
            if (state.favorites.isNotEmpty()) {
                Spacer(modifier = Modifier.height(16.dp))
                Text(
                    "Favorites",
                    style = MaterialTheme.typography.headlineSmall,
                    modifier = Modifier.padding(16.dp)
                )
                
                LazyColumn {
                    items(state.favorites) { file ->
                        FavoriteFileListItem(
                            file = file,
                            onOpen = { viewModel.openPdf(file.path) },
                            onRemove = { viewModel.removeFavorite(file.path) }
                        )
                    }
                }
            }
            
            // Action Buttons
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(16.dp),
                horizontalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                Button(
                    onClick = { /* Open file browser */ },
                    modifier = Modifier.weight(1f)
                ) {
                    Text("Browse Files")
                }
                
                Button(
                    onClick = { /* Open tools */ },
                    modifier = Modifier.weight(1f)
                ) {
                    Text("Tools")
                }
            }
        }
    }
}

@Composable
fun RecentFileCard(
    file: RecentFile,
    onClick: () -> Unit
) {
    Card(
        modifier = Modifier
            .width(150.dp)
            .clickable(onClick = onClick),
        shape = RoundedCornerShape(8.dp)
    ) {
        Column(
            modifier = Modifier.padding(12.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Icon(
                painter = painterResource(android.R.drawable.ic_menu_view),
                contentDescription = null,
                modifier = Modifier.size(48.dp)
            )
            
            Text(
                file.name,
                maxLines = 2,
                overflow = TextOverflow.Ellipsis,
                textAlign = TextAlign.Center,
                style = MaterialTheme.typography.bodySmall
            )
            
            Text(
                "Page ${file.currentPage}/${file.totalPages}",
                style = MaterialTheme.typography.labelSmall,
                color = MaterialTheme.colorScheme.secondary
            )
        }
    }
}
```

---

## COMPLETE CODE EXAMPLE: Repository Implementation

```kotlin
// data/repository/RecentRepositoryImpl.kt
class RecentRepositoryImpl(
    private val recentDao: RecentDao
) : RecentRepository {
    
    override fun getRecentFiles(): Flow<List<RecentFile>> {
        return recentDao.getAll()
            .map { entities ->
                entities.map { entity ->
                    RecentFile(
                        path = entity.filePath,
                        name = File(entity.filePath).name,
                        currentPage = entity.currentPage,
                        totalPages = entity.totalPages,
                        lastAccessDate = entity.lastAccessDate
                    )
                }
            }
            .flowOn(Dispatchers.IO)
    }
    
    override suspend fun addRecentFile(file: RecentFile) {
        withContext(Dispatchers.IO) {
            val entity = RecentFileEntity(
                filePath = file.path,
                currentPage = file.currentPage,
                totalPages = file.totalPages,
                lastAccessDate = System.currentTimeMillis()
            )
            recentDao.insertOrUpdate(entity)
        }
    }
    
    override suspend fun updateProgress(
        path: String,
        currentPage: Int,
        totalPages: Int
    ) {
        withContext(Dispatchers.IO) {
            recentDao.updateProgress(
                path = path,
                currentPage = currentPage,
                totalPages = totalPages,
                lastAccessDate = System.currentTimeMillis()
            )
        }
    }
}
```

---

## TESTING EXAMPLE

```kotlin
// test/HomeViewModelTest.kt
class HomeViewModelTest {
    
    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()
    
    private val recentRepository = mockk<RecentRepository>()
    private val favoriteRepository = mockk<FavoriteRepository>()
    private lateinit var viewModel: HomeViewModel
    
    @Before
    fun setup() {
        viewModel = HomeViewModel(recentRepository, favoriteRepository)
    }
    
    @Test
    fun loadFiles_success() = runTest {
        val mockRecentFiles = listOf(
            RecentFile(
                path = "/pdf/file1.pdf",
                name = "Document 1.pdf",
                currentPage = 5,
                totalPages = 100
            )
        )
        
        coEvery { recentRepository.getRecentFiles() } returns 
            flowOf(mockRecentFiles)
        
        advanceUntilIdle()
        
        assertEquals(mockRecentFiles, viewModel.state.value.recentFiles)
    }
    
    @Test
    fun openPdf_sendsNavigationEvent() = runTest {
        val testPath = "/pdf/test.pdf"
        
        viewModel.openPdf(testPath)
        
        val event = viewModel.events.first()
        assertTrue(event is HomeViewModel.Event.NavigateToReader)
        assertEquals(testPath, (event as HomeViewModel.Event.NavigateToReader).pdfPath)
    }
}
```

---

**Next Steps**: 
- Review `components/` folder for specific component implementations
- Check `patterns/` folder for design patterns
- See `examples/` for actual code examples

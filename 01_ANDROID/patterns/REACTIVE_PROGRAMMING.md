# Android - Reactive Programming with Coroutines

## Overview

La programación reactiva en PdfReaderPro Android utiliza Coroutines, Flow y StateFlow para manejar asincronía y actualización de estado de manera eficiente. Este patrón permite aplicaciones responsivas sin bloqueo de threads.

## Coroutines Basics

```kotlin
// Lanzar coroutina en ViewModelScope
viewModelScope.launch {
    val data = repository.getData() // Suspending function
    _state.value = state.copy(data = data)
}

// Manejo de excepciones
viewModelScope.launch {
    try {
        val result = repository.fetchData()
        _state.value = state.copy(success = result)
    } catch (e: Exception) {
        _state.value = state.copy(error = e.message)
    }
}
```

## Flow Pattern

```kotlin
// domain/repository/FileRepository.kt
interface FileRepository {
    fun getAllFiles(): Flow<List<PdfFile>>
    fun searchFiles(query: String): Flow<List<PdfFile>>
}

// data/repository/FileRepositoryImpl.kt
class FileRepositoryImpl(private val fileDao: FileDao) : FileRepository {
    
    override fun getAllFiles(): Flow<List<PdfFile>> {
        return fileDao.getAllFiles()
            .map { entities -> entities.map { it.toDomain() } }
            .distinctUntilChanged()
    }
    
    override fun searchFiles(query: String): Flow<List<PdfFile>> {
        return if (query.isEmpty()) {
            getAllFiles()
        } else {
            fileDao.searchFiles("%$query%")
                .map { entities -> entities.map { it.toDomain() } }
                .debounce(300) // Debounce user input
        }
    }
}

// presentation/HomeViewModel.kt
class HomeViewModel(
    private val fileRepository: FileRepository
) : ViewModel() {
    
    private val searchQuery = MutableStateFlow("")
    
    val filteredFiles: StateFlow<List<PdfFile>> = searchQuery
        .debounce(300)
        .flatMapLatest { query ->
            fileRepository.searchFiles(query)
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.Lazily,
            initialValue = emptyList()
        )
    
    fun setSearchQuery(query: String) {
        searchQuery.value = query
    }
}
```

## StateFlow for UI State

```kotlin
// presentation/screens/viewer/PdfViewerViewModel.kt
data class ViewerUiState(
    val pdfFile: PdfFile? = null,
    val currentPage: Int = 1,
    val totalPages: Int = 0,
    val zoomLevel: Int = 100,
    val isLoading: Boolean = false,
    val error: String? = null,
    val isFavorite: Boolean = false,
)

class PdfViewerViewModel(
    private val pdfRepository: PdfRepository,
    private val bookmarkRepository: BookmarkRepository,
) : ViewModel() {
    
    private val fileId = MutableStateFlow<String?>(null)
    
    private val _uiState = MutableStateFlow(ViewerUiState())
    val uiState: StateFlow<ViewerUiState> = _uiState.asStateFlow()
    
    val bookmarks: StateFlow<List<Bookmark>> = fileId
        .filterNotNull()
        .flatMapLatest { id ->
            bookmarkRepository.getBookmarks(id)
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.Lazily,
            initialValue = emptyList()
        )
    
    fun loadPdf(id: String) {
        fileId.value = id
        viewModelScope.launch {
            try {
                _uiState.value = _uiState.value.copy(isLoading = true)
                
                val pdf = pdfRepository.getFileById(id)
                val (currentPage, totalPages) = pdfRepository.getProgress(id)
                
                _uiState.value = _uiState.value.copy(
                    pdfFile = pdf,
                    currentPage = currentPage,
                    totalPages = totalPages,
                    isLoading = false,
                    isFavorite = pdf.isFavorite,
                )
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(
                    error = e.message,
                    isLoading = false,
                )
            }
        }
    }
    
    fun goToPage(page: Int) {
        val current = _uiState.value
        if (page in 1..current.totalPages) {
            _uiState.value = current.copy(currentPage = page)
            
            viewModelScope.launch {
                current.pdfFile?.let { file ->
                    pdfRepository.updateProgress(file.id, page, current.totalPages)
                }
            }
        }
    }
    
    fun toggleFavorite() {
        viewModelScope.launch {
            try {
                _uiState.value.pdfFile?.let { file ->
                    val updated = file.copy(isFavorite = !file.isFavorite)
                    pdfRepository.updateFile(updated)
                    _uiState.value = _uiState.value.copy(isFavorite = updated.isFavorite)
                }
            } catch (e: Exception) {
                // Handle error
            }
        }
    }
}
```

## Combining Multiple Flows

```kotlin
// Combinar múltiples flows
val combinedFlow: Flow<Pair<Int, String>> = combine(
    pageNumberFlow,
    searchQueryFlow
) { page, query ->
    Pair(page, query)
}

// Usar en ViewModel
val searchResults: StateFlow<List<SearchResult>> = combine(
    fileId,
    searchQuery,
) { id, query ->
    Pair(id, query)
}
.filterNot { (id, _) -> id == null }
.flatMapLatest { (id, query) ->
    pdfRepository.searchInFile(id!!, query)
}
.stateIn(
    scope = viewModelScope,
    started = SharingStarted.Lazily,
    initialValue = emptyList()
)
```

## Flow Operators

```kotlin
// map - Transformar valores
flow.map { value -> value.uppercase() }

// filter - Filtrar valores
flow.filter { value -> value.isNotEmpty() }

// debounce - Esperar antes de emitir
flow.debounce(300)

// distinctUntilChanged - Ignorar valores duplicados
flow.distinctUntilChanged()

// flatMapLatest - Cancelar flow anterior al nuevo
flow.flatMapLatest { value ->
    repository.fetch(value)
}

// catch - Manejar errores
flow.catch { e ->
    emit(null)
}

// retry - Reintentar en error
flow.retry(3) { e ->
    e is NetworkException
}

// collectLatest - Coleccionar último valor
viewModelScope.launch {
    flow.collectLatest { value ->
        updateUI(value)
    }
}
```

## Testing Flows

```kotlin
// tests/presentation/HomeViewModelTest.kt
import androidx.arch.core.executor.testing.InstantTaskExecutorRule
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.test.*
import org.junit.Rule
import org.junit.Test

@RunWith(AndroidJUnit4::class)
class HomeViewModelTest {
    
    @get:Rule
    val instantTaskExecutorRule = InstantTaskExecutorRule()
    
    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()
    
    @Test
    fun searchFiles_emitsFilteredResults() = runTest {
        val mockFiles = listOf(
            PdfFile("1", "Document.pdf", 1024, 10),
            PdfFile("2", "Report.pdf", 2048, 20),
        )
        
        val mockRepository = mockk<FileRepository> {
            coEvery { searchFiles("Document") } returns flowOf(
                listOf(mockFiles[0])
            )
        }
        
        val viewModel = HomeViewModel(mockRepository)
        viewModel.setSearchQuery("Document")
        
        advanceUntilIdle()
        
        val results = viewModel.filteredFiles.value
        assertEquals(1, results.size)
        assertEquals("Document.pdf", results[0].name)
    }
    
    @Test
    fun loadPdf_updatesUiState() = runTest {
        val mockPdf = PdfFile("1", "test.pdf", 1024, 10)
        
        val mockRepository = mockk<PdfRepository> {
            coEvery { getFileById("1") } returns mockPdf
            coEvery { getProgress("1") } returns Pair(1, 10)
        }
        
        val viewModel = PdfViewerViewModel(mockRepository, mockk())
        viewModel.loadPdf("1")
        
        advanceUntilIdle()
        
        assertEquals(mockPdf, viewModel.uiState.value.pdfFile)
        assertEquals(10, viewModel.uiState.value.totalPages)
    }
}
```

## Performance Best Practices

```kotlin
// Usar shareIn para múltiples subscriptores
val sharedFlow = repository.getUpdates()
    .shareIn(
        scope = viewModelScope,
        started = SharingStarted.Lazily,
        replay = 1 // Replay last value to late subscribers
    )

// Usar stateIn para mantener estado entre suscrip ciones
val stateFlow = flow
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.Lazily,
        initialValue = emptyList()
    )

// Limitador de emit para operaciones costosas
private val _searchQuery = MutableStateFlow("")
val filteredResults = _searchQuery
    .debounce(500)
    .distinctUntilChanged()
    .flatMapLatest { query ->
        repository.search(query)
    }
    .stateIn(viewModelScope, SharingStarted.Lazily, emptyList())
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/MVVM_IMPLEMENTATION.md - ViewModel patterns
- patterns/REPOSITORY_PATTERN.md - Data abstraction

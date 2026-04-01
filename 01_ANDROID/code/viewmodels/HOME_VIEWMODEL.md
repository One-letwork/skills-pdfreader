# HomeViewModel - Complete Implementation

## Overview
HomeViewModel is the central ViewModel for the home screen of PdfReaderPro. It manages PDF file lists, folders, recent files, favorites, search functionality, and file operations (rename, delete, multi-selection). It also handles view modes, sorting options, and data refresh operations.

## Dependencies
```kotlin
class HomeViewModel(
    private val pdfFileRepository: PdfFileRepository,      // Repository for PDF file operations
    private val recentRepository: RecentRepository,        // Repository for recent files
    private val favoriteRepository: FavoriteRepository,    // Repository for favorite files
    private val preferencesRepository: PreferencesRepository // Repository for user preferences
) : ViewModel()
```

### Injected Repositories:
- **PdfFileRepository**: Scans and retrieves PDF files from device storage
- **RecentRepository**: Manages recently opened files with last read page tracking
- **FavoriteRepository**: Manages user-favorited PDFs
- **PreferencesRepository**: Stores user preferences (view mode, sort options, etc.)

## State Management

### Loading & Refresh States
```kotlin
private val _isLoading = MutableStateFlow(true)
val isLoading: StateFlow<Boolean> = _isLoading.asStateFlow()

private val _isRefreshing = MutableStateFlow(false)
val isRefreshing: StateFlow<Boolean> = _isRefreshing.asStateFlow()
```

### View Preferences
```kotlin
private val _viewMode = MutableStateFlow(ViewMode.LIST)
val viewMode: StateFlow<ViewMode> = _viewMode.asStateFlow()

private val _sortOption = MutableStateFlow(SortOption.NAME_ASC)
val sortOption: StateFlow<SortOption> = _sortOption.asStateFlow()
```

### Search States
```kotlin
private val _searchQuery = MutableStateFlow("")
val searchQuery: StateFlow<String> = _searchQuery.asStateFlow()

private val _folderSearchQuery = MutableStateFlow("")
val folderSearchQuery: StateFlow<String> = _folderSearchQuery.asStateFlow()
```

### Multi-Selection States
```kotlin
private val _isSelectionMode = MutableStateFlow(false)
val isSelectionMode: StateFlow<Boolean> = _isSelectionMode.asStateFlow()

private val _selectedPaths = MutableStateFlow<Set<String>>(emptySet())
val selectedPaths: StateFlow<Set<String>> = _selectedPaths.asStateFlow()
```

### Data Collections (Combined Flows)
```kotlin
val allFiles: StateFlow<List<PdfFile>> = combine(
    pdfFileRepository.getAllPdfFiles(),
    _sortOption
) { files, sort ->
    sortFiles(files, sort)
}.stateIn(viewModelScope, SharingStarted.Lazily, emptyList())

val recentFiles: StateFlow<List<RecentFile>> = recentRepository.getRecentFiles()
    .stateIn(viewModelScope, SharingStarted.Lazily, emptyList())

val favoriteFiles: StateFlow<List<PdfFile>> = favoriteRepository.getFavorites()
    .stateIn(viewModelScope, SharingStarted.Lazily, emptyList())

val folders: StateFlow<List<PdfFolder>> = combine(
    pdfFileRepository.getPdfFolders(),
    _folderSortOption,
    _folderSearchQuery
) { folders, sort, query ->
    val filtered = if (query.isBlank()) folders else folders.filter {
        it.name.contains(query, ignoreCase = true)
    }
    sortFolders(filtered, sort)
}.stateIn(viewModelScope, SharingStarted.Lazily, emptyList())
```

## Complete Source Code

```kotlin
package com.rejowan.pdfreaderpro.presentation.screens.home

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rejowan.pdfreaderpro.domain.model.FolderSortOption
import com.rejowan.pdfreaderpro.domain.model.PdfFile
import com.rejowan.pdfreaderpro.domain.model.PdfFolder
import com.rejowan.pdfreaderpro.domain.model.RecentFile
import com.rejowan.pdfreaderpro.domain.model.SortOption
import com.rejowan.pdfreaderpro.domain.model.ViewMode
import com.rejowan.pdfreaderpro.domain.repository.FavoriteRepository
import com.rejowan.pdfreaderpro.domain.repository.PdfFileRepository
import com.rejowan.pdfreaderpro.domain.repository.PreferencesRepository
import com.rejowan.pdfreaderpro.domain.repository.RecentRepository
import com.rejowan.pdfreaderpro.util.FileOperations
import java.io.File
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch
import timber.log.Timber

class HomeViewModel(
    private val pdfFileRepository: PdfFileRepository,
    private val recentRepository: RecentRepository,
    private val favoriteRepository: FavoriteRepository,
    private val preferencesRepository: PreferencesRepository
) : ViewModel() {

    private val _isLoading = MutableStateFlow(true)
    val isLoading: StateFlow<Boolean> = _isLoading.asStateFlow()

    private val _isRefreshing = MutableStateFlow(false)
    val isRefreshing: StateFlow<Boolean> = _isRefreshing.asStateFlow()

    private val _viewMode = MutableStateFlow(ViewMode.LIST)
    val viewMode: StateFlow<ViewMode> = _viewMode.asStateFlow()

    private val _sortOption = MutableStateFlow(SortOption.NAME_ASC)
    val sortOption: StateFlow<SortOption> = _sortOption.asStateFlow()

    private val _searchQuery = MutableStateFlow("")
    val searchQuery: StateFlow<String> = _searchQuery.asStateFlow()

    private val _folderSortOption = MutableStateFlow(FolderSortOption.NAME_ASC)
    val folderSortOption: StateFlow<FolderSortOption> = _folderSortOption.asStateFlow()

    private val _folderSearchQuery = MutableStateFlow("")
    val folderSearchQuery: StateFlow<String> = _folderSearchQuery.asStateFlow()

    // Multi-selection state
    private val _isSelectionMode = MutableStateFlow(false)
    val isSelectionMode: StateFlow<Boolean> = _isSelectionMode.asStateFlow()

    private val _selectedPaths = MutableStateFlow<Set<String>>(emptySet())
    val selectedPaths: StateFlow<Set<String>> = _selectedPaths.asStateFlow()

    val allFiles: StateFlow<List<PdfFile>> = combine(
        pdfFileRepository.getAllPdfFiles(),
        _sortOption
    ) { files, sort ->
        sortFiles(files, sort)
    }.stateIn(viewModelScope, SharingStarted.Lazily, emptyList())

    val recentFiles: StateFlow<List<RecentFile>> = recentRepository.getRecentFiles()
        .stateIn(viewModelScope, SharingStarted.Lazily, emptyList())

    val favoriteFiles: StateFlow<List<PdfFile>> = favoriteRepository.getFavorites()
        .stateIn(viewModelScope, SharingStarted.Lazily, emptyList())

    val folders: StateFlow<List<PdfFolder>> = combine(
        pdfFileRepository.getPdfFolders(),
        _folderSortOption,
        _folderSearchQuery
    ) { folders, sort, query ->
        val filtered = if (query.isBlank()) folders else folders.filter {
            it.name.contains(query, ignoreCase = true)
        }
        sortFolders(filtered, sort)
    }.stateIn(viewModelScope, SharingStarted.Lazily, emptyList())

    val searchResults: StateFlow<List<PdfFile>> = combine(
        pdfFileRepository.searchPdfs(_searchQuery.value),
        _searchQuery
    ) { results, query ->
        if (query.isBlank()) emptyList() else results
    }.stateIn(viewModelScope, SharingStarted.Lazily, emptyList())

    init {
        loadInitialData()
    }

    private fun loadInitialData() {
        viewModelScope.launch {
            try {
                val prefs = preferencesRepository.preferences.first()
                _viewMode.value = prefs.defaultViewMode
                _sortOption.value = prefs.defaultSortOption

                // Clean up missing files from favorites and recent on app start
                favoriteRepository.cleanupMissingFiles()
                recentRepository.cleanupMissingFiles()

                pdfFileRepository.refreshPdfs()
            } catch (e: Exception) {
                Timber.e(e, "Error loading initial data")
            } finally {
                _isLoading.value = false
            }
        }
    }

    fun refresh() {
        viewModelScope.launch {
            _isRefreshing.value = true
            try {
                // Clean up missing files from favorites and recent
                favoriteRepository.cleanupMissingFiles()
                recentRepository.cleanupMissingFiles()
                // Refresh PDF list
                pdfFileRepository.refreshPdfs()
            } catch (e: Exception) {
                Timber.e(e, "Error refreshing PDFs")
            } finally {
                _isRefreshing.value = false
            }
        }
    }

    /**
     * Silent refresh - updates data without showing loading indicator.
     * Used when app resumes from background.
     */
    fun silentRefresh() {
        viewModelScope.launch {
            try {
                // Clean up missing files from favorites and recent
                favoriteRepository.cleanupMissingFiles()
                recentRepository.cleanupMissingFiles()
                // Refresh PDF list silently
                pdfFileRepository.refreshPdfs()
            } catch (e: Exception) {
                Timber.e(e, "Error during silent refresh")
            }
        }
    }

    fun setViewMode(mode: ViewMode) {
        _viewMode.value = mode
        viewModelScope.launch {
            preferencesRepository.setDefaultViewMode(mode)
        }
    }

    fun setSortOption(option: SortOption) {
        _sortOption.value = option
        viewModelScope.launch {
            preferencesRepository.setDefaultSortOption(option)
        }
    }

    fun setSearchQuery(query: String) {
        _searchQuery.value = query
    }

    fun setFolderSortOption(option: FolderSortOption) {
        _folderSortOption.value = option
    }

    fun setFolderSearchQuery(query: String) {
        _folderSearchQuery.value = query
    }

    fun toggleFavorite(pdfFile: PdfFile) {
        viewModelScope.launch {
            favoriteRepository.toggleFavorite(pdfFile)
        }
    }

    fun removeFromRecent(path: String) {
        viewModelScope.launch {
            recentRepository.removeRecent(path)
        }
    }

    fun clearAllRecent() {
        viewModelScope.launch {
            recentRepository.clearAllRecent()
        }
    }

    fun clearAllFavorites() {
        viewModelScope.launch {
            favoriteRepository.clearAllFavorites()
        }
    }

    suspend fun isFavorite(path: String): Boolean {
        return favoriteRepository.isFavorite(path)
    }

    // Multi-selection functions
    fun enterSelectionMode(initialPath: String? = null) {
        _isSelectionMode.value = true
        if (initialPath != null) {
            _selectedPaths.value = setOf(initialPath)
        }
    }

    fun exitSelectionMode() {
        _isSelectionMode.value = false
        _selectedPaths.value = emptySet()
    }

    fun toggleSelection(path: String) {
        _selectedPaths.value = if (path in _selectedPaths.value) {
            _selectedPaths.value - path
        } else {
            _selectedPaths.value + path
        }
        // Exit selection mode if nothing selected
        if (_selectedPaths.value.isEmpty()) {
            _isSelectionMode.value = false
        }
    }

    fun selectAll(paths: List<String>) {
        _selectedPaths.value = paths.toSet()
    }

    fun clearSelection() {
        _selectedPaths.value = emptySet()
        _isSelectionMode.value = false
    }

    fun clearSelectedItems() {
        _selectedPaths.value = emptySet()
        // Keep selection mode active
    }

    fun getSelectedFiles(): List<PdfFile> {
        return allFiles.value.filter { it.path in _selectedPaths.value }
    }

    fun deleteSelectedFiles(onComplete: (Int, Int) -> Unit) {
        viewModelScope.launch {
            val paths = _selectedPaths.value.toList()
            var successCount = 0
            var failCount = 0

            paths.forEach { path ->
                val success = FileOperations.deleteFile(path)
                if (success) {
                    favoriteRepository.removeFavorite(path)
                    recentRepository.removeRecent(path)
                    successCount++
                } else {
                    failCount++
                }
            }

            pdfFileRepository.refreshPdfs()
            exitSelectionMode()
            onComplete(successCount, failCount)
        }
    }

    /**
     * Renames a file and updates the path in favorites and recent databases.
     * Returns true if successful, false otherwise.
     */
    fun renameFile(oldPath: String, newName: String, onComplete: (Boolean) -> Unit) {
        viewModelScope.launch {
            val newPath = FileOperations.renameFile(oldPath, newName)
            if (newPath != null) {
                val newFileName = File(newPath).name
                // Update path in favorites if present
                favoriteRepository.updatePath(oldPath, newPath, newFileName)
                // Update path in recent if present
                recentRepository.updatePath(oldPath, newPath, newFileName)
                // Refresh the file list
                pdfFileRepository.refreshPdfs()
                onComplete(true)
            } else {
                onComplete(false)
            }
        }
    }

    /**
     * Cleans up entries in favorites and recent that point to missing files.
     */
    fun cleanupMissingFiles() {
        viewModelScope.launch {
            favoriteRepository.cleanupMissingFiles()
            recentRepository.cleanupMissingFiles()
        }
    }

    /**
     * Deletes a file and removes it from favorites and recent databases.
     */
    fun deleteFile(path: String, onComplete: (Boolean) -> Unit) {
        viewModelScope.launch {
            val success = FileOperations.deleteFile(path)
            if (success) {
                // Remove from favorites if present
                favoriteRepository.removeFavorite(path)
                // Remove from recent if present
                recentRepository.removeRecent(path)
                // Refresh the file list
                pdfFileRepository.refreshPdfs()
                onComplete(true)
            } else {
                onComplete(false)
            }
        }
    }

    private fun sortFiles(files: List<PdfFile>, sortOption: SortOption): List<PdfFile> {
        return when (sortOption) {
            SortOption.NAME_ASC -> files.sortedBy { it.name.lowercase() }
            SortOption.NAME_DESC -> files.sortedByDescending { it.name.lowercase() }
            SortOption.DATE_DESC -> files.sortedByDescending { it.dateModified }
            SortOption.DATE_ASC -> files.sortedBy { it.dateModified }
            SortOption.SIZE_DESC -> files.sortedByDescending { it.size }
            SortOption.SIZE_ASC -> files.sortedBy { it.size }
        }
    }

    private fun sortFolders(folders: List<PdfFolder>, sortOption: FolderSortOption): List<PdfFolder> {
        return when (sortOption) {
            FolderSortOption.NAME_ASC -> folders.sortedBy { it.name.lowercase() }
            FolderSortOption.NAME_DESC -> folders.sortedByDescending { it.name.lowercase() }
            FolderSortOption.COUNT_DESC -> folders.sortedByDescending { it.pdfCount }
            FolderSortOption.COUNT_ASC -> folders.sortedBy { it.pdfCount }
        }
    }
}
```

## Key Functions

### Initialization & Data Loading
- **`loadInitialData()`**: Loads user preferences, cleans up missing files, and scans for PDFs on first launch
- **`refresh()`**: Manual refresh with loading indicator (e.g., pull-to-refresh)
- **`silentRefresh()`**: Background refresh without loading indicator (e.g., when app resumes)

### View & Sort Management
- **`setViewMode(mode: ViewMode)`**: Switches between LIST and GRID view modes, persists to preferences
- **`setSortOption(option: SortOption)`**: Changes sorting (NAME_ASC/DESC, DATE_ASC/DESC, SIZE_ASC/DESC)
- **`setFolderSortOption(option: FolderSortOption)`**: Sorts folders by name or file count

### Search
- **`setSearchQuery(query: String)`**: Updates search query for PDF files
- **`setFolderSearchQuery(query: String)`**: Filters folders by name

### Favorites & Recent
- **`toggleFavorite(pdfFile: PdfFile)`**: Adds/removes file from favorites
- **`removeFromRecent(path: String)`**: Removes specific file from recent history
- **`clearAllRecent()`**: Clears entire recent history
- **`clearAllFavorites()`**: Removes all favorites
- **`isFavorite(path: String): Boolean`**: Checks if file is favorited (suspend function)

### File Operations
- **`renameFile(oldPath, newName, onComplete)`**: Renames file and updates database references
- **`deleteFile(path, onComplete)`**: Deletes file and removes from favorites/recent
- **`cleanupMissingFiles()`**: Removes database entries for deleted files

### Multi-Selection
- **`enterSelectionMode(initialPath?)`**: Activates selection mode, optionally with pre-selected file
- **`exitSelectionMode()`**: Deactivates selection mode and clears selections
- **`toggleSelection(path: String)`**: Adds/removes file from selection
- **`selectAll(paths: List<String>)`**: Selects all visible files
- **`getSelectedFiles(): List<PdfFile>`**: Returns currently selected files
- **`deleteSelectedFiles(onComplete)`**: Batch deletes selected files with success/fail counts

## Usage in Composables

```kotlin
@Composable
fun HomeScreen(
    viewModel: HomeViewModel = koinViewModel(),
    onNavigateToPdf: (String) -> Unit
) {
    val allFiles by viewModel.allFiles.collectAsStateWithLifecycle()
    val recentFiles by viewModel.recentFiles.collectAsStateWithLifecycle()
    val favoriteFiles by viewModel.favoriteFiles.collectAsStateWithLifecycle()
    val folders by viewModel.folders.collectAsStateWithLifecycle()
    
    val isLoading by viewModel.isLoading.collectAsStateWithLifecycle()
    val isRefreshing by viewModel.isRefreshing.collectAsStateWithLifecycle()
    val viewMode by viewModel.viewMode.collectAsStateWithLifecycle()
    val sortOption by viewModel.sortOption.collectAsStateWithLifecycle()
    
    val isSelectionMode by viewModel.isSelectionMode.collectAsStateWithLifecycle()
    val selectedPaths by viewModel.selectedPaths.collectAsStateWithLifecycle()
    
    // Pull-to-refresh implementation
    val pullRefreshState = rememberPullRefreshState(
        refreshing = isRefreshing,
        onRefresh = { viewModel.refresh() }
    )
    
    Scaffold(
        topBar = {
            if (isSelectionMode) {
                SelectionTopBar(
                    selectedCount = selectedPaths.size,
                    onClearSelection = { viewModel.exitSelectionMode() },
                    onSelectAll = { viewModel.selectAll(allFiles.map { it.path }) },
                    onDeleteSelected = {
                        viewModel.deleteSelectedFiles { success, fail ->
                            // Show result
                        }
                    }
                )
            } else {
                HomeTopBar(
                    onViewModeChange = { viewModel.setViewMode(it) },
                    onSortChange = { viewModel.setSortOption(it) }
                )
            }
        }
    ) { padding ->
        when (viewMode) {
            ViewMode.LIST -> PdfListView(
                files = allFiles,
                isSelectionMode = isSelectionMode,
                selectedPaths = selectedPaths,
                onFileClick = { file ->
                    if (isSelectionMode) {
                        viewModel.toggleSelection(file.path)
                    } else {
                        onNavigateToPdf(file.path)
                    }
                },
                onFileLongClick = { file ->
                    viewModel.enterSelectionMode(file.path)
                },
                onToggleFavorite = { file ->
                    viewModel.toggleFavorite(file)
                }
            )
            ViewMode.GRID -> PdfGridView(/* similar implementation */)
        }
    }
}
```

### Example: Rename File Dialog
```kotlin
@Composable
fun RenameFileDialog(
    file: PdfFile,
    viewModel: HomeViewModel,
    onDismiss: () -> Unit
) {
    var newName by remember { mutableStateOf(file.name.removeSuffix(".pdf")) }
    
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("Rename File") },
        text = {
            OutlinedTextField(
                value = newName,
                onValueChange = { newName = it },
                label = { Text("New name") }
            )
        },
        confirmButton = {
            Button(
                onClick = {
                    viewModel.renameFile(file.path, "$newName.pdf") { success ->
                        if (success) {
                            // Show success message
                        } else {
                            // Show error message
                        }
                        onDismiss()
                    }
                }
            ) {
                Text("Rename")
            }
        },
        dismissButton = {
            TextButton(onClick = onDismiss) {
                Text("Cancel")
            }
        }
    )
}
```

## Testing Example

```kotlin
@Test
fun `when user selects multiple files, selection mode activates`() = runTest {
    // Arrange
    val viewModel = HomeViewModel(
        pdfFileRepository = FakePdfRepository(),
        recentRepository = FakeRecentRepository(),
        favoriteRepository = FakeFavoriteRepository(),
        preferencesRepository = FakePreferencesRepository()
    )
    
    // Act
    viewModel.enterSelectionMode("file1.pdf")
    viewModel.toggleSelection("file2.pdf")
    
    // Assert
    assertTrue(viewModel.isSelectionMode.value)
    assertEquals(2, viewModel.selectedPaths.value.size)
}

@Test
fun `when all selected files are deleted, selection mode exits`() = runTest {
    // Arrange
    val viewModel = HomeViewModel(/* dependencies */)
    viewModel.enterSelectionMode()
    viewModel.selectAll(listOf("file1.pdf", "file2.pdf"))
    
    // Act
    var successCount = 0
    viewModel.deleteSelectedFiles { success, _ -> successCount = success }
    advanceUntilIdle()
    
    // Assert
    assertFalse(viewModel.isSelectionMode.value)
    assertTrue(viewModel.selectedPaths.value.isEmpty())
    assertEquals(2, successCount)
}
```

## Architecture Notes

### Flow Combination Pattern
HomeViewModel demonstrates advanced Flow usage:
- **`combine()`**: Merges multiple flows (files + sort option) reactively
- **`stateIn()`**: Converts cold flows to hot StateFlows with lifecycle awareness
- **`SharingStarted.Lazily`**: Only starts collecting when there's at least one subscriber

### Data Synchronization
File operations maintain consistency across repositories:
1. **Delete**: Remove from PdfFileRepository → FavoriteRepository → RecentRepository
2. **Rename**: Update path in all repositories atomically
3. **Cleanup**: Periodic validation of file existence

### Performance Optimization
- Lazy loading with `SharingStarted.Lazily`
- Silent refresh to avoid UI flicker
- Efficient sorting with in-memory operations

## Cross-Platform Equivalents

### Web (React/TypeScript)
```typescript
// Using React Query + Zustand
const useHomeStore = create<HomeState>((set) => ({
  viewMode: 'list',
  sortOption: 'NAME_ASC',
  selectedPaths: new Set(),
  
  setViewMode: (mode) => set({ viewMode: mode }),
  toggleSelection: (path) => set((state) => {
    const newSet = new Set(state.selectedPaths)
    if (newSet.has(path)) newSet.delete(path)
    else newSet.add(path)
    return { selectedPaths: newSet }
  })
}))

const { data: allFiles } = useQuery(['pdfs', sortOption], 
  () => fetchPdfs(sortOption)
)
```

### Desktop (Electron/Kotlin Multiplatform)
```kotlin
// Similar ViewModel with platform-specific repositories
class DesktopHomeViewModel(
    private val fileSystemRepository: DesktopFileSystemRepository,
    // ... other repositories
) : ViewModel() {
    // Same structure as Android, different data sources
}
```

---

**Last Updated**: 2024  
**Author**: PdfReaderPro Team  
**License**: See project LICENSE
## HomeViewModel (PdfReaderPro)

**Responsabilidad**: Orquesta el listado de PDFs recientes/favoritos, búsqueda incremental y acciones de multi‑selección (borrar, compartir, mover). Expone `StateFlow<HomeUiState>` con selección, resultados y mensajes.

### Estado
```kotlin
data class HomeUiState(
  val recent: List<PdfItem> = emptyList(),
  val favorites: List<PdfItem> = emptyList(),
  val query: String = "",
  val selection: Set<String> = emptySet(),
  val isLoading: Boolean = false,
  val error: UiError? = null
)
```

### Dependencias
- `PdfRepository`: listas, eliminar, marcar favorito.
- `RecentRepository`: persistencia de últimos abiertos.
- `ClipboardShareManager`: compartir/abrir externos.
- `Analytics`: eventos `home_open`, `favorite_toggle`.

### Flujos clave
1) **Carga inicial**: `init { refresh() }` → `combine` de repositorios → `state`.
2) **Búsqueda**: `onQueryChange(q)` con `debounce(250)` y `distinctUntilChanged()` → filtra en memoria y, si vacío, cancela Job.
3) **Selección**: `toggleSelect(id)` actualiza `selection`; `clearSelection()` tras acción.
4) **Favoritos**: `toggleFavorite(id)` suspende y sincroniza disco + estado.
5) **Eliminar**: `deleteSelected()` borra en repositorio, limpia selección y re‑carga.

### Errores
- Envía `UiError.Snackbar(messageId)` en fallos de IO; no silenciar.
- Reintentos: `refresh()` expuesto a UI.

### Cross‑platform
- Web: usar React Query + Zustand con mismas claves y eventos.
- Desktop (Tauri/Rust): estado en `tauri::State<AppStore>`; acciones en comandos.

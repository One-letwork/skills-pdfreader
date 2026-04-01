## FolderViewModel (implementación completa)

Responsabilidad: navegación de directorios, permisos SAF, selección múltiple y acciones en lote. Expone `StateFlow<FolderUiState>`.

### Estado
```kotlin
data class FolderUiState(
    val currentPath: String = "",
    val entries: List<FileEntry> = emptyList(),
    val selection: Set<String> = emptySet(),
    val loading: Boolean = false,
    val error: UiError? = null
)
```

### Dependencias
- `FileBrowserRepository`: listar/filtrar archivos (SAF/MediaStore).
- `PermissionManager`: `READ_MEDIA`, `MANAGE_EXTERNAL_STORAGE`.
- `FileMover`: copiar/mover con progreso seguro.

### Código completo
```kotlin
package com.rejowan.pdfreaderpro.presentation.folder

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rejowan.pdfreaderpro.domain.model.FileEntry
import com.rejowan.pdfreaderpro.domain.repository.FileBrowserRepository
import com.rejowan.pdfreaderpro.domain.repository.FileMover
import com.rejowan.pdfreaderpro.domain.repository.PermissionManager
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch
import timber.log.Timber

class FolderViewModel(
    private val fileBrowserRepository: FileBrowserRepository,
    private val permissionManager: PermissionManager,
    private val fileMover: FileMover
) : ViewModel() {

    private val _uiState = MutableStateFlow(FolderUiState())
    val uiState: StateFlow<FolderUiState> = _uiState.asStateFlow()

    fun open(path: String) {
        viewModelScope.launch {
            _uiState.value = _uiState.value.copy(loading = true, error = null)
            try {
                permissionManager.requireStoragePermission()
                val entries = fileBrowserRepository.list(path)
                _uiState.value = _uiState.value.copy(currentPath = path, entries = entries, loading = false)
            } catch (e: Exception) {
                Timber.e(e, "Folder open failed")
                _uiState.value = _uiState.value.copy(loading = false, error = UiError(e.message ?: "Folder error"))
            }
        }
    }

    fun toggleSelect(id: String) {
        val selection = _uiState.value.selection.toMutableSet()
        if (!selection.add(id)) selection.remove(id)
        _uiState.value = _uiState.value.copy(selection = selection)
    }

    fun selectAll() {
        _uiState.value = _uiState.value.copy(selection = _uiState.value.entries.map { it.id }.toSet())
    }

    fun clearSelection() {
        _uiState.value = _uiState.value.copy(selection = emptySet())
    }

    fun moveSelected(targetPath: String) {
        viewModelScope.launch {
            try {
                val ids = _uiState.value.selection
                fileMover.move(ids, targetPath)
                open(targetPath)
                clearSelection()
            } catch (e: Exception) {
                Timber.e(e, "Move failed")
                _uiState.value = _uiState.value.copy(error = UiError(e.message ?: "Move error"))
            }
        }
    }

    fun deleteSelected() {
        viewModelScope.launch {
            try {
                fileMover.delete(_uiState.value.selection)
                open(_uiState.value.currentPath)
                clearSelection()
            } catch (e: Exception) {
                Timber.e(e, "Delete failed")
                _uiState.value = _uiState.value.copy(error = UiError(e.message ?: "Delete error"))
            }
        }
    }
}
```

### Cross‑platform equivalentes
- Web: File System Access API + IndexedDB para caché de metadatos.
- Desktop: Rust `walkdir` para listado y `trash` para borrado reversible; comandos expuestos a React. 

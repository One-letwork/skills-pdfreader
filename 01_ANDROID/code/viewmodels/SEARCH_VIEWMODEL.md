## SearchViewModel (implementación completa)

Responsabilidad: búsqueda local/offline de PDFs con historial, filtros y resultados paginados. Expone `StateFlow<SearchUiState>` y usa debounce para evitar consultas excesivas.

### Estado
```kotlin
data class SearchUiState(
    val query: String = "",
    val results: List<PdfItem> = emptyList(),
    val history: List<String> = emptyList(),
    val filters: SearchFilters = SearchFilters(),
    val loading: Boolean = false,
    val error: UiError? = null
)
```

### Dependencias
- `SearchRepository`: index local (Room + filesystem) y búsqueda paginada.
- `HistoryRepository`: persistir últimos N queries.
- `DispatcherProvider`: `IO` para indexar/consultar; `Main` para UI.

### Código completo
```kotlin
package com.rejowan.pdfreaderpro.presentation.search

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rejowan.pdfreaderpro.domain.model.PdfItem
import com.rejowan.pdfreaderpro.domain.model.SearchFilters
import com.rejowan.pdfreaderpro.domain.repository.HistoryRepository
import com.rejowan.pdfreaderpro.domain.repository.SearchRepository
import com.rejowan.pdfreaderpro.util.DispatcherProvider
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.debounce
import kotlinx.coroutines.flow.filter
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch
import timber.log.Timber

class SearchViewModel(
    private val searchRepository: SearchRepository,
    private val historyRepository: HistoryRepository,
    private val dispatchers: DispatcherProvider
) : ViewModel() {

    private val _uiState = MutableStateFlow(SearchUiState())
    val uiState: StateFlow<SearchUiState> = _uiState.asStateFlow()

    private val queries = MutableStateFlow("")
    private val filters = MutableStateFlow(SearchFilters())

    init {
        observeQueries()
        loadHistory()
    }

    private fun observeQueries() {
        viewModelScope.launch(dispatchers.io) {
            combine(queries, filters) { q, f -> q to f }
                .debounce(300)
                .filter { it.first.length >= 2 }
                .collect { (q, f) -> performSearch(q, f) }
        }
    }

    private suspend fun performSearch(query: String, searchFilters: SearchFilters) {
        _uiState.value = _uiState.value.copy(loading = true, error = null, query = query, filters = searchFilters)
        try {
            val results = searchRepository.search(query, searchFilters)
            _uiState.value = _uiState.value.copy(
                loading = false,
                results = results,
                history = historyRepository.saveQuery(query)
            )
        } catch (e: Exception) {
            Timber.e(e, "Search failed")
            _uiState.value = _uiState.value.copy(loading = false, error = UiError(e.message ?: "Search error"))
        }
    }

    fun onQueryChange(query: String) {
        queries.value = query.trim()
        if (query.isBlank()) {
            _uiState.value = _uiState.value.copy(query = "", results = emptyList(), error = null)
        }
    }

    fun applyFilters(searchFilters: SearchFilters) {
        filters.value = searchFilters
    }

    fun clear() {
        queries.value = ""
        _uiState.value = SearchUiState(history = _uiState.value.history)
    }

    private fun loadHistory() {
        viewModelScope.launch(dispatchers.io) {
            val history = historyRepository.getRecentQueries()
            _uiState.value = _uiState.value.copy(history = history)
        }
    }
}
```

### Cross‑platform equivalentes
- Web: API Next.js `/api/search` + cache en IndexedDB con Dexie; hooks con `useDebounce`.
- Desktop: Rust + `notify` para index incremental y `tantivy` para búsqueda; comandos Tauri devuelven paginación. 

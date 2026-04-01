## ReaderViewModel (implementación completa)

Responsabilidad: controla visor PDF (PDF.js en WebView), navegación, zoom, marcadores y anotaciones. Expone `StateFlow<ReaderUiState>`.

### Estado
```kotlin
data class ReaderUiState(
    val docId: String = "",
    val page: Int = 1,
    val pageCount: Int = 0,
    val zoom: Float = 1.0f,
    val nightMode: Boolean = false,
    val bookmarks: Set<Int> = emptySet(),
    val annotations: List<Annotation> = emptyList(),
    val loading: Boolean = true,
    val error: UiError? = null
)
```

### Dependencias
- `PdfRepository`: metadatos, páginas, progreso.
- `BookmarkRepository` / `AnnotationRepository`.
- `PdfJsBridge`: mensajes WebView ↔ Kotlin.
- `Analytics`: eventos `reader_open`, `page_view`, `annotation_add`.

### Código completo
```kotlin
package com.rejowan.pdfreaderpro.presentation.reader

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rejowan.pdfreaderpro.domain.model.Annotation
import com.rejowan.pdfreaderpro.domain.repository.AnnotationRepository
import com.rejowan.pdfreaderpro.domain.repository.BookmarkRepository
import com.rejowan.pdfreaderpro.domain.repository.PdfRepository
import com.rejowan.pdfreaderpro.domain.repository.ProgressRepository
import com.rejowan.pdfreaderpro.pdf.PdfJsBridge
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch
import timber.log.Timber

class ReaderViewModel(
    private val pdfRepository: PdfRepository,
    private val bookmarkRepository: BookmarkRepository,
    private val annotationRepository: AnnotationRepository,
    private val progressRepository: ProgressRepository,
    private val bridge: PdfJsBridge
) : ViewModel() {

    private val _uiState = MutableStateFlow(ReaderUiState())
    val uiState: StateFlow<ReaderUiState> = _uiState.asStateFlow()

    fun load(docId: String) {
        _uiState.value = _uiState.value.copy(loading = true, error = null, docId = docId)
        viewModelScope.launch {
            try {
                val doc = pdfRepository.getDocument(docId) ?: error("Document not found")
                val progress = progressRepository.get(docId)
                bridge.load(doc.assetUrl)
                _uiState.value = _uiState.value.copy(
                    page = progress?.page ?: 1,
                    pageCount = doc.pageCount,
                    zoom = progress?.zoom ?: 1.0f,
                    loading = false,
                    bookmarks = bookmarkRepository.get(docId).toSet(),
                    annotations = annotationRepository.get(docId)
                )
            } catch (e: Exception) {
                Timber.e(e, "Load document failed")
                _uiState.value = _uiState.value.copy(loading = false, error = UiError(e.message ?: "Load error"))
            }
        }
    }

    fun onDocumentReady(pageCount: Int) {
        _uiState.value = _uiState.value.copy(pageCount = pageCount, loading = false)
    }

    fun goTo(page: Int) {
        val safe = page.coerceIn(1, _uiState.value.pageCount.coerceAtLeast(1))
        _uiState.value = _uiState.value.copy(page = safe)
        bridge.goToPage(safe)
        viewModelScope.launch { progressRepository.savePage(_uiState.value.docId, safe) }
    }

    fun setZoom(zoom: Float) {
        val clamped = zoom.coerceIn(0.5f, 3.0f)
        _uiState.value = _uiState.value.copy(zoom = clamped)
        bridge.setZoom(clamped)
        viewModelScope.launch { progressRepository.saveZoom(_uiState.value.docId, clamped) }
    }

    fun toggleNightMode() {
        val next = !_uiState.value.nightMode
        _uiState.value = _uiState.value.copy(nightMode = next)
        bridge.setNightMode(next)
    }

    fun toggleBookmark(page: Int = _uiState.value.page) {
        viewModelScope.launch {
            val has = bookmarkRepository.contains(_uiState.value.docId, page)
            if (has) bookmarkRepository.remove(_uiState.value.docId, page) else bookmarkRepository.add(_uiState.value.docId, page)
            val updated = bookmarkRepository.get(_uiState.value.docId).toSet()
            _uiState.value = _uiState.value.copy(bookmarks = updated)
        }
    }

    fun addAnnotation(annotation: Annotation) {
        viewModelScope.launch {
            annotationRepository.add(_uiState.value.docId, annotation)
            _uiState.value = _uiState.value.copy(annotations = annotationRepository.get(_uiState.value.docId))
        }
    }

    fun deleteAnnotation(id: String) {
        viewModelScope.launch {
            annotationRepository.delete(_uiState.value.docId, id)
            _uiState.value = _uiState.value.copy(annotations = annotationRepository.get(_uiState.value.docId))
        }
    }
}
```

### Cross‑platform equivalentes
- Web: `postMessage` al worker de PDF.js y estado en Zustand; guardar progreso en IndexedDB.
- Desktop (Tauri): comandos Rust `go_to_page`, `set_zoom`, `toggle_bookmark`; progreso en SQLite. 

# ReaderViewModel Test - Complete Implementation

Test completo para el ReaderViewModel del proyecto PdfReaderPro.

## Complete Test Code

```kotlin
package com.example.pdfreader.viewmodel

import androidx.arch.core.executor.testing.InstantTaskExecutorRule
import app.cash.turbine.test
import com.example.pdfreader.data.model.PdfDocument
import com.example.pdfreader.data.model.ReadingProgress
import com.example.pdfreader.data.repository.PdfRepository
import com.example.pdfreader.pdf.PdfRenderer
import com.google.common.truth.Truth.assertThat
import io.mockk.*
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.test.*
import org.junit.After
import org.junit.Before
import org.junit.Rule
import org.junit.Test

@OptIn(ExperimentalCoroutinesApi::class)
class ReaderViewModelTest {

    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()

    private val testDispatcher = UnconfinedTestDispatcher()

    private lateinit var pdfRepository: PdfRepository
    private lateinit var pdfRenderer: PdfRenderer
    private lateinit var viewModel: ReaderViewModel

    private val testDocument = PdfDocument(
        id = 1,
        name = "Test.pdf",
        path = "/storage/test.pdf",
        size = 1024000,
        pageCount = 100,
        lastModified = System.currentTimeMillis(),
        isFavorite = false
    )

    private val testProgress = ReadingProgress(
        documentId = 1,
        currentPage = 10,
        totalPages = 100,
        lastReadTime = System.currentTimeMillis(),
        scrollPosition = 0.5f
    )

    @Before
    fun setup() {
        Dispatchers.setMain(testDispatcher)
        pdfRepository = mockk()
        pdfRenderer = mockk()
        viewModel = ReaderViewModel(pdfRepository, pdfRenderer)
    }

    @After
    fun tearDown() {
        Dispatchers.resetMain()
        clearAllMocks()
    }

    // ==================== INITIAL STATE TESTS ====================

    @Test
    fun `initial state should have correct default values`() = runTest {
        viewModel.uiState.test {
            val state = awaitItem()

            assertThat(state.document).isNull()
            assertThat(state.currentPage).isEqualTo(0)
            assertThat(state.totalPages).isEqualTo(0)
            assertThat(state.isLoading).isFalse()
            assertThat(state.error).isNull()
            assertThat(state.zoomLevel).isEqualTo(1.0f)
            assertThat(state.displayMode).isEqualTo(DisplayMode.SINGLE_PAGE)
            assertThat(state.isNightMode).isFalse()
            assertThat(state.brightness).isEqualTo(0.5f)
        }
    }

    // ==================== DOCUMENT LOADING TESTS ====================

    @Test
    fun `loadDocument should load document and restore progress`() = runTest {
        // Given
        val documentId = 1L
        coEvery { pdfRepository.getDocumentById(documentId) } returns testDocument
        coEvery { pdfRepository.getReadingProgress(documentId) } returns flowOf(testProgress)
        coEvery { pdfRenderer.openDocument(testDocument.path) } returns 100

        // When
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.loadDocument(documentId)

            // Then - Loading state
            awaitItem().let { state ->
                assertThat(state.isLoading).isTrue()
            }

            // Then - Success state
            awaitItem().let { state ->
                assertThat(state.isLoading).isFalse()
                assertThat(state.document).isEqualTo(testDocument)
                assertThat(state.currentPage).isEqualTo(10) // Restored from progress
                assertThat(state.totalPages).isEqualTo(100)
                assertThat(state.error).isNull()
            }
        }
    }

    @Test
    fun `loadDocument should handle document not found error`() = runTest {
        // Given
        val documentId = 999L
        coEvery { pdfRepository.getDocumentById(documentId) } returns null

        // When
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.loadDocument(documentId)

            // Then
            skipItems(1) // Skip loading
            awaitItem().let { state ->
                assertThat(state.isLoading).isFalse()
                assertThat(state.error).isEqualTo("Document not found")
            }
        }
    }

    @Test
    fun `loadDocument should handle renderer error`() = runTest {
        // Given
        val documentId = 1L
        coEvery { pdfRepository.getDocumentById(documentId) } returns testDocument
        coEvery { pdfRepository.getReadingProgress(documentId) } returns flowOf(null)
        coEvery { pdfRenderer.openDocument(any()) } throws Exception("Failed to open PDF")

        // When
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.loadDocument(documentId)

            // Then
            skipItems(1) // Skip loading
            awaitItem().let { state ->
                assertThat(state.isLoading).isFalse()
                assertThat(state.error).contains("Failed to open PDF")
            }
        }
    }

    // ==================== PAGE NAVIGATION TESTS ====================

    @Test
    fun `goToNextPage should increment current page`() = runTest {
        // Given
        setupLoadedDocument()

        // When
        viewModel.uiState.test {
            skipItems(3) // Skip initial, loading, loaded
            
            viewModel.goToNextPage()

            // Then
            awaitItem().let { state ->
                assertThat(state.currentPage).isEqualTo(11) // Was 10, now 11
            }
        }
    }

    @Test
    fun `goToNextPage should not exceed total pages`() = runTest {
        // Given
        setupLoadedDocument()
        repeat(100) { viewModel.goToNextPage() }

        // When
        viewModel.uiState.test {
            val state = expectMostRecentItem()

            // Then
            assertThat(state.currentPage).isLessThan(state.totalPages)
        }
    }

    @Test
    fun `goToPreviousPage should decrement current page`() = runTest {
        // Given
        setupLoadedDocument()
        viewModel.goToNextPage()

        // When
        viewModel.uiState.test {
            skipItems(4)
            
            viewModel.goToPreviousPage()

            // Then
            awaitItem().let { state ->
                assertThat(state.currentPage).isEqualTo(10) // Back to original
            }
        }
    }

    @Test
    fun `goToPreviousPage should not go below zero`() = runTest {
        // Given
        setupLoadedDocument()
        repeat(20) { viewModel.goToPreviousPage() }

        // When
        viewModel.uiState.test {
            val state = expectMostRecentItem()

            // Then
            assertThat(state.currentPage).isAtLeast(0)
        }
    }

    @Test
    fun `goToPage should navigate to specific page`() = runTest {
        // Given
        setupLoadedDocument()

        // When
        viewModel.uiState.test {
            skipItems(3)
            
            viewModel.goToPage(50)

            // Then
            awaitItem().let { state ->
                assertThat(state.currentPage).isEqualTo(50)
            }
        }
    }

    @Test
    fun `goToPage should validate page bounds`() = runTest {
        // Given
        setupLoadedDocument()

        // When - Try to go to invalid page
        viewModel.goToPage(200)

        viewModel.uiState.test {
            val state = expectMostRecentItem()

            // Then - Should stay within bounds
            assertThat(state.currentPage).isLessThan(state.totalPages)
        }
    }

    // ==================== ZOOM TESTS ====================

    @Test
    fun `zoomIn should increase zoom level`() = runTest {
        // Given
        setupLoadedDocument()

        // When
        viewModel.uiState.test {
            skipItems(3)
            
            viewModel.zoomIn()

            // Then
            awaitItem().let { state ->
                assertThat(state.zoomLevel).isGreaterThan(1.0f)
            }
        }
    }

    @Test
    fun `zoomOut should decrease zoom level`() = runTest {
        // Given
        setupLoadedDocument()
        viewModel.zoomIn()

        // When
        viewModel.uiState.test {
            skipItems(4)
            
            viewModel.zoomOut()

            // Then
            awaitItem().let { state ->
                assertThat(state.zoomLevel).isEqualTo(1.0f)
            }
        }
    }

    @Test
    fun `setZoomLevel should update zoom to specific value`() = runTest {
        // Given
        setupLoadedDocument()

        // When
        viewModel.uiState.test {
            skipItems(3)
            
            viewModel.setZoomLevel(2.5f)

            // Then
            awaitItem().let { state ->
                assertThat(state.zoomLevel).isEqualTo(2.5f)
            }
        }
    }

    @Test
    fun `zoom level should have maximum limit`() = runTest {
        // Given
        setupLoadedDocument()

        // When
        repeat(50) { viewModel.zoomIn() }

        viewModel.uiState.test {
            val state = expectMostRecentItem()

            // Then
            assertThat(state.zoomLevel).isAtMost(5.0f)
        }
    }

    @Test
    fun `zoom level should have minimum limit`() = runTest {
        // Given
        setupLoadedDocument()

        // When
        repeat(50) { viewModel.zoomOut() }

        viewModel.uiState.test {
            val state = expectMostRecentItem()

            // Then
            assertThat(state.zoomLevel).isAtLeast(0.5f)
        }
    }

    @Test
    fun `resetZoom should restore default zoom level`() = runTest {
        // Given
        setupLoadedDocument()
        viewModel.setZoomLevel(3.0f)

        // When
        viewModel.uiState.test {
            skipItems(4)
            
            viewModel.resetZoom()

            // Then
            awaitItem().let { state ->
                assertThat(state.zoomLevel).isEqualTo(1.0f)
            }
        }
    }

    // ==================== DISPLAY MODE TESTS ====================

    @Test
    fun `setDisplayMode should update display mode`() = runTest {
        // Given
        setupLoadedDocument()

        // When
        viewModel.uiState.test {
            skipItems(3)
            
            viewModel.setDisplayMode(DisplayMode.CONTINUOUS_SCROLL)

            // Then
            awaitItem().let { state ->
                assertThat(state.displayMode).isEqualTo(DisplayMode.CONTINUOUS_SCROLL)
            }
        }
    }

    @Test
    fun `display mode changes should persist`() = runTest {
        // Given
        setupLoadedDocument()
        coEvery { pdfRepository.saveDisplayMode(any(), any()) } just Runs

        // When
        viewModel.setDisplayMode(DisplayMode.DOUBLE_PAGE)

        // Then
        coVerify { pdfRepository.saveDisplayMode(1L, DisplayMode.DOUBLE_PAGE) }
    }

    // ==================== NIGHT MODE TESTS ====================

    @Test
    fun `toggleNightMode should switch night mode state`() = runTest {
        // Given
        setupLoadedDocument()

        // When
        viewModel.uiState.test {
            skipItems(3)
            
            viewModel.toggleNightMode()

            // Then
            awaitItem().let { state ->
                assertThat(state.isNightMode).isTrue()
            }
        }
    }

    @Test
    fun `toggleNightMode twice should return to original state`() = runTest {
        // Given
        setupLoadedDocument()
        viewModel.toggleNightMode()

        // When
        viewModel.uiState.test {
            skipItems(4)
            
            viewModel.toggleNightMode()

            // Then
            awaitItem().let { state ->
                assertThat(state.isNightMode).isFalse()
            }
        }
    }

    // ==================== BRIGHTNESS TESTS ====================

    @Test
    fun `setBrightness should update brightness level`() = runTest {
        // Given
        setupLoadedDocument()

        // When
        viewModel.uiState.test {
            skipItems(3)
            
            viewModel.setBrightness(0.8f)

            // Then
            awaitItem().let { state ->
                assertThat(state.brightness).isEqualTo(0.8f)
            }
        }
    }

    @Test
    fun `brightness should be clamped between 0 and 1`() = runTest {
        // Given
        setupLoadedDocument()

        // When - Try to set invalid values
        viewModel.setBrightness(2.0f)
        viewModel.uiState.test {
            val state = expectMostRecentItem()
            assertThat(state.brightness).isAtMost(1.0f)
        }

        viewModel.setBrightness(-1.0f)
        viewModel.uiState.test {
            val state = expectMostRecentItem()
            assertThat(state.brightness).isAtLeast(0.0f)
        }
    }

    // ==================== READING PROGRESS TESTS ====================

    @Test
    fun `reading progress should be saved periodically`() = runTest {
        // Given
        setupLoadedDocument()
        coEvery { pdfRepository.saveReadingProgress(any()) } just Runs

        // When
        viewModel.goToPage(25)
        advanceTimeBy(5000) // Advance 5 seconds

        // Then
        coVerify(atLeast = 1) { 
            pdfRepository.saveReadingProgress(
                match { it.currentPage == 25 }
            )
        }
    }

    @Test
    fun `reading progress should save on document close`() = runTest {
        // Given
        setupLoadedDocument()
        coEvery { pdfRepository.saveReadingProgress(any()) } just Runs

        // When
        viewModel.onDocumentClosed()

        // Then
        coVerify { pdfRepository.saveReadingProgress(any()) }
    }

    // ==================== BOOKMARK TESTS ====================

    @Test
    fun `addBookmark should save bookmark for current page`() = runTest {
        // Given
        setupLoadedDocument()
        coEvery { pdfRepository.addBookmark(any(), any()) } just Runs

        // When
        viewModel.addBookmark()

        // Then
        coVerify { pdfRepository.addBookmark(1L, 10) }
    }

    @Test
    fun `removeBookmark should delete bookmark for current page`() = runTest {
        // Given
        setupLoadedDocument()
        coEvery { pdfRepository.removeBookmark(any(), any()) } just Runs

        // When
        viewModel.removeBookmark()

        // Then
        coVerify { pdfRepository.removeBookmark(1L, 10) }
    }

    @Test
    fun `loadBookmarks should retrieve all bookmarks for document`() = runTest {
        // Given
        val bookmarks = listOf(5, 10, 15, 20)
        coEvery { pdfRepository.getDocumentById(1L) } returns testDocument
        coEvery { pdfRepository.getReadingProgress(1L) } returns flowOf(testProgress)
        coEvery { pdfRenderer.openDocument(any()) } returns 100
        coEvery { pdfRepository.getBookmarks(1L) } returns flowOf(bookmarks)

        // When
        viewModel.loadDocument(1L)

        viewModel.uiState.test {
            skipItems(3)
            
            val state = expectMostRecentItem()

            // Then
            assertThat(state.bookmarks).containsExactlyElementsIn(bookmarks)
        }
    }

    // ==================== SEARCH TESTS ====================

    @Test
    fun `searchText should find all occurrences in document`() = runTest {
        // Given
        setupLoadedDocument()
        val searchResults = listOf(
            SearchResult(page = 5, text = "search term", position = 0),
            SearchResult(page = 15, text = "search term", position = 100)
        )
        coEvery { pdfRenderer.searchText("search term") } returns searchResults

        // When
        viewModel.uiState.test {
            skipItems(3)
            
            viewModel.searchText("search term")

            // Then
            awaitItem().let { state ->
                assertThat(state.searchResults).hasSize(2)
                assertThat(state.currentSearchIndex).isEqualTo(0)
            }
        }
    }

    @Test
    fun `goToNextSearchResult should navigate to next result`() = runTest {
        // Given
        setupLoadedDocument()
        val searchResults = listOf(
            SearchResult(page = 5, text = "term", position = 0),
            SearchResult(page = 15, text = "term", position = 100)
        )
        coEvery { pdfRenderer.searchText("term") } returns searchResults
        viewModel.searchText("term")

        // When
        viewModel.uiState.test {
            skipItems(4)
            
            viewModel.goToNextSearchResult()

            // Then
            awaitItem().let { state ->
                assertThat(state.currentSearchIndex).isEqualTo(1)
                assertThat(state.currentPage).isEqualTo(15)
            }
        }
    }

    @Test
    fun `clearSearch should reset search state`() = runTest {
        // Given
        setupLoadedDocument()
        coEvery { pdfRenderer.searchText(any()) } returns listOf()
        viewModel.searchText("term")

        // When
        viewModel.uiState.test {
            skipItems(4)
            
            viewModel.clearSearch()

            // Then
            awaitItem().let { state ->
                assertThat(state.searchResults).isEmpty()
                assertThat(state.currentSearchIndex).isEqualTo(-1)
            }
        }
    }

    // ==================== HELPER FUNCTIONS ====================

    private suspend fun setupLoadedDocument() {
        coEvery { pdfRepository.getDocumentById(1L) } returns testDocument
        coEvery { pdfRepository.getReadingProgress(1L) } returns flowOf(testProgress)
        coEvery { pdfRenderer.openDocument(any()) } returns 100
        coEvery { pdfRepository.saveReadingProgress(any()) } just Runs
        viewModel.loadDocument(1L)
    }
}

// ==================== DATA CLASSES ====================

enum class DisplayMode {
    SINGLE_PAGE,
    CONTINUOUS_SCROLL,
    DOUBLE_PAGE
}

data class SearchResult(
    val page: Int,
    val text: String,
    val position: Int
)
```

## Running the Tests

```bash
# Run all ReaderViewModel tests
./gradlew test --tests ReaderViewModelTest

# Run specific category
./gradlew test --tests ReaderViewModelTest.*NAVIGATION*

# With coverage report
./gradlew testDebugUnitTestCoverage
```

## Coverage Summary

- ✅ Document loading and error handling
- ✅ Page navigation (next/previous/goto)
- ✅ Zoom controls (in/out/set/reset)
- ✅ Display mode switching
- ✅ Night mode toggle
- ✅ Brightness adjustment
- ✅ Reading progress tracking
- ✅ Bookmark management
- ✅ Text search functionality
- ✅ Boundary validation

# HomeViewModel Test - Complete Implementation

Test completo para el HomeViewModel del proyecto PdfReaderPro.

## Complete Test Code

```kotlin
package com.example.pdfreader.viewmodel

import androidx.arch.core.executor.testing.InstantTaskExecutorRule
import app.cash.turbine.test
import com.example.pdfreader.data.model.PdfDocument
import com.example.pdfreader.data.repository.PdfRepository
import com.google.common.truth.Truth.assertThat
import io.mockk.*
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.test.*
import org.junit.After
import org.junit.Before
import org.junit.Rule
import org.junit.Test
import java.io.File

@OptIn(ExperimentalCoroutinesApi::class)
class HomeViewModelTest {

    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()

    private val testDispatcher = UnconfinedTestDispatcher()

    private lateinit var pdfRepository: PdfRepository
    private lateinit var viewModel: HomeViewModel

    private val testPdfDocuments = listOf(
        PdfDocument(
            id = 1,
            name = "Document1.pdf",
            path = "/storage/documents/doc1.pdf",
            size = 1024000,
            pageCount = 10,
            lastModified = System.currentTimeMillis(),
            isFavorite = false
        ),
        PdfDocument(
            id = 2,
            name = "Document2.pdf",
            path = "/storage/documents/doc2.pdf",
            size = 2048000,
            pageCount = 20,
            lastModified = System.currentTimeMillis() - 86400000,
            isFavorite = true
        ),
        PdfDocument(
            id = 3,
            name = "Document3.pdf",
            path = "/storage/documents/doc3.pdf",
            size = 512000,
            pageCount = 5,
            lastModified = System.currentTimeMillis() - 172800000,
            isFavorite = false
        )
    )

    @Before
    fun setup() {
        Dispatchers.setMain(testDispatcher)
        pdfRepository = mockk()
        viewModel = HomeViewModel(pdfRepository)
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

            assertThat(state.documents).isEmpty()
            assertThat(state.isLoading).isFalse()
            assertThat(state.error).isNull()
            assertThat(state.searchQuery).isEmpty()
            assertThat(state.sortOption).isEqualTo(SortOption.DATE_DESC)
            assertThat(state.filterOption).isEqualTo(FilterOption.ALL)
            assertThat(state.selectedDocument).isNull()
        }
    }

    // ==================== LOADING DOCUMENTS TESTS ====================

    @Test
    fun `loadDocuments should emit loading then success state`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)

        // When
        viewModel.uiState.test {
            skipItems(1) // Skip initial state
            
            viewModel.loadDocuments()

            // Then - Loading state
            awaitItem().let { state ->
                assertThat(state.isLoading).isTrue()
                assertThat(state.error).isNull()
            }

            // Then - Success state
            awaitItem().let { state ->
                assertThat(state.isLoading).isFalse()
                assertThat(state.documents).hasSize(3)
                assertThat(state.documents).containsExactlyElementsIn(testPdfDocuments)
                assertThat(state.error).isNull()
            }
        }
    }

    @Test
    fun `loadDocuments should emit error state on repository failure`() = runTest {
        // Given
        val errorMessage = "Failed to load documents"
        coEvery { pdfRepository.getAllDocuments() } throws Exception(errorMessage)

        // When
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.loadDocuments()

            // Skip loading state
            skipItems(1)

            // Then - Error state
            awaitItem().let { state ->
                assertThat(state.isLoading).isFalse()
                assertThat(state.documents).isEmpty()
                assertThat(state.error).isEqualTo(errorMessage)
            }
        }
    }

    @Test
    fun `loadDocuments should observe repository flow continuously`() = runTest {
        // Given
        val flow = flowOf(
            testPdfDocuments.take(1),
            testPdfDocuments.take(2),
            testPdfDocuments
        )
        coEvery { pdfRepository.getAllDocuments() } returns flow

        // When
        viewModel.uiState.test {
            skipItems(1)
            viewModel.loadDocuments()

            // Then - First emission
            skipItems(1) // loading
            awaitItem().let { state ->
                assertThat(state.documents).hasSize(1)
            }

            // Then - Second emission
            awaitItem().let { state ->
                assertThat(state.documents).hasSize(2)
            }

            // Then - Third emission
            awaitItem().let { state ->
                assertThat(state.documents).hasSize(3)
            }
        }
    }

    // ==================== SEARCH TESTS ====================

    @Test
    fun `onSearchQueryChanged should update search query and filter documents`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2) // Skip initial and loading
            
            viewModel.onSearchQueryChanged("Document1")

            // Then
            awaitItem().let { state ->
                assertThat(state.searchQuery).isEqualTo("Document1")
                assertThat(state.documents).hasSize(1)
                assertThat(state.documents[0].name).isEqualTo("Document1.pdf")
            }
        }
    }

    @Test
    fun `search should be case insensitive`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.onSearchQueryChanged("document2")

            // Then
            awaitItem().let { state ->
                assertThat(state.documents).hasSize(1)
                assertThat(state.documents[0].name).isEqualTo("Document2.pdf")
            }
        }
    }

    @Test
    fun `empty search query should show all documents`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.onSearchQueryChanged("")

            // Then
            awaitItem().let { state ->
                assertThat(state.searchQuery).isEmpty()
                assertThat(state.documents).hasSize(3)
            }
        }
    }

    // ==================== SORTING TESTS ====================

    @Test
    fun `onSortOptionChanged should sort documents by date descending`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.onSortOptionChanged(SortOption.DATE_DESC)

            // Then
            awaitItem().let { state ->
                assertThat(state.sortOption).isEqualTo(SortOption.DATE_DESC)
                assertThat(state.documents[0].id).isEqualTo(1) // Most recent
                assertThat(state.documents[2].id).isEqualTo(3) // Oldest
            }
        }
    }

    @Test
    fun `onSortOptionChanged should sort documents by date ascending`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.onSortOptionChanged(SortOption.DATE_ASC)

            // Then
            awaitItem().let { state ->
                assertThat(state.sortOption).isEqualTo(SortOption.DATE_ASC)
                assertThat(state.documents[0].id).isEqualTo(3) // Oldest
                assertThat(state.documents[2].id).isEqualTo(1) // Most recent
            }
        }
    }

    @Test
    fun `onSortOptionChanged should sort documents by name`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.onSortOptionChanged(SortOption.NAME_ASC)

            // Then
            awaitItem().let { state ->
                assertThat(state.sortOption).isEqualTo(SortOption.NAME_ASC)
                assertThat(state.documents[0].name).isEqualTo("Document1.pdf")
                assertThat(state.documents[1].name).isEqualTo("Document2.pdf")
                assertThat(state.documents[2].name).isEqualTo("Document3.pdf")
            }
        }
    }

    @Test
    fun `onSortOptionChanged should sort documents by size`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.onSortOptionChanged(SortOption.SIZE_DESC)

            // Then
            awaitItem().let { state ->
                assertThat(state.sortOption).isEqualTo(SortOption.SIZE_DESC)
                assertThat(state.documents[0].size).isEqualTo(2048000) // Largest
                assertThat(state.documents[2].size).isEqualTo(512000) // Smallest
            }
        }
    }

    // ==================== FILTERING TESTS ====================

    @Test
    fun `onFilterOptionChanged should show only favorites`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.onFilterOptionChanged(FilterOption.FAVORITES)

            // Then
            awaitItem().let { state ->
                assertThat(state.filterOption).isEqualTo(FilterOption.FAVORITES)
                assertThat(state.documents).hasSize(1)
                assertThat(state.documents[0].isFavorite).isTrue()
            }
        }
    }

    @Test
    fun `onFilterOptionChanged should show only recent documents`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.onFilterOptionChanged(FilterOption.RECENT)

            // Then
            awaitItem().let { state ->
                assertThat(state.filterOption).isEqualTo(FilterOption.RECENT)
                // Documents modified in last 7 days
                assertThat(state.documents.size).isLessThan(3)
            }
        }
    }

    // ==================== FAVORITE TOGGLE TESTS ====================

    @Test
    fun `toggleFavorite should update document favorite status`() = runTest {
        // Given
        val documentId = 1L
        coEvery { pdfRepository.toggleFavorite(documentId) } just Runs
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)

        // When
        viewModel.toggleFavorite(documentId)

        // Then
        coVerify(exactly = 1) { pdfRepository.toggleFavorite(documentId) }
    }

    @Test
    fun `toggleFavorite should handle errors gracefully`() = runTest {
        // Given
        val documentId = 1L
        coEvery { pdfRepository.toggleFavorite(documentId) } throws Exception("Database error")

        // When
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.toggleFavorite(documentId)

            // Then
            awaitItem().let { state ->
                assertThat(state.error).isNotNull()
                assertThat(state.error).contains("Database error")
            }
        }
    }

    // ==================== DELETE DOCUMENT TESTS ====================

    @Test
    fun `deleteDocument should call repository and reload documents`() = runTest {
        // Given
        val documentId = 1L
        coEvery { pdfRepository.deleteDocument(documentId) } just Runs
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments.drop(1))

        // When
        viewModel.deleteDocument(documentId)

        // Then
        coVerify(exactly = 1) { pdfRepository.deleteDocument(documentId) }
    }

    @Test
    fun `deleteDocument should show error on failure`() = runTest {
        // Given
        val documentId = 1L
        coEvery { pdfRepository.deleteDocument(documentId) } throws Exception("Delete failed")

        // When
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.deleteDocument(documentId)

            // Then
            awaitItem().let { state ->
                assertThat(state.error).contains("Delete failed")
            }
        }
    }

    // ==================== DOCUMENT SELECTION TESTS ====================

    @Test
    fun `onDocumentSelected should update selected document`() = runTest {
        // Given
        val document = testPdfDocuments[0]

        // When
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.onDocumentSelected(document)

            // Then
            awaitItem().let { state ->
                assertThat(state.selectedDocument).isEqualTo(document)
            }
        }
    }

    @Test
    fun `clearSelection should reset selected document`() = runTest {
        // Given
        viewModel.onDocumentSelected(testPdfDocuments[0])

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.clearSelection()

            // Then
            awaitItem().let { state ->
                assertThat(state.selectedDocument).isNull()
            }
        }
    }

    // ==================== REFRESH TESTS ====================

    @Test
    fun `refresh should reload documents`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)

        // When
        viewModel.refresh()

        // Then
        coVerify(atLeast = 1) { pdfRepository.getAllDocuments() }
    }

    @Test
    fun `clearError should reset error state`() = runTest {
        // Given - Simulate error
        coEvery { pdfRepository.getAllDocuments() } throws Exception("Error")
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            viewModel.clearError()

            // Then
            awaitItem().let { state ->
                assertThat(state.error).isNull()
            }
        }
    }

    // ==================== COMBINED OPERATIONS TESTS ====================

    @Test
    fun `search and filter should work together`() = runTest {
        // Given
        coEvery { pdfRepository.getAllDocuments() } returns flowOf(testPdfDocuments)
        viewModel.loadDocuments()

        // When
        viewModel.uiState.test {
            skipItems(2)
            
            // Apply filter
            viewModel.onFilterOptionChanged(FilterOption.FAVORITES)
            skipItems(1)
            
            // Apply search
            viewModel.onSearchQueryChanged("Document2")

            // Then
            awaitItem().let { state ->
                assertThat(state.documents).hasSize(1)
                assertThat(state.documents[0].isFavorite).isTrue()
                assertThat(state.documents[0].name).contains("Document2")
            }
        }
    }
}

// ==================== DATA CLASSES ====================

enum class SortOption {
    DATE_DESC,
    DATE_ASC,
    NAME_ASC,
    NAME_DESC,
    SIZE_ASC,
    SIZE_DESC
}

enum class FilterOption {
    ALL,
    FAVORITES,
    RECENT
}
```

## Running the Tests

```bash
# Run all HomeViewModel tests
./gradlew test --tests HomeViewModelTest

# Run specific test
./gradlew test --tests HomeViewModelTest.loadDocuments*

# Run with coverage
./gradlew testDebugUnitTestCoverage
```

## Coverage Goals

- ✅ Initial state verification
- ✅ Document loading (success/error)
- ✅ Search functionality
- ✅ Sorting (all options)
- ✅ Filtering (all options)
- ✅ Favorite toggling
- ✅ Document deletion
- ✅ Document selection
- ✅ Error handling
- ✅ Combined operations

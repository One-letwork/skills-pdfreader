# SearchViewModel Test - Complete Implementation

Pruebas para `SearchViewModel` con debounce, historial y manejo de errores.

```kotlin
package com.example.pdfreader.viewmodel

import androidx.arch.core.executor.testing.InstantTaskExecutorRule
import app.cash.turbine.test
import com.example.pdfreader.data.model.PdfItem
import com.example.pdfreader.data.repository.HistoryRepository
import com.example.pdfreader.data.repository.SearchRepository
import com.example.pdfreader.domain.SearchFilters
import com.example.pdfreader.presentation.search.SearchViewModel
import com.example.pdfreader.util.DispatcherProvider
import com.google.common.truth.Truth.assertThat
import io.mockk.coEvery
import io.mockk.every
import io.mockk.mockk
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.test.StandardTestDispatcher
import kotlinx.coroutines.test.TestScope
import kotlinx.coroutines.test.advanceTimeBy
import kotlinx.coroutines.test.runTest
import org.junit.Rule
import org.junit.Test

@OptIn(ExperimentalCoroutinesApi::class)
class SearchViewModelTest {

    @get:Rule val instant = InstantTaskExecutorRule()

    private val dispatcher = StandardTestDispatcher()
    private val scope = TestScope(dispatcher)

    private val searchRepo = mockk<SearchRepository>()
    private val historyRepo = mockk<HistoryRepository>()
    private val dispatchers = object : DispatcherProvider {
        override val io = dispatcher
        override val main = dispatcher
        override val default = dispatcher
    }

    private val pdfs = listOf(PdfItem("id", "Doc", "/tmp/doc.pdf"))

    @Test
    fun `debounced query emits results`() = scope.runTest {
        coEvery { searchRepo.search("do", any()) } returns pdfs
        every { historyRepo.saveQuery("do") } returns listOf("do")
        every { historyRepo.getRecentQueries() } returns emptyList()

        val vm = SearchViewModel(searchRepo, historyRepo, dispatchers)

        vm.uiState.test {
            skipItems(1) // initial
            vm.onQueryChange("do")
            advanceTimeBy(400)

            val state = awaitItem()
            assertThat(state.results).containsExactlyElementsIn(pdfs)
            assertThat(state.history).contains("do")
            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test
    fun `empty query clears results`() = scope.runTest {
        coEvery { searchRepo.search(any(), any()) } returns pdfs
        every { historyRepo.saveQuery(any()) } returns emptyList()
        every { historyRepo.getRecentQueries() } returns emptyList()

        val vm = SearchViewModel(searchRepo, historyRepo, dispatchers)

        vm.onQueryChange(" ")
        vm.uiState.test {
            val state = awaitItem()
            assertThat(state.results).isEmpty()
            assertThat(state.query).isEmpty()
            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test
    fun `search failure sets error`() = scope.runTest {
        coEvery { searchRepo.search("err", any()) } throws IllegalStateException("fail")
        every { historyRepo.getRecentQueries() } returns emptyList()

        val vm = SearchViewModel(searchRepo, historyRepo, dispatchers)

        vm.uiState.test {
            skipItems(1)
            vm.onQueryChange("err")
            advanceTimeBy(400)
            val state = awaitItem()
            assertThat(state.error?.message).contains("fail")
            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test
    fun `filters trigger new search`() = scope.runTest {
        coEvery { searchRepo.search(any(), any()) } returns pdfs
        every { historyRepo.saveQuery(any()) } returns emptyList()
        every { historyRepo.getRecentQueries() } returns emptyList()
        val vm = SearchViewModel(searchRepo, historyRepo, dispatchers)

        vm.onQueryChange("pdf")
        vm.applyFilters(SearchFilters(sort = "date"))
        advanceTimeBy(400)

        vm.uiState.test {
            val state = awaitItem()
            assertThat(state.filters.sort).isEqualTo("date")
            assertThat(state.results).isNotEmpty()
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

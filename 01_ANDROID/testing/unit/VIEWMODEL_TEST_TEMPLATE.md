# ViewModel Test Template

Template genérico para testing de ViewModels con Coroutines, MockK y Turbine.

## Dependencies (build.gradle.kts)

```kotlin
testImplementation("junit:junit:4.13.2")
testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.7.3")
testImplementation("androidx.arch.core:core-testing:2.2.0")
testImplementation("io.mockk:mockk:1.13.8")
testImplementation("app.cash.turbine:turbine:1.0.0")
testImplementation("com.google.truth:truth:1.1.5")
```

## Template Code

```kotlin
package com.example.pdfreader.viewmodel

import androidx.arch.core.executor.testing.InstantTaskExecutorRule
import app.cash.turbine.test
import com.google.common.truth.Truth.assertThat
import io.mockk.*
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.test.*
import org.junit.After
import org.junit.Before
import org.junit.Rule
import org.junit.Test

/**
 * Template for ViewModel tests
 * 
 * Replace [Name] with your ViewModel name
 * Replace [Repository] with your repository interface
 * Replace [State] with your UI state class
 */
@OptIn(ExperimentalCoroutinesApi::class)
class [Name]ViewModelTest {

    // Execute tasks synchronously
    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()

    // Test dispatcher for coroutines
    private val testDispatcher = UnconfinedTestDispatcher()

    // Mock dependencies
    private lateinit var repository: [Repository]
    
    // System under test
    private lateinit var viewModel: [Name]ViewModel

    @Before
    fun setup() {
        Dispatchers.setMain(testDispatcher)
        
        // Initialize mocks
        repository = mockk()
        
        // Create ViewModel
        viewModel = [Name]ViewModel(repository)
    }

    @After
    fun tearDown() {
        Dispatchers.resetMain()
        clearAllMocks()
    }

    // ==================== INITIAL STATE TESTS ====================

    @Test
    fun `initial state should be correct`() = runTest {
        // Given: ViewModel is created
        
        // When: Collecting state
        viewModel.uiState.test {
            val state = awaitItem()
            
            // Then: State should have initial values
            assertThat(state.isLoading).isFalse()
            assertThat(state.error).isNull()
            assertThat(state.data).isEmpty()
        }
    }

    // ==================== DATA LOADING TESTS ====================

    @Test
    fun `loadData should emit loading state then success`() = runTest {
        // Given: Repository returns data
        val expectedData = listOf(/* test data */)
        coEvery { repository.getData() } returns flowOf(expectedData)

        // When: Loading data
        viewModel.uiState.test {
            // Skip initial state
            skipItems(1)
            
            viewModel.loadData()

            // Then: Should emit loading state
            awaitItem().let { state ->
                assertThat(state.isLoading).isTrue()
            }

            // Then: Should emit success state with data
            awaitItem().let { state ->
                assertThat(state.isLoading).isFalse()
                assertThat(state.data).isEqualTo(expectedData)
                assertThat(state.error).isNull()
            }
        }
    }

    @Test
    fun `loadData should emit error state on failure`() = runTest {
        // Given: Repository throws exception
        val errorMessage = "Network error"
        coEvery { repository.getData() } throws Exception(errorMessage)

        // When: Loading data
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.loadData()

            // Skip loading state
            skipItems(1)

            // Then: Should emit error state
            awaitItem().let { state ->
                assertThat(state.isLoading).isFalse()
                assertThat(state.error).contains(errorMessage)
            }
        }
    }

    // ==================== USER ACTION TESTS ====================

    @Test
    fun `onUserAction should call repository with correct parameters`() = runTest {
        // Given: Repository is mocked
        val itemId = 123
        coEvery { repository.performAction(itemId) } returns Unit

        // When: User performs action
        viewModel.onUserAction(itemId)

        // Then: Repository method should be called
        coVerify(exactly = 1) { repository.performAction(itemId) }
    }

    @Test
    fun `onUserAction should update state on success`() = runTest {
        // Given: Repository completes successfully
        coEvery { repository.performAction(any()) } returns Unit

        // When: User performs action
        viewModel.uiState.test {
            skipItems(1) // Skip initial
            
            viewModel.onUserAction(123)

            // Then: State should be updated
            awaitItem().let { state ->
                assertThat(state.actionCompleted).isTrue()
            }
        }
    }

    // ==================== VALIDATION TESTS ====================

    @Test
    fun `validateInput should return true for valid input`() {
        // Given: Valid input
        val validInput = "valid data"

        // When: Validating
        val result = viewModel.validateInput(validInput)

        // Then: Should return true
        assertThat(result).isTrue()
    }

    @Test
    fun `validateInput should return false for invalid input`() {
        // Given: Invalid input
        val invalidInput = ""

        // When: Validating
        val result = viewModel.validateInput(invalidInput)

        // Then: Should return false
        assertThat(result).isFalse()
    }

    // ==================== FLOW COLLECTION TESTS ====================

    @Test
    fun `repository flow should be collected and transformed`() = runTest {
        // Given: Repository emits multiple items
        val items = listOf("Item1", "Item2", "Item3")
        coEvery { repository.observeData() } returns flowOf(items)

        // When: ViewModel collects repository flow
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.startObserving()

            // Then: State should reflect transformed data
            awaitItem().let { state ->
                assertThat(state.displayItems).hasSize(3)
                assertThat(state.displayItems).containsExactlyElementsIn(items)
            }
        }
    }

    // ==================== CANCELLATION TESTS ====================

    @Test
    fun `onCleared should cancel ongoing operations`() = runTest {
        // Given: Long running operation
        coEvery { repository.longOperation() } coAnswers {
            delay(10000)
            "result"
        }

        // When: Starting operation and clearing ViewModel
        viewModel.startLongOperation()
        viewModel.onCleared() // Simulate ViewModel being cleared

        // Then: Operation should be cancelled (verify in logs or side effects)
        // Note: This test verifies that cancellation happens properly
        coVerify(exactly = 1) { repository.longOperation() }
    }

    // ==================== ERROR RECOVERY TESTS ====================

    @Test
    fun `retry should clear error and reload data`() = runTest {
        // Given: Initial error state
        coEvery { repository.getData() } throws Exception("Error")
        
        viewModel.uiState.test {
            skipItems(1)
            viewModel.loadData()
            skipItems(2) // Skip loading and error

            // When: Retrying with success
            coEvery { repository.getData() } returns flowOf(listOf("data"))
            viewModel.retry()

            // Then: Error should be cleared and data loaded
            skipItems(1) // Skip loading
            awaitItem().let { state ->
                assertThat(state.error).isNull()
                assertThat(state.data).isNotEmpty()
            }
        }
    }

    // ==================== DEBOUNCE/THROTTLE TESTS ====================

    @Test
    fun `search query should be debounced`() = runTest {
        // Given: Multiple rapid search queries
        coEvery { repository.search(any()) } returns flowOf(emptyList())

        // When: Typing rapidly
        viewModel.onSearchQueryChanged("a")
        viewModel.onSearchQueryChanged("ab")
        viewModel.onSearchQueryChanged("abc")
        
        // Advance time past debounce delay
        advanceTimeBy(500)

        // Then: Repository should only be called once with final query
        coVerify(exactly = 1) { repository.search("abc") }
    }

    // ==================== COMPLEX STATE TESTS ====================

    @Test
    fun `multiple operations should update state correctly`() = runTest {
        // Given: Multiple operations
        coEvery { repository.operation1() } returns "result1"
        coEvery { repository.operation2() } returns "result2"

        // When: Executing operations
        viewModel.uiState.test {
            skipItems(1)
            
            viewModel.executeOperation1()
            awaitItem().let { state ->
                assertThat(state.result1).isEqualTo("result1")
            }
            
            viewModel.executeOperation2()
            awaitItem().let { state ->
                assertThat(state.result2).isEqualTo("result2")
            }
        }
    }
}
```

## Best Practices

1. **Use `runTest`** - For testing coroutines
2. **Use `Turbine`** - For testing Flows
3. **Use `Truth`** - For readable assertions
4. **Use `MockK`** - For mocking dependencies
5. **Test one thing** - Each test should verify one behavior
6. **Use descriptive names** - Test names should describe the scenario
7. **AAA Pattern** - Arrange, Act, Assert
8. **Clean up** - Use `@After` to reset state

## Common Patterns

### Testing StateFlow
```kotlin
viewModel.uiState.test {
    val state = awaitItem()
    assertThat(state.property).isEqualTo(expected)
}
```

### Testing suspend functions
```kotlin
coEvery { repository.suspendFunction() } returns result
coVerify { repository.suspendFunction() }
```

### Testing Flow transformations
```kotlin
repository.flow
    .map { transform(it) }
    .test {
        assertThat(awaitItem()).isEqualTo(expected)
    }
```

### Advancing virtual time
```kotlin
viewModel.startTimer()
advanceTimeBy(1000)
// Verify timer state
```

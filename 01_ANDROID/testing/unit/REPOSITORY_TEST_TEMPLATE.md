# Repository Test Template

Template genérico para testing de Repositories con Room DAO y data sources.

## Dependencies

```kotlin
testImplementation("junit:junit:4.13.2")
testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.7.3")
testImplementation("io.mockk:mockk:1.13.8")
testImplementation("app.cash.turbine:turbine:1.0.0")
testImplementation("com.google.truth:truth:1.1.5")
```

## Template Code

```kotlin
package com.example.pdfreader.data.repository

import app.cash.turbine.test
import com.google.common.truth.Truth.assertThat
import io.mockk.*
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.test.*
import org.junit.After
import org.junit.Before
import org.junit.Test

@OptIn(ExperimentalCoroutinesApi::class)
class [Name]RepositoryTest {

    private val testDispatcher = UnconfinedTestDispatcher()

    // Mock dependencies
    private lateinit var localDataSource: [LocalDataSource]
    private lateinit var remoteDataSource: [RemoteDataSource]
    private lateinit var dao: [DAO]

    // System under test
    private lateinit var repository: [Name]Repository

    @Before
    fun setup() {
        Dispatchers.setMain(testDispatcher)
        
        // Initialize mocks
        localDataSource = mockk()
        remoteDataSource = mockk()
        dao = mockk()
        
        // Create repository
        repository = [Name]RepositoryImpl(
            localDataSource = localDataSource,
            remoteDataSource = remoteDataSource,
            dao = dao,
            ioDispatcher = testDispatcher
        )
    }

    @After
    fun tearDown() {
        Dispatchers.resetMain()
        clearAllMocks()
    }

    // ==================== GET ALL TESTS ====================

    @Test
    fun `getAll should return data from local source`() = runTest {
        // Given
        val expectedData = listOf(/* test data */)
        every { dao.getAll() } returns flowOf(expectedData)

        // When
        val result = repository.getAll()

        // Then
        result.test {
            assertThat(awaitItem()).isEqualTo(expectedData)
            awaitComplete()
        }
    }

    @Test
    fun `getAll should return empty list when no data exists`() = runTest {
        // Given
        every { dao.getAll() } returns flowOf(emptyList())

        // When
        val result = repository.getAll()

        // Then
        result.test {
            assertThat(awaitItem()).isEmpty()
            awaitComplete()
        }
    }

    // ==================== GET BY ID TESTS ====================

    @Test
    fun `getById should return item from local source`() = runTest {
        // Given
        val itemId = 1L
        val expectedItem = /* test item */
        coEvery { dao.getById(itemId) } returns expectedItem

        // When
        val result = repository.getById(itemId)

        // Then
        assertThat(result).isEqualTo(expectedItem)
    }

    @Test
    fun `getById should return null when item not found`() = runTest {
        // Given
        val itemId = 999L
        coEvery { dao.getById(itemId) } returns null

        // When
        val result = repository.getById(itemId)

        // Then
        assertThat(result).isNull()
    }

    // ==================== INSERT TESTS ====================

    @Test
    fun `insert should save item to local source`() = runTest {
        // Given
        val item = /* test item */
        coEvery { dao.insert(item) } returns 1L

        // When
        val result = repository.insert(item)

        // Then
        assertThat(result).isEqualTo(1L)
        coVerify(exactly = 1) { dao.insert(item) }
    }

    @Test
    fun `insert should validate item before saving`() = runTest {
        // Given
        val invalidItem = /* invalid item */

        // When/Then
        try {
            repository.insert(invalidItem)
            fail("Should throw validation exception")
        } catch (e: ValidationException) {
            assertThat(e.message).contains("Invalid")
        }

        // Verify dao was never called
        coVerify(exactly = 0) { dao.insert(any()) }
    }

    @Test
    fun `insertAll should save multiple items`() = runTest {
        // Given
        val items = listOf(/* test items */)
        coEvery { dao.insertAll(items) } returns listOf(1L, 2L, 3L)

        // When
        val result = repository.insertAll(items)

        // Then
        assertThat(result).hasSize(3)
        coVerify(exactly = 1) { dao.insertAll(items) }
    }

    // ==================== UPDATE TESTS ====================

    @Test
    fun `update should modify existing item`() = runTest {
        // Given
        val item = /* test item with id = 1 */
        coEvery { dao.update(item) } returns 1

        // When
        repository.update(item)

        // Then
        coVerify(exactly = 1) { dao.update(item) }
    }

    @Test
    fun `update should throw exception when item not found`() = runTest {
        // Given
        val item = /* test item */
        coEvery { dao.update(item) } returns 0

        // When/Then
        try {
            repository.update(item)
            fail("Should throw NotFoundException")
        } catch (e: NotFoundException) {
            assertThat(e.message).contains("not found")
        }
    }

    // ==================== DELETE TESTS ====================

    @Test
    fun `delete should remove item from local source`() = runTest {
        // Given
        val itemId = 1L
        coEvery { dao.deleteById(itemId) } returns 1

        // When
        repository.delete(itemId)

        // Then
        coVerify(exactly = 1) { dao.deleteById(itemId) }
    }

    @Test
    fun `deleteAll should remove all items`() = runTest {
        // Given
        coEvery { dao.deleteAll() } just Runs

        // When
        repository.deleteAll()

        // Then
        coVerify(exactly = 1) { dao.deleteAll() }
    }

    // ==================== SYNC TESTS ====================

    @Test
    fun `sync should fetch remote data and save locally`() = runTest {
        // Given
        val remoteData = listOf(/* remote items */)
        coEvery { remoteDataSource.fetchAll() } returns remoteData
        coEvery { dao.insertAll(remoteData) } returns listOf(1L, 2L)

        // When
        repository.sync()

        // Then
        coVerify(exactly = 1) { remoteDataSource.fetchAll() }
        coVerify(exactly = 1) { dao.insertAll(remoteData) }
    }

    @Test
    fun `sync should handle remote fetch failure`() = runTest {
        // Given
        coEvery { remoteDataSource.fetchAll() } throws NetworkException("Connection failed")

        // When/Then
        try {
            repository.sync()
            fail("Should propagate exception")
        } catch (e: NetworkException) {
            assertThat(e.message).contains("Connection failed")
        }

        // Local data should not be modified
        coVerify(exactly = 0) { dao.insertAll(any()) }
    }

    @Test
    fun `sync should replace existing data`() = runTest {
        // Given
        val remoteData = listOf(/* new items */)
        coEvery { remoteDataSource.fetchAll() } returns remoteData
        coEvery { dao.deleteAll() } just Runs
        coEvery { dao.insertAll(remoteData) } returns listOf(1L, 2L)

        // When
        repository.sync(replaceExisting = true)

        // Then
        coVerify(exactly = 1) { dao.deleteAll() }
        coVerify(exactly = 1) { dao.insertAll(remoteData) }
    }

    // ==================== SEARCH TESTS ====================

    @Test
    fun `search should return matching items`() = runTest {
        // Given
        val query = "search term"
        val expectedResults = listOf(/* matching items */)
        every { dao.search("%$query%") } returns flowOf(expectedResults)

        // When
        val result = repository.search(query)

        // Then
        result.test {
            assertThat(awaitItem()).isEqualTo(expectedResults)
            awaitComplete()
        }
    }

    @Test
    fun `search should return empty list when no matches`() = runTest {
        // Given
        val query = "nonexistent"
        every { dao.search("%$query%") } returns flowOf(emptyList())

        // When
        val result = repository.search(query)

        // Then
        result.test {
            assertThat(awaitItem()).isEmpty()
            awaitComplete()
        }
    }

    // ==================== FILTER TESTS ====================

    @Test
    fun `filter should apply criteria correctly`() = runTest {
        // Given
        val criteria = FilterCriteria(/* criteria */)
        val expectedResults = listOf(/* filtered items */)
        every { dao.filter(criteria) } returns flowOf(expectedResults)

        // When
        val result = repository.filter(criteria)

        // Then
        result.test {
            assertThat(awaitItem()).isEqualTo(expectedResults)
            awaitComplete()
        }
    }

    // ==================== CACHING TESTS ====================

    @Test
    fun `cache should be used when data is fresh`() = runTest {
        // Given
        val cachedData = listOf(/* cached items */)
        every { dao.getAll() } returns flowOf(cachedData)
        every { dao.isCacheFresh() } returns true

        // When
        repository.getAll()

        // Then - Should not fetch from remote
        coVerify(exactly = 0) { remoteDataSource.fetchAll() }
    }

    @Test
    fun `cache should be refreshed when stale`() = runTest {
        // Given
        val remoteData = listOf(/* new items */)
        every { dao.isCacheFresh() } returns false
        coEvery { remoteDataSource.fetchAll() } returns remoteData
        coEvery { dao.insertAll(remoteData) } returns listOf(1L)
        every { dao.getAll() } returns flowOf(remoteData)

        // When
        repository.getAll(forceRefresh = true)

        // Then
        coVerify(exactly = 1) { remoteDataSource.fetchAll() }
        coVerify(exactly = 1) { dao.insertAll(remoteData) }
    }

    // ==================== TRANSFORMATION TESTS ====================

    @Test
    fun `repository should transform DTO to entity`() = runTest {
        // Given
        val dto = /* data transfer object */
        val expectedEntity = /* domain entity */
        coEvery { dao.insert(expectedEntity) } returns 1L

        // When
        repository.insertDto(dto)

        // Then
        coVerify { dao.insert(match { it == expectedEntity }) }
    }

    @Test
    fun `repository should transform entity to domain model`() = runTest {
        // Given
        val entity = /* database entity */
        val expectedDomain = /* domain model */
        coEvery { dao.getById(1L) } returns entity

        // When
        val result = repository.getById(1L)

        // Then
        assertThat(result).isEqualTo(expectedDomain)
    }

    // ==================== PAGINATION TESTS ====================

    @Test
    fun `getPaginated should return correct page`() = runTest {
        // Given
        val page = 2
        val pageSize = 10
        val offset = (page - 1) * pageSize
        val expectedItems = listOf(/* page items */)
        coEvery { dao.getPaginated(pageSize, offset) } returns expectedItems

        // When
        val result = repository.getPaginated(page, pageSize)

        // Then
        assertThat(result).isEqualTo(expectedItems)
    }

    // ==================== CONCURRENT ACCESS TESTS ====================

    @Test
    fun `concurrent reads should not conflict`() = runTest {
        // Given
        every { dao.getAll() } returns flowOf(listOf(/* items */))

        // When - Multiple concurrent reads
        val job1 = async { repository.getAll() }
        val job2 = async { repository.getAll() }
        val job3 = async { repository.getAll() }

        // Then - All should complete successfully
        job1.await()
        job2.await()
        job3.await()

        coVerify(exactly = 3) { dao.getAll() }
    }

    // ==================== ERROR HANDLING TESTS ====================

    @Test
    fun `repository should handle database exceptions`() = runTest {
        // Given
        coEvery { dao.insert(any()) } throws SQLException("Database error")

        // When/Then
        try {
            repository.insert(/* item */)
            fail("Should propagate exception")
        } catch (e: DatabaseException) {
            assertThat(e.message).contains("Database error")
        }
    }

    @Test
    fun `repository should retry on transient failures`() = runTest {
        // Given
        coEvery { remoteDataSource.fetchAll() }
            .throws(NetworkException("Timeout"))
            .andThen(listOf(/* data */))

        // When
        repository.syncWithRetry(maxRetries = 3)

        // Then - Should eventually succeed
        coVerify(exactly = 2) { remoteDataSource.fetchAll() }
    }
}
```

## Best Practices

1. **Mock all dependencies** - DAO, data sources, etc.
2. **Test data transformations** - DTO ↔ Entity ↔ Domain
3. **Verify DAO interactions** - Use `coVerify` to ensure methods are called
4. **Test error scenarios** - Network failures, database errors, validation
5. **Test caching logic** - Fresh vs stale data
6. **Test concurrent access** - Multiple operations simultaneously
7. **Use Turbine for Flows** - Test Flow emissions properly

## Common Assertions

```kotlin
// Verify method was called
coVerify(exactly = 1) { dao.insert(item) }

// Verify method was never called
coVerify(exactly = 0) { dao.delete(any()) }

// Verify with matcher
coVerify { dao.insert(match { it.id == 1L }) }

// Assert Flow emissions
flow.test {
    assertThat(awaitItem()).isEqualTo(expected)
    awaitComplete()
}

// Assert exception
assertThrows<ValidationException> {
    repository.insert(invalidItem)
}
```

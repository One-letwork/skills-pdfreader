# DAO Test Template

Template para testing de Room DAOs con Room Testing library.

## Dependencies

```kotlin
// App build.gradle.kts
androidTestImplementation("androidx.room:room-testing:2.6.1")
androidTestImplementation("androidx.test.ext:junit:1.1.5")
androidTestImplementation("androidx.test:runner:1.5.2")
androidTestImplementation("com.google.truth:truth:1.1.5")
androidTestImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.7.3")
androidTestImplementation("app.cash.turbine:turbine:1.0.0")
```

## Template Code

```kotlin
package com.example.pdfreader.data.database

import androidx.arch.core.executor.testing.InstantTaskExecutorRule
import androidx.room.Room
import androidx.test.core.app.ApplicationProvider
import androidx.test.ext.junit.runners.AndroidJUnit4
import app.cash.turbine.test
import com.google.common.truth.Truth.assertThat
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.test.runTest
import org.junit.After
import org.junit.Before
import org.junit.Rule
import org.junit.Test
import org.junit.runner.RunWith

/**
 * Template for DAO tests
 * 
 * These are instrumented tests that run on Android device/emulator
 * Replace [Name]Dao with your actual DAO interface
 * Replace [Entity] with your actual entity class
 */
@RunWith(AndroidJUnit4::class)
@OptIn(ExperimentalCoroutinesApi::class)
class [Name]DaoTest {

    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()

    private lateinit var database: AppDatabase
    private lateinit var dao: [Name]Dao

    @Before
    fun setup() {
        // Create in-memory database for testing
        database = Room.inMemoryDatabaseBuilder(
            ApplicationProvider.getApplicationContext(),
            AppDatabase::class.java
        )
            .allowMainThreadQueries() // Only for testing
            .build()

        dao = database.[name]Dao()
    }

    @After
    fun tearDown() {
        database.close()
    }

    // ==================== INSERT TESTS ====================

    @Test
    fun insert_shouldInsertEntity() = runTest {
        // Given
        val entity = createTestEntity(id = 1)

        // When
        val id = dao.insert(entity)

        // Then
        assertThat(id).isGreaterThan(0)
        
        val retrieved = dao.getById(entity.id)
        assertThat(retrieved).isEqualTo(entity)
    }

    @Test
    fun insert_shouldReplaceOnConflict() = runTest {
        // Given
        val entity1 = createTestEntity(id = 1, name = "Original")
        val entity2 = createTestEntity(id = 1, name = "Updated")

        // When
        dao.insert(entity1)
        dao.insert(entity2) // Should replace

        // Then
        val retrieved = dao.getById(1)
        assertThat(retrieved?.name).isEqualTo("Updated")
    }

    @Test
    fun insertAll_shouldInsertMultipleEntities() = runTest {
        // Given
        val entities = listOf(
            createTestEntity(id = 1),
            createTestEntity(id = 2),
            createTestEntity(id = 3)
        )

        // When
        val ids = dao.insertAll(entities)

        // Then
        assertThat(ids).hasSize(3)
        
        val all = dao.getAll().first()
        assertThat(all).hasSize(3)
    }

    // ==================== GET TESTS ====================

    @Test
    fun getById_shouldReturnEntity() = runTest {
        // Given
        val entity = createTestEntity(id = 1)
        dao.insert(entity)

        // When
        val retrieved = dao.getById(1)

        // Then
        assertThat(retrieved).isEqualTo(entity)
    }

    @Test
    fun getById_shouldReturnNullWhenNotFound() = runTest {
        // When
        val retrieved = dao.getById(999)

        // Then
        assertThat(retrieved).isNull()
    }

    @Test
    fun getAll_shouldReturnAllEntities() = runTest {
        // Given
        val entities = listOf(
            createTestEntity(id = 1),
            createTestEntity(id = 2),
            createTestEntity(id = 3)
        )
        dao.insertAll(entities)

        // When
        dao.getAll().test {
            val result = awaitItem()

            // Then
            assertThat(result).hasSize(3)
            assertThat(result).containsExactlyElementsIn(entities)
        }
    }

    @Test
    fun getAll_shouldEmitUpdatesWhenDataChanges() = runTest {
        // Given
        val entity1 = createTestEntity(id = 1)
        val entity2 = createTestEntity(id = 2)

        // When
        dao.getAll().test {
            // Initially empty
            assertThat(awaitItem()).isEmpty()

            // Insert first entity
            dao.insert(entity1)
            assertThat(awaitItem()).hasSize(1)

            // Insert second entity
            dao.insert(entity2)
            assertThat(awaitItem()).hasSize(2)

            cancelAndIgnoreRemainingEvents()
        }
    }

    // ==================== UPDATE TESTS ====================

    @Test
    fun update_shouldModifyEntity() = runTest {
        // Given
        val entity = createTestEntity(id = 1, name = "Original")
        dao.insert(entity)

        // When
        val updated = entity.copy(name = "Modified")
        val rowsAffected = dao.update(updated)

        // Then
        assertThat(rowsAffected).isEqualTo(1)
        
        val retrieved = dao.getById(1)
        assertThat(retrieved?.name).isEqualTo("Modified")
    }

    @Test
    fun update_shouldReturnZeroWhenEntityNotFound() = runTest {
        // Given
        val entity = createTestEntity(id = 999)

        // When
        val rowsAffected = dao.update(entity)

        // Then
        assertThat(rowsAffected).isEqualTo(0)
    }

    @Test
    fun update_shouldTriggerFlowUpdate() = runTest {
        // Given
        val entity = createTestEntity(id = 1, name = "Original")
        dao.insert(entity)

        // When
        dao.getAll().test {
            skipItems(1) // Skip initial emission

            val updated = entity.copy(name = "Modified")
            dao.update(updated)

            // Then
            val result = awaitItem()
            assertThat(result[0].name).isEqualTo("Modified")

            cancelAndIgnoreRemainingEvents()
        }
    }

    // ==================== DELETE TESTS ====================

    @Test
    fun delete_shouldRemoveEntity() = runTest {
        // Given
        val entity = createTestEntity(id = 1)
        dao.insert(entity)

        // When
        dao.delete(entity)

        // Then
        val retrieved = dao.getById(1)
        assertThat(retrieved).isNull()
    }

    @Test
    fun deleteById_shouldRemoveEntityById() = runTest {
        // Given
        val entity = createTestEntity(id = 1)
        dao.insert(entity)

        // When
        val rowsDeleted = dao.deleteById(1)

        // Then
        assertThat(rowsDeleted).isEqualTo(1)
        assertThat(dao.getById(1)).isNull()
    }

    @Test
    fun deleteAll_shouldRemoveAllEntities() = runTest {
        // Given
        val entities = listOf(
            createTestEntity(id = 1),
            createTestEntity(id = 2),
            createTestEntity(id = 3)
        )
        dao.insertAll(entities)

        // When
        dao.deleteAll()

        // Then
        dao.getAll().test {
            assertThat(awaitItem()).isEmpty()
        }
    }

    // ==================== QUERY TESTS ====================

    @Test
    fun search_shouldReturnMatchingEntities() = runTest {
        // Given
        val entities = listOf(
            createTestEntity(id = 1, name = "Android Development"),
            createTestEntity(id = 2, name = "Kotlin Programming"),
            createTestEntity(id = 3, name = "Android Testing")
        )
        dao.insertAll(entities)

        // When
        dao.search("%Android%").test {
            val results = awaitItem()

            // Then
            assertThat(results).hasSize(2)
            assertThat(results.map { it.name }).containsExactly(
                "Android Development",
                "Android Testing"
            )
        }
    }

    @Test
    fun filterByCondition_shouldReturnFilteredEntities() = runTest {
        // Given
        val entities = listOf(
            createTestEntity(id = 1, isActive = true),
            createTestEntity(id = 2, isActive = false),
            createTestEntity(id = 3, isActive = true)
        )
        dao.insertAll(entities)

        // When
        dao.getByActive(true).test {
            val results = awaitItem()

            // Then
            assertThat(results).hasSize(2)
            assertThat(results.all { it.isActive }).isTrue()
        }
    }

    // ==================== SORTING TESTS ====================

    @Test
    fun getAll_shouldReturnSortedByName() = runTest {
        // Given
        val entities = listOf(
            createTestEntity(id = 1, name = "Charlie"),
            createTestEntity(id = 2, name = "Alice"),
            createTestEntity(id = 3, name = "Bob")
        )
        dao.insertAll(entities)

        // When
        dao.getAllOrderedByName().test {
            val results = awaitItem()

            // Then
            assertThat(results.map { it.name }).containsExactly(
                "Alice",
                "Bob",
                "Charlie"
            ).inOrder()
        }
    }

    @Test
    fun getAll_shouldReturnSortedByDate() = runTest {
        // Given
        val now = System.currentTimeMillis()
        val entities = listOf(
            createTestEntity(id = 1, createdAt = now - 3000),
            createTestEntity(id = 2, createdAt = now - 1000),
            createTestEntity(id = 3, createdAt = now - 2000)
        )
        dao.insertAll(entities)

        // When
        dao.getAllOrderedByDateDesc().test {
            val results = awaitItem()

            // Then
            assertThat(results[0].id).isEqualTo(2) // Most recent
            assertThat(results[2].id).isEqualTo(1) // Oldest
        }
    }

    // ==================== RELATIONSHIP TESTS ====================

    @Test
    fun getWithRelations_shouldIncludeRelatedEntities() = runTest {
        // Given
        val parent = createParentEntity(id = 1)
        val children = listOf(
            createChildEntity(id = 1, parentId = 1),
            createChildEntity(id = 2, parentId = 1)
        )
        
        dao.insertParent(parent)
        dao.insertChildren(children)

        // When
        val result = dao.getParentWithChildren(1)

        // Then
        assertThat(result.parent).isEqualTo(parent)
        assertThat(result.children).hasSize(2)
        assertThat(result.children).containsExactlyElementsIn(children)
    }

    // ==================== TRANSACTION TESTS ====================

    @Test
    fun transaction_shouldCommitAllOrNone() = runTest {
        // Given
        val entities = listOf(
            createTestEntity(id = 1),
            createTestEntity(id = 2)
        )

        // When - Transaction succeeds
        dao.insertAllInTransaction(entities)

        // Then
        dao.getAll().test {
            assertThat(awaitItem()).hasSize(2)
        }
    }

    @Test
    fun transaction_shouldRollbackOnError() = runTest {
        // Given
        val validEntity = createTestEntity(id = 1)
        dao.insert(validEntity)

        // When - Transaction fails
        try {
            dao.deleteAndInsertInTransaction(
                deleteId = 1,
                insert = createTestEntity(id = -1) // Invalid ID causes failure
            )
        } catch (e: Exception) {
            // Expected
        }

        // Then - Original entity should still exist
        assertThat(dao.getById(1)).isNotNull()
    }

    // ==================== PAGINATION TESTS ====================

    @Test
    fun getPaginated_shouldReturnCorrectPage() = runTest {
        // Given
        val entities = (1..25).map { createTestEntity(id = it.toLong()) }
        dao.insertAll(entities)

        // When - Get page 2 with 10 items per page
        val page2 = dao.getPaginated(limit = 10, offset = 10)

        // Then
        assertThat(page2).hasSize(10)
        assertThat(page2[0].id).isEqualTo(11)
        assertThat(page2[9].id).isEqualTo(20)
    }

    // ==================== COUNT TESTS ====================

    @Test
    fun count_shouldReturnTotalNumber() = runTest {
        // Given
        val entities = listOf(
            createTestEntity(id = 1),
            createTestEntity(id = 2),
            createTestEntity(id = 3)
        )
        dao.insertAll(entities)

        // When
        dao.count().test {
            val count = awaitItem()

            // Then
            assertThat(count).isEqualTo(3)
        }
    }

    // ==================== HELPER METHODS ====================

    private fun createTestEntity(
        id: Long = 1,
        name: String = "Test Entity $id",
        isActive: Boolean = true,
        createdAt: Long = System.currentTimeMillis()
    ) = [Entity](
        id = id,
        name = name,
        isActive = isActive,
        createdAt = createdAt
    )
}
```

## Key Points for DAO Testing

1. **Use in-memory database** - Fast, isolated tests
2. **Test Flow emissions** - Use Turbine to verify reactive updates
3. **Test all CRUD operations** - Insert, Read, Update, Delete
4. **Test queries** - Search, filter, sort
5. **Test relationships** - @Relation, @Embedded
6. **Test transactions** - Success and rollback scenarios
7. **Test edge cases** - Empty results, null values, duplicates

## Common DAO Test Patterns

### Testing Flow Updates
```kotlin
dao.getAll().test {
    val initial = awaitItem()
    dao.insert(newItem)
    val updated = awaitItem()
    assertThat(updated.size).isEqualTo(initial.size + 1)
}
```

### Testing Transactions
```kotlin
@Transaction
suspend fun complexOperation() {
    dao.delete(id)
    dao.insert(newItem)
}
```

### Testing Relationships
```kotlin
@Query("SELECT * FROM parent WHERE id = :id")
suspend fun getParentWithChildren(id: Long): ParentWithChildren

data class ParentWithChildren(
    @Embedded val parent: Parent,
    @Relation(parentColumn = "id", entityColumn = "parentId")
    val children: List<Child>
)
```

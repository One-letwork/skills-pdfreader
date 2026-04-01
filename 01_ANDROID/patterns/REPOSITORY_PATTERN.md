# Android - Repository Pattern

## Overview

El patrón Repository abstrae las operaciones de datos, proporcionando una interfaz única para acceder a datos de múltiples fuentes (Room, API, FileSystem). Esto permite cambiar las fuentes de datos sin afectar las capas de presentación o negocio.

## Repository Interface

```kotlin
// domain/repository/PdfRepository.kt
import com.example.pdfreaderpro.domain.model.PdfFile
import com.example.pdfreaderpro.domain.model.Bookmark
import kotlinx.coroutines.flow.Flow

interface PdfRepository {
    // File operations
    fun getAllFiles(): Flow<List<PdfFile>>
    suspend fun getFileById(id: String): PdfFile
    suspend fun createFile(file: PdfFile): String
    suspend fun updateFile(file: PdfFile)
    suspend fun deleteFile(id: String)
    
    // Search operations
    fun searchFiles(query: String): Flow<List<PdfFile>>
    
    // Bookmark operations
    fun getBookmarks(fileId: String): Flow<List<Bookmark>>
    suspend fun addBookmark(fileId: String, pageNumber: Int, title: String): Bookmark
    suspend fun deleteBookmark(bookmarkId: String)
    
    // Progress tracking
    suspend fun updateProgress(fileId: String, currentPage: Int, totalPages: Int)
    suspend fun getProgress(fileId: String): Pair<Int, Int>
}

interface BookmarkRepository {
    fun getBookmarks(fileId: String): Flow<List<Bookmark>>
    suspend fun addBookmark(bookmark: Bookmark): String
    suspend fun updateBookmark(bookmark: Bookmark)
    suspend fun deleteBookmark(id: String)
}
```

## Repository Implementation

```kotlin
// data/repository/PdfRepositoryImpl.kt
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map
import com.example.pdfreaderpro.data.local.PdfDao
import com.example.pdfreaderpro.data.local.BookmarkDao
import com.example.pdfreaderpro.data.local.ProgressDao
import com.example.pdfreaderpro.data.mapper.toDomain
import com.example.pdfreaderpro.domain.model.PdfFile
import com.example.pdfreaderpro.domain.model.Bookmark
import com.example.pdfreaderpro.domain.repository.PdfRepository

class PdfRepositoryImpl(
    private val pdfDao: PdfDao,
    private val bookmarkDao: BookmarkDao,
    private val progressDao: ProgressDao,
    private val fileSystem: FileSystem,
) : PdfRepository {
    
    override fun getAllFiles(): Flow<List<PdfFile>> {
        return pdfDao.getAllFiles().map { entities ->
            entities.map { it.toDomain() }
        }
    }
    
    override suspend fun getFileById(id: String): PdfFile {
        val entity = pdfDao.getFileById(id)
            ?: throw FileNotFoundException("File not found: $id")
        return entity.toDomain()
    }
    
    override suspend fun createFile(file: PdfFile): String {
        val entity = file.toEntity()
        val id = pdfDao.insertFile(entity)
        
        // Copy file to app's private storage
        fileSystem.copyFile(file.path, getPrivateFilePath(id))
        
        return id
    }
    
    override suspend fun updateFile(file: PdfFile) {
        pdfDao.updateFile(file.toEntity())
    }
    
    override suspend fun deleteFile(id: String) {
        pdfDao.deleteFile(id)
        
        // Delete associated file from storage
        val file = getFileById(id)
        fileSystem.deleteFile(file.path)
    }
    
    override fun searchFiles(query: String): Flow<List<PdfFile>> {
        return pdfDao.searchFiles("%$query%").map { entities ->
            entities.map { it.toDomain() }
        }
    }
    
    override fun getBookmarks(fileId: String): Flow<List<Bookmark>> {
        return bookmarkDao.getBookmarksByFile(fileId).map { entities ->
            entities.map { it.toDomain() }
        }
    }
    
    override suspend fun addBookmark(
        fileId: String,
        pageNumber: Int,
        title: String
    ): Bookmark {
        val bookmark = BookmarkEntity(
            fileId = fileId,
            pageNumber = pageNumber,
            title = title,
            createdAt = System.currentTimeMillis()
        )
        val id = bookmarkDao.insertBookmark(bookmark)
        return bookmark.copy(id = id).toDomain()
    }
    
    override suspend fun deleteBookmark(bookmarkId: String) {
        bookmarkDao.deleteBookmark(bookmarkId)
    }
    
    override suspend fun updateProgress(
        fileId: String,
        currentPage: Int,
        totalPages: Int
    ) {
        progressDao.upsertProgress(
            ProgressEntity(
                fileId = fileId,
                currentPage = currentPage,
                totalPages = totalPages,
                lastViewedAt = System.currentTimeMillis()
            )
        )
    }
    
    override suspend fun getProgress(fileId: String): Pair<Int, Int> {
        val progress = progressDao.getProgress(fileId)
        return if (progress != null) {
            Pair(progress.currentPage, progress.totalPages)
        } else {
            Pair(1, 1)
        }
    }
    
    private fun getPrivateFilePath(fileId: String): String {
        return "pdf_files/$fileId.pdf"
    }
}
```

## Data Access Object (DAO)

```kotlin
// data/local/PdfDao.kt
import androidx.room.*
import kotlinx.coroutines.flow.Flow

@Dao
interface PdfDao {
    
    @Query("SELECT * FROM pdf_files ORDER BY created_at DESC")
    fun getAllFiles(): Flow<List<PdfFileEntity>>
    
    @Query("SELECT * FROM pdf_files WHERE id = :id")
    suspend fun getFileById(id: String): PdfFileEntity?
    
    @Query("SELECT * FROM pdf_files WHERE name LIKE :query ORDER BY created_at DESC")
    fun searchFiles(query: String): Flow<List<PdfFileEntity>>
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertFile(file: PdfFileEntity): Long
    
    @Update
    suspend fun updateFile(file: PdfFileEntity)
    
    @Query("DELETE FROM pdf_files WHERE id = :id")
    suspend fun deleteFile(id: String)
    
    @Query("SELECT COUNT(*) FROM pdf_files")
    suspend fun getFileCount(): Int
    
    @Query("SELECT * FROM pdf_files WHERE is_favorite = 1 ORDER BY created_at DESC")
    fun getFavoriteFiles(): Flow<List<PdfFileEntity>>
    
    @Query("SELECT * FROM pdf_files ORDER BY last_viewed_at DESC LIMIT :limit")
    fun getRecentFiles(limit: Int = 10): Flow<List<PdfFileEntity>>
}

@Dao
interface BookmarkDao {
    
    @Query("SELECT * FROM bookmarks WHERE file_id = :fileId ORDER BY page_number ASC")
    fun getBookmarksByFile(fileId: String): Flow<List<BookmarkEntity>>
    
    @Query("SELECT * FROM bookmarks WHERE id = :id")
    suspend fun getBookmarkById(id: String): BookmarkEntity?
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertBookmark(bookmark: BookmarkEntity): Long
    
    @Update
    suspend fun updateBookmark(bookmark: BookmarkEntity)
    
    @Query("DELETE FROM bookmarks WHERE id = :id")
    suspend fun deleteBookmark(id: String)
}

@Dao
interface ProgressDao {
    
    @Query("SELECT * FROM pdf_progress WHERE file_id = :fileId")
    suspend fun getProgress(fileId: String): ProgressEntity?
    
    @Upsert
    suspend fun upsertProgress(progress: ProgressEntity)
    
    @Query("DELETE FROM pdf_progress WHERE file_id = :fileId")
    suspend fun deleteProgress(fileId: String)
}
```

## Entity Models

```kotlin
// data/local/entities/PdfFileEntity.kt
import androidx.room.ColumnInfo
import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "pdf_files")
data class PdfFileEntity(
    @PrimaryKey val id: String,
    val name: String,
    val path: String,
    val size: Long,
    @ColumnInfo("page_count") val pageCount: Int,
    @ColumnInfo("is_favorite") val isFavorite: Boolean = false,
    @ColumnInfo("created_at") val createdAt: Long = System.currentTimeMillis(),
    @ColumnInfo("last_viewed_at") val lastViewedAt: Long = System.currentTimeMillis(),
    @ColumnInfo("user_id") val userId: String? = null,
)

@Entity(tableName = "bookmarks")
data class BookmarkEntity(
    @PrimaryKey val id: String = UUID.randomUUID().toString(),
    @ColumnInfo("file_id") val fileId: String,
    @ColumnInfo("page_number") val pageNumber: Int,
    val title: String? = null,
    @ColumnInfo("created_at") val createdAt: Long = System.currentTimeMillis(),
)

@Entity(
    tableName = "pdf_progress",
    primaryKeys = ["file_id", "user_id"]
)
data class ProgressEntity(
    @ColumnInfo("file_id") val fileId: String,
    @ColumnInfo("user_id") val userId: String? = null,
    @ColumnInfo("current_page") val currentPage: Int = 1,
    @ColumnInfo("total_pages") val totalPages: Int = 1,
    @ColumnInfo("zoom_level") val zoomLevel: Int = 100,
    @ColumnInfo("last_viewed_at") val lastViewedAt: Long = System.currentTimeMillis(),
)
```

## Mapper Functions

```kotlin
// data/mapper/Mappers.kt
import com.example.pdfreaderpro.domain.model.PdfFile
import com.example.pdfreaderpro.domain.model.Bookmark
import com.example.pdfreaderpro.data.local.entities.PdfFileEntity
import com.example.pdfreaderpro.data.local.entities.BookmarkEntity

// Entity to Domain
fun PdfFileEntity.toDomain(): PdfFile {
    return PdfFile(
        id = id,
        name = name,
        path = path,
        size = size,
        pages = pageCount,
        isFavorite = isFavorite,
        createdAt = createdAt,
        lastViewedAt = lastViewedAt,
    )
}

fun BookmarkEntity.toDomain(): Bookmark {
    return Bookmark(
        id = id,
        fileId = fileId,
        pageNumber = pageNumber,
        title = title,
        createdAt = createdAt,
    )
}

// Domain to Entity
fun PdfFile.toEntity(): PdfFileEntity {
    return PdfFileEntity(
        id = id,
        name = name,
        path = path,
        size = size,
        pageCount = pages,
        isFavorite = isFavorite,
        createdAt = createdAt,
        lastViewedAt = lastViewedAt,
    )
}

fun Bookmark.toEntity(): BookmarkEntity {
    return BookmarkEntity(
        id = id,
        fileId = fileId,
        pageNumber = pageNumber,
        title = title,
        createdAt = createdAt,
    )
}
```

## Testing

```kotlin
// tests/data/PdfRepositoryImplTest.kt
import androidx.test.ext.junit.runners.AndroidJUnit4
import kotlinx.coroutines.test.runTest
import org.junit.Before
import org.junit.Test
import org.mockito.Mock
import org.mockito.MockitoAnnotations

@RunWith(AndroidJUnit4::class)
class PdfRepositoryImplTest {
    
    @Mock
    private lateinit var pdfDao: PdfDao
    
    @Mock
    private lateinit var bookmarkDao: BookmarkDao
    
    @Mock
    private lateinit var fileSystem: FileSystem
    
    private lateinit var repository: PdfRepositoryImpl
    
    @Before
    fun setup() {
        MockitoAnnotations.openMocks(this)
        repository = PdfRepositoryImpl(pdfDao, bookmarkDao, mockk(), fileSystem)
    }
    
    @Test
    fun deleteFile_deletesFromDatabase() = runTest {
        val fileId = "test-id"
        val file = PdfFile("test-id", "test.pdf", 1024, 10)
        
        every { pdfDao.getFileById(fileId) } returns file.toEntity()
        
        repository.deleteFile(fileId)
        
        verify { pdfDao.deleteFile(fileId) }
    }
}
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/MVVM_IMPLEMENTATION.md - ViewModel patterns
- patterns/REACTIVE_PROGRAMMING.md - Coroutines and Flow

# Database Schema - PdfReaderPro

## Room Database v7

**Database**: `pdf_reader_db` (SQLite)

### Tables

#### 1. recent (Recently Opened PDFs)
```kotlin
@Entity(tableName = "recent", indices = [Index(value = ["path"], unique = true)])
data class RecentEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val name: String,
    val path: String,
    val size: Long,
    val lastOpened: Long,
    val totalPages: Int,
    val lastPage: Int
)
```

#### 2. favorites (Favorite PDFs)
```kotlin
@Entity(tableName = "favorites", 
    indices = [Index(value = ["path"], unique = true), Index(value = ["name"])])
data class FavoriteEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val name: String,
    val path: String,
    val size: Long,
    val dateModified: Long,
    val parentFolder: String
)
```

#### 3. bookmarks (Page Bookmarks)
```kotlin
@Entity(tableName = "bookmarks",
    indices = [Index(value = ["pdfPath"]), 
               Index(value = ["pdfPath", "pageNumber"], unique = true)])
data class BookmarkEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val pdfPath: String,
    val pageNumber: Int,
    val title: String?,
    val createdAt: Long
)
```

#### 4. annotations (PDF Annotations)
```kotlin
@Entity(tableName = "annotations",
    indices = [Index(value = ["pdfPath"]), 
               Index(value = ["pdfPath", "pageNumber"])])
data class AnnotationEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val pdfPath: String,
    val pageNumber: Int,
    val type: String, // "highlight", "underline", "note"
    val content: String?,
    val color: Int?,
    val startX: Float?,
    val startY: Float?,
    val endX: Float?,
    val endY: Float?,
    val createdAt: Long,
    val updatedAt: Long
)
```

## Migrations

- **v4→v5**: Legacy table restructure
- **v5→v6**: Add unique index on recent.path
- **v6→v7**: Performance indexes on all tables

## 🌐 Web Equivalent (IndexedDB)

```typescript
// lib/db.ts
import { openDB } from 'idb';

const db = await openDB('pdf-reader-db', 7, {
  upgrade(db, oldVersion, newVersion) {
    if (oldVersion < 5) {
      db.createObjectStore('recent', { keyPath: 'id', autoIncrement: true });
      db.createObjectStore('favorites', { keyPath: 'id', autoIncrement: true });
      db.createObjectStore('bookmarks', { keyPath: 'id', autoIncrement: true });
      db.createObjectStore('annotations', { keyPath: 'id', autoIncrement: true });
    }
    if (oldVersion < 6) {
      const recentStore = db.transaction.objectStore('recent');
      recentStore.createIndex('path', 'path', { unique: true });
    }
    if (oldVersion < 7) {
      const favStore = db.transaction.objectStore('favorites');
      favStore.createIndex('path', 'path', { unique: true });
      favStore.createIndex('name', 'name');
    }
  }
});
```

## 🖥️ Desktop Equivalent (SQLx + SQLite)

```rust
// src-tauri/src/db/mod.rs
#[derive(sqlx::FromRow)]
struct Recent {
    id: i64,
    name: String,
    path: String,
    size: i64,
    last_opened: i64,
    total_pages: i32,
    last_page: i32,
}

async fn init_db() -> Result<SqlitePool> {
    let pool = SqlitePool::connect("sqlite:pdf_reader.db").await?;
    
    sqlx::query(r#"
        CREATE TABLE IF NOT EXISTS recent (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            path TEXT NOT NULL UNIQUE,
            size INTEGER NOT NULL,
            last_opened INTEGER NOT NULL,
            total_pages INTEGER NOT NULL,
            last_page INTEGER NOT NULL
        )
    "#).execute(&pool).await?;
    
    Ok(pool)
}
```

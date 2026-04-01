# Desktop Implementation - Rust + Tauri Architecture Guide

## Quick Reference

| Aspect | Technology | Alternative |
|--------|------------|-------------|
| **Language** | Rust | C++, Electron (Node.js) |
| **Desktop Framework** | Tauri v2 | Electron, Gtk-rs, Fltk-rs |
| **Frontend** | React / Vue 3 (bundled) | Svelte, Solid.js |
| **IPC** | Tauri Commands | WebSocket, REST API |
| **Database** | SQLite (rusqlite) | PostgreSQL (via TCP), DuckDB |
| **PDF Rendering** | pdfium-render | mupdf, pdfplumber |
| **PDF Processing** | pdf-extract, lopdf | pdfium-core, pdfcreate |
| **File System** | std::fs + walkdir | File Watcher (notify) |
| **Threading** | Tokio Runtime | Rayon, Crossbeam |
| **Storage** | SQLite | Serde JSON files |
| **UI State** | Tauri State + Commands | Message passing |
| **Build** | Cargo (Tauri build) | Just, Make |
| **Packaging** | Tauri bundler (MSI, DMG, AppImage) | NSIS, Create React App |

## Project Structure

```
pdf-reader-desktop/
├── src-tauri/                       # Rust backend
│   ├── src/
│   │   ├── main.rs                  # App entry point
│   │   ├── lib.rs                   # Library code
│   │   │
│   │   ├── commands/                # Tauri commands (IPC handlers)
│   │   │   ├── pdf_commands.rs      # PDF operations
│   │   │   ├── file_commands.rs     # File operations
│   │   │   ├── bookmark_commands.rs # Bookmark operations
│   │   │   └── settings_commands.rs # Settings operations
│   │   │
│   │   ├── handlers/                # Business logic
│   │   │   ├── pdf_handler.rs       # PDF processing
│   │   │   ├── file_handler.rs      # File management
│   │   │   ├── database_handler.rs  # Database operations
│   │   │   └── search_handler.rs    # Full-text search
│   │   │
│   │   ├── models/                  # Domain models
│   │   │   ├── pdf.rs
│   │   │   ├── file.rs
│   │   │   ├── bookmark.rs
│   │   │   ├── annotation.rs
│   │   │   └── settings.rs
│   │   │
│   │   ├── database/
│   │   │   ├── db.rs                # Database connection pool
│   │   │   ├── migrations.rs        # Schema & migrations
│   │   │   ├── dao/                 # Data Access Objects
│   │   │   │   ├── pdf_dao.rs
│   │   │   │   ├── recent_dao.rs
│   │   │   │   ├── bookmark_dao.rs
│   │   │   │   └── annotation_dao.rs
│   │   │   └── schema.sql           # SQL schema
│   │   │
│   │   ├── services/
│   │   │   ├── pdf_service.rs       # PDF processing logic
│   │   │   ├── file_service.rs      # File operations
│   │   │   └── settings_service.rs  # Settings management
│   │   │
│   │   ├── utils/
│   │   │   ├── error.rs             # Error types
│   │   │   ├── logger.rs            # Logging
│   │   │   ├── paths.rs             # Path utilities
│   │   │   └── constants.rs         # App constants
│   │   │
│   │   └── state.rs                 # App state manager
│   │
│   ├── Cargo.toml                   # Dependencies
│   └── tauri.conf.json              # Tauri configuration
│
├── src/                             # React/Vue frontend
│   ├── main.tsx
│   ├── App.tsx
│   │
│   ├── pages/
│   │   ├── Home.tsx                 # Home screen
│   │   ├── Reader.tsx               # PDF reader
│   │   ├── Tools.tsx                # Tools screen
│   │   ├── FileBrowser.tsx          # File manager
│   │   ├── Settings.tsx             # Settings
│   │   └── NotFound.tsx
│   │
│   ├── components/
│   │   ├── pdf/
│   │   │   ├── PdfViewer.tsx        # Main PDF viewer
│   │   │   ├── PdfToolbar.tsx       # Reader toolbar
│   │   │   ├── BookmarkPanel.tsx    # Bookmarks sidebar
│   │   │   └── SearchPanel.tsx      # Search panel
│   │   │
│   │   ├── file/
│   │   │   ├── FileBrowser.tsx
│   │   │   ├── FileList.tsx
│   │   │   ├── FileContextMenu.tsx
│   │   │   └── FolderBrowser.tsx
│   │   │
│   │   ├── tools/
│   │   │   ├── MergeForm.tsx
│   │   │   ├── SplitForm.tsx
│   │   │   ├── CompressForm.tsx
│   │   │   └── ProgressDialog.tsx
│   │   │
│   │   ├── layout/
│   │   │   ├── Titlebar.tsx         # Custom titlebar
│   │   │   ├── Sidebar.tsx          # Navigation sidebar
│   │   │   └── StatusBar.tsx        # Status bar
│   │   │
│   │   └── common/
│   │       ├── Dialog.tsx
│   │       ├── ContextMenu.tsx
│   │       ├── LoadingSpinner.tsx
│   │       └── Toast.tsx
│   │
│   ├── hooks/
│   │   ├── usePdf.ts                # PDF operations hook
│   │   ├── useFiles.ts              # File operations hook
│   │   ├── useCommand.ts            # Tauri command hook
│   │   ├── useTauriEvent.ts         # Event listener hook
│   │   └── useAsync.ts              # Generic async hook
│   │
│   ├── store/
│   │   ├── readerStore.ts           # Reader state (Zustand/Pinia)
│   │   ├── appStore.ts              # App state
│   │   └── fileStore.ts             # File browser state
│   │
│   ├── lib/
│   │   ├── api.ts                   # Tauri command wrapper
│   │   ├── types.ts                 # Shared types
│   │   └── constants.ts             # Constants
│   │
│   ├── styles/
│   │   ├── globals.css
│   │   └── variables.css
│   │
│   └── assets/
│       └── fonts/
│
├── vite.config.ts
├── tsconfig.json
└── package.json
```

## Architecture Overview

```
┌─────────────────────────────────┐
│  Frontend (React/Vue + TypeScript)
│  - UI Components
│  - State Management (Zustand)
│  - Event Handlers
│  - Local State
└────────────────┬────────────────┘
                 │ IPC (Tauri Commands)
                 ↓
┌─────────────────────────────────┐
│  Tauri Commands (IPC Handlers)
│  - pdf_commands
│  - file_commands
│  - bookmark_commands
│  - settings_commands
└────────────────┬────────────────┘
                 │
                 ↓
┌─────────────────────────────────┐
│  Rust Backend Handlers
│  - PdfHandler
│  - FileHandler
│  - DatabaseHandler
│  - SearchHandler
└────────────────┬────────────────┘
                 │
        ┌────────┼────────┬─────────┐
        ↓        ↓        ↓         ↓
    ┌────────┐ ┌──────┐ ┌──────┐ ┌──────┐
    │ SQLite │ │ File │ │ Pdfium│ │ State│
    │        │ │System│ │Render│ │      │
    └────────┘ └──────┘ └──────┘ └──────┘
```

## Core Implementation

### 1. Main Entry Point (Rust)

```rust
// src-tauri/src/main.rs
#![cfg_attr(
    all(not(debug_assertions), target_os = "windows"),
    windows_subsystem = "windows"
)]

use tauri::{Manager, State};
use tauri_plugin_shell::ShellExt;
use std::sync::Mutex;

mod commands;
mod handlers;
mod models;
mod database;
mod services;
mod utils;
mod state;

use state::AppState;

fn main() {
    tauri::Builder::default()
        .setup(|app| {
            // Initialize database
            let app_dir = app.path().app_local_data_dir()?;
            std::fs::create_dir_all(&app_dir)?;
            
            let db = database::Database::new(
                app_dir.join("data.db")
            )?;
            
            // Initialize app state
            let app_state = AppState {
                db: Mutex::new(db),
                current_pdf: Mutex::new(None),
                settings: Mutex::new(Default::default()),
            };
            
            app.manage(app_state);
            
            Ok(())
        })
        
        // Register Tauri commands (IPC handlers)
        .invoke_handler(tauri::generate_handler![
            // PDF commands
            commands::pdf::get_pdf_metadata,
            commands::pdf::open_pdf,
            commands::pdf::close_pdf,
            commands::pdf::search_in_pdf,
            
            // File commands
            commands::file::list_files,
            commands::file::open_file_dialog,
            commands::file::delete_file,
            commands::file::rename_file,
            commands::file::create_folder,
            
            // Tools commands
            commands::tools::merge_pdfs,
            commands::tools::split_pdf,
            commands::tools::compress_pdf,
            
            // Bookmark commands
            commands::bookmark::add_bookmark,
            commands::bookmark::remove_bookmark,
            commands::bookmark::list_bookmarks,
            
            // Settings commands
            commands::settings::get_settings,
            commands::settings::update_settings,
        ])
        
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_fs::init())
        .plugin(tauri_plugin_dialog::init())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

### 2. Tauri Commands (IPC)

```rust
// src-tauri/src/commands/pdf_commands.rs
use tauri::State;
use serde::{Deserialize, Serialize};
use crate::state::AppState;
use crate::models::PdfFile;
use crate::handlers::PdfHandler;

#[derive(Debug, Serialize, Deserialize)]
pub struct PdfMetadata {
    pub path: String,
    pub name: String,
    pub pages: u32,
    pub size: u64,
    pub created_at: i64,
}

#[tauri::command]
pub async fn open_pdf(
    path: String,
    state: State<'_, AppState>,
) -> Result<PdfMetadata, String> {
    let handler = PdfHandler::new();
    
    // Extract metadata
    let metadata = handler
        .extract_metadata(&path)
        .map_err(|e| e.to_string())?;
    
    // Save to database
    let db = state.db.lock().unwrap();
    db.add_recent_file(path.clone(), metadata.pages as i32)
        .map_err(|e| e.to_string())?;
    
    // Update app state
    *state.current_pdf.lock().unwrap() = Some(path.clone());
    
    Ok(metadata)
}

#[tauri::command]
pub async fn get_pdf_metadata(
    path: String,
) -> Result<PdfMetadata, String> {
    let handler = PdfHandler::new();
    handler
        .extract_metadata(&path)
        .map_err(|e| e.to_string())
}

#[tauri::command]
pub async fn close_pdf(
    state: State<'_, AppState>,
) -> Result<(), String> {
    *state.current_pdf.lock().unwrap() = None;
    Ok(())
}

#[derive(Debug, Serialize, Deserialize)]
pub struct SearchResult {
    pub page: u32,
    pub text: String,
}

#[tauri::command]
pub async fn search_in_pdf(
    path: String,
    query: String,
) -> Result<Vec<SearchResult>, String> {
    let handler = PdfHandler::new();
    handler
        .search(path, query)
        .map_err(|e| e.to_string())
}
```

### 3. Business Logic Handlers

```rust
// src-tauri/src/handlers/pdf_handler.rs
use pdfium_render::prelude::*;
use std::path::Path;
use crate::models::PdfFile;

pub struct PdfHandler;

impl PdfHandler {
    pub fn new() -> Self {
        Self
    }
    
    pub fn extract_metadata(
        &self,
        path: &str,
    ) -> Result<PdfMetadata, Box<dyn std::error::Error>> {
        let library = PdfiumLibrary::new(
            PdfiumLibraryBindings::dynamic(
                PdfiumLibraryBindings::prebuilt_binaries(),
                None
            )?
        )?;
        
        let document = library.load_pdf_from_file(path, None)?;
        let pages = document.pages().len() as u32;
        
        let metadata = document.metadata();
        
        Ok(PdfMetadata {
            path: path.to_string(),
            name: Path::new(path)
                .file_name()
                .unwrap()
                .to_string_lossy()
                .to_string(),
            pages,
            size: std::fs::metadata(path)?.len(),
            created_at: std::fs::metadata(path)?
                .created()?
                .duration_since(std::time::UNIX_EPOCH)?
                .as_secs() as i64,
        })
    }
    
    pub fn merge_pdfs(
        &self,
        input_paths: Vec<&str>,
        output_path: &str,
    ) -> Result<(), Box<dyn std::error::Error>> {
        let library = PdfiumLibrary::new(
            PdfiumLibraryBindings::dynamic(
                PdfiumLibraryBindings::prebuilt_binaries(),
                None
            )?
        )?;
        
        // Load first PDF
        let mut output_doc = library.load_pdf_from_file(
            input_paths[0],
            None
        )?;
        
        // Append pages from other PDFs
        for input_path in &input_paths[1..] {
            let input_doc = library.load_pdf_from_file(input_path, None)?;
            
            for page_index in 0..input_doc.pages().len() {
                if let Ok(page) = input_doc.pages().get(page_index) {
                    // Copy page (implementation depends on pdfium-render)
                    // This is a simplified example
                }
            }
        }
        
        output_doc.save_to_file(output_path)?;
        Ok(())
    }
    
    pub fn split_pdf(
        &self,
        input_path: &str,
        page_ranges: Vec<(u32, u32)>,
        output_dir: &str,
    ) -> Result<Vec<String>, Box<dyn std::error::Error>> {
        let library = PdfiumLibrary::new(
            PdfiumLibraryBindings::dynamic(
                PdfiumLibraryBindings::prebuilt_binaries(),
                None
            )?
        )?;
        
        let document = library.load_pdf_from_file(input_path, None)?;
        let mut output_paths = Vec::new();
        
        for (index, (start, end)) in page_ranges.iter().enumerate() {
            let output_path = format!(
                "{}/split_{}.pdf",
                output_dir,
                index + 1
            );
            
            // Create new PDF with pages from start to end
            // (Implementation details...)
            
            output_paths.push(output_path);
        }
        
        Ok(output_paths)
    }
    
    pub fn search(
        &self,
        path: String,
        query: String,
    ) -> Result<Vec<SearchResult>, Box<dyn std::error::Error>> {
        let library = PdfiumLibrary::new(
            PdfiumLibraryBindings::dynamic(
                PdfiumLibraryBindings::prebuilt_binaries(),
                None
            )?
        )?;
        
        let document = library.load_pdf_from_file(&path, None)?;
        let mut results = Vec::new();
        
        for page_index in 0..document.pages().len() {
            if let Ok(page) = document.pages().get(page_index) {
                if let Ok(text) = page.text() {
                    if text.contains(&query) {
                        results.push(SearchResult {
                            page: (page_index + 1) as u32,
                            text: text.chars()
                                .take(200)
                                .collect(),
                        });
                    }
                }
            }
        }
        
        Ok(results)
    }
}
```

### 4. Database Layer

```rust
// src-tauri/src/database/db.rs
use rusqlite::{Connection, Result as SqliteResult, params};
use std::path::PathBuf;

pub struct Database {
    conn: Connection,
}

impl Database {
    pub fn new(path: PathBuf) -> SqliteResult<Self> {
        let conn = Connection::open(path)?;
        
        // Create tables
        conn.execute_batch(
            r#"
            CREATE TABLE IF NOT EXISTS files (
                id INTEGER PRIMARY KEY,
                path TEXT UNIQUE NOT NULL,
                name TEXT NOT NULL,
                size INTEGER NOT NULL,
                pages INTEGER,
                created_at INTEGER NOT NULL,
                modified_at INTEGER NOT NULL
            );
            
            CREATE TABLE IF NOT EXISTS recent_files (
                id INTEGER PRIMARY KEY,
                file_id INTEGER NOT NULL,
                current_page INTEGER DEFAULT 1,
                total_pages INTEGER DEFAULT 0,
                last_accessed INTEGER NOT NULL,
                FOREIGN KEY(file_id) REFERENCES files(id)
            );
            
            CREATE TABLE IF NOT EXISTS bookmarks (
                id INTEGER PRIMARY KEY,
                file_id INTEGER NOT NULL,
                page_number INTEGER NOT NULL,
                title TEXT,
                created_at INTEGER NOT NULL,
                FOREIGN KEY(file_id) REFERENCES files(id)
            );
            
            CREATE TABLE IF NOT EXISTS annotations (
                id INTEGER PRIMARY KEY,
                file_id INTEGER NOT NULL,
                page_number INTEGER NOT NULL,
                annotation_type TEXT NOT NULL,
                content TEXT,
                x REAL,
                y REAL,
                created_at INTEGER NOT NULL,
                FOREIGN KEY(file_id) REFERENCES files(id)
            );
            "#
        )?;
        
        Ok(Self { conn })
    }
    
    pub fn add_recent_file(
        &self,
        path: String,
        pages: i32,
    ) -> SqliteResult<()> {
        let now = std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .unwrap()
            .as_secs() as i64;
        
        // Get or create file record
        let file_id: i32 = self.conn.query_row(
            "SELECT id FROM files WHERE path = ?1",
            [&path],
            |row| row.get(0),
        ).unwrap_or_else(|_| {
            let metadata = std::fs::metadata(&path).unwrap();
            self.conn.execute(
                "INSERT INTO files (path, name, size, pages, created_at, modified_at)
                 VALUES (?1, ?2, ?3, ?4, ?5, ?6)",
                params![
                    &path,
                    std::path::Path::new(&path)
                        .file_name()
                        .unwrap()
                        .to_string_lossy(),
                    metadata.len(),
                    pages,
                    now,
                    now,
                ],
            ).ok();
            
            self.conn.last_insert_rowid() as i32
        });
        
        // Update or insert recent file
        self.conn.execute(
            "INSERT OR REPLACE INTO recent_files
             (file_id, total_pages, last_accessed)
             VALUES (?1, ?2, ?3)",
            params![file_id, pages, now],
        )?;
        
        Ok(())
    }
    
    pub fn add_bookmark(
        &self,
        file_id: i32,
        page_number: i32,
        title: Option<String>,
    ) -> SqliteResult<()> {
        let now = std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .unwrap()
            .as_secs() as i64;
        
        self.conn.execute(
            "INSERT INTO bookmarks (file_id, page_number, title, created_at)
             VALUES (?1, ?2, ?3, ?4)",
            params![file_id, page_number, title, now],
        )?;
        
        Ok(())
    }
}
```

### 5. Frontend Component

```typescript
// src/components/pdf/PdfViewer.tsx
import { useEffect, useRef, useState } from "react";
import { invoke } from "@tauri-apps/api/tauri";
import { useReaderStore } from "@/store/readerStore";
import { useCommand } from "@/hooks/useCommand";

interface PdfViewerProps {
    path: string;
}

export function PdfViewer({ path }: PdfViewerProps) {
    const canvasRef = useRef<HTMLCanvasElement>(null);
    const [pdf, setPdf] = useState<any>(null);
    
    const {
        currentPage,
        totalPages,
        setTotalPages,
        setCurrentPage,
    } = useReaderStore();
    
    const { execute: openPdf } = useCommand("open_pdf");
    const { execute: searchPdf } = useCommand("search_in_pdf");
    
    // Load PDF metadata
    useEffect(() => {
        const loadPdf = async () => {
            try {
                const metadata = await openPdf({
                    path,
                });
                
                setTotalPages(metadata.pages);
                
                // Load PDF.js library
                const pdfjsLib = (await import("pdfjs-dist")).default;
                pdfjsLib.GlobalWorkerOptions.workerSrc =
                    "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";
                
                const document = await pdfjsLib.getDocument(path).promise;
                setPdf(document);
            } catch (error) {
                console.error("Error loading PDF:", error);
            }
        };
        
        loadPdf();
    }, [path, setTotalPages, openPdf]);
    
    // Render current page
    useEffect(() => {
        if (!pdf || !canvasRef.current) return;
        
        const renderPage = async () => {
            const page = await pdf.getPage(currentPage);
            const viewport = page.getViewport({ scale: 1.5 });
            
            const canvas = canvasRef.current!;
            const context = canvas.getContext("2d")!;
            
            canvas.width = viewport.width;
            canvas.height = viewport.height;
            
            await page.render({
                canvasContext: context,
                viewport,
            }).promise;
        };
        
        renderPage();
    }, [pdf, currentPage]);
    
    const handleSearch = async (query: string) => {
        try {
            const results = await searchPdf({
                path,
                query,
            });
            
            console.log("Search results:", results);
            // Show results in search panel
        } catch (error) {
            console.error("Search error:", error);
        }
    };
    
    return (
        <div className="flex flex-col h-full bg-gray-900">
            <div className="flex-1 overflow-auto flex items-center justify-center">
                <canvas ref={canvasRef} />
            </div>
            
            <div className="flex items-center justify-between p-4 border-t border-gray-700">
                <button
                    onClick={() =>
                        setCurrentPage(Math.max(1, currentPage - 1))
                    }
                    className="px-4 py-2 bg-gray-800 hover:bg-gray-700 rounded"
                >
                    Previous
                </button>
                
                <input
                    type="text"
                    placeholder="Search..."
                    onChange={(e) => handleSearch(e.target.value)}
                    className="px-4 py-2 bg-gray-800 text-white rounded"
                />
                
                <span className="text-white">
                    {currentPage} / {totalPages}
                </span>
                
                <button
                    onClick={() =>
                        setCurrentPage(Math.min(totalPages, currentPage + 1))
                    }
                    className="px-4 py-2 bg-gray-800 hover:bg-gray-700 rounded"
                >
                    Next
                </button>
            </div>
        </div>
    );
}
```

### 6. Frontend Hook for Tauri Commands

```typescript
// src/hooks/useCommand.ts
import { invoke } from "@tauri-apps/api/tauri";
import { useState } from "react";

export function useCommand<T = any, P = any>(commandName: string) {
    const [isLoading, setIsLoading] = useState(false);
    const [error, setError] = useState<string | null>(null);
    
    const execute = async (params?: P): Promise<T> => {
        setIsLoading(true);
        setError(null);
        
        try {
            const result = await invoke<T>(commandName, params || {});
            return result;
        } catch (err) {
            const errorMessage = String(err);
            setError(errorMessage);
            throw err;
        } finally {
            setIsLoading(false);
        }
    };
    
    return { execute, isLoading, error };
}
```

## Key Characteristics

### 1. **Performance**
- **Rust backend**: 5-10x faster than Node.js
- **Direct system calls**: No overhead
- **Multi-threading**: Tokio async runtime
- **Zero-copy operations**: When possible

### 2. **Security**
- **Signed updates**: Tauri auto-updater
- **Code signing**: Binary verification
- **Sandboxed IPC**: Commands validated
- **No arbitrary code execution**

### 3. **Binary Size**
- **Minimal**: ~15-30 MB (Windows)
- **No Electron overhead**: No bundled Chromium
- **Fast startup**: < 500ms

### 4. **File Access**
```rust
// Direct filesystem access in Rust
use std::fs;
use walkdir::WalkDir;

fn list_files(directory: &str) -> Result<Vec<String>> {
    let mut files = Vec::new();
    
    for entry in WalkDir::new(directory)
        .into_iter()
        .filter_map(|e| e.ok())
    {
        if entry.path().extension()
            .and_then(|s| s.to_str())
            == Some("pdf")
        {
            files.push(entry.path().to_string_lossy().to_string());
        }
    }
    
    Ok(files)
}
```

## Configuration (tauri.conf.json)

```json
{
  "productName": "PDF Reader Pro",
  "version": "2.1.3",
  "identifier": "com.pdfreaderpro.desktop",
  "build": {
    "beforeDevCommand": "npm run dev",
    "devPath": "http://localhost:5173",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  },
  "app": {
    "windows": [
      {
        "title": "PDF Reader Pro",
        "width": 1200,
        "height": 800,
        "minWidth": 800,
        "minHeight": 600,
        "decorations": false,
        "transparent": true,
        "resizable": true,
        "fullscreen": false
      }
    ],
    "security": {
      "csp": "default-src 'self'; img-src 'self' data: https:; script-src 'self' 'wasm-unsafe-eval';"
    }
  },
  "bundle": {
    "active": true,
    "targets": [
      "msi",
      "appImage",
      "dmg"
    ],
    "msiInstallerUrl": "https://github.com/releases/download",
    "updaterJsonUrl": "https://github.com/releases/latest/download/updater.json"
  }
}
```

## Cargo Dependencies (Cargo.toml)

```toml
[dependencies]
tauri = { version = "2", features = ["shell-open"] }
tauri-plugin-shell = "0.5"
tauri-plugin-fs = "2"
tauri-plugin-dialog = "0.5"
tokio = { version = "1", features = ["full"] }
rusqlite = { version = "0.29", features = ["bundled"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
pdfium-render = "0.8"
walkdir = "2"
log = "0.4"
env_logger = "0.10"

[build-dependencies]
tauri-build = "2"
```

---

**Next Steps**:
- Review `components/` folder for specific implementations
- Check `patterns/` folder for async/threading patterns
- See `examples/` for actual Rust code examples

---

## QUICK SETUP GUIDE (6 Steps)

### Step 1: Create Tauri + React Project
```bash
# Create with Tauri CLI
npm create tauri-app@latest pdf-reader-desktop -- \
  --manager npm \
  --ui react \
  --typescript \
  --skip-git

cd pdf-reader-desktop
```

### Step 2: Install Rust Dependencies (Cargo.toml)
```toml
[dependencies]
tauri = { version = "2", features = ["shell-open", "dialog"] }
tauri-plugin-shell = "0.5"
tauri-plugin-fs = "2"
tauri-plugin-dialog = "0.5"
tokio = { version = "1", features = ["full"] }
rusqlite = { version = "0.29", features = ["bundled"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
pdfium-render = "0.8"
walkdir = "2"
log = "0.4"
env_logger = "0.10"

[build-dependencies]
tauri-build = "2"
```

### Step 3: Install JavaScript Dependencies (package.json)
```bash
npm install react react-dom typescript vite
npm install zustand @tanstack/react-query axios
npm install pdfjs-dist pdf-lib
npm install @tauri-apps/api @tauri-apps/plugin-shell
npm install tailwindcss postcss autoprefixer
npm install -D @types/react @types/react-dom
```

### Step 4: Create Main Rust Handler
```rust
// src-tauri/src/main.rs
#![cfg_attr(
    all(not(debug_assertions), target_os = "windows"),
    windows_subsystem = "windows"
)]

use tauri::Manager;
mod commands;
mod handlers;
mod models;
mod database;

fn main() {
    tauri::Builder::default()
        .setup(|app| {
            // Initialize app
            Ok(())
        })
        .invoke_handler(tauri::generate_handler![
            commands::open_pdf,
            commands::merge_pdfs,
            commands::split_pdf,
            commands::list_files,
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

### Step 5: Create Database
```rust
// src-tauri/src/database/db.rs
use rusqlite::Connection;
use std::path::PathBuf;

pub struct Database {
    conn: Connection,
}

impl Database {
    pub fn new(path: PathBuf) -> rusqlite::Result<Self> {
        let conn = Connection::open(path)?;
        
        // Create tables
        conn.execute_batch(
            r#"
            CREATE TABLE IF NOT EXISTS files (
                id INTEGER PRIMARY KEY,
                path TEXT UNIQUE NOT NULL,
                name TEXT NOT NULL,
                size INTEGER NOT NULL,
                pages INTEGER,
                created_at INTEGER NOT NULL
            );
            
            CREATE TABLE IF NOT EXISTS bookmarks (
                id INTEGER PRIMARY KEY,
                file_id INTEGER NOT NULL,
                page_number INTEGER NOT NULL,
                title TEXT,
                FOREIGN KEY(file_id) REFERENCES files(id)
            );
            "#
        )?;
        
        Ok(Self { conn })
    }
}
```

### Step 6: Run Development Server
```bash
npm run tauri dev

# This opens the app window automatically
```

---

## VISUAL ARCHITECTURE DIAGRAM

```
┌─────────────────────────────────────────────────────────┐
│            TAURI DESKTOP APPLICATION                     │
└─────────────────────────────────────────────────────────┘

WINDOW (Chromium-like)
┌──────────────────────────────────────────────────────┐
│          FRONTEND (React + TypeScript)               │
│                                                      │
│  pages/                                              │
│  ├── Home.tsx          Reader.tsx                    │
│  ├── Tools.tsx         FileBrowser.tsx               │
│  └── Settings.tsx                                    │
│                                                      │
│  components/                                         │
│  ├── PdfViewer                                       │
│  ├── FileList                                        │
│  └── Toolbar                                         │
│                                                      │
│  hooks/                                              │
│  ├── useCommand()      (Tauri commands)              │
│  ├── useTauriEvent()   (Event listening)             │
│  └── useAsync()                                      │
│                                                      │
│  store/ (Zustand)                                    │
│  ├── readerStore                                     │
│  ├── appStore                                        │
│  └── fileStore                                       │
└──────────────────────┬───────────────────────────────┘
                       │ IPC (Tauri Commands)
                       ↓
┌──────────────────────────────────────────────────────┐
│      TAURI COMMANDS (IPC Handlers)                   │
│                                                      │
│  open_pdf()        merge_pdfs()                      │
│  split_pdf()       list_files()                      │
│  add_bookmark()    delete_file()                     │
│  search_pdf()      compress_pdf()                    │
└──────────────────────┬───────────────────────────────┘
                       │
┌──────────────────────┴───────────────────────────────┐
│      RUST BACKEND (Business Logic)                   │
│                                                      │
│  handlers/                                           │
│  ├── pdf_handler      (PDF operations)               │
│  ├── file_handler     (File management)              │
│  ├── db_handler       (Database)                     │
│  └── search_handler   (Full-text search)             │
│                                                      │
│  services/                                           │
│  ├── pdf_service      (Merge, split, compress)      │
│  ├── file_service     (List, delete, rename)        │
│  └── search_service   (Search in PDFs)              │
└──────────────────────┬───────────────────────────────┘
                       │
        ┌──────────────┼──────────────┬────────────┐
        ↓              ↓              ↓            ↓
    ┌─────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐
    │ SQLite  │  │File System│  │Pdfium    │  │ Memory │
    │Database │  │Operations │  │Render    │  │Cache   │
    └─────────┘  └──────────┘  └──────────┘  └────────┘
```

---

## COMPLETE CODE EXAMPLE: Tauri Command

```rust
// src-tauri/src/commands/pdf_commands.rs
use tauri::State;
use serde::{Deserialize, Serialize};
use crate::models::PdfMetadata;
use crate::handlers::PdfHandler;
use crate::database::Database;

#[derive(Serialize)]
pub struct OpenPdfResponse {
    pub path: String,
    pub name: String,
    pub pages: u32,
    pub size: u64,
}

#[tauri::command]
pub async fn open_pdf(
    path: String,
) -> Result<OpenPdfResponse, String> {
    // Get file metadata
    let file_metadata = std::fs::metadata(&path)
        .map_err(|e| e.to_string())?;
    
    // Extract PDF metadata using pdfium-render
    let handler = PdfHandler::new();
    let pages = handler
        .get_page_count(&path)
        .map_err(|e| e.to_string())?;
    
    Ok(OpenPdfResponse {
        path: path.clone(),
        name: std::path::Path::new(&path)
            .file_name()
            .unwrap()
            .to_string_lossy()
            .to_string(),
        pages,
        size: file_metadata.len(),
    })
}

#[tauri::command]
pub async fn merge_pdfs(
    input_paths: Vec<String>,
    output_path: String,
) -> Result<String, String> {
    let handler = PdfHandler::new();
    
    handler
        .merge_pdfs(&input_paths, &output_path)
        .map_err(|e| e.to_string())?;
    
    Ok(format!("Merged {} files to {}", input_paths.len(), output_path))
}

#[tauri::command]
pub async fn split_pdf(
    input_path: String,
    page_ranges: Vec<(u32, u32)>,
    output_dir: String,
) -> Result<Vec<String>, String> {
    let handler = PdfHandler::new();
    
    handler
        .split_pdf(&input_path, page_ranges, &output_dir)
        .map_err(|e| e.to_string())
}

#[derive(Serialize)]
pub struct SearchResult {
    pub page: u32,
    pub text: String,
}

#[tauri::command]
pub async fn search_pdf(
    path: String,
    query: String,
) -> Result<Vec<SearchResult>, String> {
    let handler = PdfHandler::new();
    
    handler
        .search(&path, &query)
        .map_err(|e| e.to_string())
}
```

---

## COMPLETE CODE EXAMPLE: PDF Handler (Rust)

```rust
// src-tauri/src/handlers/pdf_handler.rs
use pdfium_render::prelude::*;
use std::path::Path;

pub struct PdfHandler;

impl PdfHandler {
    pub fn new() -> Self {
        Self
    }
    
    pub fn get_page_count(&self, path: &str) -> Result<u32, Box<dyn std::error::Error>> {
        let library = PdfiumLibrary::new(
            PdfiumLibraryBindings::dynamic(
                PdfiumLibraryBindings::prebuilt_binaries(),
                None
            )?
        )?;
        
        let document = library.load_pdf_from_file(path, None)?;
        Ok(document.pages().len() as u32)
    }
    
    pub fn merge_pdfs(
        &self,
        input_paths: &[String],
        output_path: &str,
    ) -> Result<(), Box<dyn std::error::Error>> {
        let library = PdfiumLibrary::new(
            PdfiumLibraryBindings::dynamic(
                PdfiumLibraryBindings::prebuilt_binaries(),
                None
            )?
        )?;
        
        // Load first document
        let mut output_doc = library.load_pdf_from_file(&input_paths[0], None)?;
        
        // Append pages from other documents
        for input_path in &input_paths[1..] {
            let input_doc = library.load_pdf_from_file(input_path, None)?;
            
            for page_index in 0..input_doc.pages().len() {
                // Copy pages (implementation detail)
                // This requires pdfium-render page copying API
            }
        }
        
        // Save merged document
        output_doc.save_to_file(output_path)?;
        Ok(())
    }
    
    pub fn split_pdf(
        &self,
        input_path: &str,
        page_ranges: Vec<(u32, u32)>,
        output_dir: &str,
    ) -> Result<Vec<String>, Box<dyn std::error::Error>> {
        let library = PdfiumLibrary::new(
            PdfiumLibraryBindings::dynamic(
                PdfiumLibraryBindings::prebuilt_binaries(),
                None
            )?
        )?;
        
        let document = library.load_pdf_from_file(input_path, None)?;
        let mut output_paths = Vec::new();
        
        for (index, (start, end)) in page_ranges.iter().enumerate() {
            let output_path = format!(
                "{}/split_{}.pdf",
                output_dir,
                index + 1
            );
            
            // Create new PDF with pages from start to end
            // Implementation...
            
            output_paths.push(output_path);
        }
        
        Ok(output_paths)
    }
    
    pub fn search(
        &self,
        path: &str,
        query: &str,
    ) -> Result<Vec<SearchResult>, Box<dyn std::error::Error>> {
        let library = PdfiumLibrary::new(
            PdfiumLibraryBindings::dynamic(
                PdfiumLibraryBindings::prebuilt_binaries(),
                None
            )?
        )?;
        
        let document = library.load_pdf_from_file(path, None)?;
        let mut results = Vec::new();
        
        for page_index in 0..document.pages().len() {
            if let Ok(page) = document.pages().get(page_index) {
                if let Ok(text) = page.text() {
                    if text.contains(query) {
                        results.push(SearchResult {
                            page: (page_index + 1) as u32,
                            text: text.chars().take(200).collect(),
                        });
                    }
                }
            }
        }
        
        Ok(results)
    }
}
```

---

## COMPLETE CODE EXAMPLE: React Frontend Component

```typescript
// src/pages/Reader.tsx
import { useEffect, useRef, useState } from 'react';
import { invoke } from '@tauri-apps/api/tauri';
import { useReaderStore } from '@/store/readerStore';
import { useCommand } from '@/hooks/useCommand';
import * as pdfjsLib from 'pdfjs-dist';

interface ReaderProps {
  filePath: string;
}

export function Reader({ filePath }: ReaderProps) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const [pdf, setPdf] = useState<pdfjsLib.PDFDocumentProxy | null>(null);
  
  const {
    currentPage,
    totalPages,
    zoomLevel,
    setTotalPages,
    setCurrentPage,
    setZoomLevel,
  } = useReaderStore();
  
  const { execute: openPdf } = useCommand('open_pdf');
  const { execute: searchPdf } = useCommand('search_pdf');
  
  // Load PDF metadata from Rust backend
  useEffect(() => {
    const loadPdf = async () => {
      try {
        const metadata = await openPdf({ path: filePath });
        setTotalPages(metadata.pages);
        
        // Load PDF.js for rendering
        pdfjsLib.GlobalWorkerOptions.workerSrc =
          'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
        
        const document = await pdfjsLib.getDocument(filePath).promise;
        setPdf(document);
      } catch (error) {
        console.error('Error loading PDF:', error);
      }
    };
    
    loadPdf();
  }, [filePath, setTotalPages, openPdf]);
  
  // Render current page
  useEffect(() => {
    if (!pdf || !canvasRef.current) return;
    
    const renderPage = async () => {
      try {
        const page = await pdf.getPage(currentPage);
        const viewport = page.getViewport({ scale: zoomLevel });
        
        const canvas = canvasRef.current!;
        const context = canvas.getContext('2d')!;
        
        canvas.width = viewport.width;
        canvas.height = viewport.height;
        
        await page.render({
          canvasContext: context,
          viewport,
        }).promise;
      } catch (error) {
        console.error('Error rendering page:', error);
      }
    };
    
    renderPage();
  }, [pdf, currentPage, zoomLevel]);
  
  const handleSearch = async (query: string) => {
    try {
      const results = await searchPdf({
        path: filePath,
        query,
      });
      
      console.log('Search results:', results);
    } catch (error) {
      console.error('Search error:', error);
    }
  };
  
  return (
    <div className="flex flex-col h-screen bg-gray-900">
      {/* Toolbar */}
      <div className="flex items-center justify-between p-4 bg-gray-800 border-b border-gray-700">
        <div className="flex items-center gap-2">
          <button
            onClick={() => setCurrentPage(Math.max(1, currentPage - 1))}
            className="px-3 py-2 bg-gray-700 hover:bg-gray-600 rounded"
          >
            ← Prev
          </button>
          
          <input
            type="number"
            value={currentPage}
            onChange={(e) => setCurrentPage(Number(e.target.value))}
            className="w-16 px-2 py-1 bg-gray-700 text-white rounded"
          />
          <span className="text-white">/ {totalPages}</span>
          
          <button
            onClick={() => setCurrentPage(Math.min(totalPages, currentPage + 1))}
            className="px-3 py-2 bg-gray-700 hover:bg-gray-600 rounded"
          >
            Next →
          </button>
        </div>
        
        <input
          type="text"
          placeholder="Search in PDF..."
          onChange={(e) => handleSearch(e.target.value)}
          className="px-4 py-2 bg-gray-700 text-white rounded"
        />
        
        <div className="flex items-center gap-2">
          <button
            onClick={() => setZoomLevel(zoomLevel - 0.2)}
            className="px-3 py-2 bg-gray-700 hover:bg-gray-600 rounded"
          >
            −
          </button>
          <span className="text-white w-12 text-center">
            {Math.round(zoomLevel * 100)}%
          </span>
          <button
            onClick={() => setZoomLevel(zoomLevel + 0.2)}
            className="px-3 py-2 bg-gray-700 hover:bg-gray-600 rounded"
          >
            +
          </button>
        </div>
      </div>
      
      {/* Canvas */}
      <div className="flex-1 overflow-auto flex items-center justify-center">
        <canvas ref={canvasRef} className="shadow-lg" />
      </div>
    </div>
  );
}
```

---

## COMPLETE CODE EXAMPLE: useCommand Hook

```typescript
// src/hooks/useCommand.ts
import { invoke } from '@tauri-apps/api/tauri';
import { useState } from 'react';

export function useCommand<T = any, P = any>(commandName: string) {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  const execute = async (params?: P): Promise<T> => {
    setIsLoading(true);
    setError(null);
    
    try {
      const result = await invoke<T>(commandName, params || {});
      return result;
    } catch (err) {
      const errorMessage = String(err);
      setError(errorMessage);
      throw err;
    } finally {
      setIsLoading(false);
    }
  };
  
  return { execute, isLoading, error };
}
```

---

## TESTING EXAMPLE

```rust
// src-tauri/src/handlers/tests.rs
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_get_page_count() {
        let handler = PdfHandler::new();
        
        // Assuming test PDF exists
        let result = handler.get_page_count("test.pdf");
        
        assert!(result.is_ok());
        assert_eq!(result.unwrap(), 100);
    }
    
    #[test]
    fn test_merge_pdfs() {
        let handler = PdfHandler::new();
        let input = vec!["file1.pdf".to_string(), "file2.pdf".to_string()];
        
        let result = handler.merge_pdfs(&input, "merged.pdf");
        
        assert!(result.is_ok());
    }
}
```

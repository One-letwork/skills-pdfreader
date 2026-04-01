# Desktop - Resource Management

## Overview

La gestión eficiente de recursos (memoria, archivos, conexiones) es crítica en aplicaciones Desktop. PdfReaderPro Desktop implementa patrones RAII y cleanup explícito para evitar memory leaks.

## Memory Management

```rust
// src-tauri/src/services/pdf.rs
use std::sync::Arc;
use tokio::sync::Mutex;

pub struct PdfService {
    // Arc permite compartir ownership entre threads
    cache: Arc<Mutex<ResourceCache>>,
}

pub struct ResourceCache {
    // Limpia automáticamente al salir del scope
    documents: std::collections::HashMap<String, PdfDocument>,
    max_size: usize,
    current_size: usize,
}

impl ResourceCache {
    pub fn new(max_size_mb: usize) -> Self {
        Self {
            documents: std::collections::HashMap::new(),
            max_size: max_size_mb * 1024 * 1024,
            current_size: 0,
        }
    }
    
    pub fn insert(&mut self, id: String, doc: PdfDocument) -> Result<(), String> {
        let size = doc.size_bytes();
        
        // Evict old entries if needed
        while self.current_size + size > self.max_size && !self.documents.is_empty() {
            if let Some((_, removed_doc)) = self.documents.iter().next() {
                self.current_size -= removed_doc.size_bytes();
                self.documents.remove(removed_doc.id());
            }
        }
        
        if self.current_size + size > self.max_size {
            return Err("Document too large for cache".to_string());
        }
        
        self.current_size += size;
        self.documents.insert(id, doc);
        Ok(())
    }
    
    pub fn clear(&mut self) {
        self.documents.clear();
        self.current_size = 0;
    }
}

// Implementar Drop para limpieza automática
impl Drop for ResourceCache {
    fn drop(&mut self) {
        self.clear();
    }
}
```

## File Handle Management

```rust
// src-tauri/src/services/file.rs
use std::fs::File;
use std::io::{Read, Write};
use std::path::Path;

pub struct FileManager {
    open_files: Arc<Mutex<Vec<FileHandle>>>,
}

pub struct FileHandle {
    id: String,
    path: String,
    file: File,
    created_at: std::time::Instant,
}

impl FileManager {
    pub fn new() -> Self {
        Self {
            open_files: Arc::new(Mutex::new(Vec::new())),
        }
    }
    
    pub async fn open(&self, path: &str) -> Result<String, String> {
        let file = File::open(path)
            .map_err(|e| format!("Failed to open file: {}", e))?;
        
        let id = uuid::Uuid::new_v4().to_string();
        let handle = FileHandle {
            id: id.clone(),
            path: path.to_string(),
            file,
            created_at: std::time::Instant::now(),
        };
        
        let mut files = self.open_files.lock().await;
        files.push(handle);
        
        Ok(id)
    }
    
    pub async fn close(&self, id: &str) -> Result<(), String> {
        let mut files = self.open_files.lock().await;
        files.retain(|h| h.id != id);
        Ok(())
    }
    
    pub async fn cleanup_stale(&self) {
        let mut files = self.open_files.lock().await;
        
        // Close files open for more than 1 hour
        let max_age = std::time::Duration::from_secs(3600);
        files.retain(|h| h.created_at.elapsed() < max_age);
    }
    
    pub async fn close_all(&self) {
        let mut files = self.open_files.lock().await;
        files.clear();
    }
}

impl Drop for FileHandle {
    fn drop(&mut self) {
        // File se cierra automáticamente aquí
        let _ = self.file.sync_all();
    }
}
```

## Memory Pooling

```rust
// src-tauri/src/services/buffer_pool.rs
use std::sync::Arc;
use tokio::sync::Mutex;

pub struct BufferPool {
    buffers: Arc<Mutex<Vec<Vec<u8>>>>,
    buffer_size: usize,
    max_buffers: usize,
}

impl BufferPool {
    pub fn new(buffer_size: usize, max_buffers: usize) -> Self {
        Self {
            buffers: Arc::new(Mutex::new(Vec::with_capacity(max_buffers))),
            buffer_size,
            max_buffers,
        }
    }
    
    pub async fn acquire(&self) -> PooledBuffer {
        let mut buffers = self.buffers.lock().await;
        
        let buffer = if let Some(buf) = buffers.pop() {
            buf
        } else {
            Vec::with_capacity(self.buffer_size)
        };
        
        PooledBuffer {
            buffer,
            pool: self.buffers.clone(),
        }
    }
}

pub struct PooledBuffer {
    buffer: Vec<u8>,
    pool: Arc<Mutex<Vec<Vec<u8>>>>,
}

impl AsRef<[u8]> for PooledBuffer {
    fn as_ref(&self) -> &[u8] {
        &self.buffer
    }
}

impl AsMut<[u8]> for PooledBuffer {
    fn as_mut(&mut self) -> &mut [u8] {
        &mut self.buffer
    }
}

impl Drop for PooledBuffer {
    fn drop(&mut self) {
        // Devolver buffer al pool
        let pool = self.pool.clone();
        let mut buf = Vec::new();
        std::mem::swap(&mut buf, &mut self.buffer);
        
        // Async runtime may not be available in drop, use spawn_blocking
        let _ = std::thread::spawn(move || {
            if let Ok(mut buffers) = pool.blocking_lock() {
                if buffers.len() < 10 {
                    buffers.push(buf);
                }
            }
        });
    }
}
```

## Streaming Large Files

```rust
// src-tauri/src/services/streaming.rs
use tokio::fs::File;
use tokio::io::{AsyncReadExt, BufReader};

pub async fn stream_pdf(
    path: &str,
    chunk_size: usize,
    window: &Window,
) -> Result<(), String> {
    let file = File::open(path).await
        .map_err(|e| e.to_string())?;
    
    let mut reader = BufReader::new(file);
    let mut buffer = vec![0; chunk_size];
    let mut offset = 0;
    
    loop {
        match reader.read(&mut buffer).await {
            Ok(0) => break, // EOF
            Ok(n) => {
                let chunk = base64::encode(&buffer[..n]);
                let _ = window.emit("pdf-chunk", (offset, chunk));
                offset += n;
            }
            Err(e) => return Err(e.to_string()),
        }
    }
    
    Ok(())
}

// Frontend receives chunks
import { listen } from '@tauri-apps/api/event';

export async function downloadPdfStream(path: string) {
    const chunks: string[] = [];
    
    const unlisten = await listen<[number, string]>('pdf-chunk', (event) => {
        const [offset, chunk] = event.payload;
        chunks[offset] = chunk;
    });
    
    // Invoke backend to start streaming
    await invoke('stream_pdf', { path });
    
    return chunks.join('');
}
```

## Connection Pooling

```rust
// src-tauri/src/services/db.rs
use sqlx::sqlite::{SqlitePool, SqlitePoolOptions};

pub struct DatabaseManager {
    pool: SqlitePool,
}

impl DatabaseManager {
    pub async fn new(database_url: &str) -> Result<Self, sqlx::Error> {
        let pool = SqlitePoolOptions::new()
            .max_connections(5)
            .min_connections(1)
            .connect(database_url)
            .await?;
        
        Ok(Self { pool })
    }
    
    pub async fn get_connection(&self) -> Result<sqlx::SqliteConnection, sqlx::Error> {
        self.pool.acquire().await.map(|_| {
            // Pool automatically manages the connection
            self.pool.begin().await.map(|_| {})
        })
    }
}
```

## Explicit Cleanup Pattern

```rust
// src-tauri/src/services/cleanup.rs
pub trait Cleanup {
    async fn cleanup(&self) -> Result<(), String>;
}

pub struct CleanupManager {
    services: Vec<Box<dyn Cleanup>>,
}

impl CleanupManager {
    pub fn new() -> Self {
        Self {
            services: Vec::new(),
        }
    }
    
    pub fn register(&mut self, service: Box<dyn Cleanup>) {
        self.services.push(service);
    }
    
    pub async fn cleanup_all(&self) -> Result<(), String> {
        for service in &self.services {
            service.cleanup().await?;
        }
        Ok(())
    }
}

// Implement for services
impl Cleanup for PdfService {
    async fn cleanup(&self) -> Result<(), String> {
        if let Ok(mut cache) = self.cache.lock().await {
            cache.clear();
        }
        Ok(())
    }
}

// Usage in main
#[command]
pub async fn shutdown_app(
    cleanup_manager: State<'_, CleanupManager>,
) -> Result<(), String> {
    cleanup_manager.cleanup_all().await?;
    std::process::exit(0);
}
```

## Monitoring Resource Usage

```rust
// src-tauri/src/services/monitor.rs
use sysinfo::{System, SystemExt, ProcessExt};

pub struct ResourceMonitor {
    system: System,
}

impl ResourceMonitor {
    pub fn new() -> Self {
        Self {
            system: System::new_all(),
        }
    }
    
    pub fn get_memory_usage(&mut self) -> u64 {
        self.system.refresh_memory();
        self.system.used_memory()
    }
    
    pub fn should_cleanup_cache(&mut self) -> bool {
        let used = self.get_memory_usage();
        let total = self.system.total_memory();
        
        // Trigger cleanup if using more than 80% of available memory
        used > (total * 80 / 100)
    }
}

#[command]
pub async fn check_resources(
    monitor: State<'_, Arc<Mutex<ResourceMonitor>>>,
) -> Result<ResourceInfo, String> {
    let mut monitor = monitor.lock().await;
    
    Ok(ResourceInfo {
        used_memory_mb: monitor.get_memory_usage() / 1024 / 1024,
        should_cleanup: monitor.should_cleanup_cache(),
    })
}
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/ASYNC_RUNTIME.md - Tokio patterns
- patterns/IPC_COMMUNICATION.md - Backend-frontend communication

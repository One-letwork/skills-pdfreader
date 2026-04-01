# Desktop - Async Runtime (Tokio)

## Overview

Tokio es el runtime asincrónico para Rust que maneja concurrencia en la aplicación Desktop. PdfReaderPro Desktop usa Tokio para operaciones I/O, procesamiento de PDFs y comunicación IPC sin bloquear la UI.

## Tokio Setup

```toml
# Cargo.toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

## Basic Runtime

```rust
// src/main.rs
use tauri::Manager;

#[tokio::main]
async fn main() {
    tauri::Builder::default()
        .setup(|app| {
            // Setup async operations here
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

## Tauri Command Handlers

```rust
// src-tauri/src/commands/pdf.rs
use tauri::State;
use crate::services::pdf::PdfService;
use std::sync::Arc;

#[tauri::command]
pub async fn open_pdf(
    path: String,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<PdfMetadata, String> {
    pdf_service
        .open_pdf(&path)
        .await
        .map_err(|e| e.to_string())
}

#[tauri::command]
pub async fn get_page(
    file_id: String,
    page_number: usize,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<Vec<u8>, String> {
    pdf_service
        .render_page(&file_id, page_number)
        .await
        .map_err(|e| e.to_string())
}

#[tauri::command]
pub async fn merge_pdfs(
    file_ids: Vec<String>,
    output_name: String,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<String, String> {
    pdf_service
        .merge(&file_ids, &output_name)
        .await
        .map_err(|e| e.to_string())
}

#[tauri::command]
pub async fn compress_pdf(
    file_id: String,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<PdfMetadata, String> {
    pdf_service
        .compress(&file_id)
        .await
        .map_err(|e| e.to_string())
}
```

## Service Implementation

```rust
// src-tauri/src/services/pdf.rs
use std::sync::Arc;
use tokio::sync::Mutex;
use pdfium_render::prelude::*;

pub struct PdfService {
    pdfium: Pdfium,
    cache: Arc<Mutex<PdfCache>>,
}

impl PdfService {
    pub fn new() -> Result<Self, Box<dyn std::error::Error>> {
        let pdfium = Pdfium::new(
            Pdfium::bind_to_library(
                Pdfium::pdfium_platform_library_name()
            )?
        )?;
        
        Ok(Self {
            pdfium,
            cache: Arc::new(Mutex::new(PdfCache::new())),
        })
    }
    
    pub async fn open_pdf(&self, path: &str) -> Result<PdfMetadata, Box<dyn std::error::Error>> {
        let path = path.to_string();
        
        // Load in blocking task to avoid blocking async runtime
        let pdfium = self.pdfium.clone();
        let document = tokio::task::spawn_blocking(move || {
            pdfium.load_pdf_from_file(&path, None)
        })
        .await??;
        
        let metadata = PdfMetadata {
            id: uuid::Uuid::new_v4().to_string(),
            name: std::path::Path::new(path)
                .file_name()
                .unwrap()
                .to_string_lossy()
                .to_string(),
            pages: document.pages().len(),
            size: std::fs::metadata(&path)?.len(),
            created_at: chrono::Local::now().to_rfc3339(),
        };
        
        let mut cache = self.cache.lock().await;
        cache.insert(metadata.id.clone(), document);
        
        Ok(metadata)
    }
    
    pub async fn render_page(
        &self,
        file_id: &str,
        page_number: usize,
    ) -> Result<Vec<u8>, Box<dyn std::error::Error>> {
        let cache = self.cache.lock().await;
        let document = cache.get(file_id)
            .ok_or("Document not found")?;
        
        let page = document.pages().get(page_number)
            .ok_or("Page not found")?;
        
        // Render to PNG in blocking task
        let image = page.render_to_image(None)?;
        let mut png_data = Vec::new();
        image.save_to_writer(&mut png_data)?;
        
        Ok(png_data)
    }
    
    pub async fn merge(
        &self,
        file_ids: &[String],
        output_name: &str,
    ) -> Result<String, Box<dyn std::error::Error>> {
        // Merge logic using pdfium-render
        // Returns new file ID
        Ok("merged_id".to_string())
    }
    
    pub async fn compress(
        &self,
        file_id: &str,
    ) -> Result<PdfMetadata, Box<dyn std::error::Error>> {
        // Compression logic
        // Returns updated metadata
        Ok(PdfMetadata::default())
    }
}

struct PdfCache {
    documents: std::collections::HashMap<String, PdfDocument>,
}

impl PdfCache {
    fn new() -> Self {
        Self {
            documents: std::collections::HashMap::new(),
        }
    }
    
    fn insert(&mut self, id: String, doc: PdfDocument) {
        self.documents.insert(id, doc);
    }
    
    fn get(&self, id: &str) -> Option<&PdfDocument> {
        self.documents.get(id)
    }
}
```

## Concurrent Task Spawning

```rust
// src-tauri/src/commands/batch.rs
use tokio::task::JoinSet;

#[tauri::command]
pub async fn process_multiple_pdfs(
    file_ids: Vec<String>,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<Vec<ProcessResult>, String> {
    let mut set = JoinSet::new();
    
    for file_id in file_ids {
        let service = Arc::clone(&pdf_service);
        
        set.spawn(async move {
            match service.compress(&file_id).await {
                Ok(metadata) => ProcessResult {
                    file_id: file_id.clone(),
                    success: true,
                    error: None,
                    metadata: Some(metadata),
                },
                Err(e) => ProcessResult {
                    file_id: file_id.clone(),
                    success: false,
                    error: Some(e.to_string()),
                    metadata: None,
                },
            }
        });
    }
    
    let mut results = Vec::new();
    while let Some(result) = set.join_next().await {
        match result {
            Ok(res) => results.push(res),
            Err(e) => return Err(e.to_string()),
        }
    }
    
    Ok(results)
}
```

## Error Handling with Tokio

```rust
// src-tauri/src/services/error.rs
use thiserror::Error;

#[derive(Error, Debug)]
pub enum PdfError {
    #[error("PDF not found: {0}")]
    NotFound(String),
    
    #[error("Failed to render page: {0}")]
    RenderError(String),
    
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
    
    #[error("Tokio task error: {0}")]
    TaskError(String),
}

#[tauri::command]
pub async fn safe_operation(
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<String, String> {
    match pdf_service.some_operation().await {
        Ok(result) => Ok(result),
        Err(e) => {
            eprintln!("Error: {}", e);
            Err(format!("Operation failed: {}", e))
        }
    }
}
```

## Testing Async Functions

```rust
// src-tauri/src/services/pdf.rs

#[cfg(test)]
mod tests {
    use super::*;
    
    #[tokio::test]
    async fn test_open_pdf() {
        let service = PdfService::new().unwrap();
        let result = service.open_pdf("test.pdf").await;
        
        assert!(result.is_ok());
    }
    
    #[tokio::test]
    async fn test_concurrent_operations() {
        let service = Arc::new(PdfService::new().unwrap());
        
        let mut handles = vec![];
        
        for i in 0..10 {
            let service = Arc::clone(&service);
            
            let handle = tokio::spawn(async move {
                // Perform operation
                i
            });
            
            handles.push(handle);
        }
        
        for handle in handles {
            let result = handle.await;
            assert!(result.is_ok());
        }
    }
}
```

## Performance Considerations

```rust
// Use spawn_blocking for CPU-intensive operations
pub async fn intensive_operation() -> Result<Vec<u8>, Box<dyn std::error::Error>> {
    let result = tokio::task::spawn_blocking(|| {
        // CPU-intensive work here
        vec![]
    }).await?;
    
    Ok(result)
}

// Use select! for timeout handling
pub async fn operation_with_timeout() -> Result<String, String> {
    tokio::select! {
        result = perform_operation() => Ok(result),
        _ = tokio::time::sleep(std::time::Duration::from_secs(30)) => {
            Err("Operation timed out".to_string())
        }
    }
}
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/IPC_COMMUNICATION.md - Command invocation
- patterns/RESOURCE_MANAGEMENT.md - Memory and file handling

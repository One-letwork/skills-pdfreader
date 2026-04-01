# Desktop - IPC Communication

## Overview

Inter-Process Communication (IPC) en Tauri permite comunicación entre el backend Rust y el frontend React. Todos los estados y operaciones deben serializarse a través de comandos y eventos.

## Command Serialization

```rust
// src-tauri/src/types.rs
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug, Clone)]
pub struct PdfMetadata {
    pub id: String,
    pub name: String,
    pub pages: usize,
    pub size: u64,
    pub created_at: String,
}

#[derive(Serialize, Deserialize, Debug)]
pub struct SearchResult {
    pub page_number: usize,
    pub text: String,
    pub rect: SearchRect,
}

#[derive(Serialize, Deserialize, Debug)]
pub struct SearchRect {
    pub x: f32,
    pub y: f32,
    pub width: f32,
    pub height: f32,
}

#[derive(Serialize, Deserialize)]
pub struct MergePdfsRequest {
    pub file_ids: Vec<String>,
    pub output_name: String,
}

#[derive(Serialize, Deserialize)]
pub enum CommandResult<T> {
    Success(T),
    Error(String),
}
```

## Command Definition and Invocation

```rust
// src-tauri/src/commands/mod.rs
pub mod pdf;
pub mod file;
pub mod window;

// src-tauri/src/commands/pdf.rs
use tauri::{command, State};
use std::sync::Arc;

#[command]
pub async fn open_pdf(
    path: String,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<PdfMetadata, String> {
    pdf_service
        .open_pdf(&path)
        .await
        .map_err(|e| e.to_string())
}

#[command]
pub async fn render_page(
    file_id: String,
    page_number: u32,
    zoom: u32,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<String, String> {
    // Returns base64 encoded PNG
    pdf_service
        .render_page(&file_id, page_number as usize, zoom)
        .await
        .map_err(|e| e.to_string())
}

#[command]
pub async fn get_pdf_info(
    file_id: String,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<PdfMetadata, String> {
    pdf_service
        .get_info(&file_id)
        .await
        .map_err(|e| e.to_string())
}

#[command]
pub async fn search_pdf(
    file_id: String,
    query: String,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<Vec<SearchResult>, String> {
    pdf_service
        .search(&file_id, &query)
        .await
        .map_err(|e| e.to_string())
}

#[command]
pub async fn merge_pdfs(
    request: MergePdfsRequest,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<PdfMetadata, String> {
    pdf_service
        .merge(&request.file_ids, &request.output_name)
        .await
        .map_err(|e| e.to_string())
}
```

## Tauri Main Setup

```rust
// src-tauri/src/main.rs
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

mod commands;
mod services;
mod types;

use tauri::{Manager, State};
use std::sync::Arc;
use services::pdf::PdfService;

fn main() {
    tauri::Builder::default()
        .setup(|app| {
            // Initialize services
            let pdf_service = Arc::new(
                PdfService::new()
                    .expect("Failed to initialize PDF service")
            );
            
            // Make service available to commands
            app.manage(pdf_service);
            
            Ok(())
        })
        .invoke_handler(tauri::generate_handler![
            commands::pdf::open_pdf,
            commands::pdf::render_page,
            commands::pdf::get_pdf_info,
            commands::pdf::search_pdf,
            commands::pdf::merge_pdfs,
            commands::file::list_files,
            commands::file::delete_file,
            commands::window::minimize_window,
            commands::window::maximize_window,
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

## Frontend Invocation

```typescript
// src/lib/tauri/commands.ts
import { invoke } from '@tauri-apps/api/tauri';

export interface PdfMetadata {
    id: string;
    name: string;
    pages: number;
    size: number;
    created_at: string;
}

export async function openPdf(path: string): Promise<PdfMetadata> {
    return await invoke('open_pdf', { path });
}

export async function renderPage(
    fileId: string,
    pageNumber: number,
    zoom: number
): Promise<string> {
    return await invoke('render_page', {
        file_id: fileId,
        page_number: pageNumber,
        zoom,
    });
}

export async function searchPdf(
    fileId: string,
    query: string
): Promise<SearchResult[]> {
    return await invoke('search_pdf', {
        file_id: fileId,
        query,
    });
}

export async function mergePdfs(
    fileIds: string[],
    outputName: string
): Promise<PdfMetadata> {
    return await invoke('merge_pdfs', {
        file_ids: fileIds,
        output_name: outputName,
    });
}
```

## Events from Backend

```rust
// src-tauri/src/events.rs
use tauri::{Manager, Window};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
pub struct ProgressPayload {
    pub current: u32,
    pub total: u32,
}

pub fn emit_progress(window: &Window, current: u32, total: u32) {
    let _ = window.emit(
        "pdf-processing-progress",
        ProgressPayload { current, total }
    );
}

#[derive(Serialize, Deserialize)]
pub struct NotificationPayload {
    pub message: String,
    pub level: String, // "info", "warning", "error"
}

pub fn emit_notification(window: &Window, message: String, level: String) {
    let _ = window.emit(
        "notification",
        NotificationPayload { message, level }
    );
}

// Usage in command
#[command]
pub async fn process_pdf(
    file_id: String,
    window: Window,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<PdfMetadata, String> {
    emit_notification(&window, "Processing started".to_string(), "info".to_string());
    
    match pdf_service.process(&file_id).await {
        Ok(metadata) => {
            emit_notification(&window, "Processing complete".to_string(), "info".to_string());
            Ok(metadata)
        }
        Err(e) => {
            emit_notification(&window, format!("Error: {}", e), "error".to_string());
            Err(e.to_string())
        }
    }
}
```

## Frontend Event Listening

```typescript
// src/hooks/usePdfEvents.ts
import { useEffect } from 'react';
import { listen } from '@tauri-apps/api/event';

export function usePdfEvents() {
    useEffect(() => {
        const unlistenProgress = listen<ProgressPayload>(
            'pdf-processing-progress',
            (event) => {
                console.log(`Progress: ${event.payload.current}/${event.payload.total}`);
            }
        );
        
        const unlistenNotification = listen<NotificationPayload>(
            'notification',
            (event) => {
                const { message, level } = event.payload;
                console.log(`[${level}] ${message}`);
            }
        );
        
        return () => {
            unlistenProgress.then(f => f());
            unlistenNotification.then(f => f());
        };
    }, []);
}
```

## Error Handling across IPC

```rust
// src-tauri/src/error.rs
use serde::Serialize;

#[derive(Serialize)]
pub struct ErrorResponse {
    pub error: String,
    pub code: String,
}

impl From<std::io::Error> for ErrorResponse {
    fn from(err: std::io::Error) -> Self {
        ErrorResponse {
            error: err.to_string(),
            code: "IO_ERROR".to_string(),
        }
    }
}

// Commands should handle errors gracefully
#[command]
pub async fn safe_operation(
    file_id: String,
    service: State<'_, Arc<Service>>,
) -> Result<String, String> {
    service
        .perform_operation(&file_id)
        .await
        .map_err(|e| {
            eprintln!("Operation error: {:?}", e);
            "Operation failed".to_string()
        })
}
```

## Performance Optimization

```rust
// Batch operations to reduce IPC overhead
#[command]
pub async fn batch_render_pages(
    file_id: String,
    pages: Vec<u32>,
    pdf_service: State<'_, Arc<PdfService>>,
) -> Result<Vec<String>, String> {
    let mut results = Vec::new();
    
    for page in pages {
        let data = pdf_service
            .render_page(&file_id, page as usize, 100)
            .await?;
        results.push(data);
    }
    
    Ok(results)
}
```

## Testing IPC

```typescript
// src/__tests__/ipc.test.ts
import { invoke } from '@tauri-apps/api/tauri';

describe('IPC Communication', () => {
    it('should invoke command and receive response', async () => {
        const result = await invoke<PdfMetadata>('get_pdf_info', {
            file_id: 'test-id',
        });
        
        expect(result).toHaveProperty('id');
        expect(result).toHaveProperty('pages');
    });
    
    it('should handle errors from backend', async () => {
        try {
            await invoke('open_pdf', { path: '/nonexistent.pdf' });
            fail('Should have thrown error');
        } catch (e) {
            expect(e).toBeDefined();
        }
    });
});
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/ASYNC_RUNTIME.md - Tokio and async operations
- patterns/RESOURCE_MANAGEMENT.md - Memory management

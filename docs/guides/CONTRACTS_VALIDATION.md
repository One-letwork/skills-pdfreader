# Contratos, Errores y Validación

## Modelos base
- `PdfFile`: `id`, `name`, `path`, `size`, `pageCount`, `lastModified`, `isFavorite`.
- `Annotation`: `id`, `page`, `type`, `bounds`, `content`, `color`, `createdAt`.
- `SearchFilters`: `sort`, `maxSize`, `modifiedAfter`, `folder`.

## Errores estándar
- `UiError(message, code, retryAction?)`
- Códigos: `IO_ERROR`, `PERMISSION_DENIED`, `NOT_FOUND`, `VALIDATION_FAILED`, `NETWORK_ERROR`.

## Validación
- Paths: normalizar, impedir `..`, confirmar existencia antes de operar.
- PDFs: validar extensión y MIME antes de abrir; tamaño < 200MB por defecto.
- Inputs: trim, límites de longitud, listas de allowlist para tipos de anotación.

## Manejo offline
- Reintentos exponenciales para sync.
- Caché local de búsquedas y progreso de lectura.
- Marcar operaciones diferidas (cola) si no hay red (Web/Desktop).

## APIs (Web)
- Endpoints REST: `/api/files`, `/api/search`, `/api/bookmarks`, `/api/annotations`.
- Respuestas: `{ data, error: { code, message } }`.
- Validation layer: Zod schemas por endpoint.

## Persistencia
- Android: Room DAOs con claves únicas en path.
- Web: IndexedDB (Dexie) con índices en `path`, `updatedAt`.
- Desktop: SQLite/SQLx con constraints NOT NULL y UNIQUE(path).

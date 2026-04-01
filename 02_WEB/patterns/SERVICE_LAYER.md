# Web - Service Layer Pattern

## Overview

El patrón Service Layer encapsula la lógica de negocio y acceso a datos, proporcionando una interfaz limpia para los componentes React. Todos los llamados a API y operaciones de datos pasan a través de servicios.

## Architecture

```
React Components
    ↓
Custom Hooks (usePdf, useFiles, etc)
    ↓
Service Layer (pdfService, fileService, etc)
    ↓
API Routes (/api/*)
    ↓
Database
```

## Base Service

```typescript
// lib/api/apiClient.ts
import axios, { AxiosInstance, AxiosError } from 'axios';

export class ApiClient {
  private instance: AxiosInstance;
  
  constructor(baseURL: string = '/api') {
    this.instance = axios.create({
      baseURL,
      headers: {
        'Content-Type': 'application/json',
      },
    });
    
    // Add request interceptor for auth token
    this.instance.interceptors.request.use((config) => {
      const token = localStorage.getItem('authToken');
      if (token) {
        config.headers.Authorization = `Bearer ${token}`;
      }
      return config;
    });
    
    // Add response interceptor for error handling
    this.instance.interceptors.response.use(
      (response) => response,
      (error: AxiosError) => {
        if (error.response?.status === 401) {
          // Handle unauthorized
          window.location.href = '/login';
        }
        return Promise.reject(error);
      }
    );
  }
  
  get<T>(url: string) {
    return this.instance.get<T>(url);
  }
  
  post<T>(url: string, data: any) {
    return this.instance.post<T>(url, data);
  }
  
  put<T>(url: string, data: any) {
    return this.instance.put<T>(url, data);
  }
  
  delete<T>(url: string) {
    return this.instance.delete<T>(url);
  }
}

export const apiClient = new ApiClient();
```

## PDF Service

```typescript
// lib/services/pdfService.ts
import { apiClient } from '@/lib/api/apiClient';

export interface PdfMetadata {
  id: string;
  name: string;
  pages: number;
  size: number;
  createdAt: string;
}

export interface MergePdfsRequest {
  files: File[];
  fileName: string;
}

export interface SearchResult {
  pageNumber: number;
  text: string;
}

class PdfService {
  async getPdfMetadata(fileId: string): Promise<PdfMetadata> {
    const { data } = await apiClient.get<PdfMetadata>(`/pdf/${fileId}`);
    return data;
  }
  
  async mergePdfs(request: MergePdfsRequest): Promise<PdfMetadata> {
    const formData = new FormData();
    
    request.files.forEach((file) => {
      formData.append('files', file);
    });
    formData.append('fileName', request.fileName);
    
    const { data } = await apiClient.post<PdfMetadata>('/pdf/merge', formData, {
      headers: { 'Content-Type': 'multipart/form-data' },
    });
    
    return data;
  }
  
  async splitPdf(
    fileId: string,
    pageRanges: [number, number][]
  ): Promise<PdfMetadata[]> {
    const { data } = await apiClient.post<PdfMetadata[]>(
      `/pdf/${fileId}/split`,
      { pageRanges }
    );
    
    return data;
  }
  
  async compressPdf(fileId: string): Promise<PdfMetadata> {
    const { data } = await apiClient.post<PdfMetadata>(
      `/pdf/${fileId}/compress`,
      {}
    );
    
    return data;
  }
  
  async searchPdf(fileId: string, query: string): Promise<SearchResult[]> {
    const { data } = await apiClient.get<SearchResult[]>(
      `/pdf/${fileId}/search?q=${encodeURIComponent(query)}`
    );
    
    return data;
  }
  
  async updateProgress(
    fileId: string,
    currentPage: number,
    totalPages: number
  ): Promise<void> {
    await apiClient.put(`/pdf/${fileId}/progress`, {
      currentPage,
      totalPages,
    });
  }
}

export const pdfService = new PdfService();
```

## File Service

```typescript
// lib/services/fileService.ts
import { apiClient } from '@/lib/api/apiClient';

export interface FileInfo {
  id: string;
  name: string;
  size: number;
  pages?: number;
  createdAt: string;
  isFavorite: boolean;
}

class FileService {
  async listFiles(query?: string): Promise<FileInfo[]> {
    const params = query ? `?q=${encodeURIComponent(query)}` : '';
    const { data } = await apiClient.get<FileInfo[]>(`/files${params}`);
    return data;
  }
  
  async uploadFile(file: File): Promise<FileInfo> {
    const formData = new FormData();
    formData.append('file', file);
    
    const { data } = await apiClient.post<FileInfo>(
      '/files/upload',
      formData,
      {
        headers: { 'Content-Type': 'multipart/form-data' },
      }
    );
    
    return data;
  }
  
  async deleteFile(fileId: string): Promise<void> {
    await apiClient.delete(`/files/${fileId}`);
  }
  
  async renameFile(fileId: string, newName: string): Promise<FileInfo> {
    const { data } = await apiClient.put<FileInfo>(
      `/files/${fileId}`,
      { name: newName }
    );
    
    return data;
  }
  
  async toggleFavorite(fileId: string): Promise<void> {
    await apiClient.post(`/files/${fileId}/favorite`, {});
  }
  
  async getRecent(): Promise<FileInfo[]> {
    const { data } = await apiClient.get<FileInfo[]>('/files/recent');
    return data;
  }
}

export const fileService = new FileService();
```

## Bookmark Service

```typescript
// lib/services/bookmarkService.ts
import { apiClient } from '@/lib/api/apiClient';

export interface Bookmark {
  id: string;
  fileId: string;
  pageNumber: number;
  title?: string;
  createdAt: string;
}

class BookmarkService {
  async getBookmarks(fileId: string): Promise<Bookmark[]> {
    const { data } = await apiClient.get<Bookmark[]>(
      `/files/${fileId}/bookmarks`
    );
    
    return data;
  }
  
  async addBookmark(
    fileId: string,
    pageNumber: number,
    title?: string
  ): Promise<Bookmark> {
    const { data } = await apiClient.post<Bookmark>(
      `/files/${fileId}/bookmarks`,
      { pageNumber, title }
    );
    
    return data;
  }
  
  async removeBookmark(bookmarkId: string): Promise<void> {
    await apiClient.delete(`/bookmarks/${bookmarkId}`);
  }
  
  async updateBookmark(
    bookmarkId: string,
    title: string
  ): Promise<Bookmark> {
    const { data } = await apiClient.put<Bookmark>(
      `/bookmarks/${bookmarkId}`,
      { title }
    );
    
    return data;
  }
}

export const bookmarkService = new BookmarkService();
```

## Error Handling

```typescript
// lib/services/errorHandler.ts
export class ServiceError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode?: number
  ) {
    super(message);
    this.name = 'ServiceError';
  }
}

export function handleApiError(error: any): ServiceError {
  if (error.response?.data?.error) {
    return new ServiceError(
      error.response.data.error,
      error.response.data.code,
      error.response.status
    );
  }
  
  if (error.message) {
    return new ServiceError(error.message, 'UNKNOWN_ERROR');
  }
  
  return new ServiceError('An unknown error occurred', 'UNKNOWN_ERROR');
}
```

## Testing

```typescript
import { pdfService } from '@/lib/services/pdfService';
import { apiClient } from '@/lib/api/apiClient';

jest.mock('@/lib/api/apiClient');

describe('PdfService', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });
  
  it('should get pdf metadata', async () => {
    const mockData = {
      id: '1',
      name: 'test.pdf',
      pages: 10,
      size: 1024,
      createdAt: new Date().toISOString(),
    };
    
    (apiClient.get as jest.Mock).mockResolvedValue({
      data: mockData,
    });
    
    const result = await pdfService.getPdfMetadata('1');
    
    expect(result).toEqual(mockData);
  });
});
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/HOOKS_PATTERN.md - Custom React hooks
- examples/pdf-service.ts - Service examples

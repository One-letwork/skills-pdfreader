# Web - Hooks Pattern

## Overview

Los Hooks personalizados encapsulan la lógica de estado y efectos, proporcionando interfaces simples y reutilizables para componentes React. Permiten la reutilización de lógica sin componentes de orden superior.

## useAsync Hook

```typescript
// hooks/useAsync.ts
import { useEffect, useState } from 'react';

interface AsyncState<T> {
  status: 'idle' | 'pending' | 'success' | 'error';
  data: T | null;
  error: Error | null;
}

export function useAsync<T>(
  asyncFunction: () => Promise<T>,
  immediate: boolean = true
): AsyncState<T> & { execute: () => Promise<void> } {
  const [state, setState] = useState<AsyncState<T>>({
    status: 'idle',
    data: null,
    error: null,
  });
  
  const execute = async () => {
    setState({ status: 'pending', data: null, error: null });
    try {
      const response = await asyncFunction();
      setState({ status: 'success', data: response, error: null });
    } catch (error) {
      setState({
        status: 'error',
        data: null,
        error: error instanceof Error ? error : new Error('Unknown error'),
      });
    }
  };
  
  useEffect(() => {
    if (immediate) {
      execute();
    }
  }, [immediate]);
  
  return { ...state, execute };
}
```

## usePdfViewer Hook

```typescript
// hooks/usePdfViewer.ts
import { useState, useCallback } from 'react';

interface ViewerState {
  currentPage: number;
  totalPages: number;
  zoomLevel: number;
  rotation: number;
}

export function usePdfViewer(totalPages: number) {
  const [state, setState] = useState<ViewerState>({
    currentPage: 1,
    totalPages,
    zoomLevel: 100,
    rotation: 0,
  });
  
  const goToPage = useCallback((page: number) => {
    setState((prev) => ({
      ...prev,
      currentPage: Math.min(Math.max(1, page), prev.totalPages),
    }));
  }, []);
  
  const nextPage = useCallback(() => {
    setState((prev) => ({
      ...prev,
      currentPage: Math.min(prev.currentPage + 1, prev.totalPages),
    }));
  }, []);
  
  const previousPage = useCallback(() => {
    setState((prev) => ({
      ...prev,
      currentPage: Math.max(prev.currentPage - 1, 1),
    }));
  }, []);
  
  const setZoom = useCallback((zoom: number) => {
    setState((prev) => ({
      ...prev,
      zoomLevel: Math.min(Math.max(50, zoom), 400),
    }));
  }, []);
  
  const zoomIn = useCallback(() => {
    setState((prev) => ({
      ...prev,
      zoomLevel: Math.min(prev.zoomLevel + 10, 400),
    }));
  }, []);
  
  const zoomOut = useCallback(() => {
    setState((prev) => ({
      ...prev,
      zoomLevel: Math.max(prev.zoomLevel - 10, 50),
    }));
  }, []);
  
  const rotate = useCallback(() => {
    setState((prev) => ({
      ...prev,
      rotation: (prev.rotation + 90) % 360,
    }));
  }, []);
  
  return {
    ...state,
    goToPage,
    nextPage,
    previousPage,
    setZoom,
    zoomIn,
    zoomOut,
    rotate,
  };
}
```

## useFileBrowser Hook

```typescript
// hooks/useFileBrowser.ts
import { useState, useCallback, useEffect } from 'react';
import { fileService, type FileInfo } from '@/lib/services/fileService';

interface BrowserState {
  files: FileInfo[];
  loading: boolean;
  error: Error | null;
  selectedFile: FileInfo | null;
  searchQuery: string;
}

export function useFileBrowser() {
  const [state, setState] = useState<BrowserState>({
    files: [],
    loading: false,
    error: null,
    selectedFile: null,
    searchQuery: '',
  });
  
  const loadFiles = useCallback(async () => {
    setState((prev) => ({ ...prev, loading: true, error: null }));
    try {
      const files = await fileService.listFiles(
        state.searchQuery || undefined
      );
      setState((prev) => ({
        ...prev,
        files,
        loading: false,
      }));
    } catch (error) {
      setState((prev) => ({
        ...prev,
        loading: false,
        error: error instanceof Error ? error : new Error('Unknown error'),
      }));
    }
  }, [state.searchQuery]);
  
  const selectFile = useCallback((file: FileInfo) => {
    setState((prev) => ({ ...prev, selectedFile: file }));
  }, []);
  
  const deleteFile = useCallback(async (fileId: string) => {
    try {
      await fileService.deleteFile(fileId);
      await loadFiles();
    } catch (error) {
      setState((prev) => ({
        ...prev,
        error: error instanceof Error ? error : new Error('Delete failed'),
      }));
    }
  }, [loadFiles]);
  
  const uploadFile = useCallback(async (file: File) => {
    try {
      const newFile = await fileService.uploadFile(file);
      setState((prev) => ({
        ...prev,
        files: [newFile, ...prev.files],
      }));
    } catch (error) {
      setState((prev) => ({
        ...prev,
        error: error instanceof Error ? error : new Error('Upload failed'),
      }));
    }
  }, []);
  
  useEffect(() => {
    loadFiles();
  }, [state.searchQuery]);
  
  return {
    ...state,
    loadFiles,
    selectFile,
    deleteFile,
    uploadFile,
    setSearchQuery: (query: string) => {
      setState((prev) => ({ ...prev, searchQuery: query }));
    },
  };
}
```

## useLocalStorage Hook

```typescript
// hooks/useLocalStorage.ts
import { useState, useEffect, useCallback } from 'react';

export function useLocalStorage<T>(
  key: string,
  initialValue: T
): [T, (value: T | ((val: T) => T)) => void] {
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = typeof window !== 'undefined' ? window.localStorage.getItem(key) : null;
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(error);
      return initialValue;
    }
  });
  
  const setValue = useCallback(
    (value: T | ((val: T) => T)) => {
      try {
        const valueToStore =
          value instanceof Function ? value(storedValue) : value;
        
        setStoredValue(valueToStore);
        
        if (typeof window !== 'undefined') {
          window.localStorage.setItem(key, JSON.stringify(valueToStore));
        }
      } catch (error) {
        console.error(error);
      }
    },
    [key, storedValue]
  );
  
  return [storedValue, setValue];
}
```

## useQuery Hook (React Query pattern)

```typescript
// hooks/useQuery.ts
import { useQuery as useReactQuery, UseQueryOptions } from '@tanstack/react-query';

export function useQuery<TData, TError = Error>(
  queryKey: (string | number)[],
  queryFn: () => Promise<TData>,
  options?: Omit<UseQueryOptions<TData, TError>, 'queryKey' | 'queryFn'>
) {
  return useReactQuery({
    queryKey,
    queryFn,
    ...options,
  });
}

// Usage example
export function useFileList() {
  return useQuery(
    ['files'],
    () => fileService.listFiles(),
    {
      staleTime: 5 * 60 * 1000, // 5 minutes
      cacheTime: 10 * 60 * 1000, // 10 minutes
    }
  );
}

export function usePdfMetadata(fileId: string) {
  return useQuery(
    ['pdf', fileId],
    () => pdfService.getPdfMetadata(fileId),
    {
      enabled: !!fileId,
    }
  );
}
```

## useMutation Hook

```typescript
// hooks/useMutation.ts
import { useMutation as useReactMutation, UseMutationOptions } from '@tanstack/react-query';

export function useMutation<TData, TError = Error, TVariables = void>(
  mutationFn: (variables: TVariables) => Promise<TData>,
  options?: Omit<UseMutationOptions<TData, TError, TVariables>, 'mutationFn'>
) {
  return useReactMutation({
    mutationFn,
    ...options,
  });
}

// Usage example
export function useUploadFile() {
  return useMutation(
    (file: File) => fileService.uploadFile(file),
    {
      onSuccess: () => {
        // Invalidate files query to refetch
        queryClient.invalidateQueries({ queryKey: ['files'] });
      },
    }
  );
}
```

## Testing Hooks

```typescript
// __tests__/hooks/usePdfViewer.test.ts
import { renderHook, act } from '@testing-library/react';
import { usePdfViewer } from '@/hooks/usePdfViewer';

describe('usePdfViewer', () => {
  it('should navigate to next page', () => {
    const { result } = renderHook(() => usePdfViewer(10));
    
    expect(result.current.currentPage).toBe(1);
    
    act(() => {
      result.current.nextPage();
    });
    
    expect(result.current.currentPage).toBe(2);
  });
  
  it('should zoom in and out', () => {
    const { result } = renderHook(() => usePdfViewer(10));
    
    expect(result.current.zoomLevel).toBe(100);
    
    act(() => {
      result.current.zoomIn();
    });
    
    expect(result.current.zoomLevel).toBe(110);
    
    act(() => {
      result.current.zoomOut();
    });
    
    expect(result.current.zoomLevel).toBe(100);
  });
});
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/SERVICE_LAYER.md - Service layer for data fetching
- components/PDF_VIEWER_WEB.md - PDF viewer component

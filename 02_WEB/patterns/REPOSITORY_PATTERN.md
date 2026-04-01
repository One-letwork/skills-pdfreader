# Web - Repository Pattern

## Overview

El patrón Repository proporciona una abstracción sobre el acceso a datos, desacoplando la lógica de negocio de los detalles de implementación de la base de datos. Utiliza Prisma ORM para mantener coherencia con otros servicios.

## Architecture

```
Service Layer
    ↓
Repository Interface
    ↓
Prisma Client
    ↓
Database
```

## Base Repository

```typescript
// lib/repository/BaseRepository.ts
import { PrismaClient } from '@prisma/client';

export interface IRepository<T> {
  findAll(): Promise<T[]>;
  findById(id: string): Promise<T | null>;
  create(data: Omit<T, 'id'>): Promise<T>;
  update(id: string, data: Partial<T>): Promise<T>;
  delete(id: string): Promise<void>;
}

export abstract class BaseRepository<T> implements IRepository<T> {
  protected constructor(protected prisma: PrismaClient) {}
  
  abstract findAll(): Promise<T[]>;
  abstract findById(id: string): Promise<T | null>;
  abstract create(data: Omit<T, 'id'>): Promise<T>;
  abstract update(id: string, data: Partial<T>): Promise<T>;
  abstract delete(id: string): Promise<void>;
}
```

## File Repository

```typescript
// lib/repository/FileRepository.ts
import { PrismaClient, File } from '@prisma/client';
import { BaseRepository } from './BaseRepository';

interface FileData {
  id: string;
  name: string;
  size: number;
  path: string;
  pages?: number;
  isFavorite: boolean;
  createdAt: Date;
  updatedAt: Date;
  userId: string;
}

export class FileRepository extends BaseRepository<FileData> {
  constructor(prisma: PrismaClient) {
    super(prisma);
  }
  
  async findAll(): Promise<FileData[]> {
    return await this.prisma.file.findMany({
      orderBy: { createdAt: 'desc' },
    });
  }
  
  async findById(id: string): Promise<FileData | null> {
    return await this.prisma.file.findUnique({
      where: { id },
    });
  }
  
  async findByUserId(userId: string): Promise<FileData[]> {
    return await this.prisma.file.findMany({
      where: { userId },
      orderBy: { createdAt: 'desc' },
    });
  }
  
  async findFavorites(userId: string): Promise<FileData[]> {
    return await this.prisma.file.findMany({
      where: { userId, isFavorite: true },
      orderBy: { createdAt: 'desc' },
    });
  }
  
  async findRecent(userId: string, limit: number = 10): Promise<FileData[]> {
    return await this.prisma.file.findMany({
      where: { userId },
      orderBy: { updatedAt: 'desc' },
      take: limit,
    });
  }
  
  async search(userId: string, query: string): Promise<FileData[]> {
    return await this.prisma.file.findMany({
      where: {
        userId,
        name: {
          contains: query,
          mode: 'insensitive',
        },
      },
    });
  }
  
  async create(data: Omit<FileData, 'id' | 'createdAt' | 'updatedAt'>): Promise<FileData> {
    return await this.prisma.file.create({
      data: {
        name: data.name,
        size: data.size,
        path: data.path,
        pages: data.pages,
        isFavorite: data.isFavorite,
        userId: data.userId,
      },
    });
  }
  
  async update(id: string, data: Partial<FileData>): Promise<FileData> {
    return await this.prisma.file.update({
      where: { id },
      data,
    });
  }
  
  async delete(id: string): Promise<void> {
    await this.prisma.file.delete({
      where: { id },
    });
  }
  
  async toggleFavorite(id: string): Promise<FileData> {
    const file = await this.findById(id);
    if (!file) throw new Error('File not found');
    
    return await this.update(id, {
      isFavorite: !file.isFavorite,
    });
  }
}
```

## PDF Progress Repository

```typescript
// lib/repository/PdfProgressRepository.ts
import { PrismaClient } from '@prisma/client';
import { BaseRepository } from './BaseRepository';

interface PdfProgress {
  id: string;
  fileId: string;
  currentPage: number;
  totalPages: number;
  zoomLevel: number;
  lastViewedAt: Date;
  userId: string;
}

export class PdfProgressRepository extends BaseRepository<PdfProgress> {
  constructor(prisma: PrismaClient) {
    super(prisma);
  }
  
  async findByFileAndUser(fileId: string, userId: string): Promise<PdfProgress | null> {
    return await this.prisma.pdfProgress.findUnique({
      where: {
        fileId_userId: { fileId, userId },
      },
    });
  }
  
  async findAll(): Promise<PdfProgress[]> {
    return await this.prisma.pdfProgress.findMany();
  }
  
  async findById(id: string): Promise<PdfProgress | null> {
    return await this.prisma.pdfProgress.findUnique({
      where: { id },
    });
  }
  
  async create(data: Omit<PdfProgress, 'id'>): Promise<PdfProgress> {
    return await this.prisma.pdfProgress.create({
      data,
    });
  }
  
  async update(id: string, data: Partial<PdfProgress>): Promise<PdfProgress> {
    return await this.prisma.pdfProgress.update({
      where: { id },
      data: {
        ...data,
        lastViewedAt: new Date(),
      },
    });
  }
  
  async delete(id: string): Promise<void> {
    await this.prisma.pdfProgress.delete({
      where: { id },
    });
  }
  
  async upsert(
    fileId: string,
    userId: string,
    data: Partial<PdfProgress>
  ): Promise<PdfProgress> {
    return await this.prisma.pdfProgress.upsert({
      where: {
        fileId_userId: { fileId, userId },
      },
      update: {
        ...data,
        lastViewedAt: new Date(),
      },
      create: {
        fileId,
        userId,
        currentPage: data.currentPage || 1,
        totalPages: data.totalPages || 1,
        zoomLevel: data.zoomLevel || 100,
      },
    });
  }
}
```

## Bookmark Repository

```typescript
// lib/repository/BookmarkRepository.ts
import { PrismaClient } from '@prisma/client';
import { BaseRepository } from './BaseRepository';

interface Bookmark {
  id: string;
  fileId: string;
  pageNumber: number;
  title?: string;
  userId: string;
  createdAt: Date;
}

export class BookmarkRepository extends BaseRepository<Bookmark> {
  constructor(prisma: PrismaClient) {
    super(prisma);
  }
  
  async findByFile(fileId: string): Promise<Bookmark[]> {
    return await this.prisma.bookmark.findMany({
      where: { fileId },
      orderBy: { pageNumber: 'asc' },
    });
  }
  
  async findAll(): Promise<Bookmark[]> {
    return await this.prisma.bookmark.findMany();
  }
  
  async findById(id: string): Promise<Bookmark | null> {
    return await this.prisma.bookmark.findUnique({
      where: { id },
    });
  }
  
  async create(data: Omit<Bookmark, 'id' | 'createdAt'>): Promise<Bookmark> {
    return await this.prisma.bookmark.create({
      data: {
        fileId: data.fileId,
        pageNumber: data.pageNumber,
        title: data.title,
        userId: data.userId,
      },
    });
  }
  
  async update(id: string, data: Partial<Bookmark>): Promise<Bookmark> {
    return await this.prisma.bookmark.update({
      where: { id },
      data,
    });
  }
  
  async delete(id: string): Promise<void> {
    await this.prisma.bookmark.delete({
      where: { id },
    });
  }
}
```

## Factory Pattern

```typescript
// lib/repository/RepositoryFactory.ts
import { PrismaClient } from '@prisma/client';
import { FileRepository } from './FileRepository';
import { BookmarkRepository } from './BookmarkRepository';
import { PdfProgressRepository } from './PdfProgressRepository';

export class RepositoryFactory {
  private static instances: Map<string, any> = new Map();
  
  static initialize(prisma: PrismaClient) {
    this.instances.set('file', new FileRepository(prisma));
    this.instances.set('bookmark', new BookmarkRepository(prisma));
    this.instances.set('pdfProgress', new PdfProgressRepository(prisma));
  }
  
  static getFileRepository(): FileRepository {
    return this.instances.get('file');
  }
  
  static getBookmarkRepository(): BookmarkRepository {
    return this.instances.get('bookmark');
  }
  
  static getPdfProgressRepository(): PdfProgressRepository {
    return this.instances.get('pdfProgress');
  }
}

// Usage in API routes
import { RepositoryFactory } from '@/lib/repository/RepositoryFactory';
import { prisma } from '@/lib/prisma';

RepositoryFactory.initialize(prisma);
const fileRepository = RepositoryFactory.getFileRepository();
```

## Testing

```typescript
// __tests__/repository/FileRepository.test.ts
import { FileRepository } from '@/lib/repository/FileRepository';
import { PrismaClient } from '@prisma/client';

const mockPrisma = {
  file: {
    findMany: jest.fn(),
    findUnique: jest.fn(),
    create: jest.fn(),
    update: jest.fn(),
    delete: jest.fn(),
  },
} as unknown as PrismaClient;

describe('FileRepository', () => {
  let repository: FileRepository;
  
  beforeEach(() => {
    repository = new FileRepository(mockPrisma);
    jest.clearAllMocks();
  });
  
  it('should find all files', async () => {
    const mockFiles = [
      { id: '1', name: 'test.pdf', size: 1024 },
    ];
    
    (mockPrisma.file.findMany as jest.Mock).mockResolvedValue(mockFiles);
    
    const result = await repository.findAll();
    
    expect(result).toEqual(mockFiles);
  });
});
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/SERVICE_LAYER.md - Service layer pattern
- examples/file-repository.ts - Repository examples

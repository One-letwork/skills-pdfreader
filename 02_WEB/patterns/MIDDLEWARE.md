# Web - Middleware Pattern

## Overview

Middleware en Next.js intercepta requests/responses, permitiendo autenticación, autorización, logging, y modificación de headers. Se ejecuta antes de API routes y page rendering.

## Basic Middleware Setup

```typescript
// middleware.ts (en raíz de proyecto)
import { NextRequest, NextResponse } from 'next/server';

export function middleware(request: NextRequest) {
  const response = NextResponse.next();
  
  // Add custom headers
  response.headers.set('x-request-id', crypto.randomUUID());
  
  return response;
}

// Aplicar middleware solo a rutas específicas
export const config = {
  matcher: [
    /*
     * Match all request paths except for the ones starting with:
     * - api (API routes)
     * - _next/static (static files)
     * - _next/image (image optimization files)
     * - favicon.ico (favicon file)
     */
    '/((?!api|_next/static|_next/image|favicon.ico).*)',
  ],
};
```

## Authentication Middleware

```typescript
// middleware.ts
import { NextRequest, NextResponse } from 'next/server';
import { jwtVerify } from 'jose';

const secret = new TextEncoder().encode(process.env.JWT_SECRET!);

async function verifyAuth(request: NextRequest) {
  const token = request.cookies.get('authToken')?.value;
  
  if (!token) {
    return null;
  }
  
  try {
    const verified = await jwtVerify(token, secret);
    return verified.payload;
  } catch (error) {
    return null;
  }
}

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  
  // Rutas públicas
  if (pathname.startsWith('/login') || pathname.startsWith('/register')) {
    return NextResponse.next();
  }
  
  // Rutas protegidas
  if (pathname.startsWith('/dashboard') || pathname.startsWith('/api/protected')) {
    const auth = await verifyAuth(request);
    
    if (!auth) {
      if (pathname.startsWith('/api/')) {
        return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
      }
      
      return NextResponse.redirect(new URL('/login', request.url));
    }
    
    // Pasar el usuario al request
    const response = NextResponse.next();
    response.headers.set('x-user-id', String(auth.sub));
    return response;
  }
  
  return NextResponse.next();
}

export const config = {
  matcher: ['/((?!public|_next/static|_next/image|favicon.ico).*)'],
};
```

## API Rate Limiting Middleware

```typescript
// middleware/rateLimit.ts
import { NextRequest, NextResponse } from 'next/server';

const rateLimit = new Map<string, { count: number; resetTime: number }>();

export function createRateLimitMiddleware(
  maxRequests: number = 100,
  windowMs: number = 60 * 1000 // 1 minute
) {
  return (request: NextRequest) => {
    const identifier = request.headers.get('x-forwarded-for') || 'unknown';
    const now = Date.now();
    
    const record = rateLimit.get(identifier);
    
    if (!record || now > record.resetTime) {
      rateLimit.set(identifier, { count: 1, resetTime: now + windowMs });
      return null; // Allow request
    }
    
    if (record.count >= maxRequests) {
      return NextResponse.json(
        { error: 'Too many requests' },
        { status: 429 }
      );
    }
    
    record.count++;
    return null; // Allow request
  };
}
```

## Logging Middleware

```typescript
// middleware/logger.ts
import { NextRequest, NextResponse } from 'next/server';

export function loggerMiddleware(request: NextRequest) {
  const { method, pathname, headers } = request;
  
  const start = Date.now();
  
  const response = NextResponse.next();
  
  const duration = Date.now() - start;
  const ip = headers.get('x-forwarded-for') || headers.get('x-real-ip');
  
  console.log({
    timestamp: new Date().toISOString(),
    method,
    pathname,
    ip,
    duration: `${duration}ms`,
    userAgent: headers.get('user-agent'),
  });
  
  response.headers.set('x-response-time', `${duration}ms`);
  
  return response;
}
```

## CORS Middleware

```typescript
// middleware/cors.ts
import { NextRequest, NextResponse } from 'next/server';

const allowedOrigins = (process.env.ALLOWED_ORIGINS || 'http://localhost:3000').split(',');

export function corsMiddleware(request: NextRequest) {
  const origin = request.headers.get('origin');
  
  if (!origin || !allowedOrigins.includes(origin)) {
    return NextResponse.json(
      { error: 'CORS not allowed' },
      { status: 403 }
    );
  }
  
  const response = NextResponse.next();
  
  response.headers.set('Access-Control-Allow-Origin', origin);
  response.headers.set('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
  response.headers.set('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  response.headers.set('Access-Control-Allow-Credentials', 'true');
  
  return response;
}
```

## API Route Protection

```typescript
// lib/middleware/apiAuth.ts
import { NextRequest, NextResponse } from 'next/server';

export async function withAuth(
  handler: (req: NextRequest) => Promise<NextResponse>,
  options: { requireAdmin?: boolean } = {}
) {
  return async (req: NextRequest) => {
    const token = req.headers.get('authorization')?.replace('Bearer ', '');
    
    if (!token) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }
    
    try {
      const verified = await verifyToken(token);
      
      if (options.requireAdmin && verified.role !== 'admin') {
        return NextResponse.json({ error: 'Forbidden' }, { status: 403 });
      }
      
      // Attach user to request
      (req as any).user = verified;
      
      return await handler(req);
    } catch (error) {
      return NextResponse.json({ error: 'Invalid token' }, { status: 401 });
    }
  };
}

// Usage in API route
import { withAuth } from '@/lib/middleware/apiAuth';

export const POST = withAuth(async (req) => {
  const user = (req as any).user;
  // Handle request with user context
  return NextResponse.json({ success: true, userId: user.id });
});
```

## Middleware Composition

```typescript
// middleware.ts (composición de múltiples middlewares)
import { NextRequest, NextResponse } from 'next/server';

export async function middleware(request: NextRequest) {
  // Ejecutar middlewares en serie
  const middlewares = [
    loggerMiddleware,
    corsMiddleware,
    (req: NextRequest) => rateLimit(req, 100, 60000),
    authMiddleware,
  ];
  
  let response: NextResponse | null = null;
  
  for (const middleware of middlewares) {
    response = await middleware(request);
    if (response) return response; // Stop if any middleware rejects
  }
  
  return NextResponse.next();
}

// Middlewares simples que retornan null si permiten pasar
function loggerMiddleware(req: NextRequest): NextResponse | null {
  console.log(`${req.method} ${req.nextUrl.pathname}`);
  return null; // Allow pass-through
}

function corsMiddleware(req: NextRequest): NextResponse | null {
  if (req.method === 'OPTIONS') {
    return new NextResponse(null, {
      headers: {
        'Access-Control-Allow-Origin': '*',
        'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
        'Access-Control-Allow-Headers': 'Content-Type, Authorization',
      },
    });
  }
  return null;
}

function rateLimit(
  req: NextRequest,
  maxRequests: number,
  windowMs: number
): NextResponse | null {
  const key = req.headers.get('x-forwarded-for') || 'unknown';
  // Rate limit logic here
  return null;
}

async function authMiddleware(req: NextRequest): Promise<NextResponse | null> {
  if (req.nextUrl.pathname.startsWith('/api/protected')) {
    const token = req.headers.get('authorization');
    if (!token) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }
  }
  return null;
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
};
```

## Testing Middleware

```typescript
// __tests__/middleware/auth.test.ts
import { middleware } from '@/middleware';
import { NextRequest } from 'next/server';

describe('Auth Middleware', () => {
  it('should redirect unauthenticated users', () => {
    const request = new NextRequest(new URL('http://localhost:3000/dashboard'));
    
    const response = middleware(request);
    
    expect(response?.status).toBe(307); // Redirect
    expect(response?.headers.get('location')).toContain('/login');
  });
  
  it('should allow authenticated users', async () => {
    const request = new NextRequest(new URL('http://localhost:3000/dashboard'), {
      headers: {
        'cookie': 'authToken=valid-token',
      },
    });
    
    const response = middleware(request);
    
    expect(response?.status).not.toBe(307);
  });
});
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/SERVICE_LAYER.md - API services
- examples/middleware.ts - Implementation examples

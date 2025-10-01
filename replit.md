# WebForAll - Accessibility Checker

## Overview

WebForAll is a free web accessibility checker that helps website owners identify and fix accessibility issues. The application scans websites for WCAG compliance issues and provides clear, actionable guidance on how to improve accessibility. It features a modern React frontend built with shadcn/ui components and an Express backend that performs accessibility analysis using Cheerio for HTML parsing.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server
- Wouter for lightweight client-side routing
- TanStack Query (React Query) for server state management
- shadcn/ui component library built on Radix UI primitives
- Tailwind CSS for styling with a custom design system

**Design Decisions:**
- **Component Library Choice**: Uses shadcn/ui (Radix UI + Tailwind) to provide accessible, customizable UI components out of the box. This aligns with the accessibility-focused nature of the application.
- **State Management**: TanStack Query handles server state with configured options for no auto-refetching (staleTime: Infinity) to reduce unnecessary API calls.
- **Routing**: Wouter provides lightweight routing without the overhead of React Router, suitable for a simple single-page application.
- **Styling Approach**: CSS variables with Tailwind enables theme customization and maintains consistency across components.

**Key Features:**
- URL scanning form for public websites
- Bookmarklet functionality for scanning private/localhost sites
- Results display with categorized issues (critical, moderate, minor)
- Responsive design with mobile-first approach

### Backend Architecture

**Technology Stack:**
- Express.js server with TypeScript
- Cheerio for HTML parsing and DOM manipulation
- Drizzle ORM for database operations (PostgreSQL dialect)
- In-memory storage fallback (MemStorage class)

**Design Decisions:**
- **Dual Storage Strategy**: Implements both database-backed storage and in-memory storage through the IStorage interface. This provides flexibility for development/testing and production deployments.
- **HTML Parsing**: Uses Cheerio instead of headless browsers for performance and simplicity. This limits scanning to static HTML but avoids the complexity and resource overhead of browser automation.
- **Accessibility Scanning**: Server-side scanning logic analyzes HTML structure for common WCAG violations including missing alt text, form labels, heading hierarchy, and color contrast.
- **Request Validation**: Uses Zod schemas for runtime type validation with user-friendly error messages via zod-validation-error.

**API Endpoints:**
- `POST /api/scan` - Scans a URL and returns accessibility issues
- `GET /api/bookmarklet` - Returns bookmarklet code for client-side scanning

**Middleware:**
- Request logging with timing and response capture
- JSON body parsing with raw body preservation
- CORS and security headers (implicit via Vite proxy in development)

### Data Storage

**Database Schema (Drizzle ORM):**
- **scan_results table**:
  - `id`: UUID primary key (auto-generated)
  - `url`: Text field for scanned URL
  - `score`: Integer accessibility score
  - `issues`: JSONB array of AccessibilityIssue objects
  - `scanned_at`: Timestamp with default to current time

**Storage Abstraction:**
- IStorage interface defines contract for data operations
- MemStorage provides in-memory implementation for development
- Database storage implementation uses Neon serverless PostgreSQL

**Data Models:**
- AccessibilityIssue: Contains id, title, description, severity, WCAG level, fix instructions, locations, impact, and tags
- ScanResponse: Aggregates issues by severity with score and test statistics
- Zod schemas ensure type safety between client and server

### Development Setup

**Vite Integration:**
- Custom Vite setup with middleware mode for HMR in development
- Separate build processes for client (Vite) and server (esbuild)
- Path aliases configured for clean imports (@/, @shared/, @assets/)
- Replit-specific plugins for error overlay and development tooling

**Build Process:**
- Client: Vite bundles React app to dist/public
- Server: esbuild bundles Express server to dist/index.js with external packages
- TypeScript compilation check via tsc --noEmit

## External Dependencies

### Third-Party Services

**Neon Database:**
- Serverless PostgreSQL database via @neondatabase/serverless
- Connection configured through DATABASE_URL environment variable
- Used for persistent storage of scan results

### Key Libraries

**UI Components:**
- Radix UI primitives (@radix-ui/*) - Accessible component primitives
- shadcn/ui - Pre-built accessible components
- Tailwind CSS - Utility-first styling
- lucide-react - Icon library

**Data & Forms:**
- React Hook Form with Zod resolvers for form validation
- Drizzle ORM with drizzle-zod for schema validation
- TanStack Query for data fetching and caching

**Utilities:**
- Cheerio - Server-side HTML parsing
- date-fns - Date manipulation
- clsx + tailwind-merge - Conditional className handling
- nanoid - Unique ID generation

**Development Tools:**
- tsx - TypeScript execution for development
- esbuild - Fast server bundling
- Replit plugins - Development tooling for Replit environment

### Accessibility Scanning Logic

The application implements client-side and server-side scanning:
- Server scans fetch HTML and parse with Cheerio
- Client bookmarklet scans the current page's DOM directly
- Checks include: alt text, form labels, heading hierarchy, ARIA attributes, semantic HTML usage
- Results categorized by WCAG severity levels (A, AA, AAA)
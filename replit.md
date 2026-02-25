# Replit.md - Dome Breaker Game

## Overview

This is a retro arcade-style browser game called "Dome Breaker" where players launch rockets to destroy a protective dome. The application features a React frontend with canvas-based game rendering, an Express backend API, and PostgreSQL database for persisting high scores on a leaderboard.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript, using Vite as the build tool
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state and data fetching
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom retro arcade theme (cyan neon, dark space background)
- **Fonts**: Press Start 2P (display), Rajdhani (body), Share Tech Mono (monospace)
- **Game Rendering**: HTML5 Canvas with requestAnimationFrame for game loop
- **Animations**: Framer Motion for UI transitions, canvas-confetti for win celebrations

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **API Pattern**: RESTful endpoints defined in `shared/routes.ts` with Zod validation
- **Database ORM**: Drizzle ORM with PostgreSQL dialect
- **Database Connection**: Neon serverless PostgreSQL driver with WebSocket support
- **Build System**: Custom esbuild script bundles server for production, Vite bundles client

### Data Layer
- **Schema Location**: `shared/schema.ts` - shared between frontend and backend
- **Current Tables**: `scores` table with id, username, score, and createdAt fields
- **Validation**: Zod schemas generated from Drizzle schema using drizzle-zod
- **Migrations**: Drizzle Kit with `db:push` command for schema synchronization

### Project Structure
```
├── client/           # React frontend
│   └── src/
│       ├── components/   # UI and game components
│       ├── hooks/        # Custom React hooks
│       ├── lib/          # Utilities and query client
│       └── pages/        # Route page components
├── server/           # Express backend
│   ├── index.ts      # Server entry point
│   ├── routes.ts     # API route handlers
│   ├── storage.ts    # Database operations
│   └── db.ts         # Database connection
├── shared/           # Shared code between client/server
│   ├── schema.ts     # Drizzle database schema
│   └── routes.ts     # API route definitions with Zod
└── script/           # Build scripts
```

### Path Aliases
- `@/*` → `client/src/*`
- `@shared/*` → `shared/*`
- `@assets` → `attached_assets/`

## External Dependencies

### Database
- **PostgreSQL**: Via Neon serverless (`@neondatabase/serverless`)
- **Connection**: Requires `DATABASE_URL` environment variable
- **ORM**: Drizzle ORM for type-safe queries

### UI Framework
- **shadcn/ui**: Pre-configured with New York style variant
- **Radix UI**: Full suite of accessible primitives (dialogs, dropdowns, tooltips, etc.)
- **Tailwind CSS**: With custom color scheme using CSS variables

### Key NPM Packages
- `@tanstack/react-query`: Data fetching and caching
- `framer-motion`: Animation library
- `canvas-confetti`: Celebration effects
- `lucide-react`: Icon library
- `wouter`: Client-side routing
- `zod`: Runtime type validation
- `drizzle-orm` + `drizzle-kit`: Database toolkit
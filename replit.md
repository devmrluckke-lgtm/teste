# Nexus Beaming Protocol

## Overview

Nexus is a Discord automation platform that allows users to create and manage automated messaging tasks. The application provides a dashboard for monitoring task statistics, creating automation protocols for channel messages and DMs, and viewing real-time execution logs. Users authenticate via Discord OAuth and can configure tasks with custom intervals, AI-powered responses using Groq API, and multiple Discord bot tokens.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript, built using Vite
- **Routing**: Wouter for client-side routing
- **State Management**: TanStack React Query for server state and caching
- **Styling**: Tailwind CSS with shadcn/ui component library (New York style)
- **Animations**: Framer Motion for smooth UI transitions
- **Design Theme**: Dark cyberpunk/gaming aesthetic with custom CSS variables

### Backend Architecture
- **Framework**: Express.js running on Node.js
- **Language**: TypeScript with ES modules
- **Session Management**: express-session with PostgreSQL session store (connect-pg-simple)
- **Authentication**: Passport.js with Discord OAuth2 strategy
- **Background Processing**: In-process interval-based worker for task execution with token synchronization

### Data Layer
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM with drizzle-zod for schema validation
- **Schema Location**: `shared/schema.ts` contains all table definitions
- **Migrations**: Managed via drizzle-kit with `db:push` command

### API Design
- **Pattern**: REST API with typed route definitions in `shared/routes.ts`
- **Validation**: Zod schemas for request/response validation
- **Error Handling**: Structured error responses with typed schemas

### Build System
- **Development**: Vite dev server with HMR for frontend, tsx for backend
- **Production**: Custom build script using esbuild for server bundling, Vite for client
- **Output**: Combined bundle in `dist/` directory

## External Dependencies

### Authentication
- **Discord OAuth2**: User authentication and identity via passport-discord

### AI Services
- **Groq API**: LLM integration for AI-powered responses in DM automation tasks (llama-3.3-70b-versatile model)

### Database
- **PostgreSQL**: Primary data store for users, tasks, logs, and sessions
- **Connection**: Via `DATABASE_URL` environment variable

### Required Environment Variables
- `DATABASE_URL`: PostgreSQL connection string
- Discord OAuth credentials (for passport-discord)
- Groq API keys (stored per-task for AI features)

### Replit-Specific Plugins
- `@replit/vite-plugin-runtime-error-modal`: Runtime error display
- `@replit/vite-plugin-cartographer`: Development tooling
- `@replit/vite-plugin-dev-banner`: Development banner
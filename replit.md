# ExecutiveAI Pro - Replit Configuration

## Project Overview
ExecutiveAI Pro is a comprehensive Business Management SaaS platform built with React, TypeScript, and Express. It features an executive dashboard, WhatsApp Business integration, Notion-style workspace, and extensive business management tools.

## Tech Stack
- **Frontend**: React 18 + TypeScript + Vite
- **Backend**: Express.js + TypeScript
- **Database**: PostgreSQL (Replit managed) + Drizzle ORM
- **Styling**: Tailwind CSS + Radix UI + Shadcn/ui
- **External Services**: Supabase for extended features

## Environment Setup

### Required Secrets (Configured)
- `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)
- `SESSION_SECRET` - Session encryption key (auto-configured by Replit)
- `JWT_SECRET` - JWT token signing key
- `REACT_APP_SUPABASE_URL` - Supabase project URL
- `REACT_APP_SUPABASE_ANON_KEY` - Supabase anonymous key

### Optional Secrets
Configure these through the UI at `/configuracoes`:
- Google Calendar API credentials
- WhatsApp Evolution API credentials
- Pluggy Banking API credentials
- Sentry monitoring credentials
- Resend email API credentials
- Redis connection credentials

## Project Structure
```
├── src/                    # Frontend React application
│   ├── platforms/          # Desktop/Mobile specific code
│   ├── components/         # Reusable UI components
│   └── hooks/              # React Query hooks
├── server/                 # Backend Express API
│   ├── routes/             # API endpoint handlers
│   ├── lib/                # Server utilities
│   ├── middleware/         # Auth and rate limiting
│   └── index.ts            # Server entry point
├── shared/                 # Shared TypeScript types
│   └── db-schema.ts        # Drizzle database schema
└── public/                 # Static assets
```

## Development Workflow

### Running Locally
The `dev` workflow is configured to run on port 5000 with Vite HMR enabled.

```bash
npm run dev              # Start development server
```

### Database Management
```bash
npm run db:push          # Sync schema to database
npm run db:push --force  # Force reset (use with caution)
```

### Building for Production
```bash
npm run build            # Build frontend
npm start                # Start production server
```

## Port Configuration
- **Frontend/Backend**: Port 5000 (unified server with Vite middleware)
- The Express server serves both the API and the Vite dev server in development
- In production, Express serves the built static files

## Key Features
1. **Multi-tenant Authentication** - Biometric login support
2. **Executive Dashboard** - Real-time metrics and analytics
3. **Workspace Platform** - Notion-style pages, databases, and kanban boards
4. **WhatsApp Business** - Integration with Evolution API
5. **Banking Integration** - Pluggy.ai support for 200+ Brazilian banks
6. **File Management** - Upload with OCR automation via N8N
7. **Google Calendar** - Automatic synchronization
8. **PWA Support** - Installable with push notifications

## Deployment Configuration
- **Type**: VM (persistent server)
- **Build**: `npm run build`
- **Run**: `npm start`
- **Port**: 5000

## Default Login Credentials
- **Email**: admin@example.com
- **Password**: Check server logs on first startup (auto-generated)

⚠️ **Important**: Change these credentials in production!

## Recent Changes
- **2025-11-07**: Workspace Theme System Implemented
  - ✅ Created workspace_themes table with icon, color, and name fields
  - ✅ Added themeId fields to workspace_pages, workspace_databases, workspace_boards
  - ✅ Implemented ThemeSelector component with theme creation and selection
  - ✅ Integrated ThemeSelector in CreatePageDialog, CreateDatabaseDialog, CreateBoardDialog
  - ✅ Added theme filtering in NotionSidebar with visual filter UI
  - ✅ Implemented theme badges (colored dots) on all workspace items
  - ✅ Created API routes for theme management (GET, POST, DELETE /api/workspace/themes)
  - ✅ All theme features reviewed and approved by architect
  - Users can now organize pages, databases, and boards by custom themes/categories
  
- **2025-11-07**: GitHub Import Setup Completed
  - Successfully imported project from GitHub
  - Ran restoration script (restaurar-apos-importar.sh) to restore dependencies
  - Configured required secrets: JWT_SECRET, REACT_APP_SUPABASE_URL, REACT_APP_SUPABASE_ANON_KEY
  - Verified DATABASE_URL and SESSION_SECRET (auto-configured by Replit)
  - Created .gitignore for Node.js project
  - Set up development workflow on port 5000 with webview output
  - Configured VM deployment (build: npm run build, run: npm start)
  - Database schema synchronized successfully (Drizzle ORM)
  - All 12 Supabase tables connected and verified
  - Server started successfully with Express + Vite integration
  - Frontend loading correctly with NEXUS Intelligence branding
  - PWA features working (Service Worker registered, biometric support)
  - Background job queues initialized (emails, analytics, notifications, data-processing)
  - Limit monitoring active for Redis and Supabase bandwidth

- **2025-11-06**: Initial Replit setup
  - Fixed SimplifiedFormWizard.tsx JSX structure
  - Workspace UX Improvements (Word-like behavior)
  - Block type persistence on Enter key
  - Automatic focus on newly created blocks

## Notes
- The application uses Vite's HMR configured for Replit's proxy environment
- All 12 Supabase tables are auto-connected on startup
- Background job queues are initialized automatically
- Rate limiting is enabled (5 requests per 15 minutes for auth endpoints)
- Free tier monitoring is active for Redis and Supabase bandwidth usage

## Troubleshooting
- If the app doesn't load, check workflow logs for errors
- Database connection issues: Ensure DATABASE_URL is set
- Supabase errors: Verify REACT_APP_SUPABASE_URL and REACT_APP_SUPABASE_ANON_KEY
- Port conflicts: The app must run on port 5000 for Replit's webview

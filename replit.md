# ExecutiveAI Pro - Replit Configuration

## Project Overview
**ExecutiveAI Pro** is a full-stack Business Management SaaS Platform featuring:
- Executive Dashboard with real-time metrics
- WhatsApp Business integration via Evolution API
- Workspace (Notion-style) with rich editor, databases, and kanban
- Biometric authentication (fingerprint/face login)
- Google Calendar synchronization
- Pluggy Banking integration (200+ Brazilian banks)
- Multi-tenant architecture
- PWA support with push notifications

## Tech Stack
**Frontend:**
- React 18 + TypeScript + Vite
- Tailwind CSS + Radix UI + Shadcn/ui
- React Query (TanStack)
- Wouter (routing)

**Backend:**
- Express.js + TypeScript
- PostgreSQL + Drizzle ORM
- JWT + Session authentication
- Multi-tenant support

## Environment Setup (Completed)

### Replit Configuration
- **Environment**: Node.js 20
- **Database**: PostgreSQL (Replit built-in)
- **Port**: 5000 (frontend and backend integrated)
- **Host**: 0.0.0.0 (frontend), localhost (backend APIs)

### Required Secrets
✅ **JWT_SECRET** - Configured (required for authentication)
✅ **SESSION_SECRET** - Auto-configured by Replit
✅ **DATABASE_URL** - Auto-configured by Replit

### Optional Secrets (Configure via UI at `/configuracoes`)
- **REACT_APP_SUPABASE_URL** - Supabase project URL (for forms sync)
- **REACT_APP_SUPABASE_ANON_KEY** - Supabase public key
- **REDIS_URL** - Redis cache URL (Upstash recommended)
- **REDIS_TOKEN** - Redis authentication token
- Evolution API credentials (for WhatsApp)
- Google Calendar credentials
- Pluggy credentials
- Sentry DSN (monitoring)
- Resend API key (emails)

## Workflow Configuration
**dev-server** (RUNNING)
- Command: `npm run dev`
- Port: 5000
- Output: webview
- Status: ✅ Running successfully

## Deployment Configuration
**Type**: VM (always running, stateful server)
- **Build**: `npm run build`
- **Run**: `npm start`
- **Port**: 5000

## Default Login Credentials
- **Email**: daviemericko@gmail.com
- **Password**: 123456

⚠️ **Important**: Change these credentials before deploying to production!

## Database Setup
- ✅ Schema synchronized via Drizzle ORM
- ✅ Database seeded with default labels
- ✅ Multi-tenant tables created

## Project Structure
```
├── src/                    # Frontend React application
│   ├── platforms/          # Desktop/Mobile specific code
│   ├── components/         # UI components
│   └── hooks/              # React Query hooks
├── server/                 # Backend Express API
│   ├── routes/             # API endpoints
│   ├── lib/                # Server utilities
│   ├── formularios/        # Forms platform
│   └── index.ts            # Server entry point
├── shared/                 # Shared types and schemas
│   └── db-schema.ts        # Drizzle ORM schema
└── public/                 # Static assets
```

## Current Status
✅ Dependencies installed
✅ Database schema synchronized
✅ Development server running on port 5000
✅ Frontend displaying correctly (login page)
✅ Backend API responding
✅ Deployment configuration set
✅ .gitignore created

## System Features Working
- ✅ Authentication system (JWT + Sessions)
- ✅ Database connection (PostgreSQL)
- ✅ Background job queues
- ✅ Multi-tenant architecture
- ✅ Rate limiting
- ✅ File uploads support
- ✅ Biometric authentication ready
- ✅ PWA installation ready

## Optional Integrations (Configure Later)
The following integrations are optional and can be configured via the UI at `/configuracoes`:
- Supabase (for external forms synchronization)
- WhatsApp Business (Evolution API)
- Google Calendar
- Pluggy Banking
- Redis (caching)
- Sentry (error monitoring)
- Resend (email delivery)

## Development Commands
```bash
npm run dev              # Start development server
npm run build            # Build for production
npm start                # Start production server
npm run db:push          # Sync database schema
npm run db:push --force  # Force reset database
```

## Notes
- The application runs in "local mode" when optional integrations are not configured
- All core features work without external integrations
- Supabase is only needed for external form submission synchronization
- Redis improves performance but falls back to in-memory cache
- Multi-tenant authentication is disabled by default (can be enabled via Supabase Owner config)

## Recent Changes

### Form Selection System for N8N Integration (2025-11-15)
- ✅ Implemented complete form selection system for N8N WhatsApp integration
- ✅ Database table created: `formularios` (PostgreSQL)
  - Fields: id, nome, url, ativo, criado_em, atualizado_em
  - Unique constraint ensuring only one form is active at a time
- ✅ Backend API created (`/api/formularios`)
  - GET /api/formularios - List all forms
  - POST /api/formularios - Create new form
  - PUT /api/formularios/:id/ativar - Activate form (deactivates others)
  - DELETE /api/formularios/:id - Delete form
  - GET /api/formularios/ativo - Get active form
- ✅ Supabase sync service (`supabaseFormularioSync.ts`)
  - Automatically syncs active form URL to Supabase
  - Graceful degradation when Supabase is not configured
  - N8N can read the active form URL from Supabase
- ✅ Frontend page created (`/formularios-selecao`)
  - Card-based UI with visual indicators for active form
  - Create/activate/delete operations
  - Modal for creating new forms
  - React Query hooks for API integration
- ✅ Schema synchronized with `npm run db:push`

### CPF Field Implementation (2025-11-15)
- ✅ Added mandatory CPF field to form submissions
- ✅ Database schema updated (PostgreSQL + Supabase SQL)
  - Added `contact_cpf` varchar(14) field with index
- ✅ Frontend form updated with CPF input
  - Brazilian formatting (000.000.000-00)
  - Required field validation
- ✅ Backend routes updated to process and store CPF
- ✅ Dashboard updated to display CPF
  - Shows CPF with blue card icon
  - Search filter includes CPF
- ✅ Schema synchronized with `npm run db:push`

### Import Setup (2025-11-15)
- ✅ JWT_SECRET configured via Replit Secrets
- ✅ Installed npm dependencies  
- ✅ Fixed date-fns@3.6.0 ESM compatibility issue with tsx
  - Added postinstall script to patch date-fns package.json
  - Changed moduleResolution to "bundler" in tsconfig.server.json
- ✅ Synchronized database schema with Drizzle (7 default labels created)
- ✅ Configured development workflow (npm run dev on port 5000)
- ✅ Configured deployment for VM (build + npm start)
- ✅ Verified frontend and backend are working

## 📋 Preservação Completa para Exportação

**⚠️ IMPORTANTE:** Antes de exportar para GitHub, consulte o guia completo:

👉 **[PRESERVACAO_COMPLETA_ESTADO.md](PRESERVACAO_COMPLETA_ESTADO.md)** - Guia definitivo (800+ linhas)

**O que está documentado:**
- Todos os secrets necessários e como obtê-los
- Estado completo do banco (45 tabelas)
- Checklist passo-a-passo de exportação/importação
- Como economizar 95% dos créditos (~475 créditos/ciclo)
- Troubleshooting completo
- **GARANTIA: Zero perda de informações!**

## Next Steps for User
1. Test the login with default credentials (daviemericko@gmail.com / 123456)
2. Configure optional integrations via `/configuracoes` if needed
3. **ANTES DE EXPORTAR:** Ler [PRESERVACAO_COMPLETA_ESTADO.md](PRESERVACAO_COMPLETA_ESTADO.md)
4. Change default login credentials before production use
5. Deploy when ready using the "Deploy" button

---
**Last Updated**: 2025-11-15
**Status**: ✅ Ready for development
**Platform**: Replit (Optimized)

# AI Influencer Platform - Project Structure

## Recommended Directory Structure

```
ai-influencer-platform/
│
├── README.md                           # Project overview and quick start
├── package.json                        # Root package.json (workspace config)
├── pnpm-workspace.yaml                 # pnpm workspace configuration
├── turbo.json                          # Turborepo configuration
├── tsconfig.base.json                  # Base TypeScript config
├── .env.example                        # Environment variables template
├── .gitignore                          # Git ignore rules
├── .eslintrc.js                        # ESLint configuration
├── .prettierrc                         # Prettier configuration
│
├── apps/                               # Application packages
│   │
│   ├── web/                            # Next.js Frontend Application
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── next.config.js
│   │   ├── tailwind.config.ts
│   │   ├── postcss.config.js
│   │   │
│   │   ├── app/                        # Next.js App Router
│   │   │   ├── layout.tsx              # Root layout
│   │   │   ├── page.tsx                # Landing page
│   │   │   ├── globals.css             # Global styles
│   │   │   │
│   │   │   ├── (auth)/                 # Auth route group
│   │   │   │   ├── login/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── register/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── forgot-password/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── layout.tsx
│   │   │   │
│   │   │   ├── (dashboard)/            # Dashboard route group (authenticated)
│   │   │   │   ├── layout.tsx          # Dashboard layout with sidebar
│   │   │   │   ├── page.tsx            # Dashboard home
│   │   │   │   │
│   │   │   │   ├── workflows/          # Workflow management
│   │   │   │   │   ├── page.tsx        # Workflow list
│   │   │   │   │   ├── new/
│   │   │   │   │   │   └── page.tsx    # Create new workflow
│   │   │   │   │   └── [id]/
│   │   │   │   │       ├── page.tsx    # Workflow editor
│   │   │   │   │       └── executions/
│   │   │   │   │           └── page.tsx
│   │   │   │   │
│   │   │   │   ├── characters/         # AI Influencer characters
│   │   │   │   │   ├── page.tsx        # Character list
│   │   │   │   │   ├── new/
│   │   │   │   │   │   └── page.tsx    # Create character
│   │   │   │   │   └── [id]/
│   │   │   │   │       └── page.tsx    # Character detail/edit
│   │   │   │   │
│   │   │   │   ├── gallery/            # Media gallery
│   │   │   │   │   └── page.tsx
│   │   │   │   │
│   │   │   │   ├── schedule/           # Social media scheduling
│   │   │   │   │   └── page.tsx
│   │   │   │   │
│   │   │   │   ├── templates/          # Workflow templates
│   │   │   │   │   └── page.tsx
│   │   │   │   │
│   │   │   │   └── settings/           # User/org settings
│   │   │   │       ├── page.tsx
│   │   │   │       ├── profile/
│   │   │   │       ├── organization/
│   │   │   │       ├── integrations/
│   │   │   │       └── billing/
│   │   │   │
│   │   │   └── api/                    # Next.js API routes (BFF)
│   │   │       ├── auth/
│   │   │       │   └── [...nextauth]/
│   │   │       │       └── route.ts
│   │   │       └── webhooks/
│   │   │           └── stripe/
│   │   │               └── route.ts
│   │   │
│   │   ├── components/                 # React components
│   │   │   │
│   │   │   ├── ui/                     # shadcn/ui components
│   │   │   │   ├── button.tsx
│   │   │   │   ├── card.tsx
│   │   │   │   ├── dialog.tsx
│   │   │   │   ├── dropdown-menu.tsx
│   │   │   │   ├── input.tsx
│   │   │   │   ├── select.tsx
│   │   │   │   ├── tabs.tsx
│   │   │   │   └── ...
│   │   │   │
│   │   │   ├── workflow/               # Workflow editor components
│   │   │   │   ├── WorkflowCanvas.tsx  # Main React Flow canvas
│   │   │   │   ├── WorkflowToolbar.tsx # Top toolbar
│   │   │   │   ├── NodePalette.tsx     # Draggable node palette
│   │   │   │   ├── PropertiesPanel.tsx # Node properties sidebar
│   │   │   │   ├── ExecutionPanel.tsx  # Execution logs/progress
│   │   │   │   │
│   │   │   │   ├── nodes/              # Custom node components
│   │   │   │   │   ├── BaseNode.tsx    # Base node wrapper
│   │   │   │   │   ├── InputNodes/
│   │   │   │   │   │   ├── TextPromptNode.tsx
│   │   │   │   │   │   ├── ImageUploadNode.tsx
│   │   │   │   │   │   └── CharacterSelectorNode.tsx
│   │   │   │   │   ├── AIGenerationNodes/
│   │   │   │   │   │   ├── GenerateImageNode.tsx
│   │   │   │   │   │   ├── GenerateVideoNode.tsx
│   │   │   │   │   │   ├── GenerateVoiceNode.tsx
│   │   │   │   │   │   └── GenerateScriptNode.tsx
│   │   │   │   │   ├── ProcessingNodes/
│   │   │   │   │   │   ├── ImageResizeNode.tsx
│   │   │   │   │   │   ├── RemoveBackgroundNode.tsx
│   │   │   │   │   │   └── AddTextOverlayNode.tsx
│   │   │   │   │   ├── LogicNodes/
│   │   │   │   │   │   ├── ConditionalNode.tsx
│   │   │   │   │   │   ├── LoopNode.tsx
│   │   │   │   │   │   └── MergeNode.tsx
│   │   │   │   │   └── OutputNodes/
│   │   │   │   │       ├── SaveToGalleryNode.tsx
│   │   │   │   │       ├── PublishInstagramNode.tsx
│   │   │   │   │       └── PublishTikTokNode.tsx
│   │   │   │   │
│   │   │   │   └── edges/              # Custom edge components
│   │   │   │       └── DataEdge.tsx
│   │   │   │
│   │   │   ├── characters/             # Character management
│   │   │   │   ├── CharacterCard.tsx
│   │   │   │   ├── CharacterForm.tsx
│   │   │   │   └── CharacterPreview.tsx
│   │   │   │
│   │   │   ├── gallery/                # Media gallery
│   │   │   │   ├── MediaGrid.tsx
│   │   │   │   ├── MediaCard.tsx
│   │   │   │   └── MediaViewer.tsx
│   │   │   │
│   │   │   ├── layout/                 # Layout components
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── UserMenu.tsx
│   │   │   │   └── MobileNav.tsx
│   │   │   │
│   │   │   └── shared/                 # Shared components
│   │   │       ├── LoadingSpinner.tsx
│   │   │       ├── ErrorBoundary.tsx
│   │   │       ├── EmptyState.tsx
│   │   │       └── ConfirmDialog.tsx
│   │   │
│   │   ├── lib/                        # Utilities and helpers
│   │   │   ├── api/                    # API client
│   │   │   │   ├── client.ts           # Axios/fetch wrapper
│   │   │   │   ├── workflows.ts        # Workflow API calls
│   │   │   │   ├── characters.ts       # Character API calls
│   │   │   │   └── media.ts            # Media API calls
│   │   │   │
│   │   │   ├── hooks/                  # Custom React hooks
│   │   │   │   ├── useWorkflow.ts
│   │   │   │   ├── useCharacters.ts
│   │   │   │   ├── useMediaUpload.ts
│   │   │   │   └── useWebSocket.ts
│   │   │   │
│   │   │   ├── stores/                 # Zustand stores
│   │   │   │   ├── workflowStore.ts    # Workflow editor state
│   │   │   │   ├── uiStore.ts          # UI state
│   │   │   │   └── userStore.ts        # User/auth state
│   │   │   │
│   │   │   ├── utils/                  # Utility functions
│   │   │   │   ├── cn.ts               # Class name helper
│   │   │   │   ├── formatters.ts
│   │   │   │   └── validators.ts
│   │   │   │
│   │   │   └── supabase/               # Supabase client
│   │   │       ├── client.ts
│   │   │       ├── server.ts
│   │   │       └── middleware.ts
│   │   │
│   │   ├── styles/                     # Additional styles
│   │   │   └── workflow.css            # React Flow custom styles
│   │   │
│   │   └── public/                     # Static assets
│   │       ├── logo.svg
│   │       └── favicon.ico
│   │
│   └── api/                            # Backend API Service
│       ├── package.json
│       ├── tsconfig.json
│       ├── Dockerfile
│       │
│       └── src/
│           ├── index.ts                # Entry point
│           ├── app.ts                  # Express/Fastify app setup
│           │
│           ├── config/                 # Configuration
│           │   ├── index.ts
│           │   ├── database.ts
│           │   └── redis.ts
│           │
│           ├── routes/                 # API routes
│           │   ├── index.ts
│           │   ├── auth.routes.ts
│           │   ├── workflows.routes.ts
│           │   ├── characters.routes.ts
│           │   ├── media.routes.ts
│           │   ├── executions.routes.ts
│           │   └── social.routes.ts
│           │
│           ├── controllers/            # Route controllers
│           │   ├── auth.controller.ts
│           │   ├── workflows.controller.ts
│           │   ├── characters.controller.ts
│           │   ├── media.controller.ts
│           │   └── executions.controller.ts
│           │
│           ├── services/               # Business logic
│           │   │
│           │   ├── workflow/           # Workflow engine
│           │   │   ├── WorkflowEngine.ts
│           │   │   ├── NodeExecutor.ts
│           │   │   ├── GraphBuilder.ts
│           │   │   └── executors/      # Individual node executors
│           │   │       ├── BaseExecutor.ts
│           │   │       ├── TextPromptExecutor.ts
│           │   │       ├── GenerateImageExecutor.ts
│           │   │       ├── GenerateVideoExecutor.ts
│           │   │       └── ...
│           │   │
│           │   ├── ai/                 # AI provider integrations
│           │   │   ├── flux.service.ts
│           │   │   ├── openai.service.ts
│           │   │   ├── elevenlabs.service.ts
│           │   │   ├── heygen.service.ts
│           │   │   └── kling.service.ts
│           │   │
│           │   ├── storage/            # Storage service
│           │   │   └── r2.service.ts
│           │   │
│           │   ├── social/             # Social media integrations
│           │   │   ├── instagram.service.ts
│           │   │   ├── tiktok.service.ts
│           │   │   └── twitter.service.ts
│           │   │
│           │   └── billing/            # Billing/credits
│           │       └── credits.service.ts
│           │
│           ├── workers/                # BullMQ workers
│           │   ├── index.ts            # Worker initialization
│           │   ├── image.worker.ts
│           │   ├── video.worker.ts
│           │   ├── audio.worker.ts
│           │   ├── social.worker.ts
│           │   └── workflow.worker.ts
│           │
│           ├── queues/                 # Queue definitions
│           │   ├── index.ts
│           │   ├── image.queue.ts
│           │   ├── video.queue.ts
│           │   └── workflow.queue.ts
│           │
│           ├── db/                     # Database
│           │   ├── index.ts            # Drizzle client
│           │   ├── schema/             # Drizzle schema
│           │   │   ├── index.ts
│           │   │   ├── users.ts
│           │   │   ├── organizations.ts
│           │   │   ├── workspaces.ts
│           │   │   ├── characters.ts
│           │   │   ├── workflows.ts
│           │   │   ├── executions.ts
│           │   │   └── media.ts
│           │   └── migrations/         # Database migrations
│           │
│           ├── middleware/             # Express middleware
│           │   ├── auth.middleware.ts
│           │   ├── rateLimit.middleware.ts
│           │   ├── error.middleware.ts
│           │   └── validate.middleware.ts
│           │
│           ├── websocket/              # WebSocket handlers
│           │   ├── index.ts
│           │   └── execution.handler.ts
│           │
│           ├── types/                  # TypeScript types
│           │   ├── index.ts
│           │   ├── workflow.types.ts
│           │   └── api.types.ts
│           │
│           └── utils/                  # Utilities
│               ├── logger.ts
│               ├── encryption.ts
│               └── helpers.ts
│
├── packages/                           # Shared packages
│   │
│   ├── shared/                         # Shared types & utilities
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── types/
│   │       │   ├── workflow.ts         # Workflow type definitions
│   │       │   ├── nodes.ts            # Node type definitions
│   │       │   ├── character.ts        # Character types
│   │       │   └── api.ts              # API request/response types
│   │       ├── constants/
│   │       │   ├── nodes.ts            # Node type constants
│   │       │   └── providers.ts        # AI provider constants
│   │       └── utils/
│   │           ├── validation.ts       # Zod schemas
│   │           └── helpers.ts
│   │
│   ├── node-definitions/               # Node type definitions & executors
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts                # Node registry
│   │       ├── registry.ts             # Node type registration
│   │       ├── types.ts                # Node interfaces
│   │       │
│   │       ├── input/
│   │       │   ├── TextPrompt.ts
│   │       │   ├── ImageUpload.ts
│   │       │   └── CharacterSelector.ts
│   │       │
│   │       ├── ai-generation/
│   │       │   ├── GenerateImage.ts
│   │       │   ├── GenerateVideo.ts
│   │       │   ├── GenerateVoice.ts
│   │       │   └── GenerateScript.ts
│   │       │
│   │       ├── processing/
│   │       │   ├── ImageResize.ts
│   │       │   ├── RemoveBackground.ts
│   │       │   └── AddTextOverlay.ts
│   │       │
│   │       ├── logic/
│   │       │   ├── Conditional.ts
│   │       │   ├── Loop.ts
│   │       │   └── Merge.ts
│   │       │
│   │       └── output/
│   │           ├── SaveToGallery.ts
│   │           ├── PublishInstagram.ts
│   │           └── PublishTikTok.ts
│   │
│   └── ui/                             # Shared UI components
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── components/
│           └── styles/
│
├── docker/                             # Docker configuration
│   ├── docker-compose.yml              # Development compose
│   ├── docker-compose.prod.yml         # Production compose
│   ├── Dockerfile.web                  # Frontend Dockerfile
│   └── Dockerfile.api                  # Backend Dockerfile
│
├── scripts/                            # Utility scripts
│   ├── setup.sh                        # Initial setup script
│   ├── seed.ts                         # Database seeding
│   └── generate-types.ts               # Type generation
│
├── docs/                               # Documentation
│   ├── TECHNICAL_PLANNING.md           # Technical planning
│   ├── ARCHITECTURE.md                 # Architecture docs
│   ├── NODES.md                        # Node definitions
│   ├── API_INTEGRATIONS.md             # API integrations
│   ├── PROJECT_STRUCTURE.md            # This file
│   └── DEPLOYMENT.md                   # Deployment guide
│
└── .github/                            # GitHub configuration
    └── workflows/
        ├── ci.yml                      # CI pipeline
        ├── deploy-staging.yml          # Staging deployment
        └── deploy-production.yml       # Production deployment
```

---

## Package Dependencies

### Root package.json
```json
{
  "name": "ai-influencer-platform",
  "private": true,
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "db:migrate": "pnpm --filter api db:migrate",
    "db:seed": "pnpm --filter api db:seed"
  },
  "devDependencies": {
    "turbo": "^2.0.0",
    "typescript": "^5.4.0",
    "eslint": "^8.57.0",
    "prettier": "^3.2.0"
  }
}
```

### apps/web/package.json
```json
{
  "name": "@ai-influencer/web",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "^14.2.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "@xyflow/react": "^12.0.0",
    "@tanstack/react-query": "^5.40.0",
    "zustand": "^4.5.0",
    "@supabase/supabase-js": "^2.44.0",
    "@supabase/auth-helpers-nextjs": "^0.10.0",
    "tailwindcss": "^3.4.0",
    "socket.io-client": "^4.7.0",
    "zod": "^3.23.0",
    "react-hook-form": "^7.51.0",
    "@hookform/resolvers": "^3.4.0",
    "lucide-react": "^0.378.0",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.3.0",
    "@radix-ui/react-dialog": "^1.0.0",
    "@radix-ui/react-dropdown-menu": "^2.0.0",
    "@radix-ui/react-select": "^2.0.0",
    "@radix-ui/react-tabs": "^1.0.0",
    "@ai-influencer/shared": "workspace:*"
  },
  "devDependencies": {
    "@types/node": "^20.12.0",
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0"
  }
}
```

### apps/api/package.json
```json
{
  "name": "@ai-influencer/api",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "db:generate": "drizzle-kit generate",
    "db:migrate": "drizzle-kit migrate",
    "db:seed": "tsx scripts/seed.ts"
  },
  "dependencies": {
    "express": "^5.0.0",
    "cors": "^2.8.0",
    "helmet": "^7.1.0",
    "bullmq": "^5.7.0",
    "ioredis": "^5.4.0",
    "drizzle-orm": "^0.30.0",
    "postgres": "^3.4.0",
    "@supabase/supabase-js": "^2.44.0",
    "socket.io": "^4.7.0",
    "zod": "^3.23.0",
    "pino": "^9.0.0",
    "pino-pretty": "^11.0.0",
    "@fal-ai/client": "^1.0.0",
    "openai": "^4.50.0",
    "elevenlabs": "^1.0.0",
    "@aws-sdk/client-s3": "^3.600.0",
    "@aws-sdk/s3-request-presigner": "^3.600.0",
    "uuid": "^9.0.0",
    "jsonwebtoken": "^9.0.0",
    "@ai-influencer/shared": "workspace:*",
    "@ai-influencer/node-definitions": "workspace:*"
  },
  "devDependencies": {
    "@types/express": "^4.17.0",
    "@types/cors": "^2.8.0",
    "@types/uuid": "^9.0.0",
    "@types/jsonwebtoken": "^9.0.0",
    "tsx": "^4.10.0",
    "drizzle-kit": "^0.21.0",
    "vitest": "^1.6.0"
  }
}
```

---

## Quick Start Commands

```bash
# Clone and setup
git clone <repo-url>
cd ai-influencer-platform

# Install dependencies
pnpm install

# Setup environment variables
cp .env.example .env.local
# Edit .env.local with your API keys

# Start database (if using Docker)
docker-compose up -d postgres redis

# Run migrations
pnpm db:migrate

# Start development servers
pnpm dev

# Access:
# - Frontend: http://localhost:3000
# - API: http://localhost:4000
```

---

*Documento: Project Structure*
*Versión: 1.0.0*
*Fecha: 2025-01-19*

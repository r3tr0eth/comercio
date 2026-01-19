# AI Influencer Platform - Technical Planning Document

## Executive Summary

Este documento detalla la planificación técnica completa para crear una plataforma de generación de influencers con IA, similar a n8n/ComfyUI pero especializada en la creación, gestión y automatización de influencers virtuales. La plataforma permitirá a los usuarios crear workflows visuales mediante un sistema de nodos conectados para generar contenido de influencers de manera automatizada.

---

## 1. Visión del Producto

### 1.1 Objetivo Principal
Crear una plataforma visual node-based que permita:
- Generar imágenes consistentes de influencers virtuales
- Crear videos con lip-sync y movimientos naturales
- Automatizar la generación de contenido para redes sociales
- Mantener consistencia de identidad a través de múltiples generaciones
- Programar y publicar contenido automáticamente

### 1.2 Propuesta de Valor
- **Reducción de costos**: 60-80% menos que producciones tradicionales
- **Velocidad**: Generar contenido en minutos vs días
- **Consistencia**: Mantener la identidad visual del influencer
- **Escalabilidad**: Crear múltiples influencers simultáneamente
- **Automatización**: Workflows completos de generación a publicación

### 1.3 Usuarios Objetivo
- Agencias de marketing digital
- Marcas de e-commerce
- Creadores de contenido
- Empresas que necesitan UGC (User Generated Content)
- Startups de tecnología

---

## 2. Análisis de Mercado y Competidores

### 2.1 Plataformas de Referencia

| Plataforma | Tipo | Características Clave |
|------------|------|----------------------|
| **n8n** | Workflow Automation | Open-source, self-hosted, 7889+ templates |
| **ComfyUI** | AI Image Generation | Node-based, 1674+ custom nodes, JSON workflows |
| **SynthLife** | AI Influencer | Video generation, 90% tiempo reducido |
| **HeyGen** | AI Avatar Video | Lip-sync, 1100+ avatars, 175 idiomas |
| **MakeInfluencer AI** | AI Influencer | Subject swap, Veo 3.1/Sora 2 integration |

### 2.2 Casos de Éxito
- **Aitana Lopez** (España): €10,000/mes en partnerships
- **Lil Miquela**: 2.4M followers, $8,000+ por post sponsoreado
- **Noonoouri**: Partnerships con Dior, Versace, Kim Kardashian

---

## 3. Arquitectura del Sistema

### 3.1 Vista General de Arquitectura

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENTE (Frontend)                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ React Flow  │  │   Canvas    │  │  Dashboard  │  │   Gallery   │        │
│  │   Editor    │  │   Preview   │  │   Panel     │  │   Manager   │        │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              API GATEWAY (Kong/Traefik)                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
           ┌──────────────────────────┼──────────────────────────┐
           ▼                          ▼                          ▼
┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐
│  Auth Service   │        │ Workflow Service│        │  Media Service  │
│   (Supabase)    │        │   (Node.js)     │        │   (Node.js)     │
└─────────────────┘        └─────────────────┘        └─────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           MESSAGE QUEUE (BullMQ + Redis)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Image Queue  │  │ Video Queue  │  │ Audio Queue  │  │ Social Queue │    │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
           ┌──────────────────────────┼──────────────────────────┐
           ▼                          ▼                          ▼
┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐
│ Image Generator │        │ Video Generator │        │ Audio Generator │
│    Worker       │        │    Worker       │        │    Worker       │
└─────────────────┘        └─────────────────┘        └─────────────────┘
           │                          │                          │
           └──────────────────────────┼──────────────────────────┘
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           EXTERNAL AI SERVICES                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ Flux API │ │ Kling AI │ │ HeyGen   │ │ElevenLabs│ │ OpenAI   │         │
│  │(fal.ai)  │ │          │ │          │ │          │ │ GPT-4    │         │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘         │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              DATA LAYER                                      │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐          │
│  │   PostgreSQL     │  │   Redis Cache    │  │  Cloudflare R2   │          │
│  │   (Supabase)     │  │                  │  │  (Media Storage) │          │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘          │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Componentes Principales

#### 3.2.1 Frontend (React + TypeScript)
- **React Flow**: Librería principal para el editor node-based
- **Zustand/Redux**: Estado global de la aplicación
- **TailwindCSS + shadcn/ui**: Sistema de diseño
- **React Query**: Cache y sincronización de datos
- **Socket.io Client**: Conexiones real-time

#### 3.2.2 Backend (Node.js + TypeScript)
- **Express/Fastify**: Framework HTTP
- **BullMQ**: Sistema de colas para jobs asíncronos
- **Drizzle ORM**: Gestión de base de datos
- **Socket.io**: WebSockets para real-time
- **Zod**: Validación de schemas

#### 3.2.3 Base de Datos
- **PostgreSQL (Supabase)**: Datos principales, workflows, usuarios
- **Redis**: Cache, colas de trabajo, sesiones
- **Cloudflare R2**: Almacenamiento de medios (S3-compatible, zero egress)

---

## 4. Sistema de Nodos (Node Types)

### 4.1 Categorías de Nodos

#### 4.1.1 **Input Nodes** (Nodos de Entrada)
```typescript
interface InputNode {
  type: 'input';
  subtype: 'text' | 'image' | 'reference_image' | 'audio' | 'video';
}
```

| Nodo | Descripción | Outputs |
|------|-------------|---------|
| `TextPrompt` | Entrada de texto/prompt | `string` |
| `ImageUpload` | Subida de imagen de referencia | `image_url` |
| `ReferenceCharacter` | Imagen del influencer para consistencia | `character_reference` |
| `AudioUpload` | Archivo de audio para lip-sync | `audio_url` |
| `ScriptInput` | Script/guión para videos | `script_text` |

#### 4.1.2 **AI Generation Nodes** (Nodos de Generación IA)
```typescript
interface AIGenerationNode {
  type: 'ai_generation';
  provider: 'flux' | 'kling' | 'heygen' | 'elevenlabs' | 'openai';
}
```

| Nodo | Provider | Inputs | Outputs |
|------|----------|--------|---------|
| `GenerateImage` | Flux (fal.ai) | prompt, reference | `generated_image` |
| `GenerateVideo` | Kling AI | image, motion_prompt | `generated_video` |
| `GenerateAvatar` | HeyGen | image, script, voice | `avatar_video` |
| `GenerateVoice` | ElevenLabs | text, voice_id | `audio_file` |
| `GenerateScript` | OpenAI GPT-4 | topic, style, length | `script_text` |
| `AnalyzeImage` | OpenAI Vision | image | `analysis_json` |

#### 4.1.3 **Processing Nodes** (Nodos de Procesamiento)
| Nodo | Descripción | Inputs | Outputs |
|------|-------------|--------|---------|
| `FaceSwap` | Intercambio de rostros | source, target | `swapped_image` |
| `BackgroundRemove` | Eliminar fondo | image | `transparent_image` |
| `ImageResize` | Redimensionar imagen | image, dimensions | `resized_image` |
| `VideoTrim` | Cortar video | video, start, end | `trimmed_video` |
| `AddSubtitles` | Añadir subtítulos | video, text | `subtitled_video` |
| `ApplyFilter` | Aplicar filtro/estilo | media, filter | `filtered_media` |

#### 4.1.4 **Logic Nodes** (Nodos de Lógica)
| Nodo | Descripción | Inputs | Outputs |
|------|-------------|--------|---------|
| `Conditional` | If/else basado en condición | condition, true_path, false_path | `result` |
| `Loop` | Repetir operación N veces | input, count | `results[]` |
| `Merge` | Combinar múltiples inputs | inputs[] | `merged_output` |
| `Split` | Dividir output en múltiples | input | `outputs[]` |
| `Delay` | Esperar tiempo especificado | input, duration | `delayed_output` |
| `Random` | Selección aleatoria | options[] | `selected` |

#### 4.1.5 **Output Nodes** (Nodos de Salida)
| Nodo | Descripción | Inputs | Actions |
|------|-------------|--------|---------|
| `SaveToGallery` | Guardar en galería interna | media | Store in R2 |
| `Download` | Descargar archivo | media | Generate download link |
| `PublishInstagram` | Publicar en Instagram | media, caption | API call |
| `PublishTikTok` | Publicar en TikTok | video, caption | API call |
| `PublishTwitter` | Publicar en X/Twitter | media, text | API call |
| `SendWebhook` | Enviar a webhook externo | data, url | HTTP POST |
| `SendEmail` | Enviar por email | media, recipient | Email service |

#### 4.1.6 **Character Management Nodes** (Gestión de Personajes)
| Nodo | Descripción | Inputs | Outputs |
|------|-------------|--------|---------|
| `CreateCharacter` | Crear nuevo influencer | name, base_images[], style | `character_id` |
| `LoadCharacter` | Cargar personaje existente | character_id | `character_data` |
| `UpdateCharacter` | Actualizar estilo/outfit | character_id, new_data | `updated_character` |
| `CharacterPose` | Generar pose específica | character_id, pose | `posed_image` |
| `CharacterOutfit` | Cambiar outfit | character_id, outfit_prompt | `outfit_image` |

### 4.2 Ejemplo de Workflow JSON

```json
{
  "id": "workflow_abc123",
  "name": "Daily Instagram Post",
  "version": "1.0.0",
  "nodes": [
    {
      "id": "node_1",
      "type": "LoadCharacter",
      "position": { "x": 100, "y": 200 },
      "data": {
        "character_id": "char_xyz789"
      }
    },
    {
      "id": "node_2",
      "type": "GenerateScript",
      "position": { "x": 300, "y": 200 },
      "data": {
        "provider": "openai",
        "model": "gpt-4",
        "config": {
          "topic": "{{input.topic}}",
          "style": "casual, friendly, engaging",
          "length": "short",
          "language": "es"
        }
      }
    },
    {
      "id": "node_3",
      "type": "GenerateImage",
      "position": { "x": 500, "y": 200 },
      "data": {
        "provider": "flux",
        "model": "flux-pro",
        "config": {
          "prompt": "{{node_2.output}}",
          "character_reference": "{{node_1.output.reference_images}}",
          "aspect_ratio": "1:1",
          "style": "instagram photo, natural lighting"
        }
      }
    },
    {
      "id": "node_4",
      "type": "PublishInstagram",
      "position": { "x": 700, "y": 200 },
      "data": {
        "caption": "{{node_2.output}}",
        "hashtags": ["#lifestyle", "#fashion", "#AI"],
        "schedule": "{{input.publish_time}}"
      }
    }
  ],
  "edges": [
    { "id": "edge_1", "source": "node_1", "target": "node_3", "sourceHandle": "character_data", "targetHandle": "reference" },
    { "id": "edge_2", "source": "node_2", "target": "node_3", "sourceHandle": "script", "targetHandle": "prompt" },
    { "id": "edge_3", "source": "node_2", "target": "node_4", "sourceHandle": "script", "targetHandle": "caption" },
    { "id": "edge_4", "source": "node_3", "target": "node_4", "sourceHandle": "image", "targetHandle": "media" }
  ],
  "variables": {
    "input.topic": { "type": "string", "required": true },
    "input.publish_time": { "type": "datetime", "required": false }
  }
}
```

---

## 5. Diseño de Base de Datos

### 5.1 Schema Principal (PostgreSQL)

```sql
-- =============================================
-- USERS & AUTHENTICATION (Managed by Supabase)
-- =============================================

-- Tabla de perfiles de usuario (extensión de auth.users)
CREATE TABLE public.profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    email TEXT UNIQUE NOT NULL,
    full_name TEXT,
    avatar_url TEXT,
    plan_type TEXT DEFAULT 'free' CHECK (plan_type IN ('free', 'pro', 'enterprise')),
    credits_remaining INTEGER DEFAULT 100,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- =============================================
-- ORGANIZATIONS & WORKSPACES
-- =============================================

CREATE TABLE public.organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    owner_id UUID NOT NULL REFERENCES public.profiles(id),
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE public.organization_members (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
    role TEXT NOT NULL DEFAULT 'member' CHECK (role IN ('owner', 'admin', 'member', 'viewer')),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(organization_id, user_id)
);

CREATE TABLE public.workspaces (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    description TEXT,
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- =============================================
-- AI CHARACTERS (INFLUENCERS)
-- =============================================

CREATE TABLE public.characters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    description TEXT,
    persona JSONB NOT NULL DEFAULT '{}',
    -- Persona includes: personality, tone, topics, language, etc.
    reference_images TEXT[] NOT NULL DEFAULT '{}',
    -- URLs to reference images in R2
    style_config JSONB DEFAULT '{}',
    -- Style preferences: clothing, makeup, hair, etc.
    voice_config JSONB DEFAULT '{}',
    -- Voice settings: provider, voice_id, settings
    social_profiles JSONB DEFAULT '{}',
    -- Connected social media accounts
    stats JSONB DEFAULT '{"total_posts": 0, "total_engagement": 0}',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_characters_workspace ON public.characters(workspace_id);

-- =============================================
-- WORKFLOWS
-- =============================================

CREATE TABLE public.workflows (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    description TEXT,
    -- Workflow definition (nodes + edges)
    definition JSONB NOT NULL DEFAULT '{"nodes": [], "edges": []}',
    -- Variables/inputs required
    variables JSONB DEFAULT '{}',
    -- Workflow settings
    settings JSONB DEFAULT '{}',
    -- Version control
    version INTEGER DEFAULT 1,
    is_active BOOLEAN DEFAULT true,
    is_template BOOLEAN DEFAULT false,
    -- Schedule (cron expression if automated)
    schedule TEXT,
    last_run_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_workflows_workspace ON public.workflows(workspace_id);
CREATE INDEX idx_workflows_template ON public.workflows(is_template) WHERE is_template = true;

-- Versiones de workflows para historial
CREATE TABLE public.workflow_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id UUID NOT NULL REFERENCES public.workflows(id) ON DELETE CASCADE,
    version INTEGER NOT NULL,
    definition JSONB NOT NULL,
    variables JSONB DEFAULT '{}',
    change_note TEXT,
    created_by UUID REFERENCES public.profiles(id),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(workflow_id, version)
);

-- =============================================
-- WORKFLOW EXECUTIONS
-- =============================================

CREATE TABLE public.workflow_executions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id UUID NOT NULL REFERENCES public.workflows(id) ON DELETE CASCADE,
    workflow_version INTEGER NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending'
        CHECK (status IN ('pending', 'running', 'completed', 'failed', 'cancelled')),
    -- Input variables provided
    input_data JSONB DEFAULT '{}',
    -- Output/results
    output_data JSONB DEFAULT '{}',
    -- Execution metadata
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    duration_ms INTEGER,
    -- Cost tracking
    credits_used INTEGER DEFAULT 0,
    cost_breakdown JSONB DEFAULT '{}',
    -- Error info if failed
    error_message TEXT,
    error_details JSONB,
    -- Triggered by (user, schedule, webhook)
    trigger_type TEXT DEFAULT 'manual' CHECK (trigger_type IN ('manual', 'schedule', 'webhook', 'api')),
    triggered_by UUID REFERENCES public.profiles(id),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_executions_workflow ON public.workflow_executions(workflow_id);
CREATE INDEX idx_executions_status ON public.workflow_executions(status);
CREATE INDEX idx_executions_created ON public.workflow_executions(created_at DESC);

-- Logs detallados de cada nodo en la ejecución
CREATE TABLE public.execution_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    execution_id UUID NOT NULL REFERENCES public.workflow_executions(id) ON DELETE CASCADE,
    node_id TEXT NOT NULL,
    node_type TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('pending', 'running', 'completed', 'failed', 'skipped')),
    input_data JSONB,
    output_data JSONB,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    duration_ms INTEGER,
    credits_used INTEGER DEFAULT 0,
    error_message TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_execution_logs_execution ON public.execution_logs(execution_id);

-- =============================================
-- GENERATED MEDIA
-- =============================================

CREATE TABLE public.media (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
    character_id UUID REFERENCES public.characters(id) ON DELETE SET NULL,
    execution_id UUID REFERENCES public.workflow_executions(id) ON DELETE SET NULL,
    -- Media details
    type TEXT NOT NULL CHECK (type IN ('image', 'video', 'audio')),
    filename TEXT NOT NULL,
    storage_url TEXT NOT NULL,
    -- Storage provider (r2, supabase, etc.)
    storage_provider TEXT DEFAULT 'r2',
    -- File metadata
    file_size INTEGER,
    mime_type TEXT,
    dimensions JSONB, -- {width, height} or {width, height, duration} for video
    -- Generation metadata
    generation_prompt TEXT,
    generation_config JSONB,
    generation_provider TEXT,
    -- Organization
    tags TEXT[] DEFAULT '{}',
    is_favorite BOOLEAN DEFAULT false,
    -- Usage tracking
    used_in_posts INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_media_workspace ON public.media(workspace_id);
CREATE INDEX idx_media_character ON public.media(character_id);
CREATE INDEX idx_media_type ON public.media(type);
CREATE INDEX idx_media_tags ON public.media USING GIN(tags);

-- =============================================
-- SOCIAL MEDIA INTEGRATION
-- =============================================

CREATE TABLE public.social_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
    platform TEXT NOT NULL CHECK (platform IN ('instagram', 'tiktok', 'twitter', 'youtube', 'linkedin')),
    account_id TEXT NOT NULL,
    account_username TEXT,
    account_name TEXT,
    -- OAuth tokens (encrypted)
    access_token_encrypted TEXT,
    refresh_token_encrypted TEXT,
    token_expires_at TIMESTAMPTZ,
    -- Account metadata
    profile_data JSONB DEFAULT '{}',
    is_active BOOLEAN DEFAULT true,
    last_sync_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(workspace_id, platform, account_id)
);

CREATE TABLE public.scheduled_posts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
    character_id UUID REFERENCES public.characters(id),
    social_account_id UUID NOT NULL REFERENCES public.social_accounts(id) ON DELETE CASCADE,
    -- Content
    media_ids UUID[] NOT NULL DEFAULT '{}',
    caption TEXT,
    hashtags TEXT[] DEFAULT '{}',
    -- Scheduling
    scheduled_for TIMESTAMPTZ NOT NULL,
    timezone TEXT DEFAULT 'UTC',
    -- Status
    status TEXT NOT NULL DEFAULT 'scheduled'
        CHECK (status IN ('draft', 'scheduled', 'publishing', 'published', 'failed')),
    published_at TIMESTAMPTZ,
    platform_post_id TEXT,
    platform_url TEXT,
    -- Error handling
    error_message TEXT,
    retry_count INTEGER DEFAULT 0,
    -- Analytics
    engagement_data JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_scheduled_posts_scheduled ON public.scheduled_posts(scheduled_for)
    WHERE status = 'scheduled';

-- =============================================
-- API KEYS & INTEGRATIONS
-- =============================================

CREATE TABLE public.api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    key_hash TEXT NOT NULL UNIQUE,
    key_prefix TEXT NOT NULL, -- First 8 chars for identification
    permissions JSONB DEFAULT '["read", "write"]',
    last_used_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE public.external_integrations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES public.workspaces(id) ON DELETE CASCADE,
    provider TEXT NOT NULL,
    -- Provider: flux, kling, heygen, elevenlabs, openai, etc.
    api_key_encrypted TEXT,
    settings JSONB DEFAULT '{}',
    is_active BOOLEAN DEFAULT true,
    last_verified_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(workspace_id, provider)
);

-- =============================================
-- CREDITS & BILLING
-- =============================================

CREATE TABLE public.credit_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
    amount INTEGER NOT NULL, -- Positive = add, Negative = deduct
    balance_after INTEGER NOT NULL,
    type TEXT NOT NULL CHECK (type IN ('purchase', 'usage', 'refund', 'bonus', 'subscription')),
    description TEXT,
    -- Related entities
    execution_id UUID REFERENCES public.workflow_executions(id),
    -- Metadata
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_credit_transactions_org ON public.credit_transactions(organization_id);
CREATE INDEX idx_credit_transactions_created ON public.credit_transactions(created_at DESC);

-- =============================================
-- TEMPLATES MARKETPLACE
-- =============================================

CREATE TABLE public.workflow_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    description TEXT,
    category TEXT NOT NULL,
    -- Categories: 'image_generation', 'video_creation', 'social_posting', etc.
    thumbnail_url TEXT,
    definition JSONB NOT NULL,
    variables JSONB DEFAULT '{}',
    -- Author info
    author_id UUID REFERENCES public.profiles(id),
    author_name TEXT,
    -- Stats
    uses_count INTEGER DEFAULT 0,
    rating_avg DECIMAL(3,2) DEFAULT 0,
    rating_count INTEGER DEFAULT 0,
    -- Visibility
    is_public BOOLEAN DEFAULT true,
    is_featured BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_templates_category ON public.workflow_templates(category);
CREATE INDEX idx_templates_featured ON public.workflow_templates(is_featured) WHERE is_featured = true;
```

### 5.2 Row Level Security (RLS) Policies

```sql
-- Enable RLS on all tables
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.organizations ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.workspaces ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.characters ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.workflows ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.media ENABLE ROW LEVEL SECURITY;

-- Example policy: Users can only see their own organization's data
CREATE POLICY "Users can view own organization" ON public.organizations
    FOR SELECT USING (
        owner_id = auth.uid() OR
        id IN (
            SELECT organization_id FROM public.organization_members
            WHERE user_id = auth.uid()
        )
    );

-- Example policy: Workspace access through organization membership
CREATE POLICY "Users can view workspaces in their orgs" ON public.workspaces
    FOR SELECT USING (
        organization_id IN (
            SELECT organization_id FROM public.organization_members
            WHERE user_id = auth.uid()
        )
    );
```

---

## 6. Integraciones de API Externas

### 6.1 Proveedores de IA

#### 6.1.1 Generación de Imágenes

| Provider | Modelo | Uso | Costo Aprox. |
|----------|--------|-----|--------------|
| **fal.ai (Flux)** | FLUX.1-Pro | Imágenes alta calidad | $0.05/imagen |
| **fal.ai (Flux)** | FLUX.1-Schnell | Imágenes rápidas (Apache 2.0) | $0.003/imagen |
| **Replicate** | Flux, SD3.5 | Alternativa flexible | Variable |
| **OpenAI** | DALL-E 3, gpt-image-1 | Imágenes con contexto | $0.04-0.08/imagen |

**Configuración fal.ai:**
```typescript
import { fal } from "@fal-ai/client";

fal.config({
  credentials: process.env.FAL_KEY
});

const result = await fal.subscribe("fal-ai/flux-pro", {
  input: {
    prompt: "Professional photo of a young woman influencer...",
    image_size: "square_hd",
    num_inference_steps: 28,
    guidance_scale: 3.5,
  },
});
```

#### 6.1.2 Generación de Video

| Provider | Características | Uso | Costo Aprox. |
|----------|----------------|-----|--------------|
| **Kling AI** | Video 5-10s, face consistency | Videos cortos | $0.30/video |
| **Runway Gen-4** | Alta calidad, motion control | Videos premium | $0.50/video |
| **HeyGen** | Avatar lip-sync, 175 idiomas | Videos con habla | $0.10-0.50/min |
| **Synthesia** | Avatars profesionales | Videos corporativos | Enterprise |

**Configuración HeyGen:**
```typescript
const response = await fetch('https://api.heygen.com/v2/video/generate', {
  method: 'POST',
  headers: {
    'X-Api-Key': process.env.HEYGEN_API_KEY,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    video_inputs: [{
      character: {
        type: 'photo',
        photo_url: characterImageUrl
      },
      voice: {
        type: 'elevenlabs',
        voice_id: voiceId
      },
      script: {
        type: 'text',
        input: scriptText
      }
    }],
    dimension: { width: 1080, height: 1920 }
  })
});
```

#### 6.1.3 Text-to-Speech / Voice

| Provider | Características | Costo Aprox. |
|----------|----------------|--------------|
| **ElevenLabs** | Clonación de voz, 29 idiomas | $0.30/1K chars |
| **OpenAI TTS** | Voices naturales | $0.015/1K chars |
| **Azure Speech** | Enterprise, SSML | Variable |

**Configuración ElevenLabs:**
```typescript
import { ElevenLabsClient } from "elevenlabs";

const client = new ElevenLabsClient({
  apiKey: process.env.ELEVENLABS_API_KEY
});

const audio = await client.generate({
  voice: "Rachel",
  text: "Hey everyone! Let me tell you about...",
  model_id: "eleven_multilingual_v2"
});
```

#### 6.1.4 LLM / Text Generation

| Provider | Modelo | Uso | Costo Aprox. |
|----------|--------|-----|--------------|
| **OpenAI** | GPT-4.1, GPT-4o | Scripts, análisis | $0.01-0.03/1K tokens |
| **Anthropic** | Claude 3.5 Sonnet | Contenido creativo | $0.003-0.015/1K tokens |
| **Groq** | Llama 3.1, Mixtral | Respuestas rápidas | Gratis (rate limited) |

### 6.2 Almacenamiento y CDN

**Cloudflare R2 Configuration:**
```typescript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const r2Client = new S3Client({
  region: "auto",
  endpoint: `https://${process.env.CF_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
  },
});

async function uploadMedia(buffer: Buffer, filename: string) {
  await r2Client.send(new PutObjectCommand({
    Bucket: "ai-influencer-media",
    Key: `media/${Date.now()}-${filename}`,
    Body: buffer,
    ContentType: getMimeType(filename),
  }));
}
```

### 6.3 Social Media APIs

| Plataforma | API | Funcionalidades |
|------------|-----|-----------------|
| **Instagram** | Graph API | Posts, Stories, Reels (requiere Business Account) |
| **TikTok** | Content Posting API | Videos, programación |
| **Twitter/X** | API v2 | Tweets, media uploads |
| **YouTube** | Data API v3 | Videos, Shorts |
| **LinkedIn** | Marketing API | Posts, imágenes |

---

## 7. Stack Tecnológico Completo

### 7.1 Frontend

```json
{
  "framework": "Next.js 14+ (App Router)",
  "language": "TypeScript 5.x",
  "styling": "TailwindCSS 3.x + shadcn/ui",
  "state": "Zustand + React Query (TanStack Query)",
  "nodeEditor": "@xyflow/react (React Flow 12+)",
  "forms": "React Hook Form + Zod",
  "realtime": "Socket.io-client",
  "media": "React Player, React Image Crop",
  "animations": "Framer Motion",
  "icons": "Lucide React",
  "charts": "Recharts / Tremor"
}
```

### 7.2 Backend

```json
{
  "runtime": "Node.js 20+ LTS",
  "framework": "Express 5 / Fastify 4",
  "language": "TypeScript 5.x",
  "orm": "Drizzle ORM",
  "validation": "Zod",
  "queue": "BullMQ 5.x",
  "cache": "Redis 7+ (Upstash for serverless)",
  "websocket": "Socket.io 4.x",
  "auth": "Supabase Auth / NextAuth.js",
  "logging": "Pino",
  "testing": "Vitest, Supertest"
}
```

### 7.3 Infraestructura

```json
{
  "database": "PostgreSQL 15+ (Supabase)",
  "cache": "Redis 7+ (Upstash)",
  "storage": "Cloudflare R2",
  "cdn": "Cloudflare CDN",
  "hosting": {
    "frontend": "Vercel / Cloudflare Pages",
    "backend": "Railway / Render / Fly.io",
    "workers": "Railway / Render (background jobs)"
  },
  "monitoring": "Sentry, Axiom",
  "ci_cd": "GitHub Actions"
}
```

### 7.4 Dependencias Principales (package.json)

```json
{
  "dependencies": {
    // Frontend
    "next": "^14.2.0",
    "react": "^18.3.0",
    "@xyflow/react": "^12.0.0",
    "@tanstack/react-query": "^5.0.0",
    "zustand": "^4.5.0",
    "tailwindcss": "^3.4.0",
    "socket.io-client": "^4.7.0",

    // Backend
    "express": "^5.0.0",
    "bullmq": "^5.0.0",
    "drizzle-orm": "^0.30.0",
    "ioredis": "^5.4.0",
    "socket.io": "^4.7.0",
    "zod": "^3.23.0",

    // AI Integrations
    "@fal-ai/client": "^1.0.0",
    "elevenlabs": "^1.0.0",
    "openai": "^4.50.0",

    // Storage
    "@aws-sdk/client-s3": "^3.600.0",
    "@supabase/supabase-js": "^2.44.0",

    // Auth
    "@supabase/auth-helpers-nextjs": "^0.10.0",
    "jose": "^5.4.0"
  }
}
```

---

## 8. Estructura del Proyecto

```
ai-influencer-platform/
├── apps/
│   ├── web/                          # Next.js frontend
│   │   ├── app/
│   │   │   ├── (auth)/               # Auth routes (login, register)
│   │   │   ├── (dashboard)/          # Main app routes
│   │   │   │   ├── workflows/        # Workflow editor
│   │   │   │   ├── characters/       # Character management
│   │   │   │   ├── gallery/          # Media gallery
│   │   │   │   ├── schedule/         # Social scheduling
│   │   │   │   └── settings/         # User settings
│   │   │   ├── api/                  # API routes (Next.js)
│   │   │   └── layout.tsx
│   │   ├── components/
│   │   │   ├── ui/                   # shadcn components
│   │   │   ├── workflow/             # Workflow editor components
│   │   │   │   ├── nodes/            # Custom node components
│   │   │   │   ├── edges/            # Custom edge components
│   │   │   │   ├── panels/           # Side panels
│   │   │   │   └── toolbar/          # Editor toolbar
│   │   │   ├── characters/           # Character components
│   │   │   └── shared/               # Shared components
│   │   ├── lib/
│   │   │   ├── api/                  # API client
│   │   │   ├── hooks/                # Custom hooks
│   │   │   ├── stores/               # Zustand stores
│   │   │   └── utils/                # Utilities
│   │   └── styles/
│   │
│   └── api/                          # Backend API (Express/Fastify)
│       ├── src/
│       │   ├── controllers/          # Route controllers
│       │   ├── services/             # Business logic
│       │   │   ├── workflow/         # Workflow execution
│       │   │   ├── ai/               # AI provider integrations
│       │   │   ├── media/            # Media processing
│       │   │   └── social/           # Social media posting
│       │   ├── workers/              # BullMQ workers
│       │   │   ├── image.worker.ts
│       │   │   ├── video.worker.ts
│       │   │   ├── audio.worker.ts
│       │   │   └── social.worker.ts
│       │   ├── queues/               # Queue definitions
│       │   ├── db/                   # Database
│       │   │   ├── schema/           # Drizzle schema
│       │   │   └── migrations/       # DB migrations
│       │   ├── middleware/           # Express middleware
│       │   ├── routes/               # API routes
│       │   ├── types/                # TypeScript types
│       │   └── utils/                # Utilities
│       └── package.json
│
├── packages/
│   ├── shared/                       # Shared types & utilities
│   │   ├── types/
│   │   │   ├── workflow.ts           # Workflow types
│   │   │   ├── nodes.ts              # Node definitions
│   │   │   └── api.ts                # API types
│   │   └── utils/
│   │
│   ├── node-definitions/             # Node type definitions
│   │   ├── input/
│   │   ├── ai-generation/
│   │   ├── processing/
│   │   ├── logic/
│   │   └── output/
│   │
│   └── ui/                           # Shared UI components
│
├── docker/
│   ├── docker-compose.yml
│   ├── Dockerfile.api
│   └── Dockerfile.web
│
├── docs/
│   ├── TECHNICAL_PLANNING.md         # This document
│   ├── API.md                        # API documentation
│   ├── NODES.md                      # Node documentation
│   └── DEPLOYMENT.md                 # Deployment guide
│
├── scripts/
│   ├── setup.sh
│   └── seed.ts
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
│
├── turbo.json                        # Turborepo config
├── pnpm-workspace.yaml
└── package.json
```

---

## 9. Flujo de Ejecución de Workflows

### 9.1 Diagrama de Secuencia

```
┌──────┐     ┌───────┐     ┌─────────┐     ┌───────┐     ┌────────┐
│Client│     │API    │     │Queue    │     │Worker │     │AI Svc  │
└──┬───┘     └───┬───┘     └────┬────┘     └───┬───┘     └───┬────┘
   │             │              │              │              │
   │ Execute     │              │              │              │
   │ Workflow    │              │              │              │
   │────────────>│              │              │              │
   │             │              │              │              │
   │             │ Create       │              │              │
   │             │ Execution    │              │              │
   │             │ Record       │              │              │
   │             │──────────────│              │              │
   │             │              │              │              │
   │             │ Add Job      │              │              │
   │             │ to Queue     │              │              │
   │             │─────────────>│              │              │
   │             │              │              │              │
   │  execution_id              │              │              │
   │<────────────│              │              │              │
   │             │              │              │              │
   │             │              │ Process Job  │              │
   │             │              │─────────────>│              │
   │             │              │              │              │
   │             │              │              │ For each node│
   │             │              │              │─────────────>│
   │             │              │              │              │
   │             │              │              │    Result    │
   │             │              │              │<─────────────│
   │             │              │              │              │
   │ WebSocket   │              │              │ Update log   │
   │ Progress    │              │              │──────────────│
   │<────────────│──────────────│──────────────│              │
   │             │              │              │              │
   │             │              │ Job Complete │              │
   │             │              │<─────────────│              │
   │             │              │              │              │
   │ WebSocket   │              │              │              │
   │ Complete    │              │              │              │
   │<────────────│──────────────│              │              │
   │             │              │              │              │
```

### 9.2 Workflow Engine (Pseudocódigo)

```typescript
class WorkflowEngine {
  async execute(workflowId: string, inputs: Record<string, any>) {
    const workflow = await db.workflows.findById(workflowId);
    const execution = await db.executions.create({
      workflowId,
      status: 'running',
      inputData: inputs
    });

    try {
      // Build execution graph
      const graph = this.buildExecutionGraph(workflow.definition);

      // Execute nodes in topological order
      const results: Map<string, any> = new Map();

      for (const node of graph.topologicalSort()) {
        // Get inputs from connected nodes
        const nodeInputs = this.resolveInputs(node, results, inputs);

        // Update status
        await this.updateNodeStatus(execution.id, node.id, 'running');
        this.emitProgress(execution.id, node.id, 'running');

        // Execute node
        const startTime = Date.now();
        const result = await this.executeNode(node, nodeInputs);
        const duration = Date.now() - startTime;

        // Store result
        results.set(node.id, result);

        // Log completion
        await this.logNodeExecution(execution.id, node, result, duration);
        this.emitProgress(execution.id, node.id, 'completed', result);
      }

      // Mark execution complete
      await db.executions.update(execution.id, {
        status: 'completed',
        outputData: Object.fromEntries(results),
        completedAt: new Date()
      });

      return { success: true, results: Object.fromEntries(results) };

    } catch (error) {
      await db.executions.update(execution.id, {
        status: 'failed',
        errorMessage: error.message
      });
      throw error;
    }
  }

  private async executeNode(node: WorkflowNode, inputs: any) {
    const executor = this.nodeExecutors.get(node.type);
    if (!executor) throw new Error(`Unknown node type: ${node.type}`);

    return executor.execute(node.data, inputs);
  }
}
```

---

## 10. Seguridad

### 10.1 Autenticación y Autorización

- **Supabase Auth**: JWT-based authentication
- **Row Level Security (RLS)**: Database-level access control
- **API Keys**: Para acceso programático
- **Rate Limiting**: Por usuario/API key
- **CORS**: Configuración estricta

### 10.2 Protección de Datos

- **Encryption at rest**: PostgreSQL encryption
- **Encryption in transit**: TLS 1.3
- **API Keys encryption**: AES-256-GCM para almacenar keys de terceros
- **PII handling**: Minimizar datos personales almacenados

### 10.3 Seguridad de AI

- **Content moderation**: Filtrado de contenido generado
- **Rate limiting**: Prevenir abuso de APIs costosas
- **Cost caps**: Límites de gasto por usuario/organización
- **Audit logging**: Registro de todas las generaciones

---

## 11. Estimación de Costos

### 11.1 Infraestructura (Mensual)

| Servicio | Plan | Costo Estimado |
|----------|------|----------------|
| Supabase | Pro | $25/mes |
| Upstash Redis | Pro | $10/mes |
| Cloudflare R2 | Pay as you go | $10-50/mes |
| Vercel | Pro | $20/mes |
| Railway (Backend) | Starter | $5-20/mes |
| **Total Infraestructura** | | **$70-125/mes** |

### 11.2 APIs de IA (Por uso)

| Servicio | Unidad | Costo |
|----------|--------|-------|
| Flux Pro (fal.ai) | Por imagen | $0.05 |
| Flux Schnell | Por imagen | $0.003 |
| HeyGen | Por minuto video | $0.10-0.50 |
| ElevenLabs | 1K caracteres | $0.30 |
| OpenAI GPT-4 | 1K tokens | $0.01-0.03 |
| Kling AI | Por video | $0.30 |

### 11.3 Modelo de Precios Sugerido

| Plan | Precio | Créditos | Features |
|------|--------|----------|----------|
| Free | $0 | 100/mes | 1 character, 1 workspace |
| Creator | $29/mes | 1,000/mes | 5 characters, 3 workspaces |
| Pro | $99/mes | 5,000/mes | Unlimited characters, 10 workspaces |
| Enterprise | Custom | Custom | Custom integrations, SLA |

---

## 12. Roadmap de Desarrollo

### Fase 1: MVP (8-10 semanas)
- [ ] Setup del proyecto (monorepo, CI/CD)
- [ ] Autenticación y gestión de usuarios
- [ ] Editor de workflows básico (React Flow)
- [ ] 5-6 nodos esenciales (text input, image generation, save)
- [ ] Integración con Flux para generación de imágenes
- [ ] Galería de medios básica
- [ ] Ejecución de workflows simple

### Fase 2: Core Features (6-8 semanas)
- [ ] Sistema de personajes/characters
- [ ] Más nodos (video, audio, processing)
- [ ] Integración con HeyGen/ElevenLabs
- [ ] Sistema de colas con BullMQ
- [ ] Real-time progress con WebSockets
- [ ] Templates de workflows
- [ ] API pública básica

### Fase 3: Social & Automation (6-8 semanas)
- [ ] Integración con redes sociales
- [ ] Programación de posts
- [ ] Workflows automáticos (cron)
- [ ] Analytics básicos
- [ ] Colaboración en equipo
- [ ] Billing y sistema de créditos

### Fase 4: Scale & Polish (Ongoing)
- [ ] Optimización de rendimiento
- [ ] Más integraciones de IA
- [ ] Marketplace de templates
- [ ] Mobile app (React Native)
- [ ] Enterprise features

---

## 13. Referencias y Fuentes

### Documentación Oficial
- [n8n Documentation](https://docs.n8n.io/)
- [React Flow Documentation](https://reactflow.dev)
- [ComfyUI Documentation](https://docs.comfy.org/)
- [Supabase Documentation](https://supabase.com/docs)
- [BullMQ Documentation](https://docs.bullmq.io)

### APIs de IA
- [fal.ai - Flux API](https://fal.ai/models/fal-ai/flux/dev/api)
- [HeyGen API](https://docs.heygen.com/)
- [ElevenLabs API](https://elevenlabs.io/docs)
- [OpenAI API](https://platform.openai.com/docs)
- [Kling AI](https://klingai.com/)

### Recursos de Mercado
- [AI Influencer Generator Tools 2025](https://www.nowadais.com/ai-influencer-generator-2026-virtual-influencers/)
- [SynthLife - AI Influencer Platform](https://synthlife.co/ai-influencer)
- [MakeInfluencer AI](https://www.makeinfluencer.ai/)

### Infraestructura
- [Cloudflare R2](https://www.cloudflare.com/developer-platform/products/r2/)
- [Replicate (now Cloudflare)](https://replicate.com/)
- [Railway](https://railway.app/)

---

## 14. Glosario

| Término | Definición |
|---------|------------|
| **Node** | Unidad funcional en un workflow que realiza una acción específica |
| **Edge** | Conexión entre nodos que define el flujo de datos |
| **Workflow** | Conjunto de nodos conectados que definen un proceso automatizado |
| **Character** | Personaje/influencer virtual con identidad visual consistente |
| **Execution** | Instancia de ejecución de un workflow |
| **Credit** | Unidad de moneda interna para medir uso de recursos |
| **UGC** | User Generated Content - Contenido generado por usuarios |
| **Lip-sync** | Sincronización de movimientos labiales con audio |
| **Face consistency** | Mantener la misma identidad facial en múltiples generaciones |

---

*Documento creado: 2026-01-19*
*Última actualización: 2026-01-19*
*Versión: 1.0.0*

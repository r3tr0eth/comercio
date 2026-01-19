# AI Influencer Platform

Una plataforma visual node-based para crear y gestionar influencers virtuales generados con IA, similar a n8n/ComfyUI pero especializada en la creación de contenido para redes sociales.

## Vision

Crear una plataforma que permita a usuarios sin conocimientos técnicos:
- Diseñar influencers virtuales con identidad visual consistente
- Generar contenido automáticamente (imágenes, videos, scripts)
- Programar y publicar en múltiples redes sociales
- Automatizar workflows completos de creación de contenido

## Documentación

Toda la documentación técnica se encuentra en la carpeta `/docs`:

- **[TECHNICAL_PLANNING.md](docs/TECHNICAL_PLANNING.md)** - Planificación técnica completa del proyecto
- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - Diagramas y descripción de la arquitectura del sistema
- **[NODES.md](docs/NODES.md)** - Definiciones de todos los tipos de nodos disponibles
- **[API_INTEGRATIONS.md](docs/API_INTEGRATIONS.md)** - Documentación de integraciones con APIs externas
- **[PROJECT_STRUCTURE.md](docs/PROJECT_STRUCTURE.md)** - Estructura recomendada del proyecto

## Stack Tecnológico

### Frontend
- Next.js 14 (App Router)
- React Flow (editor node-based)
- TailwindCSS + shadcn/ui
- Zustand + React Query
- Socket.io (real-time)

### Backend
- Node.js + Express/Fastify
- BullMQ (job queues)
- Drizzle ORM
- PostgreSQL (Supabase)
- Redis (Upstash)

### AI Services
- **Imágenes**: Flux (fal.ai), DALL-E 3, Stable Diffusion
- **Videos**: Kling AI, HeyGen, Runway
- **Voz**: ElevenLabs, OpenAI TTS
- **Texto**: OpenAI GPT-4, Claude

### Infrastructure
- Cloudflare R2 (storage)
- Vercel (frontend)
- Railway (backend)

## Características Principales

### 1. Editor Visual de Workflows
Editor drag-and-drop basado en nodos para crear flujos de generación de contenido.

### 2. Gestión de Personajes
Crear y mantener influencers virtuales con:
- Imágenes de referencia para consistencia
- Personalidad y tono de voz definidos
- Configuración de voz (clonación)
- Estilos visuales predefinidos

### 3. Tipos de Nodos
- **Input**: Prompts, imágenes, variables
- **AI Generation**: Imágenes, videos, audio, scripts
- **Processing**: Resize, background removal, filters
- **Logic**: Conditionals, loops, merges
- **Output**: Gallery, social media, webhooks

### 4. Integraciones Sociales
- Instagram (Feed, Stories, Reels)
- TikTok
- Twitter/X
- YouTube

## Status del Proyecto

Este proyecto está actualmente en fase de **planificación técnica**. La documentación completa del diseño está disponible para revisión.

### Roadmap

- [x] Investigación de mercado y competidores
- [x] Diseño de arquitectura del sistema
- [x] Definición de tipos de nodos
- [x] Documentación de integraciones de API
- [ ] Setup del proyecto (monorepo)
- [ ] MVP del editor de workflows
- [ ] Integraciones básicas de AI
- [ ] Sistema de autenticación
- [ ] Publicación en redes sociales

## Contribuir

Este proyecto está en desarrollo activo. Si estás interesado en contribuir, revisa la documentación técnica en `/docs` para entender la arquitectura propuesta.

## Licencia

Por definir.

---

*Proyecto iniciado: Enero 2025*

# AI Influencer Platform - API Integrations

## Overview

Este documento detalla todas las integraciones de API externas necesarias para la plataforma, incluyendo configuración, autenticación, límites y ejemplos de código.

---

## 1. Image Generation APIs

### 1.1 fal.ai (Flux)

**Descripción:** Proveedor principal para generación de imágenes de alta calidad usando modelos Flux.

**Modelos disponibles:**
| Modelo | Uso | Velocidad | Calidad | Comercial |
|--------|-----|-----------|---------|-----------|
| `fal-ai/flux-pro` | Producción | ~15s | Alta | Sí |
| `fal-ai/flux/dev` | Desarrollo | ~10s | Alta | No |
| `fal-ai/flux-realism` | Fotorealismo | ~15s | Muy Alta | Sí |
| `fal-ai/flux/schnell` | Rápido | ~3s | Media | Sí (Apache 2.0) |

**Configuración:**
```typescript
// packages/api/src/services/ai/flux.service.ts
import { fal } from "@fal-ai/client";

// Configuración inicial
fal.config({
  credentials: process.env.FAL_KEY, // fal_xxxxxxxxxxxx
});

interface FluxGenerationOptions {
  prompt: string;
  negativePrompt?: string;
  imageSize?: "square_hd" | "square" | "portrait_4_3" | "portrait_16_9" | "landscape_4_3" | "landscape_16_9";
  numInferenceSteps?: number; // 1-50, default 28
  guidanceScale?: number; // 1-20, default 3.5
  numImages?: number; // 1-4
  seed?: number;
  enableSafetyChecker?: boolean;
}

interface FluxResult {
  images: Array<{
    url: string;
    width: number;
    height: number;
    content_type: string;
  }>;
  seed: number;
  prompt: string;
}

export async function generateImageWithFlux(
  options: FluxGenerationOptions,
  model: "flux-pro" | "flux-schnell" = "flux-pro"
): Promise<FluxResult> {
  const modelId = model === "flux-pro"
    ? "fal-ai/flux-pro"
    : "fal-ai/flux/schnell";

  const result = await fal.subscribe(modelId, {
    input: {
      prompt: options.prompt,
      negative_prompt: options.negativePrompt,
      image_size: options.imageSize || "square_hd",
      num_inference_steps: options.numInferenceSteps || 28,
      guidance_scale: options.guidanceScale || 3.5,
      num_images: options.numImages || 1,
      seed: options.seed,
      enable_safety_checker: options.enableSafetyChecker ?? true,
    },
    logs: true,
    onQueueUpdate: (update) => {
      if (update.status === "IN_PROGRESS") {
        update.logs?.map((log) => console.log(log.message));
      }
    },
  });

  return result.data as FluxResult;
}

// Image-to-Image con Flux
export async function fluxImageToImage(
  imageUrl: string,
  prompt: string,
  strength: number = 0.75
): Promise<FluxResult> {
  const result = await fal.subscribe("fal-ai/flux/dev/image-to-image", {
    input: {
      image_url: imageUrl,
      prompt,
      strength, // 0-1, higher = more change
      num_inference_steps: 28,
      guidance_scale: 3.5,
    },
  });

  return result.data as FluxResult;
}
```

**Límites y Precios:**
- Rate limit: 10 requests/segundo (Pro plan)
- Timeout: 60 segundos máximo
- Precios:
  - Flux Pro: ~$0.05/imagen
  - Flux Schnell: ~$0.003/imagen
  - Flux Realism: ~$0.06/imagen

**Variables de entorno:**
```env
FAL_KEY=fal_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

---

### 1.2 OpenAI (DALL-E 3 / gpt-image-1)

**Descripción:** API oficial de OpenAI para generación de imágenes.

```typescript
// packages/api/src/services/ai/openai-image.service.ts
import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

interface DalleOptions {
  prompt: string;
  model?: "dall-e-3" | "dall-e-2";
  size?: "1024x1024" | "1792x1024" | "1024x1792";
  quality?: "standard" | "hd";
  style?: "vivid" | "natural";
  n?: number; // 1 for DALL-E 3
}

export async function generateWithDalle(options: DalleOptions) {
  const response = await openai.images.generate({
    model: options.model || "dall-e-3",
    prompt: options.prompt,
    size: options.size || "1024x1024",
    quality: options.quality || "standard",
    style: options.style || "vivid",
    n: options.n || 1,
    response_format: "url",
  });

  return {
    images: response.data.map((img) => ({
      url: img.url!,
      revisedPrompt: img.revised_prompt,
    })),
  };
}

// gpt-image-1 (nuevo modelo nativo)
export async function generateWithGptImage(
  prompt: string,
  options?: {
    size?: "1024x1024" | "1536x1024" | "1024x1536" | "auto";
    quality?: "low" | "medium" | "high";
    background?: "transparent" | "opaque" | "auto";
  }
) {
  const response = await openai.images.generate({
    model: "gpt-image-1",
    prompt,
    size: options?.size || "auto",
    quality: options?.quality || "medium",
    // @ts-ignore - nuevo parámetro
    background: options?.background || "auto",
  });

  return response.data;
}
```

**Precios:**
| Modelo | Calidad | Tamaño | Precio |
|--------|---------|--------|--------|
| DALL-E 3 | Standard | 1024x1024 | $0.040 |
| DALL-E 3 | Standard | 1024x1792 | $0.080 |
| DALL-E 3 | HD | 1024x1024 | $0.080 |
| DALL-E 3 | HD | 1024x1792 | $0.120 |
| gpt-image-1 | Low | Any | $0.011 |
| gpt-image-1 | Medium | Any | $0.042 |
| gpt-image-1 | High | Any | $0.167 |

---

## 2. Video Generation APIs

### 2.1 Kling AI

**Descripción:** API líder para generación de video con consistencia de personajes.

```typescript
// packages/api/src/services/ai/kling.service.ts

interface KlingVideoOptions {
  imageUrl: string;
  prompt: string;
  duration?: 5 | 10; // seconds
  aspectRatio?: "16:9" | "9:16" | "1:1";
  mode?: "standard" | "pro";
  negativePrompt?: string;
  cfgScale?: number; // 0-1
  seed?: number;
}

interface KlingVideoResult {
  taskId: string;
  status: "pending" | "processing" | "completed" | "failed";
  videoUrl?: string;
  thumbnailUrl?: string;
  duration?: number;
}

export class KlingService {
  private apiKey: string;
  private baseUrl = "https://api.klingai.com/v1";

  constructor() {
    this.apiKey = process.env.KLING_API_KEY!;
  }

  async createVideo(options: KlingVideoOptions): Promise<{ taskId: string }> {
    const response = await fetch(`${this.baseUrl}/videos/image-to-video`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${this.apiKey}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        image_url: options.imageUrl,
        prompt: options.prompt,
        duration: options.duration || 5,
        aspect_ratio: options.aspectRatio || "16:9",
        mode: options.mode || "standard",
        negative_prompt: options.negativePrompt,
        cfg_scale: options.cfgScale || 0.5,
        seed: options.seed,
      }),
    });

    const data = await response.json();
    return { taskId: data.task_id };
  }

  async getVideoStatus(taskId: string): Promise<KlingVideoResult> {
    const response = await fetch(`${this.baseUrl}/videos/${taskId}`, {
      headers: {
        "Authorization": `Bearer ${this.apiKey}`,
      },
    });

    const data = await response.json();
    return {
      taskId: data.task_id,
      status: data.status,
      videoUrl: data.video_url,
      thumbnailUrl: data.thumbnail_url,
      duration: data.duration,
    };
  }

  // Polling helper
  async waitForVideo(
    taskId: string,
    maxWaitMs: number = 300000, // 5 min
    pollIntervalMs: number = 5000
  ): Promise<KlingVideoResult> {
    const startTime = Date.now();

    while (Date.now() - startTime < maxWaitMs) {
      const result = await this.getVideoStatus(taskId);

      if (result.status === "completed") {
        return result;
      }

      if (result.status === "failed") {
        throw new Error(`Video generation failed: ${taskId}`);
      }

      await new Promise((resolve) => setTimeout(resolve, pollIntervalMs));
    }

    throw new Error(`Video generation timed out: ${taskId}`);
  }
}
```

**Precios estimados:**
- Standard mode: ~$0.20/video (5s)
- Pro mode: ~$0.40/video (5s)
- 10s video: ~2x precio

---

### 2.2 HeyGen

**Descripción:** Plataforma líder para videos de avatares con lip-sync.

```typescript
// packages/api/src/services/ai/heygen.service.ts

interface HeyGenAvatarVideoOptions {
  avatarPhotoUrl?: string; // Custom photo avatar
  avatarId?: string; // Preset avatar
  script: string;
  voice: {
    provider: "heygen" | "elevenlabs";
    voiceId: string;
    speed?: number; // 0.5-2.0
  };
  dimension?: { width: number; height: number };
  background?: {
    type: "color" | "image" | "video" | "transparent";
    value?: string;
  };
  aspectRatio?: "16:9" | "9:16" | "1:1";
}

interface HeyGenVideoResult {
  videoId: string;
  status: "pending" | "processing" | "completed" | "failed";
  videoUrl?: string;
  duration?: number;
  thumbnailUrl?: string;
}

export class HeyGenService {
  private apiKey: string;
  private baseUrl = "https://api.heygen.com/v2";

  constructor() {
    this.apiKey = process.env.HEYGEN_API_KEY!;
  }

  async createAvatarVideo(options: HeyGenAvatarVideoOptions): Promise<{ videoId: string }> {
    const characterConfig = options.avatarPhotoUrl
      ? { type: "photo", photo_url: options.avatarPhotoUrl }
      : { type: "avatar", avatar_id: options.avatarId };

    const voiceConfig = options.voice.provider === "elevenlabs"
      ? {
          type: "elevenlabs",
          voice_id: options.voice.voiceId,
        }
      : {
          type: "text",
          voice_id: options.voice.voiceId,
        };

    const response = await fetch(`${this.baseUrl}/video/generate`, {
      method: "POST",
      headers: {
        "X-Api-Key": this.apiKey,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        video_inputs: [
          {
            character: characterConfig,
            voice: {
              ...voiceConfig,
              speed: options.voice.speed || 1.0,
            },
            script: {
              type: "text",
              input: options.script,
            },
            background: options.background || { type: "color", value: "#FFFFFF" },
          },
        ],
        dimension: options.dimension || { width: 1080, height: 1920 },
        aspect_ratio: options.aspectRatio,
      }),
    });

    const data = await response.json();

    if (data.error) {
      throw new Error(`HeyGen error: ${data.error.message}`);
    }

    return { videoId: data.data.video_id };
  }

  async getVideoStatus(videoId: string): Promise<HeyGenVideoResult> {
    const response = await fetch(`${this.baseUrl}/video_status.get?video_id=${videoId}`, {
      headers: {
        "X-Api-Key": this.apiKey,
      },
    });

    const data = await response.json();

    return {
      videoId: data.data.video_id,
      status: data.data.status,
      videoUrl: data.data.video_url,
      duration: data.data.duration,
      thumbnailUrl: data.data.thumbnail_url,
    };
  }

  async listAvatars(): Promise<Array<{ avatarId: string; name: string; previewUrl: string }>> {
    const response = await fetch(`${this.baseUrl}/avatars`, {
      headers: {
        "X-Api-Key": this.apiKey,
      },
    });

    const data = await response.json();
    return data.data.avatars.map((avatar: any) => ({
      avatarId: avatar.avatar_id,
      name: avatar.avatar_name,
      previewUrl: avatar.preview_image_url,
    }));
  }
}
```

**Precios:**
- Photo Avatar (Avatar IV): ~$0.10/minuto
- Preset Avatars: ~$0.05/minuto
- 4K resolution: +50%

---

## 3. Text-to-Speech APIs

### 3.1 ElevenLabs

**Descripción:** TTS de alta calidad con clonación de voz.

```typescript
// packages/api/src/services/ai/elevenlabs.service.ts
import { ElevenLabsClient } from "elevenlabs";
import { Readable } from "stream";

const client = new ElevenLabsClient({
  apiKey: process.env.ELEVENLABS_API_KEY,
});

interface ElevenLabsOptions {
  text: string;
  voiceId: string;
  modelId?: "eleven_multilingual_v2" | "eleven_turbo_v2_5" | "eleven_monolingual_v1";
  voiceSettings?: {
    stability?: number; // 0-1
    similarityBoost?: number; // 0-1
    style?: number; // 0-1
    useSpeakerBoost?: boolean;
  };
  outputFormat?: "mp3_44100_128" | "mp3_44100_192" | "pcm_16000" | "pcm_22050" | "pcm_24000";
}

export class ElevenLabsService {
  async generateSpeech(options: ElevenLabsOptions): Promise<Buffer> {
    const audioStream = await client.generate({
      voice: options.voiceId,
      text: options.text,
      model_id: options.modelId || "eleven_multilingual_v2",
      voice_settings: options.voiceSettings
        ? {
            stability: options.voiceSettings.stability ?? 0.5,
            similarity_boost: options.voiceSettings.similarityBoost ?? 0.75,
            style: options.voiceSettings.style ?? 0,
            use_speaker_boost: options.voiceSettings.useSpeakerBoost ?? true,
          }
        : undefined,
      output_format: options.outputFormat || "mp3_44100_128",
    });

    // Convert stream to buffer
    const chunks: Buffer[] = [];
    for await (const chunk of audioStream) {
      chunks.push(Buffer.from(chunk));
    }
    return Buffer.concat(chunks);
  }

  async listVoices(): Promise<
    Array<{
      voiceId: string;
      name: string;
      category: string;
      labels: Record<string, string>;
      previewUrl: string;
    }>
  > {
    const voices = await client.voices.getAll();
    return voices.voices.map((voice) => ({
      voiceId: voice.voice_id,
      name: voice.name,
      category: voice.category || "premade",
      labels: voice.labels || {},
      previewUrl: voice.preview_url || "",
    }));
  }

  async cloneVoice(
    name: string,
    audioFiles: Buffer[],
    description?: string
  ): Promise<{ voiceId: string }> {
    // Crear archivos de audio para la clonación
    const files = audioFiles.map((buffer, i) => ({
      name: `sample_${i}.mp3`,
      data: buffer,
    }));

    const voice = await client.voices.add({
      name,
      description,
      // @ts-ignore
      files,
    });

    return { voiceId: voice.voice_id };
  }
}
```

**Precios:**
- Starter: $5/mes - 30,000 caracteres
- Creator: $22/mes - 100,000 caracteres
- Pro: $99/mes - 500,000 caracteres
- Scale: $330/mes - 2,000,000 caracteres

**Modelos:**
| Modelo | Latencia | Calidad | Idiomas |
|--------|----------|---------|---------|
| eleven_multilingual_v2 | Media | Alta | 29 |
| eleven_turbo_v2_5 | Baja | Alta | 32 |
| eleven_monolingual_v1 | Baja | Media | 1 (EN) |

---

### 3.2 OpenAI TTS

**Descripción:** TTS de OpenAI, más económico pero menos personalizable.

```typescript
// packages/api/src/services/ai/openai-tts.service.ts
import OpenAI from "openai";
import { Readable } from "stream";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

type Voice = "alloy" | "echo" | "fable" | "onyx" | "nova" | "shimmer";
type Model = "tts-1" | "tts-1-hd";

interface OpenAITTSOptions {
  text: string;
  voice?: Voice;
  model?: Model;
  speed?: number; // 0.25-4.0
  responseFormat?: "mp3" | "opus" | "aac" | "flac" | "wav" | "pcm";
}

export async function generateSpeechOpenAI(options: OpenAITTSOptions): Promise<Buffer> {
  const response = await openai.audio.speech.create({
    model: options.model || "tts-1",
    voice: options.voice || "nova",
    input: options.text,
    speed: options.speed || 1.0,
    response_format: options.responseFormat || "mp3",
  });

  const arrayBuffer = await response.arrayBuffer();
  return Buffer.from(arrayBuffer);
}
```

**Precios:**
- tts-1: $0.015/1K caracteres
- tts-1-hd: $0.030/1K caracteres

---

## 4. LLM APIs (Text Generation)

### 4.1 OpenAI GPT-4

```typescript
// packages/api/src/services/ai/openai-chat.service.ts
import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

interface ChatCompletionOptions {
  messages: Array<{
    role: "system" | "user" | "assistant";
    content: string;
  }>;
  model?: string;
  temperature?: number;
  maxTokens?: number;
  responseFormat?: "text" | "json_object";
}

export async function generateChatCompletion(options: ChatCompletionOptions): Promise<string> {
  const response = await openai.chat.completions.create({
    model: options.model || "gpt-4o",
    messages: options.messages,
    temperature: options.temperature ?? 0.7,
    max_tokens: options.maxTokens ?? 2000,
    response_format: options.responseFormat === "json_object"
      ? { type: "json_object" }
      : undefined,
  });

  return response.choices[0].message.content || "";
}

// Script generation helper
export async function generateInfluencerScript(
  topic: string,
  persona: {
    name: string;
    personality: string;
    tone: string;
    language: string;
  },
  contentType: "hook" | "story" | "tutorial" | "promotion"
): Promise<{
  script: string;
  hashtags: string[];
  hooks: string[];
}> {
  const systemPrompt = `Eres ${persona.name}, un/una influencer virtual con la siguiente personalidad:
${persona.personality}

Tu tono de comunicación es: ${persona.tone}
Idioma: ${persona.language}

Genera contenido auténtico y engaging que suene natural para redes sociales.`;

  const userPrompt = `Genera un ${contentType} sobre: ${topic}

Responde en formato JSON con la siguiente estructura:
{
  "script": "El texto completo del contenido",
  "hashtags": ["hashtag1", "hashtag2", ...],
  "hooks": ["alternativa de hook 1", "alternativa de hook 2"]
}`;

  const response = await generateChatCompletion({
    messages: [
      { role: "system", content: systemPrompt },
      { role: "user", content: userPrompt },
    ],
    model: "gpt-4o",
    responseFormat: "json_object",
    temperature: 0.8,
  });

  return JSON.parse(response);
}
```

**Precios (por 1M tokens):**
| Modelo | Input | Output |
|--------|-------|--------|
| gpt-4o | $2.50 | $10.00 |
| gpt-4o-mini | $0.15 | $0.60 |
| gpt-4-turbo | $10.00 | $30.00 |
| gpt-4.1 | $2.00 | $8.00 |

---

### 4.2 OpenAI Vision

```typescript
// packages/api/src/services/ai/openai-vision.service.ts
import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

interface VisionAnalysisOptions {
  imageUrl: string;
  prompt?: string;
  model?: "gpt-4o" | "gpt-4o-mini" | "gpt-4.1";
  maxTokens?: number;
}

export async function analyzeImage(options: VisionAnalysisOptions): Promise<string> {
  const response = await openai.chat.completions.create({
    model: options.model || "gpt-4o",
    messages: [
      {
        role: "user",
        content: [
          {
            type: "text",
            text: options.prompt || "Describe esta imagen en detalle.",
          },
          {
            type: "image_url",
            image_url: {
              url: options.imageUrl,
              detail: "high",
            },
          },
        ],
      },
    ],
    max_tokens: options.maxTokens || 1000,
  });

  return response.choices[0].message.content || "";
}

// Analyze influencer image for consistency
export async function analyzeInfluencerImage(imageUrl: string): Promise<{
  description: string;
  facialFeatures: string;
  clothing: string;
  background: string;
  mood: string;
}> {
  const prompt = `Analiza esta imagen de una persona/influencer y proporciona información detallada en formato JSON:
{
  "description": "Descripción general de la imagen",
  "facialFeatures": "Descripción detallada de rasgos faciales (color de ojos, forma de cara, etc.)",
  "clothing": "Descripción de la ropa y accesorios",
  "background": "Descripción del fondo/ambiente",
  "mood": "Estado de ánimo/expresión que transmite"
}`;

  const response = await openai.chat.completions.create({
    model: "gpt-4o",
    messages: [
      {
        role: "user",
        content: [
          { type: "text", text: prompt },
          { type: "image_url", image_url: { url: imageUrl, detail: "high" } },
        ],
      },
    ],
    response_format: { type: "json_object" },
    max_tokens: 1000,
  });

  return JSON.parse(response.choices[0].message.content || "{}");
}
```

---

## 5. Storage API (Cloudflare R2)

```typescript
// packages/api/src/services/storage/r2.service.ts
import {
  S3Client,
  PutObjectCommand,
  GetObjectCommand,
  DeleteObjectCommand,
  HeadObjectCommand,
} from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { v4 as uuidv4 } from "uuid";

const r2Client = new S3Client({
  region: "auto",
  endpoint: `https://${process.env.CF_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID!,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY!,
  },
});

const BUCKET_NAME = process.env.R2_BUCKET_NAME || "ai-influencer-media";
const PUBLIC_URL = process.env.R2_PUBLIC_URL; // https://media.yourdomain.com

interface UploadOptions {
  folder?: string;
  filename?: string;
  contentType?: string;
  metadata?: Record<string, string>;
}

export class R2StorageService {
  async upload(
    buffer: Buffer,
    options: UploadOptions = {}
  ): Promise<{ key: string; url: string }> {
    const extension = this.getExtensionFromContentType(options.contentType || "image/png");
    const filename = options.filename || `${uuidv4()}.${extension}`;
    const folder = options.folder || "uploads";
    const key = `${folder}/${Date.now()}-${filename}`;

    await r2Client.send(
      new PutObjectCommand({
        Bucket: BUCKET_NAME,
        Key: key,
        Body: buffer,
        ContentType: options.contentType || "application/octet-stream",
        Metadata: options.metadata,
      })
    );

    const url = PUBLIC_URL ? `${PUBLIC_URL}/${key}` : await this.getSignedUrl(key);

    return { key, url };
  }

  async uploadFromUrl(
    sourceUrl: string,
    options: UploadOptions = {}
  ): Promise<{ key: string; url: string }> {
    const response = await fetch(sourceUrl);
    const buffer = Buffer.from(await response.arrayBuffer());
    const contentType = response.headers.get("content-type") || "application/octet-stream";

    return this.upload(buffer, {
      ...options,
      contentType: options.contentType || contentType,
    });
  }

  async getSignedUrl(key: string, expiresIn: number = 3600): Promise<string> {
    const command = new GetObjectCommand({
      Bucket: BUCKET_NAME,
      Key: key,
    });

    return getSignedUrl(r2Client, command, { expiresIn });
  }

  async getUploadPresignedUrl(
    key: string,
    contentType: string,
    expiresIn: number = 3600
  ): Promise<string> {
    const command = new PutObjectCommand({
      Bucket: BUCKET_NAME,
      Key: key,
      ContentType: contentType,
    });

    return getSignedUrl(r2Client, command, { expiresIn });
  }

  async delete(key: string): Promise<void> {
    await r2Client.send(
      new DeleteObjectCommand({
        Bucket: BUCKET_NAME,
        Key: key,
      })
    );
  }

  async exists(key: string): Promise<boolean> {
    try {
      await r2Client.send(
        new HeadObjectCommand({
          Bucket: BUCKET_NAME,
          Key: key,
        })
      );
      return true;
    } catch {
      return false;
    }
  }

  private getExtensionFromContentType(contentType: string): string {
    const map: Record<string, string> = {
      "image/png": "png",
      "image/jpeg": "jpg",
      "image/webp": "webp",
      "image/gif": "gif",
      "video/mp4": "mp4",
      "video/webm": "webm",
      "audio/mpeg": "mp3",
      "audio/wav": "wav",
      "audio/ogg": "ogg",
    };
    return map[contentType] || "bin";
  }
}
```

**Precios R2:**
- Storage: $0.015/GB/mes
- Class A operations (write): $4.50/millón
- Class B operations (read): $0.36/millón
- Egress: $0 (gratis!)

---

## 6. Social Media APIs

### 6.1 Instagram Graph API

```typescript
// packages/api/src/services/social/instagram.service.ts

interface InstagramCredentials {
  accessToken: string;
  businessAccountId: string;
}

interface InstagramPostOptions {
  imageUrl?: string;
  videoUrl?: string;
  caption?: string;
  mediaType: "IMAGE" | "VIDEO" | "CAROUSEL" | "REELS";
  carouselMedia?: Array<{ type: "IMAGE" | "VIDEO"; url: string }>;
  coverUrl?: string; // For reels
  shareToFeed?: boolean; // For reels
  locationId?: string;
}

export class InstagramService {
  private graphApiUrl = "https://graph.facebook.com/v18.0";

  constructor(private credentials: InstagramCredentials) {}

  async createMediaContainer(options: InstagramPostOptions): Promise<string> {
    const { businessAccountId, accessToken } = this.credentials;

    const params: Record<string, any> = {
      access_token: accessToken,
      caption: options.caption,
    };

    if (options.mediaType === "IMAGE") {
      params.image_url = options.imageUrl;
    } else if (options.mediaType === "VIDEO" || options.mediaType === "REELS") {
      params.video_url = options.videoUrl;
      params.media_type = options.mediaType === "REELS" ? "REELS" : "VIDEO";
      if (options.coverUrl) params.cover_url = options.coverUrl;
      if (options.shareToFeed !== undefined) params.share_to_feed = options.shareToFeed;
    } else if (options.mediaType === "CAROUSEL") {
      // First create children containers
      const childrenIds: string[] = [];
      for (const media of options.carouselMedia || []) {
        const childId = await this.createCarouselChild(media);
        childrenIds.push(childId);
      }
      params.media_type = "CAROUSEL";
      params.children = childrenIds.join(",");
    }

    const response = await fetch(
      `${this.graphApiUrl}/${businessAccountId}/media`,
      {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(params),
      }
    );

    const data = await response.json();
    if (data.error) throw new Error(data.error.message);

    return data.id; // Container ID
  }

  private async createCarouselChild(
    media: { type: "IMAGE" | "VIDEO"; url: string }
  ): Promise<string> {
    const { businessAccountId, accessToken } = this.credentials;

    const params: Record<string, any> = {
      access_token: accessToken,
      is_carousel_item: true,
    };

    if (media.type === "IMAGE") {
      params.image_url = media.url;
    } else {
      params.video_url = media.url;
      params.media_type = "VIDEO";
    }

    const response = await fetch(
      `${this.graphApiUrl}/${businessAccountId}/media`,
      {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(params),
      }
    );

    const data = await response.json();
    return data.id;
  }

  async checkMediaStatus(containerId: string): Promise<{
    status: "IN_PROGRESS" | "FINISHED" | "ERROR";
    statusCode?: string;
  }> {
    const { accessToken } = this.credentials;

    const response = await fetch(
      `${this.graphApiUrl}/${containerId}?fields=status_code&access_token=${accessToken}`
    );

    const data = await response.json();
    return {
      status: data.status_code === "FINISHED" ? "FINISHED" :
              data.status_code === "ERROR" ? "ERROR" : "IN_PROGRESS",
      statusCode: data.status_code,
    };
  }

  async publishMedia(containerId: string): Promise<string> {
    const { businessAccountId, accessToken } = this.credentials;

    const response = await fetch(
      `${this.graphApiUrl}/${businessAccountId}/media_publish`,
      {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          creation_id: containerId,
          access_token: accessToken,
        }),
      }
    );

    const data = await response.json();
    if (data.error) throw new Error(data.error.message);

    return data.id; // Published media ID
  }

  // High-level function to post content
  async post(options: InstagramPostOptions): Promise<{ mediaId: string; permalink?: string }> {
    // Create container
    const containerId = await this.createMediaContainer(options);

    // Wait for processing (for video content)
    if (options.mediaType === "VIDEO" || options.mediaType === "REELS") {
      await this.waitForMediaProcessing(containerId);
    }

    // Publish
    const mediaId = await this.publishMedia(containerId);

    // Get permalink
    const permalink = await this.getMediaPermalink(mediaId);

    return { mediaId, permalink };
  }

  private async waitForMediaProcessing(
    containerId: string,
    maxWaitMs: number = 300000
  ): Promise<void> {
    const startTime = Date.now();

    while (Date.now() - startTime < maxWaitMs) {
      const status = await this.checkMediaStatus(containerId);

      if (status.status === "FINISHED") return;
      if (status.status === "ERROR") {
        throw new Error(`Media processing failed: ${status.statusCode}`);
      }

      await new Promise((resolve) => setTimeout(resolve, 5000));
    }

    throw new Error("Media processing timed out");
  }

  private async getMediaPermalink(mediaId: string): Promise<string | undefined> {
    const { accessToken } = this.credentials;

    const response = await fetch(
      `${this.graphApiUrl}/${mediaId}?fields=permalink&access_token=${accessToken}`
    );

    const data = await response.json();
    return data.permalink;
  }
}
```

---

### 6.2 TikTok Content Posting API

```typescript
// packages/api/src/services/social/tiktok.service.ts

interface TikTokCredentials {
  accessToken: string;
  openId: string;
}

interface TikTokPostOptions {
  videoUrl: string; // Must be publicly accessible
  title?: string;
  privacyLevel?: "PUBLIC_TO_EVERYONE" | "MUTUAL_FOLLOW_FRIENDS" | "SELF_ONLY";
  disableDuet?: boolean;
  disableComment?: boolean;
  disableStitch?: boolean;
  videoCoverTimestampMs?: number;
}

export class TikTokService {
  private apiUrl = "https://open.tiktokapis.com/v2";

  constructor(private credentials: TikTokCredentials) {}

  async initializeUpload(options: TikTokPostOptions): Promise<{ publishId: string }> {
    const response = await fetch(`${this.apiUrl}/post/publish/video/init/`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${this.credentials.accessToken}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        post_info: {
          title: options.title || "",
          privacy_level: options.privacyLevel || "PUBLIC_TO_EVERYONE",
          disable_duet: options.disableDuet || false,
          disable_comment: options.disableComment || false,
          disable_stitch: options.disableStitch || false,
          video_cover_timestamp_ms: options.videoCoverTimestampMs || 0,
        },
        source_info: {
          source: "PULL_FROM_URL",
          video_url: options.videoUrl,
        },
      }),
    });

    const data = await response.json();

    if (data.error.code !== "ok") {
      throw new Error(`TikTok API error: ${data.error.message}`);
    }

    return { publishId: data.data.publish_id };
  }

  async checkPublishStatus(publishId: string): Promise<{
    status: "PROCESSING_UPLOAD" | "PROCESSING_DOWNLOAD" | "SEND_TO_USER_INBOX" | "PUBLISH_COMPLETE" | "FAILED";
    publiclyAvailablePostId?: string[];
    failReason?: string;
  }> {
    const response = await fetch(`${this.apiUrl}/post/publish/status/fetch/`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${this.credentials.accessToken}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        publish_id: publishId,
      }),
    });

    const data = await response.json();

    return {
      status: data.data.status,
      publiclyAvailablePostId: data.data.publicly_available_post_id,
      failReason: data.data.fail_reason,
    };
  }

  async post(options: TikTokPostOptions): Promise<{ postId: string }> {
    const { publishId } = await this.initializeUpload(options);

    // Poll for completion
    const maxWait = 600000; // 10 minutes
    const startTime = Date.now();

    while (Date.now() - startTime < maxWait) {
      const status = await this.checkPublishStatus(publishId);

      if (status.status === "PUBLISH_COMPLETE") {
        return { postId: status.publiclyAvailablePostId?.[0] || publishId };
      }

      if (status.status === "FAILED") {
        throw new Error(`TikTok publish failed: ${status.failReason}`);
      }

      await new Promise((resolve) => setTimeout(resolve, 10000));
    }

    throw new Error("TikTok publish timed out");
  }
}
```

---

## 7. Environment Variables Reference

```env
# ===========================================
# AI Services
# ===========================================

# fal.ai (Flux)
FAL_KEY=fal_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# OpenAI
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# ElevenLabs
ELEVENLABS_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# HeyGen
HEYGEN_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Kling AI
KLING_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# ===========================================
# Storage (Cloudflare R2)
# ===========================================

CF_ACCOUNT_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
R2_ACCESS_KEY_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
R2_SECRET_ACCESS_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
R2_BUCKET_NAME=ai-influencer-media
R2_PUBLIC_URL=https://media.yourdomain.com

# ===========================================
# Database
# ===========================================

DATABASE_URL=postgresql://user:password@host:5432/dbname
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_ANON_KEY=eyJxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
SUPABASE_SERVICE_ROLE_KEY=eyJxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# ===========================================
# Redis
# ===========================================

REDIS_URL=redis://default:xxxxx@xxxxx.upstash.io:6379
UPSTASH_REDIS_REST_URL=https://xxxxx.upstash.io
UPSTASH_REDIS_REST_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# ===========================================
# Social Media
# ===========================================

# Instagram (Facebook Graph API)
INSTAGRAM_APP_ID=xxxxxxxxxxxxxxxx
INSTAGRAM_APP_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# TikTok
TIKTOK_CLIENT_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TIKTOK_CLIENT_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Twitter/X
TWITTER_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWITTER_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWITTER_BEARER_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# ===========================================
# Application
# ===========================================

NODE_ENV=production
API_URL=https://api.yourdomain.com
WEB_URL=https://app.yourdomain.com
JWT_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
ENCRYPTION_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

---

## 8. Rate Limiting Strategy

```typescript
// packages/api/src/services/rate-limiter.ts
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_REST_URL!,
  token: process.env.UPSTASH_REDIS_REST_TOKEN!,
});

// Different rate limiters for different operations
export const rateLimiters = {
  // API requests per user
  api: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(100, "1 m"), // 100 req/min
    analytics: true,
    prefix: "ratelimit:api",
  }),

  // AI generation requests (more expensive)
  aiGeneration: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(20, "1 m"), // 20 req/min
    analytics: true,
    prefix: "ratelimit:ai",
  }),

  // Social media posting
  socialPost: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(10, "1 h"), // 10 posts/hour
    analytics: true,
    prefix: "ratelimit:social",
  }),

  // Workflow executions
  workflowExecution: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(50, "1 h"), // 50 executions/hour
    analytics: true,
    prefix: "ratelimit:workflow",
  }),
};

// Usage in middleware
export async function checkRateLimit(
  type: keyof typeof rateLimiters,
  identifier: string
): Promise<{ success: boolean; remaining: number; reset: number }> {
  const { success, remaining, reset } = await rateLimiters[type].limit(identifier);
  return { success, remaining, reset };
}
```

---

*Documento: API Integrations*
*Versión: 1.0.0*
*Fecha: 2025-01-19*

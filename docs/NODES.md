# AI Influencer Platform - Node Definitions

## Overview

Este documento describe todas las definiciones de nodos disponibles en la plataforma. Cada nodo representa una unidad funcional que puede conectarse con otros nodos para crear workflows de generación de contenido.

---

## 1. Input Nodes (Nodos de Entrada)

### 1.1 TextPrompt

Permite al usuario ingresar texto que será utilizado como prompt o entrada para otros nodos.

```typescript
interface TextPromptNode {
  id: string;
  type: 'TextPrompt';
  data: {
    label: string;
    placeholder?: string;
    defaultValue?: string;
    multiline?: boolean;
    maxLength?: number;
    required?: boolean;
    variables?: boolean; // Allow {{variable}} syntax
  };
  inputs: never[];
  outputs: [
    { id: 'text', type: 'string', label: 'Text Output' }
  ];
}
```

**Ejemplo de uso:**
```json
{
  "id": "prompt_1",
  "type": "TextPrompt",
  "data": {
    "label": "Descripción del post",
    "placeholder": "Describe qué tipo de imagen quieres generar...",
    "multiline": true,
    "maxLength": 2000
  }
}
```

---

### 1.2 ImageUpload

Permite subir una imagen que servirá como referencia o input para procesamiento.

```typescript
interface ImageUploadNode {
  id: string;
  type: 'ImageUpload';
  data: {
    label: string;
    acceptedFormats?: string[]; // ['jpg', 'png', 'webp']
    maxSizeMB?: number;
    aspectRatio?: string; // '1:1', '16:9', etc.
    multiple?: boolean;
  };
  inputs: never[];
  outputs: [
    { id: 'image', type: 'image_url', label: 'Image URL' },
    { id: 'metadata', type: 'object', label: 'Image Metadata' }
  ];
}
```

---

### 1.3 CharacterSelector

Permite seleccionar un personaje/influencer existente del sistema.

```typescript
interface CharacterSelectorNode {
  id: string;
  type: 'CharacterSelector';
  data: {
    label: string;
    characterId?: string; // Pre-selected character
    allowCreate?: boolean;
  };
  inputs: never[];
  outputs: [
    { id: 'character', type: 'character', label: 'Character Data' },
    { id: 'referenceImages', type: 'image_url[]', label: 'Reference Images' },
    { id: 'persona', type: 'object', label: 'Persona Config' },
    { id: 'voiceConfig', type: 'object', label: 'Voice Config' }
  ];
}
```

---

### 1.4 VariableInput

Define una variable que puede ser proporcionada al ejecutar el workflow.

```typescript
interface VariableInputNode {
  id: string;
  type: 'VariableInput';
  data: {
    variableName: string;
    variableType: 'string' | 'number' | 'boolean' | 'date' | 'select';
    label: string;
    description?: string;
    required?: boolean;
    defaultValue?: any;
    options?: { label: string; value: string }[]; // For select type
    validation?: {
      min?: number;
      max?: number;
      pattern?: string;
    };
  };
  inputs: never[];
  outputs: [
    { id: 'value', type: 'any', label: 'Variable Value' }
  ];
}
```

---

## 2. AI Generation Nodes (Nodos de Generación IA)

### 2.1 GenerateImage

Genera imágenes usando modelos de IA (Flux, DALL-E, etc.).

```typescript
interface GenerateImageNode {
  id: string;
  type: 'GenerateImage';
  data: {
    provider: 'flux-pro' | 'flux-schnell' | 'dalle-3' | 'sdxl';
    config: {
      // Common
      prompt?: string;
      negativePrompt?: string;
      aspectRatio?: '1:1' | '16:9' | '9:16' | '4:3' | '3:4';
      width?: number;
      height?: number;
      seed?: number;
      numImages?: number;

      // Flux specific
      numInferenceSteps?: number; // 1-50
      guidanceScale?: number; // 1-20

      // Character consistency
      characterReference?: boolean;
      characterStrength?: number; // 0-1

      // Style
      stylePreset?: string;
    };
  };
  inputs: [
    { id: 'prompt', type: 'string', label: 'Prompt', required: true },
    { id: 'negativePrompt', type: 'string', label: 'Negative Prompt' },
    { id: 'referenceImage', type: 'image_url', label: 'Reference Image' },
    { id: 'characterRef', type: 'image_url[]', label: 'Character Reference' }
  ];
  outputs: [
    { id: 'image', type: 'image_url', label: 'Generated Image' },
    { id: 'images', type: 'image_url[]', label: 'All Generated Images' },
    { id: 'metadata', type: 'object', label: 'Generation Metadata' }
  ];
}
```

**Configuración por proveedor:**

| Proveedor | Modelo | Velocidad | Calidad | Costo |
|-----------|--------|-----------|---------|-------|
| flux-pro | FLUX.1-Pro | Medio | Alta | $0.05/img |
| flux-schnell | FLUX.1-Schnell | Rápido | Media | $0.003/img |
| dalle-3 | DALL-E 3 | Medio | Alta | $0.04-0.08/img |
| sdxl | Stable Diffusion XL | Medio | Media-Alta | $0.01/img |

---

### 2.2 GenerateVideo

Genera videos a partir de imágenes o prompts usando IA.

```typescript
interface GenerateVideoNode {
  id: string;
  type: 'GenerateVideo';
  data: {
    provider: 'kling' | 'runway' | 'heygen' | 'pika';
    config: {
      // Common
      duration?: number; // seconds (5, 10)
      fps?: number;
      aspectRatio?: '16:9' | '9:16' | '1:1';

      // Motion config
      motionPrompt?: string;
      motionStrength?: number; // 0-1
      cameraMotion?: 'none' | 'pan_left' | 'pan_right' | 'zoom_in' | 'zoom_out';

      // Kling specific
      mode?: 'standard' | 'pro';

      // Runway specific
      motionBrush?: object;
    };
  };
  inputs: [
    { id: 'image', type: 'image_url', label: 'Source Image', required: true },
    { id: 'prompt', type: 'string', label: 'Motion Prompt' },
    { id: 'endImage', type: 'image_url', label: 'End Frame (interpolation)' }
  ];
  outputs: [
    { id: 'video', type: 'video_url', label: 'Generated Video' },
    { id: 'thumbnail', type: 'image_url', label: 'Video Thumbnail' },
    { id: 'metadata', type: 'object', label: 'Video Metadata' }
  ];
}
```

---

### 2.3 GenerateAvatarVideo

Genera videos de avatares que hablan con lip-sync.

```typescript
interface GenerateAvatarVideoNode {
  id: string;
  type: 'GenerateAvatarVideo';
  data: {
    provider: 'heygen' | 'synthesia' | 'd-id';
    config: {
      // Avatar config
      avatarType: 'photo' | 'preset' | 'custom';
      avatarId?: string;

      // Video config
      aspectRatio?: '16:9' | '9:16' | '1:1';
      resolution?: '720p' | '1080p' | '4k';
      background?: 'transparent' | 'blur' | 'custom';
      backgroundImage?: string;

      // Voice config
      voiceProvider?: 'heygen' | 'elevenlabs' | 'azure';
      voiceId?: string;
      language?: string;
      speed?: number; // 0.5-2.0
      pitch?: number; // 0.5-2.0

      // Expression
      expressionStrength?: number;
      headMovement?: boolean;
      eyeContact?: boolean;
    };
  };
  inputs: [
    { id: 'avatarImage', type: 'image_url', label: 'Avatar Photo' },
    { id: 'script', type: 'string', label: 'Script Text', required: true },
    { id: 'audioFile', type: 'audio_url', label: 'Custom Audio' }
  ];
  outputs: [
    { id: 'video', type: 'video_url', label: 'Avatar Video' },
    { id: 'audioTrack', type: 'audio_url', label: 'Audio Track' },
    { id: 'subtitles', type: 'string', label: 'SRT Subtitles' }
  ];
}
```

---

### 2.4 GenerateVoice

Genera audio de voz a partir de texto usando TTS.

```typescript
interface GenerateVoiceNode {
  id: string;
  type: 'GenerateVoice';
  data: {
    provider: 'elevenlabs' | 'openai-tts' | 'azure-speech';
    config: {
      // Voice selection
      voiceId?: string;
      voiceName?: string;

      // ElevenLabs specific
      modelId?: 'eleven_multilingual_v2' | 'eleven_turbo_v2';
      stability?: number; // 0-1
      similarityBoost?: number; // 0-1
      style?: number; // 0-1
      useSpeakerBoost?: boolean;

      // OpenAI specific
      model?: 'tts-1' | 'tts-1-hd';
      voice?: 'alloy' | 'echo' | 'fable' | 'onyx' | 'nova' | 'shimmer';

      // Common
      speed?: number; // 0.25-4.0
      outputFormat?: 'mp3' | 'wav' | 'ogg';
    };
  };
  inputs: [
    { id: 'text', type: 'string', label: 'Text to Speak', required: true },
    { id: 'voiceClone', type: 'audio_url', label: 'Voice Clone Sample' }
  ];
  outputs: [
    { id: 'audio', type: 'audio_url', label: 'Generated Audio' },
    { id: 'duration', type: 'number', label: 'Duration (seconds)' }
  ];
}
```

---

### 2.5 GenerateScript

Genera guiones/scripts usando LLMs.

```typescript
interface GenerateScriptNode {
  id: string;
  type: 'GenerateScript';
  data: {
    provider: 'openai' | 'anthropic' | 'groq';
    config: {
      model?: string; // 'gpt-4', 'claude-3-sonnet', etc.

      // Content config
      contentType: 'social_post' | 'video_script' | 'story' | 'caption' | 'hook';
      tone?: 'professional' | 'casual' | 'friendly' | 'humorous' | 'inspirational';
      length?: 'short' | 'medium' | 'long';
      language?: string;

      // Advanced
      temperature?: number; // 0-2
      maxTokens?: number;

      // Character context
      usePersona?: boolean;
    };
  };
  inputs: [
    { id: 'topic', type: 'string', label: 'Topic/Theme', required: true },
    { id: 'context', type: 'string', label: 'Additional Context' },
    { id: 'persona', type: 'object', label: 'Character Persona' },
    { id: 'examples', type: 'string[]', label: 'Example Scripts' }
  ];
  outputs: [
    { id: 'script', type: 'string', label: 'Generated Script' },
    { id: 'hashtags', type: 'string[]', label: 'Suggested Hashtags' },
    { id: 'hooks', type: 'string[]', label: 'Alternative Hooks' }
  ];
}
```

---

### 2.6 AnalyzeImage

Analiza una imagen usando visión por IA.

```typescript
interface AnalyzeImageNode {
  id: string;
  type: 'AnalyzeImage';
  data: {
    provider: 'openai-vision' | 'anthropic-vision' | 'google-vision';
    config: {
      analysisType: 'describe' | 'extract_text' | 'detect_objects' | 'analyze_style' | 'custom';
      customPrompt?: string;
      outputFormat?: 'text' | 'json' | 'structured';
    };
  };
  inputs: [
    { id: 'image', type: 'image_url', label: 'Image to Analyze', required: true },
    { id: 'prompt', type: 'string', label: 'Analysis Prompt' }
  ];
  outputs: [
    { id: 'analysis', type: 'string', label: 'Analysis Result' },
    { id: 'structured', type: 'object', label: 'Structured Data' }
  ];
}
```

---

## 3. Processing Nodes (Nodos de Procesamiento)

### 3.1 ImageResize

Redimensiona imágenes a diferentes tamaños/formatos.

```typescript
interface ImageResizeNode {
  id: string;
  type: 'ImageResize';
  data: {
    config: {
      mode: 'exact' | 'fit' | 'fill' | 'cover';
      width?: number;
      height?: number;
      aspectRatio?: string;
      quality?: number; // 1-100
      format?: 'jpg' | 'png' | 'webp';
      upscale?: boolean;
    };
  };
  inputs: [
    { id: 'image', type: 'image_url', label: 'Input Image', required: true }
  ];
  outputs: [
    { id: 'image', type: 'image_url', label: 'Resized Image' }
  ];
}
```

---

### 3.2 RemoveBackground

Elimina el fondo de una imagen.

```typescript
interface RemoveBackgroundNode {
  id: string;
  type: 'RemoveBackground';
  data: {
    provider: 'remove-bg' | 'photoroom' | 'local';
    config: {
      outputFormat?: 'png' | 'webp';
      addShadow?: boolean;
      refineMask?: boolean;
    };
  };
  inputs: [
    { id: 'image', type: 'image_url', label: 'Input Image', required: true }
  ];
  outputs: [
    { id: 'image', type: 'image_url', label: 'Transparent Image' },
    { id: 'mask', type: 'image_url', label: 'Mask Image' }
  ];
}
```

---

### 3.3 ImageComposite

Combina múltiples imágenes en una composición.

```typescript
interface ImageCompositeNode {
  id: string;
  type: 'ImageComposite';
  data: {
    config: {
      layout: 'overlay' | 'side_by_side' | 'grid' | 'custom';
      canvasWidth?: number;
      canvasHeight?: number;
      backgroundColor?: string;
      layers?: {
        position: { x: number; y: number };
        size?: { width: number; height: number };
        opacity?: number;
        blendMode?: string;
      }[];
    };
  };
  inputs: [
    { id: 'background', type: 'image_url', label: 'Background Image' },
    { id: 'foreground', type: 'image_url', label: 'Foreground Image' },
    { id: 'images', type: 'image_url[]', label: 'Multiple Images' }
  ];
  outputs: [
    { id: 'composite', type: 'image_url', label: 'Composite Image' }
  ];
}
```

---

### 3.4 AddTextOverlay

Añade texto sobre una imagen o video.

```typescript
interface AddTextOverlayNode {
  id: string;
  type: 'AddTextOverlay';
  data: {
    config: {
      text?: string;
      position: 'top' | 'center' | 'bottom' | 'custom';
      customPosition?: { x: number; y: number };

      // Typography
      fontFamily?: string;
      fontSize?: number;
      fontWeight?: 'normal' | 'bold';
      fontColor?: string;

      // Effects
      backgroundColor?: string;
      backgroundPadding?: number;
      shadow?: boolean;
      outline?: boolean;
      outlineColor?: string;

      // Animation (for video)
      animation?: 'none' | 'fade_in' | 'slide_up' | 'typewriter';
    };
  };
  inputs: [
    { id: 'media', type: 'image_url | video_url', label: 'Input Media', required: true },
    { id: 'text', type: 'string', label: 'Text Content', required: true }
  ];
  outputs: [
    { id: 'media', type: 'image_url | video_url', label: 'Output Media' }
  ];
}
```

---

### 3.5 VideoTrim

Corta un segmento de video.

```typescript
interface VideoTrimNode {
  id: string;
  type: 'VideoTrim';
  data: {
    config: {
      startTime?: number; // seconds
      endTime?: number;
      duration?: number;
      fadeIn?: number;
      fadeOut?: number;
    };
  };
  inputs: [
    { id: 'video', type: 'video_url', label: 'Input Video', required: true },
    { id: 'startTime', type: 'number', label: 'Start Time (s)' },
    { id: 'endTime', type: 'number', label: 'End Time (s)' }
  ];
  outputs: [
    { id: 'video', type: 'video_url', label: 'Trimmed Video' }
  ];
}
```

---

### 3.6 AddSubtitles

Añade subtítulos a un video.

```typescript
interface AddSubtitlesNode {
  id: string;
  type: 'AddSubtitles';
  data: {
    config: {
      style: 'default' | 'tiktok' | 'instagram' | 'youtube' | 'custom';
      position: 'top' | 'center' | 'bottom';

      // Typography
      fontFamily?: string;
      fontSize?: number;
      fontColor?: string;
      backgroundColor?: string;

      // Options
      wordHighlight?: boolean;
      highlightColor?: string;
      maxWordsPerLine?: number;
    };
  };
  inputs: [
    { id: 'video', type: 'video_url', label: 'Input Video', required: true },
    { id: 'subtitles', type: 'string', label: 'SRT/Text Subtitles' },
    { id: 'audioForTranscription', type: 'audio_url', label: 'Audio for Auto-Transcription' }
  ];
  outputs: [
    { id: 'video', type: 'video_url', label: 'Subtitled Video' },
    { id: 'srt', type: 'string', label: 'SRT File Content' }
  ];
}
```

---

## 4. Logic Nodes (Nodos de Lógica)

### 4.1 Conditional

Ejecuta diferentes ramas basado en condiciones.

```typescript
interface ConditionalNode {
  id: string;
  type: 'Conditional';
  data: {
    config: {
      conditions: {
        field: string;
        operator: 'equals' | 'not_equals' | 'contains' | 'greater_than' | 'less_than' | 'is_empty' | 'is_not_empty';
        value?: any;
      }[];
      logic: 'and' | 'or';
    };
  };
  inputs: [
    { id: 'input', type: 'any', label: 'Input Value', required: true }
  ];
  outputs: [
    { id: 'true', type: 'any', label: 'If True' },
    { id: 'false', type: 'any', label: 'If False' }
  ];
}
```

---

### 4.2 Loop

Itera sobre una lista de items.

```typescript
interface LoopNode {
  id: string;
  type: 'Loop';
  data: {
    config: {
      maxIterations?: number;
      batchSize?: number;
      parallelExecution?: boolean;
    };
  };
  inputs: [
    { id: 'items', type: 'any[]', label: 'Items to Loop', required: true }
  ];
  outputs: [
    { id: 'item', type: 'any', label: 'Current Item' },
    { id: 'index', type: 'number', label: 'Current Index' },
    { id: 'results', type: 'any[]', label: 'All Results' }
  ];
}
```

---

### 4.3 Merge

Combina múltiples inputs en uno.

```typescript
interface MergeNode {
  id: string;
  type: 'Merge';
  data: {
    config: {
      mode: 'array' | 'object' | 'concatenate';
      keys?: string[]; // For object mode
    };
  };
  inputs: [
    { id: 'input1', type: 'any', label: 'Input 1' },
    { id: 'input2', type: 'any', label: 'Input 2' },
    { id: 'input3', type: 'any', label: 'Input 3' },
    { id: 'input4', type: 'any', label: 'Input 4' }
  ];
  outputs: [
    { id: 'merged', type: 'any', label: 'Merged Output' }
  ];
}
```

---

### 4.4 Delay

Añade un retraso en la ejecución.

```typescript
interface DelayNode {
  id: string;
  type: 'Delay';
  data: {
    config: {
      duration: number; // milliseconds
      unit?: 'ms' | 's' | 'm' | 'h';
    };
  };
  inputs: [
    { id: 'trigger', type: 'any', label: 'Trigger Input', required: true }
  ];
  outputs: [
    { id: 'output', type: 'any', label: 'Delayed Output' }
  ];
}
```

---

### 4.5 RandomSelector

Selecciona aleatoriamente entre opciones.

```typescript
interface RandomSelectorNode {
  id: string;
  type: 'RandomSelector';
  data: {
    config: {
      mode: 'single' | 'multiple';
      count?: number; // For multiple mode
      weights?: number[]; // Weighted random
      seed?: number;
    };
  };
  inputs: [
    { id: 'options', type: 'any[]', label: 'Options Array', required: true }
  ];
  outputs: [
    { id: 'selected', type: 'any', label: 'Selected Item' },
    { id: 'selectedMultiple', type: 'any[]', label: 'Selected Items' }
  ];
}
```

---

### 4.6 Transform

Transforma datos usando expresiones o código.

```typescript
interface TransformNode {
  id: string;
  type: 'Transform';
  data: {
    config: {
      mode: 'expression' | 'template' | 'javascript';
      expression?: string; // JSONPath or similar
      template?: string; // Handlebars template
      code?: string; // JavaScript function
    };
  };
  inputs: [
    { id: 'data', type: 'any', label: 'Input Data', required: true }
  ];
  outputs: [
    { id: 'result', type: 'any', label: 'Transformed Data' }
  ];
}
```

---

## 5. Output Nodes (Nodos de Salida)

### 5.1 SaveToGallery

Guarda media en la galería del workspace.

```typescript
interface SaveToGalleryNode {
  id: string;
  type: 'SaveToGallery';
  data: {
    config: {
      filename?: string;
      folder?: string;
      tags?: string[];
      linkToCharacter?: boolean;
      overwrite?: boolean;
    };
  };
  inputs: [
    { id: 'media', type: 'image_url | video_url | audio_url', label: 'Media to Save', required: true },
    { id: 'characterId', type: 'string', label: 'Character ID' },
    { id: 'tags', type: 'string[]', label: 'Tags' }
  ];
  outputs: [
    { id: 'mediaId', type: 'string', label: 'Saved Media ID' },
    { id: 'url', type: 'string', label: 'Public URL' }
  ];
}
```

---

### 5.2 PublishInstagram

Publica contenido en Instagram.

```typescript
interface PublishInstagramNode {
  id: string;
  type: 'PublishInstagram';
  data: {
    config: {
      accountId?: string;
      postType: 'feed' | 'story' | 'reel';

      // Caption
      caption?: string;
      hashtags?: string[];
      mentions?: string[];

      // Scheduling
      publishNow?: boolean;
      scheduledTime?: string; // ISO date

      // Carousel
      isCarousel?: boolean;

      // Reel specific
      coverThumbnailTime?: number;
      shareToFeed?: boolean;
    };
  };
  inputs: [
    { id: 'media', type: 'image_url | video_url', label: 'Media Content', required: true },
    { id: 'carouselMedia', type: '(image_url | video_url)[]', label: 'Carousel Media' },
    { id: 'caption', type: 'string', label: 'Caption Text' },
    { id: 'scheduledTime', type: 'datetime', label: 'Schedule Time' }
  ];
  outputs: [
    { id: 'postId', type: 'string', label: 'Instagram Post ID' },
    { id: 'postUrl', type: 'string', label: 'Post URL' },
    { id: 'status', type: 'string', label: 'Publish Status' }
  ];
}
```

---

### 5.3 PublishTikTok

Publica contenido en TikTok.

```typescript
interface PublishTikTokNode {
  id: string;
  type: 'PublishTikTok';
  data: {
    config: {
      accountId?: string;

      // Content
      caption?: string;
      hashtags?: string[];

      // Settings
      privacyLevel?: 'public' | 'friends' | 'private';
      disableComments?: boolean;
      disableDuet?: boolean;
      disableStitch?: boolean;

      // Scheduling
      scheduledTime?: string;
    };
  };
  inputs: [
    { id: 'video', type: 'video_url', label: 'Video Content', required: true },
    { id: 'caption', type: 'string', label: 'Caption' },
    { id: 'coverImage', type: 'image_url', label: 'Cover Image' }
  ];
  outputs: [
    { id: 'videoId', type: 'string', label: 'TikTok Video ID' },
    { id: 'videoUrl', type: 'string', label: 'Video URL' },
    { id: 'status', type: 'string', label: 'Publish Status' }
  ];
}
```

---

### 5.4 PublishTwitter

Publica contenido en X/Twitter.

```typescript
interface PublishTwitterNode {
  id: string;
  type: 'PublishTwitter';
  data: {
    config: {
      accountId?: string;

      // Content
      text?: string;

      // Thread
      isThread?: boolean;

      // Settings
      replySettings?: 'everyone' | 'mentioned' | 'followers';

      // Scheduling
      scheduledTime?: string;
    };
  };
  inputs: [
    { id: 'text', type: 'string', label: 'Tweet Text', required: true },
    { id: 'media', type: '(image_url | video_url)[]', label: 'Media Attachments' },
    { id: 'replyToId', type: 'string', label: 'Reply To Tweet ID' }
  ];
  outputs: [
    { id: 'tweetId', type: 'string', label: 'Tweet ID' },
    { id: 'tweetUrl', type: 'string', label: 'Tweet URL' }
  ];
}
```

---

### 5.5 SendWebhook

Envía datos a un webhook externo.

```typescript
interface SendWebhookNode {
  id: string;
  type: 'SendWebhook';
  data: {
    config: {
      url?: string;
      method?: 'POST' | 'PUT' | 'PATCH';
      headers?: Record<string, string>;
      authentication?: {
        type: 'none' | 'bearer' | 'basic' | 'api_key';
        token?: string;
        username?: string;
        password?: string;
        apiKeyHeader?: string;
        apiKeyValue?: string;
      };
      retries?: number;
      timeout?: number;
    };
  };
  inputs: [
    { id: 'url', type: 'string', label: 'Webhook URL', required: true },
    { id: 'data', type: 'object', label: 'Payload Data', required: true }
  ];
  outputs: [
    { id: 'response', type: 'object', label: 'Response Data' },
    { id: 'statusCode', type: 'number', label: 'Status Code' },
    { id: 'success', type: 'boolean', label: 'Success' }
  ];
}
```

---

### 5.6 DownloadFile

Genera un enlace de descarga para el usuario.

```typescript
interface DownloadFileNode {
  id: string;
  type: 'DownloadFile';
  data: {
    config: {
      filename?: string;
      expiresIn?: number; // hours
      includeMetadata?: boolean;
    };
  };
  inputs: [
    { id: 'file', type: 'image_url | video_url | audio_url', label: 'File to Download', required: true },
    { id: 'filename', type: 'string', label: 'Custom Filename' }
  ];
  outputs: [
    { id: 'downloadUrl', type: 'string', label: 'Download URL' },
    { id: 'expiresAt', type: 'datetime', label: 'Link Expiry' }
  ];
}
```

---

## 6. Character Management Nodes

### 6.1 CreateCharacter

Crea un nuevo personaje/influencer.

```typescript
interface CreateCharacterNode {
  id: string;
  type: 'CreateCharacter';
  data: {
    config: {
      name?: string;
      description?: string;

      // Persona
      persona?: {
        personality?: string;
        tone?: string;
        topics?: string[];
        language?: string;
        ageRange?: string;
        background?: string;
      };

      // Style
      styleConfig?: {
        clothingStyle?: string;
        hairStyle?: string;
        makeupStyle?: string;
        accessories?: string[];
      };
    };
  };
  inputs: [
    { id: 'referenceImages', type: 'image_url[]', label: 'Reference Images', required: true },
    { id: 'name', type: 'string', label: 'Character Name', required: true },
    { id: 'description', type: 'string', label: 'Description' }
  ];
  outputs: [
    { id: 'characterId', type: 'string', label: 'Character ID' },
    { id: 'character', type: 'character', label: 'Character Object' }
  ];
}
```

---

### 6.2 GenerateCharacterPose

Genera una pose específica del personaje.

```typescript
interface GenerateCharacterPoseNode {
  id: string;
  type: 'GenerateCharacterPose';
  data: {
    config: {
      poseType?: 'portrait' | 'half_body' | 'full_body' | 'action' | 'custom';
      poseDescription?: string;
      expression?: 'neutral' | 'happy' | 'serious' | 'surprised' | 'thoughtful';
      cameraAngle?: 'front' | 'side' | 'three_quarter' | 'from_above' | 'from_below';
      lighting?: string;
    };
  };
  inputs: [
    { id: 'character', type: 'character', label: 'Character', required: true },
    { id: 'posePrompt', type: 'string', label: 'Pose Description' },
    { id: 'backgroundPrompt', type: 'string', label: 'Background' }
  ];
  outputs: [
    { id: 'image', type: 'image_url', label: 'Generated Pose' }
  ];
}
```

---

### 6.3 ChangeOutfit

Cambia el outfit del personaje manteniendo la identidad.

```typescript
interface ChangeOutfitNode {
  id: string;
  type: 'ChangeOutfit';
  data: {
    config: {
      outfitCategory?: 'casual' | 'formal' | 'athletic' | 'swimwear' | 'custom';
      preserveFace?: boolean;
      preserveHair?: boolean;
    };
  };
  inputs: [
    { id: 'characterImage', type: 'image_url', label: 'Character Image', required: true },
    { id: 'outfitPrompt', type: 'string', label: 'Outfit Description', required: true },
    { id: 'outfitReference', type: 'image_url', label: 'Outfit Reference Image' }
  ];
  outputs: [
    { id: 'image', type: 'image_url', label: 'Character with New Outfit' }
  ];
}
```

---

## 7. Node Registry Schema

```typescript
// Definición completa del registro de nodos
interface NodeRegistry {
  [nodeType: string]: {
    type: string;
    category: 'input' | 'ai_generation' | 'processing' | 'logic' | 'output' | 'character';
    label: string;
    description: string;
    icon: string; // Lucide icon name
    color: string; // Hex color for node header

    // Credits cost
    credits: {
      base: number;
      perUnit?: string; // 'per_image', 'per_second', 'per_1k_chars'
      estimate?: (config: any) => number;
    };

    // Schema
    inputs: NodePort[];
    outputs: NodePort[];
    configSchema: ZodSchema;

    // Execution
    executor: (config: any, inputs: any) => Promise<any>;

    // UI
    defaultData: any;
    renderConfig?: (data: any, onChange: (data: any) => void) => ReactNode;
  };
}

interface NodePort {
  id: string;
  type: string;
  label: string;
  required?: boolean;
  multiple?: boolean;
  description?: string;
}
```

---

*Documento: Node Definitions*
*Versión: 1.0.0*
*Fecha: 2025-01-19*

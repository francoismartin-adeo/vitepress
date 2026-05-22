# Use case de generation d'images

```mermaid
---
config:
  theme: 'light'
---
sequenceDiagram
  autonumber
  actor user as User
  participant frontend as Nuxt Frontend
  participant BFF as Nuxt BFF
  participant backend as Nest Backend
  participant queue as BullMQ
  participant imagen as Google Imagen 4.0
  participant GCS as Google Cloud Storage
  participant db as PostgreSQL Database

  user->>frontend: Enter prompt, aspectRatio, imageCount
  user->>frontend: Click "Generate"
  
  frontend->>BFF: POST /api/image-generation/generate<br/>{prompt, aspectRatio, imageCount, sessionId}

  BFF->>backend: POST /image-generation/generate<br/>{userId, sessionId, prompt, generationSettings}
  Note over BFF,backend: generationSettings: {aspectRatio, imageCount,<br/>negativePrompt, personGeneration, storageUri}

  backend->>db: findSessionById(sessionId)
  db-->>backend: Session
  
  backend->>backend: Apply default settings<br/>(aspectRatio: "1:1", imageCount: 4,<br/>imageSize: "2K", negativePrompt)
  
  backend->>backend: Construct storageUri<br/>(gs://bucket/{sessionId}/gen/)
  
  backend->>queue: generateImages({prompt, n, aspectRatio,<br/>storageUri, negativePrompt,<br/>personGeneration, sampleImageSize})
  queue->>imagen: generateImages
  Note over imagen: Model: imagen-4.0-generate-001<br/>Options: {negativePrompt, personGeneration, storageUri}

  imagen->>imagen: Generate images (AI processing)
  imagen->>GCS: Store generated images<br/>(storageUri path)
  GCS-->>imagen: Confirm storage
  imagen-->>queue: Result

  queue-->>backend: {images: [{gcsUri, prompt}],<br/>metrics: {inputTokens, outputTokens, generationTimeMs}}

  loop For each generated image
      backend->>backend: Create image record<br/>{id, sessionId, gcsUri, origin,<br/>prompt, aspectRatio, metadata}
  end

  backend->>db: insertImages(images)
  db-->>backend: Persisted images

  loop For each image
      backend->>GCS: Generate signed URL<br/>(24h expiration)
      GCS-->>backend: signedUrl
  end

  backend-->>BFF: HTTP 201 Created<br/>{success: true, newImages: [...],<br/>metrics: {...}}

  BFF-->>frontend: Generation response

  frontend->>frontend: Update UI with new images
  frontend->>frontend: Display images via signedUrls

  frontend-->>user: Show generated images
```
# Image Categorization

## Description of the feature
The Image Categorization feature enables users to upload images so they are automatically analyzed and categorized using AI-powered analysis.

This feature streamlines the asset management workflow by:

- **Automated Classification**: Leverages Google Vertex AI to automatically categorize images into predefined categories based on the selected universe (Products & Services, Communication, or Brand Identity)
- **Intelligent Metadata Extraction**: Extracts key information including subcategories, main language, identifiable presence detection, and custom metadata fields (characters, actions, rooms, etc.)
- **Batch Processing**: Handles multiple images simultaneously through an asynchronous queue system, processing assets in parallel for optimal performance
- **Quality Validation**: Compares AI-generated categories against filename conventions to detect potential mismatches
External Integration: Automatically uploads categorized assets to downstream systems (DAUS/Media Order Manager) with enriched metadata

This automated approach reduces manual categorization effort, ensures consistency across the asset library, and accelerates the time from upload to asset availability in the DAM system.

## How it works

### Process Overview

The image categorization workflow is divided into 4 distinct phases:

1. **Phase 1 - Upload Assets to Cloud Storage**: Users select and upload image files to Google Cloud Storage. Each file is assigned a unique asset ID, stored with metadata, and marked as ready for processing.

2. **Phase 2 - Trigger Batch Processing**: Once all uploads complete, the frontend initiates batch processing by calling the backend API, which creates a parent job and individual child jobs for each asset in the queue.

3. **Phase 3 - AI Analysis & Categorization**: The queue processes each asset in parallel. Vertex AI analyzes images to extract categories, languages, and metadata. Successfully categorized assets are automatically uploaded to downstream systems (DAUS).

4. **Phase 4 - Polling to Update Interface**: The frontend polls the batch status endpoint to track progress and automatically updates the page when processing completes.

### Sequence Diagram
```mermaid
---
config:
  theme: 'light'
---
sequenceDiagram
  autonumber
  actor user as User
  participant frontend as Frontend<br/>(Nuxt App)
  participant bff as Nuxt BFF
  participant gcs_dameo as Google Cloud Storage (Dameo)
  participant backend as Backend API<br/>(NestJS)
  participant queue as BullMQ
  participant db as PostGreSQL
  participant vertex as Vertex AI
  participant daus as DAUS

  Note over user,db: Phase 1: Upload Assets to Cloud Storage
  user->>user: Select one or more<br>files to upload
  user->>frontend: Click "Upload"
  loop for image of images
    frontend->>bff: POST /api/uploads/getUploadUrl<br/>{fileName, mimeType, batchId, universe}
    bff->>bff: Create assetCategorizationHistory<br/>if new batch
    bff->>db: Insert asset record<br/>Insert assetCategorization record
    db-->>bff: response
    frontend->>gcs_dameo: Upload file to signed URL
    gcs_dameo-->>frontend: Upload complete
    frontend->>bff: POST /api/uploads/finalize<br/>{assetId}
    bff->>gcs_dameo: Make file public<br/>Set metadata
    gcs_dameo-->>bff: File public
    bff->>db: Update asset.uploadStatus = 'complete'<br/>Set publicUrl & previewUrl
    db-->>bff: response
    bff-->>frontend: {success: true, publicUrl, previewUrl}
  end
  frontend-->>user: Upload complete notification

  Note over frontend,queue: Phase 2: Trigger Batch Processing
  frontend->>bff: POST /api/uploads/process<br/>{batchId}
  bff->>backend: POST /asset-analysis/batches/{batchId}/process
  backend->>db: findBatchById(batchId)
  db-->>backend: {batch, assetCategorizations[], user}
  backend->>backend: Verify all assets uploaded<br/>(uploadStatus === 'complete')
  backend->>queue: addBatchAnalysisFlow(batchData, assets[])
  backend->>queue: Create parent job:<br/>'analyze-batch-parent'
  backend->>queue: Create child jobs:<br/>'analyze-asset' for each asset
  queue-->>backend: {jobId}
  backend-->>bff: {jobId}
  bff-->>frontend: {jobId, message}
  frontend-->>user: Redirect to /upload/reports/{batchId}


  Note over queue,db: Phase 3: AI Analysis & Categorization
  queue->>queue: Process parent job
  queue->>db: updateBatchStatus(batchId, 'Processing')
  db-->>queue: Status updated

  par Process Each Asset (parallel)
    queue->>queue: Process child job (asset 1)
    queue->>db: findBatchById(batchId)
    db-->>queue: {batch data with asset}
    queue->>vertex: analyzeImageCategory(imageUrl, universe)
    Note over vertex: AI generates structured JSON with:<br/>- category<br/>- subCategories[]<br/>- hasIdentifiablePresence<br/>- mainLanguage<br/>- metadata
    vertex-->>queue: ImageAnalysisResult[]
    queue->>queue: Extract category from<br/>filename validation
    queue->>db: updateAssetCategorization(<br/>assetId, batchId, {status, category,<br/>subCategories, hasIdentifiablePresence,<br/>mainLanguage, metadata, hasCategoryMismatch})
    db-->>queue: Updated

    alt Analysis Success & Not Yet Uploaded
      queue-)daus: uploadAssets([{asset, category,<br/>subCategories, userEmail,<br/>businessUnit, universe, metadata}])
      daus-->>queue: response
      queue->>db: updateAssetCategorization(<br/>assetId, batchId, {isUploaded: true})
      db-->>queue: Updated
    else Analysis Failed
      queue->>db: updateAssetCategorization(<br/>assetId, batchId,<br/>{status: 'Error', error: message})
      db-->>queue: Updated
    end
    queue-->>backend: {success: true, assetId}
  and Process Asset N
    Note over queue,db: Same process for asset N...
  end

  Note over frontend,backend: Phase 4: Polling to update interface
  loop Poll reports status endpoint
    frontend->>bff: GET /api/reports/{batchId}
    bff->>db: findStatusById
    db-->>bff: response
    bff-->>frontend: currentStatus

    alt currentStatus = "completed"
      break truc
        frontend-->>user: Redirects to Report page
      end
    end
  end
 ```
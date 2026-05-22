# 🛢️ Schéma de base de données - AICS

## 🎯 Objectif

Ce document présente la structure de la base de données de l'AICS (AI Content Studio), les principaux domaines fonctionnels couverts et les relations entre entités.

## 🧭 Vue d'ensemble

Le schéma est organisé autour de 5 blocs majeurs :

- Gestion des utilisateurs et authentification
- Génération d'images
- Transcription et sous-titrage
- Catégorisation des assets
- Support technique (mails, métriques batch, vérification)

## 🗺️ Diagramme du schéma

[🔎 Voir le schéma en taille réelle](./schema.png)

[![Schema BDD AICS (cliquer pour agrandir)](./schema.png)](./schema.png)

## 🧱 Domaines et tables principales

### 👤 Identité et sécurité

- `user` : profil utilisateur, statut, rôle, informations de conformité.
- `session` : sessions actives, token, expiration, IP, user-agent.
- `account` : comptes liés à un provider externe (tokens OAuth).
- `verification` : codes/valeurs de validation avec expiration.

Relations principales :

- `session.userId` -> `user.id`
- `account.userId` -> `user.id`

### 🖼️ Génération d'images

- `imageGenerationFolder` : arborescence de dossiers utilisateur (avec `parentId`).
- `imageGenerationSession` : sessions de génération d'images.
- `imageGenerationImage` : images générées et métadonnées d'exécution (prompt, settings, timings, tokens).

Relations principales :

- `imageGenerationFolder.userId` -> `user.id`
- `imageGenerationSession.userId` -> `user.id`
- `imageGenerationSession.folderId` -> `imageGenerationFolder.id`
- `imageGenerationImage.userId` -> `user.id`
- `imageGenerationImage.sessionId` -> `imageGenerationSession.id`

### 🎙️ Transcription et sous-titrage

- `transcription` : transcription brute par vidéo, langue, provider et statut.
- `transcription_log` : journal des actions sur les transcriptions.
- `transcriptGeneration` : génération de propositions de transcript.
- `transcriptProposal` : propositions de transcript par langue avec score de confiance.
- `subtitle` : sous-titres générés et état de traitement.
- `subtitleLog` : journal des actions sur les sous-titres.

Relations principales :

- `transcription_log.userId` -> `user.id`
- `transcription_log.transcriptionId` -> `transcription.id`
- `transcription_log.transcriptGenerationId` -> `transcriptGeneration.id`
- `transcriptProposal.generationId` -> `transcriptGeneration.id`
- `subtitleLog.userId` -> `user.id`
- `subtitleLog.subtitleId` -> `subtitle.id`

### 🏷️ Assets et catégorisation

- `asset` : référentiel des assets (URL publique, statut d'upload, type MIME).
- `assetCategorizationHistory` : exécutions de catégorisation et état global.
- `assetCategorization` : résultat de catégorisation par asset (catégorie, sous-catégories, validité, métadonnées).

Relations principales :

- `asset.userId` -> `user.id`
- `assetCategorizationHistory.userId` -> `user.id`
- `assetCategorization.historyId` -> `assetCategorizationHistory.id`
- `assetCategorization.assetId` -> `asset.id`

### 🛠️ Support et exploitation

- `batchProcessingMetrics` : métriques d'usage/coûts IA par batch (tokens, temps).
- `mailTemplate` : templates d'emails applicatifs.

## 📏 Conventions observées

- Clés primaires majoritairement en `uuid` (certaines tables en `serial`).
- Traçabilité temporelle standard avec `createdAt` et `updatedAt`.
- Statuts métier stockés dans des colonnes textuelles (`status`, `error`, `origin`, etc.).
- Champs JSON/JSONB utilisés pour les structures dynamiques (`generationSettings`, `metadata`, `subtitle`).

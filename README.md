# Photography Portfolio

A production-grade photography portfolio with a custom media delivery pipeline. Built with Next.js and TypeScript on the frontend, a standalone Go HTTP server on the backend, and a GCS + Cloudflare CDN infrastructure for globally distributed image serving.

**Live:** [photos.henrimaronen.com](https://photos.henrimaronen.com)

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
  - [Image Delivery Pipeline](#image-delivery-pipeline)
  - [GCS Bucket Structure](#gcs-bucket-structure)
  - [Image Request Flow](#image-request-flow)
  - [Performance Optimizations](#performance-optimizations)
  - [Dual-Backend Design](#dual-backend-design)
- [Features](#features)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running Locally](#running-locally)
- [Available Scripts](#available-scripts)
- [Deployment](#deployment)
  - [Frontend (Vercel)](#frontend-vercel)
  - [Backend (Docker)](#backend-docker)
- [Security](#security)

---

## Overview

The core challenge was delivering high-resolution photography at scale without sacrificing load time. The solution is a GCS-backed image pipeline with pre-generated WebP thumbnails, immutable CDN caching, and BlurHash placeholders for instant perceived performance. All of these are orchestrated through Go API server and a Next.js frontend with hover-based prefetching of full-resolution images before the user clicks.

---

## Tech Stack

### Frontend

| Technology | Role |
|---|---|
| **Next.js** | App Router, server components, image optimization |
| **React** | UI library |
| **TypeScript** (strict) | Full type safety |
| **Tailwind CSS** + **shadcn/ui** | Styling and component primitives |
| **Framer Motion** | Page and gallery animations |
| **TanStack Query** | Server state management and caching |
| **Zustand** | Music player global state |

### Backend

| Technology | Role |
|---|---|
| **Go** | Standalone HTTP API server, Docker-deployable |

### Infrastructure

| Service | Role |
|---|---|
| **Google Cloud Storage** | Image hosting under `portfolio/` prefix |
| **Cloudflare CDN** | Global edge caching via Cloudflare Worker proxy |
| **Vercel** | Frontend deployment and CI/CD |
| **Mailchimp** | Prints waiting list email subscriptions |

---

## Architecture

### Image Delivery Pipeline

Images are stored as originals in GCS. A one-time backfill script (and subsequent per-upload runs) generates 1200px WebP thumbnails and computes BlurHash strings for each photo. Thumbnails are what the grid loads, full-res originals are only fetched when a user opens the lightbox dialog.

### Image Request Flow

```
Browser (grid view)    →  cdn.henrimaronen.com/portfolio/thumbnails/.../photo.webp
Browser (lightbox)     →  cdn.henrimaronen.com/portfolio/.../photo.jpg
cdn.henrimaronen.com   →  Cloudflare Worker  →  storage.googleapis.com  (on cache miss)
```

### Performance Optimizations

| Optimization | Implementation |
|---|---|
| WebP thumbnails | Pre-generated at 1200px; served in grid instead of full-res originals |
| CDN edge caching | Cloudflare serves from nodes closest to the user |
| BlurHash placeholders | 32×32 PNG data URL decoded server-side, shown instantly on load |
| Hover preload | `<link rel="prefetch">` injected on card hover — full-res ready before click |
| `priority` on dialog image | Disables lazy loading for the active lightbox image |
| `Cache-Control: immutable` | Browser skips conditional requests on repeat visits |
| 1-hour API cache | GCS listing cached via `unstable_cache` (Next.js) and `sync.RWMutex` (Go) |

---

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm
- Go 1.22+ _(backend development only)_
- Google Cloud project with Storage API enabled

### Installation

```bash
git clone <repository-url>
cd photography-portfolio
pnpm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
# Google Cloud
GOOGLE_CLOUD_PROJECT_ID=your-project-id
GCS_BUCKET_NAME=your-bucket-name
GCP_CREDENTIALS='{"type":"service_account",...}'   # single-quoted JSON string

# CDN
CDN_BASE_URL=https://cdn.henrimaronen.com

# Rate Limiting
UPSTASH_REDIS_REST_URL=your-redis-url
UPSTASH_REDIS_REST_TOKEN=your-redis-token

# Mailchimp
MAILCHIMP_API_KEY=your-api-key
MAILCHIMP_SERVER_PREFIX=us1
MAILCHIMP_AUDIENCE_ID=your-audience-id

# Backend — optional; if unset, Next.js API routes are used
NEXT_PUBLIC_API_URL=http://localhost:8080
```

> **Note:** `GCP_CREDENTIALS` must be wrapped in single quotes in the `.env` file because the JSON value contains double quotes.

### Running Locally

```bash
pnpm dev              # Next.js dev server on port 3000 (Turbopack)
pnpm dev:backend      # Go API server on port 8080
```
---

## Available Scripts

```bash
pnpm dev              # Start Next.js dev server (Turbopack)
pnpm dev:backend      # Run Go backend
pnpm build            # Production build
pnpm lint             # ESLint
pnpm format           # Prettier
pnpm thumbnails       # Generate WebP thumbnails + BlurHash for new photos in GCS
pnpm cache-headers    # Set Cache-Control: immutable on all GCS objects
pnpm depl             # Deploy to Vercel production
```

> Both `thumbnails` and `cache-headers` scripts are idempotent, meaning they skip files that are already processed and are safe to re-run.

---

## Deployment

### Frontend (Vercel)

1. Connect the repository to Vercel
2. Add all environment variables in the Vercel dashboard (including `CDN_BASE_URL`)
3. Deploy — Vercel handles builds and CDN distribution automatically

### Backend (Docker)

The Go server uses a multi-stage Docker build for a minimal production image:

```bash
docker build -t portfolio-backend ./backend
docker run -p 8080:8080 --env-file .env portfolio-backend
```

Point `NEXT_PUBLIC_API_URL` at the deployed container to switch the frontend off Next.js API routes.

---

## Security

| Concern | Implementation |
|---|---|
| **Rate limiting** | Upstash Redis sliding window — 10 requests / 10 seconds per IP on all API routes |
| **CORS** | Configurable via `ALLOWED_ORIGIN` env var on the Go backend |
| **GCP permissions** | Service account scoped to `storage.objectViewer` for reads, `storage.objectAdmin` for maintenance scripts only |

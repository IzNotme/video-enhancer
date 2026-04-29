# AI Video Enhancer — LuminaAI

## Overview

A professional AI video enhancer web app. Users upload video files, choose enhancement modes (upscale 2x/4x, denoise, sharpen, color enhance, face enhance, stabilize), then the app simulates AI processing with real-time progress tracking. Completed jobs can be downloaded.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (artifacts/video-enhancer)
- **API framework**: Express 5 (artifacts/api-server)
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **File uploads**: multer

## Key Pages

- `/` — Main enhancer tool: upload, select modes, track progress, download
- `/history` — Past enhancement jobs with status and download links
- `/stats` — Processing statistics summary

## API Endpoints

- `GET /api/healthz` — Health check
- `GET /api/jobs` — List all jobs
- `POST /api/jobs/upload` — Upload video file (multipart/form-data)
- `GET /api/jobs/:jobId` — Get job status (poll during processing)
- `POST /api/jobs/:jobId/enhance` — Start enhancement with selected modes
- `POST /api/jobs/:jobId/cancel` — Cancel an in-progress job
- `GET /api/jobs/stats` — Processing statistics

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)

## DB Schema

- `jobs` table — stores enhancement jobs with status, progress, modes, and result URL

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

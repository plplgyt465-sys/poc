# F-14: PauerAI video generation via `/api/jobs` — free-Pro credits drain premium video models

**Status:** CONFIRMED (extends F-11 impact chain)
**Severity:** part of F-11 CRITICAL chain; standalone = INFO (intended feature)
**Date:** 2026-12-15
**Host:** `https://sw-api-aiagent.impauer.ai` (52.200.228.197)
**Auth:** SIWE session cookie (F-01 anon signup)

## Summary
PauerAI exposes an async job system at `POST /api/jobs` (discriminated union on kind: video | research). Video jobs call premium upstream video models (Runway, xAI Grok Imagine, Veo, Seedance, Wan, Hailuo...) and settle real credits. Because F-11 grants Pro (30000 cr/mo) for $0 to unlimited anon accounts (F-01), an attacker can farm unlimited premium video generation at Impauer's upstream cost.

## Discovered endpoint
`POST /api/chat` with a video model returns:
```json
{"error":{"code":"BAD_REQUEST","message":"Video generation uses /api/jobs."}}
```
(error-message disclosure of the hidden route)

### Schema (extracted from Zod validation errors)
```json
POST /api/jobs
{
  "kind": "video",
  "modelId": "x-ai/grok-imagine-video",
  "messages": [{"role":"user","parts":[{"type":"text","text":"<prompt>"}]}],
  "video": {"aspectRatio":"16:9","resolution":"720p","durationSeconds":5,"generateAudio":false}
}
```
`kind:"research"` variant takes `{kind, modelId, messages}` (deep-research job).

### Lifecycle
- `202` → `{id, status:"submitting", reservedCredits}`
- poll `GET /api/jobs/{id}`: submitting → provider_pending → running → succeeded / failed
- result: `result.file.url = /api/jobs/{id}/result` (MP4), expires +7 days
- list: `GET /api/jobs` lists.

## Evidence (CONFIRMED end-to-end, fresh $0-Pro account)
| model | job id | credits | result |
| ---| ---| ---| ---|
| `x-ai/grok-imagine-video` | `01M9XZ3B4TH2GAAYTYEF3HA85N` | 923.125 | MP4 3.6MB downloaded (valid ISO media) |
| `runway/gen-4.5` | `01M9XZ3HX6QA81PZC5V8X4QR63` | 1582.5 | MP4 3.35MB | 

## Financial impact
- 1000 credits ≈ $1. runway/gen 5s ≈ **$1.58/video**; Pro = 30000 cr → **~19 runway videos** 
- Unlimited anon accounts (F-01) x $0 Pro (F-11) = unbounded premium video generation at Impauer's upstream cost.

## Controls tested (falsification)
- **Subscription gate:** fresh FREE account (800 cr/mo) → 403 "requires an active subscription" (video Pro-gated); abuse is that Pro itself is free (F-11).
- **IDOR:** account B GET on account A's job → 404 (user-scoped OK).
- **Failed job billing:** settledCredits=0 + "You have not been charged" → billing hygiene correct.

## Remediation
Same as F-11: remove mock payment from production; require real PSP webhook confirmation before plan activation; add signup velocity controls (F-01).

## Cleanup
3 video jobs created on poc account 1 (0x4E575ac27d...); results expire 2026-12-22.
# Hosting plan

**Target:** Google Cloud — check first

## This repo

Frontend + `backend/`, currently Azure-native (`azure.yaml`, `infra/`, `azure-pipelines.yml`).
It's a SoftwareOne bid tool — if colleagues use it or it touches customer RFPs, it may belong on company Azure instead. If it stays private:
frontend → Firebase Hosting, backend → Cloud Run, Azure OpenAI calls → Gemini API, Azure Pipelines → GitHub Actions.

## Cloud strategy (decided 2026-12-12)

- **Private apps → Google Cloud.** Cheapest for small apps (Cloud Run scales to zero, monthly free allowance) and a deliberate way to learn a second cloud.
- **Professional learning → Microsoft/Azure.** Only the Frontier repo stays on Azure.
- Flat-price fallback if ever needed: one small Hetzner server (~€6/month, self-managed Linux).

## Azure → Google mapping

| Azure | Google Cloud |
|---|---|
| Container Apps / App Service | Cloud Run |
| Static Web Apps | Firebase Hosting |
| Functions | Cloud Run functions |
| Cosmos DB | Firestore |
| Azure SQL | Cloud SQL |
| Blob Storage | Cloud Storage |
| Azure OpenAI / AI Foundry | Gemini API / Vertex AI |
| Entra ID (app login) | Firebase Auth |
| Key Vault | Secret Manager |
| GitHub Actions | GitHub Actions (unchanged) |

## Before the first deploy

1. Personal Google Cloud account (not a work identity), EU region (e.g. `europe-west3` Frankfurt).
2. **Budget alert at €5** on day one.
3. Deploy from GitHub Actions with Workload Identity Federation (no long-lived keys).

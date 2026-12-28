# R9: Free tiers and hosting

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-28 · **Status:** Done

## Question
Which free services do we use, what are their limits, and can the backend run SheetGuard's audits on a free host?

## Why it matters
[R4](R4-recalc-engine.md) showed that recalculation is accurate, but about 35–40× slower on Render's free tier (0.1 CPU) than on a laptop. A large model's audit could take more than 10 minutes there.

## Findings: hosting the backend

| Host | Free CPU / RAM | Result for us |
|---|---|---|
| **Render** (free web service) | 0.1 CPU / 512 MB, sleeps after 15 min idle | ✅ **Chosen.** Account works, no card needed. Slow for large models |
| Google Cloud Run | Up to 4 vCPU per instance; monthly free allowance of about 180–240k vCPU-seconds | ❌ Billing for a new account required a **$30 prepayment** |
| Oracle Cloud Always Free | ARM VM, 2 CPUs / 12 GB (reportedly cut from 4/24 in June 2026) | ❌ **Our credit cards were declined** at sign-up |
| Hugging Face Spaces | 2 vCPU / 16 GB on CPU basic | ❌ The **Docker SDK is marked "Paid"** for free accounts (checked Dec 2026). Gradio is still free, but running our API inside it would be a fragile workaround |
| Koyeb | 0.1 vCPU / 512 MB | ❌ No more CPU than Render |
| Railway | About 0.25 vCPU / 0.5 GB, trial credit | ❌ Too little CPU, and not a lasting free tier |

**Measured on Render-like limits** (Docker, 0.1 CPU, 512 MB, no swap; details in R4):

| Workbook | Load | Full recalculation | Peak memory |
|---|---|---|---|
| WSO LBO (2,306 formulas) | 374.5 s | 47.4 s | 314 MB |
| eFM DCF (2,594 formulas) | 278.2 s | 38.3 s | 239 MB |
| eFM 3-Statement (1,667 formulas) | 187.0 s | 26.7 s | 201 MB |
| CFI 3-Statement (515 formulas) | 116.6 s | 10.5 s | 167 MB |
| CFI EBITDA (14 formulas) | 39.4 s | 1.0 s | 116 MB |

## Other free services (accounts created 2026-12-24)

| Service | Use | Limits |
|---|---|---|
| Neon | Postgres and graph checkpoints | Free plan, project `Sheet-Guard`, AWS Singapore. Storage and compute limits: see "Moved to other items" |
| Cloudflare R2 | Workbooks and reports | 10 GB storage, 1M writes and 10M reads per month. Bucket `sheetguard-files` |
| Langfuse Cloud | Tracing | Hobby plan, project `Sheet-Guard`. Monthly event limit: see "Moved to other items" |
| Groq | LLM in production | API key created. Daily limits per model: see R7 |
| Vercel | Frontend | Hobby plan |
| Render | Backend | See above. Use the Singapore region, next to Neon |

## Decision
1. **Backend host: Render free web service** (Docker, Singapore region). It is the only option that worked without payment.
2. **Design for a slow host:**
   - Audits run as **background jobs**, and the user follows progress through the SSE stream. No request waits for a whole audit.
   - Follow R4's strategy: load once per audit, recalculate only the affected cells, and compile functions for verifier retries.
   - Tell the user up front that large models can take several minutes on the free demo.
3. **Revisit** if a free host with at least 1 CPU becomes available to us, or if a $30 prepayment becomes possible (Cloud Run, then deploy the same Docker image unchanged).

## Moved to other items
- Groq daily limits per model: [R7](README.md) (LLM choice).
- `weasyprint` fitting in the Docker image within 512 MB, and Render's wake-up time after sleep: Phase 3, week 4 (deploy).
- Neon storage/compute and Langfuse monthly event limits: check on each dashboard when the service is first used.

## Sources
- [Render free instances](https://render.com/docs/free)
- [Google Cloud Run pricing](https://cloud.google.com/run/pricing)
- [InfoQ: Oracle Cloud free tier limits (July 2026)](https://infoq.com/news/2026/07/oracle-cloud-free-tier-limits/)
- [Oracle Always Free resources](https://docs.oracle.com/iaas/Content/FreeTier/resourceref.htm)
- [Hugging Face Spaces overview](https://huggingface.co/docs/hub/en/spaces-overview)
- [HF forum: free CPU Basic restrictions](https://discuss.huggingface.co/t/official-community-complaint-revert-free-cpu-basic-spaces-and-remove-anti-developer-sdk-restrictions/177703)
- [DEV: Free Docker hosting in 2026](https://dev.to/flisk/free-docker-hosting-in-2026-10-options-and-the-catch-for-each-1j42)
- [SnapDeploy: Free Docker hosting 2026](https://snapdeploy.dev/blog/free-docker-hosting-2026-platforms-compared)

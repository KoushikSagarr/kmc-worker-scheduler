# kmc-worker-scheduler

Minimal GitHub Actions scheduler that periodically invokes the KMC production worker endpoint.

## How It Works

- **Schedule:** Configured with `*/5 * * * *` (`schedule` trigger) to send an authenticated `POST` request to `https://kiwimedconnectglobal.vercel.app/api/internal/cron/worker`.
- **Concurrency & Timeout:** Uses a non-cancelling concurrency group (`cancel-in-progress: false`), a 5-minute job timeout, and a 60-second HTTP request timeout.
- **Note on GitHub Actions Timing:** GitHub Actions `schedule` triggers are best-effort and may be delayed during periods of high runner demand; execution is not guaranteed to start at exact 5-minute intervals.

## Required Secrets

1. **GitHub Actions Repository Secret (`KMC_WORKER_CRON_SECRET`):**
   - Configure under **Settings → Secrets and variables → Actions → New repository secret**.
   - Must match the `CRON_SECRET` environment variable configured in Vercel Production (`>= 16` characters).
2. **Vercel Production (`CRON_SECRET`):**
   - Must be set in Vercel Production with the exact same value as `KMC_WORKER_CRON_SECRET`.

## Manual Execution

1. Open the **Actions** tab in GitHub.
2. Select **KMC Production Worker Cron**.
3. Click **Run workflow** (`workflow_dispatch`).

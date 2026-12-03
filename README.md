# KMC Worker Scheduler

### Lightweight. Secure. Automated.

**A GitHub Actions-powered scheduler for Kiwi Med Connect's background worker infrastructure.**

KMC Worker Scheduler provides recurring and manually triggered execution of the KMC background processing API without requiring a permanently running scheduler server.

It uses GitHub Actions to invoke an authenticated HTTP endpoint, while the application remains responsible for processing jobs, managing database state and handling retries.

<p align="center">
  <a href="https://github.com/KoushikSagarr/kmc-worker-scheduler/actions/workflows/worker-cron.yml">
    <img src="https://github.com/KoushikSagarr/kmc-worker-scheduler/actions/workflows/worker-cron.yml/badge.svg" alt="Worker Scheduler Status">
  </a>
  <img src="https://img.shields.io/badge/Schedule-Every%205%20minutes-16A34A?style=flat-square" alt="Five minute schedule">
  <img src="https://img.shields.io/badge/Authentication-Bearer%20Token-7C3AED?style=flat-square" alt="Bearer token authentication">
  <img src="https://img.shields.io/badge/Runtime-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

---

## Why this exists

Background processing often requires a continuously running worker or a dedicated scheduling service.

For smaller deployments, maintaining another always-on service introduces unnecessary infrastructure and operational overhead.

KMC Worker Scheduler takes a simpler approach:

- GitHub Actions handles scheduling.
- The KMC application exposes an authenticated worker endpoint.
- Supabase provides persistent job state and coordination.
- The application handles bounded processing, retries and idempotency.

The result is a lightweight scheduling layer with no additional persistent server to maintain.

## Architecture

```mermaid
flowchart TD
    A["GitHub Actions"] --> B["Scheduled Trigger"]
    C["Manual Dispatch"] --> D["Worker Workflow"]
    B --> D
    D -->|"HTTPS POST + Bearer Token"| E["KMC Worker API"]
    E --> F["Authentication"]
    F --> G["Bounded Worker Execution"]
    G --> H["Notification Outbox"]
    G --> I["Document Cleanup"]
    G --> J["Auth-ban Reconciliation"]
    H --> K["Supabase"]
    I --> K
    J --> K
    G --> L["JSON Execution Result"]
    L --> M["GitHub Actions Status"]
```

### Design philosophy

This repository intentionally separates scheduling from processing.

| Component | Responsibility |
|---|---|
| GitHub Actions | Scheduling and execution triggering |
| Worker Scheduler | Authenticated HTTP invocation |
| KMC Worker API | Request validation and worker orchestration |
| Supabase | Persistent state, job coordination and leases |
| Resend | Transactional email delivery through the application |

This repository does not contain the worker engine or database credentials.

## Features

- **Five-minute scheduling** — recurring execution through GitHub Actions cron.
- **Manual dispatch** — run the worker on demand.
- **Secret-based authentication** — Bearer token stored in GitHub Actions Secrets.
- **Concurrency control** — prevents active workflow runs from being cancelled by newer runs.
- **HTTP response validation** — checks HTTP status and application-level JSON success.
- **Execution visibility** — inspect workflow runs and failures directly in GitHub Actions.
- **No persistent scheduler server** — uses GitHub-hosted Ubuntu runners.
- **Minimal dependencies** — Bash, curl and Node.js available on the runner.

## Repository structure

```text
kmc-worker-scheduler/
│
├── .github/
│   └── workflows/
│       └── worker-cron.yml
│
├── .gitignore
│
└── README.md
```

## How execution works

The scheduler is defined in:

`.github/workflows/worker-cron.yml`

It supports two triggers:

| Trigger | Schedule |
|---|---|
| GitHub Actions cron | Every 5 minutes |
| `workflow_dispatch` | Manual execution |

For each run, the workflow:

1. Checks that `KMC_WORKER_CRON_SECRET` is configured.
2. Sends an HTTPS POST request to the configured worker endpoint.
3. Adds the Bearer token to the Authorization header.
4. Waits for the response, with a maximum HTTP request time of 60 seconds.
5. Validates that the HTTP response is successful.
6. Parses the JSON response.
7. Requires the application to return `ok: true`.
8. Fails the workflow if authentication, HTTP execution or application-level validation fails.

A successful workflow therefore confirms that the endpoint reported successful execution. It does not independently prove that every downstream operation, such as email delivery, succeeded.

## Setup

### Requirements

- A GitHub repository with Actions enabled.
- A deployed KMC-compatible worker API.
- A valid worker authentication secret.
- Permission to configure GitHub Actions repository secrets.

### 1. Clone the repository

```bash
git clone https://github.com/KoushikSagarr/kmc-worker-scheduler.git

cd kmc-worker-scheduler
```

### 2. Configure GitHub Actions Secrets

Navigate to:

**Repository → Settings → Secrets and variables → Actions**

Create this repository secret:

| Secret | Description |
|---|---|
| `KMC_WORKER_CRON_SECRET` | Bearer token matching the receiving application's `CRON_SECRET` |

The receiving KMC worker currently requires a secret of at least 16 characters.

Never commit credentials or paste them into workflow files.

### 3. Configure the worker endpoint

The current workflow targets:

```text
https://kiwimedconnectglobal.vercel.app/api/internal/cron/worker
```

The receiving application must:

- Have the worker endpoint deployed.
- Have `CRON_SECRET` configured in its environment.
- Validate the incoming Bearer token.
- Return a successful HTTP response containing:

```json
{
  "ok": true
}
```

If you deploy another environment, update `WORKER_URL` in the workflow to the appropriate endpoint.

### 4. Enable GitHub Actions

Open the repository's **Actions** tab and ensure workflows are enabled.

GitHub-hosted runners must be available to execute the workflow.

## Manual execution

To trigger a run manually:

1. Open the repository's Actions tab.
2. Select **KMC Production Worker Cron**.
3. Click **Run workflow**.
4. Select the desired branch.
5. Confirm the execution.

Manual dispatch uses the same endpoint, authentication and response validation as scheduled execution.

This is useful for initial deployment verification and controlled troubleshooting.

## Security model

Security is enforced by both the scheduler and the receiving application.

### Scheduler-side protections

- Secrets are stored using GitHub Actions repository secrets.
- Requests are sent over HTTPS.
- Authentication uses the Bearer token scheme.
- Workflow permissions are restricted to `contents: read`.
- The secret is not intentionally printed in workflow logs.
- A concurrency group prevents overlapping workflow runs from cancelling one another.

### Application-side protections

The KMC application independently handles:

- Bearer token validation.
- Timing-safe secret comparison.
- Bounded worker execution.
- Database-backed processing leases.
- Idempotency and retry handling.
- Error sanitization.

The scheduler does not store:

- Supabase service-role credentials.
- Database passwords.
- Resend API keys.
- User records or document contents.

**Repository security matters:** anyone with sufficient permission to modify the workflow may be able to change where the secret is sent. Restrict write access and review workflow changes before merging.

## Reliability considerations

GitHub Actions is a scheduler, not a real-time queue or a guaranteed delivery system.

Scheduled execution can be delayed by GitHub infrastructure.

The current workflow configuration uses:

| Setting | Value |
|---|---|
| Schedule | Every 5 minutes |
| Runner | `ubuntu-latest` |
| Workflow timeout | 5 minutes |
| HTTP request timeout | 60 seconds |
| Concurrency cancellation | Disabled |
| HTTP method | POST |

The receiving application remains responsible for reliable processing.

This includes:

- Atomic job claiming.
- Database-backed leases.
- Idempotency.
- Retry policies.
- Failure recovery.
- Duplicate-processing protection.

The scheduler does not guarantee exactly-once processing. Safe execution depends on the receiving application's processing and persistence guarantees.

## Troubleshooting

| Error or symptom | Possible cause |
|---|---|
| Missing secret | `KMC_WORKER_CRON_SECRET` is not configured |
| HTTP 401 | Invalid or mismatched Bearer token |
| HTTP 503 | Worker authentication configuration is missing or invalid |
| HTTP 404 | Worker endpoint is not deployed at the configured URL |
| HTTP 5xx | Application or worker execution failure |
| Invalid JSON | Endpoint returned an unexpected response |
| `ok` is not `true` | Worker reported unsuccessful execution |
| Workflow remains queued | GitHub-hosted runner availability or scheduling delay |

### Debugging checklist

1. Inspect the latest GitHub Actions run.
2. Review the worker HTTP response.
3. Verify the GitHub repository secret exists.
4. Verify that the receiving application's secret matches.
5. Inspect the KMC application's worker logs.
6. Check database-backed queue state before attempting another execution.

Avoid repeatedly triggering failed runs without understanding the previous execution's state.

## Operational status

The workflow is configured for five-minute scheduling and manual execution.

The initial deployment verification should establish:

- Successful authentication.
- Successful worker API invocation.
- Correct notification outbox processing.
- Expected document cleanup behavior.
- Expected auth-ban reconciliation behavior.
- Appropriate handling of downstream email provider failures.

The GitHub Actions status badge above reflects workflow execution status, not individual email delivery or complete business-process health.

## Contributing

Contributions, bug reports and improvements are welcome.

Before submitting changes:

1. Keep the scheduler independent of application business logic.
2. Never introduce hardcoded credentials.
3. Preserve least-privilege workflow permissions.
4. Avoid printing secrets or sensitive response content.
5. Preserve concurrency protection.
6. Validate both HTTP status and application-level success.
7. Document any changes to scheduling or execution behavior.

For significant changes, open an issue before submitting a pull request.

## License

**No open-source license has been declared yet.**

Until a license is selected and added to the repository, standard copyright restrictions apply. Please do not assume that the source code is available for unrestricted reuse, redistribution or modification.

---

<p align="center">
  <strong>Built for Kiwi Med Connect</strong>
  <br/>
  Lightweight scheduling. Controlled execution. Observable operations.
  <br/><br/>
  <a href="https://github.com/KoushikSagarr/kmc-worker-scheduler">Repository</a>
  ·
  <a href="https://github.com/KoushikSagarr/kmc-worker-scheduler/actions">Workflow Runs</a>
</p>

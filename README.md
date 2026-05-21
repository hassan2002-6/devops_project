# DevOps Launchpad

This repository contains a minimal single-page static website (one `index.html`) demonstrating a simple CI/CD pipeline: containerization, validation, and deployment to Cloudflare Pages using Wrangler.

**Files**
- `index.html` — Single-page site with inline CSS & JS.
- `Dockerfile` — Uses `nginx:alpine` and copies `index.html` to the webroot.
- `.dockerignore` — Keeps the Docker build context small.
- `.github/workflows/deploy.yml` — GitHub Actions pipeline: build, test, deploy.

## Architecture

The site is authored as a single static `index.html`. For CI we build a Docker image (based on `nginx:alpine`) that contains the static file; the image is used only to validate the artifact runs correctly in a containerized environment. Final deployment publishes the static output to Cloudflare Pages for fast edge delivery.

Why both container and Pages? Containerization demonstrates that the app can run as an artifact (useful for validation and parity). Cloudflare Pages is the production target for fast static hosting at the edge.

## Local Docker commands

Build the image:
```bash
docker build -t devops-launchpad .
```

Run locally (maps port 8080 to container 80):
```bash
docker run --rm -p 8080:80 devops-launchpad
```

Test locally:
```bash
curl -sSf http://localhost:8080/ | grep "DevOps Launchpad"
```

## GitHub Actions pipeline

Workflow: `.github/workflows/deploy.yml`
- Trigger: `push` to `main` and `workflow_dispatch` (manual).
- Steps:
  1. Checkout repository.
  2. Prepare `dist/` by injecting build metadata (commit SHA and build time) into `index.html`.
  3. Build Docker image `devops-launchpad` from the `dist/` context.
  4. Run the container on the runner and validate homepage content via `curl`.
  5. Stop and remove the test container.
  6. Authenticate with Cloudflare using `cloudflare/wrangler-action@v3` and deploy `dist/` with `wrangler pages deploy`.

## Cloudflare / Wrangler

The workflow uses the `cloudflare/wrangler-action@v3` action to provide `wrangler` authentication in the runner. The deploy step runs:

```bash
wrangler pages deploy dist --project-name=devops-launchpad
```

Required repository secrets:
- `CLOUDFLARE_API_TOKEN` — a scoped API token with Pages and Account permissions.
- `CLOUDFLARE_ACCOUNT_ID` — (useful for some Wrangler configurations; keep available in your project settings).

The CI pipeline writes the current short commit SHA and an ISO-8601 UTC build time into `dist/index.html` before packaging and testing. This helps with traceability of deployed artifacts.

Set both values in the GitHub repository's Settings → Secrets and variables → Actions.

## How deployment works

The action authenticates with Cloudflare using the provided API token, then runs `wrangler pages deploy` from the repository root. Wrangler compiles and uploads the static files (in this case `index.html`) to the Pages project `devops-launchpad`, which then serves the site from Cloudflare's edge network.

## Notes
- No external dependencies or frameworks are used — everything is inline and self-contained.
- Keep `index.html` minimal and static to gain maximum performance on Cloudflare Pages.

If you'd like, I can also add a small `dist/` task to copy or preprocess files before deployment, or wire in build metadata (build time, commit SHA) into `index.html` during CI.

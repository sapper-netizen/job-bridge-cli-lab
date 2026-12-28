# job-bridge-cli-lab

Stateless job bridge and container execution CLI.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`job-bridge-lab`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/ci-images.yml` (CI Images): Builds and publishes `ghcr.io/sapper-netizen/job-bridge-cli-lab:light` and `:browser`
- `.github/workflows/sandbox-run.yml` (Sandbox Run): On-demand dispatch runner

## Local Development

```bash
make test
make build
```

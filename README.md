# acp-runtime-kit

Containerized runtime helper for agent protocol workloads.

## Overview

Provides a stateless reverse-channel execution bridge for isolated agent workflows, supporting lightweight CLI tasks and headless browser sessions.

## Container Profiles

- `light`: Go runtime (`acp-runtime`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/publish-containers.yml` (Publish Container Images): Builds and publishes `ghcr.io/ps-toolathlon/acp-runtime-kit:light` and `:browser`
- `.github/workflows/exec-bridge.yml` (Execute Bridge Job): On-demand dispatch runner

## Local Development

```bash
make test
make build
```

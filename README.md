# homelab

Infrastructure-as-code for my self-hosted stack. This first module is the
**zero-exposure deploy pipeline** that ships a containerised web app to a
home server and publishes it to the internet **without opening a single
inbound port** — the pattern behind [feepenna.dev](https://feepenna.dev).

The goal is a build-and-forget deployment with a small attack surface:
push to `main`, and a few minutes later the new version is live.

## Architecture

```
  developer                GitHub                         home server (Fedora)
  ─────────                ──────                         ────────────────────
                                                    ┌───────────────────────────┐
  git push  ─────▶  Actions build  ─────▶  GHCR  ◀──┤ Watchtower (polls, 5 min) │
                    (Dockerfile)         (private)   │        │ pull + restart    │
                                                     │        ▼                   │
                                                     │  web  (127.0.0.1:3000)     │
                                                     │        ▲                   │
                                                     │  cloudflared ──────────────┼──▶ Cloudflare
                                                     └───────────────────────────┘        edge
                                                                                             │
                                                                                        the internet
```

1. **Build** — a push to `main` triggers GitHub Actions, which builds the
   image from the multi-stage [`Dockerfile`](./Dockerfile) and pushes it to
   GitHub Container Registry (GHCR) as a **private** package.
   See [`.github/workflows/docker-publish.yml`](./.github/workflows/docker-publish.yml).
2. **Pull** — [Watchtower](https://github.com/nicholas-fedor/watchtower) on the
   server polls GHCR every 5 minutes and, when a new image appears, recreates
   the container and removes the old image.
3. **Serve** — the app binds to `127.0.0.1` only. `cloudflared` holds an
   outbound Cloudflare Tunnel, so traffic reaches the app through Cloudflare's
   edge. **No port forwarding, no public IP, nothing listening on the WAN.**

See [`compose.yaml`](./compose.yaml) for the full stack.

## Why this shape

| Decision | Reason |
| --- | --- |
| Cloudflare Tunnel instead of port forwarding | No inbound ports; the server is never directly reachable. Cloudflare terminates TLS and absorbs noise. |
| App bound to `127.0.0.1:3000` | Even on the LAN the container isn't reachable except through the tunnel. |
| Private image on GHCR | The artifact isn't public; Watchtower pulls with a read-only `docker login`. |
| Non-root container (`nextjs` user) | Least privilege inside the container. |
| Actions pinned by commit SHA | A moving tag can be repointed at malicious code; a SHA can't. Supply-chain hygiene. |
| Scoped `GITHUB_TOKEN` (`packages: write`) | The CI token can publish the image and nothing more. |
| Watchtower label opt-in | Only containers that explicitly opt in get auto-updated. |
| Secrets only in `.env` / Actions secrets | No credential ever lives in the repo or the image. |

## Files

| File | Where it runs | Purpose |
| --- | --- | --- |
| [`Dockerfile`](./Dockerfile) | application repo | Multi-stage build → small, non-root runtime image. |
| [`.dockerignore`](./.dockerignore) | application repo | Keeps context small and secrets out of the image. |
| [`.github/workflows/docker-publish.yml`](./.github/workflows/docker-publish.yml) | application repo | Build + push to GHCR on every push to `main`. |
| [`compose.yaml`](./compose.yaml) | home server | The `web` + `watchtower` + `cloudflared` stack. |
| [`.env.example`](./.env.example) | home server | Template for the (git-ignored) `.env`. |

## Deploy

On the server:

```bash
cp .env.example .env        # then edit: set IMAGE and TUNNEL_TOKEN
docker login ghcr.io        # as the user that runs compose (for the private image)
docker compose up -d
```

Updates are automatic from then on: push to `main`, wait for the Actions run,
and Watchtower rolls the server forward within ~5 minutes.

### Secrets

Nothing secret is tracked in git. Two values are needed at runtime, and both
live only in the server's `.env`:

- `IMAGE` — the GHCR image reference to run.
- `TUNNEL_TOKEN` — the Cloudflare Tunnel token (treat it like a password;
  rotate it immediately if it ever lands in shell history, a log, or a backup).

## Scope

This repo is the **public-facing deploy layer**. The rest of the homelab —
the SIEM (Wazuh), host hardening and the private overlay network (Tailscale) —
is intentionally kept out of a public repo.

## License

[MIT](./LICENSE) © Felipe Penna

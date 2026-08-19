# Denlin — App Deployment Library

This wiki is the app-specific companion to the [`README`](https://github.com/monatemedia/docker-engine-on-linux#readme). The README walks you through provisioning a bare VPS with Denlin — new user, SSH keys, Docker, Nginx proxy, first "Hello World" container. This wiki covers what changes once you know **what kind of app** you're actually deploying.

> [!TIP]
> Provisioning a VPS for the first time? Start with the [README](https://github.com/monatemedia/docker-engine-on-linux#readme), not here. Come back once `denlin docker-install` and `setup-nginx-proxy` are done and you're ready to deploy a real application.

## App Guides

Pick the guide that matches your app's stack. Each one covers the `Dockerfile` / `docker-compose.yml` shape for that stack, the GitHub Actions CI/CD pattern, how secrets and environment variables are handled, and the gotchas we've actually hit running it for real.

| Guide | Stack | Status |
|---|---|---|
| [PHP Laravel](PHP-Laravel) | Laravel + PostgreSQL + Redis, Apache/PHP | Reference implementation — battle-tested on `sparkshop.co.za` |
| [Python Django + PostgreSQL](Python-Django---PostgreSQL) | Django + PostgreSQL, Gunicorn | Partial — app-specific build notes |
| [Python Streamlit](Python-Streamlit) | Streamlit, distroless image | Partial — local build/run only, no CI/CD pattern documented yet |

Don't see your stack? Check the [Roadmap in the README](https://github.com/monatemedia/docker-engine-on-linux#roadmap) or open an issue. In the meantime, the **PHP Laravel** guide is the most complete write-up of the full pattern — multi-service `docker-compose.yml`, the split GitHub-secrets-vs-VPS-`.env` secrets model, staging + production environments on one VPS — and is worth reading even if you're deploying something else, since the pattern itself is stack-agnostic.

## Reference

Supporting material that isn't tied to one specific app guide:

- [**Managing Multiple Apps**](Managing-Multiple-Apps) — start/stop/reboot scripts for running several apps on one VPS at once.
- [**Python Virtual Environments**](Python-Virtual-Environments) — a `pipenv` cheat sheet for local Python development.
- [**Resources**](Resources) — further reading: Docker image size/security, minimal base image tooling.

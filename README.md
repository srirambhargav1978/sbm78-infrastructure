# sbm78 — AI Platform Infrastructure

The gateway, guardrail, and observability layer that every AI Lab project
on [sbm78.au](https://sbm78.au) runs on. This is the orchestration piece —
individual apps live in their own repos and plug into this.

## Architecture

```
                    Caddy (reverse proxy, auto-HTTPS)
                     /        |         \
        api-buybuddy    api-console   api-pizza  ...
              \              |             /
               \             |            /
                    LiteLLM proxy
              (shared gateway + guardrails)
                  /                  \
            OpenAI API          Anthropic API

  Every request through LiteLLM passes an OpenAI-Moderation guardrail
  (pre_call, applies to all apps automatically) and is traced to
  Langfuse Cloud — the same trace data the Observability Console reads
  back out and displays.
```

## Why one shared gateway instead of each app calling models directly

- **One guardrail, every app protected.** The moderation guardrail is
  configured once in `litellm-config.yaml` and applies to every app on the
  platform automatically — a new app gets the same protection with zero
  extra code.
- **One place for cost/model control.** Swap a model, add a fallback, or
  see spend across every app without touching app code.
- **One observability pipeline.** Every app's traces land in the same
  Langfuse project, which is what lets the
  [Observability Console](https://github.com/YOUR_USERNAME/observability-console)
  show a unified view instead of five different dashboards.

## What's in this repo

- `docker-compose.yml` — the full stack definition
- `litellm-config.yaml` — model routing + the shared guardrail config
- `Caddyfile` — reverse proxy routes + automatic HTTPS per subdomain
- `.env.example` — required environment variables (copy to `.env`, fill in real keys — never commit `.env`)

## Related repos

- [buybuddy](https://github.com/YOUR_USERNAME/buybuddy) — personalized shopping assistant
- [observability-console](https://github.com/YOUR_USERNAME/observability-console) — traces + live guardrail testing

To actually run the full stack, clone the app repos into a local
`backends/` folder here (e.g. `backends/buybuddy`, `backends/observability-console`)
matching the paths referenced in `docker-compose.yml`, fill in `.env`, then:

```bash
docker compose up -d --build
```

Runs comfortably on a single 4vCPU/8GB VPS.

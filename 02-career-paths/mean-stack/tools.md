# MEAN Stack Tools

## Outcome (What you will get)
- Prioritized MEAN tooling list with free-first stack.
- Plan for which tools to install now vs later.
- Ethics around API keys and template usage.

## Mission (Do this now)
1. Copy tool categories into README table (10 min).
2. Mark each as `Ready/Install/Optional` with version/hardware notes (15 min).
3. Install/configure missing essentials (Angular CLI, Node LTS, MongoDB, Redis) (1–2 hrs).
4. Document setup commands + `.env.example` in repo (30 min).
**Stop Condition:** Audit complete, essentials installed, docs committed.

## Output Checklist
- [ ] Tool audit doc committed.
- [ ] `.env.example` + setup instructions.
- [ ] Screenshot/video of dev environment posted.

## Proof to Publish
- Add “Current stack” section to project README.
- Share LinkedIn post summarizing stack + free tiers used.

## Common Mistakes
- Ignoring hardware/resource needs for Mongo/Redis.
- Skipping `.env.example` so reviewers can’t run project.
- Using paid template code without license.
- Forgetting to share cost-saving tips (Render/Railway free tiers).

## Deep Dive

## Development Environment
- **Node.js LTS**, **npm**/**pnpm**, **Angular CLI**.
- **MongoDB Community Edition** or **MongoDB Atlas free tier**.
- **Redis Stack** for caching (optional but recommended).
- **Nx** for monorepo management (free).

## Editors & Extensions
- VS Code with Angular Language Service, ESLint, Prettier, GitLens.
- Browser DevTools + Lighthouse.
- Optional paid: WebStorm (student license available for free).

## Testing & Quality
- **Jest**, **Karma**, **Cypress**, **Playwright** (OSS license).
- **axe-core** and **Storybook** for accessibility and component docs.

## Deployment
- Free tiers: Render, Railway, Fly.io, Vercel (for Angular SSR), Netlify.
- Optional paid: AWS Lightsail, DigitalOcean Droplets.
- Containers: Docker, docker-compose for local parity.

## Monitoring
- **Sentry** (free tier), **Logtail**, **Elastic APM** (free self-hosted), **Grafana Cloud free tier**.
- `winston`/`pino` loggers with log aggregation (Loki).

## Collaboration
- Postman/Hoppscotch for API testing.
- Swagger UI/Redoc for documentation.
- Linear/ClickUp (optional) for backlog; GitHub Projects is free and adequate.

## Ethical Boundaries
- Keep API keys in `.env` files, never commit them.
- Share instructions for setting up local dev without paid services.
- Respect third-party service ToS; no scraping without permission.

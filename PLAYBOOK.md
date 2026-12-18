# Co-Managed Statamic Demo — Reusable Playbook

> **Project slug:** `comanaged.openmedium.dev`
> **Repo:** https://github.com/openmedium/comanaged.openmedium.dev (public demo, in the OpenMedium org)
> **Production:** https://comanaged-demo.pages.dev · **Preview:** https://staging.comanaged-demo.pages.dev
> **Demo of:** Statamic (Agentic kit) → GitHub Actions → Cloudflare Pages, with an agent-agnostic
> `AGENTS.md` so any AI agent can safely edit content while a human holds the production merge gate.

This playbook is the reusable template for the **co-managed enterprise web-services offering**:
an enterprise client gets direct, safe content access via their own AI agent, while OpenMedium keeps
code/CI ownership and human merge authority over production.

---

## 1. Architecture

```
Statamic Core (v6, flat-file, no DB) + Sander "Agentic" kit + statamic/ssg
        │  (content is YAML/Markdown in content/ ; page builder = replicator blocks)
        ▼
    GitHub repo (openmedium/comanaged.openmedium.dev)
        └── main    (PRODUCTION, branch-protected: requires 1 approving review)
        └── staging (PREVIEW / agent work branch)
        │
        ▼  GitHub Actions
        ├─ content-guardrails.yml  → validates content + default-deny path allowlist on staging
        └─ deploy-cloudflare.yml   → PHP 8.4 build → `php please ssg:generate` (storage/app/static)
        │                             → wrangler pages deploy
        ▼
    Cloudflare Pages "comanaged-demo" (Direct Upload; Pages only SERVES static output)
        ├─ https://comanaged-demo.pages.dev           (production — from `main`)
        └─ https://staging.comanaged-demo.pages.dev    (preview — from `staging`)
```

**Why build in GitHub Actions, not Pages:** Cloudflare Pages' build image only ships PHP 5.6/7.2/7.4,
which cannot run Statamic `ssg:generate`. So we build in GitHub Actions (PHP 8.4+) and Pages only
**serves** `storage/app/static` via Direct Upload.

---

## 2. Stack & licensing (verified)

| Piece | License / cost | Notes |
|-------|----------------|-------|
| Statamic **Core** | Free, commercial OK | 1 admin user, 1 content form, no headless/revisions/multi-site (those are Pro $349/site one-time, $99/yr updates) |
| `statamic/ssg` | Free | static generation; `php please ssg:generate` → `storage/app/static` |
| Sander "Agentic" kit | MIT, free | safe AI content editing (default-deny guardrails, blueprint validation, block catalogue, preview-branch + PR-to-publish) |
| GitHub Actions | Free | unlimited on public repos (~2,000 min/mo on private) |
| Cloudflare Pages | Free for demo (direct upload) | custom domain after client approval |
| **Client's editing agent (e.g. Claude Code)** | **Client's paid account** | flag this cost to the client (not ours) |

---

## 3. Co-managed access model (NOT email-only)

- The client gets **direct content access** through their own agent + GitHub account.
- The agent pushes content to the **`staging`** branch → a `.pages.dev` preview updates.
- A human (OpenMedium) reviews and merges the `staging → main` PR → production updates.
- Support tickets/email are **optional**, not the only path.
- **Client can edit content, but cannot touch code/CI or publish** without a human merge.

### How the gates work
1. **Agent-facing:** `AGENTS.md` (root) = the tool-agnostic brief. It encodes a default-deny content
   allowlist, the allowed commands, validation, and the save→preview→PR→publish flow. Any agent
   harness reads this one file. This is the **ported** version of the kit's Claude Code-specific
   config; the CI guardrail layer is agent-agnostic and left intact.
2. **Mechanical (CI):** `.github/workflows/content-guardrails.yml`
   - `path-allowlist`: on `staging`, every non-maintainer commit must touch only content paths
     (checked against `.claude/hooks/guard-content-paths.sh`). Code/config/CI changes fail the build.
   - `guard-release`: on `main`, only maintainers (usernames in `MAINTAINERS`) may land commits.
   - `validate-and-test`: regenerates the catalogue and runs blueprint validation.
3. **Branch protection on `main`:** requires 1 approving pull-request review → a human gate before
   any production merge.

---

## 4. Local development

Requirements: PHP ≥ 8.3 (tested 8.6; **CI uses 8.4** because the committed `composer.lock` needs
`php >= 8.4.1`), Composer 2, Node 20+, `statamic/cli`.

```bash
# First-time bootstrap of a NEW project from the Agentic kit + SSG:
statamic new <name> sanderjn/statamic-agentic --ssg --git
cd <name>

# Stamp site details into the agent files (idempotent):
php artisan agentic:setup --site-name="..." --site-description="..." \
    --maintainer="OpenMedium" --maintainer-emails="<you>@... <client>@..." \
    --work-branch=staging --release-branch=main

# Generate the block/field catalogue the agent reads:
php artisan content:catalog

# Frontend + static build:
npm install && npm run build
APP_URL="https://<host>.pages.dev" php please ssg:generate   # outputs storage/app/static
```

`content/AGENTS.md` is the live editorial brief an agent reads; **`AGENTS.md` (repo root)** is the
agent-agnostic operating guide (sandbox + tooling + workflow).

---

## 5. CI/CD files (this repo)

- `.github/workflows/content-guardrails.yml` — the kit's guardrail layer (content allowlist,
  maintainer gate, validation). **Left as-is** (already agent-agnostic).
- `.github/workflows/deploy-cloudflare.yml` — build + deploy. On push to `main` → **production**;
  to `staging` → **preview**. Uses `cloudflare/wrangler-action@v4` (the newer `pages-action` is no
  longer resolvable). Deploy is gated on the `CLOUDFLARE_API_TOKEN` secret so the build is green even
  before the token is configured.

---

## 6. Cloudflare Pages wiring (done for the demo)

- Dashboard/API project **`comanaged-demo`** in the **`OpenMedium, Inc.`** account (same account the
  client token authenticates to), Direct Upload, `production_branch=main`. The deploy workflow
  auto-creates it on first push (`wrangler pages project create`, idempotent).
- URLs: production `https://comanaged-demo.pages.dev` · preview `https://staging.comanaged-demo.pages.dev`.
- Repo variables:
  - `SITE_BASE_URL = https://comanaged-demo.pages.dev` (ssg base URL baked into generated HTML)
  - `CLOUDFLARE_PROJECT_NAME = comanaged-demo`
- Repo secrets set: `CLOUDFLARE_API_TOKEN` (Pages:Edit) + `CLOUDFLARE_ACCOUNT_ID` (`a54ae6ae…`).

### Auto-deploy is confirmed working
A push to `staging`/`main` runs the Action (build → `ssg:generate` → `wrangler pages deploy`) and
updates the preview/production immediately. **No manual step remains.** The Cloudflare token must be
scoped to **Account › Cloudflare Pages › Edit** and belong to the same account as the Pages project.

> Note: the demo repo is **public** because GitHub branch protection on `main` requires Pro on a
> private repo. For real client sites keep the repo **private** and either use GitHub Pro / an org
> plan, or rely on the `content-guardrails.yml` `guard-release` gate + team review process.

---

## 7. Acceptance status

| # | Criterion | Status |
|---|-----------|--------|
| 1 | Local `ssg:generate` produces clean static HTML | ✅ `storage/app/static` + GH build green |
| 2 | Preview URL loads on a push | ✅ `https://staging.comanaged-demo.pages.dev` (HTTP 200) |
| 3 | A generic agent can drive a content edit from one `AGENTS.md` (block/field catalogue) | ✅ Root `AGENTS.md` is tool-agnostic; kit CI unchanged |
| 4 | `main` requires human review before production | ✅ Branch protection (1 approving review) + `guard-release` CI |
| 5 | Client edits content, can't touch code/CI or publish without a human merge | ✅ Default-deny allowlist + protected `main` |

---

## 8. Reusing for a new client

1. `statamic new <client> sanderjn/statamic-agentic --ssg --git` (or install the kit into an existing
   Statamic site).
2. `php artisan agentic:setup` with the client's details; set `MAINTAINER_EMAILS`/`MAINTAINERS` to
   OpenMedium's reviewers so client commits are never maintainer-exempt.
3. Build out blocks in `resources/fieldsets/page_builder.yaml`; add block partials in
   `resources/views/blocks/`; run `php artisan content:catalog`.
4. Copy `.github/workflows/deploy-cloudflare.yml` and the root `AGENTS.md`; set the repo
   secrets/variables (Cloudflare account + a scoped Pages:Edit token).
5. Create the Cloudflare Pages project (Direct Upload, production branch = `main`), protect `main`,
   and hand the client agent the preview link + their own editing agent.

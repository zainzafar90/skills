# skills

Personal agent skills for development workflow.

## Install

```bash
# Install all skills
npx skills add zainzafar90/skills

# Install a specific skill
npx skills add zainzafar90/skills --skill react-standards
```

## Skills

| Skill | What it does |
|---|---|
| **react-standards** | Enforces React naming, component and route structure, state ownership, readability, and test-first development. |
| **ocd** | A last-mile perfection pass on screens and code: UI polish, folder structure, naming, spacing, API and web consistency, security, speed and scale, share previews, and leftovers. |
| **lean** | Cuts a change down to the least code and indirection that works, flattens pass-through layers and signal threading, strips narrating comments, and applies the fixes. |
| **commit** | Makes one-line commits on a human-named branch with no Co-Authored-By or AI attribution, and strips attribution from commits not yet pushed. |
| **ship** | Takes a finished branch through review, UI checks, cleanup, commits, and a PR description in one run. |
| **pr-review** | Reviews a pull request read-only and reports at most five confirmed findings with ready-to-apply suggestion blocks. |
| **pr-description** | Writes a short, scannable PR title and description from the current branch. |
| **browser-verify** | The definition of done for browser-facing changes. It drives the change in a real browser and tries to break it. |
| **coding-standards** | Shared rules for readable, safe code in any language. The base the other standards skills build on. |
| **api-standards** | Server-side standards for handlers, authorization, persistence, integrations, webhooks and workers. |
| **frontend-standards** | Frontend standards for UI features, navigation, client state, forms, data fetching and accessibility. |
| **typescript-standards** | A grep-checkable TypeScript review list for file size, `any`, exports, comments, config and lockfiles. |
| **code-spacing** | Adds and enforces blank lines between declarations and logical blocks, so every file reads in vertical steps. |
| **read-me-right** | Writes a crafted, short README: centred logo, one-line pitch, hero screenshot, the main jobs step by step, and everything else folded into collapsible sections, all checked against the code. |
| **statechart-machines** | Encodes stateful lifecycles as event-driven machines verified by BFS state-space checks and enforced atomically in PostgreSQL. |
| **interrogate** | Adversarial review of a spec, design, or diff that hunts broken premises, coupled side effects, concurrency bugs, and security gaps. |
| **blast-radius** | Maps everything outside a diff that a change can silently break across callers, SQL, wire contracts, caches, and mixed-version deploys. |
| **architect** | Designs call sites, discriminated types, pure-vs-IO boundaries, and one-way doors before writing implementation code. |
| **trace-first** | Read-only runtime and git-history tracing before modifying unfamiliar code, scripts, or safeguards. |
| **encode-rule** | Converts recurring mistakes from fragile prose rules into mechanical checks and deletes the redundant prose. |

`ship` runs `pr-review` → `browser-verify` (UI only) → `ocd` → `lean` → `commit` → `pr-description`.

## Companion skills

These are third-party skills that pair well with the ones above. Install them separately:

```bash
# State & hooks discipline (Vercel — 57 rules)
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices

# Composition patterns (compound components, state lifting)
npx skills add vercel-labs/agent-skills --skill vercel-composition-patterns

# State management decision framework
npx skills add wshobson/agents --skill react-state-management

# TDD workflow
npx skills add obra/superpowers --skill test-driven-development

# shadcn/ui component patterns
npx skills add giuseppe-trisciuoglio/developer-kit --skill shadcn-ui

# Tailwind v4 + shadcn setup
npx skills add jezweb/claude-skills --skill tailwind-v4-shadcn
```

## Credits

He's too shy to post his own work, so here's the guy behind the pr-review magic: [nomanr](https://github.com/nomanr).

## Adding new skills

Create a folder under `skills/` with a `SKILL.md`:

```
skills/
└── my-new-skill/
    └── SKILL.md
```

Then add it to `marketplace.json`.

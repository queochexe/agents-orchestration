# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

A static HTML visualizer for the AI agent orchestration documentation of the Verkview/kanban project. It renders the markdown docs from `/Users/marcosimioni/Documents/development/kanban_project/docs/agents/` as an interactive web UI.

No build system, no dependencies, no package manager. Open any `.html` file directly in a browser.

## Deployment

Deployed as a static site on Vercel, auto-deploying from the `main` branch of `github.com/queochexe/agents-orchestration`.

- Live: https://agents-orchestration.vercel.app/visualization.html
- Vercel project: `hello-marcosimionis-projects/agents-orchestration`

## File Structure

| File | Purpose |
|------|---------|
| `index.html` | Redirect to `visualization.html` |
| `visualization.html` | Main view — 6 workflows, step-by-step agent flow, agent panel, quality gates |
| `decision-tree.html` | Interactive decision tree — routes a task type to the right agent |
| `project-context.html` | Project status, architecture, roadmap, key decisions (tabbed) |

## Architecture

All logic is inline JavaScript — no external libraries, no module system. Each page is fully self-contained (styles + data + JS in one file).

### Content lives in JS data structures, not HTML

To update content, edit the data constants at the top of the `<script>` block:

**`visualization.html`:**
- `A` — the 4 agent definitions (name, color, tools, do/don't lists)
- `WF` — 6 workflow definitions, each with ordered `steps[]` (agent, title, desc, tasks, output path)
- `GATES` — quality gate checklist items per agent
- `TIPS` — per-agent tip text shown in the slide-out panel

**`decision-tree.html`:**
- `TREE` — 4 top-level categories, each with `tasks[]` (icon, label, output description, file path)
- `SCENARIOS` — 3 real-world examples shown in the sidebar (e.g. "login button is broken")
- `TIPS` — pro tips shown on the root screen

**`project-context.html`:** Content is mostly hardcoded HTML (no data constants). Edit the HTML directly to update status, architecture tables, roadmap phases, or key decisions.

### Agent colour coding (consistent across all pages)

| Agent | Color | Key |
|-------|-------|-----|
| Product Manager | `#a855f7` purple | `pm` |
| Solution Architect | `#3b82f6` blue | `sa` |
| Senior Developer | `#22c55e` green | `sd` |
| QA Agent | `#f59e0b` amber | `qa` |

### CSS design tokens (`:root`)

```css
--bg: #0d1117       /* page background */
--surface: #161b22  /* card/sidebar background */
--surface2: #21262d /* nested card / input background */
--border: #30363d   /* dividers */
--text: #e6edf3     /* primary text */
--muted: #7d8590    /* secondary text */
```

`--ac` (accent color) and `--ag` (accent glow) are set inline via `style` attributes per agent.

## Source of Truth

The canonical content lives in the markdown files:
- `/Users/marcosimioni/Documents/development/kanban_project/docs/agents/AGENT_ORCHESTRATION.md` — workflows and prompts
- `/Users/marcosimioni/Documents/development/kanban_project/docs/agents/AGENT_DECISION_TREE.md` — decision logic
- `/Users/marcosimioni/Documents/development/kanban_project/docs/agents/PROJECT_CONTEXT.md` — project status (v2.9, updated Feb 2026)

When the markdown files change, the HTML data constants need to be updated to match.

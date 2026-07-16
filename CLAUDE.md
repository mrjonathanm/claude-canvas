# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

claude-canvas is a Claude Code **plugin** (not an application) that turns Obsidian Canvas into an AI-orchestrated visual production system. It ships as skills, sub-agents, reference docs, and Python CLI helper scripts — there is no server, build step, or package to compile. "Development" here means editing Markdown skill definitions, JSON templates, and stdlib-only Python scripts.

Claude acts as Creative Director: the `/canvas` command routes to one of 7 sub-skills, which may dispatch one of 3 sub-agents, which call into the Python scripts in `scripts/` to manipulate `.canvas` (JSON Canvas 1.0) files on disk.

## Commands

```bash
# Run the full test suite (~103 assertions: template instantiation, all 6 layout
# algorithms, validator error/warning paths, color-param handling). No per-test
# flag exists — it's fast enough (<1 min) to always run in full.
python3 scripts/test_all.py
python3 scripts/test_all.py --output-dir /tmp/canvas-tests   # keep generated output for inspection

# Validate a canvas file (0=valid, 1=invalid, 2=not found)
python3 scripts/canvas_validate.py <path>.canvas
python3 scripts/canvas_validate.py <path>.canvas --fix        # auto-fix grid alignment + color-type issues
python3 scripts/canvas_validate.py <path>.canvas --quiet      # silent unless errors

# Apply a layout algorithm (auto/grid/dagre/radial/force/linear)
python3 scripts/canvas_layout.py <path>.canvas dagre --direction LR
python3 scripts/canvas_layout.py <path>.canvas grid --dry-run  # preview without writing

# Instantiate one of the 12 template archetypes
python3 scripts/canvas_template.py --list
python3 scripts/canvas_template.py presentation out.canvas --param title="Q3 Review" --param slide_count=6

# Check optional dependencies (Pillow, ImageMagick, Playwright)
bash bin/setup.sh
bash bin/setup.sh --with-playwright
```

**Known issue**: `canvas_template.py`'s `post_layout` step references an undefined `SCRIPT_DIR` (only `TEMPLATES_DIR` is defined at module scope), so `test_all.py` currently reports 100/103 passing — the 3 failures are `flowchart`, `knowledge-graph`, and `mind-map` template instantiation, the three archetypes that set `post_layout` to auto-apply dagre/force/radial after the initial grid placement. This is a pre-existing bug, not a sign that your changes broke something.

There is no linter or type checker configured; correctness is enforced by `canvas_validate.py` and `test_all.py`.

## Architecture

### Request flow

```
/canvas <command>            (commands/canvas.md — thin entry point)
  → skills/canvas/SKILL.md   (orchestrator: context detection, command routing, ID gen, positioning)
      → skills/canvas-*/SKILL.md   (one of 7 sub-skills per command)
          → agents/canvas-{layout,media,composer}.md   (dispatched for complex/parallel work)
              → scripts/canvas_{validate,layout,template}.py   (the only code that touches JSON on disk)
```

Sub-skills are `user-invocable: false` — they're only reached through the `canvas` orchestrator's command table, never invoked directly by name. The orchestrator alone owns canvas-directory detection, node/edge ID generation, and the auto-positioning algorithm (documented inline in `skills/canvas/SKILL.md`); sub-skills read those references rather than reimplementing them.

Sub-agents (`agents/*.md`) are for work that benefits from an isolated context/turn budget: `canvas-layout` for spatial recomputation on 30+ node canvases, `canvas-media` for batch asset generation (dispatches to `/banana`, `/svg`, GIF skills), `canvas-composer` for writing all text-node content for a canvas in one pass. They are plain Markdown system prompts with YAML frontmatter (`model: sonnet`, `maxTurns`, explicit `tools` list) — not code.

### Canvas directory resolution (vault-aware, not vault-dependent)

1. If `wiki/canvases/` exists in the cwd or a parent (a claude-obsidian vault) → use it; media goes to `_attachments/images/canvas/`.
2. Otherwise → use/create `.canvases/` in the current project; media goes to `.canvases/assets/`.
3. Default canvas file: `[canvas_dir]/main.canvas`.

An installed plugin's canvas skill supersedes any standalone copy at `~/.claude/skills/canvas/`.

### Canvas JSON model (JSON Canvas 1.0)

- Minimal valid file: `{"nodes": [], "edges": []}`. Node types: `text`, `file`, `link`, `group`.
- **Z-index = array order.** Group (zone) nodes MUST precede the content nodes they contain, or zone backgrounds render on top of content — `canvas_validate.py` and `canvas_layout.py` both enforce/preserve this.
- **20px grid snapping** on all `x`, `y`, `width`, `height` values (`GRID = 20` in every script).
- **Group containment** is decided by a content node's *center point* falling inside the group's bounding box (matches Obsidian's own behavior) — see `find_group_membership()` in `canvas_layout.py`.
- **Node limit**: warn at 100 nodes, error at 200 (`NODE_LIMIT_WARN`/`NODE_LIMIT_ERROR` in `canvas_validate.py`). Target 15-30 *visible* nodes per viewport.
- **ID pattern**: `[type]-[content-slug]-[unix-timestamp]`, e.g. `img-cover-1744032823`. Always read existing IDs first; never reuse one; append `-2`, `-3`... on collision.
- **File paths are always vault-relative** — an absolute path in a `file` node is a validation error.
- Full spec, sizing, and color-code tables live in `skills/canvas/references/canvas-spec.md`.

### The 6 layout algorithms (`scripts/canvas_layout.py`)

`grid` (galleries/mood boards), `dagre` (simplified Sugiyama for flowcharts, 4 directions TB/LR/BT/RL), `radial` (BFS-ring mind maps, center = most-connected node unless given), `force` (Fruchterman-Reingold for knowledge graphs), `linear` (timelines, single-axis), `auto` (heuristic dispatch by edge-density/file-ratio in `detect_algorithm()`). Every run writes a numbered `.bak`/`.bak2`/... backup unless `--dry-run` is passed, then refits any group bounding boxes around their (possibly moved) members.

### Template system (`templates/*.json` + `scripts/canvas_template.py`)

Each of the 12 archetypes (presentation, flowchart, mind-map, gallery, dashboard, storyboard, knowledge-graph, mood-board, timeline, comparison, kanban, project-brief) is a JSON file with `node_templates` (supporting `repeat: "$param"`, `$title`/`{n}` substitution, `group_role` linking) and `edge_templates` (`sequential` or `broadcast` patterns), plus a `layout` (initial placement: `grid` / `linear-vertical` / `linear-horizontal`) and an optional `post_layout` (auto-applied algorithm after initial placement, e.g. mind-map instantiates on a grid then re-applies `radial`). `template-catalog.md` documents the full parameter set per archetype.

### Quality bar enforced by the orchestrator (`skills/canvas/SKILL.md`)

Every sub-skill must satisfy this before reporting success — it's the operational definition of "done" for any canvas-producing operation, not just a style suggestion:
- No placeholder text survives instantiation (template fill-in is step 1; writing real content is step 2, never skipped).
- Min 80px horizontal / 60px vertical gap between content nodes.
- Archetype-appropriate layout applied (mind-map→radial, knowledge-graph→force, flowchart→dagre).
- `canvas_validate.py` returns `valid: true` with 0 errors before reporting success.

### Conventions when adding to this repo

- **Scripts** (`scripts/*.py`): `#!/usr/bin/env python3`, module docstring documenting usage/JSON output/exit codes, `argparse` CLI, JSON to stdout, exit codes `0=ok / 1=error / 2=not-found-or-blocking`, stdlib-only (Pillow/ImageMagick/Playwright are optional, probed and gracefully degraded — see `bin/setup.sh`), no hardcoded paths.
- **Agents** (`agents/*.md`): kebab-case `name`, `description` with `<example>` blocks, `model: sonnet`, `maxTurns: 20-30`, explicit `tools` allowlist in frontmatter; body is a second-person system prompt with an explicit "Do NOT" section.
- **Skill/repo naming**: skill names must never contain "claude" or "anthropic" (Agent Skills platform requirement) — hence `canvas`, `canvas-create`, etc., even though the repo itself is `claude-canvas`.
- **Integration with other plugins** (`/banana` for AI images, `/svg` for diagrams, `/claude-gif-*` for animations, `mcpvault` MCP for wiki notes) must always degrade gracefully — check availability and report plainly ("Install the banana skill for AI image generation") rather than failing.

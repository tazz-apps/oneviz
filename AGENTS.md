# AGENTS.md — oneviz

This file exists so Codex (and any non-Claude-Code agent) gets the same
baseline as `CLAUDE.md` gives Claude Code. Read `CLAUDE.md` in this directory
before any non-trivial change — it's the canonical source; this file is not
a duplicate of it.

Three constraints that apply regardless of task size, before you've read
anything else:

1. **Confidence gate is 50/100** — below that, never auto-send a cold email
   or treat a scraped site as sendable. This is customer-facing; a bad send
   under this business's name is a real-world consequence, not a style nit.
2. **Price ladder only goes up** — never suggest lowering the current price
   (499 PLN pilot rate) to close a deal or as an experiment.
3. **Don't suggest a client CMS or a template rewrite** (React/Astro/Tailwind)
   — the maintenance-subscription model depends on plain HTML templates
   staying plain HTML; a CMS undercuts the recurring-revenue model, and a
   rewrite is weeks of work for zero client benefit.

Everything else — file map, infrastructure dependencies, hosting migration
state, deploy modes — is in `CLAUDE.md`. Read it before touching anything
that isn't a trivial, obviously-safe change.

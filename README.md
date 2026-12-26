# Claude SEO Skills

A shareable collection of **37 SEO skills** for [Claude Code](https://claude.com/claude-code), packaged as an installable plugin. Covers full site audits, technical SEO, schema, content/E-E-A-T, GEO/AI search, local & maps, backlinks, programmatic SEO, plus the Backlinko and Beyond-SEO playbooks.

## Install (for team members)

In Claude Code, run:

```
/plugin marketplace add shoaibsanto/claude-seo-skills
/plugin install seo-skills
```

That's it — all skills become available. Trigger them by name (e.g. `/seo-audit`) or just describe what you need ("audit my site", "build a content brief").

To update later when new skills are pushed:

```
/plugin marketplace update claude-seo-skills
```

## Alternative: use without the plugin system

Clone the repo and copy the skills into your Claude config:

```bash
git clone https://github.com/shoaibsanto/claude-seo-skills.git
cp -r claude-seo-skills/skills/* ~/.claude/skills/
```

User-level skills in `~/.claude/skills/` are available in every project on that machine.

## What's included

- **Core / audit** — `seo`, `seo-audit`, `seo-page`, `seo-technical`, `seo-plan`
- **Content** — `seo-content`, `seo-content-brief`, `seo-cluster`, `seo-topical-map`, `seo-competitor-pages`, `seo-programmatic`
- **Schema & meta** — `seo-schema`, `seo-sitemap`, `seo-hreflang`
- **AI / GEO** — `seo-geo`, `seo-sxo`
- **Local & maps** — `seo-local`, `seo-maps`
- **Links** — `seo-backlinks`
- **Images** — `seo-images`, `seo-image-gen`
- **E-commerce** — `seo-ecommerce`
- **Data / APIs** — `seo-dataforseo`, `seo-google`, `seo-drift`, `seo-flow`
- **Backlinko playbooks** — `backlinko-*` (keyword research, content, link building, local, ecommerce, AI search, affiliate, marketing, research)
- **Beyond-SEO** — `beyond-seo` (audit, AEO/GEO, entity SEO, reputation, industry playbooks)

## Checklists

- [Topical authority checklist for local SEO (Bengali, .xlsx)](checklists/topical-authority-checklist-bn.xlsx): 25 tasks with status, owner and proof columns. Keep one copy per site.

## License

MIT

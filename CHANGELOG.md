# Changelog

Versions follow [Semantic Versioning](https://semver.org). A major version changes how you install or call the skill, a minor version adds something, and a patch fixes something.

## [1.3.0] - 2026-12-19

A speed, clarity and reliability update.

### Measured
Blind test on four briefs, three AI judges, 12 votes ([details](https://github.com/Devilkil/social-media-ad-design-skill/blob/main/benchmark/results.md)):
- v1.3 was picked 7 times, v1.2 twice and the same model without the skill 3 times. Clarity rose from 6.5 to 7.8 and craft from 6.2 to 6.9.
- Against v1.2, total tokens fell 9% and time fell 31%. The skill's extra cost over the plain model fell 62% in tokens and 48% in time.
- **Not improved:** tool calls (41 against 38), and idea scores, which are level with v1.2 and the plain model. The targets of 30–50% fewer tokens, 40–50% fewer tool calls and half the time were not met in total. No human judges yet.

### Added
- `check.py`: one call renders, validates and runs the slop checks, and skips unchanged files. `gate` refuses delivery when a required check is missing or failed, the job is over budget, or a budget is set and no usage was logged.
- Photoshop: stable layer ids, coloured words kept inside one text layer, drawings placed as one artwork layer (`render.py --art`), images scaled to their box, and `ps_plan.py fidelity`, a pixel comparison with the approved render.
- `concept_check.py --embed`: optional multilingual matching with a model you already have. Never downloads one. Not yet measured.

### Changed
- `SKILL.md` is less than half as long. The detail moved to `references/workflow-detail.md`, which Fast depth doesn't load.
- Photoshop revisions cover tracking, leading, alignment, text box, opacity and images, and hide removed layers instead of deleting them.
- `job_cost.py` shows unmeasured usage as n/a, not 0.
- Concept files can use numbered lists or plain lines, not only `-` bullets.

### Fixed
- Test runs on `main` were cancelled when GitHub had no free macOS runners. Newer pushes now replace older runs.
- Changing text in Photoshop dropped coloured words; revisions now restore them.

### Known limits
- The Photoshop route was tested in Photoshop 2027 on Windows, not on a real Mac.

## [1.2.0] - 2026-12-18

### Added
- Three depths (Fast, Professional, Advanced) chosen from the brief, with research, direction and review budgets and an early stop. The task types (campaign, post, revision, research, critique) stay as before.
- `ps_plan.py`: native Photoshop through [photoshop-mcp](https://github.com/alisaitteke/photoshop-mcp) (MIT, Ali Sait Teke). Turns an approved render into the exact tool calls (live text, smart objects, named layers), keeps unsupported steps out of the plan, verifies the layers Photoshop reports, and revises only changed layers.
- `slop_check.py` now looks at rendered images: violet default palettes, colour-to-colour gradients, mirror-symmetric templates, glow and oversaturation.
- `job_cost.py`: tokens, tool calls, time and cache hits per job; cost only from your own price list.
- Image analysis is cached by content hash, so studied images are never analysed twice.
- Figma build and verification rules; revision-only reviews in the panel.
- 100 benchmark briefs with a 10-brief regression set; cost is now part of the benchmark score.

## [1.1.0] - 2026-12-18

### Added
- `concept_check.py`: checks whether an idea is already common, by meaning, against 2,907 studied ads and the overused ideas for the category. Also flags directions in one set that are too alike.
- `slop_check.py`: flags generated-looking copy (elevate, "where X meets Y", lists of three adjectives, emoji) and styling (purple gradients, glassmorphism, rounded cards, default fonts).
- `brand_memory.py`: remembers each client's fixed rules, feedback, rejected ideas and approved work between jobs, and checks designs against them.
- `campaign_check.py`: checks that the pieces of a campaign share one system (type, logo, colours, margins, formats).
- `layer_spec.py`: turns a rendered design into named, editable layers for Figma, and a script for Photoshop.
- `pin_search.py --like`: search by meaning, not only keywords.
- Guides for ten aesthetic registers, cultural intelligence, an independent review panel of specialist agents, and editable Figma and Photoshop files.
- A photography route and type by register in the craft guides.
- A benchmark kit (`benchmark/`) for blind tests against work made without the skill.
- A token budget per mode in `SKILL.md`.

### Changed
- Premium minimal is no longer forced on every job: the skill chooses a register from the brand, audience and idea.

## [1.0.0] - 2026-12-16

First stable release.

### Added
- Installs as a Claude Code plugin, a Codex plugin, or with `npx skills`.
- An 11-step workflow with five modes, from quick post to full campaign.
- 13 design and strategy guides, including 29 idea engines and a map of overused ideas in 78 categories and festivals.
- A library of 2,907 studied references from Pinterest and Behance, as links and notes.
- 21 scripts for research, rendering, design checks and originality checks.
- A Photoshop build route next to HTML and Figma.
- Documentation, example ads, automatic tests and contribution guidelines.

### Changed
- References you add, your job log and extra feeds now live in `~/.social-media-ad-design/`, so updates don't erase them.

[1.3.0]: https://github.com/Devilkil/social-media-ad-design-skill/releases/tag/v1.3.0
[1.2.0]: https://github.com/Devilkil/social-media-ad-design-skill/releases/tag/v1.2.0
[1.1.0]: https://github.com/Devilkil/social-media-ad-design-skill/releases/tag/v1.1.0
[1.0.0]: https://github.com/Devilkil/social-media-ad-design-skill/releases/tag/v1.0.0

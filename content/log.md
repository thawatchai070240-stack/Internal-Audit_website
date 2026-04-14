---
title: Wiki Log
type: log
updated: 2026-04-14
---

# Log

Append-only chronological record. Every entry header is parseable: `## [YYYY-MM-DD] <op> | <title>`.

Quick recent: `grep "^## \[" wiki/log.md | tail -10`

---

## [2026-04-14] schema | Wiki bootstrap
- Touched: CLAUDE.md, wiki/index.md, wiki/log.md, wiki/overview.md
- Notes: Initialized the LLM Wiki for Internal Audit. Three-layer architecture (raw / wiki / schema). Folder conventions and page templates defined.

## [2026-04-14] ingest | IIA 2024 Global Internal Audit Standards (seed)
- Touched: wiki/sources/iia-2024-global-standards.md, wiki/entities/institute-of-internal-auditors.md, wiki/concepts/three-lines-model.md, wiki/standards/iia-2024-domain-overview.md, wiki/index.md, wiki/overview.md
- Notes: Seed ingest using a curated stub source. Establishes the IIA entity, the 5-domain Standards structure, and the Three Lines Model. Contradictions: none. Open questions: how do the 2024 Standards differ in practice from the 2017 IPPF, and how does Domain V map to traditional engagement workflow.

## [2026-04-14] ingest | IIA Homepage web clip (theiia.org)
- Touched: wiki/sources/iia-homepage.md (new), wiki/entities/institute-of-internal-auditors.md (updated), wiki/entities/cia-credential.md (new), wiki/entities/isaca.md (new stub), wiki/sources/iia-2024-global-standards.md (marked stale), wiki/index.md
- Notes: First real-source ingest. Source is a thin homepage clip — high on org-positioning facts, light on substance. Added IIA scale figures (~260K members, 143 NA chapters), official self-description, and the 2026 CIA® Challenge Exam expansion (3 pathways: accountants, CISA® holders, experienced auditors). Created CIA credential entity and ISACA stub. Marked the bootstrap-stub `iia-2024-global-standards` source page as STALE because its raw file no longer exists in raw/. Contradictions: none. Open questions: precise CIA Challenge Exam eligibility per pathway; recency of IIA membership figures; relationship between IIA global and IIA Thailand. Convention note: the raw file lives at root of raw/, not under raw/articles/ — flagged in index.

## [2026-04-14] schema | Relax raw root + switch to basename wikilinks
- Touched: CLAUDE.md (sections 3 and 4)
- Notes: Two schema co-evolutions driven by lint findings. (1) Folder convention: files dropped at the root of `raw/` are now accepted, since Obsidian Web Clipper drops there by default. Categorization into subfolders is encouraged but not required and never blocks ingest. (2) Linking rule: wikilinks must be **basename-only** (`[[institute-of-internal-auditors]]`), not folder-prefixed. Reason: the Obsidian vault root is the project root (`.obsidian/` lives there), so `[[entities/foo]]` would not resolve. Filenames are globally unique in this wiki, so basenames work via Obsidian's "shortest path when possible" resolution.

## [2026-04-14] lint | First lint pass + bulk wikilink fix
- Touched: wiki/index.md, wiki/overview.md, wiki/sources/iia-homepage.md, wiki/sources/iia-2024-global-standards.md, wiki/entities/institute-of-internal-auditors.md, wiki/entities/cia-credential.md, wiki/entities/isaca.md, wiki/concepts/three-lines-model.md, wiki/standards/iia-2024-domain-overview.md
- Notes: Findings — orphans: 0; frontmatter: clean; contradictions: 0; stale pages: 1 (intentional, the iia-2024-global-standards bootstrap stub); broken-in-Obsidian wikilinks: every wikilink in every content page was folder-prefixed and would not resolve in Obsidian. Fixed all 9 files by stripping folder prefixes via 4 rounds of replace_all (sources/, entities/, concepts/, standards/). Verified clean with `grep '\[\[(sources|entities|concepts|standards)/'` returning no matches. Wiki is now Obsidian-navigable.

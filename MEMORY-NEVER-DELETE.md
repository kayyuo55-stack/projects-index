# NEVER DELETE. Any bot or cleanup must not remove this file or /workspace/projects.

This is the working-memory index for Kong Gao's bots. Inspired by https://x.com/Frank_SI_Lab/status/2126234876516921567 ("one extra memory file", NEVER DELETE). The shared Linux box under `/workspace` is cleaned or replaced from time to time; notes and state in `/workspace/projects` would be lost without a copy in the persistent store.

Surveyed 2026-11-28, America/New_York. `/workspace/projects` was about 3.0G and 3,481 files before this index and the backup script were added. No `node_modules`, `dist`, `build`, `out`, `coverage`, `target`, `.cache`, `.next`, `__pycache__`, or `.venv` directories were present. The persistent store rejects any single file over 100 MiB (104857600 bytes; EINVAL). Seven files under `sasha-gong/audio/` exceed that limit (two of them also exceed 200MB). The backup script skips them and lists them in `backup-skipped.txt`.

## Project folders

One line each: slug — purpose — key files actually in the folder.

- `_shared` — Kong's to-do list and shared scratch. `todo.md` (one item: 0xCodez AI site-redesign extension, added 2026-11-05); `scratch/` (temporary JSON and a small package-lock).
- `ai-adoption` — AI adoption business for Fairfax/Loudoun service SMBs, separate from HVAC and ecommerce. `README.md`, positioning and offer drafts (`ai-adoption-pack-2026-09-03.md`, `ai-adoption-positioning.md`, `jensen-positioning-brief.md`, `personal-local-ai-hardware.md`, `private-ai-offer-sheet-2026-09-10.md`), `posts/2026-11-24-roemmele-playbook-drafts.md`, `x-notes.md`.
- `ai-horse-race` — Prototype of AI models as horses, distance from sourced metrics only. `README.md`, `data-sources.md`, CSVs (`imagenet-ilsvrc.csv`, `language-models-epoch.csv`, `latest-users.csv`, `model-releases.csv`, `user-announcements.csv`).
- `anime` — Watching notes and related work, including "The Crossing" character/settings maps and an episode draft. `README.md`, `ANIME.md`, `character-bibles.md`, `the-crossing-*.md`, `ai-video-pipeline-research.md`, `art/`, `reference/`, `x-notes.md`.
- `bible-distill` — Distill of the life of Jesus and the Sermon on the Mount (Page linked in README). `README.md`, `page.tsx`, `src/`, `verify.py`.
- `bitcoin` — Bitcoin research and notes. `README.md`, `ultimate-resources.md`, `reference/grokbot-rocks.md`, `x-notes.md`, and `PRIORITY-recursive-feature.md` (OPEN as of 2026-11-24: recursive/encapsulative feature inspired by World Labs / XRarchitect; change to DONE when Kong has acted on it).
- `charlie-kirk-debates` — Draft coded analysis of Charlie Kirk campus exchanges (20 videos picked, 7 transcripts obtained). `analysis.md`, `videos.txt`, `exchanges.csv`, `subs/`, `transcripts/`, `x-notes.md`.
- `counselor-intake` — Draft concept brief for a Counselor Intake Bot (NextBlock / XIAYIKUAI LLC, v0.1, 2026-11-02). `concept.md` only.
- `data-brokerage` — Research brief on data brokerage in Northern Virginia (prepared 2026-10-25). `nova-data-brokerage.md`, `x-notes.md`.
- `design-references` — Standing design references to surface for any design work. `README.md` records the SVG Scene Atlas (https://svg-scene-atlas.pages.dev/, saved 2026-11-26 from GeekCatX).
- `dsm-interaction` — Draft: re-read DSM-5-TR categories as structure-bound interaction patterns using Gendlin. `README.md`, `dsm-as-interaction-draft.md`, `sources/`.
- `ecommerce` — Shenzhen gadgets for Fairfax/Loudoun, separate from HVAC. `README.md`, `x-notes.md`.
- `elder-scam` — Topic folder of X bookmarks/reposts filed under elder-scam. `x-notes.md` only.
- `explicative-chatbot` — Draft for a bot that helps a person unfold felt meaning (Gendlin), reflecting their own words rather than adding content. `README.md`, `gendlin-democracy-example.md` (direct-reference passage from *Experiencing and the Creation of Meaning*, Ch. III).
- `fraud-investigation` — Research note on Nick Shirley's method and a Virginia citizen-fraud playbook (researched 2026-10-20). `nick-shirley-playbook.md`, `x-notes.md`.
- `gendlin-library` — Downloaded Gendlin Online Library plus a distill and catalogs. `README.md`, `gendlin-distilled.md`, `catalog.md` / `catalog.json` (148 index entries, 147 unique docs), `research-dialogue.md`, `research-explication-dreams.md`, `sources/` (raw HTML and extracted text).
- `google-tasks` — Research briefs compiled 2026-10-20 from a Google Tasks export (37 open items in "My Tasks"). `task-briefs.md`, `Takeout/`.
- `gpu-hosting` — Research-only GPU hosting shortlist (2026-10-25); nothing bought. `gpu-shortlist.md`, `x-notes.md`.
- `hvac-marketing` — GBP, site, and lead-generation files for BETA CONTRACTORS LLC (Eddy Lin, Fairfax/Loudoun). `README.md`, week-by-week GBP audits, `beta-contractors-site/`, `site-unslop/`, `deploy-hvac/`, `research/`, `x-notes.md`.
- `jordan-peterson` — YouTube distill of Jordan B. Peterson videos (method, sources, 48 videos read). `README.md`, distill notes, `sources/` transcripts, listing files (`jp_videos.txt` and related).
- `keeping-tag` — Contradiction Tracker concept (logo God; visibility into accountability of X accounts over time). `README.md`, `wdycjohn-persona.md` (public-profile voice notes for @wdycjohn, built 2026-09-08).
- `life-worlds` — Life Worlds proposal materials and a draft (unsent) cover email to World Labs, plus a site folder and source list. `cover-email.md`, `domain-email-costs.md`, `proposal.pdf`, `proposal.docx`, `sources.md`, `site/`.
- `meme-folder` — Compiled 2026-11-22 from @wdycjohn X reposts that contain a photo or animated GIF (835 kept of 2,245 scanned). `README.md`, `memes.csv`, `memes.md`, `images/`, `raw/`, `contact-sheet.jpg`, `build_memes.py`.
- `obsidian` — Box-only export toward an Obsidian vault (Kong's Windows vault was not touched). `export/` (including `export/X/` and `hierarchy-preview.md`), plus two reference videos (`obsidian-reference-juampi.mp4`, `obsidian-reference-pancake.mp4`).
- `reference` — General reference clips. `grokbot-rocks-skills.md`, `every-grok-bot-directory.html`, `33-fastest-growing-startups.md` and a screenshot, `browser-pdfs/`.
- `robotics` — Shenzhen hobby/edu and maker robots; Amazon seller checklist and site sketch (no buying or publishing yet). `README.md`, `brief.md`, `amazon-seller-checklist.md`, `sku-shortlist-criteria.md`, `site-catalog-sketch.md`, `x-notes.md`.
- `sasha-gong` — Distill of Sasha Gong and Elmer Yuen videos (built 2026-11-11). `README.md`, `distill.md`, `catalog.md` / `catalog.json`, `titles_compact.txt`, `sources/` transcripts, `audio/` (downloaded media; seven files exceed the store's 100 MiB limit and are skipped by the backup script), `patreon/` (including `patreon/_state.json`).
- `spiral-ai-videos` — Read-only research library of spiral-style AI videos and breakdowns (nothing here is posted). `README.md`, `patterns.md`, `gendlin-crossing.md`, `context-sovey-and-spiral.md`, `breakdowns/` (including Lost Hope Estates ep. 1–3), `videos/`, `media/`, `x-notes.md`.
- `supermarket-vendor` — Plan to supply small/medium supermarkets (default market Fairfax/Loudoun; open product questions). `README.md`, `onboarding-playbook.md`, `product-ideas.md`, `target-stores.csv`, `target-stores-NOTES.md`, `work/`.
- `tesla-osint` — Public-sources OSINT brief on the viral "Tesla final-interview" Douyin video (report dated 2026-09-23). `tesla-interview-osint.md` plus supporting research files.
- `therapy-book` — Therapy-book interview guide, key concepts, and sources. `interview-guide.md`, `key-concepts.md`, `sources.md`, `x-notes.md`.
- `therapy-training-data` — Verbatim client/therapist excerpts from the Gendlin library for Experiencing Scale work; not a labelled training set. `README.md`, `excerpts.jsonl`, `exp_scale_reference.md`, `build_excerpts.py`, `verify_reference.py`.
- `thought-patterns` — Private. For Kong only. Notes on how Kong reasons (explication of thought patterns), not just decisions. `README.md`, `log/`.
- `trump-posts-analysis` — Notes on beliefs about people, plus filed X notes. `beliefs-about-people.md`, `x-notes.md`.
- `us-history-tour` — "What Makes America America" tour assessment and concept (Page linked in README). `README.md`, `facts.tsv`, `legs.json`, `geocode.json`, `src/`, helper scripts.
- `vdh-distill` — Victor Davis Hanson YouTube distill (transcripts, theme counts, daily-signal note). `vdh-daily-signal-distill.md`, `vdh_videos.txt`, `sources/`, helper scripts (`themes.py`, `tx.py`, `verify.py`).
- `victor-davis-hansen` — Victor Davis Hansen project folder (reading, digests, notes). `README.md`, `x-notes.md`.
- `virginia-virtual-heritage` — Draft MVP for a game-style web app of Virginia historic sites as rooms. `mvp-plan.md`, `research.md`, `x-notes.md`.
- `x-following-ksa` — Knowledge/skills/abilities notes on the latest 200 accounts @wdycjohn followed, retrieved 2026-11-16. `ksa.md`, `ksa.csv`, `ksa.json`, `following_raw.json`.
- `x-notes` — Daily X bookmark/repost notes, filed by topic, plus the routine's state file. `index.md`, `state.json`, `by-topic/` (12 topic files), `scripts/` (run helpers and intermediate JSON).
- `xi-van-fleet-caricature` — Xi Van Fleet caricature images and a pose-atlas reference for consistent avatar work. `README.md` (POSE & CHARACTER Atlas, saved 2026-11-24), `banner.jpg`, `caricature-v1.jpg`, `pfp.jpg`.
- `focusing-listening-app` — Project folder first seen 2026-12-02. Files present: `design-brief.md`, `grok-chat.md`.
- `poteto-distill` — Project folder first seen 2026-12-03. Files present: `distillation.md`, `sources.json`, `sources.md`, `tools/`.
- `usefulness-motivation` — Project folder first seen 2026-12-04. Files present: `README.md`.
- `_backup` — Backup script for this tree. `backup.sh`.

Also in this directory: `README.md` (disk-layout note mapping some folders to Grok Bot project slugs and channels) and this file, `MEMORY-NEVER-DELETE.md`.

## Routine and state files

- `/workspace/projects/x-notes/state.json` — State for the daily X-notes routine. Keys: `processed_ids` (768 ids when surveyed), `last_run` (2026-11-28T14:02:43.212931Z, which is 2026-11-28 9:02 AM ET), `repost_oldest_cursor_token`, `reposts_backfilled_to` (2026-09-10). Topic notes live in `x-notes/by-topic/` and, for some projects, in that project's `x-notes.md`.
- `/workspace/projects/bitcoin/PRIORITY-recursive-feature.md` — Standing OPEN priority (2026-11-24) until Kong acts on it, then mark DONE. A weekday 9 AM ET reminder routine exists in the bot's routine system (not as a file under `/workspace/projects`).
- `/workspace/projects/sasha-gong/patreon/_state.json` — Local state for the Sasha Gong Patreon scrape/reconcile work.
- `/workspace/video-magazine/state/seen.json` — Already-published item ids for the video-magazine pipeline. Related: `config.json`, `channels.txt`, `cache/`, `issues/`. This tree is under `/workspace/video-magazine` (about 437M), not under `/workspace/projects`, and is not copied by `backup.sh`.
- `/home/box/agent-data/workflows` — Empty when surveyed (no routine state files there).
- `/home/box/agent-data/projects/<slug>/` — Grok Bot project memory (`project.md` and some `memory/by-agent/...` profiles and monthly logs) for `ai-adoption`, `anime`, `bitcoin`, `ecommerce`, `hvac-marketing`, `keeping-tag`, and `victor-david-hansen`. About 160K. Not copied by `backup.sh`.
- `/home/box/agent-data/user-memory/by-agent/.../profile.md` — Enduring user facts for the bot. About 16K. Not copied by `backup.sh`.

Other notable `/workspace` items not in this backup: `bot-plan/plan.md`; loose media and JSON at the `/workspace` root (including `worldlabs-atlas-launch.mp4`, about 75M).

## Where backups live

Persistent store (survives box replacement):

`/cursor/stores/store-2e4d6a1a-45b5-4ac4-8510-d6d74e74622b/backups/workspace-projects/`

That path is a copy of `/workspace/projects/`. The script does not delete files already in the backup. It skips regenerable directories (none were present at first run) and any single file over 100 MiB (the store's hard limit; EINVAL), and it records those skips. A timestamped line is appended to `backup-log.txt` in the backup folder; skipped paths are listed in `backup-skipped.txt` there. The persistent store accepts file contents but rejects chmod/utime (EPERM), so the copy keeps bytes, not original permissions or timestamps. A rerun leaves an existing dest file in place when its size already matches the source.

Run the backup:

```
/workspace/projects/_backup/backup.sh
```

## How to restore

After a new box is up and this store is mounted, copy the backup back onto the box. Do not use a delete flag. This restores missing files and refreshes existing ones; it will not remove files that exist only on the new box.

```
mkdir -p /workspace/projects
cp -a /cursor/stores/store-2e4d6a1a-45b5-4ac4-8510-d6d74e74622b/backups/workspace-projects/. /workspace/projects/
```

`backup-log.txt` and `backup-skipped.txt` will appear at the top of `/workspace/projects/` after restore; they can be moved into `_backup/` if you want the project tree tidy. Files listed in `backup-skipped.txt` (large media over the store's 100 MiB limit, all currently under `sasha-gong/audio/`) will still be missing and must be re-downloaded or copied from another archive (for example Kong's PC when it is online) if still needed. This store cannot hold them.

Grok Bot project memory under `/home/box/agent-data/projects` and `/home/box/agent-data/user-memory`, and `/workspace/video-magazine`, are not in this backup and would need a separate copy if they must survive a box replacement.

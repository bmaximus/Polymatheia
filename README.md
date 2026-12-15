# Polymatheia — Instagram Saves → Deep Knowledge

A reusable AI-agent prompt that sorts your Instagram saves into themed collections and turns everything you save and like into deep, usable knowledge files — maintained nightly.

**Quick start:** fill in the variables below, paste the prompt from [PROMPT.md](PROMPT.md) into your agent, and let it work.

A copy-paste prompt pack for an AI agent (Muse or similar) that can access your Instagram account and write files. It replicates a workflow that sorted ~1,200 saved posts into themed collections, deep-extracted ~2,000 saved+liked posts into per-topic knowledge files (~490,000 words), distilled a cross-topic playbook, and set up a nightly job that keeps everything current at the same depth.

## Before you start

**Prerequisites**
- An AI agent with access to your Instagram saved posts, saved collections, liked posts, and per-post media understanding (transcript / on-screen text / semantic breakdown). If your agent only sees captions, the knowledge files will be shallow indexes — that limitation is called out in the prompt so the agent states it honestly instead of pretending.
- File writing (Markdown files) and, for the nightly job, a scheduler/cron the agent can create.
- Optional: a sync target (Nextcloud, Drive, Dropbox…) if you want the files mirrored somewhere.

**Fill in these variables** (replace the bracketed values in the prompt):
- `[BATCH_SIZE]` — saves per sorting batch (e.g. 200)
- `[NIGHTLY_TIME]` — when the daily job runs (e.g. 03:00, your timezone)
- `[LIKED_BATCH]` — older likes mined per night during catch-up (e.g. 500)
- `[FILE_BUDGET_KB]` — size at which a topic file is split by subtheme (e.g. 60)
- `[YOUR_CONTEXT]` — who you are and what you'll use the knowledge for (this steers depth and the playbook; e.g. "senior software engineer building an AI agent harness")
- `[PRIORITY_TOPICS]` — topics that matter most to you (e.g. AI, design, 3D printing)

---

## The prompt

The full copy-paste prompt — master version and short version — lives in **[PROMPT.md](PROMPT.md)**.

## Lessons baked into this prompt (why it's written this way)

- **Captions are not content.** The first version of these files was built from captions + short auto-insights and was useless for actually applying anything. The fix was pulling transcripts and on-screen text for every post. If your agent truncates extracted text, you'll get an index, not knowledge.
- **Counted ≠ retrievable.** Instagram's saved count includes posts that no longer load. Chasing the counted total wastes runs; report both numbers and file everything retrievable.
- **Collaborative collections reject API adds.** Detect the rejection, reroute once, and name the substitution — don't retry in a loop.
- **You can't unsave/unlike your way to a small job.** The API doesn't support it. Incremental processed-ID tracking is the mechanism that keeps nightly work bounded.
- **Likes are noisier than saves.** Expect roughly half of mined likes to be low-confidence; recording runner-up topics keeps that honest — and a one-line pointer in the runner-up topic's file makes each borderline post findable from both plausible topics (in the reference run, ~half of mined likes were borderline; the backfill added 609 verified pointers across 40 files, and the nightly job now adds them as it goes).
- **Verify mechanically.** "Every permalink present, 0 invented" is a check a script can run. Coverage counts (transcripts / on-screen / semantic / thin) are the honest depth metric.
- **Pilot before scaling.** One topic at full depth proves the extraction quality while changing course is still cheap; then scope with real counts.
- **Never-clear needs an archive.** Append-only topic files outgrow usability fast: in the reference run the three largest reached ~430–525 KB (about 9 MB across ~50 files) within days of catch-up mining. Keep a frozen archive copy, split by subtheme under a short hub (Phase 6b), and verify the split mechanically (0 permalinks and 0 non-empty lines lost).
- **Make every run revertible.** Small commits, a verification line in each message, and stop-and-revert on a failed check beat debugging a corrupted file after the fact.
- **Claims discipline.** Star counts, token savings, earnings, health protocols, leaks — your saves are full of numbers that don't survive checking. Flagging them as creator claims (and measuring where possible) is what makes the files trustworthy.

## Calibration: what one real run produced

- 1,181 saves filed into ~45 collections (1,180–1,181 retrievable of 1,402 counted; the gap is unavailable posts).
- 47 topic files deep-rewritten: 1,989 posts (saved + liked), ~491,000 words, 0 missing permalinks.
- Food file alone: 188 recipes, each with a cookability verdict (37 fully cookable as written, 95 with named gaps, 56 honestly unrecoverable).
- Liked backlog: ~35,000 posts mined at 500/night ≈ 70 nights; first nightly deep batch mined 503 posts across 44 topics with 495/503 semantic coverage.
- A 9,800-word cross-topic playbook distilled from the work topics, ending in a ranked build order.

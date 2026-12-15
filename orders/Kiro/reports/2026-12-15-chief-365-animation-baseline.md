# Chief report - 365-animation goal: repo baseline and gap analysis
Date: 2026-12-15. Author: Kiro (orchestrator). Repo state read: `origin/main` = `5ed5f8f1`. Read-only analysis; no code or art changed.

## 1. Final status
- Baseline count and gap analysis: **REVIEW** (done, waiting for the owner's answers in section 9).
- Starting production of the 365 animations: **not started** (blocked on the definition of "one animation", question 1).

## 2. What was completed
No PRs merged for the analysis itself. This report is the only change (docs-only PR).

## 3. Evidence (VERIFIED = I ran it or read it; ASSUMED = estimate)
- VERIFIED: the repo has no mention of "365" and no mention of a beat studio, music studio or rhythm feature (searched `docs/ orders/ skills/ scripts/ tools/`). The goal is new; there is no existing roster to compare against.
- VERIFIED (parsed the manifests): animation registry today.
  | Source | Clips | 8-direction strips | Frames |
  | --- | --- | --- | --- |
  | `player_128.manifest.json` | 20 | 160 | 1599 |
  | `bandit_128.art.json` | 19 | 152 | 1048 |
  | Total character clips | 39 | 312 | 2647 |
  Player clips: idle, walk, run, sprint, jump, dodge, light1-3, dash_attack, charge, hit_react, knockback, death, and six `move_start/stop/pivot` (walk and sprint variants). Bandit has the same minus walk, jump and dodge, plus `kunai_guard` and `throw`. Only 22 distinct clip names exist across both.
- VERIFIED (file counts): effect and prop frames exist as PNG folders with no per-clip registry: Chidori (3 layers x 12), dust (8 clips x 8-9), substitution (5 clips), paper tag blast (121 files), tag bomb / smoke tag bomb / pouches / gourds under `assets/pickups`, water, waterlife, lights, mist, fire pillar, ashen fire, shrine under `assets/environment`.
- ASSUMED: about 30-40 more animated effect, prop and environment loops, so the repo holds roughly 70-80 animations if effects count. I did not enumerate them one by one.
- VERIFIED: character PNG source is 79 MB; the live `index.pck` is 21.4 MB and `index.wasm` 37.9 MB.
- ASSUMED: 365 character-style clips is about 9.4x today's 39. If the pck grows in proportion to character art, expect on the order of 100+ MB, which is too big for a browser build without atlases, trimming or on-demand loading. Needs a measurement before committing to it.

## 4. Live verification
URL https://kiotdstudios.github.io/shinobi-rush/ . `build-info.json` `commit_sha` = `5ed5f8f114c04af8b845bc32a6ad91b06847a080` = `origin/main` head (VERIFIED, fetched 2026-12-15). I did not open the game or take screenshots; this task is not runtime-visible.

## 5. Changes made outside code
- Created a local git worktree `c:\tmp\sr-kiro-analysis` from `origin/main` (reverse: `git -C c:\shinobi-rush worktree remove c:\tmp\sr-kiro-analysis`).
- Ran `git fetch origin --prune` in the shared clone `c:\shinobi-rush`. It is on Aki's branch `aki/editor-jade-bandit` (behind origin by 9). I did not switch, stash or modify it.

## 6. Findings and hazards
1. **Two registries.** `SpriteLibrary` only discovers `*.manifest.json` (the player). The bandit uses `bandit_128.art.json` and its own loader path, and the damage packs have separate `damage.art.json` files. At 365 clips this needs one schema and one registry, or every new character costs custom wiring.
2. **No roster or progress tracker** for animations. Counting required parsing JSON by hand. A single `animation_roster` file (clip, owner, status, directions, frames, integrated yes/no) is the minimum needed to track a 365 target.
3. **Partial directions exist.** `allow_partial_directions` lets proof-stage clips ship with fewer than 8 directions. If "animation" means 8-direction clip, these must be listed and not counted as done.
4. **Browser size and load time** (see section 3, ASSUMED).
5. **Nightly "Full browser regression" is flaky on one commit.** The four latest runs, all on the same SHA `5ed5f8f1`: success 12-12 00:02, failure 12-12 22:51, success 12-13, failure 12-15. The 12-15 failure is in the Web export step: `Couldn't find the given section "plugin" and key "version"`. `addons/weather_fx` has no `plugin.cfg`; I have NOT proven that this is the cause. This does not affect the live deploy, but it hides real regressions.
6. The shared clone is on another agent's branch and untracked tool files are lying in it. Use worktrees.

## 7. Judgment calls
- I counted "animation" as one named clip covering all its directions, because that is how the manifests define it. If you mean per-direction strips, 365 would be 2,920 strips (today 312), and about 25,000 frames at the current average of 8.5 frames per strip (today 2,647) (section 9, question 1).
- I used a worktree from `origin/main` and did not touch Aki's checkout.

## 8. Not verified
Whether "KIOTD beat studio" is a repo, tool or music feature (I could not find it). Real animation quality in the browser, GPU frame rate, memory on mobile, PixelLab credit balance (I did not call the PixelLab service, so no credits were spent), how many effect/environment loops exist exactly.

## 9. Questions for the chief (with my recommendation)
1. What counts as one of the 365? Recommendation: one named clip, with 8 directions where the thing is a character, and a single-direction loop for effects/props. Count characters and effects separately.
2. What is "beat studio"? A rhythm/music system that the animations should sync to, a new tool, or a new repo? I found nothing in `kiotdstudios/shinobi-rush`.
3. Over what period, and who produces them (Codex art department, PixelLab, or both)? Recommendation: Codex owns production; plan in batches of 20-30 clips with a gameplay-zoom check per batch.
4. Which characters get which clips? Recommendation: write the roster (player, bandit, 2-3 new enemy types, NPCs, effects) before generating anything.
5. Browser size budget? Recommendation: set a hard cap on `index.pck` (for example 60 MB), then pack frames into atlases.
6. May I fix the flaky nightly regression first? Recommendation: yes, small PR, because it will gate all 365 clips.

## 10. Comments
The pipeline for adding a clip is already sound (manifest, lazy loading, 128x128 lock, validators in CI). The risk is scale: registry split, build size and no tracker, not the tooling for a single clip.

## 11. Next steps
1. Answers to section 9.
2. I draft `animation_roster` (schema and first fill from the 39 existing clips) and a CI check that counts integrated clips.
3. Diagnose the flaky regression export step.
4. Measure pck growth by adding one test clip.

## 12. Where to look
- `assets/characters/player/player_128.manifest.json`, `assets/characters/bandit/bandit_128.art.json`
- `scripts/sprites/sprite_set.gd`, `scripts/sprites/sprite_library.gd`
- `docs/visuals/PIXELLAB_API_ART_PIPELINE.md`, `docs/visuals/CAMERA_AND_ART_DIRECTION.md`
- Failing run: https://github.com/kiotdstudios/shinobi-rush/actions/runs/49451703071

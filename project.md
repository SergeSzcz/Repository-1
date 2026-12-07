# project.md: «Мауглі в людських джунглях»

Read at the start of every session. Overrides MASTER_PROMPT_Mowgli_Series.md where they differ. Communicate in Ukrainian.

## Approved decisions
| Date | Decision |
|---|---|
| 2026-12-07 | Work in the Claude Code cloud session for now; may switch to the user's computer via Remote Control (desktop folder `mougli`). |
| 2026-12-07 | Visual style stays vintage gouache/watercolor as in the brief (not the cel look of the references). |
| 2026-12-07 | Captions: 1-2 words, ALL CAPS, white bold condensed, thin outline, ~3.5% frame height, ~78-80% from top. |
| 2026-12-07 | Channel handle not decided (idea: «Мауглі у світі людських джунглів»); use `@HANDLE` placeholder. |
| 2026-12-07 | Voices: the user's own 2 voice samples (rights confirmed by the user) for Mowgli and Kaa. |
| 2026-12-07 | Budget: before EVERY render or paid call, calculate the exact credits (Higgsfield) and characters (ElevenLabs) needed, show a line-item table, and ask. No per-episode cap set yet; credits are tight. |
| 2026-12-07 | Explanations run as voice-over over inserts without the hosts in frame (as in the «Фон Барон» reels); hosts in frame only for hook, interjection, callback, ending; at least 70% VO by duration. Reason: easier production and no lip-sync/voice sync problems. |

## Accounts (2026-12-07)
- Higgsfield Plus: 164.5 credits; last monthly grant 2026-11-17, next probably ~2026-12-16/17 (unconfirmed). Kling 4.0 = 2.5 cr/s, Nano Banana 2.1 = 2 cr/image.
- ElevenLabs Starter: 11,481 / 90,000 characters used; resets 2027-01-01.

## EP001 status
- Assets on the user's computer, Desktop folder `mougli` (voices, clips, output).
- Existing renders in `output/` do NOT match the voice (sync problem). Fix with the per-scene assembly method (audio = master clock) and by turning explanation shots into voice-over inserts.

## Format targets (from reference analysis, research/reference_analysis.md)
Shots 2.5-3 s (40-45 cuts), speech 2.0-2.3 words/s, -14 LUFS, 1:40-2:00.

## Lessons learned
- One long audio track + separately rendered clips = drift. Build and validate each scene, then concatenate.
- Speech generated inside video clips rarely matches the final voice: keep in-frame speech short and few.

## Changelog
- 2026-12-07: project.md created; master prompt written; reference reels analysed.

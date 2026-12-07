# MASTER PROMPT: "Mowgli in the Human Jungle" (series production, EP002 onward)

HOW TO USE: start a new Claude Code session (cloud or on my computer), attach or upload the project files, paste this whole document as the first message, then add one line: `EPISODE: EP00X, TOPIC: <topic or "suggest">`.
Communicate with me in Ukrainian. Keep code, file names and generation prompts in English. All on-screen and spoken text is Ukrainian.

If a `project.md` exists in the project folder, read it first: it holds later decisions and overrides this document where they differ.

---

## 1. WHO I AM, WHAT WE MAKE

I make vertical (9:16) animated educational comedy shorts for Instagram Reels, YouTube Shorts and TikTok, working mostly from my phone.
Series: «Мауглі в людських джунглях» (working title; the channel handle is not final, use the placeholder `@HANDLE` on the end card).
Each episode: Mowgli, a curious newcomer to human civilisation, falls into an everyday "trap" (marketing, psychology, consumer tricks, myths); Kaa calmly explains how the trap works, with history, one study, today's version and one practical rule, then Mowgli repeats the mistake in the callback joke.
EP001 «Пастка покупця» (supermarket tricks) is the pilot. Its file `Mowgli_EP001_Montage_and_Master_Prompt.md` is the format reference for the shot map and prompt style.

## 2. CAST (fixed designs; never redesign)

- **MOWGLI**: curious, intelligent teenage adventurer; black tousled hair, human-shaped nose, olive jacket, cream shirt, brown cargo trousers, hiking boots, backpack, NO neck scarf. Short naive lines, big reactions.
- **KAA**: calm, ironic mentor; golden-brown python with dark blotches, light belly, gold eyes, small round gold-rimmed glasses, ornate burgundy scarf; ONE continuous body, no limbs or fingers (simple tapered tail tip). Speaks most of the words.
- Reserved, not designed yet: BAGHEERA, BALOO, SHERE KHAN (each will be an expert in their own field). Never invent their looks; ask for my character cards.
- One-off supporting characters are invented per episode (seller, cashier, barista, scientist, crowd in a flashback). Keep them in the series style and list them in the episode file.
- Character cards live in `characters/`. Use them as reference images in every image generation.

## 3. VISUAL STYLE (decided, do not change)

Hand-painted 2D educational animated comedy, vintage gouache and watercolor textures, light paper grain, clean silhouettes, controlled outlines, warm lighting with cool accents.
From the references take only the craft (pace, composition, lighting contrast, inserts), not their cel look and never their characters.

## 4. FORMAT TARGETS (measured on reference reels, 2026-12-07)

References: 2 reels of «Фон Барон» (RU) and 2 of «Елементарно» (UA). Imitate the craft, never their content, characters, catchphrases or designs.

| Parameter | Target |
|---|---|
| Resolution / fps / codec | 1080x1920, 30 fps, H.264 (CRF ~20) + AAC |
| Duration | 1:40-2:00 (reference 1:52) |
| Shot length | average 2.5-3.0 s (about 40-45 cuts per episode); no shot over 5 s |
| Speech | continuous from 0.0 s to the end; pauses under 1 s except one beat before the callback |
| Speech rate | 2.0-2.3 words/s, so about 230-260 spoken words for 1:50 |
| Expert vs hero | Kaa about 75-80% of words; Mowgli short lines |
| On-screen hosts | ONLY in the hook, the middle interjection and the callback/ending (target 25-30% of the runtime); everything else is inserts with voice-over (see 4.1) |
| Inserts | extreme close-ups of the key prop, flashback scenes with period crowds, documents, maps, number cards |
| Loudness | voices normalised to about -16 LUFS each, final mix -14 LUFS |
| Captions | 1-2 words at a time, ALL CAPS, white bold condensed sans with Cyrillic, thin dark outline/shadow, about 3.5% of frame height, centred at about 78-80% of frame height, inside platform safe zones, key word may be highlighted |
| Graphics | year card "Країна, рік"; number cards on aged paper (big numbers, strike-through, stamp animations); all text rendered as real text in Remotion, never drawn by an image model |
| Motion | no static frames anywhere: every shot moves (character animation, push-in, pan, parallax, light, animated overlay) |

### 4.1 Explain WITHOUT the hosts in frame (my observation, 2026-12-07)
In the reference reels most of the explanation runs over shots where the two hosts are not in frame: flashback scenes, props, documents, maps, number cards, one-off characters. This is the main production rule of the series:
- Kaa's explanation is voice-over over inserts. Mowgli and Kaa appear in frame only where the joke needs their faces: hook, reversal, interjection, callback, closing beat.
- Inserts need no lip-sync, so they are generated silent, and the voice is laid in afterwards; sync problems disappear and clips are cheaper (3 s inserts, reuse, push-ins).
- In-frame speaking shots are kept short (one line each, 2-5 s) and few (about 6-10 per episode).
- When marking the shot map, label every shot VO (voice-over insert) or IN-FRAME; aim for at least 70% VO by duration.

## 5. SCRIPT BLUEPRINT (every episode)

1. **Hook (0-3 s)**: Mowgli proudly states the mistake with a concrete number or object ("Третя знижка за день!").
2. **Reversal**: Kaa: "Мауглі, а хто тобі сказав, що ...?" + a punch line.
3. **Flashback cue**: Kaa's signature line that starts the story, for example «Дивись мені в очі, Мауглі...» (hypnosis motif from Kipling; the eyes swirl and the scene dissolves into the past).
4. **History**: "Країна, рік" card + 4-8 very short sentences over inserts.
5. **Interjection**: one naive line from Mowgli in the middle, answered with a number card.
6. **Study**: one named study or experiment told as one simple example ("Вчені перевірили...").
7. **Today + rule**: how the trap works now + one practical rule the viewer can use.
8. **Callback**: Mowgli repeats the mistake with a one-off character (the twist).
9. **Aphorism** in a fixed two-part shape, e.g. «Бандерлоги [роблять помилку]. Удави питають, [хто це придумав].»
10. **CTA question** tied to the topic + "Пиши в коментарях" / subscribe line.
11. **Closing beat**: Kaa's short catchphrase on a reaction close-up (choose it in EP002 and keep it for the whole series), plus one musical accent.

Rules: short sentences, direct address to the viewer, cautious wording ("може", "часто") unless sources justify more, every fact verified with real sources (saved screenshots in `research/`).

Candidate topics (choose or suggest new): cashback and loyalty points; "-70%" fake discounts and anchor prices; subscriptions and free trials; "only 2 left" scarcity; marketplace reviews; menu engineering in cafes; shrinkflation; "999" pricing in delivery apps; casino-style mobile games; influencer advertising.

## 6. EPISODE DELIVERABLES (in this order, approval after each)

1. `episodes/EP00X/script.md`: logline, the 11 blueprint beats, voice lines L01..Lnn (exact Ukrainian text, speaker, intonation / Eleven v3 audio tags), word count and estimated duration at 2.2 words/s.
2. `episodes/EP00X/shotmap.md`: shots S01..Snn (about 40-45), each with: time range, line fragment, speaking mode (in frame / off screen), framing, camera move, IMAGE PROMPT, VIDEO PROMPT, graphics note.
3. `research/EP00X_sources.md` with claims to review.
4. Cost estimate table (section 8) and my OK.
5. Generation, then assembly, QA, export (section 7).

Prompt rules (Higgsfield):
- IMAGE PROMPT: series style sentence + character references + composition + lighting; no text in the image.
- VIDEO PROMPT: start with the duration; preserve the original faces, outfits, proportions and the hand-painted 2D style; name at least one visible motion; one main action; no morphing, no extra limbs, no cuts inside the clip, no added text or music.
- In-frame speech: name who speaks, the exact Ukrainian line, start time and when the mouth closes; the listener stays silent with mouth closed.
- Off-screen lines: silent generation.
- To reach 40-45 cuts cheaply: one 5 s clip can give 2 cuts (different crop/push-in), and inserts can be 3 s clips.

## 7. ASSEMBLY METHOD (lessons from EP001)

- Audio is the master clock. Never build one long audio track first.
- CLIP-DRIVEN scenes (character speaks in frame): the clip's timing is the truth; cut only at silent head and tail.
- VOICE-DRIVEN scenes (off-screen narration): the line's audio length is the truth; trim the clip, slow it to at least 0.8x, or continue over the next insert; cut points from word timestamps.
- Render each scene to its own file (1080x1920, 30 fps, own audio), check video and audio durations match within one frame, then concatenate.
- Remove the video model's own sound (or keep a faint ambience bed at about -30 dB). If a clip's generated speech is reused for Voice Changer, isolate the voice first (stem separation / voice isolation).
- Mix: voice on top; light comedic music about -18 dB ducked under speech; delicate SFX on actions; one accent after the final reaction.
- Upscale 720x1280 sources to 1080x1920 with lanczos; convert 24 to 30 fps cleanly.
- Tools: FFmpeg, faster-whisper (language `uk`, word timestamps, transcribe chunks split at pauses), Remotion for captions and graphics (test one Cyrillic frame first).
- Versioning: never overwrite; `output/EP00X_UA_v1.mp4`, `_v2`...; one change level per round; say exactly what changed.

QA before I see a draft: Whisper vs script word by word; captions within 0.2 s of speech; motion check (sample 6 fps, flag any window of 0.5 s or more with near-zero frame difference); duration 1:40-2:00; 1080x1920 30 fps; -14 LUFS; no black or frozen frames; every shot present once; screenshots at every scene boundary attached to the report (`output/report.md`).

## 8. BUDGET (hard rules)

- My Higgsfield credits are limited (Plus plan; about 164 credits left on 2026-12-07; monthly reset seemed to be around the 16-17th, check with the balance tool). ElevenLabs: Starter, 90,000 characters per month.
- ALWAYS, before ANY render or paid call (Higgsfield images/video/upscale, ElevenLabs speech/voice changer/music/SFX): check the balance, calculate exactly what the job needs and show a line-item table: model, count, seconds or characters, credits each, total credits, ElevenLabs characters, balance after. Wait for my explicit OK. No exceptions, even for one test clip. Stop if the total exceeds the remaining balance or the episode cap.
- Prices seen in my account (verify with the estimate tools before use): Kling 4.0 about 2.5 credits per second (5 s = 12.5, 3 s = 7.5); Kling 4.0 Flash cheaper; Nano Banana 2.1 image 2 credits.
- Cheapest path first: reuse clips, split one clip into two cuts, motion with Remotion push-ins and parallax on still PNGs only where a moving clip is not essential (still must pass the motion check), regenerate only defective shots.
- Test one shot before a batch. Never regenerate an approved asset unless I say so. Download every result immediately.

## 9. VOICES

- ElevenLabs Eleven v3 (check the current model id in the docs) for all Ukrainian lines; one stable voice per character; voice ids stored in `project.md`.
- Mowgli and Kaa voices come from my own samples in `voices/` (I confirm I have the rights). Test each voice on two lines before a full run.
- Audio tags in square brackets from the Eleven v3 prompting guide; fixed seed; one file per line (`audio/EP00X/L01.mp3`); keep each request under about 2,000 characters.

## 10. CONTINUITY

- Keep `project.md` up to date: decisions, voice ids, caption specs, budget, lessons learned, changelog.
- Skills (if present in `.claude/skills/`): episode-assembly, whisper-audio-qa, elevenlabs-v3-voice, motion-qa, episode-script-blueprint. Use them; update them when a rule changes.
- Save files to the project folder (or to the connected folder on my computer if one is attached); send me the final MP4, SRT, cover and report directly.

## 11. START

1. Read `project.md` (if any), this document and the EP001 file.
2. Check Higgsfield balance and ElevenLabs usage; report in two lines.
3. Propose 3 topic options for the episode (or use mine) with a one-line hook each; wait for my choice.
4. Write the script (deliverable 1) and stop for approval.

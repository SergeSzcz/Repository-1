---
videomd: 1
name: reel2
description: 'A black cat secretly leads a gang of neighbourhood cats at night to defeat a shadow that eats the street lights and the sleepers'' dreams, then every cat sneaks home before its human wakes Made with (inferred): AI-generated video 100%, code / template render 0%'
source:
  file: reel2.mp4
  sha256: 41ff6080f1211f7dfcf3831b14678778af0f8cc68b75fd8f848561bb7e6b4943
  duration: 175.75
  size: 1916x1078
  fps: 24.0
  aspect: '16:9'
shots: 59
lang: en
made_mix:
  ai_video: 0.9969
  code_render: 0.0031
confidence: 0.722
readers:
- tools
- agent
open_questions: 3
generator:
  name: rea-video
  version: 0.1.0
---

# reel2.mp4

**Verdict** (inferred): Mixed production: AI-generated video 100% + code / template render 0%; overlays: animated sticker / GIF, styled text, text labels, static graphics, static sticker, subtitles, title (composited in code / an editor); audio: music 89.1BPM (to confirm, leaning stock library music) + 9 sound effects; packaging: 4 subtitle lines, styled text ×7, text labels ×21, stickers / GIFs ×2, 5 sound effects land on text / sticker pops
**What it says**: A black cat secretly leads a gang of neighbourhood cats at night to defeat a shadow that eats the street lights and the sleepers' dreams, then every cat sneaks home before its human wakes
**Narrative**: #59 deliver the conclusion
**Made with** (inferred, by duration): AI-generated video 100%, code / template render 0%
**Remake**: 58 AI video shots → 21 generation units, 21 MiniMax H3 / H3 Max calls; code render / screen capture 1 shot → 1 code project

## Next steps

- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again
- Code-rendered shots are best rebuilt in code by a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series), optionally on HyperFrames or Remotion, from the rhythm and key frames in `video/rhythm.md`; `rea-video code-remake <this dir>` only makes a quick draft for particles / data-visualisation pictures
- AI shots: prompts are in the generation units of `video/remake.md`; for automatic generation use Capsule Cinema: `scripts/remake_reference.py prepare <this dir>`, then `run <jobs.json> --dry-run` (paid: ask the user first)

## Open questions

- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were found on the separ…
- music source to confirm: most likely stock library music (60%); how to check is under “Sound”
- 2 stickers / GIFs need a look to confirm they were added in post (crops under packaging/): sticker_02 89.1s, sticker_03 128.3s

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 2804 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 133 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 86 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 556 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 2880 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/packaging.md | 1601 | Packaging · subtitles, styled text, stickers, picture-in-picture: timing and style
video/remake.md | 11710 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 551 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 207796 | Full raw data · for programs; a model rarely needs it
shots/ | - | contact sheet, first and last frame of each shot · checking by eye
storyboard.jpg | - | storyboard of the whole video · the whole video at a glance
stems/ | - | voice, music and effects stems · listening, remaking the sound
sfx/ | - | a clip of each sound effect · finding matching effects
packaging/ | - | subtitle files, packaging timeline, sticker frames · remaking subtitles and packaging
frames/ | - | picture scenes: full-size frames, the drawn layer cut out and sampled, measurements · remaking rendered pictures
audio.png | - | waveform and beat chart · seeing the rhythm
```

## How to read

- One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
- `story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
- Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).
- What is “seen” can be checked against the frames; what is “inferred” is the tools' and image readers' judgement, with the basis in each shot file. When they disagree, trust the frames.

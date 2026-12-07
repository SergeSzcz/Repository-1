---
videomd: 1
part: remake
tokens: 4917
---

## Remake plan

### Step by step

This is a motion-graphics explainer. Do the steps in this order; the detail for each is in the matching subsection below.

1. **Write the content**: write yours in the same 8 steps as the original (narrative line under “Content and structure”)
2. **Collect material**: the real material in the picture (live footage, UI screenshot) needs the original files, listed under “What to prepare”
3. **Voice**: where the original voice comes from is to confirm; record it yourself or use TTS
4. **Motion graphics**: have the agent make an editable first version and change the text and pictures on top of it rather than starting from scratch; the first version is only a start, where it differs from the original is under “Code build”
5. **Subtitles and styled text**: import `packaging/subtitles.srt` and replace the words; timing and style under “Packaging layer”
6. **Music**: find a track at the same tempo and mood (source: to confirm, about 110 BPM, A minor)
7. **Sound effects**: 9; place similar ones from a library at the times under “Sound”
8. **Put it together and compare**: hand the shots you made to the agent; it places them on the original timeline, keeps the original where yours are missing, and renders a side-by-side comparison with the original

**2 AI video shots → 2 generation units, 2 MiniMax H3 / H3 Max calls; live action 1 shot → 1 scene, 1 camera setup; code render / screen capture 9 shots → 1 code project**

### Generation units

- **How it is generated**: multi-shot from key frames

| Part | Shots | Time | Length | Prepare |
|---|---|---|---|---|
| G1 | #1 | 0.0–4.3s | generate 5s, trim to 4.3s | reference images |
| G2 | #3 | 9.7–14.5s | 4.7s | reference images |

**Why it is split this way**

- Grouping: consecutive shots share a call where they fit, ≤10s per call, ≤4 shots; a long stretch is cut at a scene change first
- Inputs: the model also takes reference video, but key frames are used here: one key frame per shot fixes composition and look, swapped-in things get their own images
- Audio: the model can generate action sound effects and ambience along with the picture; the voice was recorded by a person: record it separately and mix it in rather than having the video model speak, so copy and timing stay editable
- Packaging: the subtitle, text label on the generated shots is post-production packaging: keep it out of the prompts (erased from source references) and lay it back on from the packaging timeline after generation

**Frames to make first (2)**

When swapping people or products, or switching to shot-by-shot image-to-video, prepare each shot's first frame as below:

| Shot | Role | How | Reference images | Save as |
|---|---|---|---|---|
| #1 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_001_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot001.png` |
| #3 | first frame | text-to-image (or low-denoise I2I from source frame) | `shots/shot_003_first.jpg` (source first frame: composition and style reference) | `remake/redrawn/shot003.png` |

- **#1 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject in the upper middle of the frame. Creator reacts; overlay "HOW TO DO THIS"; AI clip of wizard kids and troll in the middle
- **#3 first frame (text-to-image (or low-denoise I2I from source frame))**
  - Image prompt: Vertical 9:16. medium close-up, subject in the upper right of the frame. Creator reacts; wizards walking across stairs bridge

**G1 · shots #1 · 4.3s**

- reference images: source frames of shots #1 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; soft frontal light, warm tones, background sharp.
[Shot 1] Creator reacts; overlay "HOW TO DO THIS"; AI clip of wizard kids and troll in the middle (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**G2 · shots #3 · 4.7s**

- reference images: source frames of shots #3 (subtitles erased)

Draft prompt (in MiniMax H3 / H3 Max's layout; check it and put the final into remake/prompts.json before generating):

```text
integrated_multimodal_description: Generate the shots below in order in one go, hard cuts between them; each shot takes composition, size and camera from its source frame image. Vertical 9:16; soft frontal light, warm tones, background sharp.
[Shot 1] Creator reacts; wizards walking across stairs bridge (composition: <Picture 1>)
overall_soundscape: Only the natural sounds of the actions on screen.
non_diegetic_music: N/A
```

**Prompt guides for MiniMax H3 / H3 Max**

- https://huggingface.co/MiniMaxAI/MiniMax-H3/raw/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md
- https://huggingface.co/MiniMaxAI/MiniMax-H3/raw/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md
- https://platform.minimax.io/docs/api-reference/video-generation-v2-create
- https://docs.comfy.org/tutorials/video/minimax/minimax-h3-prompt-guide.md
- https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/SKILL.md
- https://fuser.studio/articles/minimax-h3-prompt-guide
- https://fal.ai/learn/devs/minimax-h3-prompting-guide

### Shooting scenes

Shoot every shot of one scene before moving to the next; within a scene, shoot the wider sizes first and the close-ups last so the lighting is set only once. Leave about 1s of handle at both ends of every take.

**S1**: shots #2 (5.43s on screen); Creator reacts to knight stepping out of painting
- Lighting: soft frontal light (flat light), key light frontal, warm (about 3000–4000K)
- Setup medium close-up · fixed camera (tripod / mount / on the desk) · static: shots #2, 5.43s on screen, shoot about 7.4s

### Code composition

Have a strong coding model (such as Claude Opus 5.5 or later, or the Gemini 4 series) rebuild it in code as one project, optionally on an HTML video framework such as HyperFrames or Remotion: cuts, transitions and each shot's key frames from "Rhythm and key frames", layout, colours and elements from the scenes below. Text and UI are 100% controllable, changing copy is a data change.

- Part 1: shots #4–#12 (14.5–50.5s)

Remake assets (all in the report folder; hand them over together with the data below to whoever writes the code, or to an LLM):
- `shots/shot_XXX_first.jpg` / `_last.jpg`: first / last frame of each shot at full size, for layout, type size and margins
- `shots/shot_XXX_strip.jpg`: key frames about every 0.5 s, to follow the animation
- `shots/shot_XXX_elements.jpg` and `_el_NN.jpg` / `_st_NN.jpg` / `_ly_NN.jpg`: full-size crop of every element once settled, numbered as in the motion timeline; redraw shapes from them, cut out icons, logos and illustrations that cannot be redrawn
- `packaging/overlays.ass`, `packaging/timeline.json`: timing, position and colour of the text

How to build the pictures (by the measured picture type):
- kinetic type: Word-by-word spring() entrances (offset + scale + opacity), highlight boxes on key words; match font, size and leading from the frame

| Shot | Time | Build | Picture | Camera | Colours | On-screen text |
|---|---|---|---|---|---|---|
| #4 | 14.5–17.1s | kinetic type | Paper card "DAY 02" with clip photo | pull out 1%/s, picture drifts up | ground #e7e3d9 · #181818 #594e4c #353234 #d1c7bd · drawn #181616 #343132 #bc997f #5e5753 | DAY 02 / episode 2 |
| #5 | 17.1–20.7s | kinetic type | "DAY 02 becoming an AI animator" title card | push in 2%/s, picture drifts up | ground #e7e3d9 · #f3c2cb #aad3b0 #f6d55a #b6aca3 · drawn #a29c93 #3e352c #f5cc5d #f76723 | to make animations / an art degree / you don't need |
| #6 | 20.7–24.7s | kinetic type | "you don't need a studio to make animations" | static frame, elements move inside it | ground #e6e1d8 · #796a59 #594f42 #c3bab2 #a68872 · drawn #463c32 #86644e #1c1c16 #af9e92 | brands / brands pay / brands pay for |
| #7 | 24.7–25.3s | kinetic type | "brands pay for" + "This one was made" with Midjourney and Seedance 2.5 sticky notes | static frame, elements move inside it | ground #e6e1d8 · #b08667 #e8c3c3 #624937 #baaa9e · drawn #574738 #1a1713 #9e4a28 #a99485 | brands pay for |
| #8 | 25.3–36.4s | kinetic type | Step 1: Midjourney — "French 2D animation style", style reference 50%, 16:9, wizard reference | static frame, elements move inside it | ground #e3ded5 · #bbd9eb #aeb5b8 #f7f6f4 #d89f71 · drawn #8f9395 #fbf8f5 #302d2e #da8656 | Step / Step 1: |
| #9 | 36.4–39.2s | kinetic type | Transition to dark grid, "Step 2" | static | ground #13111a · #26232e #35323f #423f4e #585360 · drawn #5b5461 #87818b #d3cdca | Seedance / Step 2: / Seedance 2.5 |
| #10 | 39.2–42.5s | kinetic type | "Step 2: Seedance 2.5" with shot cards flying in | push in 1%/s | white | Step 2: / Seedance 2.5 |
| #11 | 42.5–43.8s | kinetic type | Shot cards: SHOT1 the knight / SHOT2 the moon / SHOT3 the hole with one-sentence prompts | push in 1%/s, picture drifts up | white | and the troll slams into stone. / and leans out of his frame. / the string to read by. / Seedance 2.5 |
| #12 | 43.8–50.5s | kinetic type | Cards + "dragon", "your own story", "Comment MAGIC to get all the prompts" | static frame, elements move inside it | white | dragon / a painted knight blinks awake, / picks a poppy from his meadow / and leans out of his frame. / the string to read by / the string to read by. |

Per-shot motion timeline (measured: positions in % of frame width / height, colours sampled once the element settles; read together with the key-frame strip)

**Motion #4 14.5–17.1s · 4 events**

- Ground #e7e3d9; other main colours #181818 #594e4c #353234 #d1c7bd; drawn layer #181616 #343132 #bc997f #5e5753
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- S1. never moves: horizontal line · x 0%–27%, y 0%–1% · #fe6119 · [crop](shots/shot_004_st_01.jpg)
- S2. never moves: horizontal line · x 36%–100%, y 0%–1% · #3b332f · [crop](shots/shot_004_st_02.jpg)
- [crop L1](shots/shot_004_ly_01.jpg) [crop L2](shots/shot_004_ly_02.jpg) · Continuous layer: 29% of the frame moves through the whole shot (x 4%–100%, y 5%–98%), e.g. drifting gradients, particle flow, breathing glow
1. 14.53–14.73s · bottom (x 0%–100%, y 52%–86%) · changes, moves upward, linear · #e8e3d8 · text “DAY 02 / becoming / an” · [crop](shots/shot_004_el_01.jpg)
2. 14.67–15.07s · middle left (x 2%–60%, y 25%–50%) · appears, slides rightward, ease-out · #3e4244 · [crop](shots/shot_004_el_02.jpg)
3. 14.67–15.33s · middle right (x 82%–98%, y 26%–50%) · appears, unfolds upward (draw-on / grow / wipe), ease-out · #d3c3bb · [crop](shots/shot_004_el_03.jpg)
4. 15.47–17.00s · bottom (x 7%–98%, y 50%–91%) · changes, moves rightward, ease-in-out · #cebeb2 · text “DAY 02 / becoming / an” · [crop](shots/shot_004_el_04.jpg)

**Motion #5 17.1–20.7s (whip pan in) · 7 events**

- Ground #e7e3d9; other main colours #f3c2cb #aad3b0 #f6d55a #b6aca3; drawn layer #a29c93 #3e352c #f5cc5d #f76723
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- S1. never moves: shape / text block · x 0%–9%, y 0%–1% · #fd6119 · [crop](shots/shot_005_st_01.jpg)
- [crop L1](shots/shot_005_ly_01.jpg) [crop L2](shots/shot_005_ly_02.jpg) · Continuous layer: 10% of the frame moves through the whole shot (x 0%–100%, y 5%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 17.17–17.30s · bottom right (x 51%–84%, y 98%–100%) · disappears, instant · #b8b1a7 · [crop](shots/shot_005_el_01.jpg)
2. 19.23–20.57s · middle (x 51%–64%, y 50%–59%) · changes, moves leftward, ease-in-out · #ede8dd · [crop](shots/shot_005_el_02.jpg)
3. 20.03–20.57s · middle left (x 0%–53%, y 50%–71%) · appears, slides rightward, linear · #d0c5b7 · text “an art degree” · [crop](shots/shot_005_el_03.jpg)
4. 20.03–20.63s · middle left (x 2%–13%, y 51%–60%) · appears, linear · #c5b59f · [crop](shots/shot_005_el_04.jpg)
5. 20.30–20.63s · bottom (x 22%–64%, y 72%–78%) · appears, unfolds rightward (draw-on / grow / wipe), ease-in · #e6c4b0 · text “to make animations” · [crop](shots/shot_005_el_05.jpg)
6. 20.43–20.63s · middle left (x 0%–22%, y 36%–59%) · changes, moves leftward, ease-in · #ddd4c8 · [crop](shots/shot_005_el_06.jpg)
7. 20.57–20.63s · bottom (x 13%–96%, y 98%–100%) · appears, instant · #e5d6ba · [crop](shots/shot_005_el_07.jpg)

**Motion #6 20.7–24.7s (slide in) · 8 events**

- Ground #e6e1d8; other main colours #796a59 #594f42 #c3bab2 #a68872; drawn layer #463c32 #86644e #1c1c16 #af9e92
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- [crop L1](shots/shot_006_ly_01.jpg) [crop L2](shots/shot_006_ly_02.jpg) · Continuous layer: 40% of the frame moves through the whole shot (x 0%–100%, y 0%–96%), e.g. drifting gradients, particle flow, breathing glow
1. 20.77–20.90s · top left (x 0%–53%, y 0%–11%) · changes, moves upward, instant · #ebe4d9 · text “brands pay for” · [crop](shots/shot_006_el_01.jpg)
2. 20.77–22.77s · top left (x 0%–11%, y 12%–22%) · appears, slides upward, ease-in-out · #e4ddd2 · [crop](shots/shot_006_el_02.jpg)
3. 20.77–22.10s · middle right (x 47%–100%, y 36%–65%) · changes, moves rightward, ease-in-out · #8e715d · text “Seedance 2.5” · [crop](shots/shot_006_el_03.jpg)
4. 20.77–20.90s · bottom right (x 82%–89%, y 90%–96%) · disappears, instant · #c2b7ae · [crop](shots/shot_006_el_04.jpg)
5. 20.77–20.83s · bottom (x 16%–51%, y 99%–100%) · disappears, instant · #e2dab4 · [crop](shots/shot_006_el_05.jpg)
6. 21.90–22.63s · middle right (x 80%–91%, y 38%–44%) · disappears, moves leftward, ease-in-out · #6f694c · [crop](shots/shot_006_el_06.jpg)
7. 23.10–24.43s · middle (x 9%–100%, y 26%–76%) · changes, unfolds rightward (draw-on / grow / wipe), ease-in-out · #a2a79d · text “This one / with / Midjourney” · [crop](shots/shot_006_el_07.jpg)
8. 23.23–24.63s · top (x 0%–100%, y 0%–24%) · changes, moves rightward, ease-in-out · #c9bdb3 · text “brands / brands pay / brands pay for” · [crop](shots/shot_006_el_08.jpg)

**Motion #7 24.7–25.3s · 0 events**

- Ground #e6e1d8; other main colours #b08667 #e8c3c3 #624937 #baaa9e; drawn layer #574738 #1a1713 #9e4a28 #a99485
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- S1. never moves: shape / text block · x 0%–88%, y 52%–79% · #e8e3d8 · [crop](shots/shot_007_st_01.jpg)
- S2. never moves: shape / text block · x 93%–100%, y 55%–62% · #e9e2d8 · [crop](shots/shot_007_st_02.jpg)
- S3. never moves: shape / text block · x 0%–6%, y 77%–79% · #e6dfd1 · [crop](shots/shot_007_st_03.jpg)
- [crop L1](shots/shot_007_ly_01.jpg) [crop L2](shots/shot_007_ly_02.jpg) · Continuous layer: 16% of the frame moves through the whole shot (x 0%–100%, y 0%–91%), e.g. drifting gradients, particle flow, breathing glow

**Motion #8 25.3–36.4s (blur in) · 4 events**

- Ground #e3ded5; other main colours #bbd9eb #aeb5b8 #f7f6f4 #d89f71; drawn layer #8f9395 #fbf8f5 #302d2e #da8656
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- S1. never moves: horizontal line · x 33%–53%, y 66%–67% · #b9dbf0 · [crop](shots/shot_008_st_01.jpg)
- S2. never moves: shape / text block · x 67%–80%, y 66%–67% · #b6d5ea · [crop](shots/shot_008_st_02.jpg)
- [crop L1](shots/shot_008_ly_01.jpg) [crop L2](shots/shot_008_ly_02.jpg) · Continuous layer: 16% of the frame moves through the whole shot (x 0%–100%, y 10%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 25.37–25.43s · bottom (x 24%–87%, y 96%–100%) · disappears, instant · #adb7b9 · [crop](shots/shot_008_el_01.jpg)
2. 25.43–26.63s · bottom (x 7%–76%, y 69%–73%) · changes, unfolds upward (draw-on / grow / wipe), ease-in-out · #b9dbf0 · text “I found a / references / references online in” · [crop](shots/shot_008_el_02.jpg)
3. 30.17–30.23s · top (x 0%–100%, y 0%–30%) · changes, instant · #a6abac · text “Step / Step 1: / Midjourney” · [crop](shots/shot_008_el_03.jpg)
4. 33.90–34.23s · bottom (x 0%–89%, y 95%–100%) · disappears, moves rightward, ease-in · #c09a70 · [crop](shots/shot_008_el_04.jpg)

**Motion #9 36.4–39.2s (blur in) · 7 events**

- Ground #13111a; other main colours #26232e #35323f #423f4e #585360; drawn layer #5b5461 #87818b #d3cdca
Element crops (numbers match the motion list below; L = the continuously moving layer mid-shot and at the end, S = elements that never move), full-size files in `shots/`:

- [crop L1](shots/shot_009_ly_01.jpg) [crop L2](shots/shot_009_ly_02.jpg) · Continuous layer: 66% of the frame moves through the whole shot (x 0%–100%, y 0%–100%), e.g. drifting gradients, particle flow, breathing glow
1. 36.50–36.63s · top (x 0%–100%, y 0%–15%) · disappears, moves rightward, instant · #585451 · text “Step 2:” · [crop](shots/shot_009_el_01.jpg)
2. 36.50–36.63s · bottom (x 0%–100%, y 85%–99%) · disappears, instant · #6a6767 · [crop](shots/shot_009_el_02.jpg)
3. 38.23–38.70s · top (x 0%–100%, y 0%–19%) · changes, moves leftward, ease-in · #3a363d · text “Step 2: / Seedance 2.5” · [crop](shots/shot_009_el_03.jpg)
4. 38.37–38.77s · middle (x 0%–100%, y 35%–50%) · changes, moves rightward, linear · #433e4d · [crop](shots/shot_009_el_04.jpg)
5. 38.37–38.83s · bottom (x 0%–100%, y 82%–100%) · changes, moves leftward, linear · #1c1924 · [crop](shots/shot_009_el_05.jpg)
6. 38.50–38.97s · top left (x 13%–38%, y 16%–19%) · appears, ease-out · #49434d · [crop](shots/shot_009_el_06.jpg)
7. 39.03–39.17s · middle (x 0%–100%, y 31%–50%) · appears, slides rightward, instant · #d3cdc9 · [crop](shots/shot_009_el_07.jpg)

**Motion #10 39.2–42.5s (wipe in) · 0 events**

- No element motion measured (still picture or only slight changes)

**Motion #11 42.5–43.8s · 0 events**

- No element motion measured (still picture or only slight changes)

**Motion #12 43.8–50.5s · 0 events**

- No element motion measured (still picture or only slight changes)

### Real material in the picture (the original files are needed)

2 shots, 16.57s (33%) contain real material (screen recordings, screenshots, photos, embedded video); a model cannot stand in for them:

- **live footage** (whole frame): shots #2, 5.4s in all
- **UI screenshot** (part of the frame x6% y48% w87% h15%): shots #8, 11.1s in all

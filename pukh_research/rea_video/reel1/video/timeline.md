---
videomd: 1
part: timeline
shots: 12
tokens: 1072
---

# Timeline

One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
`story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).

```videomd-timeline
#01 0.0-4.3 | story grab attention, Show the finished AI cartoon + p… | seen Creator reacts; overlay "HOW TO DO THIS"; AI clip of wizard … | camera static | overlay text, graphic | made~ AI-generated video 59% · runner-up AI avatar (talking head) 24% | material~ AI-generated | remake AI generation · G1 | flag low confidence,to confirm,disputed
#02 4.3-9.7 | story grab attention, Wow moment of the animation | seen Creator reacts to knight stepping out of painting | camera static (subject moves) | transition jump cut | overlay subtitle, text, graphic | made~ live action 45% · runner-up AI-generated video 37% | material~ the user's real material: live footage | remake reshoot · S1 | flag low confidence
#03 9.7-14.5 | story More examples of the cartoon | seen Creator reacts; wizards walking across stairs bridge | camera static (subject moves) | transition jump cut | overlay subtitle, text, graphic | made~ AI-generated video 68% · runner-up AI avatar (talking head) 20% | material~ AI-generated | remake AI generation · G2 | flag to confirm,disputed
#04 14.5-17.1 | story Series format: day 2 of becoming an AI animator | seen Paper card "DAY 02" with clip photo | camera smooth move | made~ code / template render 80% · runner-up AI-generated video 13% | material~ rendered by the creator | remake code render · Part 1
#05 17.1-20.7 | story Title | seen "DAY 02 becoming an AI animator" title card | camera smooth move | transition whip pan 0.2s | made~ code / template render 81% · runner-up AI-generated video 13% | material~ rendered by the creator | remake code render · Part 1
#06 20.7-24.7 | story add information, Value proposition | seen "you don't need a studio to make animations" | camera handheld shake | transition slide 0.4s | made~ code / template render 83% · runner-up AI-generated video 10% | material~ rendered by the creator | remake code render · Part 1
#07 24.7-25.3 | story Tools used | seen "brands pay for" + "This one was made" with Midjourney and S… | camera handheld shake | transition jump cut | made~ code / template render 76% · runner-up AI-generated video 16% | material~ rendered by the creator | remake code render · Part 1
#08 25.3-36.4 | story add information, How keyframes were made | seen Step 1: Midjourney — "French 2D animation style", style refe… | camera smooth move | transition blur | made~ code / template render 86% · runner-up 3D render 9% | material~ mixed (includes real material): UI scree… | remake code render · Part 1
#09 36.4-39.2 | story add information, Step 2 intro | seen Transition to dark grid, "Step 2" | camera static | transition blur 0.3s | made~ code / template render 77% · runner-up AI-generated video 16% | material~ rendered by the creator | remake code render · Part 1
#10 39.2-42.5 | story add information, Animation tool | seen "Step 2: Seedance 2.5" with shot cards flying in | camera smooth move | transition wipe 1.2s | made~ code / template render 73% · runner-up AI-generated video 19% | material~ rendered by the creator | remake code render · Part 1
#11 42.5-43.8 | story add information, Prompt format: one sentence per… | seen Shot cards: SHOT1 the knight / SHOT2 the moon / SHOT3 the ho… | camera smooth move | made~ code / template render 69% · runner-up AI-generated video 23% | material~ rendered by the creator | remake code render · Part 1
#12 43.8-50.5 | story call to action, Comment-to-get-prompts CTA | seen Cards + "dragon", "your own story", "Comment MAGIC to get al… | camera smooth move | made~ code / template render 70% · runner-up AI-generated video 21% | material~ rendered by the creator | remake code render · Part 1
```

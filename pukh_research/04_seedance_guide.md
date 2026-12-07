# Як робити мульти як у рілі 1: Seedance 2.5 замість «картинка → Kling по 3 с»

## Чому в нас виходить гірше (головні причини)

| | Автор рілу 1 | Ми (серія 1) |
|---|---|---|
| Модель | **Seedance 2.5**: 15–30 с за один прогін, **кілька планів із монтажем усередині** | Kling 4.0: кожен план окремо, 3–4 с |
| Зв'язність | Модель сама тримає героїв, світло й рух від плану до плану | 18 окремих кліпів, кожен «оживлений» сам по собі → ефект слайд-шоу, рух не продовжується між склейками |
| Герої | Референс-картинки персонажів підв'язані в кожному прогоні (`@Image 1`) | Кожен кадр — нова картинка, дрібниці «пливуть» |
| Стиль | `French 2D animation style`: чиста лінія, плоский колір — моделі анімують його найкраще | Туш + акварель на папері: текстура паперу й акварельні плями «кип'лять» і мерехтять у відео |
| Промпт | 1 речення = 1 дія + фізичний наслідок | Довші описи кадру (стиль, світло) замість дії |
| Звук | Seedance одразу генерує SFX під дію | SFX підставляли вручну |

**Висновок:** різниця не в тому, що промпти «погані». Ми робимо мультик інструментом для окремих кліпів, а автор — інструментом
для сцен. Seedance 2.5 **є у вашому Higgsfield** (і Seedance 2.5 Flash).

## Ціна (перевірено в Higgsfield, 2026-12-07)

| Модель | 1 с | 15 с | Серія 55 с |
|---|---|---|---|
| Kling 4.0 720p (зараз) | 2,5 кр | 38 | ≈138 |
| **Seedance 2.5 Flash 720p** | 5 кр | 75 | ≈275 |
| **Seedance 2.5 720p** | 7 кр | 105 | ≈385 |
| Seedance 2.5 **чернетка 480p** | 3 кр | 45 | ≈165 |

Економна стратегія: генеруємо **чернетку 480p** (3 кр/с) → вдалі дублі **доводимо до 720p** (функція draft → finalize, 7 днів),
невдалі переробляємо в чернетці. Реально ≈250–350 кр за серію замість 175, але якість на рівні рілу.

## Ще легший і дешевший варіант: MAGI-2 (його ви бачили на кліпах із Джимом і Лівсі)

MAGI-2 від Sand AI (вийшла 24.11.2026) **теж є у вашому Higgsfield**. Як і Seedance, вона генерує цілу сцену, а не кліп на 3 с:
- **4–30 с за один прогін, одразу 1080p**, власний звук;
- до 10 референс-картинок (герої) **або** перший/останній кадр (разом їх поєднати не можна);
- **ціна 2,5 кр/с, як у Kling**: 15 с = 37,5 кр, серія 55 с ≈ 140 кр.

| Модель | Кр/с | Довжина за раз | Якість | Для чого |
|---|---|---|---|---|
| Kling 4.0 | 2,5 | 3–5 с | 720p | окремі складні кадри |
| **MAGI-2** | **2,5** | до 30 с | 1080p | сцени за копійки; якість на 2D-мульті треба перевірити |
| Seedance 2.5 Flash | 5 | до 30 с | 720p | |
| Seedance 2.5 | 7 (чернетка 3) | до 30 с | до 4k | найкраща консистентність, до 30 референсів |

За оглядами MAGI-2 найкраще дає довгі плавні плани і реалістичні сцени. Як вона тримає наш мальований стиль, покаже лише тест.
Промпт той самий (плани з таймкодами), тільки референси передаються як image_references.

## Шаблон промпту Seedance 2.5 (за офіційним гайдом BytePlus/Higgsfield)

```
[Style] French 2D animation style, clean ink lines, flat soft colours, storybook village at night. 16:9.
[References]
Pukh corresponds to @Image 1 (scruffy black kitten, big white mismatched eyes, red knitted scarf). Do not use the image background.
Burchun corresponds to @Image 2 (smooth blue-grey cat with collar).
@Image 3 is the first frame.
[Shots]
Shot 1 (0-3s): wide shot, locked camera. <one action, one physical result>
Shot 2 (3-6s): close-up. <...>
Shot 3 (6-10s): medium shot, slow push in. <...>
Shot 4 (10-15s): ...
[Sound] Dialogue: None. No narration. No BGM; generate only action sounds and ambience. <owl hoot> <splash>
[Continuity] Keep Pukh's and Burchun's appearance identical in every shot. Only one Pukh in frame.
[Exclusions] No subtitles, no text, no signs, no glowing eyes unless stated.
```

Правила з гайдів:
- Посилання — саме `@Image 1` (з великої, з пробілом). **Одна картинка = один персонаж**, порядок = порядок появи.
- 4–6 планів на 15 с, не більше 15 планів на прогін. Таймкоди без розривів, крок 1 с.
- В одному діапазоні **одна головна зміна** і зрозумілий кінцевий стан. Забагато дій → модель пропускає біти.
- Таймкоди — «бюджет», а не точні склейки.
- `( )` — музика, `< >` — звуки, `{ }` — репліки, `【 】` — субтитри. Для пантоміми: `Dialogue: None` + жодних `{ }`.
- Музику краще робити окремо в ElevenLabs (наш джингл), а в Seedance лишати тільки SFX.

## Готово: «Місяць у криниці» у 4 прогони Seedance

Референси: `@Image 1` Пух (character sheet), `@Image 2` Бурчун, `@Image 3` сова, `@Image 4` Руда, `@Image 5` перший кадр сцени.

**G1 (15 с)**
```
French 2D animation style, clean ink lines, flat soft colours, cosy storybook village at night, full moon. 16:9.
Pukh corresponds to @Image 1. Do not use the image background. @Image 5 is the first frame.
Shot 1 (0-3s): wide shot. The full moon wobbles above the village, slides down the sky and plops into the old well.
Shot 2 (3-5s): wide shot. All the village windows go dark one by one.
Shot 3 (5-8s): close-up. In a dark bedroom Pukh's eyes snap open, his scruffy fur stands straight up.
Shot 4 (8-11s): medium shot. Pukh tiptoes past the sleeping girl, tail high, and slips out of the window.
Shot 5 (11-15s): close-up, slow push in. Pukh peers into the well; a tiny moon glows at the bottom and winks at him.
Dialogue: None. No BGM; only action sounds: <moon splash> <window clicks> <soft paw steps> <water blub>.
Keep Pukh identical in every shot. No subtitles, no text.
```

**G2 (14 с)**
```
Same style and village at night. Pukh corresponds to @Image 1, Burchun corresponds to @Image 2, the owl corresponds to @Image 3.
Shot 1 (0-3s): medium shot. Pukh whistles with his paw; Burchun climbs over the fence yawning and an owl lands on his head.
Shot 2 (3-5s): close-up. The owl's eyes light up like two lanterns and shine down the well.
Shot 3 (5-9s): wide shot. Pukh lowers the bucket on the rope while Burchun holds the crank and falls asleep standing.
Shot 4 (9-11s): medium shot. The crank spins free and Burchun spins with it like a propeller.
Shot 5 (11-14s): medium shot. Pukh grabs the rope, it yanks him up and drops him face-first into the water trough.
Dialogue: None. No BGM; only <whistle> <owl hoot> <creaking crank> <whirring> <splash>.
Keep all three characters identical in every shot. No subtitles, no text.
```

**G3 (14 с)**
```
Same style. Pukh @Image 1, Burchun @Image 2, the owl @Image 3.
Shot 1 (0-3s): medium shot. Pukh ties his red scarf to his tail as a safety line and hops into the bucket.
Shot 2 (3-7s): inside the well, glowing water. Pukh scoops the glowing moon; it slips out of his paws like soap three times.
Shot 3 (7-10s): close-up. Pukh throws his red yarn ball; the moon sticks to the yarn like a fish on a hook.
Shot 4 (10-12s): wide shot. Burchun and the owl haul the rope; the bucket rockets out of the well into the sky.
Shot 5 (12-14s): wide shot. The moon flies off the yarn back into the sky and every window lights up again.
Dialogue: None. No BGM; only <blub blub blub> <boing> <whoosh> <lights clicking on>.
No subtitles, no text.
```

**G4 (8 с)**
```
Same style, dawn, pink sky. Pukh @Image 1, Burchun @Image 2, the owl @Image 3, the red-haired girl @Image 4.
Shot 1 (0-3s): medium shot. Burchun sleeps on the fence with the owl in his fur; Pukh dozes in the bucket, dripping.
Shot 2 (3-6s): medium shot. The red-haired girl with glasses finds soggy Pukh in the bucket and raises her camera; flash.
Shot 3 (6-8s): close-up. A photo of soggy Pukh slides into a photo album; a hand doodles a rubber duck next to it.
Dialogue: None. No BGM; only <crickets> <camera shutter> <page flip>.
No subtitles, no text.
```

Разом 51 с + джингл. Чернетки ≈153 кр, чистовик ≈357 кр (або Flash ≈255 кр).

## Навчальні та розважальні відео — 2 шаблони

**Розважальний (Пух, пантоміма)**: 3–4 прогони по 15 с за формулою з `03_new_pukh_stories.md`.

**Навчальний (як серія про Мауглі або як ріл 1)**: голос веде, картинка ілюструє.
- 1 прогін = 1 думка (10–15 с): `Shot 1` проблема → `Shot 2` помилка/смішний наслідок → `Shot 3` правильна дія.
- Репліки в `{ }` з мовою: `Kaa says calmly in Ukrainian: {…}`. Або генерувати без голосу і накладати ElevenLabs v3 (так точніше для української).
- Формат туторіалу з рілу 1 (автор + картки) робиться в монтажці або Remotion: це **71 % того ролика**, і модель там не потрібна.

## Джерела
- [BytePlus — Seedance 2.5 prompt guide (офіційний)](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- [Higgsfield — Seedance 2.5 Prompt Guide](https://higgsfield.ai/enterprise-help-center/platform/seedance-prompt-guides)
- [GitHub kinovi-ai/awesome-seedance-2-5-prompts](https://github.com/kinovi-ai/awesome-seedance-2-5-prompts)
- [GitHub Anil-matcha/awesome-seedance-2.5-api-prompts](https://github.com/Anil-matcha/awesome-seedance-2.5-api-prompts)
- [apimodels.app — 105+ анімаційних промптів Seedance 2.5](https://apimodels.app/es/seedance-2-5-prompts/animation)
- [Atlas Cloud — як писати 30-секундні промпти](https://www.atlascloud.ai/blog/tips/how-to-write-seedance-2.5-prompts)
- [X / APOB — 30-секундна історія з character sheet](https://x.com/apob_ai/article/2105891354475925842)
- [SeedRouter — Claude + Seedance 2.5 short film пайплайн](https://seedrouter.ai/blog/claude-opus-5-5-seedance-2-5-short-film)

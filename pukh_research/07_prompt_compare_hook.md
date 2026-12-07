# Порівняння промптів «Хук і зав'язка (0:00–0:30)» і об'єднана версія

## Що в новому промпті краще за мій
- **Сюжет сильніший**: місяць падає не сам, його випадково зірвав Пух. Тепер у Пуха є провина й мотив виправити.
- **Структура точно за офіційним гайдом Seedance**: STYLE / REFERENCES / SCENE / TIMELINE / AUDIO / CONSISTENCY.
- **«End state» у кожному плані**: модель знає, чим план закінчується, і склейки виходять плавніші.
- **Референси з обмеженнями** («take only… do not use the background / poses»): це зменшує артефакти з аркушів.
- Камера й ракурс розписані для кожного плану, задано напрямок руху зліва направо.

## Що в ньому треба виправити
| # | Проблема | Чому погано | Виправлення |
|---|---|---|---|
| 1 | **Стиль — старий** (туш, акварель, кремовий папір, штрихування) | Ви вирішили перейти на стиль «Peaches & Lia»; «cream paper» ще й тягне назад рамки й краї паперу | Новий стильовий рядок + `no border, no picture frame` |
| 2 | **Руда описана як Іскра** (кучері, гоглі, фартух, пояс з інструментами) | Це аркуш мами-винахідниці. Руда — кіски, круглі окуляри, кепка, фотоапарат | Правильний опис і аркуш Рудої як @Image 2 |
| 3 | **@Image 3 = малюнок кота з ящиком** як референс дерева для криниці | Модель легко вставить у кадр самого кота або мишоловку | Криницю описати словами (або окрема картинка криниці) |
| 4 | **`<Puh>` у кутових дужках** | У Seedance `< >` означає **звуковий ефект**, тож імена можуть сплутатися зі звуками | Імена писати без дужок |
| 5 | **Музика в AUDIO** (pizzicato) | Кожен прогін згенерує свою музику, і на склейках вона «стрибне». Музику робимо одну на всю серію в ElevenLabs | `No BGM`, лише SFX |
| 6 | **Два шарфи**: свій червоний + «її синій» | Незрозуміло, навіщо він його бере; модель плутає кольори | Пух бере синій шарф Рудої (ним потім витягне місяць) і в останньому плані сам тягне його до криниці — мета видна. Або прибрати |
| 7 | Не показано, що Руда **засинає тільки при місяці** | Без слів глядач цього не знає | Перший план: Руда спить усміхнена в місячному промені, у кімнаті нічник-місяць |
| 8 | Немає захисту анатомії | Знову хвіст із живота, зайві лапи | Рядок про 4 лапи і хвіст від хребта |
| 9 | Немає `Dialogue: None` | Модель може додати бурмотіння | Додати |
| 10 | 30 с одним прогоном | Удвічі дорожче, а на довгому прогоні герої більше «пливуть» | Розбити на 2 прогони по 15 с (або лишити 30 с для Seedance, якщо тест вдасться) |
| 11 | `@Image` для MAGI-2 не працює | MAGI-2 бере референси без такого синтаксису | Окрема версія для MAGI-2 нижче |

## Об'єднана версія — Seedance 2.5 (2 прогони по 15 с)

Референси: `@Image 1` = аркуш Пуха (новий стиль), `@Image 2` = аркуш Рудої (новий стиль).

**Прогін 1 (0–15 с)**
```
STYLE:
Soft painterly 2D animation, hand-painted gouache backgrounds with subtle grain, clean dark-brown linework, cosy old European village at night. Cool silver moonlight through the windows against warm amber village windows; after the blackout, deep blue-black. Composed medium-wide frames, occasional close-ups, gentle multiplane depth, locked or slow measured camera. Full-bleed image edge to edge: no border, no picture frame, no paper edges, no vignette.

REFERENCES:
@Image 1 defines Pukh: tiny scruffy black kitten, spiky fur, huge round white eyes, brown inner ears, red knitted scarf with fringe, one big curly tail. Take only the character design and expressions; do not use the image background or sheet poses.
@Image 2 defines Ruda: girl with red braided pigtails, freckles, round glasses, pink pyjamas in this scene. Take only her face and hair; do not use the image background or props.

TIMELINE:
[0-3s] Shot 1. Medium shot, attic bedroom, locked camera. Ruda sleeps smiling in a silver moonbeam from the open round window; Pukh sits on the sill beside a red yarn ball. End state: calm, moonlit room.
[3-6s] Shot 2. Medium close-up, low angle. Pukh swats the yarn ball; it bounces out of the window, the loose thread trailing back to his paw. End state: the ball is outside, thread taut over the sill.
[6-9s] Shot 3. Wide exterior, slightly elevated, slow tilt up. The flying ball loops around the lower edge of the full moon and the thread snags it. End state: a taut thread from the window to the moon.
[9-12s] Shot 4. Wide exterior. Pukh braces his paws on the sill and tugs; the moon wobbles and slides down over the rooftops toward the round wooden village well. End state: the moon hangs just above the well.
[12-15s] Shot 5. Wide village view, slow push in. The moon drops into the well with a silver flash and the windows go dark in a wave. End state: only the well rim glows faintly.

AUDIO:
Dialogue: None. No BGM, no music. Only <soft yarn bounce>, <thread whipping>, <taut thread twang>, <deep splash in the well>, <windows clicking dark>, faint night crickets.

CONSISTENCY:
Keep Pukh identical in every shot: four legs, one tail growing from the base of the spine at the back, never from the belly. One yarn ball, one moon, one round timber well. Left-to-right movement. No subtitles, no text, no logos, no watermarks, no glowing eyes.
```

**Прогін 2 (15–30 с)**: той самий STYLE / REFERENCES / AUDIO / CONSISTENCY, а TIMELINE такий:
```
[0-4s] Shot 1. Medium shot, dark bedroom, slow push in. Ruda jolts upright in bed, gripping the blanket, staring at the black window; her moon nightlight is dark too. End state: eyes wide, a blue knitted scarf on the stool beside the bed.
[4-7s] Shot 2. Close-up, locked camera. Ruda's lip trembles, she pulls the blanket up to her nose. End state: frightened eyes above the blanket.
[7-11s] Shot 3. Medium close-up, low angle. Pukh looks down at his paws guiltily, ears flat, then snatches the blue scarf from the stool in his teeth. End state: Pukh with the blue scarf in his mouth, his own red scarf still on his neck.
[11-15s] Shot 4. Wide exterior, low angle, track left to right. Pukh leaps out of the window with the blue scarf trailing behind him and runs up the roof ridge toward the glowing well. End state: Pukh silhouetted on the roof ridge against the dark sky.
AUDIO: Dialogue: None. No BGM. Only <startled breath>, <blanket rustle>, <quick pawsteps on roof tiles>, faint night crickets.
```

## Об'єднана версія — MAGI-2 (прогін 1, 15 с)
Референси як image_references: 1 = Пух, 2 = Руда. Без першого кадру (з референсами не поєднується).
```
Soft painterly 2D animation, hand-painted gouache backgrounds, clean dark-brown linework, cosy old European village at night, silver moonlight and warm amber windows. Full-bleed image, no border, no picture frame, no vignette.
Characters: Pukh is the tiny scruffy black kitten with huge round white eyes and a red knitted scarf from the first reference image. Ruda is the girl with red braided pigtails and round glasses from the second reference image.
0-3s: attic bedroom, Ruda sleeps smiling in a moonbeam; Pukh sits on the window sill next to a red yarn ball.
3-6s: Pukh swats the yarn ball out of the window, the thread trailing from his paw.
6-9s: outside, the flying ball loops around the full moon and the thread snags it.
9-12s: Pukh tugs from the sill; the moon slides down over the rooftops toward the round wooden well.
12-15s: the moon drops into the well with a silver flash, all the village windows go dark.
Sound: no music, no speech; only a yarn bounce, a thread twang, a deep splash, clicks and crickets.
Same characters in every shot, one Pukh, four legs and one tail growing from the back of the spine. No text, no subtitles.
```

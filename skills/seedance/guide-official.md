# guide-official.md — официальный гайд ByteDance по Seedance 2.0

Исполняемая выжимка **официального** руководства «Seedance 2.0: управление камерой,
движением и референсами» (ByteDance). Дополняет community-доктрину `doctrine.md`:
доктрина — что стабильно ломается и как community это обходит; этот файл — **все режимы,
формулы и готовые verbatim-промпты от самого вендора**. Промпты — verbatim, копируются как есть.

> При конфликте с `doctrine.md` побеждает **осторожность доктрины** (она из живых фейлов),
> но формулы и синтаксис режимов берём отсюда — это первоисточник. Разбор конфликта
> «текст в кадре» — в конце файла и в `doctrine.md §3 п.9 + §4 (строка про текст)`.
> Провенанс: `raw/2026-07-01-seedance-2-official-guide.pdf`.

---

## 1. Возможности и параметры (уточнение к doctrine §1)

Мультимодальный вход: **произвольная комбинация** изображений + видео + аудио + текст в одной
генерации. Два тира — **Standard** и **Fast**; у каждого есть базовый режим, **Turbo** (меньше
задержка), **Video Edit** и **Video Extend**.

| Параметр | Значение |
|---|---|
| Изображений на вход | **до 9** |
| Видео на вход | **до 3**, суммарно **≤ 15 сек** |
| Аудио на вход | **до 3 MP3**, суммарно **≤ 15 сек** |
| Длительность результата | **4–15 сек** (задаётся вручную) |
| Общий лимит файлов | **12** на одну генерацию |
| Аудиовыход | встроенные SFX и музыка (нативно) |

Правило приоритета файлов: грузить только то, что **сильнее всего влияет** на результат
(референс-видео для движения, изображение для консистентности героя). Лимит 12 — не квота, а потолок.

---

## 2. Базовая формула (official-редакция)

Естественный язык, **без спец-синтаксиса**; элементы в любом порядке.

- **Обязательно:** Субъект (кто/что) + Движение (что делает).
- **Опционально:** Окружение · Эстетика · Камера · Аудио.

Чем точнее субъект и действие — тем предсказуемее. Не указал стиль/камеру — модель достроит
нейтрально. Тип плана — явно (`close-up`, `medium shot`, `wide shot`, `overhead`), движение
камеры — отдельно (`dolly in`, `tracking shot`, `orbit shot`, `crane movement`).

**Минимальный промпт (без доп. инструкций — непрерывное действие, физика ткани):**
```
A girl elegantly hanging laundry, finishing one piece and reaching into the basket
for another, shaking it out firmly.
```

**Расширенный, с явной камерой и несколькими планами:**
```
Man @Image1 comes home tired from work, walks down the hallway slowing his pace, stops
at the front door. Close-up of his face as he takes a deep breath, adjusts his expression
from stressed to relaxed. Close-up of him finding his keys, inserting them into the lock.
He enters and his daughter and pet dog run to greet him with a hug. The interior is warm
and cozy, with natural dialogue throughout.
```

---

## 3. Мультимодальные референсы и `@`-синтаксис

Два режима:
- **First/Last Frame Mode** — только стартовое изображение + текст. Простой сценарий.
- **Universal Reference Mode** — изображения + видео + аудио + текст в одной генерации.

Файлы нумеруются **по порядку загрузки**: `@Image1..@ImageN`, `@Video1..`, `@Audio1..`.
Всегда указывай **цель** референса — `Reference @Video1 for camera movement` работает лучше,
чем просто упомянуть файл.

```
@Image1 as the first frame, reference @Video1 for camera movement,
use @Audio1 for background music
```

**Таблица сценариев (формула на каждую задачу):**

| Задача | Формула промпта |
|---|---|
| Первый кадр | `@Image1 as the first frame` |
| Референс движения | `Reference @Video1 for the fighting choreography` |
| Референс камеры | `Follow @Video1's camera movements and transitions` |
| Музыка / ритм | `Use @Audio1 for the background music` |
| Расширение видео | `Extend @Video1 by 5 seconds` |
| Замена персонажа | `Replace the woman in @Video1 with @Image1` |

Разграничивай: **изменить само видео → Video Edit** (§7); **взять как образец для новой
генерации → Reference Mode**. При многих файлах перепроверяй `@`-метки перед запуском.

---

## 4. Работа с изображениями (до 9)

### 4.1 Многоракурсный референс субъекта
Три ракурса одного объекта → стабильный вид продукта/героя.
Формула: `Reference / Extract / Combine + [Image N]'s [Subject], generate [Scene], maintaining consistent [Subject] features.`

Продукт (техника):
```
Extract the camera from Image 1, Image 2, and Image 3, replace the background with white.
The camera sits on a white table, the lens focuses on the camera in close-up, then slowly
rotates around the camera as the main subject, clearly showcasing the front, side, and back.
```
Продукт (предмет быта):
```
The background is a warm-toned home scene. A medium shot shows the thermos bottle from the
reference image. The camera smoothly pushes in to a close-up, then a hand naturally enters
the frame from off-screen, gently grips the bottle and lifts it. The camera follows as the
hand slightly rotates to showcase the product.
```
Персонаж:
```
Reference the woman's appearance from Image 1, Image 2, and Image 3, generate a scene of
her eating cake at a coffee shop.
```

### 4.2 Мульти-референс: каждое изображение = свой элемент
Формула: `Reference / Extract / Combine / Follow / Generate + [Image N]'s [Element], generate [Scene], maintaining consistent [Element] features.`

Логотип + персонаж:
```
The background is a neon-lit futuristic urban sky corridor with vehicles and holographic
ads intertwined. Reference the girl from Image 2, first use a medium shot to show the girl
releasing silver floating lanterns with holographic projections, then the camera pulls back
to reveal floating lanterns filling the sky. The scene gradually blurs, then the Logo from
Image 1 appears. Overall style is 3D cyberpunk sci-fi animation.
```
Два персонажа:
```
Reference the cat and dog from the images. In a cozy apartment, the dog is lying down
eating dog food. The cat walks over and extends a paw to touch the dog. The dog stops
eating when it sees the cat, and the cat snuggles up beside the dog. The scene uses warm
color tones.
```
Полная сцена (персонаж + одежда + локация + логотип):
```
The scene is set inside the restaurant from Image 4, with people coming and going. The girl
from Image 1 is wearing the outfit from Image 2, tidying up items on the counter. The boy
from Image 3 is a customer who walks up to ask the girl for her contact information. The
logo from Image 5 is always displayed in the bottom-right corner of the screen.
```
Раскадровка (+ персонажи и диалог):
```
Follow the storyboard composition from Image 3. A girl is waiting for her dad to finish
cooking. She says: "Dad, I'm hungry! Is dinner ready?" The girl's appearance references
Image 1. Then the camera pans right to switch to Image 4's scene and composition. The dad's
appearance references Image 2. The dad replies: "Almost done, just wait a little!" Then the
camera cuts back to a close-up of the daughter looking slightly disappointed...
```

---

## 5. Видеореференсы: действие / камера / эффекты (до 3 видео, ≤15с)

### 5.1 Референс действия
Формула: `Reference [Video N]'s [Action], generate [Scene], maintaining consistent action details.`
```
Reference the character actions and camera language from Video 1, generate a fight scene
between Image 2 and Image 1. Image 2 is the character on the left, Image 1 is the character
on the right. With intense background music.
```
```
Reference the running form of the horse from Video 1, generate a golden horse galloping on
a grassland, then freeze-frame its magnificent running pose, transforming into a horse-shaped
gold pendant.
```

### 5.2 Референс движения камеры
Формула: `Reference [Video N]'s [Camera Movement], generate [Scene], maintaining consistent camera movement.`
```
Reference the camera movement from Video 1 to create a concept video for a tech park. Use the
high-rise building from Image 1 as the visual center, with the same first-person diving
perspective, highlighting the tech aesthetic of the park in Image 1.
```
Сложная многоэлементная (несколько движений «наследуются» из референс-видео — это **не** нарушает
«одно движение на шот» из doctrine §3, т.к. каждое движение живёт в своём под-плане):
```
Reference @Image1 for the man's appearance in @Image2's elevator setting. Fully replicate
@Video1's camera movements and the protagonist's facial expressions. Hitchcock zoom when
startled, then several orbit shots inside the elevator. Doors open, tracking shot following
him out. Exterior scene references @Image3, man looks around. Reference @Video1's mechanical
arm multi-angle following shots tracking his line of sight.
```

### 5.3 Референс эффектов
Формула: `Reference [Video N]'s [Effects], generate [Scene], maintaining consistent effects.`
```
Reference the golden particle effects from Video 1, have the character from Image 2 play a
flute while surrounded by the same particle effects.
```
```
Reference the effects from Video 1 to make the girl from Image 1 grow the same wings, with
the wing generation trajectory matching exactly.
```

---

## 6. Текст в видео — слоганы, субтитры, речевые пузыри

> **Важно (обновляет doctrine).** Официально текст поддерживается во **всех** режимах (T2V/I2V/
> R2V/V2V) через формулы ниже. Но community-фейл «гарбл ~90%» реален для текста, **впечённого в
> сцену**. Синтез: субтитры/пузыри/тайминг-слоган — по формулам ниже; фирменный логотип/шрифт —
> либо через мульти-референс с картинкой лого (§4.2), либо доложить в монтаже. Только **стандартные
> символы** (спецсимволы снижают точность). Всё равно ре-ролль и проверяй.

**Слоган/титр:** `[Text] + [Timing] + [Position] + [Method], [Style: color, font]`
```
Hand-drawn comic style, three people sitting together eating the fried chicken from Image 1,
the atmosphere is friendly and joyful, then the scene gradually blurs, and the text
"Joy is in Seedance" appears in the center of the screen.
```
**Субтитры:** `Subtitles appear at the bottom of the screen with the content "...", synchronized with the audio rhythm.`
```
Generate a video with voiceover narration. A deep, calm male voice says: "In the grand
universe, our world is but a fleeting moment. Yet within it, life thrives against all odds."
The scene should slowly transition from night to dawn... Subtitles appear at the bottom of
the screen following the narration.
```
**Речевой пузырь:** `[Character] says: "...", speech bubbles appear around the character with the dialogue text.`
```
Referencing the girl's appearance from Image 1 and Image 2, the girl is in a strawberry
garden, picks a strawberry, takes a bite, and says with a smile: "This is the real deal!"
A speech bubble appears around the girl with the dialogue text.
```

---

## 7. Video Edit — точечная правка готового видео (add / remove / replace)

Меняем готовое видео **без ре-генерации с нуля**. Нумерация `Video 1..N` по порядку загрузки.

**Добавить:** `At [Time] + [Position] of [Video N], add [Element].`
```
Add fried chicken, pizza, and other snacks on the counter in Video 1.
```
**Убрать:** `Remove [Element] from [Video N], keep everything else unchanged.`
```
Clear the other parts and tools from the desktop in Video 1, keep the desktop clean and tidy
— only the items they're holding in their hands should remain.
```
**Заменить:** `Replace [Original] in [Video N] with [Desired].`
```
Replace the perfume in Video 1 with the face cream from Image 1, keeping the motion and
camera movement unchanged.
```
```
Replace the woman in @Video1 with @Image1.
```
Изменение сюжета (subvert):
```
Subvert the plot of @Video1. The man's expression shifts instantly from tender to cold and
ruthless. In the moment the woman least expects it, he shoves her off the bridge into the
water. The push is decisive, premeditated... She surfaces and shouts: "You were lying to me
from the start!" He stands on the bridge with a cold smile: "This is what your family owes mine."
```

---

## 8. Video Extend и склейка сцен

### 8.1 Расширение (вперёд/назад, бесшовно; модель сама берёт стыковую зону)
Формула: `Extend [Video N] forward/backward + [content].` / `Generate content before/after [Video N] + [content].`
> **Длительность генерации выставляй = длине добавляемого отрезка**, а не итогового видео.
```
Generate the content after Video 1. Two late-arriving men run toward them, all five people
finally meet and chat happily.
```
```
Extend Video 1 forward with an over-the-shoulder shot of the man in white. The man in white
says: "It's not that bad. You're just stressed. Everyone goes through this, you just need to
keep going."
```

### 8.2 Склейка (до 3 видео, суммарно ≤15с; стыки модель берёт сама)
Формула: `[Video 1] + [Transition] + connect to [Video 2] + [Transition] + connect to [Video 3]`
```
Video 1, at the moment the leaf touches the ground, golden particle effects burst out, a
gust of wind blows, then connect to Video 2.
```

---

## 9. Продвинутое: аудио-синк, бит-синк, непрерывный план

### 9.1 Аудио-синхронизация
Нативный звук привязан к экрану; можно дать свой трек/эффекты.
Формула: `Use @Audio1 for the background music.` / `Background audio references @Video1's sound effects.`
```
Fixed shot. Fisheye lens looking down through circular opening. Reference @Video1's fisheye
effect. Make the horse from @Video2 look up at the fisheye lens. Reference @Video1's speaking
motion. Background audio references @Video3's sound effects.
```

### 9.2 Бит-синк (монтаж под ритм референс-видео)
```
The girl in the poster keeps changing outfits. Clothing styles reference @Image1 and
@Image2. She holds the bag from @Image3. Video rhythm references @Video1.
```
```
Images @Image1 through @Image7 cut to the keyframe positions and overall rhythm of @Video1.
Characters in frame are more dynamic. Overall style is more dreamlike. Strong visual impact.
Add lighting changes between shots.
```

### 9.3 Непрерывный план (one continuous take, без склеек)
```
@Image1 through @Image5, one continuous tracking shot following a runner up stairs, through
corridors, onto the roof, ending with an overhead view of the city.
```
Шпионский триллер:
```
Spy thriller style. @Image1 as first frame. Front-facing tracking shot of woman in red coat
walking forward. Full shot following her. Pedestrians repeatedly block the frame. She reaches
a corner, reference @Image2's corner architecture. Fixed shot as woman exits frame... A masked
girl lurks at the corner, mask girl appearance references @Image3 (appearance only). Camera
pans forward toward woman in red. She enters a mansion, mansion references @Image4. No cuts.
One continuous take.
```

---

## Дельта к community-доктрине (что этот гайд ДОБАВЛЯЕТ/УТОЧНЯЕТ)

| Тема | Было в `doctrine.md` | Официальный гайд |
|---|---|---|
| Режимы | t2v · i2v · reference-to-video | + **Video Edit** (add/remove/replace), **Video Extend** (forward/backward), **Stitch** (до 3 видео), Turbo |
| Референсы | `@Image1 as …`, роль обязательна | + **First/Last Frame vs Universal Reference Mode**, таблица сценариев, `Reference/Extract/Combine/Follow` глаголы |
| Изображения | до 9 | + **многоракурс (3 угла)** для консистентности, **мульти-референс** (1 картинка = 1 элемент) |
| Видео-референс | «движение из видео» общо | + три раздельных типа: **действие / камера / эффекты**, каждый со своей формулой |
| Текст в кадре | гарбл, макс 1 слово, слоган→монтаж | + **официальные формулы** субтитров / речевых пузырей / тайминг-слогана (стандартные символы; всё равно ре-ролль) |
| Аудио | нативный вкл по умолчанию | + `@Audio1` трек, `background audio references @Video1`, **бит-синк** под ритм |
| Непрерывный план | `single continuous take` | + трекинг через `@Image1..@ImageN`, склейка пространств одним кадром |

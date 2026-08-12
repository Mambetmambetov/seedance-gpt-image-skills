# i2v-playbook.md — операционный слой /seedance2 (картинка → сцена → промпт)

> Слияние двух корпусов: плейбук Ади (`mywiki-eco/raw/2026-08-04-kimi-seedance-playbook.md` —
> официальные гайды Volcengine, курсы Dan Kieft / Noble Goose / Tao Prompts, китайские
> туториалы 即梦) + дип-ресёрч 04.08 (`raw/2026-08-04-seedance2-deep-research/`).
> Слои эмоций и эпики НЕ дублируются — они в `~/.claude/skills/seedance/emotion-acting.md`
> и `cinematic-epic.md`.

---

## 1. Главный закон i2v: кадр уже всё сказал

**Кадр несёт персонажа, композицию, цвет и стиль. Промпт описывает ДВИЖЕНИЕ и то,
что происходит дальше.** Перепишешь текстом то, что видно («рыжий персонаж в синей
куртке…»), — модель начнёт перерисовывать персонажа: плывущие лица, identity drift.

- ❌ `A boy in a blue shirt stands against the city` — это уже на кадре
- ✅ `He winds up and hurls the gum at the camera, arm whipping forward with a smear
  frame. Crash zoom in. Impact stars on hit.`

**Клауза сохранения — в каждый i2v-промпт:**
`Preserve composition and colors, keep character design consistent, background stays
still, avoid jitter.`

Нюанс: в мультимодальных сценариях (несколько рефов, мультишот) контекст в первой
половине промпта — норма (гардероб, атмосфера, тон). «Только движение» — правило
простого одиночного i2v по одному кадру.

## 2. Сборка динамичного шота (9 компонентов → рабочая форма)

Консенсус-формула: Субъект + Действие + Сцена + Камера + Свет + Стиль + Аудио +
Качество + Констрейнты. **60–100 слов на одиночный план, 200–300 на мультишот.
Важное — в начало: внимание модели затухает слева направо.**

Рабочая сборка для i2v:

```
[ДЕЙСТВИЕ: один главный глагол + части тела + направление + скорость]
→ [БИТЫ ПО СЕКУНДАМ: 2-3 бита, с финальной позой]
+ [ВТОРИЧНОЕ ДВИЖЕНИЕ: волосы / одежда / пыль / пар]
+ [КАМЕРА: одно движение, названо + скорость + конечная точка — ОТДЕЛЬНЫМ предложением]
+ [FX: 1-2: smear frames, impact stars, speed lines, screen shake]
+ [СТИЛЬ: 1-2 якоря: 2D cel animation, bold outlines]
+ [АУДИО: эмбиент + SFX действий (+ no music, если тишина)]
+ [КОНСТРЕЙНТЫ: клауза сохранения + no subtitles]
```

**Биты по секундам с конечной точкой** — иначе движение умирает на середине или
зацикливается: `0-1.5s: winds up low → 1.5-3s: explodes forward, smear frames on the
legs → 3-5s: skids to a halt, dust cloud, holds the pose for a beat.`
Финальные фразы: `then settles back` · `holds the final pose for a beat`.

**Субъект и камера — разными предложениями.** Смешение = тряска.

**Качественный суффикс** (в конец каждого промпта):
`Rich detail, sharp clarity, stable picture. Maintain face and clothing consistency
without distortion. Generate the video without subtitles.`

## 3. Словарь мультяшного движения (для стилизованных персонажей)

Модель понимает именованные принципы анимации как команды:

| Команда | Эффект |
|---|---|
| `strong anticipation pose before the action` | замах/пружина. **Без антиципации любое движение вялое** |
| `extreme squash and stretch, preserve character volume` | сплющивание при ударе, растяжение в прыжке |
| `smear frames on fast movement` | размазанные кадры на рывках |
| `follow-through on hair and clothing` | волосы/одежда догоняют тело |
| `snappy timing` / `holds the pose for 0.5s for comedic impact` | комический тайминг |
| `animated on twos` / `on ones` | ТВ-ритм / маслянистый экшн |
| `wild take, eyes bulge out, jaw drops` | комическая реакция |
| `zips out of frame leaving a dust cloud silhouette` | мульт-исчезновение |
| `frantic run cycle, legs become a circular blur` | бег «колёсиком» |
| `impact stars circling the head` · `white flash impact frame` | удар |
| `speed lines radiating outward` · `extreme foreshortening on the fist flying at camera` | кинетика |
| `stylized cuboid debris exploding from the impact` | обломки |
| `freezes, turns to camera and winks` | четвёртая стена |

Стилевые якоря: `2D cel animation, bold outlines, flat colors` + `NOT 3D render,
NOT photorealistic` при необходимости. Для 3D-мультов (Вкусград): `stylized 3D
animated feature-film CGI` + свой STYLE LOCK проекта.

**Фотожаргон — по жанру:** для мультика ❌ `24fps, f/2.8, 85mm` → ✅ `slow, smooth,
snappy`. Числовые фокусные (`85mm, shallow depth of field`) — только для
кинореалистичных сцен.

## 4. Камера: что надёжно работает

`slow push-in` (самый стабильный) · `crash zoom into the face` · `tracking shot at hip
height` · `orbit / camera arcs 180°` · `whip pan left with heavy motion blur` ·
`low angle looking up` · `handheld with slight controlled shake` · `FPV dive` ·
`crane up` · `locked-off / static shot` · `screen shake on impact` · `dolly zoom`.

- Лотерея: `jib`, `boom`, `Steadicam`, `rack focus` (Seedance часто делает склейку вместо него).
- Одно основное движение на план; комбо только «основное + слабое»: `low tracking shot
  then subtle rise`. Последовательно, не одновременно: `tracks right, then cranes up`.
- Скорость и конечная точка: `slow dolly in from wide to medium close-up over the full duration`.
- Камера важна → ближе к началу промпта.
- Статика: `locked-off` / `static shot` — но НЕ `camera is stationary` (заморозит и фон).

## 5. Мультишот: бюджет и синтаксис

```
【Style】<1-2 якоря стиля>
【Duration】<из набора 4/5/6/8/10/12/15> seconds

[00:00-00:04] Shot 1: <план + камера>. <Действие с битами.>
Audio: <SFX этого шота>.
[00:04-00:08] Shot 2: ...
Consistency: same character design across all shots, consistent palette,
hard cuts only, no subtitles.
```

- **Бюджет: 2-3 бита на 5с; 3-5 планов на 10-15с; максимум ~4 склейки.** Больше
  событий → модель склеивает/пропускает.
- Длительность слайдера = длительности таймлайна в промпте.
- **Один субъект = одно имя во всех шотах** (не «a man» → «the detective» → «he»).
- Непрерывный дубль: точная фраза `No scene cuts throughout, one continuous shot.`
- Жёсткие склейки: `cut to` + `no fade-in/fade-out, no transitions`.
- Диалог: `Natural multi-camera coverage with shot-reverse-shot editing. Character
  details stay consistent across cuts.`
- Эмоциональный бит ≥2.5-3с (константы: румянец ≥2.5с, плач ≥3с, испуг ≥1.2с).

## 6. Референсы и консистентность персонажей

- @-теги по порядку загрузки; **всегда говорить, ЧТО взять из КАКОГО файла**:
  `Reference @Video1 for camera movement only. Character appearance references @Image1.`
- Флагманский приём: `Reference all camera movement effects from @Video1, but use the
  character appearance from @Image1.` Слабо следует → `Completely reference…`.
- 4-5 рефов с разными ролями бьют 12 случайных. ~1 картинка на 2 секунды.
- **Пайплайн персонажа:** character sheet первым (полный рост + крупные планы, белый
  фон, ОДИН персонаж на картинке) → тот же реф в каждой генерации + текстовые якоря
  дословно (`same red jacket, short black hair`) → изменился облик — новый лист.
- **Стартовый кадр со ВСЕМИ персонажами сцены** — главный фикс против «близнецов» и
  пропадающих предметов. Мульти-ракурсный лист модель может прочесть как разных людей →
  `do not generate duplicate characters`.
- **Первый + последний кадр** (`@Image1 as the first frame and @Image2 as the last
  frame`) — когда камера должна приземлиться в точную композицию: 360° продукта,
  точный наезд, трансформация. Кадры — с одинаковым светом, одинаковым аспектом.
- ≤2-3 персонажа в кадре. Толпа/массовая драка — модель не умеет: одиночные планы + монтаж.
- Конец сцены — нейтральная поза (проще стыковать следующий клип).
- Одежда/детали фиксируются явно (`barefoot` — иначе модель дорисует ботинки).

## 7. Длинные сцены: продление и стичинг

- `Extend @Video1 by 5s. <только то, что происходит ДАЛЬШЕ>. Maintain the exact same
  lighting angle, color temperature and character appearance.` Длительность слайдера =
  только НОВЫЕ секунды. 3-6 продлений максимум, дальше ре-якорить референсом.
- Бесшовный луп: `…returning to the exact same angle, lighting and composition as the
  first frame to create a seamless loop.`
- **Edit ≠ reference:** edit меняет существующее видео (`In @Video1, replace the woman
  with @Image1. Keep all camera movement, lighting, background and timing exactly the
  same.`), reference извлекает свойство для нового.
- **Стичинг — главный секрет качества:** одна финальная сцена = 4+ генераций, берём
  только удавшиеся планы, режем в монтаже. Клипы 3-5с дрейфуют меньше всего.
- **Скриншот-фикс:** бит сломался → скриншот последнего хорошего кадра = новый стартовый кадр.
- **Logic rules** работают: `the selected card must always be an ace of hearts`.

## 8. Подготовка входного кадра (когда кадр ещё не сгенерён)

720px+ по короткой стороне · запас 10-15% пустоты по краям (камере есть куда ехать) ·
lead room против направления движения · слои глубины (передний/средний/задний → параллакс;
плоская картинка = плоское видео) · лёгкая асимметрия · чистый фон для персонажных сцен ·
без муара (мелкие полоски фликают) · 1-2 субъекта · «заложенная физика» (волосы в разлёте,
ткань в драпировке анимируются лучше) · аспект входа = аспекту выхода, кадрируй заранее.

## 9. Higgsfield: специфика площадки

- **Лимит промпта ~3000 символов** — считать `len()`, не на глаз. (Общий ориентир
  Seedance ~1000 слов EN, но Higgsfield режет раньше.)
- **Элементы библиотеки адресуются по имени**: `@имя-элемента` точно как в библиотеке,
  включая регистр и концевые дефисы (`@жеваные-`). Роль всё равно проговаривается:
  `@велл-герой (the hero) as the main character`. Свежезагруженные файлы без элемента —
  по порядку: `@Image1…`.
- Fast — черновики и проверка промпта; Standard — финал (на экшене Fast роняет мелкое
  движение). Лестница 480p → 720p → 1080p (720→1080 ≈ 2.5× кредитов).
- Длительности — дискретный набор **4/5/6/8/10/12/15**.
- `no subtitles, no watermark, no on-screen text` — в каждый промпт (модель любит
  дорисовывать надписи).
- Липсинк заявлен на 8 языках включая русский; русские реплики держать по 5-8 слов и
  проверять на тихом бите, прежде чем строить на них сцену.

## 10. Фейлы → фиксы (сводная)

| Фейл | Фикс |
|---|---|
| Статика, «слайд-шоу» | один сильный глагол + биты по секундам + endpoint; промпт про движение, не про кадр; одна камера |
| Плывёт лицо | не переписывать внешность текстом; детальный реф с нескольких углов; `movie-level stable facial features` |
| Кривые руки | меньше крупных планов рук; `stable hands, no warped hands`; жестикуляцию резать на биты |
| Морфинг жёсткого объекта | `keep product shape accurate, no warped text`; меньше амплитуды |
| Камера игнорится | камеру в начало; ≤2 движений; последовательно, не одновременно |
| Фликер между клипами | единый стиль/цветокор рефов; пост: зерно поверх |
| Липсинк ломается | реплики 5-8с отдельными генерациями; крайние аффекты крещендо, не скачком |
| Толпа разваливается | один субъект в плане, конфликт монтажом |
| Промпт игнорится | не короче 30 и не длиннее ~300 слов; каждый файл @-тегнут с ролью |
| Субтитры/вотермарки лезут | `no subtitles, no watermark, no logo` в каждый промпт |
| Модерация | без реальных лиц/брендов/чужих IP; стилевые аллюзии → физическое описание |
| Ролл «не то» 3+ раз | переписывай промпт целиком или меняй референс — не гринди сетап |

# cinematic-epic.md — слой динамики, эпики и ритма (Seedance 2.0)

> Как сделать кадр, который БЬЁТ: скорость, удар, масштаб, ритм. Синтез трёх заходов
> ресёрча по E01 (03.08) + дип-ресёрч 04.08 (GitHub-кейсы, гайды, Reddit, X).
> Провенанс: `mywiki-eco/raw/2026-08-04-seedance2-deep-research/` + M08.

**Главный закон слоя:** динамика = **контраст**, не константа. Мозг глохнет на ровной
скорости и просыпается на изменении. Если свистит всё — не свистит ничего.

---

## Д1. СКОРОСТЬ ПО ИМЕНИ ПРИЁМА (не прилагательным)

Голое `fast / dynamic / epic / high energy` — слова, которые чаще всего РОНЯЮТ качество:
модель под расплывчатым «побыстрее» теряет детализацию и джиттерит. Скорость задаётся
названным приёмом **с целью**:

`whip pan onto the reel` · `crash zoom into the palm` · `fast tracking alongside the
sprinter, low angle, motion blur` · `fast arc around the dancer mid-spin` · `fast crane
up from the climber's hand, revealing the drop` · `fast dolly in at the moment of impact`.

Без цели (`onto / into / alongside / ahead of`) камера едет в никуда. Составное движение —
двумя фразами во времени, не стеком: `Start: dolly in. Then: pan right.`

## Д2. ОДИН БЫСТРЫЙ ЭЛЕМЕНТ ИЗ ТРЁХ

Быстрым делается ровно один: **камера** ИЛИ **частота резов** ИЛИ **плотность сцены**.
Резкая камера + рез каждые 0.8 с + шесть тел = гарантированный джиттер. Проверено на
живом фейле и подтверждено гайдами. Ударный бит с резкой камерой обрамляй статичными.

## Д3. ГРАММАТИКА УДАРА

Удар не существует без слов удара — иначе кулак проходит сквозь цель:

- Замах/антиципация → **impact frame, moment of contact** → отдача/follow-through.
- Арсенал: `snapping motion on hit` · `shockwave at the point of contact` · `body reacts
  to the strike` · `impact craters the floor` · `freeze frame on impact, then release`.
- Мультяшный словарь: `speed lines trailing behind the movement` · `motion smear` ·
  `white impact flash on hit` · `burst effect at contact`.
- Один удар на клип 4-6 с. Два удара = каша.
- **Реквизит и оружие называются в каждом бите, где они в руках** — иначе исчезают между
  кадрами (подтверждено топ-фейлом Reddit: кокпит сменил тип между шотами). Консистент-
  ность объектов между битами не бесплатна: фиксируй словами (`the same wheel, the same
  cracked helmet`).

## Д4. SPEED RAMP (один на клип, на пик)

`ramps to slow motion at the moment of impact, then snaps back to full speed` — рычаг
«WOW». Правила: один рамп на клип; ставится на пик (удар/вершина прыжка/раскрытие);
частота кадров сегментно: `slow motion 120fps` внутри конкретного бита, не на весь клип.

## Д5. КАМЕРА КАК СИСТЕМА КООРДИНАТ (4D)

Кадр = [Z дистанция] + [Y высота] + [X азимут] + [F оптика] + движение + ритм.

- **Z**: 1-3 крупно (поры/эмоция, артефактит чаще всех) · 4-6 средне (жест) · 7-9 далеко
  (мир, почти не артефактит).
- **Y**: низкая камера = «ты силён» (heroic low angle, worm's eye — босс), высокая =
  «ты мал» (bird's eye — одиночество).
- **X**: фронт (4-я стена) / три четверти (дефолт) / профиль (дуэль) / спина (тайна).
- **F**: фокусное числом (`85mm`), ГРИП типом, дуч-угол, POV/OTS, симметрия, framing.
- **Железный закон 1: максимум 2 оси движения на кадр.** Третья ось = потеря контроля.
- **Железный закон 2: Z1-Z3 + вращение по X = развал лица.**
- Дефолт: Z4 + Y4 + X2, 50mm, мелкий ГРИП, ease-in-out.
- **Модель двигает камеру сама, если не запретить**: статика заказывается словами —
  `locked-off, the camera does not move`.
- **Сквозное движение повторяется в каждом сегменте мультишота** («orbit continues» в
  каждом бите) — иначе модель бросает движение на границе бита.
- Прогрессии как ритм: далеко→близко `Z9→Z5→Z2` (раскрытие→фокус), статика→движение→FPV
  (накопление→взрыв), холод→тепло (отчуждение→эмпатия).
- Спецхода: Snorricam (камера прибита к объекту, герой неподвижен — мир несётся),
  FPV-пролёт, буллет-тайм (быстрый орбит + замороженный субъект), Hitchcock dolly zoom,
  through-object (сквозь линзу очков/стекло), frame-in-frame, reflection shot.

## Д6. ЭПИК-КАРКАС (структура большого кадра)

Пять обязательных элементов эпик-промпта, по порядку:

1. **Якорь качества** первой строкой: движок/уровень рендера и VFX (`UE5-grade render,
   blockbuster VFX`) — работает сильнее слова «cinematic». ⚠️ На платформах с цензурой
   брендов (即梦) якорь заменяется физическим описанием.
2. **Декларация сквозной атмосферы**: одна физика на весь клип, в каждом кадре —
   `torrential rain throughout, fine mist drifting in every frame, droplets clinging to
   the lens`. Без неё атмосфера рвётся между битами.
3. **Свет тремя слоями**: источник (`storm backlight + neon spill`) → поведение света
   (`mist softens highlights, Tyndall beams through smoke`) → тон (`cold blue base,
   crimson accents`).
4. **Доля кадра вместо ракурса**: `the colossus fills 80% of the frame` точнее «низкого
   ракурса»; масштаб продаётся микрофигурами у нижней кромки.
5. **Строка-фиксация в конце**: пост-обработка + декларация напряжения (`vignette, film
   grain; suffocating pressure held to the last frame`).

## Д7. МОРФ-ГРАММАТИКА (переходы форм, моушн-дизайн)

- Ничто не появляется из ниоткуда — **всё морфится из предыдущей формы**.
- На 15 с — 6 стадий / ≥5 переходов, длительности вперемешку (2с/3с), не равные блоки.
- **Каждому переходу — свой глагол, без повторов**: `snaps magnetically into · melts
  together into · wraps around itself into · flattens instantly into · compresses inward
  into · fractures into · spirals into · dissolves into`.
- Морф живого/сложного: направление (`from the top down`), носитель (`through liquid
  chrome`), длительность. Мгновенный морф = хард-кат по недоразумению.
- Стадии называть конкретно: `CHAOS → GRID`, `FLUID → SPHERE`.
- Кратковременный образ (≤1 с) помечать `flashes for half a second, then reverts` —
  иначе модель растянет его в полноценную сцену.
- VFX не наклейка: описывай влияние на свет среды (`the fluid casts moving glints on the
  floor; smoke tints the backlight amber`).

## Д8. ШЕСТЬ РИТМ-ФОРМУЛ (монтажная карта до генерации)

Ритм = закон изменения плотности информации. Выбирается ДО написания промптов — от него
зависят длительности клипов:

| Формула | Рисунок | Для чего |
|---|---|---|
| Дыхание | 3 коротких + 1 длинный | 80% роликов, vlog, продукт |
| Сердцебиение | ровный бит → ускорение | саспенс, погоня, спорт |
| Волна | 2с→3с→4с→5с → штиль | эмоц. история, MV, бренд |
| Bullet-time | норма → 120fps → взрыв 0.5с | кульминация, раскрытие |
| Пульс | 0.5→0.3→0.2с → стоп-кадр | трейлер, промо |
| Тихий молот | 5-8с тишины → удар 0.3с | люкс, хоррор, арт |

Связка с координатами: волна = `Z7→Z5→Z3→Z1` по нарастающей. Тихий молот: статика держится
микродвижением (пыль, дыхание, мерцание) — «не мёртвый кадр».
AI-специфика монтажа: резать первые/последние 0.5-1 с клипа; генерить 2-3× материала;
базовый клип цвета + LUT; артефакты прячутся в резах 0.3-1 с; крупность артефактит чаще
дальних планов.

## Д9. КОНТРАСТ-ПРАВИЛА (то, что продаёт скорость)

- **Первые 2 секунды — жизнь/смерть.** Открываться «медленным наездом» запрещено:
  либо визуальный удар, либо крючок-загадка.
- **Статика → взрыв** сильнее непрерывного движения. Тишина перед ударом — усилитель.
- **Тихая доля перед финалом**: `holds for one silent beat` на 12-13-й секунде перед
  раскрытием — вес развязки.
- **Тихие биты неприкосновенны**: 2-3 медленных шота в экшен-сцене — то, от чего быстрые
  читаются быстрыми.
- **Крючок второго просмотра**: финал перекликается с открытием / скрытая деталь /
  «слишком хорошо, чтобы быть правдой».
- ≤15 с = магия одного мгновения, один концепт. Не мини-фильм.

## Д10. ГРЯЗНАЯ ЛИНЗА (маркер большого продакшна)

Несовершенство объектива = реализм: `raindrops hitting the lens` · `mist particles
clinging to the glass` · `the shockwave shakes the camera` · `anamorphic lens flare` ·
`water sprays into the lens, motion blur turns the lights into long streaks`.
Плюс foreground wipe — объект пролетает вплотную к линзе, закрывая кадр = бесплатная
монтажная склейка внутри генерации.

## Д11. ЗВУК КАК ЭНЕРГИЯ

- `SFX:` отдельной строкой, источник + поверхность: `boots on wet cobblestone`, не
  «footsteps».
- **Тайм-якоря**: `SFX: thunder crack at 3s; lightning illuminates the scene at the
  thunder crack` — звук и свет ссылаются друг на друга.
- Слоёв ≤3: `Sound: rain bed + distant hum. SFX: one metallic clack at 2s.`
- Тишина заказывается явно: `NO MUSIC, NO SFX except …` — иначе модель зальёт эмбиентом.
- BGM: жанр + настроение + темп (`tense orchestral build, ~70 BPM`) + fade
  (`resolves on the last frame, silence holds the final 0.5s`).
- Приоритет микса словами: `dialogue clean and prominent, music low, ambient subtle`.
- Бит-синк: `video rhythm references @Audio1` / резы по ритму референса.

## Д12. ЭСКАЛАЦИОННАЯ ДУГА (calm → threat → climax → resolution)

Скелет любой экшен-сцены длиннее одного шота. Четыре фазы с раскладкой по битам:

| Фаза | Доля времени | Что происходит | Камера / ритм |
|---|---|---|---|
| **calm** | ~20% | мир до удара; тихо, статика с микродвижением | locked-off / медленный ход |
| **threat** | ~30% | сигнал угрозы, напряжение растёт | медленный push, резы учащаются |
| **climax** | ~35% | удар/взрыв/дуэль — вся грамматика Д1-Д4 | один быстрый элемент, рамп на пике |
| **resolution** | ~15% | выдох, цена случившегося, крючок | статика, тишина или один звук |

Мини-пример на 15с: `[0-3s] calm — пустая заправка, катится мусор, камера не движется →
[3-8s] threat — чокер на прищуренных глазах, пальцы над кобурой → [8-13s] climax —
выхватывание с рампом, impact frame по бутылке → [13-15s] resolution — смех, кобура,
одна гитарная нота` (полный verbatim — пример «дуэль» в SKILL.md).
Правила: фазы не переставлять; climax без calm не бьёт (Д9); resolution не резать —
это он делает сцену историей, а не набором ударов.

---

## Эталонный эпик-шот (собран из Д1-Д12)

```
Blockbuster-grade stylized CGI. Torrential rain throughout, fine mist in every frame,
droplets clinging to the lens. A colossus of living stone erupts from the plaza — it
fills 80% of the frame, tiny silhouettes scattering along the bottom edge. Worm's eye
view; the camera whips up the crack-line of its body to find the head against the storm
(one move, two axes max). The shot ramps to slow motion 120fps as its fist reaches the
apex, then snaps back to full speed — impact frame, moment of contact, the blow craters
the stone floor, shockwave at the point of contact, dust and foil shrapnel bursting past
the lens. Light: storm backlight and neon spill; mist softens the highlights, Tyndall
beams cut the smoke; cold blue base with crimson accents. Vignette, film grain;
suffocating pressure held to the last frame.
SFX: two underground booms — the second closer — then one colossal impact; rain bed
under everything, no music.
```

Разбор: якорь качества + сквозная атмосфера (Д6.1-2); worm's eye + одна камера ≤2 осей
(Д5); рамп на пике + сегментные 120fps (Д4); полная грамматика удара (Д3); свет тремя
слоями + доля кадра + строка-фиксация (Д6); грязная линза и foreground-шрапнель (Д10);
звук с тайм-якорями и без музыки (Д11).

# emotion-acting.md — слой эмоций и актёрской игры (Seedance 2.0)

> Как заставить сгенерированного персонажа ИГРАТЬ, а не позировать. Синтез дип-ресёрча
> 04.08.2026: 6 GitHub-скиллов (главный донор — протестированные кейсы MapleShaw v2→v5),
> 4 профильных гайда по эмоциям/липсинку, 3 видео целиком, Reddit, X.
> Провенанс: `mywiki-eco/raw/2026-08-04-seedance2-deep-research/`.

**Главный закон слоя:** модель исполняет **наблюдаемое** и игнорирует **названное**.
«Sad» — не инструкция. «Подбородок дрожит, взгляд вверх, частое моргание» — инструкция.
Всё остальное в этом файле — производные этого закона.

---

## П1. ФИЗИКА-НЕ-ЯРЛЫК (show, don't tell)

Эмоция раскладывается на 3-4 наблюдаемых признака: глаза + рот/челюсть + тело + дыхание.

| Ярлык (не писать) | Физика (писать) |
|---|---|
| happy | `a slow grin spreads, eyes crinkle, shoulders drop, one small exhale of relief` |
| sad | `lip trembles, she looks up, blinks rapidly, swallows hard` |
| fear | `pupils wide, breath short and shallow, shoulders pulled in, a half-step back` |
| rage | `jaw clenches, nostrils flare, knuckles whiten on the grip, slow exhale through nose` |
| смущение | `cheeks flush, gaze drops sideways, fingers fidget with a sleeve, suppressed smile` |
| решимость | `chin lifts, eyes narrow and fix on the target, weight shifts forward, hands still` |
| усталость | `eyelids heavy, slow blink, head dips once and recovers, arms hang loose` |

Уточнение интенсивности — тоже физикой: `gentle smile with a slight head tilt` ≠ `grin`.
Пара «действие + чувство» сильнее чувства отдельно: `grips the wheel tight, breathing heavily,
eyes wide with adrenaline`.

## П2. ДУГА-В-ШОТЕ (эмоция — это переход)

Официальная способность модели: **смена эмоции внутри одного шота**. Статичная эмоция —
маска; продаёт именно переход. Формула из трёх тактов:

```
[исходное состояние] → [пауза / точка перелома] → [новое состояние]
```

- `She looks at her reflection, pauses in silence, then suddenly breaks down` —
  перелом = пауза. Пауза обязательна: без неё переход мажется в кашу.
- `starts surprised, then breaks into laughter` — из официальных примеров.
- Дуга на три состояния (для мультишота): `cheerful and relaxed → shocked disgust →
  angry embarrassment` — по одному состоянию на бит, не всё в один.
- Классика жанра: `expression shifts from despair to determination` + камера в поддержку
  (медленный наезд на перелом).

## П3. КОНСТАНТЫ ВРЕМЕНИ (эмоция не быстрее физики)

Проверено кейсами с итерациями: эмоция, которой не дали времени, не читается вовсе.

| Реакция | Минимум |
|---|---|
| Румянец / смущение | **≥ 2.5 с** |
| Плач / слёзы наворачиваются | **≥ 3 с** |
| Испуг / вздрагивание | **≥ 1.2 с** |
| Осознание («доходит») | ≥ 2 с: стоп → микро-хмурость → расширение глаз |
| Переход гнев → шок | ≥ 2 с с паузой-переломом |

Следствия: в мультишоте бит с эмоциональной реакцией — **не короче 2.5-3 с** (бит на
1 с — только для действий); сложная реакция раскладывается на суб-биты внутри бита
(`[00:02-00:05] she freezes mid-step, frown flickers, then her eyes widen slowly`).

## П4. ТРИ СЛОЯ ТЕЛА (анти-статуя / анти-развал)

Родом из 11-версионного разбора мульти-персонажной сцены. Действия персонажа управляются
тремя слоями одновременно:

1. **Слой микродвижений — всегда включён:** `breathing visibly, occasional blinks, slight
   shoulder sway, hair moving in the air, gaze drifting in small arcs — continuous for the
   whole shot`. Без него персонаж = манекен. Это дефолт для ВСЕХ, включая массовку.
2. **Слой отклика — по сюжету, с таймингом и тремя деталями:** `at 3s she glances at the
   camera for half a second, corner of her mouth lifts, one small nod`.
3. **Слой запрета — крупное перечислить поимённо:** `does not stand up, does not walk,
   does not turn away, does not pick anything up`. Обобщённое «no big movements» модель
   игнорирует — работает только перечисление.

Персонаж × предмет = зона физических катастроф (предметы летают). Либо запрет физического
взаимодействия, либо предмет «прибит»: `the cup stays exactly where it is, untouched`.

## П5. ДВОЙНОЙ ЗАМОК (преувеличь + запрети противоположное)

Модель занижает амплитуду. Каждое ключевое действие пишется парой:

```
✅ преувеличение:  mouth clearly open, singing out loud, jaw movement plainly visible
❌ отрицание:      (not humming, not mouthing — actually singing)
```

Туда же — прямое назначение роли: `she is the emotional core of this shot, the most
invested person in the frame` — иначе герой играет «прохожего».

## П6. ГОЛОСОВОЙ ЯКОРЬ (эмоция в реплике)

- Каждая реплика несёт ремарку эмоции: `(Character, choking with rage): "..."`,
  `(quietly, on the edge of tears): "..."`.
- Модификаторы речи работают напрямую: `shouts / whispers / laughs while saying /
  sighs and says` — меняют и голос, и лицо.
- **Якорь тона** задаёт рот и дыхание до слов: `calm, warm, low-energy` ·
  `excited, breathy, fast-paced` · `sardonic, measured` · богаче якорь — лучше синк:
  `calm, slightly amused: pause before the punchline`.
- Язык — явно: `speaks in Russian: "..."`. Реплика **5-10 слов**; длиннее — отдельная
  генерация.
- **Камера и голова на время реплики ЗАПЕРТЫ**: medium close-up, фронт или лёгкая
  три-четверти, `the camera does not move; no head turns while speaking` — кивки
  конкурируют с липсинк-движком и дают полудвижения.
- Ломается предсказуемо: внезапный крик/рыдание → рот перегибает, лаг 100-200 мс
  (крещендо строить нарастанием, не скачком); быстрая речь → пропадают согласные;
  музыка поверх реплики → дрожащие губы (микс-приоритет: `dialogue clean and prominent,
  music low`).
- **Правило 2 ре-роллов на липсинк**: третий дубль не улучшает — чини монтажом.
- Аудио-референсы: только MP3, 3-8 с, наговаривать на ~80% естественной скорости.

## П7. DIALOGUE CUE (эмоция без липсинк-риска)

Микро-реплика как ремарка, не как звук: `he gives a subtle nod and mouths "Let's go"` ·
`she whispers "focus" to herself`. Читается как характер, не требует идеального синка.
Из топ-промпта r/aivideo. Для беззвучных персонажей и массовки — основной инструмент.

## П8. ЭМОЦИЯ → КАМЕРА (кадр играет вместе с актёром)

Свёртка 4D-таблицы (14 эмоций) до рабочего ядра. Дистанция: Z1-Z3 крупно (эмоция),
Z4-Z6 средне (жест), Z7-Z9 далеко (мир). Высота Y: низкая камера = сила, высокая =
слабость. Азимут X: фронт = контакт, три четверти = натуральность, профиль =
противостояние, спина = тайна.

| Хочешь | Формула кадра |
|---|---|
| давление, угроза | `close-up, low angle, slow push in, 85mm, dark tones` |
| одиночество | `wide shot from high angle, back view, slow pull out, cold palette` |
| героика | `three-quarter body, low angle, slow push, backlit` |
| романтика / память | `medium close-up, slow orbit, 85mm, warm bokeh` |
| тревога / саспенс | `medium close-up in profile, slow lateral track, rack focus, slight Dutch angle` |
| горе | `close-up, slightly high angle, slow descent, low colour temperature` |
| жуть | `medium close-up, slight low angle, spiral orbit, vignette` |
| осознание / шок | `Hitchcock dolly zoom on the face` |
| интимность признания | `choker framing brows-to-mouth, static, soft key` |
| финальная решимость | `widescreen extreme close-up on the eyes alone (Leone), static` |

**Два железных закона камеры при эмоции:** ≤2 осей движения на кадр; на Z1-Z3 не
вращаться вокруг лица (развал) — либо отъехать до Z4, либо микро-дуга.

## П9. РЕФЕРЕНС-ПЕРФОРМАНС (эмоция без слов)

Игру можно снять с референса: `match the emotional intensity and facial expressions from
@Video1` — камера/сцена свои, перформанс чужой. Для лица — фронтальный хедшот хорошего
качества: плохой референс → модель выдумывает половину лица, дрейф.

## П10. ЖИВАЯ МАССОВКА + СКЕЛЕТ ВЗАИМОДЕЙСТВИЯ

- Массовка получает слой-1 (микродвижения) по умолчанию и прописывается **по позициям**:
  `left: a couple whispering; right rear: a man sips and lowers his drink; far back: a
  row stands and sits again`.
- Мульти-персонажная сцена обязана иметь **одно кросс-персонажное событие-скелет**
  (один зовёт → остальные стягиваются, с разной степенью готовности), иначе N кукол
  играют в разные стороны.
- «Камера объезжает каждого» запрещено — лица усредняются. Один статичный общий план,
  адресация репликой, отклик — микромимикой (уголок рта + кивок + взгляд 0.5 с).
- Лимит модели: **≤3 полноценных актёра на генерацию** (дальше — путает), лиц в фокусе ≤2.

---

## Эталонный эмоциональный шот (собран из П1-П8)

```
Medium close-up, three-quarter angle, 85mm, shallow depth of field, the camera does not
move. A woman sits by a rain-streaked window at night, breathing visibly, occasional
blinks, fingers loosely curled on the sill. She reads a short message on her phone —
freezes mid-breath, a small frown flickers (beat, 1s), then her eyes widen slowly and
fill; lip trembles, she looks up and blinks rapidly, swallows hard (3s). Then the chin
lifts, eyes narrow and fix on the distance, weight shifts forward — grief hardening into
resolve (2s). She does not stand up, does not look at the camera, does not put the phone
down. Warm lamp key against cold window light.
SFX: rain bed, one distant car pass; no music.
```

Разбор: дуга «покой → горе → решимость» (П2) тремя тактами с паузой; плачу отдано 3 с
(П3); слой-1 включён, запреты перечислены (П4); камера заперта, эмоции — крупность и
контраст тёплого/холодного света (П8); звук минимальный, без музыки — тишина продаёт
перелом (грамматика тишины — в `cinematic-epic.md`).

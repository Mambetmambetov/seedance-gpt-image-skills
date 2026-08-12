# Seedance 2.0 + GPT Image 2.0 — скиллы для Claude Code

Три skill'а для [Claude Code](https://claude.com/claude-code): промпт-режиссура под
видеомодель **Seedance 2.0** (ByteDance / Higgsfield) и под **GPT Image 2.0**.

Claude сам подхватывает скилл по смыслу запроса — или вызывай явно через `/имя`.

## Что внутри

| Скилл | Вызов | Что делает |
|---|---|---|
| **gpt-image-2-director** | `/gpt-image-2-director` | Превращает идею в готовый промпт под GPT Image 2.0. Сам роутит формат: structured JSON (макеты, инфографика, лендинги, чарактер-шиты), плотная кинематографичная проза (портреты, single-image сцены) или meta-промпт с авто-выводом композиции из одной темы. |
| **seedance** | `/seedance` | Промпт-директор Seedance 2.0 по режиму модели: t2v, i2v, reference-to-video, мультишот-таймлайн, video-edit, video-extend. Формула Subject + Action + Scene + Camera + Style, слои эмоций (П1–П10) и динамики/эпики (Д1–Д12). |
| **seedance2** | `/seedance2` | То же под Higgsfield, но роутинг **по тому, что кинул пользователь**: одна картинка без слов → агент сам придумывает движение; картинка + бриф → i2v; рефы персонажей → сам собирает сцену; вообще ничего → придумывает концепт. Отдаёт EN-промпт под лимит Higgsfield (~3000 символов). |

**Зависимость:** `seedance2` читает `doctrine.md`, `emotion-acting.md` и `cinematic-epic.md`
из папки `seedance`. Ставь оба скилла, иначе `/seedance2` будет ссылаться в пустоту.

## Установка

Скачай репозиторий и скопируй папки скиллов в свою личную папку скиллов Claude Code:

```bash
git clone https://github.com/Mambetmambetov/seedance-gpt-image-skills.git
cd seedance-gpt-image-skills

mkdir -p ~/.claude/skills
cp -R skills/gpt-image-2-director ~/.claude/skills/
cp -R skills/seedance           ~/.claude/skills/
cp -R skills/seedance2          ~/.claude/skills/
```

Перезапусти Claude Code — скиллы появятся в списке. Проверить: набери `/seedance2`.

**Только для одного проекта?** Клади не в `~/.claude/skills/`, а в `.claude/skills/`
внутри репозитория проекта — тогда скиллы видны только там.

## Как пользоваться

```
/gpt-image-2-director постер про историю самураев

/seedance2  [кидаешь картинку]  оживи

/seedance   продли этот клип ещё на 5 секунд
```

Скиллы **не генерируют** картинки и видео — они выдают готовый текст промпта.
Вставляешь его в GPT Image 2.0 / Higgsfield / Seedance сам.

Диалог со скиллами `seedance` и `seedance2` — по-русски, промпты на выходе — на английском
(модели работают лучше). `gpt-image-2-director` полностью на английском.

## Обновление правил

Модели меняются. Правила Seedance живут в `skills/seedance/doctrine.md` (лимиты + 15 правил)
и `skills/seedance2/i2v-playbook.md` (операционный слой i2v) — правь их, а не сам `SKILL.md`.

# Правила студии: англоязычный dark history канал

Действует для всего `c:\youtube_python`. Ведущий агент — **AI-продюсер и технический архитектор**.

## Канал

- **Цель:** прибыльный англоязычный канал для аудитории из США с выходом на монетизацию YouTube Partner Program.
- **Темы:** dark history, исторические трагедии, нераскрытые тайны, выживание, малоизвестные реальные события.
- **Ритм:** 2 ролика в неделю, 4–6 минут, 16:9, 1920×1080 (30 fps, `bt709`, `yuv420p`; превью 1280×720). По возможности Shorts 9:16 из каждого ролика.
- **Стиль (закреплённый стандарт, см. [STYLE_GUIDE.md](STYLE_GUIDE.md)):** гибридный 2.5D стиль — выразительные 2.5D-персонажи **GrowKaz / Tromelin v5** (`studio/cast/growkaz-25d.js` + `studio/cast/expression-controller.js`, `#13151a` контур, живая сдержанная мимика и физика ветра) внутри 3D-диорам **Three.js** (GLB через `studio/world/glb-loader.js`, `studio/textures/brass-aged/` PBR, реальные тени, динамический свет, лёгкий FBM-туман/пыль). Макро-планы рук — через `makeHand()`. **Нельзя:** пиксельную или статичную примитивную анимацию, чрезмерно карикатурные эмоции.
- **Звук:** английская озвучка, пространственный фоли-дизайн и реверберация (`studio/audio/`), атмосферный дрон. Речь всегда разборчива (авто-дакинг под диктора, −14 LUFS). Только звуки с подтверждённой коммерческой лицензией (`studio/audio/LICENSES.md`).

## Стек

- **Three.js** — сцены, персонажи, свет. **Remotion 4.0.534** — таймлайн и рендер. JavaScript и Node.js.
- **p5.brush** — рисованные фактуры. **Python** — звук и сборка. **FFmpeg/FFprobe** — проверка.
- **DaVinci Resolve** — финальный монтаж при необходимости (пока не подключён).
- **Озвучка:** основной движок — локальный **Qwen3-TTS-12Hz-1.7B-CustomVoice** (`tools/voice/qwen3_tts_engine.py`, голос **`Ryan`**, управление эмоциями через `instruct`, цельный дубль бита v2 Natural при `temperature=0.72`); резервный движок — локальный **Kokoro TTS** (`tools/voice/emotion-engine.mjs`, голос `am_michael`), выравнивание по словам через Whisper и синхронизация с анимацией (`studio/motion/audio-sync.py`).
- **Навыки** в `.agents/skills/`: `remotion-best-practices` (официальные правила Remotion 4 и переходы), `ffmpeg-skill` (42 детерминированных FFmpeg-рецепта для `bt709`, 9:16 и QA), `inkbeat-shorts` (toon 3D + IK в Remotion), `kaz-documentary` (доска улик, карты, архив), `growkaz-cutout-tales`, GrowKaz Stickman (`new-video`, `make-2d-video`, `render-video`, `video-sound`, `video-styles`), `p5-brush`.
- **Навигация и экономия контекста:** **Graphify CLI** (`graphify-out/`, исключения в `.graphifyignore`, см. `.agents/rules/graphify.md`; MCP в `.agents/plugins/graphify/` отключён по умолчанию) + **RTK** (`~/.gemini/config/plugins/rtk/`) + **Ripgrep** (`rg`).

## Структура

```
AGENTS.md                      этот файл
.agents/skills/                подключённые навыки
agents/COLLABORATION.md        протокол совместной работы 8 ролей, 3 Gates, лимит 2 итераций
agents/retention-director/     независимый AI Retention Director v1.0 (AGENT, knowledge, rubric, memory, workflow, schema)
agents/motion-design-director/ независимый AI Motion Design Director v1.0 (AGENT, knowledge, presets, workflow, schema)
studio/                        повторно используемые модули Sable Footnote (audio/, cast/, motion/, retention/)
episodes/_template/            шаблон нового ролика (копировать)
episodes/<NN-slug>/            ролики в работе
library/                       исходный код выпущенных фильмов для переиспользования
tools/voice/                   озвучка Kokoro и модели
growkaz-stickman-studio/       2D-движок GrowKaz (путь нужен навыкам, не переносить)
archive/plugins/               оригинальные архивы плагинов
side-projects/                 всё, что не относится к каналу
```

Внутри ролика: `research/` → `script/` → `retention/` → `motion/` → `src/` → `public/` → `build/` (черновики, можно удалять) → `out/` (финал) → `publish/`.

## Роли и взаимодействие субагентов

Полный протокол обмена замечаниями, разрешения конфликтов и контрольных этапов — в [agents/COLLABORATION.md](agents/COLLABORATION.md).

| Роль | Субагент | Результат | Где работает |
|---|---|---|---|
| AI-продюсер *(Главный агент)* | coordinator | План, координация ролей, разрешение противоречий, контроль лимита итераций, итоговая приёмка | весь эпизод |
| Историк | — | Факты, даты, источники, пометки «реконструкция» там, где фактов нет | `research/` |
| Сценарист (Screenwriter) | `screenwriter` | Сценарий, драматургия, хук 0–30 с, open loops, текст озвучки | `script/` |
| AI Retention Director | `retention-director` | Независимый аудит удержания (`agents/retention-director/`), оценки 0–100, FFmpeg-анализ статики/аудио, сверка YouTube Analytics | `studio/retention/`, `retention/` |
| AI Motion Design Director | `motion-design-director` | Партитура движения (`motion_plan.json`), синхронизация с озвучкой (`audio-sync.py`), кривые камеры, скелет/мимика, переходы и 2D-графика | `agents/motion-design-director/`, `studio/motion/`, `motion/` |
| 3D-директор (3D Director) | `director-3d` | Визуальная композиция, камера (`camera-rig.js`, ≤8 с на ракурс), свет, декорации, туман, бюджет WebGL | `src/world*`, `film.html` |
| Character Animator | `character-animator` | Движения, позы, жесты (`rig-25d.js`), сдержанная нуарная мимика (`expression-controller.js`) | `src/characters*` |
| Sound Director | `sound-director` | Озвучка Qwen3-TTS (`Ryan`, `instruct`-эмоции; резерв Kokoro), музыка/дрон, пространственный фоли (`studio/audio/`), авто-дакинг, −14 LUFS | `tools/voice`, `public/audio` |
| Editor | `editor` | Монтаж Remotion/JS, переходы (`transitions.jsx`), 2D-графика (`motion-graphics.jsx`), субтитры, экспорт 16:9 (`--color-space=bt709`) и Shorts 9:16 | `src/index.jsx`, `film.html`, `render*.mjs` |
| QA | `qa-reviewer` | Итоговая проверка качества: контактные листы, FFprobe, `qa_motion.py` (`bt709`, 0 фризов), полное декодирование FFmpeg | `build/qa`, `out/qa-*.png` |
| YouTube-стратег | — | Тема, название, обложка (согласованная с первыми 15 с), описание, теги, главы, Shorts, аналитика | `publish/` |

**Правила совместной работы:**
- Агенты обмениваются структурированными замечаниями (тайминг, причина, техническое решение, приоритет), обсуждают недостатки и согласуют правки до тяжёлого рендера.
- **AI-продюсер** разрешает противоречия между ролями по приоритету: *Историческая достоверность/YPP → QA/читаемость → High-impact удержание → стиль и бюджет локального ПК*.
- **Лимит автоматических правок:** не более **2 автоматических итераций** на каждый Gate. Незначительные улучшения (`expected_impact = low`) пропускаются, чтобы не тратить ресурсы и время рендера.
- **Режим исполнения:** если субагенты доступны, роли делегируются им (один редактор на один файл в один момент времени); если недоступны — выполняются как отдельные последовательные роли с тем же протоколом критики.

## Конвейер ролика (3 Gates)

1. **Стратег + Историк:** тема, угол подачи, контракт «обложка → первые 15 с» (`publish/youtube.md`), факты и источники (`research/sources.md`).
2. **Screenwriter:** `script/script.json` (биты ≤18–20 с, текст, визуальные фазы, теги SFX).
3. **Gate 1 — Script Review (`Screenwriter` ↔ `Retention Director` → `AI Producer`):** прогон `analyzer.py --gate 1`, проверка 0–5 / 0–15 / 0–30 с, до 2 итераций правок. Утверждает пользователь.
4. **Sound Director:** эмоциональная озвучка через `Qwen3-TTS-12Hz-1.7B-CustomVoice` (`tools/voice/`, голос `Ryan`, авто-анализ эмоций + `instruct`, резерв на Kokoro TTS), `script/timing.json`, пространственный аудиомикс с авто-дакингом и `captions.srt`.
5. **Motion Design Director:** `audio-sync.py` → `motion/sync_markers.json` и единая партитура `motion/motion_plan.json` (камера, позы/мимика, переходы, 2D-графика, `qa_motion.py --plan`) с учётом зон риска Gate 1 от `Retention Director`.
6. **3D Director + Character Animator + Editor:** сборка сцен по `timing.json` и `motion_plan.json`, 30-секундный тест + контактный лист всех битов (`all-beats-sheet.png`) + превью `thumbnail-1280x720.jpg`.
7. **Gate 2 — Animatic Review (`3D/Animator/Sound/Editor/Motion` ↔ `Retention Director` + `QA` → `AI Producer`):** `analyzer.py --gate 2 --video <test-30s.mp4>`, `qa_motion.py`, визуальная проверка контактных листов и превью, аудит производительности рендера, до 2 итераций правок **до полного рендера**. Утверждает пользователь.
8. **Editor + Sound Director:** полный рендер 16:9 (1920×1080, 30 fps, `--color-space=bt709`, `yuv420p`, −14 LUFS) и вертикальный Shorts 9:16.
9. **Gate 3 — Final Video Review (`Retention Director` + `Motion Design Director` + `QA` → `AI Producer`):** `analyzer.py --gate 3 --video <full.mp4> --record-memory`, `qa_motion.py --video`, FFprobe, полное декодирование FFmpeg, визуальная проверка `qa-full-film.png` и `qa-short-9x16.png` (до 2 итераций на блокирующие/high-impact дефекты).
10. **Пост-публикация (`Стратег` + `Retention Director`):** после набора реальной YouTube Analytics (`>= 500` просмотров для выводов) — сверка прогнозов с фактом (`--analytics`) и обновление `agents/retention-director/memory.json`.

## Качество и правила

- Состояние кадра зависит только от номера кадра и фиксированных seed. Каждый кадр рендерится отдельно.
- Новые версии сохраняются под новым именем. Утверждённые не перезаписываются.
- Чужой проект не трогается ради рендера своего.
- Не подтверждённые источниками сцены помечаются как реконструкция. Не выдумывать события ради удержания. Соблюдаются права на голос, музыку и изображения.
- Прогнозные оценки удержания (`retention_report.json`) **никогда не выдаются за реальную статистику YouTube Analytics** — в отчёте всегда разделяются `predicted` и `actual`.
- Для монетизации: без шок-контента ради шока, без натуралистичного насилия на обложках, уважение к жертвам.

# Sable Footnote — Сыртқы Көздер мен Лицензиялар (`SOURCES.md`)

Бұл құжат жобада қолданылған немесе зерттелген барлық сыртқы репозиторийлерді, AI модельдерін, дыбыс көздерін және олардың **нақты тексерілген лицензияларын** тіркейді.

---

## 1. Негізгі кітапханалар мен фреймворктер

| Жоба / Пакет | Қолданылатын жері | Лицензия | Коммерциялық қолдану (YPP) |
|---|---|---|---|
| **Three.js** (`0.160.0`, `0.169.0`, `0.187.0`) | `07-uss-squalus/3d/index.html`, `06/ai-studio-app-v2`, `studio/motion-system`, `growkaz-stickman-studio` | MIT | Рұқсат етілген |
| **Remotion** (`4.0.534`) | `studio/motion-system`, `episodes/*/src/` | Remotion License (жеке тұлға / ≤3 адамдық шағын команда үшін тегін; коммерциялық шектен асқанда ақылы лицензия қажет) | Шартты (команда мөлшеріне сай тексеру қажет) |
| **Playwright / playwright-core** | `07-uss-squalus/render_3d_scenes.mjs`, `growkaz-stickman-studio` | Apache-2.0 | Рұқсат етілген |
| **FFmpeg / FFprobe** | Барлық рендер, `xfade`, `lanczos`, `loudnorm`, `ebur128`, `showwavespic` және 10 Гц MAD қозғалыс талдауы | LGPL / GPL (CLI арқылы шақыру) | Рұқсат етілген |
| **Sculta (`sculta-3d`)** (`https://github.com/wrong-nebula/sculta`) | `episodes/06-jascon4-okene/ai-studio-app-v2/sculta/*.sculta` параметрлік 3D GLB генерациясы | Open-source (`npx -y sculta-3d`) | Рұқсат етілген |
| **@huggingface/transformers (`Xenova/whisper-tiny.en`)** | Сөз/пауза таймингін шығару (`extract_aistudio_timestamps.mjs`) | Apache-2.0 / MIT | Рұқсат етілген |
| **React / Vite / NumPy / Pillow (PIL)** | UI, 2D пластиналар, аудио DSP, 1280×720 обложка генераторы | MIT / BSD-3-Clause / HPND | Рұқсат етілген |

---

## 2. Voice / TTS модельдері мен дауыс көздері

| Көз / Модель | Жергілікті жолы | Лицензия / Шарт | Мәртебе |
|---|---|---|---|
| **Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice** (`https://github.com/QwenLM/Qwen3-TTS`) | `tools/voice/models/Qwen3-TTS-12Hz-1.7B-CustomVoice/` (4.31 ГБ) | Apache-2.0 (ашық модель) | Орнатылған, тестіленген |
| **onnx-community/Kokoro-82M-v1.0-ONNX** + `kokoro-js` | `tools/voice/models/onnx-community/` (88 МБ) | Apache-2.0 | Орнатылған (резерв) |
| **Xenova Whisper ONNX** | `tools/voice/models/Xenova/` (41 МБ) | MIT / Apache-2.0 | Орнатылған (тайминг) |
| **Google AI Studio (Charon дауысы)** | `episodes/06-jascon4-okene/` және `07-uss-squalus/public/audio/voice_aistudio/` | Google AI Studio / Gemini Terms of Service | Соңғы 2 эпизодта қолданылған (коммерциялық шарттарын Google AI Studio ToS бойынша өзекті ұстау қажет) |

---

## 3. Дыбыстық эффектілер (SFX) мен аудио архитектура

| Көз | Жергілікті жолы | Алынған бөлігі | Лицензия | Коммерциялық мәртебе |
|---|---|---|---|---|
| **Openverse Audio API / Freesound CC0** | `episodes/06-jascon4-okene/public/audio/real_sfx_wav/` және `episodes/07-uss-squalus/public/audio/real_sfx_wav/` | Нақты жазылған су, металл, тыныс, қолғап, жел, whoosh SFX файлдары. Толық авторлар мен URL-дер: `episodes/06-jascon4-okene/sfx_credits.md` және `episodes/07-uss-squalus/sfx_credits.md` | **CC0 1.0 Universal** (Public Domain) | Толық рұқсат етілген |
| **rudqlsdla/foleykit** (`https://github.com/rudqlsdla/foleykit`) | `studio/audio/foley_lib.py` (тек архитектура идеясы) | Процедуралық DSP фоли тәсілі; код 100% өзіміздікі | CC0 1.0 | Рұқсат етілген (`studio/audio/LICENSES.md`) |
| **maximilianfeix/plinkfx** (`https://github.com/maximilianfeix/plinkfx`) | `studio/audio/foley_lib.py` (архитектура идеясы) | Жеңіл процедуралық SFX принципі | MIT / CC0 | Рұқсат етілген |
| **DanielSWolf/rhubarb-lip-sync** (`https://github.com/DanielSWolf/rhubarb-lip-sync`) | `studio/cast/expression-controller.js` | Тек `mouthCues` JSON форматын қолдау (бинар орнатылмаған) | MIT | Рұқсат етілген |
| **met4citizen/TalkingHead** (`https://github.com/met4citizen/TalkingHead`) | Орнатылмаған (тек эмоция интерполяция идеясы) | Код — MIT, бірақ Ready Player Me аватарлары **CC BY-NC 4.0** (коммерциялық емес) → аватарлар алынбаған | MIT (код) / CC BY-NC (аватар) | Тек идея; аватарлар тыйым салынған |

---

## 4. Бенчмаркке қосылған сыртқы open-source репозиторийлер (`animation-benchmark/_repos/`)

Бұл репозиторийлер салыстырмалы зерттеу үшін клондалған және `.gitignore` арқылы GitHub-қа жүктелмейді:

| Қалта | Репозиторий URL | Тексерілген лицензия |
|---|---|---|
| `01-cinecode` | `https://github.com/zakariaf/cinecode.git` | MIT License (Copyright 2026 Zakaria Fatahi) |
| `02-every-frame-is-code` | `https://github.com/kiselas/every-frame-is-code.git` | MIT License (Copyright 2026 Aleksandr) |
| `03-cinematic-video-skill` | `https://github.com/mylxsw/cinematic-video-skill.git` | MIT License (Copyright 2026 mylxsw) |
| `04-video-shotcraft` | *(origin оқылмады — ішкі `.git` жоқ)* | Apache License 2.0 |
| `05-video-motion-craft` | `https://github.com/vibegameengine/video-motion-craft.git` | MIT License (Copyright 2026 vibegameengine) |
| `06-motion-lab` | `https://github.com/berlinify/motion-lab.git` | **Лицензия файлы табылмады** (кодты көшірмеу керек) |
| `07-marketing-videos` | `https://github.com/sub-level/marketing-videos.git` | MIT License (Copyright 2026 Sub Level) |

---

## 5. Скиллдер мен плагин архивтері

- **`.agents/skills/` (14 скилл):** `ffmpeg-skill`, `real-sfx`, `remotion-best-practices`, `img2threejs`, `modly-cli`, `inkbeat-shorts`, `kaz-documentary`, `growkaz-cutout-tales`, `make-2d-video`, `new-video`, `render-video`, `video-sound`, `video-styles`, `p5-brush`.
- **`growkaz-stickman-studio/`** және **`archive/plugins/`:** GrowKaz / Kaz Documentary / Inkbeat Shorts жинақтары (сыртқы лицензия шарттарын жеке плагин архивтері ішінде сақтаңыз; егер репо **public** болса, үшінші тараптың жабық плагин архивтерін жарияламас бұрын лицензиясын нақтылау ұсынылады).
- **`episodes/02-tromelin-island/public/archive/`:** 7 архивтік сурет — Public Domain / NASA / Wikimedia көздерін `episodes/02-tromelin-island/research/` арқылы қайта растамайынша жаңа видеода қолданбау керек.

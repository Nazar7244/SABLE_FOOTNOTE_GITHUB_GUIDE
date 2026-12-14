# Sable Footnote — Өндіріс Базасы (Production Repository)

**Sable Footnote** ағылшын тіліндегі dark history деректі арнасына арналған қайта қолданылатын өндірістік база (Three.js + Remotion + Playwright + Python/FFmpeg + жергілікті TTS және CC0 SFX).

> Толық инвентаризация мен қолдану картасы: [ASSET_CATALOG.md](ASSET_CATALOG.md)  
> Визуал ережелер: [STYLE_GUIDE.md](STYLE_GUIDE.md)  
> Рендер командалары: [RENDER_GUIDE.md](RENDER_GUIDE.md)  
> Сыртқы көздер мен лицензиялар: [SOURCES.md](SOURCES.md)

---

## 1. Жоба картасы

| Жол | Қызметі | GitHub-қа қосу |
|---|---|---|
| `studio/` | Қайта қолданылатын бекітілген жүйе: `cast/` (`growkaz-25d.js`, `expression-controller.js`, `rig-25d.js`), `motion/` (`camera-rig.js`, `qa_motion.py`, `audio-sync.py`), `world/` (`glb-loader.js`), `textures/brass-aged/`, `audio/` (`mixer.py`, `foley_lib.py`), `motion-system/` (Remotion 9 модулі), `retention/`, `sand-city/` (бекітілген стиль эталоны) | Иә (`node_modules/`, `build/`, `out/*.mp4,*.wav` қосылмайды) |
| `episodes/_template/` | Жаңа эпизод бастауға арналған бос қаңқа (`research/`, `script/`, `motion/`, `retention/`, `src/`, `public/`, `build/`, `out/`, `publish/`) | Иә |
| `episodes/07-uss-squalus/` | Ең соңғы аяқталған эпизод (2026-12-14): дербес `3d/index.html` + Playwright рендер + `DocPlates.jsx` + AI Studio (Charon) + Real CC0 SFX | Код, сценарий, кредиттер — иә; `build/`, `*.mp4`, `*.wav` — жоқ |
| `episodes/06-jascon4-okene/` | Алдыңғы эпизод (2026-12-13): `ai-studio-app-v2/` (Vite+React+Three.js), 10 GLB модель (`public/models/`), 103 аудиофайл базасы, `assemble_full_cut_v2.py` | Код, GLB (шағын <1 МБ), кредиттер — иә; ауыр медиа — жоқ |
| `episodes/01..05-*` | Ертерек эпизодтар (`01-flannan-isles`, `02-tromelin-island`, `03-dyatlov-pass-demo`, `04-tromelin-*`, `05-tromelin-cinematic`) | Тек код/мәтін (медиасыз) |
| `tools/voice/` | Жергілікті TTS (`qwen3_tts_engine.py`, `emotion-engine.mjs`, `generate-episode-voice.mjs`, Whisper выравнивание) | Тек скрипттер (`models/` ~4.4 ГБ және `kokoro-runtime/` қосылмайды) |
| `agents/` | AI агент рөлдері мен протокол (`COLLABORATION.md`, `retention-director/`, `motion-design-director/`) | Иә |
| `.agents/` | Скиллдер (14 дана), ережелер (`graphify.md`, `dispatcher-3d.md`), воркфлоулар | Иә (кэшсіз) |
| `growkaz-stickman-studio/` | 2D stickman/cutout движогы (скиллдер сілтейтін жол — орнын ауыстырмау керек) | Код — иә (`node_modules/` — жоқ) |
| `library/` | Бұрынғы шығарылымдардың бастапқы кодтары (`bolashaq-2030`, `dyatlov-pass`, `nazino-1933`) | Иә (1.2 МБ) |
| `animation-benchmark/` | Сыртқы 7 open-source видео-жүйенің бенчмаркі (~3.56 ГБ) | `_repos/` игнорланады |
| `archive/plugins/` | Бастапқы плагин архивтері (2.2 МБ) | Қалауыңыз бойынша |
| `side-projects/` | Арнаға қатысы жоқ тәжірибелер (~1.88 ГБ: Wireshark есебі, калькулятор, HyperFrames тесті, `img2threejs-test`) | Арна репозиторийінен бөлек ұстау ұсынылады |

---

## 2. Бастау тәртібі (жаңа эпизод немесе жаңа ПК)

1. **Орта талаптары:**
   - Node.js 20+ және `npm`
   - Python 3.10+ (`numpy`; Qwen3-TTS үшін `torch`, `qwen-tts`/`transformers`)
   - `ffmpeg` және `ffprobe` (`PATH`-та болуы тиіс)
2. **Тәуелділіктерді орнату (қажетті конвейерге қарай):**
   - Remotion жүйесі: `cd studio/motion-system && npm install`
   - Эпизод 06 React/Three.js қосымшасы: `cd episodes/06-jascon4-okene/ai-studio-app-v2 && npm install`
   - Kokoro TTS резерві: `cd tools/voice && npm install`
   - Qwen3-TTS моделі (~4.3 ГБ): `python tools/voice/download_qwen3_model.py`
3. **Жаңа эпизод ашу:**
   - `episodes/_template/` қалтасын `episodes/<NN-slug>/` етіп көшіріңіз.
   - `research/sources.md` және `script/script.json` толтырыңыз.
   - Дыбыс, 3D/2.5D сахна, превью және финал рендерін [RENDER_GUIDE.md](RENDER_GUIDE.md) бойынша іске қосыңыз.

---

## 3. GitHub-қа дайындық күйі

- **Қазіргі мәртебе:** `c:\youtube_python` ішінде жеке `.git` репозиторийі әлі инициализацияланбаған (`git init` жасалмаған, GitHub-қа жүктелмеген).
- **Құпия деректер тексерісі:** Код ішінен API кілттер (`AIza*`, `sk-*`, `ghp_*`, `hf_*`) табылмады. Тек `.env.example` үлгілері бар.
- **`.gitignore` жаңартылды:** `node_modules/`, `.cache/`, `.remotion/`, `build/`, `*.mp4`, `*.wav`, `tools/voice/models/`, `tools/voice/kokoro-runtime/`, `animation-benchmark/_repos/`, `.env*`, `*.key`, `*.pem` толық жабылды.
- **Көлемді материалдарды сақтау стратегиясы:**
  - **GitHub (негізгі репо):** тек код, JSON сценарийлер/таймингтер, құжаттар, шағын GLB (<1 МБ, барлығы ~3.5 МБ), кредит кестелері.
  - **Сыртқы бұлт (Google Drive / Cloudflare R2 / Backblaze B2) немесе GitHub Releases:** дайын `.mp4` рендерлер, `.wav` стемдер мен SFX бумалары (12+ ГБ).
  - **Қайта жүктелетін кэш (сақтау қажет емес):** `tools/voice/models/` (4.4 ГБ, HuggingFace-тен жүктеледі), `node_modules/`, `.remotion/` (281 МБ), `.cache/` (169 МБ).

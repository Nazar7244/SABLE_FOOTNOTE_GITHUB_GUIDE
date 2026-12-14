# Sable Footnote — Продюсердің Біртұтас GitHub Нұсқаулығы

> Бұл құжат жобада нақты бар файлдар мен кодтан тексерілген командаларға сүйенеді. Толық егжей-тегжейлері негізгі 5 құжатта: [README.md](README.md), [STYLE_GUIDE.md](STYLE_GUIDE.md), [ASSET_CATALOG.md](ASSET_CATALOG.md), [RENDER_GUIDE.md](RENDER_GUIDE.md), [SOURCES.md](SOURCES.md).

---

## 0. Продюсерлік нұсқаулық (Жаңа эпизодтар стандарты)

### 0.1. Негізгі құралдар

1. **3D объект жасау (Sculta → Three.js):**
   - Жаңа 3D модельдер **Sculta (`sculta-3d`)** арқылы жасалады (`episodes/06-jascon4-okene/ai-studio-app-v2/sculta/*.sculta` және `src/components/ScultaStudioModal.tsx`):
     ```powershell
     npx -y sculta-3d eval --scene --strict `
       --out episodes/<NN-slug>/public/models/<name>.glb `
       --render episodes/<NN-slug>/build/<name>_preview.png `
       --draw episodes/<NN-slug>/build/<name>_blueprint.svg `
       episodes/<NN-slug>/sculta/<name>.sculta
     ```
   - Жарамды дайын `.glb` жобада бар болса, жаңадан жасамай **соны қайта пайдаланамыз** (15 бірегей модель: `episodes/06-jascon4-okene/ai-studio-app-v2/public/models/*.glb`, `episodes/02-tromelin-island/public/models/*.glb`, `studio/demo-scene/models/*.glb` — толық тізім [ASSET_CATALOG.md](ASSET_CATALOG.md) §3). Басқа 3D модель сайттары міндетті қадамға кірмейді.
   - **GLB-ді қолданыстағы Three.js сахнасына қосу тәртібі:**
     - `studio/world/glb-loader.js` ішіндегі `loadNoirGLB(url, { targetHeight, position, rotationY, noirGrade })` арқылы жүктеу, масштабтау, көлеңке беру (`castShadow`/`receiveShadow`) және материал бояуын реттеу (`studio/sand-city/index.html` ішінде тексерілген); немесе
     - `GLTFLoader` арқылы жүктеп, меш атауларына сай материал тағайындау (`episodes/06-jascon4-okene/ai-studio-app-v2/src/scene/SwallowedLighthouseBuilder.ts` ішіндегі `applyCinemaMaterialsToSculta` үлгісі).
2. **Ағылшынша диктор (Google AI Studio + `Charon`):**
   - Негізгі диктор — **Google AI Studio (`Charon` дауысы)**. Дайын WAV файлдары бар болса, тікелей соларды қолданамыз (`episodes/07-uss-squalus/public/audio/voice_aistudio/raw_part1_hook.wav`, `raw_part2_history.wav`, `raw_part3_rescue.wav`; `episodes/06-jascon4-okene/public/audio/voice_aistudio/`).
   - **Қысқа деректі оқылымға қарқын, тон және пауза беру:** сабырлы, төмен деректі баритон, қысқа сөйлемдер; бұрылыс және кульминация алдында `0.25–0.88 с` айқын үзіліс қалдыру (үлгі: `episodes/07-uss-squalus/script/script.json` ішінде `"Then the cable jammed."` алдындағы үзіліс және `build_audio_aistudio.py` ішіндегі сегменттік орналастыру). Сөз шекаралары `extract_aistudio_timestamps.mjs` (`Xenova/whisper-tiny.en`), ал үзілістер `inspect_aistudio_pauses.py` (`-42 dBFS` RMS талдауы) арқылы өлшенеді.
   - **Qwen3-TTS (`tools/voice/qwen3_tts_engine.py`)** негізгі өндіріс қадамынан алынып, тек **бұрынғы жоба жазбалары мен резерв** ретінде қалдырылады (`ASSET_CATALOG.md` §6, `SOURCES.md` §2).
3. **Дыбыс қоры және CC0 SFX:**
   - Алдымен жобада бар WAV/SFX қоры қолданылады: `episodes/06-jascon4-okene/public/audio/real_sfx_wav/` (103 файл) және `episodes/07-uss-squalus/public/audio/real_sfx_wav/` (38 файл).
   - Жетіспеген жел, су, металл немесе аяқ дыбысына **Freesound-тан CC0 1.0** жазба ізделеді (`episodes/07-uss-squalus/fetch_squalus_sfx.py` Openverse Audio API арқылы).
   - Әрбір алынған дыбыстың файлы, атауы, авторы, URL-і және `CC0 1.0` лицензиясы [SOURCES.md](SOURCES.md) және эпизодтың `sfx_credits.md` (`episodes/06-jascon4-okene/sfx_credits.md`, `episodes/07-uss-squalus/sfx_credits.md`) файлында тіркеледі.
4. **Диктор мен SFX миксі (`mixer.py` + FFmpeg) және Audacity:**
   - Біріктіру `studio/audio/mixer.py` (`spatialize`, `apply_volume_curve`, `duck_under_voice`, `mux_loudnorm`) және **FFmpeg** (`loudnorm`, `ebur128`, `showwavespic`) арқылы жасалады.
   - **Диктор сөйлегенде фонды бәсеңдету:** `duck_under_voice(bed, voice, sr, duck_db=-7.5, threshold=0.02)` функциясы 120 мс RMS орауыш пен 180 мс тегістеу арқылы диктор белсенді кезде фон мен SFX деңгейін `-7.5 dB` (немесе `-8.5 dB`, `06-jascon4-okene`) дейін жұмсақ түсіреді.
   - **Audacity** — жеке `.wav` файлын қолмен кесу, тазалау немесе деңгейін түзету қажет болғанда ғана қолданылатын қосымша құрал (автоматты конвейер бөлігі емес).
5. **Нақты қолданылатын GitHub репозиторийлері:**
   - `wrong-nebula/sculta` (`npx -y sculta-3d`) — параметрлік `.sculta` файлдарынан 3D `.glb`, алдын ала PNG және SVG сызбаларын генерациялау (`episodes/06-jascon4-okene/ai-studio-app-v2/sculta/`).
   - `rudqlsdla/foleykit` (CC0 1.0) және `maximilianfeix/plinkfx` (MIT/CC0) — `studio/audio/foley_lib.py` ішіндегі нөлдік тәуелділікті процедуралық DSP фоли архитектурасы (соның ішінде `noir_drone`, `studio/audio/LICENSES.md`).
   - `DanielSWolf/rhubarb-lip-sync` (MIT) — `studio/cast/expression-controller.js` ішінде диалогтық `mouthCues` JSON форматын қолдау (бинар орнатылмаған).
   - `petergpt/cpp-3d-styles` (`#569`, `#62`) — `episodes/07-uss-squalus/script/script.json` және `DocPlates.jsx` ішіндегі су асты жарық конусы мен көгілдір рефракция референсі.
   - `QwenLM/Qwen3-TTS` (Apache-2.0) — бұрынғы жоба жазбалары мен резервтік TTS (`tools/voice/qwen3_tts_engine.py`, негізгі қадамда қолданылмайды).

---

### 0.2. Продюсердің шешімі және референстер

- **Жаңа идеяны шешу тәртібі:** Жаңа тақырып келгенде алдымен бар референстер мен ассеттер қаралады, содан кейін кадрдың басты оқиғасын жеткізуге нақты элементтер таңдалады:
  - **Модель:** дайын GLB (`sable_swallowed_lighthouse.glb`, `sable_astrolabe_rotunda.glb` т.б.) немесе процедуралық ландшафт/сәулет.
  - **Персонаж / Қол:** кейіпкер эмоциясы мен жүрісі үшін `studio/cast/growkaz-25d.js` + `studio/cast/expression-controller.js`, ал затпен тікелей әрекеттесетін ірі план үшін `makeHand()` (`episodes/07-uss-squalus/3d/index.html`).
  - **Материал / Жарық:** `studio/textures/brass-aged/*.png` + процедуралық `CanvasTexture`, `PMREMGenerator` орта шағылысуы, айқын жылы/суық немесе төмен күн контрасты, жеңіл FBM шейдер-тұман.
  - **Камера / Дыбыс:** `studio/motion/camera-rig.js` (`applyNoirEasing`) үздіксіз ашылу траекториясы және `studio/audio/mixer.py` + CC0 SFX.
- **Сынақ мәртебесі және стандартты бекіту:**
  - `studio/sand-city/out/sable_sand_city_720p30.mp4` ішіндегі **Sand City-дің 3D жолаушысы (`makeExplorer`) ресми түрде «сынақ»** деп белгіленеді.
  - **2.5D (`growkaz-25d.js`) әлде 3D арнаның түпкілікті стандарты болатынын арна иесі (сіз) бекітесіз.**
- **Нақты референс жолдары және қай элементі алынатыны:**
  - `episodes/02-tromelin-island/out/tromelin-island-test-30s-v5.mp4` (және `studio/cast/growkaz-25d.js`) → **2.5D GrowKaz кейіпкері** (`#13151a` сия контуры, бет мимикасы, көз/қас, киім мен жел физикасы).
  - `studio/sand-city/out/sable_sand_city_v2_growkaz_720p30.mp4` және `studio/sand-city/build/qa/final_v2_6up.jpg` → **GrowKaz 2.5D кейіпкерін Three.js 3D ландшафт + GLB мұнара + жеңіл FBM шаңмен** біріктіру үлгісі.
  - `episodes/07-uss-squalus/out/squalus_final_1080p30_real_sfx.mp4` және `episodes/07-uss-squalus/build/qa/full_cut_1080_24up.jpg` → **3D cutaway қимасы, `makeHand()` макро-қол, Remotion `DocPlates.jsx` схемалары және FFmpeg `xfade` монтажы**.
  - `episodes/06-jascon4-okene/out/jascon4_final_1080p30_real_sfx.mp4` және `episodes/06-jascon4-okene/build/qa/full_cut_v2_24up.jpg` → **Sculta GLB интерьерлері мен ірі пландағы қол түйісуі**.
  - [REFERENCE_GUIDE.md](REFERENCE_GUIDE.md) → **3D Merge V2** түс палитрасы (`#111820`, `#303D48`, `#D8CBB4`, `#A5814E`, `#963F35`) және Anti-HUD ережесі.

---

### 0.3. Екі жұмыс реті (Кодтан тексерілген командалар мен файлдар)

#### A. Жылдам стиль сынағы (10–12 с, бір үздіксіз кадр, 720p / 30 fps, дикторсыз)
1. **3 бақылау кадрын тексеру:**
   - Команда: `node studio/sand-city/render_sand_city.mjs --mode=keyframes --w=1280 --h=720`
   - Кіріс: `studio/sand-city/index.html`, `studio/cast/growkaz-25d.js`, `studio/cast/expression-controller.js`, `studio/motion/camera-rig.js`, `studio/world/glb-loader.js`, `studio/textures/brass-aged/*.png`, `episodes/06-jascon4-okene/ai-studio-app-v2/public/models/sable_swallowed_lighthouse.glb`
   - Шығыс: `studio/sand-city/build/qa/sand_v2_01_start_f45.jpg`, `sand_v2_02_mid_f155.jpg`, `sand_v2_03_end_f340.jpg`
2. **12 с 720p30 дыбыссыз рендер:**
   - Команда: `node studio/sand-city/render_sand_city.mjs --mode=full --w=1280 --h=720`
   - Шығыс: `studio/sand-city/build/sand_city_v2_silent_720p30.mp4`
3. **Атмосфералық дыбыс қосу (дикторсыз, `SpatialMix` + `noir_drone` + CC0 SFX):**
   - Команда: `python studio/sand-city/build_audio.py`
   - Кіріс: `studio/sand-city/build/sand_city_v2_silent_720p30.mp4`, `studio/audio/mixer.py`, `studio/audio/foley_lib.py`, 4 CC0 `.wav` SFX (`episodes/07-uss-squalus/public/audio/real_sfx_wav/ocean_wind_01_d39bff41.wav`, `whoosh_real_02_eab8a6e2.wav` және `episodes/06-jascon4-okene/public/audio/real_sfx_wav/glove_friction_03_e484e2f1.wav`, `metal_creak_02_b040d4e9.wav`)
   - Шығыс: `studio/sand-city/out/sable_sand_city_v2_growkaz_720p30.mp4`

#### B. Финал өндіріс (Толық эпизод, 1080p / 30 fps, `Charon` диктор + CC0 SFX)
*(Төмендегі командалар `episodes/07-uss-squalus/` кодынан тікелей тексерілген; жаңа эпизод үшін `episodes/<NN-slug>/` ішіне бейімделеді.)*
1. **Сахналарды рендерлеу:**
   - *(Қажет болса Sculta GLB генерациясы)*: `npx -y sculta-3d eval --scene --strict --out ...glb ...sculta`
   - 3D/2.5D клиптер: `node episodes/07-uss-squalus/render_3d_scenes.mjs --w=1920 --h=1080 --concurrency=4 --skipExisting=1`
   - Кіріс: `episodes/07-uss-squalus/3d/index.html` → Шығыс: `episodes/07-uss-squalus/public/clips/*.mp4`, `episodes/07-uss-squalus/build/qa/thumb_raw.jpg`
2. **AI Studio (`Charon`) диктор WAV-тарын алу және тайминг шығару:**
   - Кіріс: `episodes/07-uss-squalus/public/audio/voice_aistudio/raw_part1_hook.wav`, `raw_part2_history.wav`, `raw_part3_rescue.wav`
   - Сөз/пауза таймингі: `node episodes/07-uss-squalus/extract_aistudio_timestamps.mjs` → Шығыс: `episodes/07-uss-squalus/build/whisper_words_aistudio.json`; пауза тексеру: `python episodes/07-uss-squalus/inspect_aistudio_pauses.py`
3. **Бастапқы диктор + SFX миксі және монтаж:**
   - Аудио: `python episodes/07-uss-squalus/build_audio_aistudio.py` → Шығыс: `episodes/07-uss-squalus/public/audio/narration_aistudio.wav`, `master_mix.wav`, `captions.srt`, `episodes/07-uss-squalus/script/timing.json`
   - Монтаж (`xfade`, `lanczos` 1080p, `bt709`): `python episodes/07-uss-squalus/assemble_full_cut.py --width 1920 --height 1080`
   - Кіріс: `public/clips/*.mp4`, `build/doc_plates_reel_720p30.mp4`, `public/audio/master_mix.wav` → Шығыс: `episodes/07-uss-squalus/out/squalus_final_1080p30.mp4`, `build/qa/full_cut_1080_24up.jpg`
4. **Қозғалыс пиктеріне сай нақты CC0 SFX миксі және финал MP4:**
   - *(Жаңа SFX керек болса)*: `python episodes/07-uss-squalus/fetch_squalus_sfx.py`
   - 10 Гц MAD қозғалыс талдауы: `python episodes/07-uss-squalus/detect_video_moments.py` → Шығыс: `episodes/07-uss-squalus/motion/detected_moments.json`
   - Нақты CC0 SFX миксі + финал MP4: `python episodes/07-uss-squalus/build_real_sfx_mix.py` → Шығыс: `episodes/07-uss-squalus/out/squalus_final_1080p30_real_sfx.mp4`, `out/squalus_sfx_stem.wav`, `public/audio/master_mix_real_sfx.wav`, `motion/real_sfx_cues.json`, `sfx_credits.md`
   - Обложка (Pillow) және QA: `python episodes/07-uss-squalus/build_thumbnail.py` (`publish/thumbnail.jpg`), `python episodes/07-uss-squalus/verify_real_sfx_qa.py`, `python studio/motion/qa_motion.py --video episodes/07-uss-squalus/out/squalus_final_1080p30_real_sfx.mp4`

---

### 0.4. GitHub-тан алғанда (Репо құрамы және `.gitignore` тексерісі)

- **Репомен бірге келеді:**
  - Құжаттар мен конфигурация: `README.md`, `ASSET_CATALOG.md`, `STYLE_GUIDE.md`, `RENDER_GUIDE.md`, `SOURCES.md`, `REFERENCE_GUIDE.md`, `SABLE_FOOTNOTE_GITHUB_GUIDE.md`, `AGENTS.md`, `.gitignore`
  - Қайта қолданылатын жүйе (`studio/`): `cast/growkaz-25d.js`, `cast/expression-controller.js`, `motion/camera-rig.js`, `motion/qa_motion.py`, `world/glb-loader.js`, `textures/brass-aged/*.png`, `audio/mixer.py`, `audio/foley_lib.py`, `sand-city/` (`index.html`, `render_sand_city.mjs`, `build_audio.py`), `motion-system/` (Remotion кодтары), `retention/analyzer.py`
  - Шаблон, агенттер, скиллдер және модельдер: `episodes/_template/`, `agents/`, `.agents/`, `.glb` және `.sculta` файлдары, `tools/voice/` скрипттері, эпизод кодтары мен `sfx_credits.md`
- **Бөлек алынады / орнатылады:**
  - `node_modules/` пакеттері (`playwright-core`, `three`, `@huggingface/transformers`, `remotion` — `npm install`)
  - Headless браузер (`.remotion/chrome-headless-shell/` немесе `npx playwright install`, жүйеде Chrome болмаса)
  - Диктор WAV-тары (`episodes/<NN-slug>/public/audio/voice_aistudio/*.wav`, Google AI Studio-дан)
  - CC0 SFX `.wav` қорлары (`episodes/06-jascon4-okene/public/audio/real_sfx_wav/`, `episodes/07-uss-squalus/public/audio/real_sfx_wav/` — бұлттан немесе `fetch_squalus_sfx.py` арқылы)
  - Резервтік TTS/Whisper модельдері (`tools/voice/models/` — Whisper ONNX 41 МБ, резервтік Qwen3-TTS 4.31 ГБ / Kokoro 88 МБ)
- **`.gitignore` тексерісі (жылдам стиль сынағы `studio/sand-city/` үшін):**
  - `studio/sand-city/index.html`, `render_sand_city.mjs`, `build_audio.py`, `studio/cast/growkaz-25d.js`, `studio/cast/expression-controller.js`, `studio/motion/camera-rig.js`, `studio/world/glb-loader.js`, `studio/textures/brass-aged/*.png`, `episodes/06-jascon4-okene/ai-studio-app-v2/public/models/sable_swallowed_lighthouse.glb`, `studio/audio/mixer.py` және `foley_lib.py` **`.gitignore`-пен жабылмаған (репомен бірге келеді)**.
  - Жабылатындар: `node_modules/`, `.remotion/`, `build/`, `*.mp4` және `*.wav` — яғни дыбыссыз 720p превьюге тек `npm install` (және салыстырмалы жол) керек, ал `build_audio.py` қолданатын 4 `.wav` SFX файлы `.gitignore` (`*.wav`) астында болғандықтан бөлек алынады.
- **Репоға қатысты жолдар ескертуі:** Нұсқаулықта репо-салыстырмалы жолдар қолданылды. Алайда қолданыстағы кейбір скрипттердің кодында (`studio/sand-city/render_sand_city.mjs`, `studio/sand-city/build_audio.py`, `episodes/07-uss-squalus/render_3d_scenes.mjs`, `assemble_full_cut.py`, `build_audio_aistudio.py`, `build_real_sfx_mix.py`, `build_thumbnail.py`, `detect_video_moments.py`, `fetch_squalus_sfx.py`, `inspect_aistudio_pauses.py`, `verify_real_sfx_qa.py`) `ROOT` айнымалысы әзірше абсолют жол ретінде жазылған — жаңа компьютерде іске қосу алдында оны салыстырмалы жолға (`import.meta.url` / `Path(__file__).resolve()`) ауыстырып тексеру қажет.

---


<!-- BEGIN README.md -->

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

- **Қазіргі мәртебе:** түбірлік қалтада жеке `.git` репозиторийі әлі инициализацияланбаған (`git init` жасалмаған, GitHub-қа жүктелмеген).
- **Құпия деректер тексерісі:** Код ішінен API кілттер (`AIza*`, `sk-*`, `ghp_*`, `hf_*`) табылмады. Тек `.env.example` үлгілері бар.
- **`.gitignore` жаңартылды:** `node_modules/`, `.cache/`, `.remotion/`, `build/`, `*.mp4`, `*.wav`, `tools/voice/models/`, `tools/voice/kokoro-runtime/`, `animation-benchmark/`, `side-projects/`, `.tmp/`, `*.tflite`, `*.zip`, `.env*`, `*.key`, `*.pem` толық жабылды.
- **Көлемді материалдарды сақтау стратегиясы:**
  - **GitHub (негізгі репо):** тек код, JSON сценарийлер/таймингтер, құжаттар, шағын GLB (<1 МБ, барлығы ~3.5 МБ), кредит кестелері.
  - **Сыртқы бұлт (Google Drive / Cloudflare R2 / Backblaze B2) немесе GitHub Releases:** дайын `.mp4` рендерлер, `.wav` стемдер мен SFX бумалары (12+ ГБ).
  - **Қайта жүктелетін кэш (сақтау қажет емес):** `tools/voice/models/` (4.4 ГБ, HuggingFace-тен жүктеледі), `node_modules/`, `.remotion/` (281 МБ), `.cache/` (169 МБ).

### 3.1. Таза көшірмеден (`sable-footnote-github-starter.zip`) қысқа превью тексерісі

`sable-footnote-github-starter.zip` уақытша таза қалтаға ашылып, `studio/sand-city/` қысқа превью командасы тексерілді:

- **Сыналған командалар:**
  - `node studio/sand-city/render_sand_city.mjs --mode=keyframes --w=1280 --h=720`
  - `python studio/sand-city/build_audio.py`
- **Нәтиже (осы ПК-да түпнұсқа репо орнында тұрғанда):**
  - `render_sand_city.mjs` ішіндегі `ROOT` абсолют жолы түпнұсқа папкаға сілтегендіктен команда 3 кадр шығарды: `studio/sand-city/build/qa/sand_v2_01_start_f45.jpg`, `sand_v2_02_mid_f155.jpg`, `sand_v2_03_end_f340.jpg` (толық 12 с превью: `studio/sand-city/out/sable_sand_city_v2_growkaz_720p30.mp4`).
- **Нәтиже (оқшауланған таза GitHub клонында — `ROOT` таза көшірмеге бағытталғанда):** **ЖҮРМЕДІ.** Нақты жетіспеген бөліктер:
  1. `episodes/06-jascon4-okene/ai-studio-app/node_modules/playwright-core` (`Error: Cannot find module ...playwright-core`) — `node_modules/` GitHub-қа кірмейді.
  2. `episodes/06-jascon4-okene/ai-studio-app/node_modules/three` — Three.js модулі таза көшірмеде жоқ (`npm install` қажет).
  3. `.remotion/chrome-headless-shell/win64/chrome-headless-shell-win64/chrome-headless-shell.exe` — таза көшірмеде жоқ (жүйеде Chrome болмаса `npx playwright install` қажет).
  4. Дыбыс миксі (`build_audio.py`) `ffmpeg` қатесімен тоқтады: `*.wav` файлдары `.gitignore` арқылы алынып тасталғандықтан, `episodes/07-uss-squalus/public/audio/real_sfx_wav/ocean_wind_01_d39bff41.wav`, `whoosh_real_02_eab8a6e2.wav` және `episodes/06-jascon4-okene/public/audio/real_sfx_wav/glove_friction_03_e484e2f1.wav`, `metal_creak_02_b040d4e9.wav` жетіспеді.
  5. `studio/sand-city/render_sand_city.mjs` және `build_audio.py` ішінде `ROOT` абсолют жолы бекітіліп қалған (жаңа ПК-да салыстырмалы жолға ауыстыру қажет).

---


<!-- BEGIN STYLE_GUIDE.md -->

# Sable Footnote — Бекітілген Визуал Стиль Нұсқаулығы (`STYLE_GUIDE.md`)

Бұл құжат **Sable Footnote** арнасының ресми түрде **бекітілген (закреплённый) өндіріс стандартын** сипаттайды. Барлық жаңа эпизодтар мен GitHub үлгілері осы стильге сүйенеді.

---

## 1. Бекітілген Эталон (Locked Master Standard)

- **Эталонды кейіпкер және сәтті біріктірілген стиль сынағы:**
  - Персонаж эталоны: [`episodes/02-tromelin-island/out/tromelin-island-test-30s-v5.mp4`](episodes/02-tromelin-island/out/tromelin-island-test-30s-v5.mp4)
  - 3D орта + бекітілген кейіпкер + студиялық құралдар эталоны: [`studio/sand-city/out/sable_sand_city_v2_growkaz_720p30.mp4`](studio/sand-city/out/sable_sand_city_v2_growkaz_720p30.mp4)
  - Макро-қол + 3D cutaway + 2D пластина эталоны: [`episodes/07-uss-squalus/out/squalus_final_1080p30_real_sfx.mp4`](episodes/07-uss-squalus/out/squalus_final_1080p30_real_sfx.mp4)

**Бекітілген гибрид формуласы:**  
**GrowKaz / Tromelin v5 2.5D кейіпкері** (`studio/cast/growkaz-25d.js` + `expression-controller.js`) **Three.js 3D диорамасының** (GLB + процедуралық геометрия + PBR/процедуралық текстура + нақты көлеңкелер + жеңіл шейдер-тұман) ішінде ойнайды; макро-қол кадрлары `makeHand()` арқылы, ал деректі схемалар/карталар `DocPlates.jsx` немесе `studio/motion-system/` арқылы қосылады.

---

## 2. Персонаж (Character — Бекітілген Стандарт)

- **Негізгі движок:** [`studio/cast/growkaz-25d.js`](studio/cast/growkaz-25d.js) (`createGrowKazActor`, түпнұсқасы `episodes/02-tromelin-island/src/characters-tromelin-25d.js`).
- **Визуал ерекшелігі:**
  - 768×1152 Canvas-та салынған айқын `#13151a` сия-контурлы (`lineWidth = 11`) GrowKaz-стильді 2.5D кейіпкер: дөңгелектеу бас, теріс-жылы бет градиенті, жіңішке аяқ-қол, жиекті бас киім/сәлде/шаш, мойын орамал, тігілген/жолақты пальто.
  - **Мимика мен қозғалыс:** [`studio/cast/expression-controller.js`](studio/cast/expression-controller.js) (`evaluateActing`) арқылы сдержанный, ересек деректі актерлік ойын (`determination`, `shock`, `confusion`, `neutral`, `dread`), көз қарасы (`gazeX`/`gazeY`), табиғи кірпік қағу (`blink`), қас, ауыз, тыныс алу, желдегі киім/орамал тербелісі және жүріс (`walkPhase`/`walkAmp`).
  - **Тыйым салынады:** пиксельдік/артқа кеткен бұлыңғыр беттер, шектен тыс карикатуралық ыржыю, статикалық қимылсыз суреттер.
- **3D ортаға біріктіру ережесі:**
  - `PlaneGeometry` + `MeshStandardMaterial` + `customDepthMaterial` (3D сахнаның нақты жарығын қабылдап, жерге нақты көлеңке түсіреді).
  - Камера орбита жасағанда кейіпкер камераға қарай тегіс бұрылады (`rotation.y = Math.atan2(camX - exX, camZ - exZ)`), сондықтан ешқашан қырынан жұқа сызық болып жоғалмайды.
- **Қосалқы алыс силуэттер (`07-uss-squalus` `makeFigure`) және Sand City 3D персонаж сынағы:**
  - Интерьер қимасы (cutaway) немесе тым алыс силуэт кадрларында 4-сатылы `MeshToonMaterial` + `#16161a` `ExtrudeGeometry` силуэттері рұқсат етіледі.
  - **Сынақ мәртебесі (`Sand City` 3D персонажы):** `studio/sand-city/out/sable_sand_city_720p30.mp4` ішіндегі бастапқы 3D `inkPart` зерттеуші силуэті тек **сынақ (эксперименттік нұсқа)** ретінде белгіленеді; арнаның бекітілген негізгі стандарты — `studio/cast/growkaz-25d.js` (`studio/sand-city/out/sable_sand_city_v2_growkaz_720p30.mp4`).

---

## 3. Қол (Hands — Макро-план)

- **Құрылым (`makeHand` — `episodes/07-uss-squalus/3d/index.html` және `studio/style-test/index.html`):**
  - Алақан + 4 екі буынды саусақ + екі буынды бас бармақ + жең (`sleeve`) + қажет болса қолғап манжеті (`glove: true`).
  - Әр бөлшек `inkPart` арқылы `#13151a`–`#16161a` контурмен жиектеледі, механизмдерді бұрау, тросты ұстау немесе есікке соғу сәттерінде негізгі драмалық акцент болады.

---

## 4. Орта, Геометрия және Тұман (Environment)

- **Негізгі 3D орта:**
  - Дайын GLB модельдерді [`studio/world/glb-loader.js`](studio/world/glb-loader.js) (`loadNoirGLB`) арқылы масштабтап және түсін реттеп қосу.
  - Ландшафт (құм жоталары, рельеф, теңіз толқыны) — математикалық `PlaneGeometry` биіктік өрісі немесе шейдер.
  - Ірі сәулет (ғимараттар, күмбездер, аркалар, интерьер) — GLB модельдер немесе процедуралық таза геометрия.
- **Жеңіл атмосфера / шаң / тұман (жылдам рендер үшін):**
  - Ауыр көлемді бөлшектер орнына **2–6 жазықтықты (quad) жеңіл FBM шейдер-тұман/шаң** және `THREE.FogExp2` қолданылады.
- **Қима (Cutaway) және 2D пластиналар:**
  - Жабық нысан ішін көрсету — `localClippingEnabled = true` қию жазықтықтары; фактілер мен карталар — `DocPlates.jsx` (таза сызықты графика, артық HUD-қораптарсыз) немесе `studio/motion-system/`.

---

## 5. Текстура мен Материалдар (Textures & Materials)

- **Дайын PBR кітапхана:** [`studio/textures/brass-aged/`](studio/textures/brass-aged/) (`albedo`, `ao`, `height`, `normal`, `roughness`) — металл, жез, күмбездер, тетіктер үшін.
- **Процедуралық детерминистік `CanvasTexture` (`mulberry32(seed)`):**
  - Құм, құмтас (`stoneTextures`), тойтармалы болат/тот (`plateTextures`), ылғалды ағаш (`materials.ts`) — барлығы нақты `bumpMap`/`roughnessMap`-пен бірге кодта жасалады.
- **Орта шағылысуы:** `THREE.PMREMGenerator` арқылы аспан/бөлме градиентінен IBL орта картасы (`scene.environment`) жасалады.

---

## 6. Жарық, Түс және Пост-өңдеу (Lighting & Post-Processing)

- **Түс және жарық принципі:**
  - Бір сахнада айқын **жылы/суық контраст** немесе **төмен күн сәулесі + салқын көлеңке** (`HemisphereLight` + көлеңке түсіретін `DirectionalLight` немесе `SpotLight`).
  - Кейіпкердің оқылуы үшін бетіне/иығына жұмсақ бағытталған fill/rim жарығы беріледі (қараңғыда жоғалып кетпеуі тиіс).
- **Пост-өңдеу конвейері:**
  - `SRGBColorSpace` + `ACESFilmicToneMapping` (`exposure ~1.0–1.08`) + `PCFSoftShadowMap`.
  - `EffectComposer`: `RenderPass` → `sanitize` (NaN/Inf қорғанысы) → ұстамды `UnrealBloomPass` (`threshold 0.78–0.86`, `strength 0.24–0.32`) → `OutputPass` → `grade` (жұмсақ виньетка `0.36–0.44` және 35-мм дән `0.017–0.022`).
- **Жарықтық гигиенасы:** Ақ түс күйіп кетпейді (`YAVG <= 150`), көлеңкелер толық қара даққа айналмайды.

---

## 7. Камера, Ритм және Дыбыс (Camera, Motion & Audio)

- **Детерминизм:** Әр кадр тек `(frame, fps)` немесе `(scene, frame)` функциясы; `Math.random()` тыйым салынған (тек `hash()` / `mulberry32()`).
- **Формат:** **30 fps**, `yuv420p`, `bt709`; превью — **1280×720**, финал — **1920×1080**.
- **Камера грамматикасы:** [`studio/motion/camera-rig.js`](studio/motion/camera-rig.js) (`applyNoirEasing`: `dramatic_ease`, `noir_in_out`, `noir_out`, `tension_creep`), оптика `fov 36°–52°`. Бір статикалық ракурс **8 секундтан аспайды**.
- **Дыбыс:** [`studio/audio/mixer.py`](studio/audio/mixer.py) (`spatialize`, `apply_volume_curve`, `duck_under_voice` −7.5 дБ, `−14 LUFS` диктормен / `−16 LUFS` дикторсыз) + нақты **CC0 1.0** SFX (`sfx_credits.md`) + қажет болса `foley_lib.py` төмен фондық дрон.

---


<!-- BEGIN ASSET_CATALOG.md -->

# Sable Footnote — Asset Catalog & Usage Map (`ASSET_CATALOG.md`)

Бұл құжат жобада **нақты табылған** кодты, 3D модельдерді, текстураларды, дыбыстық материалдарды, TTS құралдарын және скиллдерді тіркейді. Табылмаған элементтер бөлек `Жетіспейтін` мәртебесімен белгіленген.

Мәртебе белгілері:
- **Тексерілген** — файл оқылды, құрылымы/шығысы (немесе дайын рендері) расталды.
- **Тексерілмеген** — файл бар, бірақ бұл аудитте іске қосылып тексерілмеді.
- **Жетіспейтін** — жобада табылмады.

---

## 1. Рендер коды мен қозғалтқыштар

| Жол | Қызметі | Тәуелділіктері | Қолдану тәсілі | Мәртебе |
|---|---|---|---|---|
| `episodes/07-uss-squalus/3d/index.html` | 9 детерминистік Three.js 3D/2.5D сахнасы (`window.__sableRenderFrame`), `makeHand`, `makeFigure`, `plateTextures`, мұхит шейдері, пост-өңдеу | Three.js `0.160.0` (CDN `unpkg`), Chromium WebGL | Локал HTTP арқылы браузерде немесе `render_3d_scenes.mjs` арқылы кадрлап түсіру | **Тексерілген** |
| `episodes/07-uss-squalus/render_3d_scenes.mjs` | Playwright Chromium арқылы 3D сахналарды JPEG кадрларға түсіріп, FFmpeg (`bt709`, 30 fps) MP4 клиптерге жинайды | Node.js, `playwright-core` (қазір `06-jascon4-okene/ai-studio-app/node_modules`-тан алады), `ffmpeg` | `node episodes/07-uss-squalus/render_3d_scenes.mjs --only=...` | **Тексерілген** |
| `episodes/07-uss-squalus/assemble_full_cut.py` | 3D клиптер + Remotion 2D пластиналар (`DocPlates.jsx`) + мастер WAV-ты `xfade` өтулерімен 1080p30 MP4-ке біріктіреді | Python 3.10+, `ffmpeg` | `python episodes/07-uss-squalus/assemble_full_cut.py` | **Тексерілген** |
| `episodes/07-uss-squalus/src/components/DocPlates.jsx` | Remotion 2D деректі схема-пластиналар (тереңдік шкаласы, люк қимасы, мемориал титрі) | React 19, Remotion 4 | Remotion арқылы `build/doc_plates_reel_720p30.mp4` рендерлеу | **Тексерілген** |
| `episodes/06-jascon4-okene/ai-studio-app-v2/` + `sculta/*.sculta` (10 файл) + `ScultaStudioModal.tsx` | Vite + React + Three.js сахна құрастырғышы және **Sculta (`sculta-3d`)** параметрлік 3D GLB + SVG сызба генераторы (`wrong-nebula/sculta`) | Vite 8, React 19, Three.js `0.187.0`, `npx -y sculta-3d eval --scene --strict` | `npm run dev` немесе `npx -y sculta-3d eval ...` | **Тексерілген** |
| `episodes/07-uss-squalus/detect_video_moments.py` | Видеодағы барлық кесілулер мен қозғалыс пиктерін 10 Гц FFmpeg MAD (кадр айырмашылығы) арқылы табу | Python, `numpy`, `ffmpeg` | `python episodes/07-uss-squalus/detect_video_moments.py` | **Тексерілген** |
| `episodes/07-uss-squalus/build_thumbnail.py` | 1280×720 обложка генераторы (`ONE STRAND LEFT` үлгісі) | Python `Pillow (PIL)` | `python episodes/07-uss-squalus/build_thumbnail.py` | **Тексерілген** |
| `episodes/06-jascon4-okene/assemble_full_cut_v2.py` | Эпизод 06 клиптерін түс түзету, масштабтау және `xfade` арқылы 720p/1080p MP4-ке жинау | Python 3.10+, `ffmpeg` | `python episodes/06-jascon4-okene/assemble_full_cut_v2.py` | **Тексерілген** |
| `studio/motion-system/` | Remotion 4 + Three.js модульдік жүйесі (9 модуль: `01-HistoricalGazette` … `09-TromelinDiorama`), JSON конфиг арқылы эпизод рендерлеу | Remotion `4.0.534`, React `19.2.9`, Three.js `0.187.0` | `node studio/motion-system/scripts/render-episode.mjs --config ...` | **Тексерілген** (құрылымы) |
| `studio/sand-city/` (`index.html`, `render_sand_city.mjs`, `build_audio.py`) | **Бекітілген стиль эталоны («Құм астындағы қала»):** `growkaz-25d.js` + `expression-controller.js` + `camera-rig.js` + `glb-loader.js` + `mixer.py` (`spatialize`) + `foley_lib.py` (`noir_drone`) + `studio/textures/brass-aged/`. **Ескерту:** `out/sable_sand_city_720p30.mp4` (3D персонаж) — **сынақ**; `out/sable_sand_city_v2_growkaz_720p30.mp4` — **бекітілген эталон** | Three.js (`06/.../node_modules/three`), `playwright-core` (`06/.../node_modules/playwright-core`), Chrome/ANGLE, `numpy`, `ffmpeg`, 4 CC0 `.wav` SFX (`06`/`07`) | `node studio/sand-city/render_sand_city.mjs --mode=keyframes --w=1280 --h=720` → `--mode=full` → `python studio/sand-city/build_audio.py` | **Тексерілген** (түпнұсқада); **таза көшірмеде** `node_modules` пен `.wav` жетіспейді |
| `studio/cast/growkaz-25d.js` | **Бекітілген негізгі 2.5D кейіпкер модулі** (`createGrowKazActor`, Tromelin v5 движогы, 768×1152 Canvas + `customDepthMaterial` көлеңке) | Three.js | `import { createGrowKazActor } from '/studio/cast/growkaz-25d.js'` | **Тексерілген** |
| `studio/cast/` (`expression-controller.js` т.б.) | 18 эмоция контроллері (`evaluateActing`: көз, қас, кірпік, ауыз, тыныс, поза) + `rig-25d.js`, `characters-25d.js` | Three.js / Remotion | `evaluateActing(track, frame, fps)` | **Тексерілген** (`expression-controller.js`) |
| `studio/motion/` | `camera-rig.js` (`applyNoirEasing`), `qa_motion.py` (`bt709`, 0 фриз, LUFS), `transitions.jsx`, `motion-graphics.jsx`, `audio-sync.py` | Python stdlib, `ffprobe`, Remotion | Синхрондау, камера траекториясы және MP4 QA тексерісі | **Тексерілген** (`camera-rig.js`, `qa_motion.py`) |
| `studio/world/glb-loader.js` | GLB модельдерін Three.js сахнасына жүктеу (`loadNoirGLB`) және масштаб/материал реттеу | Three.js `GLTFLoader` | `await loadNoirGLB('/models/...glb', ...)` | **Тексерілген** |
| `studio/retention/analyzer.py` | Gate 1–3 удержание аудиті (0–100 баға, FFmpeg статика/аудио тексерісі) | Python stdlib, `ffmpeg` | `python studio/retention/analyzer.py --gate ...` | **Тексерілмеген** |
| `growkaz-stickman-studio/` | 2D stickman/cutout видео қозғалтқышы | Playwright `1.56.0`, Three.js `0.169.0` | `.agents/skills/make-2d-video` және `render-video` арқылы | **Тексерілмеген** |

---

## 2. Neo-ға қатысты файлдар

| Объект | Табылған жол | Мәртебе |
|---|---|---|
| **Neo** (персонаж, движок, пресет немесе арнайы жоба файлдары) | **Табылмады.** Бүкіл жоба бойынша `neo` іздеуі тек `animation-benchmark/04-video-shotcraft/` ішіндегі `neon-*` демо-компоненттерін және `ffmpeg-skill` ішіндегі `Apple SD Gothic Neo` шрифт атауын ғана көрсетті. | **Жетіспейтін** |

---

## 3. 3D GLB модельдері (барлығы 30 файл, оның ішінде 15 бірегей модель)

### 3.1. `episodes/06-jascon4-okene/` (үш қалтада қайталанады: `public/models/`, `ai-studio-app/public/models/`, `ai-studio-app-v2/public/models/`)
- `jascon4_air_pocket_room.glb` (0.06 МБ) — ауа қалтасы бөлмесі (**Тексерілмеген** жеке ашып)
- `jascon4_diving_bell.glb` (0.08 МБ) — сүңгуір қоңырауы
- `jascon4_flooded_corridor.glb` (0.10 МБ) — су басқан дәліз
- `jascon4_galley_interior.glb` (0.09 МБ) — кеме камбузы
- `jascon4_tugboat_exterior.glb` (0.08 МБ) — буксир сыртқы корпусы
- `sable_astrolabe_rotunda.glb` (0.95 МБ) — астролябия ротондасы (`ai-studio-app*` ішінде ғана)
- `sable_island_lighthouse.glb` (0.04 МБ) — арал маягы (`ai-studio-app*`)
- `sable_ship_deck.glb` (0.14 МБ) — кеме палубасы (`ai-studio-app*`)
- `sable_swallowed_island.glb` (0.02 МБ) — су астына кеткен арал (`ai-studio-app*`)
- `sable_swallowed_lighthouse.glb` (0.11 МБ) — су басқан маяк (`ai-studio-app*`)

### 3.2. `episodes/02-tromelin-island/public/models/`
- `lutile-hull-wreck.glb` (0.23 МБ) — L'Utile кемесінің сынығы
- `patched-copper-cauldron.glb` (0.09 МБ) — жамалған мыс қазан
- `providence-skiff.glb` (0.03 МБ) — қайық

### 3.3. `studio/demo-scene/models/`
- `cursed-diving-helmet.glb` (0.07 МБ) — сүңгуір дулығасы (`build-sample-glb.py` арқылы жасалған)
- `radio-telegraph.glb` (0.01 МБ) — радиотелеграф (`build-radio-glb.py` арқылы жасалған)

> **Тәуелділік:** Three.js `GLTFLoader` немесе `studio/world/glb-loader.js`. Барлық GLB файлдары 1 МБ-тан кіші, сондықтан GitHub-та тікелей сақтауға жарамды.

---

## 4. Текстуралар мен графикалық материалдар

| Жол | Түрі және қызметі | Қолдану тәсілі | Мәртебе |
|---|---|---|---|
| `episodes/07-uss-squalus/3d/index.html` (`plateTextures`, `glowTex`, `starTex`, `foamTex`, `textTex`) | 100% процедуралық `CanvasTexture` (1024×1024 тойтармалы металл + тот + bump, көбік, жарық ореолы) | Код ішінде детерминистік seed арқылы генерацияланады | **Тексерілген** |
| `episodes/06-jascon4-okene/ai-studio-app-v2/src/scene/materials.ts` | Процедуралық теңіз материалдары (дымқыл палуба тақтайы albedo/roughness/bump, темір, жез, мұхит/аспан шейдері) | TypeScript модулінен импортталады | **Тексерілген** (код) |
| `studio/motion-system/src/core/textures.js` | Қағаз, газет, мата және дән процедуралық текстуралары | Remotion модульдері ішінде | **Тексерілмеген** |
| `studio/textures/brass-aged/` | 5-карталы нақты көне жез PBR жинағы (`albedo`, `ao`, `height`, `normal`, `roughness.png`) | `MeshStandardMaterial` PBR карталары (`06/07`, `sand-city`, `style-test`) | **Тексерілген** |
| `episodes/02-tromelin-island/public/archive/` | 7 архивтік фото (`aerial.jpg`, `excavation.jpg`, `lutile-wreck.jpg`, `nasa.jpg`, `seabirds.jpg`, `spoon.jpg`, `turtle.jpg`) | Тромлен эпизодының архив кадрлары | **Тексерілмеген** (лицензиясы `02-tromelin-island/research/` ішінде тексерілуі керек) |

---

## 5. Дыбыстық эффектілер (SFX) және микшер

| Жол | Қызметі | Тәуелділіктері | Лицензия | Мәртебе |
|---|---|---|---|---|
| `episodes/06-jascon4-okene/public/audio/real_sfx_wav/` (103 файл ішіндегі CC0 SFX) | Нақты жазылған теңіз, су, металл сықыры, тыныс алу, қолғап, соққы, whoosh SFX кітапханасы (`07-uss-squalus` та осыны пайдаланады) | FFmpeg / Python `numpy` | **CC0 1.0** (Openverse/Freesound, `sfx_credits.md` ішінде тіркелген) | **Тексерілген** |
| `episodes/07-uss-squalus/public/audio/real_sfx_wav/` (38 файл + `manifest_all.json`) | USS Squalus үшін іріктелген нақты CC0 SFX жинағы + `fetch_squalus_sfx.py` (**Openverse Audio API** жүктегіші және `arrive_t`/моно талдауы) | Python, `numpy`, `ffmpeg` | **CC0 1.0** (`episodes/07-uss-squalus/sfx_credits.md`) | **Тексерілген** |
| `episodes/07-uss-squalus/build_real_sfx_mix.py` және `verify_real_sfx_qa.py` | Видеодағы 46 пик пен 38 оқиғаға (`detect_video_moments.py`) SFX-ті дәл қондыру, моно-үйлесімділік және дакинг QA | Python, `numpy`, `ffmpeg`, `studio/audio/mixer.py` | Өз кодымыз | **Тексерілген** |
| `studio/audio/mixer.py` | `SpatialMix`, `apply_volume_curve`, `duck_under_voice` (−7.5 дБ), реверберация, −14 LUFS нормализация | Python, `numpy`, `ffmpeg` | Өз кодымыз | **Тексерілген** |
| `studio/audio/foley_lib.py` | Процедуралық DSP фоли (`wind`, `rain`, `ocean_waves`, `thunder`, `door_creak`, `footstep`, `breathing`, `noir_drone`) | Python, `numpy` | Өз кодымыз (`studio/audio/LICENSES.md`) | **Тексерілген** (`noir_drone` `sand-city` ішінде) |
| **Ортақ `studio/audio/real_sfx/` кітапханасы** | Қазір нақты SFX файлдары `episodes/06` және `07` ішінде шашыраңқы; ортақ папка әлі жасалмаған | — | — | **Жетіспейтін** |

---

## 6. Диктор дауысы (Voice / TTS) құралдары

| Жол | Қызметі | Тәуелділіктері | Қолдану тәсілі | Мәртебе |
|---|---|---|---|---|
| **Google AI Studio (Charon дауысы)** — `episodes/07-uss-squalus/public/audio/voice_aistudio/` + `build_audio_aistudio.py` | Соңғы екі эпизодта (`06`, `07`) негізгі финал диктор дауысы ретінде қолданылған сыртқы WAV жазбалар + автоматты тайминг (`extract_aistudio_timestamps.mjs`) | Сыртқы AI Studio генерациясы + FFmpeg/Python | WAV файлдарды `public/audio/voice_aistudio/` қалтасына салып, `build_audio_aistudio.py` іске қосу | **Тексерілген** (финал рендерде қолданылған) |
| `tools/voice/qwen3_tts_engine.py` | Жергілікті **Qwen3-TTS-12Hz-1.7B-CustomVoice** (дауыс `Ryan`/`Aiden`, фраза эмоциясы мен `instruct`, `timing.json` + `captions.srt`) | Python, `torch`, `ffmpeg` + `librubberband`, жергілікті модель `tools/voice/models/Qwen3-TTS-12Hz-1.7B-CustomVoice/` (4.31 ГБ) | `python tools/voice/qwen3_tts_engine.py --script ... --speaker Ryan` | **Тексерілген** (код пен модель орнында; 07-де `voice/b01a..` тесттері бар) |
| `tools/voice/emotion-engine.mjs` және `generate-episode-voice.mjs` | Резервтік офлайн **Kokoro-82M-v1.0-ONNX** (`am_michael` тембрі + StyleTTS2 эмоция блендингі) және бірыңғай CLI-обертка | Node.js, `kokoro-js`, `tools/voice/models/onnx-community/` (88 МБ) | `node tools/voice/generate-episode-voice.mjs --script ... --engine qwen3 --fallback kokoro` | **Тексерілмеген** (бұл аудитте іске қосылмады) |
| `tools/voice/align_narration.py`, `measure-words.mjs`, `extract_aistudio_timestamps.mjs`, `inspect_aistudio_pauses.py` | Жергілікті **Xenova/whisper-tiny.en** (`@huggingface/transformers`) арқылы сөз таймингін анықтау және Python RMS-үнсіздік (`-42 dBFS`) талдауы | Node.js / Python, `@huggingface/transformers`, `Xenova/whisper-tiny.en` (`tools/voice/models/Xenova/`, 41 МБ), `ffmpeg` | `node episodes/07-uss-squalus/extract_aistudio_timestamps.mjs` → `python episodes/07-uss-squalus/inspect_aistudio_pauses.py` | **Тексерілген** (`build/whisper_words_aistudio.json` бар) |

---

## 7. Қосылған скиллдер мен open-source жобалар

- **`.agents/skills/` (14 скилл):** `ffmpeg-skill`, `real-sfx`, `remotion-best-practices`, `img2threejs`, `modly-cli`, `inkbeat-shorts`, `kaz-documentary`, `growkaz-cutout-tales`, `make-2d-video`, `new-video`, `render-video`, `video-sound`, `video-styles`, `p5-brush`.
- **`.agents/plugins/graphify/`** + `.agents/rules/graphify.md` — код базасының білім графы (`graphify-out/`).
- **`animation-benchmark/_repos/` (7 сыртқы репо):** `01-cinecode`, `02-every-frame-is-code`, `03-cinematic-video-skill`, `04-video-shotcraft`, `05-video-motion-craft`, `06-motion-lab`, `07-marketing-videos` (толық URL және лицензиялары — [SOURCES.md](SOURCES.md)).
- **`archive/plugins/`:** GrowKaz, Kaz Documentary, Inkbeat Shorts архивтері (`.zip` / `.plugin`).

---

## 8. Қолдану картасы (Көрініс → Код / Модель / Текстура / Дауыс / Фондық дыбыс)

| Көрініс түрі | Дайын код | 3D Модель (GLB) | Текстура / Материал | Диктор дауысы (бөлек арна) | Фондық дыбыс және SFX (бөлек арна) |
|---|---|---|---|---|---|
| **Су асты / кеме / сүңгуір 3D диорамасы (Cutaway + 2.5D кейіпкер)** | `episodes/07-uss-squalus/3d/index.html` (`makeFigure`, `patchUW`, `subCut`/`chCut`) + `render_3d_scenes.mjs` | Қажет болса `jascon4_diving_bell.glb`, `jascon4_tugboat_exterior.glb`, `cursed-diving-helmet.glb` | `plateTextures()` (1024×1024 металл+тот), `ENV_UW` (`PMREMGenerator`), `WAVE_GLSL` | Google AI Studio **Charon** (`voice_aistudio/*.wav`) немесе локал **Qwen3-TTS `Ryan`** (құрғақ стем, 48 кГц) | Нақты CC0: `underwater_ambience_*`, `hull_groan_*`, `air_bubbles_*`, `scuba_breathing_*` (`duck_under_voice` −7.5 дБ) |
| **Ірі план: қол, ұстасу, трос/люкке соғу (Macro Hand Action)** | `makeHand()` (`07-uss-squalus/3d/index.html`) немесе `Jascon4CorridorBuilder.ts` (`06/ai-studio-app-v2`) | `jascon4_flooded_corridor.glb`, `jascon4_air_pocket_room.glb` | `MeshToonMaterial` (`toonGrad` 4 саты) + `#16161a` сия обводкасы | Дикторда **драмалық үзіліс (0.4–1.0 с)** — соққы/үзілу сәтінде сөз тоқтайды | Нақты CC0 (onset-ке дәл қойылады): `glove_friction_*`, `cable_snap_*`, `metal_knock_*`, `human_breath_*` |
| **Кеме палубасы / камбуз / маяк / арал экстерьері** | `episodes/06-jascon4-okene/ai-studio-app-v2/src/scene/` (`ShipDeckSceneBuilder`, `Jascon4GalleyBuilder`, `SwallowedLighthouseBuilder`) | `sable_ship_deck.glb`, `jascon4_galley_interior.glb`, `sable_island_lighthouse.glb`, `lutile-hull-wreck.glb` | `materials.ts` (дымқыл емен тақтай, жез, темір, мұхит шейдері) | Charon / Qwen3-TTS `Ryan` (`ominous` / `solemn` интонациясы) | Нақты CC0: `ocean_wind_*`, `ocean_waves_*`, `ship_hum_*`, `water_splash_*` |
| **Деректі схема, тереңдік/қысым диаграммасы, финал титрі** | `episodes/07-uss-squalus/src/components/DocPlates.jsx` (Remotion) | Жоқ (2D SVG/React) | `RefractedBackdrop` (терең көгілдір градиент + теңіз қар бөлшектері + виньетка) | Бірқалыпты түсіндірме дауыс (сөз таймингі `whisper_words_*.json`) | Жеңіл атмосфералық дрон/музыка + жұмсақ `whoosh_real_*` өтуде |
| **Газет, дәлел тақтасы, 3D рельеф карта, хронология** | `studio/motion-system/src/modules/01..07` (`01-HistoricalGazette`, `03-AnimatedCartography`, `06-EvidenceBoard`, `04-HistoricalTimeline`) | Артефакт модулінде (`02-ArtifactReveal`) кез келген `.glb` (`radio-telegraph.glb`, `patched-copper-cauldron.glb`) | `studio/motion-system/src/core/textures.js` (архив қағазы, контур картасы) | Qwen3-TTS `Ryan` / Charon | `build_real_sfx_mix.py` арқылы CC0 whoosh/қағаз немесе `foley_lib.py` (егер CC0 жоқ болса) |

---


<!-- BEGIN RENDER_GUIDE.md -->

# Sable Footnote — Рендер Нұсқаулығы (`RENDER_GUIDE.md`)

Бұл құжат жобадағы нақты тексерілген рендер конвейерлерін іске қосу, қысқа превью жасау және финал 1080p MP4 жинау командаларын береді.

> **Орта (Windows PowerShell 5.1):** Барлық командалар репоның түбірлік қалтасынан орындалады.

---

## 1. Алдын ала тексеру

```powershell
node --version
python --version
ffmpeg -version | Select-Object -First 1
ffprobe -version | Select-Object -First 1
```

---

## 1.5. Бекітілген Эталон («Құм астындағы қала» — `studio/sand-city/`)

Жаңа эпизодтар мен стиль сынақтарына арналған конвейер (`studio/sand-city/index.html`, `render_sand_city.mjs`, `build_audio.py`): `growkaz-25d.js` + `expression-controller.js` + `camera-rig.js` + `glb-loader.js` + `studio/textures/brass-aged/` + `mixer.py` + `foley_lib.py`.

> **Нақты тәуелділіктері:** `render_sand_city.mjs` қазір `episodes/06-jascon4-okene/ai-studio-app/node_modules/{playwright-core,three}` пакеттерін және `.remotion/chrome-headless-shell` (немесе жүйелік Chrome) қолданады; `build_audio.py` дыбыс үшін `06`/`07` эпизодтарындағы 4 CC0 `.wav` файлын (`ocean_wind_01_d39bff41.wav`, `whoosh_real_02_eab8a6e2.wav`, `glove_friction_03_e484e2f1.wav`, `metal_creak_02_b040d4e9.wav`) оқиды. *(Ескерту: ағымдағы кодта `ROOT` абсолют жолға байланған, жаңа ПК-да салыстырмалы жолға ауыстыру керек.)*

```powershell
# 3 бақылау кадрын (басы/ортасы/соңы) жылдам тексеру -> build/qa/sand_v2_*.jpg:
node studio/sand-city/render_sand_city.mjs --mode=keyframes --w=1280 --h=720

# 720p30 дыбыссыз видео -> build/sand_city_v2_silent_720p30.mp4:
node studio/sand-city/render_sand_city.mjs --mode=full --w=1280 --h=720

# SpatialMix + noir_drone + CC0 SFX микс -> out/sable_sand_city_v2_growkaz_720p30.mp4:
python studio/sand-city/build_audio.py

# QA тексерісі (bt709, yuv420p, фриз, LUFS):
python studio/motion/qa_motion.py --video studio/sand-city/out/sable_sand_city_v2_growkaz_720p30.mp4
```

---

## 2. Негізгі конвейер A: Three.js HTML + Playwright + Remotion Plates + FFmpeg (`07-uss-squalus` үлгісі)

Ең соңғы аяқталған эпизод (`episodes/07-uss-squalus/`) дәл осы конвейермен рендерленген.

> **Ескерту (тәуелділік):** `episodes/07-uss-squalus/render_3d_scenes.mjs` ішінде `playwright-core` қазір `episodes/06-jascon4-okene/ai-studio-app/node_modules/playwright-core` жолына сілтейді. Жаңа ортада алдымен сол жерде `npm install` жасау немесе түбірлік `playwright-core` орнату қажет.

### 2.1. Қысқа превью (бір сахна немесе 15–16 с хук)

```powershell
# Тек 1 сахнаны 720p30 клипке рендерлеу:
node episodes/07-uss-squalus/render_3d_scenes.mjs --only=01_hook_25s --w=1280 --h=720

# 15-16 секундтық хук превьюсін (дыбыс + 6-кадрлы QA парағымен) жинау:
python episodes/07-uss-squalus/build_hook_15s_preview.py
```

### 2.2. Дыбыс және Real CC0 SFX миксі

```powershell
# 1) Google AI Studio (Charon) WAV-тарынан Xenova/whisper-tiny.en арқылы сөз таймингін және RMS паузаларын шығару:
node episodes/07-uss-squalus/extract_aistudio_timestamps.mjs
python episodes/07-uss-squalus/inspect_aistudio_pauses.py

# 2) Негізгі аудиомикс (-14.0 LUFS, captions.srt, timing.json):
python episodes/07-uss-squalus/build_audio_aistudio.py

# 3) Openverse Audio API арқылы нақты CC0 SFX іздеу/жүктеу, 10 Гц FFmpeg MAD пиктерін табу және микстеу:
python episodes/07-uss-squalus/fetch_squalus_sfx.py
python episodes/07-uss-squalus/detect_video_moments.py
python episodes/07-uss-squalus/build_real_sfx_mix.py

# 4) Real-SFX QA тексерісі (моно-үйлесімділік, бос үзіліс, пиктер):
python episodes/07-uss-squalus/verify_real_sfx_qa.py
```

### 2.3. Финал 1080p30 рендер (барлық сахна + құрастыру)

```powershell
# 1) Барлық 9 3D клипті + обложка кадрын 1080p30 рендерлеу (бар клипті өткізіп кету үшін --skipExisting=1):
node episodes/07-uss-squalus/render_3d_scenes.mjs --w=1920 --h=1080 --concurrency=4 --skipExisting=1

# 2) Барлық клиптерді, 2D пластиналарды және дыбысты финал MP4-ке біріктіру:
python episodes/07-uss-squalus/assemble_full_cut.py --width 1920 --height 1080

# 2.5) 1280x720 обложканы (Pillow) жасау:
python episodes/07-uss-squalus/build_thumbnail.py

# 3) Техникалық QA (bt709, yuv420p, фриз жоқ, LUFS) және удержание аудиті:
python studio/motion/qa_motion.py --video episodes/07-uss-squalus/out/squalus_final_1080p30_real_sfx.mp4
python studio/retention/analyzer.py --gate 3 --video episodes/07-uss-squalus/out/squalus_final_1080p30_real_sfx.mp4
```

---

## 3. Конвейер B: Vite/React Three.js + GLB + FFmpeg (`06-jascon4-okene` үлгісі)

### 3.0. Sculta (`sculta-3d`) арқылы параметрлік 3D GLB генерациялау

```powershell
# Жобада 10 дайын .sculta файлы бар (episodes/06-jascon4-okene/ai-studio-app-v2/sculta/*.sculta):
npx -y sculta-3d eval --scene --strict `
  --out episodes/<NN-slug>/public/models/<name>.glb `
  --render episodes/<NN-slug>/build/<name>_preview.png `
  --draw episodes/<NN-slug>/build/<name>_blueprint.svg `
  episodes/06-jascon4-okene/ai-studio-app-v2/sculta/<name>.sculta
```

### 3.1. Интерактивті превью (браузерде)

```powershell
cd episodes/06-jascon4-okene/ai-studio-app-v2
npm install
npm run dev
```

### 3.2. Финал құрастыру және Real SFX

```powershell
python episodes/06-jascon4-okene/build_audio_aistudio_v2.py
python episodes/06-jascon4-okene/assemble_full_cut_v2.py
python episodes/06-jascon4-okene/build_real_sfx_mix.py
```

---

## 4. Конвейер C: Remotion Модульдік Жүйесі (`studio/motion-system`)

JSON конфигурация (`episode.v2.config.json`) арқылы 9 дайын модульді (`01-HistoricalGazette` … `09-TromelinDiorama`) рендерлеу:

```powershell
# Тәуелділіктерді орнату (бір рет):
cd studio/motion-system
npm install
cd ../..

# Интерактивті Remotion Studio превьюсі:
npm --prefix studio/motion-system run studio

# Жылдам төмен ажыратымдылықты черновик (960x540 @ 15fps):
node studio/motion-system/scripts/render-episode.mjs --config episodes/03-dyatlov-pass-demo/episode.config.json --draft

# Жеке модульдердің қысқа превьюлері:
node studio/motion-system/scripts/render-previews.mjs --config episodes/03-dyatlov-pass-demo/episode.config.json

# Толық 1080p30 финал рендері (жергілікті ноутбук үшін concurrency 2-3):
node studio/motion-system/scripts/render-episode.mjs --config episodes/03-dyatlov-pass-demo/episode.config.json --concurrency 3
```

---

## 5. Жергілікті TTS (Qwen3-TTS + Kokoro резерві)

Егер Google AI Studio орнына жергілікті озвучка қолданылса:

```powershell
# 30 секундтық тест (Ryan дауысы):
python tools/voice/qwen3_tts_engine.py --script episodes/<NN-slug>/script/script.json --max-duration 30 --speaker Ryan

# Толық эпизод озвучкасы (Qwen3-TTS, істен шықса автоматты Kokoro резерві):
node tools/voice/generate-episode-voice.mjs --script episodes/<NN-slug>/script/script.json --engine qwen3 --speaker Ryan --fallback kokoro
```

---

## 6. Финал MP4 міндетті QA тексерісі

```powershell
# Контейнер, кодек, bt709 және аудио ағындарын тексеру:
ffprobe -v error -show_streams -show_format episodes/<NN-slug>/out/<final>.mp4

# Толық декодтау (бүлінген кадр жоқ екенін растау):
ffmpeg -v error -i episodes/<NN-slug>/out/<final>.mp4 -f null -
```

---


<!-- BEGIN SOURCES.md -->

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

---

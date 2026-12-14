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
| `studio/sand-city/` | **Бекітілген стиль эталоны («Құм астындағы қала»):** `growkaz-25d.js` + `expression-controller.js` + `camera-rig.js` + `glb-loader.js` + `mixer.py` + `foley_lib.py` + PBR жез | Three.js `0.187.0`, Playwright, FFmpeg | `node studio/sand-city/render_sand_city.mjs --mode=full` → `out/sable_sand_city_v2_growkaz_720p30.mp4` | **Тексерілген** |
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

# Sable Footnote — Рендер Нұсқаулығы (`RENDER_GUIDE.md`)

Бұл құжат жобадағы нақты тексерілген рендер конвейерлерін іске қосу, қысқа превью жасау және финал 1080p MP4 жинау командаларын береді.

> **Орта (Windows PowerShell 5.1):** Барлық командалар `c:\youtube_python` түбірлік қалтасынан орындалады.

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

Жаңа эпизодтар мен стиль сынақтарына арналған толық оқшау конвейер (`growkaz-25d.js` + `expression-controller.js` + `camera-rig.js` + `glb-loader.js` + `studio/textures/brass-aged/` + `mixer.py`):

```powershell
# 3 бақылау кадрын (басы/ортасы/соңы) жылдам тексеру:
node studio/sand-city/render_sand_city.mjs --mode=keyframes --w=1280 --h=720

# 720p30 превью немесе 1080p30 финал рендер:
node studio/sand-city/render_sand_city.mjs --mode=full --w=1280 --h=720
python studio/sand-city/build_audio.py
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

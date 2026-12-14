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
- **Қосалқы алыс силуэттер (`07-uss-squalus` `makeFigure`):**
  - Интерьер қимасы (cutaway) немесе тым алыс силуэт кадрларында 4-сатылы `MeshToonMaterial` + `#16161a` `ExtrudeGeometry` силуэттері рұқсат етіледі.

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

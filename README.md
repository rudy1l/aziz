# aziz


<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>حرفٌ لا يشيخ - فيلم قصير عن اللغة العربية</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Tajawal:wght@300;500;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-deep: #0b0908;
      --bg-warm: #1a130e;
      --gold: #d4af37;
      --gold-light: #f3e5ab;
      --cream: #f8f4ec;
      --muted: #b8a99a;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: radial-gradient(circle at center, var(--bg-warm) 0%, var(--bg-deep) 100%);
      color: var(--cream);
      font-family: 'Tajawal', sans-serif;
      height: 100vh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      position: relative;
    }

‎    /* خلفية الكانفاس للحروف الذهبية العائمة */
    #bgCanvas {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
    }

‎    /* أشرطة السينما العلوية والسفلية */
    .cinema-bar {
      position: relative;
      z-index: 10;
      height: 54px;
      background: rgba(5, 4, 4, 0.92);
      border-bottom: 1px solid rgba(212, 175, 55, 0.18);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 22px;
      backdrop-filter: blur(8px);
    }

    .cinema-bar.bottom {
      border-bottom: none;
      border-top: 1px solid rgba(212, 175, 55, 0.18);
      height: 68px;
    }

    .film-badge {
      font-family: 'Amiri', serif;
      color: var(--gold);
      font-size: 1.15rem;
      letter-spacing: 0.5px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .control-pill {
      background: rgba(212, 175, 55, 0.12);
      border: 1px solid rgba(212, 175, 55, 0.4);
      color: var(--gold-light);
      padding: 6px 14px;
      border-radius: 20px;
      font-family: 'Tajawal', sans-serif;
      font-size: 0.85rem;
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .control-pill:hover, .control-pill.active {
      background: var(--gold);
      color: #120d08;
      font-weight: 700;
    }

‎    /* شاشة البداية السينمائية */
    #introScreen {
      position: fixed;
      inset: 0;
      z-index: 30;
      background: radial-gradient(circle at center, #1f1610 0%, #070605 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      transition: opacity 0.9s ease, visibility 0.9s ease;
    }

    #introScreen.hidden {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    .ornament {
      color: var(--gold);
      font-size: 1.6rem;
      margin-bottom: 12px;
      opacity: 0.85;
    }

    .intro-title {
      font-family: 'Amiri', serif;
      font-size: clamp(2.6rem, 6vw, 4.2rem);
      color: var(--gold-light);
      text-shadow: 0 4px 25px rgba(212, 175, 55, 0.35);
      margin-bottom: 10px;
    }

    .intro-sub {
      color: var(--muted);
      font-size: 1.1rem;
      max-width: 480px;
      line-height: 1.7;
      margin-bottom: 32px;
    }

    .start-btn {
      background: linear-gradient(135deg, #d4af37 0%, #aa8220 100%);
      color: #120c06;
      border: none;
      padding: 14px 36px;
      border-radius: 30px;
      font-family: 'Tajawal', sans-serif;
      font-size: 1.1rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 8px 28px rgba(212, 175, 55, 0.35);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .start-btn:active {
      transform: scale(0.96);
    }

‎    /* مسرح المشاهد */
    .stage {
      position: relative;
      z-index: 5;
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .scene-card {
      max-width: 760px;
      width: 100%;
      text-align: center;
      opacity: 0;
      transform: translateY(22px) scale(0.98);
      transition: opacity 0.85s ease, transform 0.85s ease;
      position: absolute;
      padding: 28px 24px;
      pointer-events: none;
    }

    .scene-card.active {
      opacity: 1;
      transform: translateY(0) scale(1);
      position: relative;
      pointer-events: auto;
    }

    .scene-meta {
      display: inline-block;
      color: var(--gold);
      font-size: 0.85rem;
      letter-spacing: 1px;
      border: 1px solid rgba(212, 175, 55, 0.35);
      padding: 4px 14px;
      border-radius: 20px;
      margin-bottom: 16px;
      background: rgba(212, 175, 55, 0.06);
    }

    .scene-visual {
      font-size: 3.2rem;
      margin-bottom: 14px;
      filter: drop-shadow(0 0 18px rgba(212, 175, 55, 0.3));
      animation: floatIcon 4s ease-in-out infinite;
    }

    @keyframes floatIcon {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-7px); }
    }

    .scene-title {
      font-family: 'Amiri', serif;
      font-size: clamp(1.9rem, 4.5vw, 2.8rem);
      color: var(--gold-light);
      margin-bottom: 14px;
      line-height: 1.3;
    }

    .scene-desc {
      color: var(--muted);
      font-size: 0.98rem;
      line-height: 1.7;
      max-width: 580px;
      margin: 0 auto 24px;
    }

    .voiceover-box {
      background: linear-gradient(180deg, rgba(255,255,255,0.04) 0%, rgba(212,175,55,0.06) 100%);
      border-right: 3px solid var(--gold);
      border-left: 3px solid var(--gold);
      border-radius: 16px;
      padding: 20px 24px;
      max-width: 640px;
      margin: 0 auto;
      box-shadow: 0 10px 30px rgba(0,0,0,0.4);
    }

    .voiceover-text {
      font-family: 'Amiri', serif;
      font-size: clamp(1.3rem, 3vw, 1.75rem);
      color: var(--cream);
      line-height: 1.75;
    }

‎    /* شريط التقدم وأزرار التنقل */
    .nav-group {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .dots {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    .dot {
      width: 28px;
      height: 4px;
      border-radius: 4px;
      background: rgba(255, 255, 255, 0.2);
      cursor: pointer;
      transition: all 0.3s ease;
      overflow: hidden;
      position: relative;
    }

    .dot.active {
      width: 44px;
      background: var(--gold);
    }

    @media (max-width: 600px) {
      .scene-card { padding: 16px 12px; }
      .voiceover-box { padding: 16px; }
      .cinema-bar { padding: 0 14px; }
    }
  </style>
</head>
<body>

  <canvas id="bgCanvas"></canvas>

‎  <!-- شاشة البداية -->
  <div id="introScreen">
    <div class="ornament">❖ ─── ✦ ─── ❖</div>
    <h1 class="intro-title">حَرْفٌ لا يَشِيخ</h1>
    <p class="intro-sub">فيلم بصري قصير يحتفي بجمال اللغة العربية، دفء حكاياتها، وحضورها المتجدد في تفاصيل أيامنا.</p>
    <button class="start-btn" onclick="startFilm()">▶ ابدأ العرض السينمائي</button>
  </div>

‎  <!-- الشريط العلوي -->
  <header class="cinema-bar">
    <div class="film-badge">✦ حَرْفٌ لا يَشِيخ</div>
    <div class="nav-group">
      <button class="control-pill active" id="autoBtn" onclick="toggleAutoPlay()">تلقائي: يعمل</button>
      <button class="control-pill" id="musicBtn" onclick="toggleMusic()">🔊 الموسيقى</button>
    </div>
  </header>

‎  <!-- مسرح المشاهد -->
  <main class="stage" id="stage">
‎    <!-- المشهد 1 -->
    <section class="scene-card active" data-scene="0">
      <div class="scene-meta">المشهد الأول • صباحٌ هادئ</div>
      <div class="scene-visual">📜✒️</div>
      <h2 class="scene-title">حرفٌ يبحث عن مكانه</h2>
      <p class="scene-desc">في غرفة يغمرها ضوء الصباح، تلتقي صفحات دفترٍ قديم مخطوط بعناية مع شاشة هاتفٍ تعجّ بالرموز السريعة.</p>
      <div class="voiceover-box">
        <p class="voiceover-text">«نكتب كل يوم عشرات الرسائل، لكننا نادراً ما نتوقف لنسأل: ماذا لو نطق الحرف الذي نستخدمه؟»</p>
      </div>
    </section>

‎    <!-- المشهد 2 -->
    <section class="scene-card" data-scene="1">
      <div class="scene-meta">المشهد الثاني • نبض الحياة</div>
      <div class="scene-visual">🕌📖</div>
      <h2 class="scene-title">رحلة المعنى</h2>
      <p class="scene-desc">تنتقل الكاميرا إلى شوارع المدينة وقت العصر؛ طفلة تقرأ قصة بصوت واثق، وخطاط يرسم انحناءة الحرف كأنها لوحة.</p>
      <div class="voiceover-box">
        <p class="voiceover-text">«اللغة العربية ليست مجرد قواعد في كتاب؛ هي نغمة حديثنا، ودفء الحكاية، والطريقة التي نسمّي بها أشياءنا الصغيرة قبل الكبيرة.»</p>
      </div>
    </section>

‎    <!-- المشهد 3 -->
    <section class="scene-card" data-scene="2">
      <div class="scene-meta">المشهد الثالث • دفء المساء</div>
      <div class="scene-visual">☕🕯️</div>
      <h2 class="scene-title">بين الأمس واليوم</h2>
      <p class="scene-desc">على طاولة خشبية في مقهى هادئ، يُفتح الدفتر من جديد وتُخطّ جملة صادقة تعبر الزمن دون أن تفقد بريقها.</p>
      <div class="voiceover-box">
        <p class="voiceover-text">«تتغير الأدوات من حولنا كل عام، لكن الكلمة الصادقة تعرف طريقها دائماً، وتجد في كل زمن صوتاً جديداً يشبه أهلها.»</p>
      </div>
    </section>

‎    <!-- المشهد 4 -->
    <section class="scene-card" data-scene="3">
      <div class="scene-meta">المشهد الرابع • الخاتمة</div>
      <div class="scene-visual">✨🌙</div>
      <h2 class="scene-title">تبقى ما دُمنا ننطقها</h2>
      <p class="scene-desc">تتلاشى الأصوات تدريجياً، ويستقر الضوء الذهبي على الحرف الأول في الصفحة، شاهداً على جمالٍ لا يخبو.</p>
      <div class="voiceover-box">
        <p class="voiceover-text">«لأن اللغة تحيا حين ننطقها بمحبة، وتبقى حاضرة ما دمنا نكتب بها ما يستحق أن يُقال.»</p>
      </div>
    </section>
  </main>

‎  <!-- الشريط السفلي -->
  <footer class="cinema-bar bottom">
    <button class="control-pill" onclick="prevScene()">→ السابق</button>
    <div class="dots" id="dotsContainer">
      <div class="dot active" onclick="goToScene(0)"></div>
      <div class="dot" onclick="goToScene(1)"></div>
      <div class="dot" onclick="goToScene(2)"></div>
      <div class="dot" onclick="goToScene(3)"></div>
    </div>
    <button class="control-pill" onclick="nextScene()">التالي ←</button>
  </footer>

  <script>
‎    // 1. خلفية الحروف العربية الذهبية العائمة
    const canvas = document.getElementById("bgCanvas");
    const ctx = canvas.getContext("2d");
    const arabicLetters = ["ض", "ق", "ن", "ع", "ح", "م", "س", "ل", "ي", "ب", "ر", "ش"];
    let particles = [];

    function resizeCanvas() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    window.addEventListener("resize", resizeCanvas);
    resizeCanvas();

    for (let i = 0; i < 28; i++) {
      particles.push({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        char: arabicLetters[Math.floor(Math.random() * arabicLetters.length)],
        size: 18 + Math.random() * 28,
        speedY: -0.15 - Math.random() * 0.25,
        opacity: 0.04 + Math.random() * 0.09
      });
    }

    function animateCanvas() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.textAlign = "center";
      particles.forEach(p => {
        ctx.font = `${p.size}px 'Amiri', serif`;
        ctx.fillStyle = `rgba(212, 175, 55, ${p.opacity})`;
        ctx.fillText(p.char, p.x, p.y);
        p.y += p.speedY;
        if (p.y < -30) {
          p.y = canvas.height + 30;
          p.x = Math.random() * canvas.width;
        }
      });
      requestAnimationFrame(animateCanvas);
    }
    animateCanvas();

‎    // 2. موسيقى شرقية هادئة (مقام نهاوند / حجاز ناعم)
    let audioCtx = null;
    let musicInterval = null;
    let isMusicPlaying = false;
    let step = 0;

‎    // نغمات هادئة متناغمة
    const melody = [
      293.66, 329.63, 349.23, 440.00, // D4, E4, F4, A4
      415.30, 349.23, 329.63, 293.66, // G#4, F4, E4, D4
      349.23, 440.00, 523.25, 493.88, // F4, A4, C5, B4
      440.00, 349.23, 329.63, 293.66  // A4, F4, E4, D4
    ];

    function playNote(freq) {
      if (!audioCtx) return;
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      osc.type = "triangle";
      osc.frequency.setValueAtTime(freq, now);

      gain.gain.setValueAtTime(0.0001, now);
      gain.gain.exponentialRampToValueAtTime(0.04, now + 0.15);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + 1.4);

      osc.connect(gain);
      gain.connect(audioCtx.destination);

      osc.start(now);
      osc.stop(now + 1.45);
    }

    function startMusic() {
      const AudioContextClass = window.AudioContext || window.webkitAudioContext;
      if (!audioCtx) audioCtx = new AudioContextClass();
      if (audioCtx.state === "suspended") audioCtx.resume();
      if (isMusicPlaying) return;

      isMusicPlaying = true;
      const btn = document.getElementById("musicBtn");
      btn.textContent = "🔊 الموسيقى";
      btn.classList.add("active");

      playNote(melody[step % melody.length]);
      step++;
      musicInterval = setInterval(() => {
        playNote(melody[step % melody.length]);
        step++;
      }, 950);
    }

    function stopMusic() {
      isMusicPlaying = false;
      clearInterval(musicInterval);
      const btn = document.getElementById("musicBtn");
      btn.textContent = "🔇 صامت";
      btn.classList.remove("active");
    }

    function toggleMusic() {
      isMusicPlaying ? stopMusic() : startMusic();
    }

‎    // 3. إدارة المشاهد والعرض التلقائي
    let currentScene = 0;
    const scenes = document.querySelectorAll(".scene-card");
    const dots = document.querySelectorAll(".dot");
    let autoPlay = true;
    let sceneTimer = null;

    function updateSceneUI() {
      scenes.forEach((s, idx) => {
        s.classList.toggle("active", idx === currentScene);
      });
      dots.forEach((d, idx) => {
        d.classList.toggle("active", idx === currentScene);
      });
    }

    function nextScene() {
      currentScene = (currentScene + 1) % scenes.length;
      updateSceneUI();
      resetAutoTimer();
    }

    function prevScene() {
      currentScene = (currentScene - 1 + scenes.length) % scenes.length;
      updateSceneUI();
      resetAutoTimer();
    }

    function goToScene(index) {
      currentScene = index;
      updateSceneUI();
      resetAutoTimer();
    }

    function resetAutoTimer() {
      clearInterval(sceneTimer);
      if (autoPlay) {
        sceneTimer = setInterval(() => {
          currentScene = (currentScene + 1) % scenes.length;
          updateSceneUI();
        }, 7500);
      }
    }

    function toggleAutoPlay() {
      autoPlay = !autoPlay;
      const btn = document.getElementById("autoBtn");
      btn.textContent = autoPlay ? "تلقائي: يعمل" : "تلقائي: متوقف";
      btn.classList.toggle("active", autoPlay);
      resetAutoTimer();
    }

    function startFilm() {
      document.getElementById("introScreen").classList.add("hidden");
      startMusic();
      resetAutoTimer();
    }

‎    // دعم السحب باللمس على الآيباد للتنقل بين المشاهد
    let touchStartX = 0;
    document.getElementById("stage").addEventListener("touchstart", e => {
      touchStartX = e.changedTouches[0].screenX;
    }, { passive: true });

    document.getElementById("stage").addEventListener("touchend", e => {
      const diff = e.changedTouches[0].screenX - touchStartX;
      if (Math.abs(diff) > 50) {
‎        // في الواجهة العربية (RTL)، السحب لليمين ينتقل للتالي
        diff > 0 ? nextScene() : prevScene();
      }
    }, { passive: true });
  </script>
</body>
</html>

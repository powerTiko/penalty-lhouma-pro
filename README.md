<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>بنالتي الحومة PRO</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;800;900&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
      font-family: 'Cairo', system-ui, -apple-system, sans-serif;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #0b1220;
      color: #fff;
    }
    #game-root {
      position: relative;
      width: 100vw;
      height: 100dvh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }
    canvas {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: none;
    }
    .glass-panel {
      background: rgba(15, 23, 42, 0.85);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
    }
    .game-btn {
      background: linear-gradient(135deg, #10b981 0%, #059669 100%);
      border: 2px solid #6ee7b7;
      box-shadow: 0 6px 0 #047857, 0 12px 24px rgba(16, 185, 129, 0.35);
      transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.12s ease;
    }
    .game-btn:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #047857, 0 6px 12px rgba(16, 185, 129, 0.25);
    }
    .game-btn-secondary {
      background: linear-gradient(135deg, #334155 0%, #1e293b 100%);
      border: 2px solid #64748b;
      box-shadow: 0 4px 0 #0f172a;
      transition: transform 0.12s ease, box-shadow 0.12s ease;
    }
    .game-btn-secondary:active {
      transform: translateY(3px);
      box-shadow: 0 1px 0 #0f172a;
    }
    .card-selected {
      border-color: #10b981 !important;
      background: rgba(16, 185, 129, 0.22) !important;
      box-shadow: 0 0 0 2px rgba(16, 185, 129, 0.4), 0 8px 20px rgba(16, 185, 129, 0.25);
    }
    @keyframes popBounce {
      0% { transform: translate(-50%, -50%) scale(0.4) rotate(-6deg); opacity: 0; }
      55% { transform: translate(-50%, -50%) scale(1.12) rotate(2deg); opacity: 1; }
      100% { transform: translate(-50%, -50%) scale(1) rotate(0deg); opacity: 1; }
    }
    .commentary-pop {
      animation: popBounce 0.38s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    .hide-scroll::-webkit-scrollbar { display: none; }
    .hide-scroll { -ms-overflow-style: none; scrollbar-width: none; }
    .screen-scroll {
      touch-action: pan-y;
      -webkit-overflow-scrolling: touch;
    }
  </style>
</head>
<body>
  <div id="game-root">
    <canvas id="gameCanvas"></canvas>

    <!-- HUD Top Bar -->
    <div id="hud" class="hidden absolute top-0 left-0 right-0 z-20 p-2 sm:p-3 pointer-events-none">
      <div class="max-w-3xl mx-auto flex items-center justify-between gap-2">
        <div class="glass-panel rounded-2xl px-2.5 py-1.5 flex items-center gap-2 pointer-events-auto">
          <div class="text-right leading-tight">
            <div class="text-[10px] sm:text-xs text-emerald-300 font-bold" id="hudPlayerName">أنت</div>
            <div class="text-sm sm:text-base font-black" id="hudPlayerScore">0</div>
          </div>
          <div id="playerDots" class="flex items-center gap-1"></div>
        </div>

        <div class="glass-panel rounded-2xl px-3 py-1.5 text-center pointer-events-auto">
          <div id="hudPhaseLabel" class="text-[11px] sm:text-xs font-extrabold text-amber-300">دورك: سدد!</div>
          <div id="hudRoundLabel" class="text-[10px] text-slate-300 font-bold">الجولة 1 / 5</div>
        </div>

        <div class="flex items-center gap-1.5 pointer-events-auto">
          <div class="glass-panel rounded-2xl px-2.5 py-1.5 flex items-center gap-2" id="hudAiBox">
            <div id="aiDots" class="flex items-center gap-1"></div>
            <div class="text-left leading-tight">
              <div class="text-[10px] sm:text-xs text-rose-300 font-bold" id="hudAiName">الخصم</div>
              <div class="text-sm sm:text-base font-black" id="hudAiScore">0</div>
            </div>
          </div>
          <button id="muteBtnHud" type="button" title="كتم/تشغيل الصوت" class="glass-panel w-9 h-9 rounded-xl flex items-center justify-center text-base hover:bg-slate-700/80 active:scale-95 transition">🔊</button>
          <button id="homeBtnHud" type="button" title="القائمة الرئيسية" class="glass-panel w-9 h-9 rounded-xl flex items-center justify-center text-base hover:bg-slate-700/80 active:scale-95 transition">🏠</button>
        </div>
      </div>

      <div id="hudHint" class="mt-2 flex justify-center">
        <div class="bg-black/55 border border-white/15 backdrop-blur-md px-3 py-1 rounded-full text-[11px] sm:text-xs font-bold text-white/95 shadow-lg">
          اسحب من الكرة نحو المرمى لتسديد الكرة مع انحناء (Spin)
        </div>
      </div>
    </div>

    <!-- Keeper Dive Buttons -->
    <div id="keeperControls" class="hidden absolute bottom-5 left-0 right-0 z-20 px-4 pointer-events-none">
      <div class="max-w-md mx-auto grid grid-cols-3 gap-2.5 pointer-events-auto">
        <button type="button" data-dive="right" class="dive-btn game-btn-secondary rounded-2xl py-3.5 text-sm sm:text-base font-black text-white flex flex-col items-center justify-center gap-0.5">
          <span class="text-lg">➡️</span>
          <span>يمين</span>
        </button>
        <button type="button" data-dive="center" class="dive-btn game-btn-secondary rounded-2xl py-3.5 text-sm sm:text-base font-black text-amber-300 flex flex-col items-center justify-center gap-0.5">
          <span class="text-lg">⬆️</span>
          <span>وسط</span>
        </button>
        <button type="button" data-dive="left" class="dive-btn game-btn-secondary rounded-2xl py-3.5 text-sm sm:text-base font-black text-white flex flex-col items-center justify-center gap-0.5">
          <span class="text-lg">⬅️</span>
          <span>يسار</span>
        </button>
      </div>
    </div>

    <!-- Floating Commentary Banner -->
    <div id="commentaryBox" class="hidden pointer-events-none absolute top-[32%] left-1/2 -translate-x-1/2 -translate-y-1/2 z-30 text-center w-[90%] max-w-md">
      <div id="commentaryText" class="inline-block px-5 py-2.5 rounded-2xl font-black text-2xl sm:text-4xl tracking-tight shadow-2xl border-2"></div>
      <div id="commentarySub" class="mt-1.5 inline-block px-3 py-0.5 rounded-full bg-black/70 text-xs sm:text-sm font-bold text-amber-200 border border-white/15"></div>
    </div>

    <!-- Start / Setup Screen -->
    <div id="startScreen" class="absolute inset-0 z-40 flex items-center justify-center p-2.5 sm:p-3 bg-gradient-to-b from-slate-950/75 via-slate-900/65 to-slate-950/88 backdrop-blur-[3px]">
      <div class="glass-panel rounded-3xl w-full max-w-2xl h-[95dvh] max-h-[820px] flex flex-col overflow-hidden">
        <!-- Header -->
        <div class="px-4 pt-3.5 pb-2 text-center border-b border-white/10 relative shrink-0">
          <button id="muteBtnStart" type="button" class="absolute top-3 left-3 w-9 h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-base">🔊</button>
          <div class="inline-flex items-center gap-2 bg-emerald-500/20 border border-emerald-400/40 rounded-full px-3 py-0.5 text-[11px] font-extrabold text-emerald-300 mb-1">
            <span>🇩🇿</span>
            <span>نسخة الشارع الجزائري</span>
          </div>
          <h1 class="text-2xl sm:text-3xl font-black tracking-tight text-white drop-shadow">
            بنالتي <span class="text-emerald-400">الحومة</span> <span class="text-amber-400">PRO</span>
          </h1>
          <div class="text-[11px] sm:text-xs text-slate-300 font-bold mt-0.5">
            أفضل نتيجة: <span id="highScoreVal" class="text-amber-300 font-black">0</span>
          </div>
        </div>

        <!-- Scrollable Selection Body -->
        <div class="p-3 sm:p-4 overflow-y-auto hide-scroll screen-scroll space-y-3.5 flex-1 min-h-0">
          <div>
            <div class="text-xs font-extrabold text-slate-300 mb-1.5">🎮 طور اللعب</div>
            <div class="grid grid-cols-2 gap-2" id="modeGrid">
              <button type="button" data-mode="match" class="mode-card card-selected rounded-2xl p-2.5 border border-white/15 bg-white/5 text-right transition">
                <div class="font-black text-sm text-white">تحدي كامل (5+5)</div>
                <div class="text-[10px] text-slate-300">هجوم وحراسة + موت مفاجئ</div>
              </button>
              <button type="button" data-mode="attack" class="mode-card rounded-2xl p-2.5 border border-white/15 bg-white/5 text-right transition">
                <div class="font-black text-sm text-white">هجوم فقط (سدد!)</div>
                <div class="text-[10px] text-slate-300">5 ضربات سريعة لكسر الرقم</div>
              </button>
            </div>
          </div>

          <div>
            <div class="text-xs font-extrabold text-slate-300 mb-1.5">😎 اختر شخصيتك (المسدد)</div>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2" id="playerGrid"></div>
          </div>

          <div>
            <div class="text-xs font-extrabold text-slate-300 mb-1.5">🧤 اختر الحارس الخصم</div>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2" id="keeperGrid"></div>
          </div>

          <div>
            <div class="text-xs font-extrabold text-slate-300 mb-1.5">🏟️ اختر الملعب</div>
            <div class="grid grid-cols-3 gap-2" id="stadiumGrid"></div>
          </div>
        </div>

        <!-- Sticky Footer CTA (Always Visible) -->
        <div class="p-3 sm:p-4 border-t border-white/10 bg-slate-950/85 shrink-0 z-10">
          <button id="startGameBtn" type="button" class="game-btn w-full rounded-2xl py-3 text-lg font-black text-white flex items-center justify-center gap-2">
            <span>⚽</span>
            <span>ابدأ الضربات الترجيحية!</span>
          </button>
        </div>
      </div>
    </div>

    <!-- End Game Modal -->
    <div id="endScreen" class="hidden absolute inset-0 z-50 flex items-center justify-center p-4 bg-black/70 backdrop-blur-sm">
      <div class="glass-panel rounded-3xl w-full max-w-sm p-5 text-center space-y-4">
        <div id="endEmoji" class="text-5xl">🏆</div>
        <div>
          <h2 id="endTitle" class="text-2xl sm:text-3xl font-black text-white">مبروك يا وحش!</h2>
          <p id="endSubtitle" class="text-xs sm:text-sm text-amber-300 font-bold mt-1">الحومة كلها تصفقلك</p>
        </div>

        <div class="bg-slate-900/80 border border-white/10 rounded-2xl p-3 flex items-center justify-around">
          <div>
            <div class="text-[11px] text-slate-400 font-bold">نتيجتك</div>
            <div id="endScorePlayer" class="text-2xl font-black text-emerald-400">0</div>
          </div>
          <div id="endVsDivider" class="text-slate-500 font-black text-lg">-</div>
          <div id="endAiBox">
            <div class="text-[11px] text-slate-400 font-bold">الخصم</div>
            <div id="endScoreAi" class="text-2xl font-black text-rose-400">0</div>
          </div>
        </div>

        <div id="newHighScoreBadge" class="hidden bg-amber-500/20 border border-amber-400/50 rounded-xl py-1 px-3 text-xs font-black text-amber-300">
          🔥 رقم قياسي جديد!
        </div>

        <div class="flex flex-col gap-2">
          <button id="replayBtn" type="button" class="game-btn w-full rounded-2xl py-3 text-base font-black text-white">🔁 العب مرة أخرى</button>
          <button id="menuBtn" type="button" class="game-btn-secondary w-full rounded-2xl py-2.5 text-sm font-extrabold text-slate-200">🏠 العودة للقائمة</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    const CHARACTERS = [
      { id: 'casquette', name: 'مول الكاسكيت', outfit: 'سيرفيت TN + كاسكيت مقلوبة', power: 90, accuracy: 85, curve: 82, keeperSpeed: 84, skin: '#d9a066', topColor: '#1d4ed8', accentColor: '#ffffff', pantsColor: '#1e3a8a', shoeColor: '#f8fafc', hairColor: '#1e1b18', style: 'casquette' },
      { id: 'hadj', name: 'الحاج تاع الحومة', outfit: 'قندورة بيضاء + طاقية وشحاطة', power: 95, accuracy: 90, curve: 70, keeperSpeed: 72, skin: '#c68b59', topColor: '#f8fafc', accentColor: '#cbd5e1', pantsColor: '#f1f5f9', shoeColor: '#78350f', hairColor: '#e2e8f0', style: 'hadj' },
      { id: 'parka', name: 'مول الباركا', outfit: 'كابيش أسود + نظارات شمسية', power: 86, accuracy: 84, curve: 92, keeperSpeed: 86, skin: '#d29964', topColor: '#0f172a', accentColor: '#ef4444', pantsColor: '#1e293b', shoeColor: '#10b981', hairColor: '#0f172a', style: 'parka' },
      { id: 'bonnet', name: 'مول البوني', outfit: 'قبعة صوفية + جاكيت خفيف', power: 80, accuracy: 92, curve: 88, keeperSpeed: 96, skin: '#e0ab78', topColor: '#059669', accentColor: '#fbbf24', pantsColor: '#334155', shoeColor: '#f59e0b', hairColor: '#27272a', style: 'bonnet' }
    ];

    const STADIUMS = [
      { id: 'hawma', name: 'تيران الحومة', desc: 'إسمنت + عمارات + غسيل', icon: '🏢', skyTop: '#38bdf8', skyBottom: '#bae6fd', pitchColor: '#78716c', pitchAlt: '#6b6560', lineColor: 'rgba(255,255,255,0.8)' },
      { id: 'corniche', name: 'الكورنيش', desc: 'وقت الغروب والبحر', icon: '🌅', skyTop: '#1e1b4b', skyBottom: '#fb923c', pitchColor: '#a8a29e', pitchAlt: '#968f89', lineColor: 'rgba(255,247,237,0.85)' },
      { id: 'ambiance', name: 'تيران أومبيونس', desc: 'عشب ليلي + أضواء', icon: '🏟️', skyTop: '#020617', skyBottom: '#0f172a', pitchColor: '#15803d', pitchAlt: '#166534', lineColor: 'rgba(255,255,255,0.9)' }
    ];

    const COMMENTARY = {
      goal: [
        { main: 'في التسعين يا خو! 🔥', sub: 'بووم! مايشوفهاش حتى بالمنظار' },
        { main: 'وين راح الحارس؟ يشرب قازوز! 😂', sub: 'باي باي.. الكرة فالشباك' },
        { main: 'غولازووو تاع الحومة! ⚽', sub: 'تحية ليك من السطح' }
      ],
      save: [
        { main: 'حارس تاع بليغ؟ لا.. والو! 🧤', sub: 'أرتماءة تاع عالمي' },
        { main: 'لا يا خو، هنا ممنوع! ✋', sub: 'حبسها بصدره' }
      ],
      miss: [
        { main: 'يا حصراه راحت فالسمَا! 🤦', sub: 'جبتها فالبالكون تاع الجار' },
        { main: 'راحت للحومة لي ملهيه! 😂', sub: 'روح جيبها انت دروك' }
      ],
      post: [
        { main: 'العـارضة!! آه يا قلبي! 😱', sub: 'تقرقبع يا خويا!' }
      ],
      playerSave: [
        { main: 'وحش يا كابتن! 🧤🔥', sub: 'الحومة كلها تهتف باسمك' }
      ],
      aiGoal: [
        { main: 'سجلوها علينا يا خو! 😩', sub: 'عوضها في الضربة الجاية' }
      ]
    };

    class SoundFX {
      constructor() { this.ctx = null; this.muted = false; }
      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === 'suspended') this.ctx.resume().catch(() => {});
      }
      toggleMute() { this.muted = !this.muted; return this.muted; }
      playKick(power = 0.8) {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(160 + power * 60, now);
        osc.frequency.exponentialRampToValueAtTime(42, now + 0.14);
        gain.gain.setValueAtTime(0.45 * Math.min(1, 0.5 + power * 0.5), now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.16);
        osc.connect(gain); gain.connect(this.ctx.destination);
        osc.start(now); osc.stop(now + 0.16);
      }
      playWhistle() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(2400, now);
        osc.frequency.setValueAtTime(2550, now + 0.06);
        gain.gain.setValueAtTime(0.18, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
        osc.connect(gain); gain.connect(this.ctx.destination);
        osc.start(now); osc.stop(now + 0.26);
      }
      playPost() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'square';
        osc.frequency.setValueAtTime(620, now);
        osc.frequency.exponentialRampToValueAtTime(210, now + 0.28);
        gain.gain.setValueAtTime(0.28, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
        osc.connect(gain); gain.connect(this.ctx.destination);
        osc.start(now); osc.stop(now + 0.31);
      }
      playCheer() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const buffer = this.ctx.createBuffer(1, this.ctx.sampleRate * 0.8, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (this.ctx.sampleRate * 0.5));
        const src = this.ctx.createBufferSource();
        src.buffer = buffer;
        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(0.18, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.8);
        src.connect(gain); gain.connect(this.ctx.destination);
        src.start(now);
      }
      playOoh() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(340, now);
        osc.frequency.exponentialRampToValueAtTime(160, now + 0.45);
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.5);
        osc.connect(gain); gain.connect(this.ctx.destination);
        osc.start(now); osc.stop(now + 0.52);
      }
    }
    const sfx = new SoundFX();

    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    let W = 0, H = 0, DPR = 1;

    let selectedMode = 'match';
    let selectedPlayer = CHARACTERS[0];
    let selectedKeeper = CHARACTERS[1];
    let selectedStadium = STADIUMS[0];
    let highScore = parseInt(localStorage.getItem('hawma_penalty_hs') || '0', 10);

    let gameState = 'menu';
    let turn = 'player';
    let round = 1;
    const maxRounds = 5;
    let playerResults = [], aiResults = [];
    let playerScore = 0, aiScore = 0;

    let screenShake = 0, netShake = 0, crowdExcitement = 0;
    let particles = [], clouds = [], crowdPeople = [];

    let ball = { x: 0, y: 0, z: 0, vx: 0, vy: 0, vz: 0, spin: 0, rot: 0 };
    let keeper = { x: 0, y: 0, targetX: 0, diveAngle: 0, pose: 'idle' };
    let kicker = { pose: 'idle' };
    let drag = { active: false, startX: 0, startY: 0, currX: 0, currY: 0, power: 0, curve: 0, aimX: 0, aimY: 0 };

    function getGoalRect() {
      const gw = Math.min(W * 0.78, 520);
      const gh = gw * 0.44;
      const gx = (W - gw) / 2;
      const gy = Math.max(H * 0.24, 130);
      return { x: gx, y: gy, w: gw, h: gh, cx: gx + gw / 2, groundY: gy + gh };
    }

    function getBallScreenPos() {
      const g = getGoalRect();
      const spotX = W / 2;
      const spotY = Math.min(H * 0.84, H - 90);
      const t = Math.max(0, Math.min(1.25, ball.z));
      const baseScreenX = spotX + (g.cx - spotX) * t;
      const baseScreenY = spotY + (g.groundY - spotY) * (t * 0.92 + Math.pow(t, 1.3) * 0.08);
      const scale = 1 - t * 0.56;
      const screenX = baseScreenX + ball.x * (g.w * 0.86) * (0.28 + 0.72 * t);
      const screenY = baseScreenY - ball.y * (g.h * 1.45) * (0.35 + 0.65 * t);
      const radius = Math.max(8, (Math.min(W, H) * 0.042) * scale);
      return { x: screenX, y: screenY, r: radius, groundY: baseScreenY, scale };
    }

    function initScenery() {
      clouds = Array.from({ length: 6 }, () => ({ x: Math.random() * W, y: 30 + Math.random() * (H * 0.18), s: 0.6 + Math.random() * 0.9, v: 6 + Math.random() * 10 }));
      const count = Math.floor(Math.min(34, Math.max(16, W / 26)));
      const colors = ['#ef4444', '#10b981', '#f59e0b', '#3b82f6', '#f8fafc', '#1e293b', '#ec4899'];
      crowdPeople = Array.from({ length: count }, (_, i) => ({
        xNorm: (i + 0.5) / count,
        color: colors[i % colors.length],
        headColor: i % 3 === 0 ? '#c68b59' : '#d9a066',
        phase: Math.random() * Math.PI * 2,
        hat: i % 4 === 0
      }));
    }

    function resize() {
      DPR = Math.min(window.devicePixelRatio || 1, 2);
      W = window.innerWidth; H = window.innerHeight;
      canvas.width = Math.floor(W * DPR); canvas.height = Math.floor(H * DPR);
      ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
      initScenery();
    }
    window.addEventListener('resize', resize);

    function renderSelectionUI() {
      document.getElementById('highScoreVal').textContent = highScore;
      const playerGrid = document.getElementById('playerGrid');
      const keeperGrid = document.getElementById('keeperGrid');
      const stadiumGrid = document.getElementById('stadiumGrid');
      playerGrid.innerHTML = ''; keeperGrid.innerHTML = ''; stadiumGrid.innerHTML = '';

      CHARACTERS.forEach(char => {
        const pCard = document.createElement('button');
        pCard.type = 'button';
        pCard.className = `rounded-2xl p-2 border border-white/15 bg-white/5 text-center transition ${selectedPlayer.id === char.id ? 'card-selected' : ''}`;
        pCard.innerHTML = `
          <div class="w-10 h-10 mx-auto rounded-full flex items-center justify-center text-lg mb-1" style="background:${char.topColor}; border:2px solid ${char.accentColor}">${char.style === 'casquette' ? '🧢' : char.style === 'hadj' ? '👳' : char.style === 'parka' ? '🕶️' : '🧶'}</div>
          <div class="font-black text-xs leading-tight text-white">${char.name}</div>
          <div class="text-[9px] text-slate-300 leading-tight mt-0.5">${char.outfit}</div>
          <div class="mt-1.5 flex justify-center gap-1 text-[9px] font-bold">
            <span class="bg-black/40 px-1.5 py-0.5 rounded text-amber-300">⚡${char.power}</span>
            <span class="bg-black/40 px-1.5 py-0.5 rounded text-emerald-300">🎯${char.accuracy}</span>
          </div>`;
        pCard.onclick = () => { sfx.init(); selectedPlayer = char; renderSelectionUI(); };
        playerGrid.appendChild(pCard);

        const kCard = document.createElement('button');
        kCard.type = 'button';
        kCard.className = `rounded-2xl p-2 border border-white/15 bg-white/5 text-center transition ${selectedKeeper.id === char.id ? 'card-selected' : ''}`;
        kCard.innerHTML = `
          <div class="w-10 h-10 mx-auto rounded-full flex items-center justify-center text-lg mb-1" style="background:${char.topColor}; border:2px solid ${char.accentColor}">${char.style === 'casquette' ? '🧢' : char.style === 'hadj' ? '👳' : char.style === 'parka' ? '🕶️' : '🧶'}</div>
          <div class="font-black text-xs leading-tight text-white">${char.name}</div>
          <div class="mt-1 inline-block bg-black/40 px-1.5 py-0.5 rounded text-[9px] font-bold text-sky-300">🧤 سرعة ${char.keeperSpeed}</div>`;
        kCard.onclick = () => { sfx.init(); selectedKeeper = char; renderSelectionUI(); };
        keeperGrid.appendChild(kCard);
      });

      STADIUMS.forEach(st => {
        const sCard = document.createElement('button');
        sCard.type = 'button';
        sCard.className = `rounded-2xl p-2 border border-white/15 bg-white/5 text-center transition ${selectedStadium.id === st.id ? 'card-selected' : ''}`;
        sCard.innerHTML = `<div class="text-xl mb-0.5">${st.icon}</div><div class="font-black text-xs text-white leading-tight">${st.name}</div><div class="text-[9px] text-slate-300 leading-tight mt-0.5">${st.desc}</div>`;
        sCard.onclick = () => { sfx.init(); selectedStadium = st; renderSelectionUI(); };
        stadiumGrid.appendChild(sCard);
      });

      document.querySelectorAll('.mode-card').forEach(btn => btn.classList.toggle('card-selected', btn.dataset.mode === selectedMode));
    }

    document.querySelectorAll('.mode-card').forEach(btn => {
      btn.addEventListener('click', () => { sfx.init(); selectedMode = btn.dataset.mode; renderSelectionUI(); });
    });

    function updateHUD() {
      document.getElementById('hudPlayerName').textContent = selectedPlayer.name;
      document.getElementById('hudAiName').textContent = selectedKeeper.name;
      document.getElementById('hudPlayerScore').textContent = playerScore;
      document.getElementById('hudAiScore').textContent = aiScore;
      document.getElementById('hudAiBox').style.display = selectedMode === 'attack' ? 'none' : 'flex';

      const phaseLabel = document.getElementById('hudPhaseLabel');
      const hint = document.getElementById('hudHint');
      if (turn === 'player') {
        phaseLabel.textContent = 'دورك: سدد! ⚽';
        phaseLabel.className = 'text-[11px] sm:text-xs font-extrabold text-emerald-300';
        hint.firstElementChild.textContent = 'اسحب من الكرة نحو المرمى لتسديد الكرة مع انحناء (Spin)';
      } else {
        phaseLabel.textContent = 'دورك: احرس المرمى! 🧤';
        phaseLabel.className = 'text-[11px] sm:text-xs font-extrabold text-amber-300';
        hint.firstElementChild.textContent = 'اختر جهة القفز بالأسفل قبل وصول الكرة!';
      }
      document.getElementById('hudRoundLabel').textContent = round > maxRounds ? `الموت المفاجئ (${round - maxRounds})` : `الجولة ${round} / ${maxRounds}`;
    }

    function showCommentary(type) {
      const list = COMMENTARY[type];
      if (!list) return;
      const pick = list[Math.floor(Math.random() * list.length)];
      const box = document.getElementById('commentaryBox');
      const txt = document.getElementById('commentaryText');
      txt.textContent = pick.main;
      document.getElementById('commentarySub').textContent = pick.sub;
      txt.className = `inline-block px-5 py-2.5 rounded-2xl font-black text-2xl sm:text-4xl tracking-tight shadow-2xl border-2 ${
        type === 'goal' || type === 'playerSave' ? 'bg-emerald-600/95 border-emerald-200 text-white' :
        type === 'post' ? 'bg-amber-500/95 border-amber-100 text-slate-950' :
        'bg-rose-600/95 border-rose-200 text-white'
      }`;
      box.classList.remove('hidden', 'commentary-pop');
      void box.offsetWidth;
      box.classList.add('commentary-pop');
    }

    function hideCommentary() { document.getElementById('commentaryBox').classList.add('hidden'); }

    function startMatch() {
      sfx.init(); sfx.playWhistle();
      document.getElementById('startScreen').classList.add('hidden');
      document.getElementById('endScreen').classList.add('hidden');
      document.getElementById('hud').classList.remove('hidden');
      round = 1; turn = 'player'; playerResults = []; aiResults = []; playerScore = 0; aiScore = 0; particles = [];
      resetShot();
    }

    function resetShot() {
      ball = { x: 0, y: 0, z: 0, vx: 0, vy: 0, vz: 0, spin: 0, rot: 0 };
      keeper = { x: 0, y: 0, targetX: 0, diveAngle: 0, pose: 'idle' };
      kicker = { pose: 'idle' };
      drag.active = false;
      hideCommentary();
      if (turn === 'player') {
        gameState = 'aiming';
        document.getElementById('keeperControls').classList.add('hidden');
      } else {
        gameState = 'keeper_wait';
        document.getElementById('keeperControls').classList.remove('hidden');
        setTimeout(() => { if (gameState === 'keeper_wait') triggerAiShot(); }, 1250);
      }
      updateHUD();
    }

    function triggerAiShot() {
      sfx.playKick(0.85); kicker.pose = 'kick'; gameState = 'keeper_action';
      const lane = Math.floor(Math.random() * 3);
      const targetX = lane === 0 ? 0.36 + Math.random() * 0.14 : lane === 2 ? -0.36 - Math.random() * 0.14 : (Math.random() - 0.5) * 0.16;
      ball.vz = 1.65; ball.vx = targetX * ball.vz; ball.vy = (0.16 + Math.random() * 0.28) * ball.vz + 0.15; ball.spin = (Math.random() - 0.5) * 0.5;
    }

    function playerDive(dir) {
      if (gameState !== 'keeper_wait' && gameState !== 'keeper_action') return;
      sfx.init();
      keeper.pose = dir === 'left' ? 'dive_left' : dir === 'right' ? 'dive_right' : 'jump';
      keeper.targetX = dir === 'left' ? -0.42 : dir === 'right' ? 0.42 : 0;
      if (gameState === 'keeper_wait') triggerAiShot();
    }
    document.querySelectorAll('.dive-btn').forEach(btn => btn.addEventListener('click', () => playerDive(btn.dataset.dive)));

    function resolveShot(outcome) {
      gameState = 'result_pause';
      document.getElementById('keeperControls').classList.add('hidden');
      if (turn === 'player') {
        if (outcome === 'goal') { playerScore++; playerResults.push('goal'); netShake = 1; crowdExcitement = 1; sfx.playCheer(); showCommentary('goal'); }
        else if (outcome === 'post') { playerResults.push('miss'); screenShake = 14; sfx.playPost(); sfx.playOoh(); showCommentary('post'); }
        else if (outcome === 'save') { playerResults.push('miss'); sfx.playOoh(); showCommentary('save'); }
        else { playerResults.push('miss'); sfx.playOoh(); showCommentary('miss'); }
      } else {
        if (outcome === 'goal') { aiScore++; aiResults.push('goal'); netShake = 1; sfx.playOoh(); showCommentary('aiGoal'); }
        else { aiResults.push('miss'); crowdExcitement = 1; sfx.playCheer(); showCommentary('playerSave'); }
      }
      updateHUD();
      setTimeout(() => {
        if (gameState !== 'result_pause') return;
        if (selectedMode === 'attack') {
          if (round >= maxRounds) endMatch(); else { round++; resetShot(); }
        } else if (turn === 'player') {
          turn = 'ai'; resetShot();
        } else if (round >= maxRounds && playerScore !== aiScore) {
          endMatch();
        } else {
          round++; turn = 'player'; resetShot();
        }
      }, 1750);
    }

    function endMatch() {
      gameState = 'ended';
      document.getElementById('hud').classList.add('hidden');
      document.getElementById('keeperControls').classList.add('hidden');
      hideCommentary();
      document.getElementById('endScorePlayer').textContent = playerScore;
      document.getElementById('endScoreAi').textContent = aiScore;
      document.getElementById('endAiBox').style.display = selectedMode === 'attack' ? 'none' : 'block';
      document.getElementById('endVsDivider').style.display = selectedMode === 'attack' ? 'none' : 'block';
      const isNewHs = playerScore > highScore;
      if (isNewHs) { highScore = playerScore; localStorage.setItem('hawma_penalty_hs', String(highScore)); }
      document.getElementById('newHighScoreBadge').classList.toggle('hidden', !isNewHs);
      document.getElementById('endTitle').textContent = selectedMode === 'attack' ? (playerScore >= 4 ? 'هداف الحومة!' : 'تقدر تدير خير!') : (playerScore > aiScore ? 'مبروك يا وحش!' : 'خسرت هاد المرة!');
      document.getElementById('endSubtitle').textContent = selectedMode === 'attack' ? `سجلت ${playerScore} من أصل ${maxRounds}` : (playerScore > aiScore ? 'ربحت التحدي!' : 'عاود التحدي!');
      document.getElementById('endScreen').classList.remove('hidden');
    }

    function getPointerPos(e) { const t = e.touches ? e.touches[0] : e; return { x: t.clientX, y: t.clientY }; }
    function onPointerDown(e) {
      if (gameState !== 'aiming' || turn !== 'player') return;
      sfx.init();
      const p = getPointerPos(e), bp = getBallScreenPos();
      if (Math.hypot(p.x - bp.x, p.y - bp.y) < Math.max(95, bp.r * 3.4)) {
        drag = { active: true, startX: bp.x, startY: bp.y, currX: p.x, currY: p.y, power: 0, curve: 0, aimX: 0, aimY: 0 };
      }
    }
    function onPointerMove(e) {
      if (!drag.active || gameState !== 'aiming') return;
      if (e.cancelable) e.preventDefault();
      const p = getPointerPos(e);
      drag.currX = p.x; drag.currY = p.y;
      const dx = drag.currX - drag.startX, dy = drag.startY - drag.currY;
      drag.power = Math.max(0, Math.min(1, dy / (H * 0.34)));
      drag.aimX = Math.max(-0.85, Math.min(0.85, dx / (W * 0.34)));
      drag.aimY = Math.max(0.05, Math.min(0.82, dy / (H * 0.44)));
      drag.curve = Math.max(-0.8, Math.min(0.8, (dx / (W * 0.28)) * 0.65));
    }
    function onPointerUp() {
      if (!drag.active || gameState !== 'aiming') return;
      drag.active = false;
      if (drag.power < 0.14) return;
      gameState = 'kicking'; kicker.pose = 'kick';
      const speed = 1.45 + drag.power * (0.55 + (selectedPlayer.power / 100) * 0.35);
      ball.vz = speed;
      ball.vx = (drag.aimX - drag.curve * 0.25) * speed;
      ball.vy = (drag.aimY * 0.95 + 0.08) * speed;
      ball.spin = drag.curve * (selectedPlayer.curve / 100);
      sfx.playKick(drag.power);
      const lanes = [-0.42, 0, 0.42];
      keeper.targetX = Math.random() < (0.38 + (selectedKeeper.keeperSpeed / 100) * 0.3) ? Math.max(-0.48, Math.min(0.48, drag.aimX * 0.92)) : lanes[Math.floor(Math.random() * 3)];
      keeper.pose = keeper.targetX < -0.15 ? 'dive_left' : keeper.targetX > 0.15 ? 'dive_right' : 'jump';
    }

    canvas.addEventListener('mousedown', onPointerDown);
    window.addEventListener('mousemove', onPointerMove);
    window.addEventListener('mouseup', onPointerUp);
    canvas.addEventListener('touchstart', onPointerDown, { passive: true });
    window.addEventListener('touchmove', onPointerMove, { passive: false });
    window.addEventListener('touchend', onPointerUp);

    let lastTime = 0;
    function update(dt) {
      clouds.forEach(c => { c.x += c.v * dt; if (c.x > W + 120) c.x = -120; });
      screenShake = Math.max(0, screenShake - dt * 32);
      netShake = Math.max(0, netShake - dt * 2.2);
      crowdExcitement = Math.max(0, crowdExcitement - dt * 0.7);
      if (gameState === 'kicking' || gameState === 'keeper_action') {
        ball.z += ball.vz * dt;
        ball.x += (ball.vx + ball.spin * ball.z * 0.9) * dt;
        ball.y += ball.vy * dt;
        ball.vy -= 0.42 * dt;
        ball.rot += 12 * dt;
        keeper.x += (keeper.targetX - keeper.x) * Math.min(1, 5.5 * dt);
        if (keeper.pose === 'dive_left') keeper.diveAngle += (-0.95 - keeper.diveAngle) * Math.min(1, 8 * dt);
        else if (keeper.pose === 'dive_right') keeper.diveAngle += (0.95 - keeper.diveAngle) * Math.min(1, 8 * dt);
        if (ball.z >= 1.0) {
          const inWidth = Math.abs(ball.x) <= 0.49, inHeight = ball.y >= 0 && ball.y <= 0.48;
          const hitPost = (Math.abs(Math.abs(ball.x) - 0.50) < 0.045 && ball.y <= 0.51) || (Math.abs(ball.y - 0.49) < 0.045 && Math.abs(ball.x) <= 0.52);
          const saved = inWidth && inHeight && Math.abs(ball.x - keeper.x) < 0.2 && ball.y < 0.42;
          if (saved) resolveShot('save');
          else if (hitPost) resolveShot('post');
          else if (inWidth && inHeight) resolveShot('goal');
          else resolveShot('miss');
        }
      }
    }

    function drawStadium() {
      const g = getGoalRect(), st = selectedStadium;
      const sky = ctx.createLinearGradient(0, 0, 0, g.groundY);
      sky.addColorStop(0, st.skyTop); sky.addColorStop(1, st.skyBottom);
      ctx.fillStyle = sky; ctx.fillRect(0, 0, W, g.groundY + 10);
      ctx.fillStyle = st.pitchColor; ctx.fillRect(0, g.groundY, W, H - g.groundY);
      ctx.strokeStyle = st.lineColor; ctx.lineWidth = 3;
      ctx.strokeRect(g.x, g.y, g.w, g.h);
    }

    function drawCharacter(char, cx, groundY, scale, angle = 0) {
      ctx.save(); ctx.translate(cx, groundY - 36 * scale); ctx.rotate(angle); ctx.scale(scale, scale);
      ctx.fillStyle = char.topColor; ctx.fillRect(-16, -18, 32, 30);
      ctx.fillStyle = char.skin; ctx.beginPath(); ctx.arc(0, -32, 15, 0, Math.PI * 2); ctx.fill();
      ctx.restore();
    }

    function drawBall() {
      const bp = getBallScreenPos();
      ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(bp.x, bp.y, bp.r, 0, Math.PI * 2); ctx.fill();
      ctx.strokeStyle = '#0f172a'; ctx.lineWidth = 2; ctx.stroke();
    }

    function render() {
      ctx.save();
      if (screenShake > 0) ctx.translate((Math.random() - 0.5) * screenShake, (Math.random() - 0.5) * screenShake);
      drawStadium();
      const g = getGoalRect();
      drawCharacter(turn === 'player' ? selectedKeeper : selectedPlayer, g.cx + keeper.x * g.w * 0.85, g.groundY - 2, Math.max(0.9, Math.min(1.45, g.h / 115)), keeper.diveAngle);
      drawBall();
      ctx.restore();
    }

    function loop(ts) {
      const dt = Math.min(0.05, (ts - lastTime) / 1000 || 0.016);
      lastTime = ts;
      update(dt); render();
      requestAnimationFrame(loop);
    }

    function syncMuteButtons() {
      const icon = sfx.muted ? '🔇' : '🔊';
      document.getElementById('muteBtnStart').textContent = icon;
      document.getElementById('muteBtnHud').textContent = icon;
    }

    document.getElementById('muteBtnStart').onclick = () => { sfx.init(); sfx.toggleMute(); syncMuteButtons(); };
    document.getElementById('muteBtnHud').onclick = () => { sfx.init(); sfx.toggleMute(); syncMuteButtons(); };
    document.getElementById('startGameBtn').onclick = startMatch;
    document.getElementById('replayBtn').onclick = startMatch;

    function goHome() {
      gameState = 'menu';
      document.getElementById('hud').classList.add('hidden');
      document.getElementById('endScreen').classList.add('hidden');
      document.getElementById('keeperControls').classList.add('hidden');
      hideCommentary();
      renderSelectionUI();
      document.getElementById('startScreen').classList.remove('hidden');
    }
    document.getElementById('homeBtnHud').onclick = goHome;
    document.getElementById('menuBtn').onclick = goHome;

    window.onload = () => { resize(); renderSelectionUI(); requestAnimationFrame(loop); };
  </script>
</body>
</html>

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
      touch-action: none;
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
    html.pseudo-fullscreen,
    body.pseudo-fullscreen,
    body.pseudo-fullscreen #game-root {
      position: fixed !important;
      inset: 0 !important;
      width: 100vw !important;
      height: 100dvh !important;
      z-index: 9999 !important;
      margin: 0 !important;
      padding: 0 !important;
      overflow: hidden !important;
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
    /* Custom UI Styling */
    .glass-panel {
      background: rgba(15, 23, 42, 0.82);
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
    .dz-badge {
      background: linear-gradient(90deg, #006633 0%, #006633 50%, #ffffff 50%, #ffffff 100%);
    }
    @keyframes popBounce {
      0% { transform: translate(-50%, -50%) scale(0.4) rotate(-6deg); opacity: 0; }
      55% { transform: translate(-50%, -50%) scale(1.12) rotate(2deg); opacity: 1; }
      100% { transform: translate(-50%, -50%) scale(1) rotate(0deg); opacity: 1; }
    }
    .commentary-pop {
      animation: popBounce 0.38s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    @keyframes pulseRing {
      0% { transform: scale(0.95); opacity: 0.9; }
      100% { transform: scale(1.22); opacity: 0; }
    }
    .hide-scroll::-webkit-scrollbar { display: none; }
    .hide-scroll { -ms-overflow-style: none; scrollbar-width: none; }
    .screen-scroll {
      touch-action: pan-y;
      -webkit-overflow-scrolling: touch;
    }
    .screen-scroll * {
      touch-action: pan-y;
    }
  </style>
</head>
<body>
  <div id="game-root">
    <!-- Main Game Canvas -->
    <canvas id="gameCanvas"></canvas>

    <!-- HUD Top Bar (Active during gameplay) -->
    <div id="hud" class="hidden absolute top-0 left-0 right-0 z-20 p-2 sm:p-3 pointer-events-none">
      <div class="max-w-3xl mx-auto flex items-center justify-between gap-2">
        <!-- Player Score Dots -->
        <div class="glass-panel rounded-2xl px-2.5 py-1.5 flex items-center gap-2 pointer-events-auto">
          <div class="text-right leading-tight">
            <div class="text-[10px] sm:text-xs text-emerald-300 font-bold" id="hudPlayerName">أنت</div>
            <div class="text-sm sm:text-base font-black" id="hudPlayerScore">0</div>
          </div>
          <div id="playerDots" class="flex items-center gap-1"></div>
        </div>

        <!-- Center Round / Role Indicator -->
        <div class="glass-panel rounded-2xl px-3 py-1.5 text-center pointer-events-auto">
          <div id="hudPhaseLabel" class="text-[11px] sm:text-xs font-extrabold text-amber-300">دورك: سدد!</div>
          <div id="hudRoundLabel" class="text-[10px] text-slate-300 font-bold">الجولة 1 / 5</div>
        </div>

        <!-- AI Score Dots + Mute/Menu -->
        <div class="flex items-center gap-1.5 pointer-events-auto">
          <div class="glass-panel rounded-2xl px-2.5 py-1.5 flex items-center gap-2" id="hudAiBox">
            <div id="aiDots" class="flex items-center gap-1"></div>
            <div class="text-left leading-tight">
              <div class="text-[10px] sm:text-xs text-rose-300 font-bold" id="hudAiName">الخصم</div>
              <div class="text-sm sm:text-base font-black" id="hudAiScore">0</div>
            </div>
          </div>
          <button id="muteBtnHud" title="كتم/تشغيل الصوت" class="glass-panel w-9 h-9 rounded-xl flex items-center justify-center text-base hover:bg-slate-700/80 active:scale-95 transition">🔊</button>
          <button id="fullscreenBtnHud" title="ملء الشاشة" aria-label="ملء الشاشة" class="glass-panel w-9 h-9 rounded-xl flex items-center justify-center text-base hover:bg-slate-700/80 active:scale-95 transition">⛶</button>
          <button id="homeBtnHud" title="القائمة الرئيسية" class="glass-panel w-9 h-9 rounded-xl flex items-center justify-center text-base hover:bg-slate-700/80 active:scale-95 transition">🏠</button>
        </div>
      </div>

      <!-- Subtle Instruction Pill -->
      <div id="hudHint" class="mt-2 flex justify-center">
        <div class="bg-black/55 border border-white/15 backdrop-blur-md px-3 py-1 rounded-full text-[11px] sm:text-xs font-bold text-white/95 shadow-lg">
          اسحب من الكرة نحو المرمى لتسديد الكرة مع انحناء (Spin)
        </div>
      </div>
    </div>

    <!-- Keeper Dive Buttons (Shown only when player is Goalkeeper) -->
    <div id="keeperControls" class="hidden absolute bottom-5 left-0 right-0 z-20 px-4 pointer-events-none">
      <div class="max-w-md mx-auto grid grid-cols-3 gap-2.5 pointer-events-auto">
        <button data-dive="right" class="dive-btn game-btn-secondary rounded-2xl py-3.5 text-sm sm:text-base font-black text-white flex flex-col items-center justify-center gap-0.5">
          <span class="text-lg">➡️</span>
          <span>يمين</span>
        </button>
        <button data-dive="center" class="dive-btn game-btn-secondary rounded-2xl py-3.5 text-sm sm:text-base font-black text-amber-300 flex flex-col items-center justify-center gap-0.5">
          <span class="text-lg">⬆️</span>
          <span>وسط</span>
        </button>
        <button data-dive="left" class="dive-btn game-btn-secondary rounded-2xl py-3.5 text-sm sm:text-base font-black text-white flex flex-col items-center justify-center gap-0.5">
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
    <div id="startScreen" class="absolute inset-0 z-40 flex items-center justify-center p-3 bg-gradient-to-b from-slate-950/75 via-slate-900/65 to-slate-950/88 backdrop-blur-[3px]">
      <div class="glass-panel rounded-3xl w-full max-w-2xl max-h-[94dvh] flex flex-col overflow-hidden">
        <!-- Header -->
        <div class="px-4 pt-4 pb-2 text-center border-b border-white/10 relative">
          <div class="absolute top-3 left-3 flex items-center gap-1.5">
            <button id="muteBtnStart" title="كتم/تشغيل الصوت" class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-base">🔊</button>
            <button id="fullscreenBtnStart" title="ملء الشاشة" aria-label="ملء الشاشة" class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-base">⛶</button>
          </div>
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
        <div class="p-3 sm:p-4 overflow-y-auto hide-scroll screen-scroll space-y-3.5 flex-1">
          <!-- Mode Selection -->
          <div>
            <div class="text-xs font-extrabold text-slate-300 mb-1.5 flex items-center justify-between">
              <span>🎮 طور اللعب</span>
            </div>
            <div class="grid grid-cols-2 gap-2" id="modeGrid">
              <button data-mode="match" class="mode-card card-selected rounded-2xl p-2.5 border border-white/15 bg-white/5 text-right transition">
                <div class="font-black text-sm text-white">تحدي كامل (5+5)</div>
                <div class="text-[10px] text-slate-300">هجوم وحراسة + موت مفاجئ</div>
              </button>
              <button data-mode="attack" class="mode-card rounded-2xl p-2.5 border border-white/15 bg-white/5 text-right transition">
                <div class="font-black text-sm text-white">هجوم فقط (سدد!)</div>
                <div class="text-[10px] text-slate-300">5 ضربات سريعة لكسر الرقم</div>
              </button>
            </div>
          </div>

          <!-- Character Selection -->
          <div>
            <div class="text-xs font-extrabold text-slate-300 mb-1.5">😎 اختر شخصيتك (المسدد)</div>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2" id="playerGrid"></div>
          </div>

          <!-- Opponent Goalkeeper Selection -->
          <div>
            <div class="text-xs font-extrabold text-slate-300 mb-1.5">🧤 اختر الحارس الخصم</div>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2" id="keeperGrid"></div>
          </div>

          <!-- Stadium Selection -->
          <div>
            <div class="text-xs font-extrabold text-slate-300 mb-1.5">🏟️ اختر الملعب</div>
            <div class="grid grid-cols-3 gap-2" id="stadiumGrid"></div>
          </div>

          <!-- Matchup Summary + Direct Start Trigger -->
          <div class="rounded-2xl border border-emerald-400/35 bg-emerald-950/35 p-3 flex flex-col sm:flex-row items-center justify-between gap-2.5">
            <div class="text-center sm:text-right leading-tight">
              <div class="text-[10px] text-emerald-300 font-bold">المواجهة الجاهزة</div>
              <div id="matchupSummary" class="text-xs sm:text-sm font-black text-white">مول الكاسكيت ضد الحاج تاع الحومة • تيران الحومة</div>
            </div>
            <button id="startShootoutInlineBtn" type="button" class="game-btn w-full sm:w-auto shrink-0 rounded-xl px-4 py-2.5 text-sm font-black text-white flex items-center justify-center gap-1.5">
              <span>⚽</span>
              <span>بدء ركلات الترجيح</span>
            </button>
          </div>
        </div>

        <!-- Footer CTA -->
        <div class="p-3 sm:p-4 border-t border-white/10 bg-slate-950/50">
          <button id="startGameBtn" type="button" class="game-btn w-full rounded-2xl py-3 text-lg font-black text-white flex items-center justify-center gap-2">
            <span>⚽</span>
            <span>بدء ركلات الترجيح</span>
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
          <button id="replayBtn" class="game-btn w-full rounded-2xl py-3 text-base font-black text-white">🔁 العب مرة أخرى</button>
          <button id="menuBtn" class="game-btn-secondary w-full rounded-2xl py-2.5 text-sm font-extrabold text-slate-200">🏠 العودة للقائمة</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. GAME DATA: Characters (Algerian Street Memes) & Stadiums
    // =========================================================================
    const CHARACTERS = [
      {
        id: 'casquette',
        name: 'مول الكاسكيت',
        outfit: 'سيرفيت TN + كاسكيت مقلوبة',
        power: 90,
        accuracy: 85,
        curve: 82,
        keeperSpeed: 84,
        skin: '#d9a066',
        topColor: '#1d4ed8', // Blue Lacoste/TN tracksuit
        accentColor: '#ffffff',
        pantsColor: '#1e3a8a',
        shoeColor: '#f8fafc',
        hairColor: '#1e1b18',
        style: 'casquette'
      },
      {
        id: 'hadj',
        name: 'الحاج تاع الحومة',
        outfit: 'قندورة بيضاء + طاقية وشحاطة',
        power: 95,
        accuracy: 90,
        curve: 70,
        keeperSpeed: 72,
        skin: '#c68b59',
        topColor: '#f8fafc', // White Gandoura
        accentColor: '#cbd5e1',
        pantsColor: '#f1f5f9',
        shoeColor: '#78350f', // Chehata
        hairColor: '#e2e8f0',
        style: 'hadj'
      },
      {
        id: 'parka',
        name: 'مول الباركا',
        outfit: 'كابيش أسود + نظارات شمسية',
        power: 86,
        accuracy: 84,
        curve: 92,
        keeperSpeed: 86,
        skin: '#d29964',
        topColor: '#0f172a', // Black parka
        accentColor: '#ef4444',
        pantsColor: '#1e293b',
        shoeColor: '#10b981',
        hairColor: '#0f172a',
        style: 'parka'
      },
      {
        id: 'bonnet',
        name: 'مول البوني',
        outfit: 'قبعة صوفية + جاكيت خفيف',
        power: 80,
        accuracy: 92,
        curve: 88,
        keeperSpeed: 96,
        skin: '#e0ab78',
        topColor: '#059669', // Green jacket
        accentColor: '#fbbf24',
        pantsColor: '#334155',
        shoeColor: '#f59e0b',
        hairColor: '#27272a',
        style: 'bonnet'
      }
    ];

    const STADIUMS = [
      {
        id: 'hawma',
        name: 'تيران الحومة',
        desc: 'إسمنت + عمارات + غسيل',
        icon: '🏢',
        skyTop: '#38bdf8',
        skyBottom: '#bae6fd',
        pitchColor: '#78716c',
        pitchAlt: '#6b6560',
        lineColor: 'rgba(255,255,255,0.8)'
      },
      {
        id: 'corniche',
        name: 'الكورنيش',
        desc: 'وقت الغروب والبحر',
        icon: '🌅',
        skyTop: '#1e1b4b',
        skyBottom: '#fb923c',
        pitchColor: '#a8a29e',
        pitchAlt: '#968f89',
        lineColor: 'rgba(255,247,237,0.85)'
      },
      {
        id: 'ambiance',
        name: 'تيران أومبيونس',
        desc: 'عشب ليلي + أضواء',
        icon: '🏟️',
        skyTop: '#020617',
        skyBottom: '#0f172a',
        pitchColor: '#15803d',
        pitchAlt: '#166534',
        lineColor: 'rgba(255,255,255,0.9)'
      }
    ];

    const COMMENTARY = {
      goal: [
        { main: 'في التسعين يا خو! 🔥', sub: 'بووم! مايشوفهاش حتى بالمنظار' },
        { main: 'وين راح الحارس؟ يشرب قازوز! 😂', sub: 'باي باي.. الكرة فالشباك' },
        { main: 'غولازووو تاع الحومة! ⚽', sub: 'تحية ليك من السطح' },
        { main: 'بييييف! سخانة يا خويا! 🚀', sub: 'ماكاش رحمة' }
      ],
      save: [
        { main: 'حارس تاع بليغ؟ لا.. والو! 🧤', sub: 'أرتماءة تاع عالمي' },
        { main: 'لا يا خو، هنا ممنوع! ✋', sub: 'حبسها بصدره' },
        { main: 'شدها و قالو رواح نعلمك! 😎', sub: 'تصدي أسطوري' }
      ],
      miss: [
        { main: 'يا حصراه راحت فالسمَا! 🤦', sub: 'جبتها فالبالكون تاع الجار' },
        { main: 'راحت للحومة لي ملهيه! 😂', sub: 'روح جيبها انت دروك' },
        { main: 'تحكيم تاع كوليس! 😅', sub: 'الريح داها للزاوية' }
      ],
      post: [
        { main: 'العـارضة!! آه يا قلبي! 😱', sub: 'تقرقبع يا خويا!' },
        { main: 'بووو! قعدت ترعد! 🔔', sub: 'الزاوية حلفت ما تدخلش' }
      ],
      playerSave: [
        { main: 'وحش يا كابتن! 🧤🔥', sub: 'الحومة كلها تهتف باسمك' },
        { main: 'وين راك رايح؟ هاك! 😎', sub: 'قريتلو اللعب' }
      ],
      aiGoal: [
        { main: 'سجلوها علينا يا خو! 😩', sub: 'عوضها في الضربة الجاية' },
        { main: 'تسللت فالتسعين! ⚽', sub: 'صعيبة بزاف هادي' }
      ]
    };

    // =========================================================================
    // 2. WEB AUDIO API (Procedural Sound Effects)
    // =========================================================================
    class SoundFX {
      constructor() {
        this.ctx = null;
        this.muted = false;
      }
      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === 'suspended') {
          this.ctx.resume().catch(() => {});
        }
      }
      toggleMute() {
        this.muted = !this.muted;
        return this.muted;
      }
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
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.16);
      }
      playWhistle() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(2400, now);
        osc.frequency.setValueAtTime(2550, now + 0.06);
        osc.frequency.setValueAtTime(2380, now + 0.12);
        gain.gain.setValueAtTime(0.001, now);
        gain.gain.linearRampToValueAtTime(0.18, now + 0.02);
        gain.gain.setValueAtTime(0.16, now + 0.22);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.34);
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.35);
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
        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.31);
      }
      playCheer() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const bufferSize = this.ctx.sampleRate * 0.9;
        const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
          data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (this.ctx.sampleRate * 0.55));
        }
        const noise = this.ctx.createBufferSource();
        noise.buffer = buffer;
        const filter = this.ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.frequency.setValueAtTime(950, now);
        filter.Q.setValueAtTime(0.7, now);
        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(0.01, now);
        gain.gain.linearRampToValueAtTime(0.22, now + 0.08);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.9);
        noise.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);
        noise.start(now);
      }
      playOoh() {
        if (this.muted || !this.ctx) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(340, now);
        osc.frequency.exponentialRampToValueAtTime(160, now + 0.45);
        const filter = this.ctx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(600, now);
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.5);
        osc.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.52);
      }
    }
    const sfx = new SoundFX();

    // =========================================================================
    // 3. CANVAS & STATE SETUP
    // =========================================================================
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    let W = 0, H = 0, DPR = 1;

    // Selection State
    let selectedMode = 'match'; // 'match' | 'attack'
    let selectedPlayer = CHARACTERS[0];
    let selectedKeeper = CHARACTERS[1];
    let selectedStadium = STADIUMS[0];
    let highScore = parseInt(localStorage.getItem('hawma_penalty_hs') || '0', 10);

    // Match State
    let gameState = 'menu'; // 'menu' | 'aiming' | 'kicking' | 'keeper_wait' | 'keeper_action' | 'result_pause' | 'ended'
    let turn = 'player'; // 'player' (attacking) | 'ai' (player is keeper)
    let round = 1;
    const maxRounds = 5;
    let playerResults = []; // 'goal' | 'miss'
    let aiResults = [];
    let playerScore = 0;
    let aiScore = 0;

    // Dynamic World Entities
    let screenShake = 0;
    let netShake = 0;
    let netImpactX = 0.5;
    let netImpactY = 0.5;
    let crowdExcitement = 0;
    let particles = [];
    let clouds = [];
    let crowdPeople = [];

    // Ball 3D-ish normalized state
    // x: -1..1 (goal width range roughly -0.58..0.58)
    // y: 0..1 (0 = ground, 1 = high sky, crossbar around 0.52)
    // z: 0 (penalty spot) .. 1 (goal line)
    let ball = {
      x: 0, y: 0, z: 0,
      vx: 0, vy: 0, vz: 0,
      spin: 0,
      rot: 0,
      visible: true,
      shadowScale: 1
    };

    // Keeper state
    let keeper = {
      x: 0, // -0.65 .. 0.65
      y: 0,
      targetX: 0,
      diveAngle: 0,
      pose: 'idle', // 'idle' | 'dive_left' | 'dive_right' | 'jump' | 'celebrate' | 'sad'
      diveTimer: 0
    };

    // Kicker state (shown briefly at start of kick)
    let kicker = {
      anim: 0, // 0..1
      pose: 'idle' // 'idle' | 'run' | 'kick' | 'celebrate' | 'sad'
    };

    // Swipe Input State
    let drag = {
      active: false,
      startX: 0, startY: 0,
      currX: 0, currY: 0,
      power: 0,
      curve: 0,
      aimX: 0,
      aimY: 0
    };

    // Goal Geometry helper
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
      // Perspective interpolation
      const baseScreenX = spotX + (g.cx - spotX) * t;
      const baseScreenY = spotY + (g.groundY - spotY) * (t * 0.92 + Math.pow(t, 1.3) * 0.08);
      const scale = 1 - t * 0.56;
      const screenX = baseScreenX + ball.x * (g.w * 0.86) * (0.28 + 0.72 * t);
      const screenY = baseScreenY - ball.y * (g.h * 1.45) * (0.35 + 0.65 * t);
      const radius = Math.max(8, (Math.min(W, H) * 0.042) * scale);
      return { x: screenX, y: screenY, r: radius, groundY: baseScreenY, scale };
    }

    function resize() {
      DPR = Math.min(window.devicePixelRatio || 1, 2);
      W = window.innerWidth;
      H = window.innerHeight;
      canvas.width = Math.floor(W * DPR);
      canvas.height = Math.floor(H * DPR);
      ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
      initScenery();
    }

    function initScenery() {
      clouds = [];
      for (let i = 0; i < 6; i++) {
        clouds.push({
          x: Math.random() * W,
          y: 30 + Math.random() * (H * 0.18),
          s: 0.6 + Math.random() * 0.9,
          v: 6 + Math.random() * 10
        });
      }
      crowdPeople = [];
      const count = Math.floor(Math.min(34, Math.max(16, W / 26)));
      const colors = ['#ef4444', '#10b981', '#f59e0b', '#3b82f6', '#f8fafc', '#1e293b', '#ec4899'];
      for (let i = 0; i < count; i++) {
        crowdPeople.push({
          xNorm: (i + 0.5) / count,
          color: colors[i % colors.length],
          headColor: i % 3 === 0 ? '#c68b59' : '#d9a066',
          phase: Math.random() * Math.PI * 2,
          hat: i % 4 === 0
        });
      }
    }

    window.addEventListener('resize', resize);

    // =========================================================================
    // 4. UI RENDERING (Selection Cards & HUD)
    // =========================================================================
    function renderSelectionUI() {
      document.getElementById('highScoreVal').textContent = highScore;

      const playerGrid = document.getElementById('playerGrid');
      const keeperGrid = document.getElementById('keeperGrid');
      const stadiumGrid = document.getElementById('stadiumGrid');

      playerGrid.innerHTML = '';
      keeperGrid.innerHTML = '';
      stadiumGrid.innerHTML = '';

      CHARACTERS.forEach(char => {
        // Player Card
        const pCard = document.createElement('button');
        pCard.className = `rounded-2xl p-2 border border-white/15 bg-white/5 text-center transition ${selectedPlayer.id === char.id ? 'card-selected' : ''}`;
        pCard.innerHTML = `
          <div class="w-10 h-10 mx-auto rounded-full flex items-center justify-center text-lg mb-1" style="background:${char.topColor}; border:2px solid ${char.accentColor}">
            ${char.style === 'casquette' ? '🧢' : char.style === 'hadj' ? '👳' : char.style === 'parka' ? '🕶️' : '🧶'}
          </div>
          <div class="font-black text-xs leading-tight text-white">${char.name}</div>
          <div class="text-[9px] text-slate-300 leading-tight mt-0.5">${char.outfit}</div>
          <div class="mt-1.5 flex justify-center gap-1 text-[9px] font-bold">
            <span class="bg-black/40 px-1.5 py-0.5 rounded text-amber-300">⚡${char.power}</span>
            <span class="bg-black/40 px-1.5 py-0.5 rounded text-emerald-300">🎯${char.accuracy}</span>
          </div>
        `;
        pCard.onclick = () => { sfx.init(); selectedPlayer = char; renderSelectionUI(); };
        playerGrid.appendChild(pCard);

        // Keeper Card
        const kCard = document.createElement('button');
        kCard.className = `rounded-2xl p-2 border border-white/15 bg-white/5 text-center transition ${selectedKeeper.id === char.id ? 'card-selected' : ''}`;
        kCard.innerHTML = `
          <div class="w-10 h-10 mx-auto rounded-full flex items-center justify-center text-lg mb-1" style="background:${char.topColor}; border:2px solid ${char.accentColor}">
            ${char.style === 'casquette' ? '🧢' : char.style === 'hadj' ? '👳' : char.style === 'parka' ? '🕶️' : '🧶'}
          </div>
          <div class="font-black text-xs leading-tight text-white">${char.name}</div>
          <div class="mt-1 inline-block bg-black/40 px-1.5 py-0.5 rounded text-[9px] font-bold text-sky-300">🧤 سرعة ${char.keeperSpeed}</div>
        `;
        kCard.onclick = () => { sfx.init(); selectedKeeper = char; renderSelectionUI(); };
        keeperGrid.appendChild(kCard);
      });

      STADIUMS.forEach(st => {
        const sCard = document.createElement('button');
        sCard.className = `rounded-2xl p-2 border border-white/15 bg-white/5 text-center transition ${selectedStadium.id === st.id ? 'card-selected' : ''}`;
        sCard.innerHTML = `
          <div class="text-xl mb-0.5">${st.icon}</div>
          <div class="font-black text-xs text-white leading-tight">${st.name}</div>
          <div class="text-[9px] text-slate-300 leading-tight mt-0.5">${st.desc}</div>
        `;
        sCard.onclick = () => { sfx.init(); selectedStadium = st; renderSelectionUI(); };
        stadiumGrid.appendChild(sCard);
      });

      document.querySelectorAll('.mode-card').forEach(btn => {
        btn.classList.toggle('card-selected', btn.dataset.mode === selectedMode);
      });

      const summaryEl = document.getElementById('matchupSummary');
      if (summaryEl) {
        const modeLabel = selectedMode === 'attack' ? 'هجوم فقط' : 'تحدي كامل';
        summaryEl.textContent = `${selectedPlayer.name} ضد ${selectedKeeper.name} • ${selectedStadium.name} (${modeLabel})`;
      }
    }

    function showCommentary(type) {
      const list = COMMENTARY[type];
      if (!list) return;
      const pick = list[Math.floor(Math.random() * list.length)];
      const box = document.getElementById('commentaryBox');
      const txt = document.getElementById('commentaryText');
      const sub = document.getElementById('commentarySub');

      txt.textContent = pick.main;
      sub.textContent = pick.sub;

      if (type === 'goal' || type === 'playerSave') {
        txt.className = 'inline-block px-5 py-2.5 rounded-2xl font-black text-2xl sm:text-4xl tracking-tight shadow-2xl border-2 bg-emerald-600/95 border-emerald-200 text-white';
      } else if (type === 'post') {
        txt.className = 'inline-block px-5 py-2.5 rounded-2xl font-black text-2xl sm:text-4xl tracking-tight shadow-2xl border-2 bg-amber-500/95 border-amber-100 text-slate-950';
      } else {
        txt.className = 'inline-block px-5 py-2.5 rounded-2xl font-black text-2xl sm:text-4xl tracking-tight shadow-2xl border-2 bg-rose-600/95 border-rose-200 text-white';
      }

      box.classList.remove('hidden');
      box.classList.remove('commentary-pop');
      void box.offsetWidth;
      box.classList.add('commentary-pop');
    }

    function hideCommentary() {
      document.getElementById('commentaryBox').classList.add('hidden');
    }

    // =========================================================================
    // 5. MATCH FLOW & LOGIC
    // =========================================================================
    function startMatch() {
      sfx.init();
      sfx.playWhistle();
      document.getElementById('startScreen').classList.add('hidden');
      document.getElementById('endScreen').classList.add('hidden');
      document.getElementById('hud').classList.remove('hidden');

      round = 1;
      turn = 'player';
      playerResults = [];
      aiResults = [];
      playerScore = 0;
      aiScore = 0;
      particles = [];
      resetShot();
      updateHUD();
    }

    function resetShot() {
      ball = { x: 0, y: 0, z: 0, vx: 0, vy: 0, vz: 0, spin: 0, rot: 0, visible: true, shadowScale: 1 };
      keeper = { x: 0, y: 0, targetX: 0, diveAngle: 0, pose: 'idle', diveTimer: 0 };
      kicker = { anim: 0, pose: 'idle' };
      drag.active = false;
      hideCommentary();

      if (turn === 'player') {
        gameState = 'aiming';
        document.getElementById('keeperControls').classList.add('hidden');
      } else {
        gameState = 'keeper_wait';
        document.getElementById('keeperControls').classList.remove('hidden');
        // AI shoots after brief suspense
        setTimeout(() => {
          if (gameState === 'keeper_wait') triggerAiShot();
        }, 1250);
      }
      updateHUD();
    }

    function triggerAiShot() {
      sfx.playKick(0.85);
      kicker.pose = 'kick';
      gameState = 'keeper_action';
      // Pick target spot
      const lane = Math.floor(Math.random() * 3); // 0 right, 1 center, 2 left
      const targetX = lane === 0 ? 0.36 + Math.random() * 0.14 : lane === 2 ? -0.36 - Math.random() * 0.14 : (Math.random() - 0.5) * 0.16;
      const targetY = 0.16 + Math.random() * 0.28;
      ball.vz = 1.65;
      ball.vx = targetX * ball.vz;
      ball.vy = targetY * ball.vz + 0.15;
      ball.spin = (Math.random() - 0.5) * 0.5;
      spawnBurst(W / 2, H * 0.82, '#e2e8f0', 10);
    }

    function playerDive(dir) {
      if (gameState !== 'keeper_wait' && gameState !== 'keeper_action') return;
      sfx.init();
      keeper.pose = dir === 'left' ? 'dive_left' : dir === 'right' ? 'dive_right' : 'jump';
      keeper.targetX = dir === 'left' ? -0.42 : dir === 'right' ? 0.42 : 0;
      keeper.diveTimer = 0.01;
      if (gameState === 'keeper_wait') {
        triggerAiShot();
      }
    }

    document.querySelectorAll('.dive-btn').forEach(btn => {
      btn.addEventListener('click', () => playerDive(btn.dataset.dive));
    });

    function resolveShot(outcome) {
      gameState = 'result_pause';
      document.getElementById('keeperControls').classList.add('hidden');

      if (turn === 'player') {
        if (outcome === 'goal') {
          playerScore++;
          playerResults.push('goal');
          kicker.pose = 'celebrate';
          keeper.pose = 'sad';
          netShake = 1.0;
          netImpactX = Math.max(0.1, Math.min(0.9, 0.5 + ball.x));
          netImpactY = Math.max(0.1, Math.min(0.9, 1 - ball.y * 1.8));
          crowdExcitement = 1.0;
          sfx.playCheer();
          showCommentary('goal');
          spawnBurst(getBallScreenPos().x, getBallScreenPos().y, '#34d399', 24);
        } else if (outcome === 'post') {
          playerResults.push('miss');
          screenShake = 14;
          sfx.playPost();
          sfx.playOoh();
          showCommentary('post');
          spawnBurst(getBallScreenPos().x, getBallScreenPos().y, '#fbbf24', 18);
        } else if (outcome === 'save') {
          playerResults.push('miss');
          keeper.pose = 'celebrate';
          kicker.pose = 'sad';
          sfx.playOoh();
          showCommentary('save');
        } else {
          playerResults.push('miss');
          kicker.pose = 'sad';
          sfx.playOoh();
          showCommentary('miss');
        }
      } else {
        if (outcome === 'goal') {
          aiScore++;
          aiResults.push('goal');
          netShake = 1.0;
          crowdExcitement = 0.6;
          sfx.playOoh();
          showCommentary('aiGoal');
        } else {
          aiResults.push('miss');
          crowdExcitement = 1.0;
          sfx.playCheer();
          showCommentary('playerSave');
          spawnBurst(getBallScreenPos().x, getBallScreenPos().y, '#38bdf8', 22);
        }
      }

      updateHUD();

      setTimeout(() => {
        if (gameState !== 'result_pause') return;
        advanceTurn();
      }, 1750);
    }

    function advanceTurn() {
      if (selectedMode === 'attack') {
        if (round >= maxRounds) {
          endMatch();
        } else {
          round++;
          resetShot();
        }
        return;
      }

      // Full Match (5 + 5 + sudden death)
      if (turn === 'player') {
        turn = 'ai';
        resetShot();
      } else {
        // End of a full round
        if (round >= maxRounds && playerScore !== aiScore) {
          endMatch();
        } else {
          round++;
          turn = 'player';
          resetShot();
        }
      }
    }

    function endMatch() {
      gameState = 'ended';
      document.getElementById('hud').classList.add('hidden');
      document.getElementById('keeperControls').classList.add('hidden');
      hideCommentary();

      const endScreen = document.getElementById('endScreen');
      const endTitle = document.getElementById('endTitle');
      const endSub = document.getElementById('endSubtitle');
      const endEmoji = document.getElementById('endEmoji');
      const newHsBadge = document.getElementById('newHighScoreBadge');

      document.getElementById('endScorePlayer').textContent = playerScore;
      document.getElementById('endScoreAi').textContent = aiScore;
      document.getElementById('endAiBox').style.display = selectedMode === 'attack' ? 'none' : 'block';
      document.getElementById('endVsDivider').style.display = selectedMode === 'attack' ? 'none' : 'block';

      let isNewHs = false;
      if (playerScore > highScore) {
        highScore = playerScore;
        localStorage.setItem('hawma_penalty_hs', String(highScore));
        isNewHs = true;
      }
      newHsBadge.classList.toggle('hidden', !isNewHs);

      if (selectedMode === 'attack') {
        endEmoji.textContent = playerScore >= 4 ? '🔥' : '⚽';
        endTitle.textContent = playerScore >= 4 ? 'هداف الحومة!' : 'تقدر تدير خير!';
        endSub.textContent = `سجلت ${playerScore} من أصل ${maxRounds} ضربات`;
      } else if (playerScore > aiScore) {
        endEmoji.textContent = '🏆';
        endTitle.textContent = 'مبروك يا وحش!';
        endSub.textContent = 'ربحت التحدي والحومة كلها تصفقلك!';
        sfx.playCheer();
      } else {
        endEmoji.textContent = '😅';
        endTitle.textContent = 'خسرت هاد المرة!';
        endSub.textContent = 'عاود التحدي ورد الاعتبار!';
        sfx.playOoh();
      }

      endScreen.classList.remove('hidden');
    }

    // =========================================================================
    // 6. INPUT HANDLING (Touch & Mouse Swipe)
    // =========================================================================
    function getPointerPos(e) {
      const t = e.touches ? e.touches[0] : e;
      return { x: t.clientX, y: t.clientY };
    }

    function onPointerDown(e) {
      if (gameState !== 'aiming' || turn !== 'player') return;
      sfx.init();
      const p = getPointerPos(e);
      const bp = getBallScreenPos();
      const dist = Math.hypot(p.x - bp.x, p.y - bp.y);
      if (dist < Math.max(95, bp.r * 3.4)) {
        drag.active = true;
        drag.startX = bp.x;
        drag.startY = bp.y;
        drag.currX = p.x;
        drag.currY = p.y;
        drag.power = 0;
        drag.curve = 0;
      }
    }

    function onPointerMove(e) {
      if (!drag.active || gameState !== 'aiming') return;
      if (e.cancelable) e.preventDefault();
      const p = getPointerPos(e);
      drag.currX = p.x;
      drag.currY = p.y;
      const dx = drag.currX - drag.startX;
      const dy = drag.startY - drag.currY; // positive when swiping UP
      drag.power = Math.max(0, Math.min(1, dy / (H * 0.34)));
      drag.aimX = Math.max(-0.85, Math.min(0.85, dx / (W * 0.34)));
      drag.aimY = Math.max(0.05, Math.min(0.82, dy / (H * 0.44)));
      drag.curve = Math.max(-0.8, Math.min(0.8, dx / (W * 0.28) * 0.65));
    }

    function onPointerUp() {
      if (!drag.active || gameState !== 'aiming') return;
      drag.active = false;
      if (drag.power < 0.14) return; // too short

      // Fire the ball!
      gameState = 'kicking';
      kicker.pose = 'kick';
      const powerStat = selectedPlayer.power / 100;
      const accStat = selectedPlayer.accuracy / 100;
      const speed = 1.45 + drag.power * (0.55 + powerStat * 0.35);
      // Slight inaccuracy if power is maxed out
      const error = (1 - accStat) * 0.12 * (drag.power > 0.88 ? 1.8 : 0.7) * (Math.random() - 0.5);

      ball.vz = speed;
      ball.vx = (drag.aimX + error - drag.curve * 0.25) * speed;
      ball.vy = (drag.aimY * 0.95 + 0.08) * speed;
      ball.spin = drag.curve * (selectedPlayer.curve / 100);

      sfx.playKick(drag.power);
      spawnBurst(drag.startX, drag.startY, '#fef08a', 14);

      // AI Goalkeeper reaction
      const kSpeed = selectedKeeper.keeperSpeed / 100;
      const smartGuess = Math.random() < (0.38 + kSpeed * 0.3);
      if (smartGuess) {
        keeper.targetX = Math.max(-0.48, Math.min(0.48, drag.aimX * 0.92));
      } else {
        const lanes = [-0.42, 0, 0.42];
        keeper.targetX = lanes[Math.floor(Math.random() * 3)];
      }
      keeper.pose = keeper.targetX < -0.15 ? 'dive_left' : keeper.targetX > 0.15 ? 'dive_right' : 'jump';
    }

    canvas.addEventListener('mousedown', onPointerDown);
    window.addEventListener('mousemove', onPointerMove);
    window.addEventListener('mouseup', onPointerUp);
    canvas.addEventListener('touchstart', onPointerDown, { passive: true });
    window.addEventListener('touchmove', onPointerMove, { passive: false });
    window.addEventListener('touchend', onPointerUp);

    // =========================================================================
    // 7. PARTICLES & EFFECTS
    // =========================================================================
    function spawnBurst(x, y, color, count) {
      for (let i = 0; i < count; i++) {
        const a = Math.random() * Math.PI * 2;
        const sp = 70 + Math.random() * 190;
        particles.push({
          x, y,
          vx: Math.cos(a) * sp,
          vy: Math.sin(a) * sp - 40,
          r: 2.5 + Math.random() * 4,
          color,
          life: 0.45 + Math.random() * 0.4,
          maxLife: 0.85
        });
      }
    }

    // =========================================================================
    // 8. UPDATE LOOP
    // =========================================================================
    let lastTime = 0;
    function update(dt) {
      // Clouds
      clouds.forEach(c => {
        c.x += c.v * dt;
        if (c.x > W + 120) c.x = -120;
      });

      // Decay shakes
      screenShake = Math.max(0, screenShake - dt * 32);
      netShake = Math.max(0, netShake - dt * 2.2);
      crowdExcitement = Math.max(0, crowdExcitement - dt * 0.7);

      // Update Particles
      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.x += p.vx * dt;
        p.y += p.vy * dt;
        p.vy += 320 * dt;
        p.life -= dt;
        if (p.life <= 0) particles.splice(i, 1);
      }

      // Update Ball & Keeper when flying
      if (gameState === 'kicking' || gameState === 'keeper_action') {
        ball.z += ball.vz * dt;
        ball.x += (ball.vx + ball.spin * ball.z * 0.9) * dt;
        ball.y += ball.vy * dt;
        ball.vy -= 0.42 * dt; // Gravity
        ball.rot += (10 + Math.abs(ball.spin) * 14) * dt;

        // Move Keeper smoothly
        const lerpRate = (gameState === 'kicking' ? (selectedKeeper.keeperSpeed / 100) * 5.2 : 6.0);
        keeper.x += (keeper.targetX - keeper.x) * Math.min(1, lerpRate * dt);
        if (keeper.pose === 'dive_left') keeper.diveAngle += (-0.95 - keeper.diveAngle) * Math.min(1, 8 * dt);
        else if (keeper.pose === 'dive_right') keeper.diveAngle += (0.95 - keeper.diveAngle) * Math.min(1, 8 * dt);

        // Check Goal Line Crossing (z >= 1)
        if (ball.z >= 1.0) {
          const inWidth = Math.abs(ball.x) <= 0.49;
          const inHeight = ball.y >= 0 && ball.y <= 0.48;
          const hitPostX = Math.abs(Math.abs(ball.x) - 0.50) < 0.045 && ball.y <= 0.51;
          const hitBarY = Math.abs(ball.y - 0.49) < 0.045 && Math.abs(ball.x) <= 0.52;

          // Keeper save hitbox
          const keeperDistX = Math.abs(ball.x - keeper.x);
          const keeperReach = keeper.pose === 'idle' ? 0.12 : 0.21;
          const saved = inWidth && inHeight && keeperDistX < keeperReach && ball.y < 0.42;

          if (saved) {
            ball.vz = -0.5;
            ball.vx = (ball.x - keeper.x) * 2.5;
            ball.vy = 0.25;
            resolveShot('save');
          } else if (hitPostX || hitBarY) {
            ball.vz = -0.7;
            ball.vx *= -0.6;
            ball.vy = 0.2;
            resolveShot('post');
          } else if (inWidth && inHeight) {
            ball.vz *= 0.15;
            ball.vx *= 0.2;
            ball.vy *= 0.2;
            resolveShot('goal');
          } else {
            resolveShot('miss');
          }
        }
      } else if (gameState === 'result_pause') {
        ball.z = Math.min(1.12, ball.z + ball.vz * dt * 0.4);
        ball.x += ball.vx * dt * 0.4;
        ball.y = Math.max(0, ball.y + ball.vy * dt * 0.4);
        ball.vy -= 0.7 * dt;
      }
    }

    // =========================================================================
    // 9. RENDERING (Stadiums, Algerian Meme Characters, Ball, UI Arc)
    // =========================================================================
    function drawStadium() {
      const g = getGoalRect();
      const st = selectedStadium;

      // Sky Gradient
      const skyGrad = ctx.createLinearGradient(0, 0, 0, g.groundY);
      skyGrad.addColorStop(0, st.skyTop);
      skyGrad.addColorStop(1, st.skyBottom);
      ctx.fillStyle = skyGrad;
      ctx.fillRect(0, 0, W, g.groundY + 10);

      // Sun / Moon
      if (st.id === 'corniche') {
        const sunGrad = ctx.createRadialGradient(W * 0.5, g.groundY - 40, 12, W * 0.5, g.groundY - 40, 110);
        sunGrad.addColorStop(0, '#fef08a');
        sunGrad.addColorStop(0.4, 'rgba(251,146,60,0.65)');
        sunGrad.addColorStop(1, 'rgba(251,146,60,0)');
        ctx.fillStyle = sunGrad;
        ctx.beginPath();
        ctx.arc(W * 0.5, g.groundY - 40, 110, 0, Math.PI * 2);
        ctx.fill();
      } else if (st.id === 'ambiance') {
        // Floodlights
        [[W * 0.14, g.y - 45], [W * 0.86, g.y - 45]].forEach(([lx, ly]) => {
          ctx.fillStyle = '#334155';
          ctx.fillRect(lx - 4, ly, 8, g.groundY - ly);
          const lg = ctx.createRadialGradient(lx, ly, 6, lx, ly, 160);
          lg.addColorStop(0, 'rgba(255,255,255,0.95)');
          lg.addColorStop(0.25, 'rgba(254,249,195,0.35)');
          lg.addColorStop(1, 'rgba(255,255,255,0)');
          ctx.fillStyle = lg;
          ctx.beginPath();
          ctx.arc(lx, ly, 160, 0, Math.PI * 2);
          ctx.fill();
        });
      }

      // Clouds
      ctx.fillStyle = st.id === 'ambiance' ? 'rgba(148,163,184,0.12)' : 'rgba(255,255,255,0.45)';
      clouds.forEach(c => {
        ctx.beginPath();
        ctx.arc(c.x, c.y, 18 * c.s, 0, Math.PI * 2);
        ctx.arc(c.x + 18 * c.s, c.y - 8 * c.s, 22 * c.s, 0, Math.PI * 2);
        ctx.arc(c.x + 38 * c.s, c.y, 16 * c.s, 0, Math.PI * 2);
        ctx.fill();
      });

      // Stadium-specific Background
      if (st.id === 'hawma') {
        // Classic Algerian Apartment Buildings + Laundry Lines
        const bCount = 7;
        const bw = W / bCount;
        for (let i = 0; i < bCount; i++) {
          const bh = 90 + (i % 3) * 36;
          const bx = i * bw;
          const by = g.groundY - bh - 12;
          ctx.fillStyle = i % 2 === 0 ? '#e7e5e4' : '#d6d3d1';
          ctx.fillRect(bx + 2, by, bw - 4, bh + 15);
          // Windows
          ctx.fillStyle = '#475569';
          for (let r = 0; r < 3; r++) {
            for (let c = 0; c < 2; c++) {
              ctx.fillRect(bx + 12 + c * (bw * 0.4), by + 16 + r * 26, bw * 0.22, 14);
            }
          }
        }
        // Clothesline
        ctx.strokeStyle = 'rgba(30,41,59,0.5)';
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(0, g.y + 8);
        ctx.quadraticCurveTo(W * 0.2, g.y + 26, W * 0.32, g.y - 4);
        ctx.stroke();
        ['#ef4444', '#3b82f6', '#f8fafc', '#10b981'].forEach((col, idx) => {
          ctx.fillStyle = col;
          ctx.fillRect(W * (0.05 + idx * 0.065), g.y + 12, 10, 14);
        });
      } else if (st.id === 'corniche') {
        // Sea strip
        ctx.fillStyle = '#0284c7';
        ctx.fillRect(0, g.groundY - 46, W, 46);
        ctx.fillStyle = 'rgba(255,255,255,0.22)';
        for (let i = 0; i < 8; i++) {
          ctx.fillRect((i * W / 7) + Math.sin(performance.now() * 0.002 + i) * 10, g.groundY - 34 + (i % 3) * 10, 42, 3);
        }
      } else if (st.id === 'ambiance') {
        // Algerian green/white flags
        ctx.fillStyle = '#006633';
        ctx.fillRect(0, g.groundY - 36, W, 36);
        for (let i = 0; i < 12; i++) {
          if (i % 2 === 0) {
            ctx.fillStyle = 'rgba(255,255,255,0.18)';
            ctx.fillRect(i * (W / 12), g.groundY - 36, W / 12, 36);
          }
        }
      }

      // Cartoon Crowd cheering
      const t = performance.now() * 0.006;
      crowdPeople.forEach(p => {
        const px = p.xNorm * W;
        const bounce = crowdExcitement > 0.05 ? Math.abs(Math.sin(t * 2.2 + p.phase)) * 12 * crowdExcitement : Math.sin(t + p.phase) * 2;
        const py = g.groundY - 6 - bounce;
        ctx.fillStyle = p.color;
        ctx.fillRect(px - 6, py - 14, 12, 16);
        ctx.fillStyle = p.headColor;
        ctx.beginPath();
        ctx.arc(px, py - 19, 5.5, 0, Math.PI * 2);
        ctx.fill();
        if (p.hat) {
          ctx.fillStyle = '#006633';
          ctx.fillRect(px - 5, py - 24, 10, 3);
        }
      });

      // Pitch / Ground
      ctx.fillStyle = st.pitchColor;
      ctx.fillRect(0, g.groundY, W, H - g.groundY);
      // Stripes
      const stripeCount = 8;
      const sh = (H - g.groundY) / stripeCount;
      ctx.fillStyle = st.pitchAlt;
      for (let i = 0; i < stripeCount; i += 2) {
        ctx.fillRect(0, g.groundY + i * sh, W, sh);
      }

      // Chalk / Pitch Lines (Perspective Penalty Box)
      ctx.strokeStyle = st.lineColor;
      ctx.lineWidth = 3;
      ctx.beginPath();
      ctx.moveTo(g.x - g.w * 0.35, g.groundY);
      ctx.lineTo(g.x - g.w * 0.85, H);
      ctx.moveTo(g.x + g.w * 1.35, g.groundY);
      ctx.lineTo(g.x + g.w * 1.85, H);
      ctx.moveTo(0, g.groundY + 2);
      ctx.lineTo(W, g.groundY + 2);
      ctx.stroke();

      // Penalty Spot
      const spotY = Math.min(H * 0.84, H - 90);
      ctx.fillStyle = st.lineColor;
      ctx.beginPath();
      ctx.ellipse(W / 2, spotY + 12, 18, 6, 0, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawGoal() {
      const g = getGoalRect();
      // Back net shadow
      ctx.fillStyle = 'rgba(0,0,0,0.22)';
      ctx.fillRect(g.x, g.y, g.w, g.h);

      // Net mesh with dynamic shake
      ctx.strokeStyle = 'rgba(255,255,255,0.52)';
      ctx.lineWidth = 1.4;
      const cols = 16, rows = 8;
      for (let i = 0; i <= cols; i++) {
        const nx = g.x + (i / cols) * g.w;
        const wobble = Math.sin(performance.now() * 0.04 + i) * 14 * netShake;
        ctx.beginPath();
        ctx.moveTo(nx, g.y);
        ctx.quadraticCurveTo(nx + wobble, g.y + g.h * 0.5, nx, g.groundY);
        ctx.stroke();
      }
      for (let j = 0; j <= rows; j++) {
        const ny = g.y + (j / rows) * g.h;
        const wobble = Math.cos(performance.now() * 0.04 + j) * 10 * netShake;
        ctx.beginPath();
        ctx.moveTo(g.x, ny);
        ctx.quadraticCurveTo(g.cx, ny + wobble, g.x + g.w, ny);
        ctx.stroke();
      }

      // Posts & Crossbar
      ctx.strokeStyle = '#f8fafc';
      ctx.lineWidth = 9;
      ctx.lineJoin = 'round';
      ctx.strokeRect(g.x, g.y, g.w, g.h + 2);
      // Inner highlight
      ctx.strokeStyle = 'rgba(15,23,42,0.18)';
      ctx.lineWidth = 2;
      ctx.strokeRect(g.x + 2, g.y + 2, g.w - 4, g.h);
    }

    // Draw Cartoon Algerian Character (Used for Keeper & Kicker)
    function drawCharacter(char, cx, groundY, scale, pose = 'idle', angle = 0) {
      ctx.save();
      ctx.translate(cx, groundY - 36 * scale);
      ctx.rotate(angle);
      ctx.scale(scale, scale);

      // Shadow
      ctx.fillStyle = 'rgba(0,0,0,0.28)';
      ctx.beginPath();
      ctx.ellipse(0, 36, 20, 6, 0, 0, Math.PI * 2);
      ctx.fill();

      // Legs
      ctx.fillStyle = char.pantsColor;
      ctx.fillRect(-13, 10, 10, 24);
      ctx.fillRect(3, 10, 10, 24);

      // Shoes (TN sneakers / Chehata)
      ctx.fillStyle = char.shoeColor;
      ctx.fillRect(-15, 31, 13, 7);
      ctx.fillRect(2, 31, 13, 7);

      // Torso (Tracksuit / Gandoura / Parka / Jacket)
      ctx.fillStyle = char.topColor;
      if (char.style === 'hadj') {
        // White Gandoura robe
        ctx.beginPath();
        ctx.moveTo(-16, -18);
        ctx.lineTo(16, -18);
        ctx.lineTo(22, 30);
        ctx.lineTo(-22, 30);
        ctx.closePath();
        ctx.fill();
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 1.5;
        ctx.stroke();
      } else {
        ctx.fillRect(-16, -18, 32, 30);
        // Tracksuit stripes for Lacoste/TN vibe
        ctx.fillStyle = char.accentColor;
        ctx.fillRect(-16, -18, 4, 30);
        ctx.fillRect(12, -18, 4, 30);
      }

      // Arms (Goalkeeper gloves)
      const armRaise = pose === 'celebrate' || pose === 'jump' ? -20 : 0;
      ctx.fillStyle = char.topColor;
      ctx.fillRect(-26, -16 + armRaise, 10, 22);
      ctx.fillRect(16, -16 + armRaise, 10, 22);
      // Gloves
      ctx.fillStyle = '#fbbf24';
      ctx.beginPath();
      ctx.arc(-21, 8 + armRaise, 6, 0, Math.PI * 2);
      ctx.arc(21, 8 + armRaise, 6, 0, Math.PI * 2);
      ctx.fill();

      // Head
      ctx.fillStyle = char.skin;
      ctx.beginPath();
      ctx.arc(0, -32, 15, 0, Math.PI * 2);
      ctx.fill();

      // Eyes / Sunglasses
      if (char.style === 'parka') {
        // Cool dark sunglasses
        ctx.fillStyle = '#020617';
        ctx.fillRect(-11, -36, 9, 6);
        ctx.fillRect(2, -36, 9, 6);
        ctx.fillRect(-2, -35, 4, 2);
      } else {
        ctx.fillStyle = '#0f172a';
        ctx.beginPath();
        ctx.arc(-5, -33, 2.2, 0, Math.PI * 2);
        ctx.arc(5, -33, 2.2, 0, Math.PI * 2);
        ctx.fill();
      }

      // Beard for El Hadj
      if (char.style === 'hadj') {
        ctx.fillStyle = '#f1f5f9';
        ctx.beginPath();
        ctx.arc(0, -24, 10, 0, Math.PI);
        ctx.fill();
      }

      // Headgear
      if (char.style === 'casquette') {
        // Backwards cap
        ctx.fillStyle = '#ef4444';
        ctx.beginPath();
        ctx.arc(0, -37, 14, Math.PI, 0);
        ctx.fill();
        ctx.fillRect(-22, -39, 12, 4);
      } else if (char.style === 'hadj') {
        // White taqiyah
        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        ctx.arc(0, -40, 12, Math.PI, 0);
        ctx.fill();
      } else if (char.style === 'bonnet') {
        // Wool beanie
        ctx.fillStyle = '#fbbf24';
        ctx.beginPath();
        ctx.arc(0, -39, 14.5, Math.PI, 0);
        ctx.fill();
        ctx.fillRect(-15, -42, 30, 5);
      } else if (char.style === 'parka') {
        // Hood outline
        ctx.strokeStyle = '#0f172a';
        ctx.lineWidth = 5;
        ctx.beginPath();
        ctx.arc(0, -33, 16, Math.PI * 0.9, Math.PI * 2.1);
        ctx.stroke();
      }

      ctx.restore();
    }

    function drawAimIndicator() {
      if (!drag.active || drag.power < 0.06) return;
      const bp = getBallScreenPos();
      const color = drag.power < 0.55 ? '#10b981' : drag.power < 0.82 ? '#f59e0b' : '#ef4444';
      const g = getGoalRect();
      const endX = g.cx + drag.aimX * (g.w * 0.86);
      const endY = g.groundY - drag.aimY * (g.h * 1.45);
      const ctrlX = (bp.x + endX) / 2 - drag.curve * 110;
      const ctrlY = (bp.y + endY) / 2;

      ctx.save();
      ctx.strokeStyle = color;
      ctx.lineWidth = 4;
      ctx.setLineDash([8, 8]);
      ctx.beginPath();
      ctx.moveTo(bp.x, bp.y);
      ctx.quadraticCurveTo(ctrlX, ctrlY, endX, endY);
      ctx.stroke();

      // Target reticle
      ctx.setLineDash([]);
      ctx.beginPath();
      ctx.arc(endX, endY, 14, 0, Math.PI * 2);
      ctx.stroke();
      ctx.fillStyle = color;
      ctx.beginPath();
      ctx.arc(endX, endY, 4, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();
    }

    function drawBall() {
      const bp = getBallScreenPos();
      // Ground shadow
      ctx.fillStyle = 'rgba(0,0,0,0.32)';
      ctx.beginPath();
      ctx.ellipse(bp.x, bp.groundY + 4, bp.r * 0.95, bp.r * 0.34, 0, 0, Math.PI * 2);
      ctx.fill();

      // Ball body
      ctx.save();
      ctx.translate(bp.x, bp.y);
      ctx.rotate(ball.rot);
      const grad = ctx.createRadialGradient(-bp.r * 0.3, -bp.r * 0.3, bp.r * 0.1, 0, 0, bp.r);
      grad.addColorStop(0, '#ffffff');
      grad.addColorStop(1, '#cbd5e1');
      ctx.fillStyle = grad;
      ctx.beginPath();
      ctx.arc(0, 0, bp.r, 0, Math.PI * 2);
      ctx.fill();
      ctx.strokeStyle = '#0f172a';
      ctx.lineWidth = 1.6;
      ctx.stroke();

      // Classic pentagon patches
      ctx.fillStyle = '#0f172a';
      ctx.beginPath();
      ctx.arc(0, 0, bp.r * 0.34, 0, Math.PI * 2);
      ctx.fill();
      for (let i = 0; i < 5; i++) {
        const a = (i * Math.PI * 2) / 5;
        ctx.beginPath();
        ctx.arc(Math.cos(a) * bp.r * 0.72, Math.sin(a) * bp.r * 0.72, bp.r * 0.18, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.restore();
    }

    function drawParticles() {
      particles.forEach(p => {
        ctx.globalAlpha = Math.max(0, p.life / p.maxLife);
        ctx.fillStyle = p.color;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        ctx.fill();
      });
      ctx.globalAlpha = 1;
    }

    function render() {
      ctx.save();
      if (screenShake > 0) {
        ctx.translate((Math.random() - 0.5) * screenShake, (Math.random() - 0.5) * screenShake);
      }

      drawStadium();
      drawGoal();

      const g = getGoalRect();
      const keeperChar = turn === 'player' ? selectedKeeper : selectedPlayer;
      const kickerChar = turn === 'player' ? selectedPlayer : selectedKeeper;

      // Draw Goalkeeper on goal line
      const kScale = Math.max(0.9, Math.min(1.45, g.h / 115));
      drawCharacter(keeperChar, g.cx + keeper.x * g.w * 0.85, g.groundY - 2, kScale, keeper.pose, keeper.diveAngle);

      // Draw Aim line behind ball
      if (gameState === 'aiming') drawAimIndicator();

      // Draw Ball
      drawBall();

      // Draw Kicker near bottom corner (subtle, doesn't block touch)
      if (gameState !== 'menu') {
        drawCharacter(kickerChar, W / 2 - 58, Math.min(H * 0.91, H - 42), 0.95, kicker.pose, 0);
      }

      drawParticles();
      ctx.restore();
    }

    function loop(ts) {
      const dt = Math.min(0.05, (ts - lastTime) / 1000 || 0.016);
      lastTime = ts;
      update(dt);
      render();
      requestAnimationFrame(loop);
    }

    // =========================================================================
    // 10. BUTTON WIRE-UPS & BOOTSTRAP
    // =========================================================================
    let isPseudoFullscreen = false;

    function getFullscreenElement() {
      return document.fullscreenElement || document.webkitFullscreenElement || null;
    }

    function isFullscreenActive() {
      return Boolean(getFullscreenElement()) || isPseudoFullscreen;
    }

    function syncFullscreenButtons() {
      const active = isFullscreenActive();
      const icon = active ? '🗗' : '⛶';
      const title = active ? 'الخروج من ملء الشاشة' : 'ملء الشاشة';
      ['fullscreenBtnStart', 'fullscreenBtnHud'].forEach(id => {
        const btn = document.getElementById(id);
        if (btn) {
          btn.textContent = icon;
          btn.title = title;
          btn.setAttribute('aria-label', title);
          btn.classList.toggle('ring-2', active);
          btn.classList.toggle('ring-emerald-400', active);
        }
      });
    }

    function applyPseudoFullscreen(enable) {
      isPseudoFullscreen = enable;
      document.documentElement.classList.toggle('pseudo-fullscreen', enable);
      document.body.classList.toggle('pseudo-fullscreen', enable);
      if (enable) {
        try { window.scrollTo(0, 1); } catch (_) {}
      }
      syncFullscreenButtons();
      setTimeout(resize, 60);
    }

    async function toggleFullscreen() {
      sfx.init();
      const fsEl = getFullscreenElement();
      try {
        if (fsEl) {
          const exitFn = document.exitFullscreen || document.webkitExitFullscreen;
          if (exitFn) await exitFn.call(document);
          applyPseudoFullscreen(false);
          return;
        }
        if (isPseudoFullscreen) {
          applyPseudoFullscreen(false);
          return;
        }
        const root = document.getElementById('game-root') || document.documentElement;
        const reqFn = root.requestFullscreen || root.webkitRequestFullscreen;
        if (reqFn) {
          await reqFn.call(root);
          syncFullscreenButtons();
          setTimeout(resize, 80);
          return;
        }
        applyPseudoFullscreen(true);
      } catch (_) {
        // Fallback for iOS Safari / GitHub Pages where Fullscreen API is restricted
        applyPseudoFullscreen(!isPseudoFullscreen);
      }
    }

    document.addEventListener('fullscreenchange', () => {
      if (!getFullscreenElement() && !isPseudoFullscreen) syncFullscreenButtons();
      else syncFullscreenButtons();
      setTimeout(resize, 60);
    });
    document.addEventListener('webkitfullscreenchange', () => {
      syncFullscreenButtons();
      setTimeout(resize, 60);
    });

    function syncMuteButtons() {
      const icon = sfx.muted ? '🔇' : '🔊';
      document.getElementById('muteBtnStart').textContent = icon;
      document.getElementById('muteBtnHud').textContent = icon;
    }

    document.getElementById('muteBtnStart').onclick = () => { sfx.init(); sfx.toggleMute(); syncMuteButtons(); };
    document.getElementById('muteBtnHud').onclick = () => { sfx.init(); sfx.toggleMute(); syncMuteButtons(); };
    document.getElementById('fullscreenBtnStart').onclick = toggleFullscreen;
    document.getElementById('fullscreenBtnHud').onclick = toggleFullscreen;

    document.getElementById('startGameBtn').onclick = startMatch;
    document.getElementById('startShootoutInlineBtn').onclick = startMatch;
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

    window.onload = () => {
      resize();
      renderSelectionUI();
      syncFullscreenButtons();
      requestAnimationFrame(loop);
    };
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>بنالتي الحومة PRO</title>
  <style>
    :root {
      --bg: #0b101b;
      --panel: #131c2e;
      --accent: #10b981;
      --accent-dark: #059669;
      --text: #f8fafc;
      --muted: #94a3b8;
      --border: rgba(255, 255, 255, 0.12);
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100dvh;
      overflow: hidden;
      touch-action: none;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    }

    #gameCanvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100dvh;
      display: block;
      z-index: 1;
    }

    .is-pseudo-fullscreen {
      position: fixed !important;
      inset: 0 !important;
      width: 100vw !important;
      height: 100dvh !important;
      z-index: 9999 !important;
    }

    .topbar {
      position: fixed;
      top: env(safe-area-inset-top, 8px);
      left: 10px;
      right: 10px;
      z-index: 20;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      pointer-events: none;
    }

    .topbar-group {
      display: flex;
      align-items: center;
      gap: 6px;
      pointer-events: auto;
    }

    .hud-pill {
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid var(--border);
      backdrop-filter: blur(8px);
      border-radius: 14px;
      padding: 6px 10px;
      font-size: 12px;
      line-height: 1.25;
      text-align: center;
      min-width: 64px;
    }

    .hud-pill strong { display: block; font-size: 14px; color: #34d399; }

    .btn {
      border: 1px solid var(--border);
      background: rgba(19, 28, 46, 0.92);
      color: var(--text);
      border-radius: 12px;
      padding: 8px 12px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      pointer-events: auto;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent), var(--accent-dark));
      border: none;
      color: #042f2e;
      padding: 13px 18px;
      font-size: 16px;
      border-radius: 14px;
      width: 100%;
    }

    .overlay {
      position: fixed;
      inset: 0;
      z-index: 30;
      background: rgba(9, 14, 24, 0.92);
      backdrop-filter: blur(10px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      overflow-y: auto;
    }

    .overlay.hidden { display: none; }

    .card {
      width: 100%;
      max-width: 520px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      max-height: 92dvh;
      overflow-y: auto;
    }

    h1 { margin: 0; font-size: 22px; text-align: center; }
    .sub { margin: 0; font-size: 12px; color: var(--muted); text-align: center; }

    .grid-2 { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }

    .pick {
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.03);
      border-radius: 14px;
      padding: 10px 8px;
      text-align: center;
      color: var(--text);
      cursor: pointer;
      font-size: 13px;
    }

    .pick.active {
      border-color: var(--accent);
      background: rgba(16, 185, 129, 0.16);
      box-shadow: 0 0 0 1px var(--accent) inset;
    }

    .summary {
      background: rgba(2, 6, 23, 0.55);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 12px;
      font-size: 13px;
      text-align: center;
      color: #cbd5e1;
    }

    .banner {
      position: fixed;
      top: 36%;
      left: 50%;
      transform: translate(-50%, -50%);
      z-index: 15;
      background: rgba(5, 150, 105, 0.95);
      color: #fff;
      padding: 12px 20px;
      border-radius: 16px;
      font-size: 18px;
      font-weight: 800;
      text-align: center;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.2s ease;
      max-width: 88vw;
    }

    .banner.show { opacity: 1; }
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>

  <div class="topbar">
    <div class="topbar-group">
      <button class="btn" id="homeBtn" type="button">🏠</button>
      <button class="btn" id="fsBtn" type="button">⛶ ملء الشاشة</button>
      <button class="btn" id="soundBtn" type="button">🔊</button>
    </div>
    <div class="topbar-group" id="hudGroup">
      <div class="hud-pill">الخصم<strong id="aiScoreEl">0</strong></div>
      <div class="hud-pill" id="turnPill">دورك: سدد!<strong id="roundEl">1 / 5</strong></div>
      <div class="hud-pill">أنت<strong id="playerScoreEl">0</strong></div>
    </div>
  </div>

  <div class="banner" id="bannerEl"></div>

  <!-- شاشة الاختيار -->
  <div class="overlay" id="menuOverlay">
    <div class="card">
      <div>
        <h1>بنالتي الحومة PRO</h1>
        <p class="sub">نسخة الشارع الجزائري • أفضل نتيجة: <span id="bestEl">0</span></p>
      </div>

      <div>
        <div class="sub" style="text-align:right;margin-bottom:6px;">اختر لاعبك</div>
        <div class="grid-2" id="playerPick"></div>
      </div>

      <div>
        <div class="sub" style="text-align:right;margin-bottom:6px;">اختر الخصم / الحارس</div>
        <div class="grid-2" id="aiPick"></div>
      </div>

      <div>
        <div class="sub" style="text-align:right;margin-bottom:6px;">اختر الملعب</div>
        <div class="grid-3" id="pitchPick"></div>
      </div>

      <div class="summary" id="matchSummary"></div>

      <button class="btn btn-primary" id="startBtn" type="button">⚽ بدء ركلات الترجيح</button>
    </div>
  </div>

  <!-- شاشة النهاية -->
  <div class="overlay hidden" id="gameoverOverlay">
    <div class="card" style="text-align:center;">
      <h1 id="resultTitle">انتهت المباراة</h1>
      <p class="sub" id="resultScore">0 - 0</p>
      <button class="btn btn-primary" id="rematchBtn" type="button">إعادة التحدي</button>
      <button class="btn" id="backMenuBtn" type="button">تغيير الشخصيات</button>
    </div>
  </div>

  <script>
    (() => {
      const CHARACTERS = [
        { id: 'kaskit', name: 'مول الكاسكيت', power: 92, color: '#2563eb', sprite: 'assets/kaskit.png' },
        { id: 'hadj', name: 'الحاج تاع الحومة', power: 84, color: '#e2e8f0', sprite: 'assets/hadj.png' },
        { id: 'parka', name: 'مول الباركا', power: 89, color: '#111827', sprite: 'assets/parka.png' },
        { id: 'bonnet', name: 'مول البوني', power: 96, color: '#4d7c0f', sprite: 'assets/bonnet.png' }
      ];

      const PITCHES = [
        { id: 'hawma', name: 'تيران الحومة', skyTop: '#334155', skyBot: '#94a3b8', ground: '#6b7280' },
        { id: 'corniche', name: 'الكورنيش', skyTop: '#ea580c', skyBot: '#fde68a', ground: '#475569' },
        { id: 'stadium', name: 'أومبيونس ليلي', skyTop: '#020617', skyBot: '#1e293b', ground: '#14532d' }
      ];

      const sprites = {};
      for (const ch of CHARACTERS) {
        const img = new Image();
        img.src = ch.sprite;
        img.onload = () => { sprites[ch.id] = img; };
      }

      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');
      const menuOverlay = document.getElementById('menuOverlay');
      const gameoverOverlay = document.getElementById('gameoverOverlay');
      const bannerEl = document.getElementById('bannerEl');

      let selectedPlayer = CHARACTERS[1];
      let selectedAi = CHARACTERS[3];
      let selectedPitch = PITCHES[0];

      let soundOn = true;
      let audioCtx = null;
      let turnTimer = null;
      let inputLocked = false;
      let rafId = null;

      let state = {
        phase: 'player_shoot', // 'player_shoot' | 'ai_shoot' | 'sudden_death' | 'gameover'
        round: 1,
        maxRounds: 5,
        playerScore: 0,
        aiScore: 0,
        best: Number(localStorage.getItem('hawma_best') || 0),
        ball: { x: 0, y: 0, vx: 0, vy: 0, z: 0, vz: 0, flying: false, targetX: 0, targetY: 0, t: 0, scored: false },
        keeper: { x: 0, y: 0, diveX: 0, tilt: 0 },
        drag: { active: false, startX: 0, startY: 0, curX: 0, curY: 0 },
        shake: 0
      };

      function playBeep(freq = 440, duration = 0.12) {
        if (!soundOn) return;
        try {
          audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.frequency.value = freq;
          gain.gain.value = 0.08;
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start();
          osc.stop(audioCtx.currentTime + duration);
        } catch {}
      }

      function showBanner(text, ms = 1400) {
        bannerEl.textContent = text;
        bannerEl.classList.add('show');
        clearTimeout(showBanner._t);
        showBanner._t = setTimeout(() => bannerEl.classList.remove('show'), ms);
      }

      function resize() {
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        canvas.width = Math.floor(window.innerWidth * dpr);
        canvas.height = Math.floor(window.innerHeight * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        resetPositions();
      }

      function resetPositions() {
        const w = window.innerWidth;
        const h = window.innerHeight;
        state.ball.x = w * 0.5;
        state.ball.y = h * 0.78;
        state.ball.flying = false;
        state.ball.t = 0;
        state.keeper.x = w * 0.5;
        state.keeper.y = h * 0.34;
        state.keeper.diveX = 0;
        state.keeper.tilt = 0;
      }

      function updateHud(labelOverride) {
        document.getElementById('playerScoreEl').textContent = state.playerScore;
        document.getElementById('aiScoreEl').textContent = state.aiScore;
        document.getElementById('bestEl').textContent = state.best;
        const roundLabel = state.phase === 'sudden_death' ? `موت مفاجئ ${state.round}` : `${state.round} / ${state.maxRounds}`;
        document.getElementById('roundEl').textContent = roundLabel;

        const turnPill = document.getElementById('turnPill');
        const text = labelOverride || (state.phase === 'ai_shoot' ? 'دور الخصم: احرس!' : 'دورك: سدد!');
        turnPill.firstChild.textContent = text;
      }

      function updateSummary() {
        document.getElementById('matchSummary').textContent =
          `${selectedPlayer.name} ضد ${selectedAi.name} • ${selectedPitch.name} (تحدي كامل 5 ركلات)`;
      }

      function buildPickers() {
        const pWrap = document.getElementById('playerPick');
        const aWrap = document.getElementById('aiPick');
        const gWrap = document.getElementById('pitchPick');
        pWrap.innerHTML = '';
        aWrap.innerHTML = '';
        gWrap.innerHTML = '';

        CHARACTERS.forEach((ch) => {
          const pb = document.createElement('button');
          pb.type = 'button';
          pb.className = 'pick' + (ch.id === selectedPlayer.id ? ' active' : '');
          pb.innerHTML = `<strong>${ch.name}</strong><br><small>قوة ${ch.power}</small>`;
          pb.onclick = () => { selectedPlayer = ch; buildPickers(); updateSummary(); };
          pWrap.appendChild(pb);

          const ab = document.createElement('button');
          ab.type = 'button';
          ab.className = 'pick' + (ch.id === selectedAi.id ? ' active' : '');
          ab.innerHTML = `<strong>${ch.name}</strong><br><small>قوة ${ch.power}</small>`;
          ab.onclick = () => { selectedAi = ch; buildPickers(); updateSummary(); };
          aWrap.appendChild(ab);
        });

        PITCHES.forEach((pt) => {
          const gb = document.createElement('button');
          gb.type = 'button';
          gb.className = 'pick' + (pt.id === selectedPitch.id ? ' active' : '');
          gb.textContent = pt.name;
          gb.onclick = () => { selectedPitch = pt; buildPickers(); updateSummary(); };
          gWrap.appendChild(gb);
        });
      }

      function clearTurnTimer() {
        if (turnTimer) {
          clearTimeout(turnTimer);
          turnTimer = null;
        }
      }

      function startMatch() {
        clearTurnTimer();
        inputLocked = false;
        state.phase = 'player_shoot';
        state.round = 1;
        state.playerScore = 0;
        state.aiScore = 0;
        resetPositions();
        updateHud();
        menuOverlay.classList.add('hidden');
        gameoverOverlay.classList.add('hidden');
        showBanner('انطلقت ركلات الترجيح!', 1200);
      }

      function launchShot(shooter, targetX, targetY) {
        if (state.ball.flying || inputLocked) return;
        inputLocked = true;
        playBeep(shooter === 'player' ? 520 : 340, 0.14);

        const w = window.innerWidth;
        const h = window.innerHeight;
        const goalLeft = w * 0.24;
        const goalRight = w * 0.76;
        const goalTop = h * 0.21;
        const goalBottom = h * 0.39;

        const clampedX = Math.max(w * 0.14, Math.min(w * 0.86, targetX));
        const clampedY = Math.max(goalTop - 16, Math.min(goalBottom + 16, targetY));

        const inGoal = clampedX >= goalLeft && clampedX <= goalRight && clampedY >= goalTop && clampedY <= goalBottom;
        const keeperDiveDir = (Math.random() < 0.5 ? -1 : 1);
        const keeperReach = w * 0.14;
        const keeperFinalX = w * 0.5 + keeperDiveDir * keeperReach;

        const saved = inGoal && Math.abs(clampedX - keeperFinalX) < w * 0.085 && Math.random() < 0.42;
        const scored = inGoal && !saved;

        state.ball.flying = true;
        state.ball.t = 0;
        state.ball.targetX = clampedX;
        state.ball.targetY = clampedY;
        state.ball.scored = scored;
        state.keeper.diveX = keeperDiveDir * keeperReach;
        state.keeper.tilt = keeperDiveDir * 0.55;

        turnTimer = setTimeout(() => {
          state.ball.flying = false;
          if (scored) {
            state.shake = 10;
            playBeep(740, 0.22);
            if (shooter === 'player') state.playerScore++;
            else state.aiScore++;
            showBanner(shooter === 'player' ? 'قووول! في التسعين يا خو!' : 'هدف للخصم!', 1300);
          } else if (saved) {
            playBeep(240, 0.18);
            showBanner('تصدّي خرافي من الحارس!', 1300);
          } else {
            playBeep(180, 0.2);
            showBanner('ضاعت الكرة خارج المرمى!', 1300);
          }
          updateHud();
          advanceTurn(shooter);
        }, 780);
      }

      function advanceTurn(lastShooter) {
        clearTurnTimer();
        turnTimer = setTimeout(() => {
          resetPositions();

          if (lastShooter === 'player') {
            state.phase = 'ai_shoot';
            updateHud('دور الخصم: يسدد الآن...');
            inputLocked = false;
            runAiShot();
            return;
          }

          const finishedRegulation = state.round >= state.maxRounds;
          const tied = state.playerScore === state.aiScore;

          if (finishedRegulation && !tied) {
            state.phase = 'gameover';
            finishMatch();
            return;
          }

          state.round++;
          state.phase = finishedRegulation ? 'sudden_death' : 'player_shoot';
          updateHud();
          inputLocked = false;
        }, 1350);
      }

      function runAiShot() {
        clearTurnTimer();
        turnTimer = setTimeout(() => {
          if (state.phase !== 'ai_shoot') return;
          const w = window.innerWidth;
          const h = window.innerHeight;
          const tx = w * (0.3 + Math.random() * 0.4);
          const ty = h * (0.25 + Math.random() * 0.11);
          launchShot('ai', tx, ty);
        }, 700);
      }

      function finishMatch() {
        if (state.playerScore > state.best) {
          state.best = state.playerScore;
          localStorage.setItem('hawma_best', String(state.best));
        }
        const won = state.playerScore > state.aiScore;
        document.getElementById('resultTitle').textContent = won ? 'مبروك! ربحت التحدي 🏆' : 'هاردلك! حظ أوفر';
        document.getElementById('resultScore').textContent = `النتيجة: أنت ${state.playerScore} - ${state.aiScore} الخصم`;
        updateHud('انتهت المباراة');
        gameoverOverlay.classList.remove('hidden');
      }

      function drawCharacter(chId, x, y, w, h, opts = {}) {
        const { diveX = 0, tilt = 0, flip = false } = opts;
        ctx.save();
        ctx.translate(x + diveX, y);

        ctx.fillStyle = 'rgba(0, 0, 0, 0.35)';
        ctx.beginPath();
        ctx.ellipse(0, h * 0.48, w * 0.3, h * 0.07, 0, 0, Math.PI * 2);
        ctx.fill();

        if (flip) ctx.scale(-1, 1);
        ctx.rotate(tilt);

        const img = sprites[chId];
        if (img && img.complete && img.naturalWidth > 0) {
          ctx.drawImage(img, -w / 2, -h / 2, w, h);
        } else {
          const ch = CHARACTERS.find((c) => c.id === chId) || CHARACTERS[0];
          const grad = ctx.createLinearGradient(0, -h / 2, 0, h / 2);
          grad.addColorStop(0, ch.color);
          grad.addColorStop(1, '#0f172a');
          ctx.fillStyle = grad;
          ctx.beginPath();
          ctx.roundRect(-w * 0.24, -h * 0.36, w * 0.48, h * 0.78, 18);
          ctx.fill();
        }
        ctx.restore();
      }

      function render() {
        const w = window.innerWidth;
        const h = window.innerHeight;

        ctx.save();
        if (state.shake > 0) {
          ctx.translate((Math.random() - 0.5) * state.shake, (Math.random() - 0.5) * state.shake);
          state.shake = Math.max(0, state.shake - 0.8);
        }

        // السماء والملعب
        const sky = ctx.createLinearGradient(0, 0, 0, h * 0.45);
        sky.addColorStop(0, selectedPitch.skyTop);
        sky.addColorStop(1, selectedPitch.skyBot);
        ctx.fillStyle = sky;
        ctx.fillRect(0, 0, w, h * 0.45);

        const pitch = ctx.createLinearGradient(0, h * 0.45, 0, h);
        pitch.addColorStop(0, selectedPitch.ground);
        pitch.addColorStop(1, '#1e293b');
        ctx.fillStyle = pitch;
        ctx.fillRect(0, h * 0.45, w, h * 0.55);

        // المرمى
        const gx = w * 0.24;
        const gy = h * 0.21;
        const gw = w * 0.52;
        const gh = h * 0.18;
        ctx.fillStyle = 'rgba(255, 255, 255, 0.12)';
        ctx.fillRect(gx, gy, gw, gh);
        ctx.strokeStyle = '#f8fafc';
        ctx.lineWidth = 5;
        ctx.strokeRect(gx, gy, gw, gh);

        // الحارس
        const keeperSprite = state.phase === 'ai_shoot' ? selectedPlayer.id : selectedAi.id;
        drawCharacter(keeperSprite, state.keeper.x, state.keeper.y, Math.min(w * 0.24, 130), Math.min(h * 0.24, 185), {
          diveX: state.keeper.diveX,
          tilt: state.keeper.tilt
        });

        // اللاعب المسدد
        const shooterSprite = state.phase === 'ai_shoot' ? selectedAi.id : selectedPlayer.id;
        drawCharacter(shooterSprite, w * 0.5, h * 0.84, Math.min(w * 0.26, 145), Math.min(h * 0.25, 195), {
          tilt: state.ball.flying ? -0.14 : 0
        });

        // الكرة
        let bx = state.ball.x;
        let by = state.ball.y;
        let br = 15;
        if (state.ball.flying) {
          state.ball.t = Math.min(1, state.ball.t + 0.032);
          const t = state.ball.t;
          bx = w * 0.5 + (state.ball.targetX - w * 0.5) * t;
          by = h * 0.78 + (state.ball.targetY - h * 0.78) * t - Math.sin(t * Math.PI) * 34;
          br = 15 * (1 - t * 0.35);
        }

        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        ctx.arc(bx, by, br, 0, Math.PI * 2);
        ctx.fill();
        ctx.strokeStyle = '#0f172a';
        ctx.lineWidth = 2;
        ctx.stroke();

        // خط السحب للتسديد
        if (state.drag.active && state.phase !== 'ai_shoot' && !inputLocked) {
          ctx.strokeStyle = '#34d399';
          ctx.lineWidth = 3;
          ctx.setLineDash([6, 6]);
          ctx.beginPath();
          ctx.moveTo(w * 0.5, h * 0.78);
          ctx.lineTo(state.drag.curX, state.drag.curY);
          ctx.stroke();
          ctx.setLineDash([]);
        }

        ctx.restore();
        rafId = requestAnimationFrame(render);
      }

      // أحداث اللمس للتسديد
      canvas.addEventListener('pointerdown', (e) => {
        if (inputLocked || state.phase === 'ai_shoot' || state.ball.flying) return;
        state.drag.active = true;
        state.drag.startX = e.clientX;
        state.drag.startY = e.clientY;
        state.drag.curX = e.clientX;
        state.drag.curY = e.clientY;
      });

      canvas.addEventListener('pointermove', (e) => {
        if (!state.drag.active) return;
        state.drag.curX = e.clientX;
        state.drag.curY = e.clientY;
      });

      window.addEventListener('pointerup', (e) => {
        if (!state.drag.active) return;
        state.drag.active = false;
        if (inputLocked || state.phase === 'ai_shoot' || state.ball.flying) return;
        const dx = e.clientX - state.drag.startX;
        const dy = e.clientY - state.drag.startY;
        if (Math.hypot(dx, dy) < 18) return;
        const targetX = window.innerWidth * 0.5 + dx * 1.4;
        const targetY = window.innerHeight * 0.3 + dy * 0.45;
        launchShot('player', targetX, targetY);
      });

      // أزرار التحكم
      document.getElementById('startBtn').onclick = startMatch;
      document.getElementById('rematchBtn').onclick = startMatch;
      document.getElementById('homeBtn').onclick = () => {
        clearTurnTimer();
        gameoverOverlay.classList.add('hidden');
        menuOverlay.classList.remove('hidden');
      };
      document.getElementById('backMenuBtn').onclick = () => {
        clearTurnTimer();
        gameoverOverlay.classList.add('hidden');
        menuOverlay.classList.remove('hidden');
      };
      document.getElementById('soundBtn').onclick = (e) => {
        soundOn = !soundOn;
        e.currentTarget.textContent = soundOn ? '🔊' : '🔇';
      };
      document.getElementById('fsBtn').onclick = async () => {
        const el = document.documentElement;
        try {
          if (!document.fullscreenElement && el.requestFullscreen) {
            await el.requestFullscreen();
          } else if (document.fullscreenElement && document.exitFullscreen) {
            await document.exitFullscreen();
          } else {
            document.body.classList.toggle('is-pseudo-fullscreen');
          }
        } catch {
          document.body.classList.toggle('is-pseudo-fullscreen');
        }
      };

      window.addEventListener('resize', resize);
      buildPickers();
      updateSummary();
      updateHud();
      resize();
      rafId = requestAnimationFrame(render);
    })();
  </script>
</body>
</html>

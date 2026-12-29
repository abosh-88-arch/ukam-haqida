<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Qorbobo: 7 Sirli Sovg‘a</title>
  <style>
    :root {
      --bg: #07111f;
      --card: rgba(15, 23, 42, 0.92);
      --border: rgba(148, 163, 184, 0.25);
      --accent: #38bdf8;
      --gold: #fbbf24;
      --ok: #22c55e;
      --danger: #ef4444;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at top, #1d4ed8 0%, var(--bg) 68%);
      color: #f8fafc;
      min-height: 100vh;
      padding: 16px;
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }
    .app {
      width: 100%;
      max-width: 760px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 18px;
      box-shadow: 0 24px 60px rgba(0,0,0,0.45);
    }
    .top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }
    h1 { margin: 0; font-size: 20px; }
    .hud { display: flex; gap: 8px; flex-wrap: wrap; font-size: 13px; }
    .pill {
      background: #1e293b;
      border: 1px solid #334155;
      padding: 6px 10px;
      border-radius: 999px;
    }
    .nav {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      margin-bottom: 14px;
    }
    .nav button {
      background: #1e293b;
      color: #e2e8f0;
      border: 1px solid #334155;
      border-radius: 10px;
      padding: 9px 8px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }
    .nav button.active {
      background: #0284c7;
      border-color: var(--accent);
      color: #fff;
    }
    .panel {
      background: #0b1526;
      border: 1px solid #1e293b;
      border-radius: 14px;
      padding: 14px;
    }
    .hidden { display: none; }
    canvas {
      display: block;
      width: 100%;
      border-radius: 12px;
      border: 1px solid #334155;
      background: linear-gradient(#09192e, #153657);
    }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
    @media (max-width: 640px) {
      .nav { grid-template-columns: repeat(2, 1fr); }
      .grid-2 { grid-template-columns: 1fr; }
    }
    .gifts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(92px, 1fr));
      gap: 10px;
      margin-top: 10px;
    }
    .gift-box {
      background: #1e293b;
      border: 1px dashed #64748b;
      border-radius: 12px;
      padding: 12px 8px;
      text-align: center;
      cursor: pointer;
      transition: transform 0.15s ease;
    }
    .gift-box:hover { transform: translateY(-2px); border-color: var(--gold); }
    .gift-box.opened { border-style: solid; border-color: var(--ok); background: #0f2922; }
    .btn {
      background: #0284c7;
      color: #fff;
      border: none;
      border-radius: 10px;
      padding: 9px 12px;
      font-weight: 600;
      cursor: pointer;
    }
    .btn.secondary { background: #334155; }
    .btn.gold { background: #d97706; }
    .controls { display: flex; gap: 8px; margin-top: 10px; flex-wrap: wrap; }
    .controls .btn { flex: 1; min-width: 72px; }
    label { display: block; font-size: 13px; color: #cbd5e1; margin-top: 8px; }
    input, select, textarea {
      width: 100%;
      margin-top: 4px;
      padding: 9px 10px;
      border-radius: 9px;
      border: 1px solid #475569;
      background: #1e293b;
      color: #fff;
      font-size: 14px;
    }
    .msg { margin-top: 10px; min-height: 22px; color: #7dd3fc; font-size: 14px; }
    .snowman-preview {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle, #1e3a5f, #091322);
      border-radius: 12px;
      padding: 18px;
      min-height: 240px;
      border: 1px solid #334155;
      user-select: none;
    }
  </style>
</head>
<body>
  <div class="app" id="qorboboGameRoot">
    <div class="top">
      <h1>🎅 Qorbobo: 7 Sirli Sovg‘a</h1>
      <div class="hud">
        <span class="pill" id="hudGifts">Sovg‘alar: 0/7</span>
        <span class="pill" id="hudScore">Ball: 0</span>
        <span class="pill" id="hudSound">🔊 Ovoz: Yoniq</span>
        <button class="btn secondary" id="toggleSoundBtn" type="button">Ovoz</button>
      </div>
    </div>

    <div class="nav">
      <button class="active" data-tab="gifts">🎁 7 Sovg‘a</button>
      <button data-tab="build">⛄ Qorbobo yasash</button>
      <button data-tab="skate">⛸️ Muzda toyinish</button>
      <button data-tab="fish">🎣 Baliq ovlash</button>
    </div>

    <!-- 1. 7 ta sirli sovg'a + forma saqlash -->
    <div class="panel" id="tab-gifts">
      <p style="margin:0;color:#cbd5e1;font-size:14px;">
        7 ta sirli qutini oching va Qorbobo formasini saqlang (sahifa yangilansa ham saqlanadi).
      </p>
      <div class="gifts-grid" id="giftsGrid"></div>
      <div class="msg" id="giftMsg"></div>

      <form id="wishForm" style="margin-top:14px;border-top:1px solid #1e293b;padding-top:12px;">
        <div class="grid-2">
          <div>
            <label for="playerName">Ismingiz</label>
            <input id="playerName" name="name" placeholder="Masalan: Aziz" required />
          </div>
          <div>
            <label for="playerCity">Shahar / Hudud</label>
            <input id="playerCity" name="city" placeholder="Masalan: Samarqand" />
          </div>
        </div>
        <label for="playerWish">Tilak yoki sovg‘a eslatmasi</label>
        <textarea id="playerWish" name="wish" rows="2" placeholder="Qorboboga tilagingiz..."></textarea>
        <div class="controls">
          <button class="btn" type="submit">Formani saqlash</button>
          <button class="btn secondary" type="button" id="resetSaveBtn">Progressni tozalash</button>
        </div>
        <div class="msg" id="formStatus"></div>
      </form>
    </div>

    <!-- 2. Qorbobo yasash -->
    <div class="panel hidden" id="tab-build">
      <div class="grid-2">
        <div>
          <label for="hatSelect">Shlyapa</label>
          <select id="hatSelect">
            <option value="🎩">Silindr</option>
            <option value="🎅">Qorbobo qalpog‘i</option>
            <option value="👑">Tijorat toji</option>
          </select>

          <label for="scarfSelect">Sharf rangi</label>
          <select id="scarfSelect">
            <option value="#ef4444">Qizil</option>
            <option value="#38bdf8">Moviy</option>
            <option value="#22c55e">Yashil</option>
            <option value="#f59e0b">Tilla</option>
          </select>

          <label for="moodSelect">Kayfiyat / Burun</label>
          <select id="moodSelect">
            <option value="🥕">Sabzi (quvnoq)</option>
            <option value="❄️">Qor kristali</option>
            <option value="⭐">Yulduzcha</option>
          </select>

          <div class="controls">
            <button class="btn gold" type="button" id="saveSnowmanBtn">Qorboboni saqlash (+15 ball)</button>
          </div>
          <div class="msg" id="buildMsg"></div>
        </div>

        <div class="snowman-preview" id="snowmanPreview">
          <div id="smHat" style="font-size:46px;line-height:1;">🎩</div>
          <div style="width:76px;height:76px;background:#f8fafc;border-radius:50%;display:flex;align-items:center;justify-content:center;color:#0f172a;font-size:20px;margin-top:-6px;box-shadow:inset -6px -6px 12px #cbd5e1;">
            •• <span id="smNose">🥕</span>
          </div>
          <div id="smScarf" style="width:92px;height:14px;background:#ef4444;border-radius:999px;margin-top:-4px;z-index:2;"></div>
          <div style="width:118px;height:112px;background:#f8fafc;border-radius:50%;margin-top:-6px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;color:#0f172a;font-size:22px;box-shadow:inset -8px -8px 16px #cbd5e1;">
            <span>•</span><span>•</span>
          </div>
        </div>
      </div>
    </div>

    <!-- 3. Muzda toyinish (fizik harakat + inersiya) -->
    <div class="panel hidden" id="tab-skate">
      <p style="margin:0 0 8px;color:#cbd5e1;font-size:14px;">
        Muzda sirpanish fizikasi (WASD / Strelkalar): <b>yulduz (⭐)</b> yig‘ing, <b>muz (🧊)</b>dan qoching.
      </p>
      <canvas id="skateCanvas" width="700" height="320"></canvas>
      <div class="controls">
        <button class="btn secondary" data-dir="up">⬆️</button>
        <button class="btn secondary" data-dir="left">⬅️</button>
        <button class="btn secondary" data-dir="down">⬇️</button>
        <button class="btn secondary" data-dir="right">➡️</button>
      </div>
      <div class="msg" id="skateMsg"></div>
    </div>

    <!-- 4. Baliq ovlash -->
    <div class="panel hidden" id="tab-fish">
      <p style="margin:0 0 8px;color:#cbd5e1;font-size:14px;">
        Qarmoqni tushiring va ko‘rsatkich yashil/oltin zonaga kelganda <b>“Tortish!”</b> (yoki Space) bosing.
      </p>
      <canvas id="fishCanvas" width="700" height="240"></canvas>
      <div class="controls">
        <button class="btn" id="castBtn" type="button">Qarmoq tashlash</button>
        <button class="btn gold" id="reelBtn" type="button">Tortish! (Space)</button>
      </div>
      <div class="msg" id="fishMsg"></div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "qorbobo_7_gifts_save_v1";
    const GIFT_REWARDS = [
      "Sehrli chana", "Issiq sharf", "Qor globusi", "Oltin qo‘ng‘iroq",
      "Shokolad qutisi", "Yulduzli xarita", "Qorbobo kaliti"
    ];

    const defaultState = {
      name: "", city: "", wish: "",
      openedGifts: [false,false,false,false,false,false,false],
      score: 0,
      snowman: { hat: "🎩", scarf: "#ef4444", nose: "🥕", saved: false },
      soundOn: true
    };

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? { ...defaultState, ...JSON.parse(raw), snowman: { ...defaultState.snowman, ...(JSON.parse(raw).snowman || {}) } } : structuredClone(defaultState);
      } catch {
        return structuredClone(defaultState);
      }
    }

    let state = loadState();
    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      renderHud();
    }

    // --- OVOZ (Web Audio API) ---
    let audioCtx = null;
    function playTone(freq = 520, duration = 0.12, type = "sine") {
      if (!state.soundOn) return;
      audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = type;
      osc.frequency.value = freq;
      gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
      osc.connect(gain).connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + duration);
    }

    document.getElementById("toggleSoundBtn").onclick = () => {
      state.soundOn = !state.soundOn;
      saveState();
      playTone(state.soundOn ? 660 : 280, 0.1);
    };

    function renderHud() {
      const count = state.openedGifts.filter(Boolean).length;
      document.getElementById("hudGifts").textContent = `Sovg‘alar: ${count}/7`;
      document.getElementById("hudScore").textContent = `Ball: ${state.score}`;
      document.getElementById("hudSound").textContent = state.soundOn ? "🔊 Ovoz: Yoniq" : "🔇 Ovoz: O‘chiq";
    }

    // --- TABLAR ---
    let activeTab = "gifts";
    document.querySelectorAll(".nav button").forEach(btn => {
      btn.onclick = () => {
        activeTab = btn.dataset.tab;
        document.querySelectorAll(".nav button").forEach(b => b.classList.toggle("active", b === btn));
        ["gifts", "build", "skate", "fish"].forEach(t => {
          document.getElementById(`tab-${t}`).classList.toggle("hidden", t !== activeTab);
        });
        playTone(480, 0.07);
      };
    });

    // --- 1. 7 TA SIRLI SOVG'A + FORMA ---
    const giftsGrid = document.getElementById("giftsGrid");
    function renderGifts() {
      giftsGrid.innerHTML = "";
      state.openedGifts.forEach((opened, i) => {
        const box = document.createElement("div");
        box.className = "gift-box" + (opened ? " opened" : "");
        box.innerHTML = `<div style="font-size:28px;">${opened ? "✨" : "🎁"}</div>
          <div style="font-size:12px;margin-top:4px;">${opened ? GIFT_REWARDS[i] : `Sovg‘a #${i+1}`}</div>`;
        box.onclick = () => {
          if (!state.openedGifts[i]) {
            state.openedGifts[i] = true;
            state.score += 15;
            saveState();
            playTone(784, 0.18, "triangle");
            document.getElementById("giftMsg").textContent = `Ochildi: ${GIFT_REWARDS[i]} (+15 ball)`;
          } else {
            document.getElementById("giftMsg").textContent = `Allaqachon ochilgan: ${GIFT_REWARDS[i]}`;
          }
          renderGifts();
        };
        giftsGrid.appendChild(box);
      });
    }

    const nameInput = document.getElementById("playerName");
    const cityInput = document.getElementById("playerCity");
    const wishInput = document.getElementById("playerWish");
    nameInput.value = state.name;
    cityInput.value = state.city;
    wishInput.value = state.wish;

    document.getElementById("wishForm").onsubmit = (e) => {
      e.preventDefault();
      state.name = nameInput.value.trim();
      state.city = cityInput.value.trim();
      state.wish = wishInput.value.trim();
      saveState();
      playTone(620, 0.14);
      document.getElementById("formStatus").textContent = `Saqlandi: ${state.name} (${state.city || "Hudud ko‘rsatilmagan"})`;
    };

    document.getElementById("resetSaveBtn").onclick = () => {
      state = structuredClone(defaultState);
      nameInput.value = ""; cityInput.value = ""; wishInput.value = "";
      syncSnowmanUI();
      saveState();
      renderGifts();
      document.getElementById("formStatus").textContent = "Saqlangan ma’lumotlar tozalandi.";
    };

    // --- 2. QORBOBO YASASH ---
    const hatSelect = document.getElementById("hatSelect");
    const scarfSelect = document.getElementById("scarfSelect");
    const moodSelect = document.getElementById("moodSelect");

    function syncSnowmanUI() {
      hatSelect.value = state.snowman.hat;
      scarfSelect.value = state.snowman.scarf;
      moodSelect.value = state.snowman.nose;
      document.getElementById("smHat").textContent = state.snowman.hat;
      document.getElementById("smScarf").style.background = state.snowman.scarf;
      document.getElementById("smNose").textContent = state.snowman.nose;
    }
    [hatSelect, scarfSelect, moodSelect].forEach(el => {
      el.onchange = () => {
        state.snowman.hat = hatSelect.value;
        state.snowman.scarf = scarfSelect.value;
        state.snowman.nose = moodSelect.value;
        syncSnowmanUI();
        saveState();
        playTone(540, 0.08);
      };
    });
    document.getElementById("saveSnowmanBtn").onclick = () => {
      if (!state.snowman.saved) {
        state.snowman.saved = true;
        state.score += 15;
      }
      saveState();
      playTone(880, 0.16, "triangle");
      document.getElementById("buildMsg").textContent = "Qorbobo shakli saqlandi!";
    };

    // --- 3. MUZDA TOYINISH (FIZIK HARAKAT + INERSIYA) ---
    const sCanvas = document.getElementById("skateCanvas");
    const sCtx = sCanvas.getContext("2d");
    const skater = { x: 350, y: 160, vx: 0, vy: 0, r: 18 };
    const keys = {};
    let star = { x: 540, y: 90 };
    let iceRock = { x: 180, y: 220, vx: 2.2, vy: 1.6 };

    document.addEventListener("keydown", e => {
      keys[e.key.toLowerCase()] = true;
      if (activeTab === "fish" && e.code === "Space") {
        e.preventDefault();
        reelFish();
      }
    });
    document.addEventListener("keyup", e => { keys[e.key.toLowerCase()] = false; });

    document.querySelectorAll("[data-dir]").forEach(btn => {
      const d = btn.dataset.dir;
      const map = { up: "arrowup", down: "arrowdown", left: "arrowleft", right: "arrowright" };
      btn.onpointerdown = () => keys[map[d]] = true;
      btn.onpointerup = btn.onpointerleave = () => keys[map[d]] = false;
    });

    function tickSkate() {
      if (activeTab === "skate") {
        const accel = 0.45;
        if (keys["arrowleft"] || keys["a"]) skater.vx -= accel;
        if (keys["arrowright"] || keys["d"]) skater.vx += accel;
        if (keys["arrowup"] || keys["w"]) skater.vy -= accel;
        if (keys["arrowdown"] || keys["s"]) skater.vy += accel;

        // Muzdagi kam ishqalanish (sirpanish)
        skater.vx *= 0.975;
        skater.vy *= 0.975;
        skater.x += skater.vx;
        skater.y += skater.vy;

        if (skater.x < skater.r) { skater.x = skater.r; skater.vx *= -0.6; }
        if (skater.x > sCanvas.width - skater.r) { skater.x = sCanvas.width - skater.r; skater.vx *= -0.6; }
        if (skater.y < skater.r) { skater.y = skater.r; skater.vy *= -0.6; }
        if (skater.y > sCanvas.height - skater.r) { skater.y = sCanvas.height - skater.r; skater.vy *= -0.6; }

        iceRock.x += iceRock.vx;
        iceRock.y += iceRock.vy;
        if (iceRock.x < 24 || iceRock.x > sCanvas.width - 24) iceRock.vx *= -1;
        if (iceRock.y < 24 || iceRock.y > sCanvas.height - 24) iceRock.vy *= -1;

        sCtx.clearRect(0, 0, sCanvas.width, sCanvas.height);
        sCtx.font = "28px serif";
        sCtx.fillText("⭐", star.x - 14, star.y + 10);
        sCtx.fillText("🧊", iceRock.x - 14, iceRock.y + 10);
        sCtx.font = "34px serif";
        sCtx.fillText("🎅", skater.x - 17, skater.y + 12);

        if (Math.hypot(skater.x - star.x, skater.y - star.y) < 32) {
          state.score += 10;
          saveState();
          playTone(740, 0.12);
          star = { x: 60 + Math.random() * (sCanvas.width - 120), y: 50 + Math.random() * (sCanvas.height - 100) };
          document.getElementById("skateMsg").textContent = "Yulduz ushlandi! +10 ball";
        }
        if (Math.hypot(skater.x - iceRock.x, skater.y - iceRock.y) < 30) {
          state.score = Math.max(0, state.score - 5);
          skater.vx *= -1.3; skater.vy *= -1.3;
          saveState();
          playTone(190, 0.16, "sawtooth");
          document.getElementById("skateMsg").textContent = "Muzga urildingiz! -5 ball";
        }
      }
      requestAnimationFrame(tickSkate);
    }

    // --- 4. BALIQ OVLASH ---
    const fCanvas = document.getElementById("fishCanvas");
    const fCtx = fCanvas.getContext("2d");
    let fishing = false;
    let markerX = 80;
    let markerDir = 1;
    const zoneStart = 300, zoneEnd = 410;

    document.getElementById("castBtn").onclick = () => {
      fishing = true;
      markerX = 60;
      playTone(400, 0.1);
      document.getElementById("fishMsg").textContent = "Qarmoq suvda! Oltin zonada torting.";
    };

    function reelFish() {
      if (!fishing) return;
      fishing = false;
      if (markerX >= zoneStart && markerX <= zoneEnd) {
        state.score += 25;
        saveState();
        playTone(920, 0.2, "triangle");
        document.getElementById("fishMsg").textContent = "Zo‘r! Muzlik baliqlari tutildi (+25 ball)";
      } else {
        playTone(220, 0.15, "sawtooth");
        document.getElementById("fishMsg").textContent = "Qochib ketdi! Yana tashlab ko‘ring.";
      }
    }
    document.getElementById("reelBtn").onclick = reelFish;

    function tickFish() {
      if (activeTab === "fish") {
        fCtx.clearRect(0, 0, fCanvas.width, fCanvas.height);
        fCtx.fillStyle = "#e2e8f0";
        fCtx.fillRect(0, 0, fCanvas.width, 56);
        fCtx.fillStyle = "#0ea5e9";
        fCtx.fillRect(0, 56, fCanvas.width, fCanvas.height - 56);

        // Shkala
        fCtx.fillStyle = "#1e293b";
        fCtx.fillRect(50, 125, 600, 26);
        fCtx.fillStyle = "#fbbf24";
        fCtx.fillRect(zoneStart, 125, zoneEnd - zoneStart, 26);

        if (fishing) {
          markerX += markerDir * 5.5;
          if (markerX > 640 || markerX < 60) markerDir *= -1;
        }
        fCtx.fillStyle = "#ef4444";
        fCtx.fillRect(markerX - 6, 118, 12, 40);

        fCtx.font = "30px serif";
        fCtx.fillText("🎣", 330, 44);
        fCtx.fillText("🐟", 150, 210);
        fCtx.fillText("🐠", 520, 205);
      }
      requestAnimationFrame(tickFish);
    }

    renderGifts();
    syncSnowmanUI();
    renderHud();
    tickSkate();
    tickFish();
  </script>
</body>
</html>

/**
 * Smart Number Guessing Game — Number Mystery Challenge
 * Chinese Remainder Theorem (CRT) Solver, Game Progression, Audio & UI Controller
 */

(function (globalScope) {
  "use strict";

  const DIVISORS = [3, 5, 7];
  const MIN_NUMBER = 1;
  const MAX_NUMBER = 100;
  const STORAGE_KEY = "crt_mystery_progress_v1";
  const SOUND_STORAGE_KEY = "crt_mystery_sound_v1";
  const POINTS_PER_WIN = 100;

  /* =========================================================================
   * CORE CRT MATHEMATICAL ENGINE (Preserved & Verified)
   * ========================================================================= */

  /**
   * Compute greatest common divisor using Euclidean algorithm.
   */
  function gcd(a, b) {
    let x = Math.abs(a);
    let y = Math.abs(b);
    while (y !== 0) {
      const temp = y;
      y = x % y;
      x = temp;
    }
    return x;
  }

  /**
   * Extended Euclidean Algorithm: returns { g, x, y } such that a*x + b*y = g = gcd(a, b).
   */
  function extendedGcd(a, b) {
    if (b === 0) {
      return { g: a, x: 1, y: 0 };
    }
    const next = extendedGcd(b, a % b);
    return {
      g: next.g,
      x: next.y,
      y: next.x - Math.floor(a / b) * next.y,
    };
  }

  /**
   * Compute modular multiplicative inverse of a modulo m.
   * Returns y in [0, m - 1] such that (a * y) % m === 1.
   */
  function modInverse(a, m) {
    const normalizedA = ((a % m) + m) % m;
    const res = extendedGcd(normalizedA, m);
    if (res.g !== 1) {
      throw new Error(`ไม่มีอินเวอร์สการคูณของ ${a} ในมอดุโล ${m}`);
    }
    return ((res.x % m) + m) % m;
  }

  /**
   * Check whether all pairs in divisors are pairwise coprime (gcd === 1).
   */
  function checkPairwiseCoprime(divisors) {
    const pairs = [];
    let allCoprime = true;
    for (let i = 0; i < divisors.length; i += 1) {
      for (let j = i + 1; j < divisors.length; j += 1) {
        const pairGcd = gcd(divisors[i], divisors[j]);
        if (pairGcd !== 1) {
          allCoprime = false;
        }
        pairs.push({
          a: divisors[i],
          b: divisors[j],
          gcd: pairGcd,
        });
      }
    }
    return { isCoprime: allCoprime, pairs };
  }

  /**
   * Validate raw input values for divisors [3, 5, 7].
   */
  function validateRemainders(rawValues, divisors = DIVISORS) {
    const errors = {};
    const parsed = [];

    divisors.forEach((divisor, idx) => {
      const raw = rawValues[idx];
      const str = raw === undefined || raw === null ? "" : String(raw).trim();

      if (str === "") {
        errors[divisor] = `กรุณากรอกเศษจากการหารด้วย ${divisor} (0–${divisor - 1})`;
        return;
      }

      if (!/^-?\d+$/.test(str)) {
        errors[divisor] = `กรุณากรอกจำนวนเต็มเท่านั้น (0–${divisor - 1})`;
        return;
      }

      const num = Number(str);
      if (!Number.isSafeInteger(num) || num < 0 || num >= divisor) {
        errors[divisor] = `เศษของการหารด้วย ${divisor} ต้องอยู่ระหว่าง 0 ถึง ${divisor - 1} (ค่าเศษต้องน้อยกว่าตัวหารเสมอ ระวังสลับกับผลหาร)`;
        return;
      }

      parsed.push(num);
    });

    return {
      valid: Object.keys(errors).length === 0,
      errors,
      remainders: parsed,
    };
  }

  /**
   * Solve the CRT system for divisors [3, 5, 7] and return full step-by-step details.
   */
  function solveCRT(remainders, divisors = DIVISORS) {
    const coprimeCheck = checkPairwiseCoprime(divisors);
    if (!coprimeCheck.isCoprime) {
      throw new Error("ตัวหารไม่ได้เป็นจำนวนเฉพาะสัมพัทธ์กันเป็นคู่");
    }

    const M = divisors.reduce((acc, m) => acc * m, 1);

    const terms = divisors.map((m, idx) => {
      const a = remainders[idx];
      const Mi = M / m;
      const yi = modInverse(Mi, m);
      const product = a * Mi * yi;
      return {
        index: idx + 1,
        a,
        m,
        Mi,
        yi,
        product,
      };
    });

    const totalSum = terms.reduce((sum, t) => sum + t.product, 0);
    const modResult = ((totalSum % M) + M) % M;
    const quotient = Math.floor(totalSum / M);

    // Range 1–100 check (0/105 and 101..104 are outside 1..100)
    const inRange = modResult >= MIN_NUMBER && modResult <= MAX_NUMBER;

    const steps = buildCalculationSteps({
      divisors,
      remainders,
      coprimeCheck,
      M,
      terms,
      totalSum,
      quotient,
      modResult,
      inRange,
    });

    return {
      remainders,
      divisors,
      coprimeCheck,
      M,
      terms,
      totalSum,
      quotient,
      modResult,
      inRange,
      answer: inRange ? modResult : null,
      steps,
    };
  }

  /**
   * Build human-readable Thai step-by-step explanation for CRT calculation.
   */
  function buildCalculationSteps(ctx) {
    const {
      divisors,
      coprimeCheck,
      M,
      terms,
      totalSum,
      quotient,
      modResult,
      inRange,
    } = ctx;

    const pairText = coprimeCheck.pairs
      .map((p) => `gcd(${p.a}, ${p.b}) = ${p.gcd}`)
      .join(", ");

    const congruenceLines = terms
      .map((t) => `x ≡ ${t.a} (mod ${t.m})   [r${t.index} = ${t.a}]`)
      .join("\n");

    const miLines = terms
      .map((t) => `M${t.index} = ${M} ÷ ${t.m} = ${t.Mi}`)
      .join("\n");

    const yiLines = terms
      .map(
        (t) =>
          `${t.Mi} · y${t.index} ≡ 1 (mod ${t.m})  ⇒  ${t.Mi % t.m} · y${t.index} ≡ 1 (mod ${t.m})  ⇒  y${t.index} = ${t.yi}`
      )
      .join("\n");

    const weightedParts = terms.map((t) => `${t.Mi * t.yi}(${t.a})`);
    const productParts = terms.map((t) => `${t.product}`);

    const moduloText =
      modResult === 0
        ? `${totalSum} = (${quotient} × ${M}) + 0  ⇒  x ≡ 0 (mod ${M}) หรือจำนวนเต็มบวกที่น้อยที่สุดคือ ${M}`
        : `${totalSum} = (${quotient} × ${M}) + ${modResult}  ⇒  x = ${totalSum} mod ${M} = ${modResult}`;

    const steps = [
      {
        title: "กำหนดระบบสมการสมภาคจากเศษคำใบ้",
        detail: "นำเศษจากการหารด้วย 3, 5 และ 7 มาเขียนเป็นระบบสมการสมภาค:",
        formula: congruenceLines,
        type: "normal",
      },
      {
        title: "ตรวจสอบความเป็นจำนวนเฉพาะสัมพัทธ์กันเป็นคู่",
        detail: "ตัวหารทั้ง 3 ตัวต้องมี ห.ร.ม. ทุกคู่เท่ากับ 1 เพื่อให้มีคำตอบเดียวในมอดุโล 105:",
        formula: `${pairText}  ✓ ผ่านเงื่อนไข`,
        type: "normal",
      },
      {
        title: "คำนวณค่า M = 3 × 5 × 7 = 105 และค่า Mᵢ",
        detail: `หาค่าโมดูลัสรวม M และตัวคูณย่อย Mᵢ = M ÷ mᵢ ของแต่ละตัวหาร:`,
        formula: `M = ${divisors.join(" × ")} = ${M}\n${miLines}`,
        type: "normal",
      },
      {
        title: "หาอินเวอร์สการคูณมอดุโล (yᵢ) ที่ทำให้ Mᵢ · yᵢ ≡ 1 (mod mᵢ)",
        detail: "คำนวณค่า yᵢ ประจำแต่ละตัวหารเพื่อใช้ในสูตร CRT:",
        formula: yiLines,
        type: "normal",
      },
      {
        title: "แทนค่าในสูตร x = (70r₁ + 21r₂ + 15r₃) mod 105",
        detail: "คูณค่าเศษแต่ละตัวด้วย Mᵢyᵢ (70, 21, 15) แล้วนำมารวมกัน:",
        formula: `S = ${weightedParts.join(" + ")}\nS = ${productParts.join(" + ")} = ${totalSum}`,
        type: "normal",
      },
      {
        title: `หาเศษจากการหารด้วย M = ${M}`,
        detail: "นำผลรวมมาหารเอาเศษด้วย 105 เพื่อหาคำตอบที่แท้จริง:",
        formula: moduloText,
        type: "normal",
      },
    ];

    if (inRange) {
      const verifyText = terms
        .map((t) => `${modResult} ÷ ${t.m} เหลือเศษ ${modResult % t.m}`)
        .join(" | ");
      steps.push({
        title: "ตรวจสอบช่วงคำตอบ (1–100) และการหารย้อนกลับ",
        detail: `คำตอบ ${modResult} อยู่ในช่วง ${MIN_NUMBER}–${MAX_NUMBER} และเมื่อลองหารย้อนกลับได้เศษตรงกับคำใบ้ครบทุกตัว:`,
        formula: `${MIN_NUMBER} ≤ ${modResult} ≤ ${MAX_NUMBER} ✓\n${verifyText}`,
        type: "success",
      });
    } else {
      const displayOut = modResult === 0 ? `0 (หรือ ${M})` : `${modResult}`;
      steps.push({
        title: "ตรวจสอบช่วงคำตอบ (1–100)",
        detail: `ค่าที่คำนวณได้ในมอดุโล ${M} คือ ${displayOut} ซึ่งอยู่นอกช่วง ${MIN_NUMBER}–${MAX_NUMBER} ของเกม`,
        formula:
          modResult === 0
            ? `คำตอบที่เป็นจำนวนนับคือ ${M}, ${M * 2}, ... (เกิน ${MAX_NUMBER})`
            : `${modResult} > ${MAX_NUMBER} (อยู่นอกช่วง 1–100)`,
        type: "warning",
      });
    }

    return steps;
  }

  const coreApi = {
    DIVISORS,
    MIN_NUMBER,
    MAX_NUMBER,
    gcd,
    extendedGcd,
    modInverse,
    checkPairwiseCoprime,
    validateRemainders,
    solveCRT,
  };

  if (typeof module !== "undefined" && module.exports) {
    module.exports = coreApi;
  }

  if (typeof window !== "undefined") {
    window.CRTApp = coreApi;
  }

  if (typeof document === "undefined") {
    return;
  }

  /* =========================================================================
   * WEB AUDIO SOUND ENGINE (Zero external audio dependencies)
   * ========================================================================= */
  class SoundEffects {
    constructor() {
      this.ctx = null;
      try {
        const saved = localStorage.getItem(SOUND_STORAGE_KEY);
        this.enabled = saved === null ? true : saved === "true";
      } catch (_err) {
        this.enabled = true;
      }
    }

    ensureContext() {
      if (!this.enabled) return null;
      const AudioCtx = window.AudioContext || window.webkitAudioContext;
      if (!AudioCtx) return null;
      if (!this.ctx) {
        this.ctx = new AudioCtx();
      }
      if (this.ctx.state === "suspended") {
        this.ctx.resume().catch(() => {});
      }
      return this.ctx;
    }

    playTone(freq, duration, type = "sine", volume = 0.08, delay = 0) {
      const ctx = this.ensureContext();
      if (!ctx) return;

      const now = ctx.currentTime + delay;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();

      osc.type = type;
      osc.frequency.setValueAtTime(freq, now);

      gain.gain.setValueAtTime(0.0001, now);
      gain.gain.exponentialRampToValueAtTime(volume, now + 0.015);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

      osc.connect(gain);
      gain.connect(ctx.destination);

      osc.start(now);
      osc.stop(now + duration + 0.02);
    }

    setEnabled(val) {
      this.enabled = Boolean(val);
      try {
        localStorage.setItem(SOUND_STORAGE_KEY, String(this.enabled));
      } catch (_err) {}
      if (this.enabled) {
        this.playTone(660, 0.1, "triangle", 0.07);
      }
    }

    playClick() {
      this.playTone(520, 0.07, "triangle", 0.06);
    }

    playChip() {
      this.playTone(680, 0.08, "sine", 0.065);
    }

    playStart() {
      this.playTone(440, 0.1, "triangle", 0.07, 0);
      this.playTone(587.33, 0.14, "triangle", 0.075, 0.08);
    }

    playSuccess() {
      this.playTone(523.25, 0.12, "triangle", 0.08, 0);
      this.playTone(659.25, 0.12, "triangle", 0.08, 0.09);
      this.playTone(783.99, 0.14, "triangle", 0.085, 0.18);
      this.playTone(1046.5, 0.28, "sine", 0.09, 0.27);
    }

    playError() {
      this.playTone(230, 0.14, "sawtooth", 0.05, 0);
      this.playTone(180, 0.18, "sawtooth", 0.045, 0.12);
    }
  }

  /* =========================================================================
   * DETECTIVE RANKS, MEDALS & PROGRESS PERSISTENCE
   * ========================================================================= */
  const RANKS = [
    { minMissions: 0, name: "นักสืบฝึกหัด", icon: "🕵️" },
    { minMissions: 1, name: "นักสืบไขปริศนา", icon: "🔍" },
    { minMissions: 3, name: "นักถอดรหัส CRT", icon: "🔐" },
    { minMissions: 5, name: "ยอดนักสืบคณิตศาสตร์", icon: "🧠" },
    { minMissions: 10, name: "ปรมาจารย์แห่งตัวเลข", icon: "👑" },
  ];

  const BADGES = [
    {
      id: "first_case",
      icon: "🥇",
      name: "ภารกิจแรก",
      desc: "ไขปริศนาสำเร็จครั้งแรก",
      check: (p) => p.missions >= 1,
    },
    {
      id: "hat_trick",
      icon: "🎖️",
      name: "นักสืบสามสมัย",
      desc: "ทำภารกิจสำเร็จครบ 3 ครั้ง",
      check: (p) => p.missions >= 3,
    },
    {
      id: "crt_master",
      icon: "🏆",
      name: "ผู้เชี่ยวชาญ CRT",
      desc: "สะสมคะแนนครบ 500 คะแนน",
      check: (p) => p.score >= 500,
    },
    {
      id: "grand_decoder",
      icon: "💎",
      name: "ปรมาจารย์ 1–100",
      desc: "ทำภารกิจสำเร็จครบ 10 ครั้ง",
      check: (p) => p.missions >= 10,
    },
  ];

  function loadProgress() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (!raw) return { score: 0, missions: 0, badges: [] };
      const parsed = JSON.parse(raw);
      return {
        score: Number(parsed.score) || 0,
        missions: Number(parsed.missions) || 0,
        badges: Array.isArray(parsed.badges) ? parsed.badges : [],
      };
    } catch (_err) {
      return { score: 0, missions: 0, badges: [] };
    }
  }

  function saveProgress(progress) {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
    } catch (_err) {}
  }

  function getRankForMissions(missions) {
    let current = RANKS[0];
    let next = RANKS[1] || null;
    for (let i = 0; i < RANKS.length; i += 1) {
      if (missions >= RANKS[i].minMissions) {
        current = RANKS[i];
        next = RANKS[i + 1] || null;
      }
    }
    return { current, next };
  }

  /* =========================================================================
   * CONFETTI CELEBRATION
   * ========================================================================= */
  const confettiCanvas = document.getElementById("confetti-canvas");
  let confettiAnimId = null;

  function launchConfetti() {
    if (!confettiCanvas) return;
    const ctx = confettiCanvas.getContext("2d");
    if (!ctx) return;

    confettiCanvas.width = window.innerWidth;
    confettiCanvas.height = window.innerHeight;

    const colors = ["#38bdf8", "#818cf8", "#c084fc", "#f472b6", "#facc15", "#ffffff"];
    const particles = Array.from({ length: 75 }, () => ({
      x: Math.random() * confettiCanvas.width,
      y: -20 - Math.random() * 140,
      w: 6 + Math.random() * 6,
      h: 4 + Math.random() * 5,
      vx: (Math.random() - 0.5) * 4.5,
      vy: 2.8 + Math.random() * 4.2,
      rot: Math.random() * Math.PI * 2,
      vRot: (Math.random() - 0.5) * 0.2,
      color: colors[Math.floor(Math.random() * colors.length)],
      alpha: 1,
    }));

    if (confettiAnimId) {
      cancelAnimationFrame(confettiAnimId);
    }

    let frame = 0;
    function tick() {
      frame += 1;
      ctx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
      let alive = 0;

      particles.forEach((p) => {
        p.x += p.vx;
        p.y += p.vy;
        p.vy += 0.06;
        p.rot += p.vRot;
        if (frame > 75) {
          p.alpha = Math.max(0, p.alpha - 0.025);
        }

        if (p.alpha > 0 && p.y < confettiCanvas.height + 30) {
          alive += 1;
          ctx.save();
          ctx.globalAlpha = p.alpha;
          ctx.translate(p.x, p.y);
          ctx.rotate(p.rot);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
          ctx.restore();
        }
      });

      if (alive > 0) {
        confettiAnimId = requestAnimationFrame(tick);
      } else {
        ctx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
        confettiAnimId = null;
      }
    }

    confettiAnimId = requestAnimationFrame(tick);
  }

  /* =========================================================================
   * UI CONTROLLER
   * ========================================================================= */
  const sound = new SoundEffects();
  let progress = loadProgress();
  let revealTimerId = null;

  const screens = {
    start: document.getElementById("screen-start"),
    briefing: document.getElementById("screen-briefing"),
    input: document.getElementById("screen-input"),
    result: document.getElementById("screen-result"),
  };

  const stepperNodes = Array.from(document.querySelectorAll(".stepper-node"));
  const stepOrder = ["start", "briefing", "input", "result"];

  // HUD elements
  const hudHomeTrigger = document.getElementById("hud-home-trigger");
  const hudRankIcon = document.getElementById("hud-rank-icon");
  const hudRankName = document.getElementById("hud-rank-name");
  const hudScore = document.getElementById("hud-score");
  const hudMissions = document.getElementById("hud-missions");
  const btnToggleSound = document.getElementById("btn-toggle-sound");
  const iconSoundOn = document.getElementById("icon-sound-on");
  const iconSoundOff = document.getElementById("icon-sound-off");

  // Navigation & Action buttons
  const btnStart = document.getElementById("btn-start");
  const btnHomeGuide = document.getElementById("btn-home-guide");
  const btnBriefingBack = document.getElementById("btn-briefing-back");
  const btnBriefingGuide = document.getElementById("btn-briefing-guide");
  const btnBeginMission = document.getElementById("btn-begin-mission");
  const btnBackBriefing = document.getElementById("btn-back-briefing");
  const btnInputGuide = document.getElementById("btn-input-guide");
  const btnOpenGuide = document.getElementById("btn-open-guide");
  const btnOpenBadges = document.getElementById("btn-open-badges");
  const btnResetInputs = document.getElementById("btn-reset-inputs");
  const btnResetProgress = document.getElementById("btn-reset-progress");
  const btnRecalculate = document.getElementById("btn-recalculate");
  const btnPlayAgain = document.getElementById("btn-play-again");
  const btnToggleCrt = document.getElementById("btn-toggle-crt");
  const crtForm = document.getElementById("crt-form");

  // Clue input elements
  const inputEls = {
    3: document.getElementById("rem-3"),
    5: document.getElementById("rem-5"),
    7: document.getElementById("rem-7"),
  };

  const errEls = {
    3: document.getElementById("err-rem-3"),
    5: document.getElementById("err-rem-5"),
    7: document.getElementById("err-rem-7"),
  };

  const statusEls = {
    3: document.getElementById("status-3"),
    5: document.getElementById("status-5"),
    7: document.getElementById("status-7"),
  };

  const chipButtons = Array.from(document.querySelectorAll(".chip"));
  const progressLabelEl = document.getElementById("progress-label");
  const progressPercentEl = document.getElementById("progress-percent");
  const missionProgressBar = document.getElementById("mission-progress-bar");

  const inputAlert = document.getElementById("input-alert");
  const inputAlertTitle = document.getElementById("input-alert-title");
  const inputAlertMsg = document.getElementById("input-alert-msg");

  // Result elements
  const resultSuccessPanel = document.getElementById("result-success-panel");
  const resultWarningPanel = document.getElementById("result-warning-panel");
  const guessedNumberEl = document.getElementById("guessed-number");
  const rewardBannerEl = document.getElementById("reward-banner");
  const rewardPointsTextEl = document.getElementById("reward-points-text");
  const rewardExtraTextEl = document.getElementById("reward-extra-text");
  const verificationPillsEl = document.getElementById("verification-pills");
  const warningMessageEl = document.getElementById("warning-message");
  const crtKnowledgePanel = document.getElementById("crt-knowledge-panel");
  const liveSubFormulaEl = document.getElementById("live-substitution-formula");
  const mathStepsListEl = document.getElementById("math-steps-list");

  // Modals
  const modalRankIcon = document.getElementById("modal-rank-icon");
  const modalRankName = document.getElementById("modal-rank-name");
  const modalRankNext = document.getElementById("modal-rank-next");
  const badgesGrid = document.getElementById("badges-grid");

  function syncSoundUI() {
    btnToggleSound.classList.toggle("is-sound-on", sound.enabled);
    btnToggleSound.setAttribute("aria-pressed", String(sound.enabled));
    iconSoundOn.hidden = !sound.enabled;
    iconSoundOff.hidden = sound.enabled;
  }

  function syncHudUI() {
    const rankInfo = getRankForMissions(progress.missions);
    hudRankIcon.textContent = rankInfo.current.icon;
    hudRankName.textContent = rankInfo.current.name;
    hudScore.textContent = String(progress.score);
    hudMissions.textContent = String(progress.missions);

    modalRankIcon.textContent = rankInfo.current.icon;
    modalRankName.textContent = rankInfo.current.name;
    if (rankInfo.next) {
      const remaining = rankInfo.next.minMissions - progress.missions;
      modalRankNext.textContent = `ทำภารกิจสำเร็จอีก ${remaining} ครั้งเพื่อเลื่อนเป็น "${rankInfo.next.name}"`;
    } else {
      modalRankNext.textContent = "คุณอยู่ในระดับสูงสุดของทำเนียบนักสืบแล้ว!";
    }

    badgesGrid.innerHTML = "";
    BADGES.forEach((b) => {
      const unlocked = progress.badges.includes(b.id) || b.check(progress);
      const item = document.createElement("div");
      item.className = "badge-item" + (unlocked ? " is-unlocked" : "");

      const medal = document.createElement("div");
      medal.className = "badge-medal";
      medal.textContent = unlocked ? b.icon : "🔒";

      const info = document.createElement("div");
      const name = document.createElement("div");
      name.className = "badge-name";
      name.textContent = b.name;
      const desc = document.createElement("div");
      desc.className = "badge-desc";
      desc.textContent = b.desc;

      info.append(name, desc);
      item.append(medal, info);
      badgesGrid.appendChild(item);
    });
  }

  function showScreen(target) {
    if (revealTimerId) {
      clearInterval(revealTimerId);
      revealTimerId = null;
    }

    Object.entries(screens).forEach(([key, el]) => {
      if (key === target) {
        el.hidden = false;
        el.classList.add("is-active");
      } else {
        el.hidden = true;
        el.classList.remove("is-active");
      }
    });

    const activeIdx = stepOrder.indexOf(target);
    stepperNodes.forEach((node) => {
      const nodeIdx = stepOrder.indexOf(node.dataset.step);
      node.classList.toggle("is-active", nodeIdx === activeIdx);
      node.classList.toggle("is-done", nodeIdx < activeIdx);
    });

    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  function updateClueProgress() {
    let collected = 0;
    DIVISORS.forEach((d) => {
      const valStr = String(inputEls[d].value).trim();
      const isValidSingle =
        /^-?\d+$/.test(valStr) &&
        Number.isSafeInteger(Number(valStr)) &&
        Number(valStr) >= 0 &&
        Number(valStr) < d;

      const card = inputEls[d].closest(".clue-card");
      card.classList.toggle("is-collected", isValidSingle);
      statusEls[d].textContent = isValidSingle ? "✓ เก็บคำใบ้แล้ว" : "รอคำใบ้";

      if (isValidSingle) {
        collected += 1;
      }
    });

    const pct = Math.round((collected / DIVISORS.length) * 100);
    progressLabelEl.innerHTML = `ความคืบหน้าของภารกิจ: เก็บคำใบ้แล้ว <strong>${collected} / ${DIVISORS.length}</strong>`;
    progressPercentEl.textContent = `${pct}%`;
    missionProgressBar.style.width = `${pct}%`;
  }

  function syncChipsForInput(inputId, value) {
    const trimmed = String(value).trim();
    chipButtons.forEach((chip) => {
      if (chip.dataset.target === inputId) {
        chip.classList.toggle(
          "is-selected",
          trimmed !== "" && chip.dataset.val === trimmed
        );
      }
    });
  }

  function clearErrors() {
    inputAlert.hidden = true;
    inputAlertMsg.textContent = "";
    DIVISORS.forEach((d) => {
      errEls[d].textContent = "";
      inputEls[d].closest(".clue-card").classList.remove("has-error");
    });
  }

  function resetInputs() {
    DIVISORS.forEach((d) => {
      inputEls[d].value = "";
      syncChipsForInput(inputEls[d].id, "");
    });
    clearErrors();
    updateClueProgress();
  }

  function displayValidationErrors(errors) {
    clearErrors();
    const errorMessages = [];

    DIVISORS.forEach((d) => {
      if (errors[d]) {
        errEls[d].textContent = errors[d];
        inputEls[d].closest(".clue-card").classList.add("has-error");
        errorMessages.push(errors[d]);
      }
    });

    inputAlertTitle.textContent = "ข้อมูลคำใบ้ไม่ถูกต้อง";
    inputAlertMsg.textContent = errorMessages.join(" • ");
    inputAlert.hidden = false;
  }

  function awardMissionProgress() {
    const oldRank = getRankForMissions(progress.missions).current.name;
    progress.missions += 1;
    progress.score += POINTS_PER_WIN;

    const newlyUnlocked = [];
    BADGES.forEach((b) => {
      if (!progress.badges.includes(b.id) && b.check(progress)) {
        progress.badges.push(b.id);
        newlyUnlocked.push(`${b.icon} ${b.name}`);
      }
    });

    saveProgress(progress);
    syncHudUI();

    const newRank = getRankForMissions(progress.missions).current.name;
    const extras = [];
    if (newRank !== oldRank) {
      extras.push(`เลื่อนขั้นเป็น "${newRank}"!`);
    }
    if (newlyUnlocked.length > 0) {
      extras.push(`ปลดล็อกเหรียญ: ${newlyUnlocked.join(", ")}`);
    }

    rewardPointsTextEl.textContent = `+${POINTS_PER_WIN} คะแนนนักสืบ`;
    rewardExtraTextEl.textContent = extras.length > 0 ? `• ${extras.join(" • ")}` : "";
    rewardBannerEl.hidden = false;
  }

  function renderSteps(solution) {
    const [r1, r2, r3] = solution.remainders;
    liveSubFormulaEl.textContent = `x = (70(${r1}) + 21(${r2}) + 15(${r3})) mod 105 = ${solution.totalSum} mod 105 = ${solution.modResult}`;

    mathStepsListEl.innerHTML = "";
    solution.steps.forEach((step, idx) => {
      const stepEl = document.createElement("div");
      stepEl.className = "math-step";
      if (step.type === "warning") stepEl.classList.add("is-warning-step");
      if (step.type === "success") stepEl.classList.add("is-success-step");

      const idxEl = document.createElement("div");
      idxEl.className = "step-idx";
      idxEl.textContent = String(idx + 1);

      const bodyEl = document.createElement("div");
      bodyEl.className = "step-body";

      const titleEl = document.createElement("h4");
      titleEl.className = "step-title";
      titleEl.textContent = step.title;

      const detailEl = document.createElement("p");
      detailEl.className = "step-detail";
      detailEl.textContent = step.detail;

      bodyEl.append(titleEl, detailEl);

      if (step.formula) {
        const formulaEl = document.createElement("div");
        formulaEl.className = "formula-box";
        formulaEl.textContent = step.formula;
        bodyEl.appendChild(formulaEl);
      }

      stepEl.append(idxEl, bodyEl);
      mathStepsListEl.appendChild(stepEl);
    });
  }

  function setCrtPanelExpanded(expanded) {
    crtKnowledgePanel.hidden = !expanded;
    btnToggleCrt.setAttribute("aria-expanded", String(expanded));
    btnToggleCrt.querySelector("span").textContent = expanded
      ? "📕 ซ่อนวิธีคำนวณ CRT"
      : "📘 ดูวิธีคำนวณ CRT";
  }

  function animateRevealNumber(targetNumber) {
    if (revealTimerId) clearInterval(revealTimerId);
    let ticks = 0;
    const maxTicks = 8;
    guessedNumberEl.textContent = String(Math.floor(Math.random() * 99) + 1);

    revealTimerId = setInterval(() => {
      ticks += 1;
      if (ticks >= maxTicks) {
        clearInterval(revealTimerId);
        revealTimerId = null;
        guessedNumberEl.textContent = String(targetNumber);
      } else {
        guessedNumberEl.textContent = String(Math.floor(Math.random() * 99) + 1);
      }
    }, 45);
  }

  function renderResult(solution) {
    setCrtPanelExpanded(false);
    renderSteps(solution);
    showScreen("result");

    if (solution.inRange) {
      resultSuccessPanel.hidden = false;
      resultWarningPanel.hidden = true;

      animateRevealNumber(solution.answer);
      awardMissionProgress();
      sound.playSuccess();
      launchConfetti();

      verificationPillsEl.innerHTML = "";
      solution.terms.forEach((t) => {
        const pill = document.createElement("span");
        pill.className = "verify-pill";
        const strong = document.createElement("strong");
        strong.textContent = `เศษ ${t.a}`;
        pill.append(
          document.createTextNode(`${solution.answer} ÷ ${t.m} → `),
          strong
        );
        verificationPillsEl.appendChild(pill);
      });
    } else {
      resultSuccessPanel.hidden = true;
      resultWarningPanel.hidden = false;
      rewardBannerEl.hidden = true;
      sound.playError();

      const remSummary = solution.terms
        .map((t) => `หาร ${t.m} เศษ ${t.a}`)
        .join(", ");

      if (solution.modResult === 0) {
        warningMessageEl.textContent = `คำใบ้ของคุณ (${remSummary}) คำนวณในมอดุโล 105 ได้ค่า 0 หรือ 105 ซึ่งอยู่นอกช่วง 1–100 กรุณาตรวจสอบเศษที่กรอกแล้วลองใหม่อีกครั้ง`;
      } else {
        warningMessageEl.textContent = `คำใบ้ของคุณ (${remSummary}) คำนวณได้เป็นเลข ${solution.modResult} (mod 105) ซึ่งเกินช่วง 1–100 กรุณาตรวจสอบเศษที่กรอกแล้วลองใหม่อีกครั้ง`;
      }
    }
  }

  /* =========================================================================
   * MODAL HELPERS & EVENT LISTENERS
   * ========================================================================= */
  function openModal(id) {
    const modal = document.getElementById(id);
    if (!modal) return;
    sound.playClick();
    modal.hidden = false;
  }

  function closeModal(id) {
    const modal = document.getElementById(id);
    if (!modal) return;
    modal.hidden = true;
  }

  document.querySelectorAll("[data-close-modal]").forEach((btn) => {
    btn.addEventListener("click", () => {
      sound.playClick();
      closeModal(btn.dataset.closeModal);
    });
  });

  document.querySelectorAll(".modal-backdrop").forEach((backdrop) => {
    backdrop.addEventListener("click", (e) => {
      if (e.target === backdrop) {
        closeModal(backdrop.id);
      }
    });
  });

  document.addEventListener("keydown", (e) => {
    if (e.key === "Escape") {
      closeModal("modal-guide");
      closeModal("modal-badges");
    }
  });

  btnOpenGuide.addEventListener("click", () => openModal("modal-guide"));
  btnHomeGuide.addEventListener("click", () => openModal("modal-guide"));
  btnBriefingGuide.addEventListener("click", () => openModal("modal-guide"));
  btnInputGuide.addEventListener("click", () => openModal("modal-guide"));

  btnOpenBadges.addEventListener("click", () => openModal("modal-badges"));
  btnOpenBadges.addEventListener("keydown", (e) => {
    if (e.key === "Enter" || e.key === " ") {
      e.preventDefault();
      openModal("modal-badges");
    }
  });

  hudHomeTrigger.addEventListener("click", () => {
    sound.playClick();
    showScreen("start");
  });
  hudHomeTrigger.addEventListener("keydown", (e) => {
    if (e.key === "Enter" || e.key === " ") {
      e.preventDefault();
      sound.playClick();
      showScreen("start");
    }
  });

  btnToggleSound.addEventListener("click", () => {
    sound.setEnabled(!sound.enabled);
    syncSoundUI();
  });

  btnResetProgress.addEventListener("click", () => {
    progress = { score: 0, missions: 0, badges: [] };
    saveProgress(progress);
    syncHudUI();
    sound.playClick();
  });

  btnStart.addEventListener("click", () => {
    sound.playStart();
    showScreen("briefing");
  });

  btnBriefingBack.addEventListener("click", () => {
    sound.playClick();
    showScreen("start");
  });

  btnBeginMission.addEventListener("click", () => {
    sound.playStart();
    clearErrors();
    updateClueProgress();
    showScreen("input");
    inputEls[3].focus();
  });

  btnBackBriefing.addEventListener("click", () => {
    sound.playClick();
    showScreen("briefing");
  });

  btnResetInputs.addEventListener("click", () => {
    sound.playClick();
    resetInputs();
    inputEls[3].focus();
  });

  btnRecalculate.addEventListener("click", () => {
    sound.playClick();
    clearErrors();
    updateClueProgress();
    showScreen("input");
    inputEls[3].focus();
  });

  btnPlayAgain.addEventListener("click", () => {
    sound.playStart();
    resetInputs();
    showScreen("briefing");
  });

  btnToggleCrt.addEventListener("click", () => {
    sound.playClick();
    const isExpanded = btnToggleCrt.getAttribute("aria-expanded") === "true";
    setCrtPanelExpanded(!isExpanded);
  });

  chipButtons.forEach((chip) => {
    chip.addEventListener("click", () => {
      const targetId = chip.dataset.target;
      const val = chip.dataset.val;
      const targetInput = document.getElementById(targetId);
      if (!targetInput) return;

      sound.playChip();
      targetInput.value = val;
      syncChipsForInput(targetId, val);

      const divisor = Number(targetInput.closest(".clue-card").dataset.divisor);
      if (errEls[divisor]) {
        errEls[divisor].textContent = "";
        targetInput.closest(".clue-card").classList.remove("has-error");
      }
      inputAlert.hidden = true;
      updateClueProgress();
    });
  });

  DIVISORS.forEach((d) => {
    const el = inputEls[d];
    el.addEventListener("input", () => {
      syncChipsForInput(el.id, el.value);
      errEls[d].textContent = "";
      el.closest(".clue-card").classList.remove("has-error");
      inputAlert.hidden = true;
      updateClueProgress();
    });
  });

  crtForm.addEventListener("submit", (event) => {
    event.preventDefault();
    const rawValues = DIVISORS.map((d) => inputEls[d].value);
    const validation = validateRemainders(rawValues, DIVISORS);

    if (!validation.valid) {
      sound.playError();
      displayValidationErrors(validation.errors);
      return;
    }

    clearErrors();
    const solution = solveCRT(validation.remainders, DIVISORS);
    renderResult(solution);
  });

  // Initial UI sync
  syncSoundUI();
  syncHudUI();
  updateClueProgress();
})(typeof window !== "undefined" ? window : globalThis);

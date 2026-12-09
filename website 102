/* ============================================================
   arch.ai — interactive lab engine
   Vanilla JS. No dependencies. No build step required.
   ============================================================ */
(function () {
  'use strict';

  /* ----------------------------------------------------------
     Small helpers
     ---------------------------------------------------------- */
  const $ = (sel, root) => (root || document).querySelector(sel);
  const $$ = (sel, root) => Array.from((root || document).querySelectorAll(sel));
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  const clamp = (n, min, max) => Math.min(max, Math.max(min, n));
  const fmt = (n, d) => Number(n).toFixed(d === undefined ? 1 : d);
  const esc = (s) => String(s).replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

  function hashKey(str) {
    let h = 2166136261 >>> 0;
    for (let i = 0; i < str.length; i++) {
      h ^= str.charCodeAt(i);
      h = Math.imul(h, 16777619);
    }
    return (h >>> 0).toString(16).padStart(8, '0');
  }

  function seeded(seed) {
    let s = seed >>> 0;
    return function () {
      s = (Math.imul(s, 1664525) + 1013904223) >>> 0;
      return s / 4294967296;
    };
  }

  /* ----------------------------------------------------------
     Safe storage — works even inside restrictive iframes
     ---------------------------------------------------------- */
  const memoryStore = {};
  const memorySession = {};
  const store = {
    get(k) {
      try { return window.localStorage.getItem(k); } catch (e) { return Object.prototype.hasOwnProperty.call(memoryStore, k) ? memoryStore[k] : null; }
    },
    set(k, v) { try { window.localStorage.setItem(k, v); } catch (e) { memoryStore[k] = v; } },
    del(k) { try { window.localStorage.removeItem(k); } catch (e) { delete memoryStore[k]; } }
  };
  const session = {
    get(k) {
      try { return window.sessionStorage.getItem(k); } catch (e) { return Object.prototype.hasOwnProperty.call(memorySession, k) ? memorySession[k] : null; }
    },
    set(k, v) { try { window.sessionStorage.setItem(k, v); } catch (e) { memorySession[k] = v; } },
    del(k) { try { window.sessionStorage.removeItem(k); } catch (e) { delete memorySession[k]; } }
  };

  const ACCESS_HASH = '4b1c262c'; // hash of "archai::nagan" — change with the helper below.
  const PROGRESS_KEY = 'archai.progress.v1';
  const SOUND_KEY = 'archai.sound.v1';
  const UNLOCK_KEY = 'archai.unlocked.v1';
  // Host helper (also exposed in the console): archaiHash('new-key')
  function normalizeKey(s) { return String(s || '').trim().toLowerCase(); }
  function accessHash(s) { return hashKey('archai::' + normalizeKey(s)); }
  window.archaiHash = accessHash;

  /* ----------------------------------------------------------
     Quiz data
     ---------------------------------------------------------- */
  const QUIZZES = {
    m4: {
      title: 'checkpoint_04 · memory',
      pass: 3,
      questions: [
        {
          q: 'What happens to the data in RAM when the power is turned off?',
          options: ['It is saved to the SSD', 'It is lost', 'It moves into the CPU', 'It becomes permanent'],
          answer: 1,
          why: 'RAM is volatile, which means it needs power to keep its data. Cut the power and the data disappears.'
        },
        {
          q: 'A 7-billion-parameter model stored in FP16 (2 bytes per number) needs about how much memory just for its weights?',
          options: ['7 GB', '14 GB', '28 GB', '700 MB'],
          answer: 1,
          why: '7 billion parameters × 2 bytes = 14 billion bytes, which is about 14 GB. That is why using smaller numbers saves so much memory.'
        },
        {
          q: 'When a model writes text one token at a time, what usually limits its speed?',
          options: ['The speed of the internet connection', 'Memory bandwidth', 'The size of the screen', 'The number of fans'],
          answer: 1,
          why: 'Writing each token usually means reading the model weights from memory. If memory cannot feed the chip fast enough, the chip sits waiting.'
        },
        {
          q: 'Why does a longer conversation need more memory?',
          options: ['The model gains more parameters', 'The KV cache grows with every token', 'The screen resolution increases', 'The model gets a new file'],
          answer: 1,
          why: 'The KV cache is the model’s notes on earlier tokens. The longer the conversation, the more notes it has to keep in memory.'
        }
      ]
    },
    m5: {
      title: 'checkpoint_05 · hardware',
      pass: 3,
      questions: [
        {
          q: 'What is an NPU built to do best?',
          options: ['Editing documents and spreadsheets', 'Repeated matrix math with smaller numbers', 'Rendering 3D games', 'Organising files on a disk'],
          answer: 1,
          why: 'An NPU is packed with simple units that multiply and add numbers in a grid. That is the main type of math inside neural networks.'
        },
        {
          q: 'Which job is the best fit for a CPU?',
          options: ['Multiplying two huge matrices', 'Applying a filter to millions of pixels', 'A task full of unpredictable if/else decisions', 'Running a huge AI model'],
          answer: 2,
          why: 'CPUs are built for following complex instructions and making decisions. They are great at code with lots of if/else branches, but not at doing millions of simple calculations at once.'
        },
        {
          q: 'Why can a GPU outperform a CPU on graphics and dense AI math?',
          options: ['It runs at a higher clock speed per core', 'It has thousands of small cores working in parallel', 'It contains no memory', 'It uses less electricity than any CPU'],
          answer: 1,
          why: 'A GPU has thousands of small cores instead of a few big ones. They all do the same simple operation on different data at the same time.'
        },
        {
          q: 'What does TOPS/W measure?',
          options: ['Total operations per second, ignoring power', 'Performance per watt', 'Temperature per socket', 'Tokens per second per user'],
          answer: 1,
          why: 'TOPS/W means trillions of operations per second divided by watts. It is a measure of how much speed you get for each unit of power.'
        }
      ]
    },
    m6: {
      title: 'checkpoint_06 · how it works',
      pass: 3,
      questions: [
        {
          q: 'What is the first step when a language model reads text?',
          options: ['Backpropagation', 'Tokenization', 'Overclocking', 'Rendering'],
          answer: 1,
          why: 'The text is split into small chunks called tokens, and each token is given a number. The model works with those numbers, not with raw letters.'
        },
        {
          q: 'In a language model, what is an embedding?',
          options: ['A compressed image file', 'A list of numbers that represents a token', 'A type of GPU cooler', 'A database index'],
          answer: 1,
          why: 'An embedding turns a token into a list of numbers. Tokens with similar meanings tend to get similar lists, which helps the model understand language.'
        },
        {
          q: 'What does the attention step do?',
          options: ['Deletes unimportant tokens permanently', 'Lets each token weigh information from the other tokens', 'Increases the clock speed', 'Stores the model on disk'],
          answer: 1,
          why: 'Attention lets every token look at the other tokens and decide how much each one matters. That is how the model keeps track of context.'
        },
        {
          q: 'What actually changes while a model is training?',
          options: ['The input text', 'The model’s weights', 'The GPU’s brand', 'The user interface'],
          answer: 1,
          why: 'Training adjusts the weights and biases a little at a time so the model makes better guesses. The data and the overall design stay the same.'
        }
      ]
    },
    final: {
      title: 'final_exam.exe · modules 04–06',
      pass: 6,
      questions: [
        {
          q: 'Which type of memory is volatile?',
          options: ['ROM', 'RAM', 'SSD', 'Flash storage'],
          answer: 1,
          why: 'RAM loses its data when the power goes off. ROM, SSDs, and flash storage keep their data without power.'
        },
        {
          q: 'What gives an NPU its main efficiency advantage?',
          options: ['A higher clock speed than any CPU', 'Special math units that use smaller numbers', 'Having no memory at all', 'Software tricks alone'],
          answer: 1,
          why: 'An NPU is built from simple math units that handle repeated matrix work with small numbers, so it wastes very little power.'
        },
        {
          q: 'What often limits how fast a large model writes text?',
          options: ['Screen refresh rate', 'Memory bandwidth', 'Keyboard speed', 'Hard-drive spin speed'],
          answer: 1,
          why: 'Each new token usually requires reading the model weights from memory. If bandwidth is low, the chip spends its time waiting.'
        },
        {
          q: 'What does the KV cache keep?',
          options: ['The user’s password', 'Notes from earlier tokens so the model does not redo the work', 'GPU driver files', 'A copy of the training data'],
          answer: 1,
          why: 'The KV cache saves the key and value numbers for earlier tokens. That saves work, but it grows as the conversation gets longer.'
        },
        {
          q: 'Which job is the best match for a GPU?',
          options: ['Applying the same filter to millions of pixels', 'A single decision with lots of if/else', 'Starting up the operating system', 'Waiting for someone to type'],
          answer: 0,
          why: 'Filtering millions of pixels is the same simple operation repeated many times — perfect for a GPU’s thousands of lanes.'
        },
        {
          q: 'What is a token?',
          options: ['A whole paragraph', 'A chunk of text turned into a number', 'A type of transistor', 'A GPU memory bank'],
          answer: 1,
          why: 'A tokenizer breaks text into small chunks and gives each one a number. The model then works with those numbers.'
        },
        {
          q: 'What do the weights in a neural network do?',
          options: ['They store the user’s text', 'They are learned numbers that shape the output', 'They keep the chip cool', 'They set the screen layout'],
          answer: 1,
          why: 'Weights are the numbers the network learns. During a forward pass they transform the input; during training they are adjusted to reduce the loss.'
        },
        {
          q: 'Making the context window longer usually increases…',
          options: ['The number of CPU fans', 'KV-cache memory use', 'The speed of light', 'The size of the screen'],
          answer: 1,
          why: 'More tokens in the conversation means more key/value notes to store. That is why long-context AI needs more VRAM.'
        }
      ]
    }
  };

  const QUIZ_IDS = ['m4', 'm5', 'm6', 'final'];
  const PASS = { m4: 3, m5: 3, m6: 3, final: 6 };
  const BONUS = { m4: 10, m5: 10, m6: 10, final: 50 };
  const MAX_XP = 280;

  const BADGES = [
    { id: 'm4', glyph: 'MEM', name: 'Memory Mechanic', req: 'Pass Module 04 (3 of 4)' },
    { id: 'm5', glyph: 'SIL', name: 'Silicon Whisperer', req: 'Pass Module 05 (3 of 4)' },
    { id: 'm6', glyph: 'NET', name: 'Gradient Gremlin', req: 'Pass Module 06 (3 of 4)' },
    { id: 'final', glyph: 'CERT', name: 'Certified Architect', req: 'Pass the final exam (6 of 8)' }
  ];

  /* ----------------------------------------------------------
     Persistent state
     ---------------------------------------------------------- */
  function loadState() {
    const fallback = { best: {}, name: '' };
    try {
      const raw = store.get(PROGRESS_KEY);
      if (!raw) return fallback;
      const parsed = JSON.parse(raw);
      const best = {};
      QUIZ_IDS.forEach((id) => {
        const v = parsed && parsed.best ? parsed.best[id] : null;
        if (Number.isFinite(v) && v >= 0) best[id] = clamp(Math.round(v), 0, QUIZZES[id].questions.length);
      });
      return { best, name: typeof parsed.name === 'string' ? parsed.name.slice(0, 40) : '' };
    } catch (e) {
      return fallback;
    }
  }
  let state = loadState();
  function saveState() {
    try { store.set(PROGRESS_KEY, JSON.stringify(state)); } catch (e) { /* ignore */ }
  }
  function awardedXP() {
    let xp = 0;
    QUIZ_IDS.forEach((id) => {
      const best = state.best[id];
      if (best == null) return;
      xp += best * 10;
      if (best >= PASS[id]) xp += BONUS[id];
    });
    return xp;
  }
  function examUnlocked() { return ['m4', 'm5', 'm6'].every((id) => state.best[id] != null); }
  function passCount() { return ['m4', 'm5', 'm6', 'final'].filter((id) => state.best[id] >= PASS[id]).length; }
  function submittedCount() { return QUIZ_IDS.filter((id) => state.best[id] != null).length; }
  function badgeUnlocked(id) { return state.best[id] != null && state.best[id] >= PASS[id]; }

  /* ----------------------------------------------------------
     Sound + toast + confetti
     ---------------------------------------------------------- */
  let soundOn = store.get(SOUND_KEY) === '1';
  let audioCtx = null;
  function beep(kind) {
    if (!soundOn) return;
    try {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return;
      if (!audioCtx) audioCtx = new Ctx();
      if (audioCtx.state === 'suspended') audioCtx.resume();
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      const map = {
        click: [430, 0.035, 'square', 0.018],
        ok: [660, 0.09, 'triangle', 0.035],
        bad: [150, 0.12, 'sawtooth', 0.03],
        start: [520, 0.06, 'square', 0.025],
        win: [880, 0.16, 'triangle', 0.045]
      };
      const cfg = map[kind] || map.click;
      osc.type = cfg[2];
      osc.frequency.value = cfg[0];
      gain.gain.setValueAtTime(cfg[3], audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + cfg[1]);
      osc.connect(gain).connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + cfg[1] + 0.02);
    } catch (e) { /* audio is optional */ }
  }

  const toastStack = $('#toastStack');
  function toast(title, message, kind) {
    if (!toastStack) return;
    const el = document.createElement('div');
    el.className = 'toast ' + (kind || 'info');
    const glyph = kind === 'success' ? '✓' : kind === 'error' ? '✕' : kind === 'warn' ? '!' : '›';
    el.innerHTML = '<span class="toast-glyph" aria-hidden="true">' + glyph + '</span><span class="toast-text"><strong>' + esc(title) + '</strong><span>' + esc(message || '') + '</span></span>';
    el.addEventListener('click', () => dismissToast(el));
    toastStack.appendChild(el);
    setTimeout(() => dismissToast(el), 4600);
  }
  function dismissToast(el) {
    if (!el || !el.parentNode) return;
    el.classList.add('out');
    setTimeout(() => { if (el.parentNode) el.parentNode.removeChild(el); }, 260);
  }

  const confettiLayer = $('#confetti');
  function confetti(amount) {
    if (reduceMotion || !confettiLayer) return;
    const colors = ['#7ee787', '#67d8ef', '#c297ff', '#f2cc60', '#ff7b72', '#79b8ff'];
    const n = amount || 50;
    for (let i = 0; i < n; i++) {
      const piece = document.createElement('i');
      piece.style.left = (Math.random() * 100) + 'vw';
      piece.style.background = colors[Math.floor(Math.random() * colors.length)];
      piece.style.setProperty('--dur', (2 + Math.random() * 1.8).toFixed(2) + 's');
      piece.style.setProperty('--delay', (Math.random() * 0.35).toFixed(2) + 's');
      piece.style.setProperty('--drift', ((Math.random() - 0.5) * 180).toFixed(0) + 'px');
      piece.style.setProperty('--spin', (360 + Math.random() * 720).toFixed(0) + 'deg');
      piece.style.width = (4 + Math.random() * 5).toFixed(0) + 'px';
      piece.style.height = (6 + Math.random() * 7).toFixed(0) + 'px';
      confettiLayer.appendChild(piece);
      setTimeout(() => { if (piece.parentNode) piece.parentNode.removeChild(piece); }, 4500);
    }
  }

  /* ----------------------------------------------------------
     Access gate
     ---------------------------------------------------------- */
  const gate = $('#gate');
  const app = $('#app');
  const gateForm = $('#gateForm');
  const accessInput = $('#accessKey');
  const gateError = $('#gateError');
  const gateWindow = $('#gateWindow');
  const gateSuccess = $('#gateSuccess');
  let attempts = 0;
  let entered = false;

  function startApp(instant) {
    if (entered) return;
    entered = true;
    session.set(UNLOCK_KEY, '1');
    const reveal = () => {
      gate.hidden = true;
      app.hidden = false;
      document.body.classList.remove('is-locked');
      route();
      renderProgress();
      setTimeout(() => { const main = $('#mainContent'); if (main) main.focus({ preventScroll: true }); }, 60);
    };
    if (instant || reduceMotion) {
      reveal();
    } else {
      setTimeout(reveal, 720);
    }
  }

  function initGate() {
    const wasUnlocked = session.get(UNLOCK_KEY) === '1';
    if (wasUnlocked) {
      gate.hidden = true;
      app.hidden = false;
      document.body.classList.remove('is-locked');
      entered = true;
      route();
      renderProgress();
      return;
    }

    if (gateForm) {
      gateForm.addEventListener('submit', (e) => {
        e.preventDefault();
        if (!accessInput) return;
        const value = accessInput.value;
        if (accessHash(value) === ACCESS_HASH) {
          gateError.textContent = '';
          gateSuccess.hidden = false;
          gateForm.querySelector('button[type="submit"]').disabled = true;
          accessInput.disabled = true;
          beep('ok');
          setTimeout(() => startApp(false), 1050);
        } else {
          attempts += 1;
          gateError.textContent = 'access denied — invalid key (attempt ' + attempts + ')';
          gateWindow.classList.remove('shake');
          void gateWindow.offsetWidth;
          gateWindow.classList.add('shake');
          beep('bad');
          accessInput.select();
          if (attempts >= 4) {
            $('#gateHint').textContent = '// hint: the key is 5 characters and starts with N';
          }
        }
      });
    }

    const toggle = $('#toggleKey');
    if (toggle && accessInput) {
      toggle.addEventListener('click', () => {
        const showing = accessInput.type === 'text';
        accessInput.type = showing ? 'password' : 'text';
        toggle.textContent = showing ? 'show' : 'hide';
        toggle.setAttribute('aria-label', showing ? 'Show access key' : 'Hide access key');
        accessInput.focus();
      });
    }

    setTimeout(() => { if (accessInput) accessInput.focus({ preventScroll: true }); }, 550);
  }

  /* ----------------------------------------------------------
     Router
     ---------------------------------------------------------- */
  const ROUTES = {
    home: { file: 'home.md', title: 'Home' },
    mod4: { file: 'mod4_memory.md', title: 'Memory & Storage' },
    mod5: { file: 'mod5_hardware.md', title: 'AI Hardware' },
    mod6: { file: 'mod6_howitworks.md', title: 'How AI Works' },
    exam: { file: 'final_exam.exe', title: 'Final Exam' },
    about: { file: 'README.md', title: 'README' }
  };
  let currentRoute = 'home';

  function route() {
    let name = (location.hash || '').replace(/^#\/?/, '').trim();
    if (!Object.prototype.hasOwnProperty.call(ROUTES, name)) name = 'home';
    currentRoute = name;

    $$('.view').forEach((view) => view.classList.toggle('is-active', view.dataset.view === name));
    $$('[data-nav]').forEach((link) => {
      const active = link.dataset.nav === name;
      link.classList.toggle('active', active);
      if (active) link.setAttribute('aria-current', 'page');
      else link.removeAttribute('aria-current');
    });
    const fileEl = $('#activeFile');
    if (fileEl) fileEl.textContent = ROUTES[name].file;
    document.title = ROUTES[name].title + ' · arch.ai';
    window.scrollTo(0, 0);

    if (name === 'exam') mountExam();
    if (name === 'home') renderProgress();
  }
  window.addEventListener('hashchange', route);

  /* ----------------------------------------------------------
     Progress / XP / badges
     ---------------------------------------------------------- */
  const ring = $('#progressRing');
  const RING_C = 213.6;
  let shownXP = 0;
  let xpAnim = null;

  function animateXP(target) {
    if (!Number.isFinite(target)) target = 0;
    if (reduceMotion || shownXP === target) { shownXP = target; $('#xpValue').textContent = target; return; }
    const from = shownXP;
    const start = performance.now();
    const dur = 650;
    if (xpAnim) cancelAnimationFrame(xpAnim);
    const tick = (now) => {
      const t = clamp((now - start) / dur, 0, 1);
      const eased = 1 - Math.pow(1 - t, 3);
      shownXP = Math.round(from + (target - from) * eased);
      $('#xpValue').textContent = shownXP;
      if (t < 1) xpAnim = requestAnimationFrame(tick);
      else { shownXP = target; $('#xpValue').textContent = target; }
    };
    xpAnim = requestAnimationFrame(tick);
  }

  function renderProgress() {
    const xp = awardedXP();
    const pct = clamp(Math.round((xp / MAX_XP) * 100), 0, 100);
    animateXP(xp);
    if (ring) {
      ring.style.strokeDasharray = String(RING_C);
      ring.style.strokeDashoffset = String(RING_C * (1 - pct / 100));
    }
    const pctEl = $('#progressPct');
    if (pctEl) pctEl.textContent = pct + '%';
    const detail = $('#progressDetail');
    if (detail) detail.textContent = passCount() + ' / 4 checkpoints passed';

    $$('[data-status-for]').forEach((el) => {
      const id = el.dataset.statusFor;
      const best = state.best[id];
      if (best == null) { el.textContent = 'not started'; el.classList.remove('passed'); }
      else if (best >= PASS[id]) { el.textContent = 'passed · ' + best + '/4'; el.classList.add('passed'); }
      else { el.textContent = 'retry · ' + best + '/4'; el.classList.remove('passed'); }
    });

    $$('[data-check-for]').forEach((el) => {
      const id = el.dataset.checkFor;
      const done = state.best[id] != null && state.best[id] >= PASS[id];
      el.hidden = !done;
    });

    $$('[data-exam-lock]').forEach((el) => { el.style.display = examUnlocked() ? 'none' : ''; });
    $$('[data-exam-label]').forEach((el) => { el.textContent = state.best.final != null && state.best.final >= PASS.final ? 'passed' : examUnlocked() ? 'unlocked' : 'locked'; });
    const examCard = $('[data-exam-card]');
    if (examCard) examCard.classList.toggle('unlocked', examUnlocked());
    $$('[data-exam-req]').forEach((el) => {
      const id = el.dataset.examReq;
      el.classList.toggle('done', state.best[id] != null);
    });
    const cta = $('[data-exam-cta]');
    if (cta) cta.innerHTML = state.best.final != null && state.best.final >= PASS.final
      ? 'view certificate <span aria-hidden="true">→</span>'
      : examUnlocked() ? 'open final_exam.exe <span aria-hidden="true">→</span>' : 'complete checkpoints first <span aria-hidden="true">→</span>';

    renderBadges();

    $$('[data-quiz-best]').forEach((el) => {
      const id = el.dataset.quizBest;
      const best = state.best[id];
      const total = QUIZZES[id].questions.length;
      el.textContent = best == null ? 'best: —' : 'best: ' + best + '/' + total;
      el.classList.toggle('pass', best != null && best >= PASS[id]);
    });
  }

  function renderBadges() {
    const mount = $('#badges');
    if (!mount) return;
    mount.innerHTML = BADGES.map((b) => {
      const on = badgeUnlocked(b.id);
      return '<div class="badge ' + (on ? 'on' : '') + '" title="' + esc(b.name + ' — ' + b.req) + '" aria-label="' + esc(b.name + (on ? ' unlocked' : ' locked')) + '"><span class="badge-glyph">' + (on ? b.glyph : '···') + '</span><span>' + esc(b.name) + '</span></div>';
    }).join('');
  }
  renderBadges();

  /* ----------------------------------------------------------
     Quiz engine
     ---------------------------------------------------------- */
  function mountQuiz(container, id) {
    const data = QUIZZES[id];
    if (!container || !data) return;
    const total = data.questions.length;
    const best = state.best[id];
    const passed = best != null && best >= PASS[id];

    container.innerHTML = '';
    const shell = document.createElement('div');
    shell.className = 'quiz-shell';
    shell.innerHTML =
      '<div class="quiz-head">' +
        '<span class="ext exe">quiz</span>' +
        '<span class="quiz-title">' + esc(data.title) + '</span>' +
        (passed ? '<span class="quiz-pass-pill">passed</span>' : '') +
        '<span class="quiz-best' + (passed ? ' pass' : '') + '" data-quiz-best="' + id + '">' + (best == null ? 'best: —' : 'best: ' + best + '/' + total) + '</span>' +
      '</div>' +
      '<div class="quiz-body">' +
        '<div class="quiz-list"></div>' +
        '<div class="quiz-actions">' +
          '<button class="btn btn-primary btn-sm" type="button" data-submit disabled>submit --check</button>' +
          '<span class="quiz-hint">' + (id === 'final' ? '6 / 8 to pass' : '3 / 4 to pass') + ' · answers lock after submit</span>' +
        '</div>' +
        '<div class="quiz-result" hidden></div>' +
      '</div>';
    container.appendChild(shell);

    const list = $('.quiz-list', shell);
    const submitBtn = $('[data-submit]', shell);
    const resultBox = $('.quiz-result', shell);
    const answers = new Array(total).fill(null);

    data.questions.forEach((q, qi) => {
      const fs = document.createElement('fieldset');
      fs.className = 'quiz-q';
      fs.dataset.q = String(qi);
      const legend = document.createElement('legend');
      legend.innerHTML = '<span class="qnum">Q' + (qi + 1) + '</span><span>' + esc(q.q) + '</span>';
      fs.appendChild(legend);
      const opts = document.createElement('div');
      opts.className = 'options';
      q.options.forEach((opt, oi) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'option';
        btn.dataset.i = String(oi);
        btn.setAttribute('aria-pressed', 'false');
        btn.innerHTML = '<span class="key">' + String.fromCharCode(65 + oi) + '</span><span>' + esc(opt) + '</span>';
        btn.addEventListener('click', () => {
          if (fs.dataset.locked === '1') return;
          $$('.option', fs).forEach((b) => { b.classList.remove('selected'); b.setAttribute('aria-pressed', 'false'); });
          btn.classList.add('selected');
          btn.setAttribute('aria-pressed', 'true');
          answers[qi] = oi;
          submitBtn.disabled = answers.some((a) => a == null);
          if (soundOn) beep('click');
        });
        opts.appendChild(btn);
      });
      fs.appendChild(opts);
      const explain = document.createElement('div');
      explain.className = 'explain';
      explain.hidden = true;
      explain.innerHTML = '<strong>why:</strong> ' + esc(q.why);
      fs.appendChild(explain);
      list.appendChild(fs);
    });

    submitBtn.addEventListener('click', () => {
      if (answers.some((a) => a == null)) return;
      submitBtn.disabled = true;
      let score = 0;
      data.questions.forEach((q, qi) => {
        const fs = $('.quiz-q[data-q="' + qi + '"]', shell);
        fs.dataset.locked = '1';
        let got = false;
        $$('.option', fs).forEach((btn) => {
          const oi = Number(btn.dataset.i);
          btn.disabled = true;
          if (oi === q.answer) btn.classList.add('correct');
          if (answers[qi] === oi && oi !== q.answer) btn.classList.add('wrong');
          if (answers[qi] === oi) btn.classList.add('selected');
          if (answers[qi] === oi && oi === q.answer) got = true;
        });
        if (got) score += 1;
        const explain = $('.explain', fs);
        explain.hidden = false;
        explain.style.borderLeftColor = got ? 'var(--green)' : 'var(--red)';
      });

      const pass = score >= PASS[id];
      const gainedInfo = setBest(id, score);
      if (pass && !$('.quiz-pass-pill', shell)) {
        const head = $('.quiz-head', shell);
        const bestEl = $('.quiz-best', head);
        const pill = document.createElement('span');
        pill.className = 'quiz-pass-pill';
        pill.textContent = 'passed';
        head.insertBefore(pill, bestEl);
      }
      resultBox.hidden = false;
      resultBox.className = 'quiz-result ' + (pass ? 'pass' : 'fail');
      resultBox.innerHTML =
        '<div class="result-top">' +
          '<span class="result-score">' + score + ' / ' + total + '</span>' +
          '<span class="result-copy">' + (pass
            ? (id === 'final' ? 'passed — certificate unlocked. You can retake to improve your score.' : 'passed — checkpoint complete. Best score saved locally.')
            : 'not quite — review the explanations above and try again. Best score is kept; there is no penalty for retaking.') + '</span>' +
        '</div>' +
        (gainedInfo.gained > 0 ? '<div class="quiz-hint" style="margin-top:6px">+' + gainedInfo.gained + ' XP added</div>' : '') +
        '<div class="result-actions">' +
          '<button class="btn btn-ghost btn-sm" type="button" data-retry>retry checkpoint</button>' +
          (pass && id === 'final' ? '<button class="btn btn-primary btn-sm" type="button" data-open-cert>open certificate</button>' : '') +
          (pass && id !== 'final' ? '<a class="btn btn-ghost btn-sm" href="#/exam">next: final_exam.exe</a>' : '') +
        '</div>';

      const retry = $('[data-retry]', resultBox);
      if (retry) retry.addEventListener('click', () => mountQuiz(container, id));
      const certBtn = $('[data-open-cert]', resultBox);
      if (certBtn) certBtn.addEventListener('click', openCert);
      if (pass) {
        beep('win');
        confetti(id === 'final' ? 100 : 40);
      } else {
        beep('bad');
      }
    });
  }

  function setBest(id, score) {
    const prev = state.best[id] == null ? -1 : state.best[id];
    const beforeUnlock = examUnlocked();
    const beforeBadges = BADGES.map((b) => badgeUnlocked(b.id));
    let gained = 0;
    if (score > prev) {
      gained += (score - Math.max(prev, 0)) * 10;
      if (prev < PASS[id] && score >= PASS[id]) gained += BONUS[id];
      state.best[id] = score;
      saveState();
    }
    renderProgress();
    if (gained > 0) {
      toast('+' + gained + ' XP', QUIZZES[id].title + ' · ' + score + '/' + QUIZZES[id].questions.length, 'success');
    }
    if (!beforeUnlock && examUnlocked()) {
      toast('final_exam.exe unlocked', 'All three checkpoints submitted. The final boss is ready.', 'warn');
    }
    BADGES.forEach((b, i) => {
      if (!beforeBadges[i] && badgeUnlocked(b.id)) {
        toast('achievement unlocked', b.name + ' — ' + b.req, 'success');
      }
    });
    return { gained, best: state.best[id] };
  }

  function mountExam() {
    const mount = $('#examMount');
    if (!mount) return;
    mount.innerHTML = '';

    if (!examUnlocked()) {
      const done = ['m4', 'm5', 'm6'].map((id) => {
        const best = state.best[id];
        const ok = best != null;
        return '<div class="lock-check ' + (ok ? 'done' : '') + '">' +
          '<span>' + (ok ? '✓' : '○') + '</span>' +
          '<span>' + id.replace('m', 'Module 0') + '</span>' +
          '<span class="spacer"></span>' +
          '<span class="state">' + (ok ? 'submitted · ' + best + '/4' : 'not submitted') + '</span>' +
          '<a href="#/' + id + '">open</a>' +
        '</div>';
      }).join('');
      mount.innerHTML =
        '<div class="lock-screen">' +
          '<div class="lock-glyph" aria-hidden="true">🔒</div>' +
          '<h2>final_exam.exe is locked</h2>' +
          '<p>Submit all three module checkpoints to unlock the final. You do not need a perfect score — just show up and try.</p>' +
          '<div class="lock-checks">' + done + '</div>' +
          '<a class="btn btn-primary btn-sm" href="#/mod4">go to Module 04 →</a>' +
        '</div>';
      return;
    }

    if (state.best.final != null && state.best.final >= PASS.final) {
      const banner = document.createElement('div');
      banner.className = 'exam-pass-banner';
      banner.innerHTML = '<span aria-hidden="true">🏁</span><div><strong>Exam passed · ' + state.best.final + '/8</strong><br><span>Your certificate is ready. Retake below if you want a better score.</span></div><button class="btn btn-primary btn-sm" type="button">view certificate</button>';
      $('button', banner).addEventListener('click', openCert);
      mount.appendChild(banner);
    }

    const holder = document.createElement('div');
    mount.appendChild(holder);
    mountQuiz(holder, 'final');
  }

  /* ----------------------------------------------------------
     Certificate
     ---------------------------------------------------------- */
  const certDialog = $('#certDialog');
  function openCert() {
    if (!certDialog) return;
    const name = state.name || '';
    const score = state.best.final == null ? 0 : state.best.final;
    const date = new Date();
    const dateStr = date.toLocaleDateString('en-GB', { day: '2-digit', month: 'long', year: 'numeric' });
    const idSeed = (name || 'archai') + '|' + dateStr + '|' + score;
    const id = 'ARCH-' + hashKey(idSeed).slice(0, 6).toUpperCase();
    $('#certName').textContent = name || 'Your Name';
    $('#certNameInput').value = name;
    $('#certScore').textContent = 'Final exam: ' + score + ' / 8';
    $('#certDate').textContent = dateStr;
    $('#certId').textContent = id;
    if (typeof certDialog.showModal === 'function') certDialog.showModal();
  }
  if (certDialog) {
    const nameInput = $('#certNameInput');
    if (nameInput) {
      nameInput.addEventListener('input', () => {
        const value = nameInput.value.slice(0, 40);
        state.name = value;
        saveState();
        $('#certName').textContent = value.trim() || 'Your Name';
      });
    }
    const printBtn = $('#printCert');
    if (printBtn) printBtn.addEventListener('click', () => { setTimeout(() => window.print(), 60); });
    const closeBtn = $('#closeCert');
    if (closeBtn) closeBtn.addEventListener('click', () => certDialog.close());
  }
  // On the home dashboard, a passed exam turns the CTA into a direct link to the certificate.
  const examCta = $('[data-exam-cta]');
  if (examCta) {
    examCta.addEventListener('click', (e) => {
      if (state.best.final != null && state.best.final >= PASS.final) {
        e.preventDefault();
        openCert();
      }
    });
  }

  /* ----------------------------------------------------------
     Command palette
     ---------------------------------------------------------- */
  const palette = $('#palette');
  const paletteInput = $('#paletteInput');
  const paletteList = $('#paletteList');
  let paletteItems = [];
  let paletteIndex = 0;

  function go(name) {
    if (location.hash === '#/' + name) route();
    else location.hash = '#/' + name;
  }

  function setSound(next) {
    soundOn = next;
    store.set(SOUND_KEY, soundOn ? '1' : '0');
    const btn = $('#soundBtn');
    if (btn) {
      btn.textContent = 'SND:' + (soundOn ? '1' : '0');
      btn.setAttribute('aria-pressed', String(soundOn));
      btn.setAttribute('aria-label', soundOn ? 'Mute sound effects' : 'Enable sound effects');
      btn.title = soundOn ? 'Mute sound' : 'Enable sound';
    }
    if (soundOn) beep('ok');
  }

  function lockSession() {
    session.del(UNLOCK_KEY);
    location.reload();
  }

  function commands() {
    return [
      { icon: '~', label: 'go: home', hint: 'g h', run: () => go('home') },
      { icon: '04', label: 'go: memory & storage', hint: 'module 04', run: () => go('mod4') },
      { icon: '05', label: 'go: AI hardware', hint: 'module 05', run: () => go('mod5') },
      { icon: '06', label: 'go: how AI works', hint: 'module 06', run: () => go('mod6') },
      { icon: '⚑', label: 'go: final exam', hint: examUnlocked() ? 'unlocked' : 'locked', run: () => go('exam') },
      { icon: '?', label: 'show keyboard shortcuts', hint: '?', run: () => { if (palette && palette.open) palette.close(); openShortcuts(); } },
      { icon: '♪', label: 'sound: ' + (soundOn ? 'off' : 'on'), hint: 'toggle', run: () => { setSound(!soundOn); if (palette && palette.open) palette.close(); } },
      { icon: '↗', label: 'copy link to this module', hint: 'clipboard', run: copyLink },
      { icon: '×', label: 'reset progress', hint: 'destructive', run: () => { if (palette && palette.open) palette.close(); const d = $('#resetDialog'); if (d) d.showModal(); } },
      { icon: '⌁', label: 'lock session', hint: 'relock', run: lockSession },
      { icon: '$', label: 'sudo make me a sandwich', hint: '???', run: () => toast('permission denied', 'You are already root of your own learning. Sandwich privileges remain restricted.', 'warn') }
    ];
  }

  function renderPalette() {
    const query = (paletteInput ? paletteInput.value : '').trim().toLowerCase();
    paletteItems = commands().filter((cmd) => (cmd.label + ' ' + cmd.hint).toLowerCase().includes(query));
    paletteIndex = 0;
    if (!paletteList) return;
    if (!paletteItems.length) {
      paletteList.innerHTML = '<div class="palette-empty">no commands found — try "memory", "sound", or "exam"</div>';
      return;
    }
    paletteList.innerHTML = paletteItems.map((cmd, i) =>
      '<div class="palette-item' + (i === 0 ? ' active' : '') + '" role="option" data-i="' + i + '" aria-selected="' + (i === 0) + '">' +
        '<span class="p-icon">' + esc(cmd.icon) + '</span><span>' + esc(cmd.label) + '</span><span class="p-hint">' + esc(cmd.hint) + '</span>' +
      '</div>'
    ).join('');
    $$('.palette-item', paletteList).forEach((item) => {
      item.addEventListener('click', () => runPaletteItem(Number(item.dataset.i)));
    });
  }

  function runPaletteItem(i) {
    const cmd = paletteItems[i];
    if (!cmd) return;
    if (palette && palette.open) palette.close();
    setTimeout(() => cmd.run(), 30);
  }

  function openPalette() {
    if (!palette || typeof palette.showModal !== 'function') return;
    if (palette.open) { palette.close(); return; }
    if (paletteInput) paletteInput.value = '';
    renderPalette();
    palette.showModal();
    setTimeout(() => { if (paletteInput) paletteInput.focus(); }, 30);
  }

  function openShortcuts() {
    const d = $('#shortcutsDialog');
    if (d && typeof d.showModal === 'function') d.showModal();
  }

  function copyLink() {
    const url = location.href;
    const done = () => toast('link copied', url, 'success');
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(url).then(done).catch(() => fallbackCopy(url, done));
    } else {
      fallbackCopy(url, done);
    }
  }
  function fallbackCopy(text, done) {
    try {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      document.body.removeChild(ta);
      done();
    } catch (e) {
      toast('copy failed', 'Select the address bar to copy the link.', 'error');
    }
  }

  if (paletteInput) {
    paletteInput.addEventListener('input', renderPalette);
    paletteInput.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowDown') {
        e.preventDefault();
        if (!paletteItems.length) return;
        paletteIndex = (paletteIndex + 1) % paletteItems.length;
        updatePaletteSelection();
      } else if (e.key === 'ArrowUp') {
        e.preventDefault();
        if (!paletteItems.length) return;
        paletteIndex = (paletteIndex - 1 + paletteItems.length) % paletteItems.length;
        updatePaletteSelection();
      } else if (e.key === 'Enter') {
        e.preventDefault();
        runPaletteItem(paletteIndex);
      }
    });
  }
  function updatePaletteSelection() {
    $$('.palette-item', paletteList).forEach((item, i) => {
      item.classList.toggle('active', i === paletteIndex);
      item.setAttribute('aria-selected', String(i === paletteIndex));
      if (i === paletteIndex && item.scrollIntoView) item.scrollIntoView({ block: 'nearest' });
    });
  }
  const paletteBtn = $('#paletteBtn');
  if (paletteBtn) paletteBtn.addEventListener('click', openPalette);
  const paletteClose = $('#paletteClose');
  if (paletteClose) paletteClose.addEventListener('click', () => palette && palette.close());

  $$('[data-close-dialog]').forEach((btn) => {
    btn.addEventListener('click', () => {
      const d = btn.closest('dialog');
      if (d) d.close();
    });
  });

  /* ----------------------------------------------------------
     Sound, reset, lock, clock
     ---------------------------------------------------------- */
  const soundBtn = $('#soundBtn');
  if (soundBtn) {
    soundBtn.textContent = 'SND:' + (soundOn ? '1' : '0');
    soundBtn.setAttribute('aria-pressed', String(soundOn));
    soundBtn.setAttribute('aria-label', soundOn ? 'Mute sound effects' : 'Enable sound effects');
    soundBtn.title = soundOn ? 'Mute sound' : 'Enable sound';
    soundBtn.addEventListener('click', () => setSound(!soundOn));
  }
  const lockBtn = $('#lockBtn');
  if (lockBtn) lockBtn.addEventListener('click', lockSession);

  const resetDialog = $('#resetDialog');
  const confirmReset = $('#confirmReset');
  if (confirmReset) {
    confirmReset.addEventListener('click', () => {
      store.del(PROGRESS_KEY);
      state = { best: {}, name: '' };
      if (resetDialog) resetDialog.close();
      location.reload();
    });
  }
  const cancelReset = $('#cancelReset');
  if (cancelReset) cancelReset.addEventListener('click', () => { if (resetDialog) resetDialog.close(); });

  function updateClock() {
    const el = $('#clock');
    if (!el) return;
    const d = new Date();
    el.textContent = String(d.getHours()).padStart(2, '0') + ':' + String(d.getMinutes()).padStart(2, '0');
  }
  updateClock();
  setInterval(updateClock, 30000);

  /* ----------------------------------------------------------
     Global keyboard shortcuts
     ---------------------------------------------------------- */
  document.addEventListener('keydown', (e) => {
    const target = e.target;
    const typing = target && (target.tagName === 'INPUT' || target.tagName === 'TEXTAREA' || target.tagName === 'SELECT' || target.isContentEditable);
    const mod = e.ctrlKey || e.metaKey;

    if (mod && (e.key === 'k' || e.key === 'K')) {
      e.preventDefault();
      openPalette();
      return;
    }
    if (typing || mod || e.altKey) return;
    if (e.key === '?') {
      e.preventDefault();
      openShortcuts();
      return;
    }
    if (e.key === 'Escape') return;
    if (palette && palette.open) return;
    if (document.querySelector('dialog[open]')) return;

    if (e.key === '1') go('mod4');
    else if (e.key === '2') go('mod5');
    else if (e.key === '3') go('mod6');
    else if (e.key === '4') go('exam');
    else if (e.key.toLowerCase() === 'h') go('home');
    else if (e.key.toLowerCase() === 'e') go('exam');
  });

  /* ----------------------------------------------------------
     Lab 01 — RAM vs ROM power cycle
     ---------------------------------------------------------- */
  function initPowerLab() {
    const sw = $('#powerSwitch');
    const status = $('#powerStatus');
    const ramCard = $('#ramCard');
    const ramState = $('#ramState');
    const note = $('#powerNote');
    if (!sw || !ramCard) return;
    let on = true;

    function paint() {
      sw.setAttribute('aria-checked', String(on));
      status.textContent = on ? 'ONLINE' : 'OFFLINE';
      status.classList.toggle('off', !on);
      ramCard.classList.toggle('is-off', !on);
      ramState.textContent = on ? '⚡ powered · data is here' : '✕ data lost · volatile';
      note.textContent = on
        ? 'Power is on. RAM is holding the data the model needs right now. ROM waits quietly in the background.'
        : 'Power is off. Everything in RAM is gone. ROM still holds the startup instructions for next time.';
      if (soundOn) beep('click');
    }

    sw.addEventListener('click', () => { on = !on; paint(); });
    paint();
  }

  /* ----------------------------------------------------------
     Lab 02 — bandwidth simulator
     ---------------------------------------------------------- */
  function initBandwidthLab() {
    const bw = $('#bwRange');
    const size = $('#sizeRange');
    const prec = $('#precSelect');
    if (!bw || !size || !prec) return;
    const sizes = [1, 3, 7, 13, 34, 70];

    function update() {
      const bandwidth = Number(bw.value);
      const params = sizes[Number(size.value)] || 7;
      const bytes = Number(prec.value);
      const modelGB = params * bytes;
      const tps = bandwidth / modelGB;
      const ratio = tps / 5;
      const precisionName = bytes === 1 ? 'INT8' : bytes === 2 ? 'FP16' : 'FP32';

      $('#bwOut').textContent = bandwidth + ' GB/s';
      $('#sizeOut').textContent = params + 'B';
      $('#bytesOut').textContent = fmt(modelGB, modelGB < 10 ? 1 : 0) + ' GB';
      $('#tpsOut').textContent = tps >= 100 ? Math.round(tps) : fmt(tps, 1);
      $('#ratioOut').textContent = (ratio >= 10 ? Math.round(ratio) : fmt(ratio, 1)) + '×';
      $('#tpsNote').textContent = 'batch 1 · ' + precisionName;

      const pipe = $('#bwPipe');
      if (pipe) pipe.style.setProperty('--flow-dur', clamp(80 / Math.max(tps, 1), 0.35, 4).toFixed(2) + 's');

      $('#bwNote').textContent = 'At ' + bandwidth + ' GB/s, a ' + params + 'B ' + precisionName +
        ' model needs ' + fmt(modelGB, modelGB < 10 ? 1 : 0) + ' GB per token. The ceiling is about ' +
        (tps >= 100 ? Math.round(tps) : fmt(tps, 1)) + ' tokens per second.';
    }
    [bw, size].forEach((el) => el.addEventListener('input', update));
    prec.addEventListener('input', update);
    prec.addEventListener('change', update);
    update();
  }

  /* ----------------------------------------------------------
     Lab 03 — memory hierarchy
     ---------------------------------------------------------- */
  const TIERS = [
    {
      name: 'Registers', size: '< 1 KB', latency: '< 1 ns', width: 42,
      ai: 'Tiny scratch space for the numbers a calculation is using right now. The fastest memory in the machine, but it holds only a handful of values.'
    },
    {
      name: 'L1 / L2 cache', size: 'KB – MB', latency: '~1–20 ns', width: 54,
      ai: 'A small shelf of frequently used numbers. Keeping data here means the math units do not have to wait for the slower memory below.'
    },
    {
      name: 'RAM / VRAM', size: 'GB – tens of GB', latency: '~50–400 ns', width: 68,
      ai: 'The main workspace for AI: model weights, temporary values, and the conversation memory (KV cache) live here. On a graphics card this is VRAM.'
    },
    {
      name: 'SSD / flash storage', size: '100s GB – TBs', latency: '~20–100 µs', width: 83,
      ai: 'The filing cabinet. The model file, datasets, and saved checkpoints wait here until they are needed.'
    },
    {
      name: 'HDD / cloud', size: 'TB – PB', latency: '~5–100 ms', width: 97,
      ai: 'Long-term storage for huge datasets and backups. Far too slow to feed a running model directly.'
    }
  ];
  let selectedTier = 2;

  function initHierarchyLab() {
    const list = $('#tierList');
    const detail = $('#tierDetail');
    if (!list || !detail) return;

    list.innerHTML = TIERS.map((t, i) =>
      '<button type="button" class="tier" role="listitem" data-tier="' + i + '" style="--w:' + t.width + '%" aria-pressed="' + (i === selectedTier) + '">' +
        '<span class="tier-name">' + esc(t.name) + '</span>' +
        '<span class="tier-lat">' + esc(t.latency) + '</span>' +
        '<span class="tier-size">' + esc(t.size) + '</span>' +
      '</button>'
    ).join('');

    function paint() {
      $$('.tier', list).forEach((btn) => {
        const on = Number(btn.dataset.tier) === selectedTier;
        btn.classList.toggle('active', on);
        btn.setAttribute('aria-pressed', String(on));
      });
      const t = TIERS[selectedTier];
      detail.innerHTML =
        '<div class="tier-fact"><span>tier</span><strong>' + esc(t.name) + '</strong></div>' +
        '<div class="tier-fact"><span>capacity</span><strong>' + esc(t.size) + '</strong></div>' +
        '<div class="tier-fact"><span>delay</span><strong>' + esc(t.latency) + '</strong></div>' +
        '<div class="tier-ai"><span class="tok-c">// AI use</span>' + esc(t.ai) + '</div>';
      if (soundOn) beep('click');
    }

    $$('.tier', list).forEach((btn) => {
      btn.addEventListener('click', () => { selectedTier = Number(btn.dataset.tier); paint(); });
    });
    paint();
  }

  /* ----------------------------------------------------------
     Lab 04 — VRAM budget
     ---------------------------------------------------------- */
  const KV_PER_TOKEN = { 1: 0.125, 3: 0.25, 7: 0.5, 13: 0.8, 34: 1.6, 70: 2.6 };

  function initBudgetLab() {
    const modelSel = $('#modelSel');
    const ctxSel = $('#ctxSel');
    const vramSel = $('#vramSel');
    const precSel = $('#budgetPrec');
    if (!modelSel || !ctxSel || !vramSel || !precSel) return;

    function setSeg(el, value, max) {
      const pct = clamp((value / max) * 100, 0, 100);
      el.style.flex = '0 0 auto';
      el.style.width = pct + '%';
      const label = el.querySelector('span');
      if (label) label.style.display = pct > 9 ? '' : 'none';
      return pct;
    }

    function update() {
      const params = Number(modelSel.value);
      const tokens = Number(ctxSel.value);
      const vram = Number(vramSel.value);
      const bytes = Number(precSel.value);
      const weights = params * bytes;
      const kv = (KV_PER_TOKEN[params] || 0.5) * tokens / 1024;
      const activations = Math.max(0.3, weights * 0.06);
      const total = weights + kv + activations;
      const over = total > vram;
      const max = Math.max(total, vram);
      const bar = $('#budgetBar');

      setSeg($('#segWeights'), weights, max);
      setSeg($('#segKv'), kv, max);
      setSeg($('#segAct'), activations, max);
      setSeg($('#segFree'), Math.max(0, vram - total), max);
      if (bar) bar.classList.toggle('over', over);

      const capPct = clamp((vram / max) * 100, 0, 100);
      const capLabel = $('#budgetCapLabel');
      if (capLabel) {
        capLabel.textContent = 'capacity ' + vram + ' GB';
        capLabel.style.left = capPct + '%';
        const tick = capLabel.parentElement.querySelector('i');
        if (tick) tick.style.left = capPct + '%';
      }

      $('#readWeights').textContent = fmt(weights, weights < 10 ? 1 : 0) + ' GB';
      $('#readKv').textContent = fmt(kv, kv < 1 ? 2 : 1) + ' GB';
      $('#readAct').textContent = fmt(activations, activations < 1 ? 2 : 1) + ' GB';
      $('#readTotal').textContent = fmt(total, total < 10 ? 1 : 0) + ' / ' + vram + ' GB';

      const statusEl = $('#budgetStatus');
      statusEl.classList.toggle('over', over);
      statusEl.textContent = over
        ? '✕ OOM — needs about ' + fmt(total - vram, 1) + ' GB more'
        : '✓ fits in VRAM — ' + fmt(vram - total, 1) + ' GB headroom';

      const note = $('#budgetNote');
      if (over) {
        note.textContent = 'This setup needs more memory than the GPU has. Try INT8 weights, a shorter conversation, or a bigger GPU. Moving some of the KV cache to normal RAM can help, but it slows things down.';
      } else {
        note.textContent = 'Weights ' + fmt(weights, 1) + ' GB + KV cache ' + fmt(kv, 2) + ' GB + activations ' +
          fmt(activations, 2) + ' GB = ' + fmt(total, 1) + ' GB. The remaining ' + fmt(vram - total, 1) +
          ' GB is spare room for extra work and runtime overhead.';
      }
    }

    [modelSel, ctxSel, vramSel, precSel].forEach((el) => el.addEventListener('change', update));
    update();
  }

  /* ----------------------------------------------------------
     Lab 05 — CPU vs GPU vs NPU race
     ---------------------------------------------------------- */
  const RACES = {
    branch: {
      name: 'Code with lots of if/else branches',
      scores: { cpu: 100, gpu: 26, npu: 14 },
      winner: 'cpu',
      why: 'CPUs are built for making decisions one step at a time. GPUs and NPUs prefer regular math that can be split into many identical pieces.',
      stats: ['decision-heavy', 'step by step', 'small amount of data'],
      power: 'CPU ~15 W · GPU ~90 W · NPU ~4 W',
      verdict: 'CPU wins. Not every problem is a big matrix.'
    },
    pixels: {
      name: 'Filtering millions of pixels',
      scores: { cpu: 16, gpu: 100, npu: 74 },
      winner: 'gpu',
      why: 'Every pixel gets the same small operation, and there are millions of them. A GPU’s thousands of lanes are perfect for that. An NPU can help with some image tasks too.',
      stats: ['same work per pixel', 'lots of data', 'can run in parallel'],
      power: 'CPU ~45 W · GPU ~120 W · NPU ~6 W',
      verdict: 'GPU wins. Repeated, identical work loves parallel lanes.'
    },
    matrix: {
      name: 'Running a transformer model',
      scores: { cpu: 7, gpu: 82, npu: 100 },
      winner: 'npu',
      why: 'Transformers are mostly big matrix multiplications with small numbers — exactly what an NPU is built for. A data-center GPU is faster overall, but an NPU uses far less power.',
      stats: ['big matrix math', 'small numbers', 'power matters'],
      power: 'CPU ~65 W · GPU ~300 W · NPU ~8 W',
      verdict: 'NPU wins on efficiency. At data-center scale, a GPU can still win.'
    }
  };
  let currentWork = 'branch';
  let raceFrame = null;

  function initRaceLab() {
    const picker = $('#racePicker');
    const runBtn = $('#runRace');
    if (!picker || !runBtn) return;

    function resetRace() {
      if (raceFrame) cancelAnimationFrame(raceFrame);
      raceFrame = null;
      $$('.racer', picker.parentElement).forEach((r) => {
        r.classList.remove('winner');
        const fill = $('.race-fill', r);
        const score = $('.race-score', r);
        if (fill) fill.style.width = '0%';
        if (score) score.textContent = '—';
      });
      const result = $('#raceResult');
      if (result) result.innerHTML = '<span class="result-placeholder"><span class="tok-c">//</span> press run to benchmark “' + esc(RACES[currentWork].name) + '”.</span>';
      runBtn.disabled = false;
      runBtn.textContent = '$ ./benchmark --run';
    }

    picker.addEventListener('click', (e) => {
      const btn = e.target.closest('[data-work]');
      if (!btn) return;
      currentWork = btn.dataset.work;
      $$('.workload-btn', picker).forEach((b) => b.classList.toggle('active', b === btn));
      if (soundOn) beep('click');
      resetRace();
    });

    runBtn.addEventListener('click', () => {
      const race = RACES[currentWork];
      const racers = $$('.racer', $('#raceTrack'));
      if (!racers.length) return;
      if (raceFrame) cancelAnimationFrame(raceFrame);
      runBtn.disabled = true;
      runBtn.textContent = 'benchmarking…';
      racers.forEach((r) => r.classList.remove('winner'));
      if (soundOn) beep('start');

      const start = performance.now();
      const duration = {};
      racers.forEach((r) => {
        const score = race.scores[r.dataset.chip] || 1;
        duration[r.dataset.chip] = 0.9 + ((100 - score) / 100) * 1.9;
        const scoreEl = $('.race-score', r);
        if (scoreEl) scoreEl.textContent = '…';
      });

      const finish = () => {
        racers.forEach((r) => {
          const chip = r.dataset.chip;
          const score = race.scores[chip] || 0;
          const fill = $('.race-fill', r);
          const scoreEl = $('.race-score', r);
          if (fill) fill.style.width = score + '%';
          if (scoreEl) scoreEl.textContent = score + '%';
        });
        const winner = $('.racer[data-chip="' + race.winner + '"]', $('#raceTrack'));
        if (winner) winner.classList.add('winner');
        const result = $('#raceResult');
        const cpu = race.scores.cpu || 1;
        const rel = (chip) => {
          const v = (race.scores[chip] || 0) / cpu;
          return v >= 10 ? Math.round(v) + '×' : fmt(v, 1) + '×';
        };
        if (result) {
          result.innerHTML =
            '<h4>✓ winner: ' + race.winner.toUpperCase() + ' — ' + esc(race.verdict) + '</h4>' +
            '<p>' + esc(race.why) + '</p>' +
            '<div class="race-stats">' +
              '<span>GPU vs CPU <strong>' + rel('gpu') + '</strong></span>' +
              '<span>NPU vs CPU <strong>' + rel('npu') + '</strong></span>' +
              '<span><strong>' + esc(race.power) + '</strong></span>' +
              race.stats.map((s) => '<span>' + esc(s) + '</span>').join('') +
            '</div>';
        }
        runBtn.disabled = false;
        runBtn.textContent = '$ ./benchmark --run';
        if (soundOn) beep('win');
      };

      if (reduceMotion) { finish(); return; }

      const tick = (now) => {
        const elapsed = (now - start) / 1000;
        racers.forEach((r) => {
          const chip = r.dataset.chip;
          const score = race.scores[chip] || 0;
          const progress = clamp(elapsed / duration[chip], 0, 1);
          const fill = $('.race-fill', r);
          if (fill) fill.style.width = (score * progress) + '%';
        });
        if (elapsed < Math.max.apply(null, Object.values(duration))) {
          raceFrame = requestAnimationFrame(tick);
        } else {
          raceFrame = null;
          finish();
        }
      };
      raceFrame = requestAnimationFrame(tick);
    });

    resetRace();
  }

  /* ----------------------------------------------------------
     Lab 06 — inference pipeline
     ---------------------------------------------------------- */
  const NEXT_MAP = {
    'the': [['mat', 0.42], ['floor', 0.21], ['sofa', 0.14], ['roof', 0.11], ['keyboard', 0.06]],
    'cat': [['sat', 0.38], ['is', 0.22], ['was', 0.16], ['slept', 0.11], ['meowed', 0.07]],
    'code': [['compiles', 0.31], ['works', 0.24], ['breaks', 0.17], ['ships', 0.12], ['runs', 0.09]],
    'intelligence': [['will', 0.29], ['is', 0.24], ['models', 0.18], ['learns', 0.14], ['changes', 0.08]],
    'ai': [['models', 0.27], ['learns', 0.22], ['will', 0.19], ['is', 0.16], ['computes', 0.08]]
  };
  const FALLBACK_NEXT = [['the', 0.19], ['a', 0.16], ['and', 0.14], ['to', 0.12], ['is', 0.10]];
  let pipe = null;
  let pipeTimer = null;

  function tokenizePrompt(text) {
    const raw = String(text || '').trim();
    if (!raw) return [];
    return raw.split(/\s+/).slice(0, 14).map((w) => w.replace(/^[("'“”‘’]+|[)"'“”‘’.,!?;:]+$/g, '') || w);
  }

  function nextCandidates(prompt, tokens) {
    const lower = prompt.toLowerCase();
    if (lower.includes('cat') && /(sat on )?the$/.test(lower)) {
      return [['mat', 0.44], ['floor', 0.21], ['sofa', 0.13], ['roof', 0.09], ['keyboard', 0.05]];
    }
    const last = (tokens[tokens.length - 1] || '').toLowerCase().replace(/[.,!?;:]$/, '');
    return NEXT_MAP[last] || FALLBACK_NEXT;
  }

  function initPipelineLab() {
    const input = $('#promptInput');
    const runBtn = $('#runPipeline');
    const stepper = $('#pipelineStepper');
    const panel = $('#stagePanel');
    if (!input || !runBtn || !stepper || !panel) return;

    pipe = { tokens: [], prompt: '', stage: 0, candidates: [] };

    function setStage(index, rerender) {
      if (!pipe) return;
      pipe.stage = clamp(index, 0, 4);
      $$('.stage-btn', stepper).forEach((btn) => {
        const on = Number(btn.dataset.stage) === pipe.stage;
        btn.classList.toggle('active', on);
        btn.setAttribute('aria-selected', String(on));
      });
      const label = $('#stageLabel');
      if (label) label.textContent = 'stage ' + (pipe.stage + 1) + ' / 5';
      if (rerender !== false) renderPipelineStage();
    }

    function renderPipelineStage() {
      if (!pipe) return;
      const tokens = pipe.tokens;
      const stage = pipe.stage;
      const tokenMarkup = tokens.map((t, i) =>
        '<span class="token-chip"><b>' + esc(t) + '</b><span>id:' + (hashKey(t + ':' + i).slice(0, 5)) + '</span></span>'
      ).join('');

      if (stage === 0) {
        panel.innerHTML =
          '<div class="stage-title">01 · tokenize</div>' +
          '<div class="stage-sub">The text is split into small chunks called tokens. Each token gets a number ID. Real tokenizers use word pieces, not just spaces.</div>' +
          '<div class="token-line">' + tokenMarkup + '</div>' +
          '<div class="stage-note"><strong>' + tokens.length + ' tokens</strong> · the model never sees the raw text. It sees these IDs and looks up a list of numbers (an embedding) for each one.</div>';
        return;
      }

      if (stage === 1) {
        const rows = tokens.slice(0, 4).map((t, ti) => {
          const rand = seeded(parseInt(hashKey(t + ':' + ti), 16));
          const cells = [];
          for (let i = 0; i < 8; i++) {
            const v = (rand() * 2 - 1);
            const alpha = (0.06 + Math.abs(v) * 0.36).toFixed(2);
            const bg = v >= 0 ? 'rgba(126,231,135,' + alpha + ')' : 'rgba(255,123,114,' + alpha + ')';
            cells.push('<span class="embed-cell" style="background:' + bg + '">' + fmt(v, 1) + '</span>');
          }
          return '<div class="embed-row"><span class="embed-word">' + esc(t) + '</span>' + cells.join('') + '</div>';
        }).join('');
        panel.innerHTML =
          '<div class="stage-title">02 · embed</div>' +
          '<div class="stage-sub">Each token ID becomes a list of learned numbers called a vector. A real model may use 4,096 numbers; we show 8.</div>' +
          '<div class="embed-wrap"><div class="embed-table">' + rows + '</div></div>' +
          '<div class="embed-legend"><span>-1</span><i class="embed-gradient"></i><span>+1</span><span style="margin-left:auto">values are illustrative</span></div>' +
          '<div class="stage-note">These number lists give the model a kind of map where related words end up near each other. The model also adds position information, because “dog bites man” is not “man bites dog”.</div>';
        return;
      }

      if (stage === 2) {
        const rand = seeded(parseInt(hashKey(pipe.prompt + ':attn'), 16));
        const weights = tokens.map((t, i) => {
          const base = 0.2 + rand() * 0.8;
          const focus = i === tokens.length - 1 ? 0.55 : i === tokens.length - 2 ? 0.35 : 0;
          return base + focus;
        });
        const sum = weights.reduce((a, b) => a + b, 0) || 1;
        const normalized = weights.map((w) => w / sum);
        const topIndex = normalized.indexOf(Math.max.apply(null, normalized));
        const chips = tokens.map((t, i) =>
          '<span class="attn-token" style="--a:' + normalized[i].toFixed(3) + '"><b>' + esc(t) + '</b><span>' + Math.round(normalized[i] * 100) + '%</span><i></i></span>'
        ).join('');
        panel.innerHTML =
          '<div class="stage-title">03 · attention</div>' +
          '<div class="stage-sub">Each token asks: “which other tokens matter to me?” The scores decide how much information to borrow from each one.</div>' +
          '<div class="attention-list">' + chips + '</div>' +
          '<div class="attn-arrow"><span>strongest link:</span><strong>' + esc(tokens[topIndex] || '—') + '</strong><span>— the current token is taking most of its context from here.</span></div>' +
          '<div class="stage-note">Real transformers run several attention calculations in parallel. The KV cache saves the results for old tokens so the model does not have to redo that work every time.</div>';
        return;
      }

      if (stage === 3) {
        const t = tokens.length;
        panel.innerHTML =
          '<div class="stage-title">04 · transformer layers</div>' +
          '<div class="stage-sub">Attention shares information between tokens. The feed-forward step then transforms each token on its own. Then the model repeats this in a stack.</div>' +
          '<div class="layer-flow">' +
            '<div class="layer-box"><span>SHAPE</span><strong>[' + t + ' × 4096]</strong><small>token vectors</small></div>' +
            '<div class="layer-arrow">→</div>' +
            '<div class="layer-box"><span>BLOCK</span><strong>self-attention</strong><small>share context</small></div>' +
            '<div class="layer-arrow">→</div>' +
            '<div class="layer-box"><span>BLOCK</span><strong>feed-forward</strong><small>transform each token</small></div>' +
            '<div class="layer-arrow">→</div>' +
            '<div class="layer-box"><span>SHAPE</span><strong>[' + t + ' × 4096]</strong><small>updated vectors</small></div>' +
          '</div>' +
          '<div class="layer-stack"><span>shortcuts + normalising</span><strong>× 32 layers</strong></div>' +
          '<div class="stage-note">This is where most of the matrix math happens — the part that runs on <strong>tensor cores, NPUs, and GPUs</strong>. Attention also moves a lot of data, which is why long conversations are expensive.</div>';
        return;
      }

      const candidates = pipe.candidates.length ? pipe.candidates : FALLBACK_NEXT;
      const max = candidates[0][1] || 1;
      const sampled = candidates[0][0];
      panel.innerHTML =
        '<div class="stage-title">05 · output</div>' +
        '<div class="stage-sub">The final vector becomes a score for every possible next token. Those scores are turned into probabilities, and the model picks one.</div>' +
        '<div class="outputs">' + candidates.map((c, i) =>
          '<div class="out-row' + (i === 0 ? ' top' : '') + '"><span class="out-token">' + esc(c[0]) + '</span><div class="out-track"><div class="out-fill" data-w="' + (c[1] / max * 100) + '"></div></div><span class="out-pct">' + Math.round(c[1] * 100) + '%</span></div>'
        ).join('') + '</div>' +
        '<div class="out-foot"><span class="sampled">sampled → ' + esc(sampled) + '</span><span>then append it to the prompt and repeat</span></div>' +
        '<div class="stage-note">This loop — predict, pick, add, repeat — is how a language model writes a sentence. The numbers here are simplified; the overall process is real.</div>';
      requestAnimationFrame(() => {
        $$('.out-fill', panel).forEach((fill) => { fill.style.width = (fill.dataset.w || 0) + '%'; });
      });
    }

    function clearAuto() {
      if (pipeTimer) { clearTimeout(pipeTimer); pipeTimer = null; }
    }

    function run() {
      clearAuto();
      const text = input.value.trim() || 'the cat sat on the';
      input.value = text;
      if (!pipe) return;
      pipe.prompt = text;
      pipe.tokens = tokenizePrompt(text);
      pipe.candidates = nextCandidates(text, pipe.tokens);
      if (!pipe.tokens.length) {
        toast('nothing to tokenize', 'Type a prompt first.', 'warn');
        return;
      }
      setStage(0);
      if (soundOn) beep('start');
      if (reduceMotion) return;
      const advance = (stage) => {
        pipeTimer = setTimeout(() => {
          if (stage >= 4) { pipeTimer = null; return; }
          setStage(stage + 1);
          advance(stage + 1);
        }, 1350);
      };
      advance(0);
    }

    runBtn.addEventListener('click', run);
    input.addEventListener('keydown', (e) => { if (e.key === 'Enter') { e.preventDefault(); run(); } });
    $$('.prompt-examples [data-prompt]').forEach((btn) => {
      btn.addEventListener('click', () => {
        input.value = btn.dataset.prompt;
        run();
      });
    });
    stepper.addEventListener('click', (e) => {
      const btn = e.target.closest('[data-stage]');
      if (!btn) return;
      clearAuto();
      setStage(Number(btn.dataset.stage));
      if (soundOn) beep('click');
    });
    const prev = $('#stagePrev');
    const next = $('#stageNext');
    if (prev) prev.addEventListener('click', () => { clearAuto(); setStage(pipe.stage - 1); });
    if (next) next.addEventListener('click', () => { clearAuto(); setStage(pipe.stage + 1); });

    // initial state
    pipe.prompt = input.value.trim() || 'the cat sat on the';
    pipe.tokens = tokenizePrompt(pipe.prompt);
    pipe.candidates = nextCandidates(pipe.prompt, pipe.tokens);
    setStage(0);
  }

  /* ----------------------------------------------------------
     Lab 07 — tiny neural network
     ---------------------------------------------------------- */
  function initNetLab() {
    const svg = $('#netSvg');
    const canvas = $('#boundary');
    if (!svg || !canvas) return;
    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    const nx1 = $('#nx1');
    const nx2 = $('#nx2');
    const trainBtn = $('#trainNet');
    const resetBtn = $('#resetNet');
    const netNote = $('#netNote');
    const NS = 'http://www.w3.org/2000/svg';

    const IN = [{ x: 72, y: 126 }, { x: 72, y: 214 }];
    const HID = [{ x: 288, y: 66 }, { x: 288, y: 132 }, { x: 288, y: 198 }, { x: 288, y: 264 }];
    const OUT = { x: 500, y: 166 };

    let W1, b1, W2, b2, data = [], epoch = 0, training = false;
    const els = { inLines: [], outLines: [], inNodes: [], hidNodes: [], outNode: null, inVals: [], outVal: null };

    function svgEl(tag, attrs) {
      const el = document.createElementNS(NS, tag);
      if (attrs) Object.keys(attrs).forEach((k) => el.setAttribute(k, attrs[k]));
      return el;
    }

    function makeData() {
      function gauss(mean, sd) {
        let u = 0, v = 0;
        while (u === 0) u = Math.random();
        while (v === 0) v = Math.random();
        return mean + sd * Math.sqrt(-2 * Math.log(u)) * Math.cos(2 * Math.PI * v);
      }
      const rows = [];
      for (let i = 0; i < 100; i++) rows.push({ x1: clamp(gauss(0.30, 0.105), 0.03, 0.97), x2: clamp(gauss(0.36, 0.105), 0.03, 0.97), y: 0 });
      for (let i = 0; i < 100; i++) rows.push({ x1: clamp(gauss(0.70, 0.105), 0.03, 0.97), x2: clamp(gauss(0.68, 0.105), 0.03, 0.97), y: 1 });
      return rows;
    }

    function initWeights() {
      W1 = [[0, 0], [0, 0], [0, 0], [0, 0]].map(() => [(Math.random() * 2 - 1) * 1.1, (Math.random() * 2 - 1) * 1.1]);
      b1 = [0, 0, 0, 0];
      W2 = [(Math.random() * 2 - 1) * 1.2, (Math.random() * 2 - 1) * 1.2, (Math.random() * 2 - 1) * 1.2, (Math.random() * 2 - 1) * 1.2];
      b2 = 0;
    }

    function sigmoid(z) {
      if (z > 40) return 1;
      if (z < -40) return 0;
      return 1 / (1 + Math.exp(-z));
    }

    function forward(x1, x2) {
      const h = [0, 0, 0, 0];
      for (let j = 0; j < 4; j++) h[j] = Math.tanh(W1[j][0] * x1 + W1[j][1] * x2 + b1[j]);
      let z = b2;
      for (let j = 0; j < 4; j++) z += W2[j] * h[j];
      return { h, p: sigmoid(z) };
    }

    function accuracy() {
      if (!data.length) return 0;
      let ok = 0;
      data.forEach((d) => { if ((forward(d.x1, d.x2).p >= 0.5 ? 1 : 0) === d.y) ok++; });
      return ok / data.length;
    }

    function buildSvg() {
      svg.innerHTML = '';
      const defs = svgEl('defs');
      const grad = svgEl('radialGradient', { id: 'netGlow', cx: '50%', cy: '50%', r: '50%' });
      grad.appendChild(svgEl('stop', { offset: '0%', 'stop-color': '#7ee787', 'stop-opacity': '.25' }));
      grad.appendChild(svgEl('stop', { offset: '100%', 'stop-color': '#7ee787', 'stop-opacity': '0' }));
      defs.appendChild(grad);
      svg.appendChild(defs);

      const labels = [
        ['input', 72], ['hidden · tanh', 288], ['output · sigmoid', 500]
      ];
      labels.forEach(([text, x]) => {
        const t = svgEl('text', { x: x, y: 28, 'text-anchor': 'middle', fill: '#5b7086', 'font-size': '8', 'font-family': 'JetBrains Mono, monospace', 'letter-spacing': '.08em' });
        t.textContent = text;
        svg.appendChild(t);
      });
      const w1l = svgEl('text', { x: 180, y: 48, 'text-anchor': 'middle', fill: '#384e63', 'font-size': '7', 'font-family': 'JetBrains Mono, monospace' });
      w1l.textContent = 'W₁';
      svg.appendChild(w1l);
      const w2l = svgEl('text', { x: 394, y: 48, 'text-anchor': 'middle', fill: '#384e63', 'font-size': '7', 'font-family': 'JetBrains Mono, monospace' });
      w2l.textContent = 'W₂';
      svg.appendChild(w2l);

      const lineG = svgEl('g');
      for (let j = 0; j < 4; j++) {
        for (let i = 0; i < 2; i++) {
          const line = svgEl('line', { x1: IN[i].x, y1: IN[i].y, x2: HID[j].x, y2: HID[j].y, stroke: 'rgba(126,231,135,.3)', 'stroke-width': '1', 'stroke-linecap': 'round' });
          lineG.appendChild(line);
          els.inLines.push({ el: line, j: j, i: i });
        }
      }
      for (let j = 0; j < 4; j++) {
        const line = svgEl('line', { x1: HID[j].x, y1: HID[j].y, x2: OUT.x, y2: OUT.y, stroke: 'rgba(126,231,135,.3)', 'stroke-width': '1', 'stroke-linecap': 'round' });
        lineG.appendChild(line);
        els.outLines.push({ el: line, j: j });
      }
      svg.appendChild(lineG);

      const nodeG = svgEl('g');
      const layerColors = { input: '#67d8ef', hidden: '#c297ff', output: '#7ee787' };

      IN.forEach((p, i) => {
        const c = svgEl('circle', { cx: p.x, cy: p.y, r: 18, fill: 'rgba(103,216,239,.12)', stroke: 'rgba(103,216,239,.55)', 'stroke-width': '1.4' });
        nodeG.appendChild(c);
        els.inNodes.push(c);
        const lab = svgEl('text', { x: p.x, y: p.y + 4, 'text-anchor': 'middle', fill: '#d7e2ee', 'font-size': '10', 'font-family': 'JetBrains Mono, monospace' });
        lab.textContent = 'x' + (i + 1);
        nodeG.appendChild(lab);
        const val = svgEl('text', { x: p.x, y: p.y + 33, 'text-anchor': 'middle', fill: '#67d8ef', 'font-size': '7', 'font-family': 'JetBrains Mono, monospace' });
        val.textContent = '0.00';
        nodeG.appendChild(val);
        els.inVals.push(val);
      });

      HID.forEach((p, j) => {
        const c = svgEl('circle', { cx: p.x, cy: p.y, r: 15, fill: 'rgba(194,151,255,.12)', stroke: 'rgba(194,151,255,.45)', 'stroke-width': '1.2' });
        nodeG.appendChild(c);
        els.hidNodes.push(c);
      });

      const oc = svgEl('circle', { cx: OUT.x, cy: OUT.y, r: 23, fill: 'rgba(126,231,135,.12)', stroke: 'rgba(126,231,135,.55)', 'stroke-width': '1.5' });
      nodeG.appendChild(oc);
      els.outNode = oc;
      const olab = svgEl('text', { x: OUT.x, y: OUT.y + 4, 'text-anchor': 'middle', fill: '#d7e2ee', 'font-size': '9', 'font-family': 'JetBrains Mono, monospace' });
      olab.textContent = 'P(B)';
      nodeG.appendChild(olab);
      const oval = svgEl('text', { x: OUT.x, y: OUT.y + 40, 'text-anchor': 'middle', fill: '#7ee787', 'font-size': '8', 'font-family': 'JetBrains Mono, monospace' });
      oval.textContent = '0.50';
      nodeG.appendChild(oval);
      els.outVal = oval;

      svg.appendChild(nodeG);

      const note1 = svgEl('text', { x: 72, y: 260, 'text-anchor': 'middle', fill: '#384e63', 'font-size': '7', 'font-family': 'JetBrains Mono, monospace' });
      note1.textContent = 'raw features';
      svg.appendChild(note1);
      const note2 = svgEl('text', { x: 288, y: 300, 'text-anchor': 'middle', fill: '#384e63', 'font-size': '7', 'font-family': 'JetBrains Mono, monospace' });
      note2.textContent = '4 hidden neurons';
      svg.appendChild(note2);
      const note3 = svgEl('text', { x: 500, y: 222, 'text-anchor': 'middle', fill: '#384e63', 'font-size': '7', 'font-family': 'JetBrains Mono, monospace' });
      note3.textContent = 'class B probability';
      svg.appendChild(note3);
    }

    function drawNetwork() {
      const x1 = Number(nx1.value);
      const x2 = Number(nx2.value);
      const { h, p } = forward(x1, x2);

      els.inVals[0].textContent = fmt(x1, 2);
      els.inVals[1].textContent = fmt(x2, 2);
      els.outVal.textContent = fmt(p, 2);

      els.inNodes.forEach((node, i) => {
        const v = i === 0 ? x1 : x2;
        node.setAttribute('fill', 'rgba(103,216,239,' + (0.08 + v * 0.34).toFixed(2) + ')');
      });
      els.hidNodes.forEach((node, j) => {
        const v = h[j];
        const a = (0.08 + Math.abs(v) * 0.34).toFixed(2);
        node.setAttribute('fill', v >= 0 ? 'rgba(126,231,135,' + a + ')' : 'rgba(255,123,114,' + a + ')');
      });
      els.outNode.setAttribute('fill', 'rgba(126,231,135,' + (0.08 + p * 0.36).toFixed(2) + ')');

      els.inLines.forEach(({ el, j, i }) => {
        const w = W1[j][i];
        const a = (0.16 + Math.min(0.62, Math.abs(w) * 0.42)).toFixed(2);
        el.setAttribute('stroke', w >= 0 ? 'rgba(126,231,135,' + a + ')' : 'rgba(255,123,114,' + a + ')');
        el.setAttribute('stroke-width', (0.6 + Math.min(3.2, Math.abs(w) * 1.9)).toFixed(2));
      });
      els.outLines.forEach(({ el, j }) => {
        const w = W2[j];
        const a = (0.16 + Math.min(0.65, Math.abs(w) * 0.3)).toFixed(2);
        el.setAttribute('stroke', w >= 0 ? 'rgba(126,231,135,' + a + ')' : 'rgba(255,123,114,' + a + ')');
        el.setAttribute('stroke-width', (0.7 + Math.min(4, Math.abs(w) * 1.35)).toFixed(2));
      });

      $('#nx1Out').textContent = fmt(x1, 2);
      $('#nx2Out').textContent = fmt(x2, 2);
      $('#netProb').textContent = fmt(p, 2);
      const cls = p >= 0.65 ? 'confident class B' : p >= 0.53 ? 'leaning class B' : p <= 0.35 ? 'confident class A' : p <= 0.47 ? 'leaning class A' : 'uncertain';
      $('#netClass').textContent = cls;
      $('#netEpoch').textContent = 'round ' + epoch;
      $('#netAcc').textContent = 'correct ' + (data.length ? Math.round(accuracy() * 100) + '%' : '—');
      drawBoundary(x1, x2);
    }

    function drawBoundary(markerX, markerY) {
      const w = canvas.width;
      const h = canvas.height;
      ctx.clearRect(0, 0, w, h);
      ctx.fillStyle = '#070c12';
      ctx.fillRect(0, 0, w, h);

      const cell = 12;
      for (let x = 0; x < w; x += cell) {
        for (let y = 0; y < h; y += cell) {
          const fx = (x + cell / 2) / w;
          const fy = 1 - (y + cell / 2) / h;
          const p = forward(fx, fy).p;
          const conf = Math.abs(p - 0.5) * 2;
          const alpha = (0.035 + conf * 0.16).toFixed(3);
          ctx.fillStyle = p >= 0.5 ? 'rgba(126,231,135,' + alpha + ')' : 'rgba(103,216,239,' + alpha + ')';
          ctx.fillRect(x, y, cell, cell);
        }
      }

      ctx.strokeStyle = 'rgba(255,255,255,.035)';
      ctx.lineWidth = 1;
      for (let x = 0; x <= w; x += 64) { ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke(); }
      for (let y = 0; y <= h; y += 60) { ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(w, y); ctx.stroke(); }

      data.forEach((d) => {
        ctx.beginPath();
        ctx.arc(d.x1 * w, (1 - d.x2) * h, 2.7, 0, Math.PI * 2);
        ctx.fillStyle = d.y === 1 ? 'rgba(126,231,135,.7)' : 'rgba(103,216,239,.7)';
        ctx.fill();
      });

      if (markerX != null && markerY != null) {
        const mx = markerX * w;
        const my = (1 - markerY) * h;
        ctx.beginPath();
        ctx.arc(mx, my, 6, 0, Math.PI * 2);
        ctx.strokeStyle = '#f2f8ff';
        ctx.lineWidth = 1.4;
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(mx, my, 2, 0, Math.PI * 2);
        ctx.fillStyle = '#f2f8ff';
        ctx.fill();
      }

      ctx.fillStyle = 'rgba(127,147,168,.65)';
      ctx.font = '10px JetBrains Mono, monospace';
      ctx.textAlign = 'left';
      ctx.fillText('x₁ →', w - 44, h - 10);
      ctx.save();
      ctx.translate(12, 42);
      ctx.rotate(-Math.PI / 2);
      ctx.fillText('x₂ →', 0, 0);
      ctx.restore();
    }

    async function train() {
      if (training) return;
      training = true;
      trainBtn.disabled = true;
      resetBtn.disabled = true;
      trainBtn.textContent = 'training…';
      const epochs = 400;
      const lr = 0.4;
      const N = data.length;

      for (let e = 0; e < epochs; e++) {
        const dW1 = [[0, 0], [0, 0], [0, 0], [0, 0]];
        const db1 = [0, 0, 0, 0];
        const dW2 = [0, 0, 0, 0];
        let db2 = 0;

        for (let s = 0; s < N; s++) {
          const d = data[s];
          const { h, p } = forward(d.x1, d.x2);
          const dz2 = p - d.y;
          for (let j = 0; j < 4; j++) {
            dW2[j] += dz2 * h[j];
            const dh = W2[j] * dz2 * (1 - h[j] * h[j]);
            dW1[j][0] += dh * d.x1;
            dW1[j][1] += dh * d.x2;
            db1[j] += dh;
          }
          db2 += dz2;
        }

        for (let j = 0; j < 4; j++) {
          W2[j] -= (lr * dW2[j]) / N;
          b2 -= (lr * db2) / N;
          W1[j][0] -= (lr * dW1[j][0]) / N;
          W1[j][1] -= (lr * dW1[j][1]) / N;
          b1[j] -= (lr * db1[j]) / N;
        }

        epoch = e + 1;
        if (epoch % 20 === 0) {
          drawNetwork();
          drawBoundary(Number(nx1.value), Number(nx2.value));
          await sleep(8);
        }
      }

      training = false;
      trainBtn.disabled = false;
      resetBtn.disabled = false;
      trainBtn.textContent = 'train the network';
      const acc = Math.round(accuracy() * 100);
      netNote.textContent = 'Training complete. The network now sorts the two groups correctly ' + acc + '% of the time. Its weights were adjusted a little on every round.';
      toast('model trained', acc + '% correct · 400 rounds · 200 samples', 'success');
      if (soundOn) beep('win');
      drawNetwork();
    }

    function resetAll() {
      if (training) return;
      epoch = 0;
      initWeights();
      data = makeData();
      netNote.textContent = 'The weights start out random, so the boundary is a mess. Click train and watch the network adjust itself around the two groups of points.';
      drawNetwork();
      if (nx1) nx1.value = '0.62';
      if (nx2) nx2.value = '0.70';
      drawNetwork();
      if (soundOn) beep('click');
    }

    buildSvg();
    initWeights();
    data = makeData();
    drawNetwork();

    [nx1, nx2].forEach((el) => el.addEventListener('input', () => {
      drawNetwork();
      if (soundOn) beep('click');
    }));
    trainBtn.addEventListener('click', train);
    resetBtn.addEventListener('click', resetAll);
  }

  /* ----------------------------------------------------------
     Lab 08 — algorithm ↔ hardware match
     ---------------------------------------------------------- */
  const MATCH_PAIRS = [
    { id: 'matmul', left: 'Multiplying big grids of numbers', right: 'Tensor cores / math arrays' },
    { id: 'attn', left: 'Attention in a long chat', right: 'Fast memory + KV cache' },
    { id: 'pixels', left: 'Filtering an image', right: 'Thousands of GPU lanes' },
    { id: 'branch', left: 'Code full of if/else decisions', right: 'CPU decision-making' },
    { id: 'storage', left: 'Stored training data', right: 'SSD / cloud storage' },
    { id: 'int8', left: 'AI using small INT8 numbers', right: 'NPU built for small numbers' }
  ];

  function initMatchLab() {
    const left = $('#matchLeft');
    const right = $('#matchRight');
    const status = $('#matchStatus');
    const reset = $('#matchReset');
    if (!left || !right || !status || !reset) return;

    let selected = null;
    let matched = new Set();
    let misses = 0;

    function shuffle(arr) {
      const a = arr.slice();
      for (let i = a.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        const t = a[i]; a[i] = a[j]; a[j] = t;
      }
      return a;
    }

    function paint() {
      status.textContent = matched.size + ' / ' + MATCH_PAIRS.length + ' matched · ' + misses + ' misses';
      if (matched.size === MATCH_PAIRS.length) {
        status.innerHTML = '<span style="color:var(--green)">✓ 6 / 6 — perfect match. Algorithms and silicon, connected.</span>';
      }
    }

    function build() {
      selected = null;
      matched = new Set();
      misses = 0;
      const rightOrder = shuffle(MATCH_PAIRS);
      left.innerHTML = MATCH_PAIRS.map((p) =>
        '<button type="button" class="match-btn" data-pair="' + p.id + '" data-side="left" aria-pressed="false"><span class="m-dot"></span>' + esc(p.left) + '</button>'
      ).join('');
      right.innerHTML = rightOrder.map((p) =>
        '<button type="button" class="match-btn" data-pair="' + p.id + '" data-side="right"><span class="m-dot"></span>' + esc(p.right) + '</button>'
      ).join('');
      paint();

      $$('.match-btn[data-side="left"]', left).forEach((btn) => {
        btn.addEventListener('click', () => {
          if (matched.has(btn.dataset.pair)) return;
          $$('.match-btn[data-side="left"]', left).forEach((b) => {
            b.classList.remove('selected');
            b.setAttribute('aria-pressed', 'false');
          });
          selected = btn.dataset.pair;
          btn.classList.add('selected');
          btn.setAttribute('aria-pressed', 'true');
          if (soundOn) beep('click');
        });
      });

      $$('.match-btn[data-side="right"]', right).forEach((btn) => {
        btn.addEventListener('click', () => {
          if (matched.has(btn.dataset.pair)) return;
          if (!selected) {
            toast('pick a job first', 'Choose an item on the left, then its hardware match on the right.', 'warn');
            return;
          }
          if (btn.dataset.pair === selected) {
            matched.add(selected);
            const leftBtn = $('.match-btn[data-pair="' + selected + '"][data-side="left"]', left);
            if (leftBtn) {
              leftBtn.classList.remove('selected');
              leftBtn.classList.add('matched');
              leftBtn.disabled = true;
              leftBtn.setAttribute('aria-pressed', 'false');
            }
            btn.classList.add('matched');
            btn.disabled = true;
            selected = null;
            paint();
            if (soundOn) beep('ok');
            if (matched.size === MATCH_PAIRS.length) {
              confetti(55);
              if (soundOn) beep('win');
            }
          } else {
            misses += 1;
            btn.classList.add('wrong');
            paint();
            beep('bad');
            setTimeout(() => btn.classList.remove('wrong'), 450);
          }
        });
      });
    }

    reset.addEventListener('click', () => { build(); if (soundOn) beep('click'); });
    build();
  }

  /* ----------------------------------------------------------
     Boot
     ---------------------------------------------------------- */
  function boot() {
    initPowerLab();
    initBandwidthLab();
    initHierarchyLab();
    initBudgetLab();
    initRaceLab();
    initPipelineLab();
    initNetLab();
    initMatchLab();

    ['m4', 'm5', 'm6'].forEach((id) => {
      const mount = $('[data-quiz-mount="' + id + '"]');
      if (mount) mountQuiz(mount, id);
    });

    renderProgress();
    initGate();
  }

  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', boot);
  else boot();

})();

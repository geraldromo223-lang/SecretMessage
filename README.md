<title>I Miss You</title>
<meta name="claude:viewport-fit-sides" content="cover">
<style>
  /* Layout: one full-screen night sky; a heart beats in the upper middle, the note sits beneath it. */
  :root {
    --bg: #0b0410;
    --bg-glow: #1d0816;
    --heart-top: #ff6b88;
    --heart-bottom: #c4123b;
    --glow: #ff2d55;
    --note: #ff9bb0;
    --muted: #8a5a6a;
    --msg: #ffd0da;
    --dot: #3a1e2b;
    --font-display: "Caveat", "Segoe Script", "Bradley Hand", cursive;
    --font-body: "Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
    color-scheme: dark;
  }
  * { box-sizing: border-box; }
  html, body { height: 100%; }
  body {
    margin: 0;
    background: radial-gradient(ellipse at 50% 38%, var(--bg-glow) 0%, var(--bg) 65%);
    background-color: var(--bg);
    color: var(--note);
    font-family: var(--font-body);
    overflow: hidden;
  }
  canvas#sky {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
    touch-action: manipulation;
    cursor: pointer;
  }
  .note {
    position: fixed;
    left: 0;
    right: 0;
    bottom: 0;
    padding-block: 0 calc(5vh + env(safe-area-inset-bottom, 0px));
    padding-left: max(16px, env(safe-area-inset-left, 0px));
    padding-right: max(16px, env(safe-area-inset-right, 0px));
    text-align: center;
    pointer-events: none;
  }
  .note h1 {
    margin: 0;
    font-family: var(--font-display);
    font-weight: 700;
    font-size: clamp(2.6rem, 9vw, 4.4rem);
    line-height: 1.05;
    letter-spacing: 0.01em;
    color: var(--note);
    text-shadow: 0 0 24px rgba(255, 45, 85, 0.45);
    text-wrap: balance;
    animation: rise 1.6s ease-out 0.4s backwards;
  }
  .note h1 svg {
    width: 0.6em;
    height: 0.6em;
    vertical-align: -0.04em;
    margin-left: 0.15em;
    fill: var(--heart-top);
  }
  .note p {
    margin: 0.9rem 0 0;
    font-size: 0.8rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--muted);
    animation: rise 1.6s ease-out 1.6s backwards;
    transition: opacity 0.8s;
  }
  .note p.gone { opacity: 0; }
  .msg {
    margin: 1rem auto 0;
    max-width: 28rem;
    min-height: 5.2rem;
    font-family: var(--font-display);
    font-weight: 700;
    font-size: clamp(1.5rem, 5.6vw, 2.1rem);
    line-height: 1.15;
    color: var(--msg);
    text-wrap: balance;
    transition: opacity 0.26s, transform 0.26s;
  }
  .msg.swap { opacity: 0; transform: translateY(6px); }
  .dots {
    display: flex;
    justify-content: center;
    gap: 7px;
    margin-top: 0.8rem;
  }
  .dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: var(--dot);
    transition: background 0.3s, transform 0.3s;
  }
  .dot.seen { background: var(--muted); }
  .dot.on { background: var(--heart-top); transform: scale(1.5); }
  @keyframes rise {
    from { opacity: 0; transform: translateY(10px); }
  }
  @media (prefers-reduced-motion: reduce) {
    .note h1, .note p { animation: none; }
  }
</style>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Caveat:wght@700&family=Inter:wght@400;500&display=swap">

<canvas id="sky" aria-label="A heart that beats. Tap it for more hearts."></canvas>
<div class="note">
  <h1>I miss you<svg viewBox="0 0 32 29" aria-hidden="true"><path d="M16 29C-8 12 5-6 16 5 27-6 40 12 16 29z"/></svg></h1>
  <div class="msg" id="msg" aria-live="polite"></div>
  <div class="dots" id="dots" aria-hidden="true"></div>
  <p id="hint">tap the heart</p>
</div>

<script>
(function () {
  var canvas = document.getElementById("sky");
  var ctx = canvas.getContext("2d");
  var hint = document.getElementById("hint");
  var reduce = window.matchMedia && matchMedia("(prefers-reduced-motion: reduce)").matches;

  var W = 0, H = 0, dpr = 1;
  var stars = [], floaters = [], ripples = [];
  var outline = [];

  // Unit heart curve: x = 16 sin^3 t, y = 13 cos t - 5 cos 2t - 2 cos 3t - cos 4t
  for (var i = 0; i <= 240; i++) {
    var t = (Math.PI * 2 * i) / 240;
    outline.push([
      16 * Math.pow(Math.sin(t), 3),
      13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t)
    ]);
  }

  function rand(a, b) { return a + Math.random() * (b - a); }

  function resize() {
    dpr = Math.min(window.devicePixelRatio || 1, 2);
    W = window.innerWidth;
    H = window.innerHeight;
    canvas.width = Math.round(W * dpr);
    canvas.height = Math.round(H * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    var count = Math.round((W * H) / 9000);
    stars = [];
    for (var s = 0; s < count; s++) {
      stars.push({ x: Math.random() * W, y: Math.random() * H, r: rand(0.4, 1.5), p: rand(0, 6.28), v: rand(0.4, 1.4) });
    }
  }

  function heartGeom() {
    var s = Math.min(W * 0.46, H * 0.34) / 32;
    return { s: s, cx: W / 2, cy: H * 0.34 + 2.5 * s };
  }

  function tracePath(cx, cy, s) {
    ctx.beginPath();
    for (var i = 0; i < outline.length; i++) {
      var x = cx + outline[i][0] * s;
      var y = cy - outline[i][1] * s;
      if (i === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
    }
    ctx.closePath();
  }

  function pulse(t, c) { var d = (t - c) / 0.05; return Math.exp(-d * d); }

  function spawnFloater(x, y, burst) {
    floaters.push({
      x: x, y: y,
      vx: burst ? rand(-2.2, 2.2) : rand(-0.25, 0.25),
      vy: burst ? rand(-3.2, -1.2) : rand(-1.1, -0.5),
      size: burst ? rand(5, 11) : rand(3, 8),
      life: 0,
      max: burst ? rand(80, 130) : rand(260, 420),
      sway: rand(0, 6.28)
    });
  }

  function miniHeart(x, y, size, alpha) {
    ctx.save();
    ctx.translate(x, y);
    ctx.scale(size / 16, -size / 16);
    ctx.globalAlpha = alpha;
    ctx.fillStyle = "#ff5c7a";
    ctx.beginPath();
    for (var i = 0; i < outline.length; i += 4) {
      var p = outline[i];
      if (i === 0) ctx.moveTo(p[0], p[1] - 2.5); else ctx.lineTo(p[0], p[1] - 2.5);
    }
    ctx.closePath();
    ctx.fill();
    ctx.restore();
  }

  var last = performance.now();
  var cycle = 1.5;       // seconds per heartbeat
  var prevPhase = 1;
  var clock = 0;

  function frame(now) {
    var dt = Math.min((now - last) / 1000, 0.05);
    last = now;
    clock += reduce ? 0 : dt;

    ctx.clearRect(0, 0, W, H);

    // Stars
    for (var i = 0; i < stars.length; i++) {
      var st = stars[i];
      var tw = reduce ? 0.7 : 0.45 + 0.55 * Math.sin(clock * st.v + st.p);
      ctx.globalAlpha = 0.15 + 0.5 * tw;
      ctx.fillStyle = "#ffd6e0";
      ctx.beginPath();
      ctx.arc(st.x, st.y, st.r, 0, 6.2832);
      ctx.fill();
    }
    ctx.globalAlpha = 1;

    // Heartbeat: a quick "lub" then a softer "dub"
    var phase = (clock % cycle) / cycle;
    var beat = reduce ? 0 : pulse(phase, 0.04) + 0.6 * pulse(phase, 0.24);
    if (!reduce && phase < prevPhase) ripples.push({ age: 0 });
    prevPhase = phase;

    var g = heartGeom();
    var scale = g.s * (1 + 0.075 * beat);

    // Ripples
    for (var r = ripples.length - 1; r >= 0; r--) {
      var rp = ripples[r];
      rp.age += dt;
      var k = rp.age / 1.6;
      if (k >= 1) { ripples.splice(r, 1); continue; }
      ctx.save();
      ctx.globalAlpha = 0.35 * (1 - k);
      ctx.strokeStyle = "#ff3d63";
      ctx.lineWidth = 2;
      tracePath(g.cx, g.cy, g.s * (1.05 + k * 0.7));
      ctx.stroke();
      ctx.restore();
    }

    // Heart body with glow
    ctx.save();
    ctx.shadowColor = "rgba(255, 45, 85, 0.9)";
    ctx.shadowBlur = (30 + 40 * beat) * (W < 500 ? 0.6 : 1);
    var grad = ctx.createLinearGradient(0, g.cy - 17 * scale, 0, g.cy + 13 * scale);
    grad.addColorStop(0, "#ff6b88");
    grad.addColorStop(1, "#c4123b");
    ctx.fillStyle = grad;
    tracePath(g.cx, g.cy, scale);
    ctx.fill();
    ctx.restore();

    // Soft highlight on the upper left lobe
    ctx.save();
    ctx.globalAlpha = 0.28;
    ctx.fillStyle = "#fff";
    ctx.beginPath();
    ctx.ellipse(g.cx - 8.2 * scale, g.cy - 8.6 * scale, 2.6 * scale, 1.5 * scale, -0.6, 0, 6.2832);
    ctx.fill();
    ctx.restore();

    // Floating hearts
    if (!reduce && Math.random() < 0.05) spawnFloater(rand(0, W), H + 10, false);
    for (var f = floaters.length - 1; f >= 0; f--) {
      var fl = floaters[f];
      fl.life++;
      fl.x += fl.vx + Math.sin(fl.life * 0.03 + fl.sway) * 0.25;
      fl.y += fl.vy;
      fl.vy += fl.max < 200 ? 0.03 : 0; // bursts slow and fall slightly
      var a = Math.sin(Math.PI * (fl.life / fl.max));
      if (fl.life >= fl.max) { floaters.splice(f, 1); continue; }
      miniHeart(fl.x, fl.y, fl.size, Math.max(0, a) * 0.8);
    }
    ctx.globalAlpha = 1;

    requestAnimationFrame(frame);
  }

  var messages = [
    "I miss you so much.",
    "I miss our bonding. Kahit simple lang, ikaw pa rin ang favorite kong kasama.",
    "I miss your smell. Yung amoy na parang home.",
    "I miss our cuddles. Tahimik lang tayo, pero buo na yung araw ko.",
    "I miss when we were laughing together. Yung tawang hindi na mapigilan.",
    "I miss the little things. Yung kulitan at kwentuhan natin hanggang antukin.",
    "Thank you for every memory. I'm really glad it was you."
  ];
  var msgEl = document.getElementById("msg");
  var dotsEl = document.getElementById("dots");
  var idx = -1;
  var seen = {};
  messages.forEach(function () {
    var d = document.createElement("span");
    d.className = "dot";
    dotsEl.appendChild(d);
  });

  function nextMessage() {
    idx = (idx + 1) % messages.length;
    seen[idx] = true;
    var text = messages[idx];
    var dots = dotsEl.children;
    for (var i = 0; i < dots.length; i++) {
      dots[i].className = "dot" + (seen[i] ? " seen" : "") + (i === idx ? " on" : "");
    }
    msgEl.classList.add("swap");
    setTimeout(function () {
      msgEl.textContent = text;
      msgEl.classList.remove("swap");
    }, reduce ? 0 : 260);
  }

  canvas.addEventListener("pointerdown", function (e) {
    var g = heartGeom();
    var dx = (e.clientX - g.cx) / (16 * g.s);
    var dy = (e.clientY - (g.cy - 2.5 * g.s)) / (15 * g.s);
    if (Math.abs(dx) < 1.15 && Math.abs(dy) < 1.15) {
      for (var n = 0; n < 16; n++) spawnFloater(e.clientX, e.clientY, true);
      ripples.push({ age: 0 });
      if (hint) hint.classList.add("gone");
      nextMessage();
    }
  });

  window.addEventListener("resize", resize);
  resize();
  requestAnimationFrame(frame);
})();
</script>

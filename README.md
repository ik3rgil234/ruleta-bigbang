[ruleta (1).html](https://github.com/user-attachments/files/25746506/ruleta.1.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Ruleta Espacial 🍦</title>
<link href="https://fonts.googleapis.com/css2?family=Fredoka+One&family=Nunito:wght@400;700;900&display=swap" rel="stylesheet"/>
<style>
  :root {
    --yellow: #FFD23F;
    --yellow-dark: #F5B800;
    --purple: #7B4FD4;
    --purple-dark: #5A35A8;
    --black: #1A1025;
    --white: #FFFDF0;
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--yellow);
    font-family: 'Nunito', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
  }

  /* Corner doodles */
  .deco { position: fixed; pointer-events: none; z-index: 0; color: var(--black); font-weight: 900; opacity: 0.8; }
  .d1 { top: 10px; left: 8px;   font-size: 64px; transform: rotate(-8deg); }
  .d2 { top: 10px; right: 8px;  font-size: 60px; transform: rotate(6deg); }
  .d3 { bottom: 70px; left: 6px;  font-size: 64px; transform: rotate(14deg); }
  .d4 { bottom: 60px; right: 6px; font-size: 60px; transform: rotate(-10deg); }

  .star { position: fixed; pointer-events: none; z-index: 0; color: #ffffff; opacity: 0.45; font-size: 18px; }

  .page {
    position: relative; z-index: 1;
    max-width: 460px; margin: 0 auto;
    padding: 28px 20px 72px;
    display: flex; flex-direction: column; align-items: center; gap: 20px;
  }

  /* Header */
  .mascot { font-size: 68px; animation: float 3s ease-in-out infinite; display: block; text-align: center; }
  @keyframes float {
    0%,100%{ transform: translateY(0) rotate(-4deg); }
    50%    { transform: translateY(-14px) rotate(4deg); }
  }

  h1 {
    font-family: 'Fredoka One', sans-serif;
    font-size: clamp(28px, 8vw, 42px);
    color: #ffffff;
    text-shadow: 3px 3px 0 var(--black);
    -webkit-text-stroke: 1px var(--black);
    text-transform: uppercase;
    text-align: center;
    line-height: 1.1;
  }

  .sub {
    font-size: 13px; font-weight: 700; color: #ffffff;
    text-align: center; line-height: 1.5;
  }

  .spins-badge {
    background: var(--black); color: var(--yellow);
    font-family: 'Fredoka One', sans-serif; font-size: 15px;
    padding: 8px 24px; border-radius: 100px; letter-spacing: 1px;
  }

  /* Wheel */
  .wheel-wrap {
    position: relative;
    display: flex; align-items: center; justify-content: center;
  }

  .wheel-wrap::before {
    content: '';
    position: absolute;
    width: 316px; height: 316px;
    border-radius: 50%;
    border: 7px dashed rgba(26,16,37,0.18);
    animation: spin-slow 22s linear infinite;
  }
  @keyframes spin-slow { to { transform: rotate(360deg); } }

  canvas#wheel {
    display: block;
    border-radius: 50%;
    border: 6px solid var(--black);
    box-shadow: 0 14px 48px rgba(26,16,37,0.3), 0 0 0 3px var(--yellow-dark);
  }

  .pointer {
    position: absolute; top: -16px; left: 50%; transform: translateX(-50%); z-index: 10;
  }

  .center-cap {
    position: absolute;
    width: 54px; height: 54px; border-radius: 50%;
    background: var(--yellow); border: 5px solid var(--black);
    display: flex; align-items: center; justify-content: center;
    font-size: 24px; z-index: 10;
    box-shadow: 0 4px 12px rgba(0,0,0,0.3);
    animation: wiggle 3.5s ease-in-out infinite;
  }
  @keyframes wiggle {
    0%,100%{ transform: rotate(-6deg); }
    50%    { transform: rotate(6deg); }
  }

  /* Button */
  .btn-spin {
    background: var(--purple); color: var(--white);
    border: 4px solid var(--black);
    padding: 18px 56px; border-radius: 100px;
    font-family: 'Fredoka One', sans-serif; font-size: 26px;
    letter-spacing: 1px; cursor: pointer;
    box-shadow: 5px 5px 0 var(--black);
    transition: all 0.12s;
  }
  .btn-spin:hover  { transform: translate(-2px,-2px); box-shadow: 7px 7px 0 var(--black); }
  .btn-spin:active { transform: translate(3px,3px);   box-shadow: 2px 2px 0 var(--black); }
  .btn-spin:disabled { opacity: 0.4; cursor: not-allowed; transform: none; box-shadow: 5px 5px 0 var(--black); }

  .hint { font-size: 12px; font-weight: 700; color: var(--black); opacity: 0.55; text-align: center; }

  /* Modal */
  #overlay {
    display: none; position: fixed; inset: 0; z-index: 200;
    background: rgba(26,16,37,0.88);
    backdrop-filter: blur(8px);
    align-items: center; justify-content: center; padding: 24px;
  }
  #overlay.show { display: flex; }

  .card {
    background: var(--yellow); border: 5px solid var(--black);
    border-radius: 24px; padding: 40px 28px; text-align: center;
    max-width: 360px; width: 100%;
    box-shadow: 8px 8px 0 var(--black);
    animation: popIn 0.4s cubic-bezier(0.34,1.56,0.64,1) both;
  }
  @keyframes popIn {
    from { transform: scale(0.4) rotate(-8deg); opacity: 0; }
    to   { transform: scale(1) rotate(0deg);    opacity: 1; }
  }

  .card .big { font-size: 68px; display: block; margin-bottom: 10px; animation: boing 0.5s ease-in-out; }
  @keyframes boing {
    0%,100%{ transform: scale(1); }
    40%    { transform: scale(1.3); }
  }

  .card h2 {
    font-family: 'Fredoka One', sans-serif; font-size: 30px;
    color: #ffffff; text-shadow: 3px 3px 0 var(--black);
    -webkit-text-stroke: 1px var(--black); text-transform: uppercase;
    line-height: 1.1; margin-bottom: 10px;
  }

  .card p { font-size: 14px; font-weight: 700; color: var(--black); line-height: 1.6; opacity: 0.8; margin-bottom: 18px; }

  .code-box {
    background: var(--purple); color: var(--yellow);
    font-family: 'Fredoka One', sans-serif; font-size: 30px;
    letter-spacing: 4px; padding: 14px 24px;
    border-radius: 14px; border: 4px solid var(--black);
    box-shadow: 4px 4px 0 var(--black);
    display: inline-block; margin: 12px 0;
  }

  .btn-close {
    margin-top: 16px; background: var(--black); color: var(--yellow);
    border: none; padding: 14px 36px; border-radius: 100px;
    font-family: 'Fredoka One', sans-serif; font-size: 18px;
    cursor: pointer; transition: opacity 0.2s; display: block; width: 100%;
  }
  .btn-close:hover { opacity: 0.8; }

  #confetti-canvas { position: fixed; inset: 0; pointer-events: none; z-index: 300; }
</style>
</head>
<body>

<!-- Doodles corners -->
<div class="deco d1">〜〜</div>
<div class="deco d2">🌀</div>
<div class="deco d3">★</div>
<div class="deco d4">〜</div>

<!-- Scattered stars -->
<span class="star" style="top:18%;left:10%">✦</span>
<span class="star" style="top:28%;right:15%">+</span>
<span class="star" style="top:55%;left:6%">✦</span>
<span class="star" style="top:65%;right:12%">+</span>
<span class="star" style="top:42%;left:18%">·</span>
<span class="star" style="top:80%;left:40%">✦</span>

<canvas id="confetti-canvas"></canvas>

<div class="page">

  <span class="mascot">🍦</span>

  <h1>¿Podrás<br>encontrarlo?</h1>

  <p class="sub">Hay un código de descuento escondido<br>en esta ruleta — ¡gírala y descúbrelo!<br>El primero en encontrarlo lo reclama el día del evento 🚀</p>

  <div class="spins-badge" id="spins-badge">🚀 Tienes <span id="spins-count">3</span> intentos</div>

  <div class="wheel-wrap">
    <div class="pointer">
      <svg width="28" height="42" viewBox="0 0 28 42">
        <polygon points="14,42 0,0 28,0" fill="#1A1025"/>
        <polygon points="14,36 3,4 25,4" fill="#FFD23F"/>
      </svg>
    </div>
    <canvas id="wheel" width="300" height="300"></canvas>
    <div class="center-cap">🍦</div>
  </div>

  <button class="btn-spin" id="btn-spin" onclick="spin()">¡GIRAR! 🚀</button>
  <p class="hint">🌀 El código está escondido en uno de los segmentos</p>

</div>

<!-- Modal -->
<div id="overlay">
  <div class="card" id="card"></div>
</div>

<script>
// ─── CONFIG ─────────────────────────────────────────────
const CODE       = "HELADITO20";
const MAX_SPINS  = 3;

// Segments with weights. Winner weight = 5 → ~5% chance per spin
const SEGS = [
  { label: "😢 Sigue\nintentando", color: "#7B4FD4", border: "#5A35A8", win: false, w: 30 },
  { label: "🌀 Casi\ncasi...",     color: "#5A35A8", border: "#7B4FD4", win: false, w: 25 },
  { label: "🚀 ¡Tan\ncerca!",     color: "#7B4FD4", border: "#5A35A8", win: false, w: 28 },
  { label: "🍦 ¡GANASTE!",        color: "#FFD23F", border: "#F5B800", win: true,  w: 20  },
  { label: "⭐ Un poco\nmás...",   color: "#5A35A8", border: "#7B4FD4", win: false, w: 27 },
  { label: "🌙 Mañana\nserá",     color: "#7B4FD4", border: "#5A35A8", win: false, w: 25 },
  { label: "💫 ¡Casi\nllega!",    color: "#5A35A8", border: "#7B4FD4", win: false, w: 28 },
  { label: "🎪 ¡Otra\nvez!",      color: "#7B4FD4", border: "#5A35A8", win: false, w: 27 },
];

const TOTAL_W = SEGS.reduce((a,s) => a + s.w, 0);

// Build angle map
const ARC = SEGS.map(s => s.w / TOTAL_W * 360);
const START_ANG = ARC.reduce((acc, a, i) => {
  acc.push(i === 0 ? 0 : acc[i-1] + ARC[i-1]);
  return acc;
}, []);

// Canvas
const canvas = document.getElementById("wheel");
const ctx    = canvas.getContext("2d");
const CX = canvas.width / 2, CY = canvas.height / 2;
const R  = CX - 4;

let rotation = 0;
let spinning  = false;
let spinsLeft = MAX_SPINS;

function rad(d) { return d * Math.PI / 180; }

function drawWheel(rot) {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  const offset = rad(rot - 90);

  SEGS.forEach((seg, i) => {
    const a1 = rad(START_ANG[i]) + offset;
    const a2 = rad(START_ANG[i] + ARC[i]) + offset;

    // Slice
    ctx.beginPath();
    ctx.moveTo(CX, CY);
    ctx.arc(CX, CY, R, a1, a2);
    ctx.closePath();
    ctx.fillStyle = seg.color;
    ctx.fill();
    ctx.strokeStyle = "#1A1025";
    ctx.lineWidth = 2;
    ctx.stroke();

    // Winner highlight rim
    if (seg.win) {
      ctx.beginPath();
      ctx.moveTo(CX, CY);
      ctx.arc(CX, CY, R, a1, a2);
      ctx.closePath();
      ctx.strokeStyle = "#FFD23F";
      ctx.lineWidth = 6;
      ctx.stroke();
    }

    // Label
    const mid = (a1 + a2) / 2;
    const lx  = CX + Math.cos(mid) * R * 0.62;
    const ly  = CY + Math.sin(mid) * R * 0.62;

    ctx.save();
    ctx.translate(lx, ly);
    ctx.rotate(mid + Math.PI / 2);

    const lines = seg.label.split("\n");
    const fs    = seg.win ? 12 : 10;
    ctx.font    = `900 ${fs}px 'Nunito', sans-serif`;
    ctx.fillStyle    = seg.win ? "#1A1025" : "#FFFDF0";
    ctx.textAlign    = "center";
    ctx.textBaseline = "middle";

    const lh = fs + 3;
    lines.forEach((line, li) => {
      ctx.fillText(line, 0, (li - (lines.length - 1) / 2) * lh);
    });
    ctx.restore();
  });

  // Outer border
  ctx.beginPath();
  ctx.arc(CX, CY, R, 0, Math.PI * 2);
  ctx.strokeStyle = "#1A1025";
  ctx.lineWidth   = 6;
  ctx.stroke();
}

drawWheel(0);

// ─── PICK RESULT ────────────────────────────────────────
function pickSegment() {
  const r = Math.random() * TOTAL_W;
  let acc = 0;
  for (let i = 0; i < SEGS.length; i++) {
    acc += SEGS[i].w;
    if (r < acc) return i;
  }
  return 0;
}

// ─── SPIN ────────────────────────────────────────────────
function spin() {
  if (spinning || spinsLeft <= 0) return;
  spinning = true;
  document.getElementById("btn-spin").disabled = true;

  const idx    = pickSegment();
  const segMid = START_ANG[idx] + ARC[idx] / 2; // center angle of chosen segment

  // To land pointer (top) on segMid: rotate so that segMid → 0°
  const extra   = (5 + Math.floor(Math.random() * 4)) * 360;
  const target  = rotation + extra + ((360 - segMid % 360) % 360);

  const duration  = 4200 + Math.random() * 1400;
  const startRot  = rotation;
  const startTime = performance.now();

  function easeOut(t) { return 1 - Math.pow(1 - t, 4); }

  function frame(now) {
    const t  = Math.min((now - startTime) / duration, 1);
    rotation = startRot + (target - startRot) * easeOut(t);
    drawWheel(rotation % 360);

    if (t < 1) {
      requestAnimationFrame(frame);
    } else {
      rotation = target % 360;
      spinning = false;
      spinsLeft--;
      updateBadge();
      setTimeout(() => showResult(idx), 350);
    }
  }

  requestAnimationFrame(frame);
}

function updateBadge() {
  const badge = document.getElementById("spins-badge");
  const count = document.getElementById("spins-count");
  if (spinsLeft <= 0) {
    badge.textContent = "🚫 Sin más intentos";
  } else {
    count.textContent = spinsLeft;
  }
}

// ─── RESULT MODAL ────────────────────────────────────────
function showResult(idx) {
  const seg     = SEGS[idx];
  const overlay = document.getElementById("overlay");
  const card    = document.getElementById("card");

  if (seg.win) {
    card.innerHTML = `
      <span class="big">🎉</span>
      <h2>¡Lo encontraste!</h2>
      <p>¡Eres increíble! Toma una captura de pantalla<br>y envíala al DM para reclamarlo el día del evento.</p>
      <div class="code-box">${CODE}</div>
      <p style="font-size:11px;opacity:0.6;margin-top:6px">📸 Enviar captura al DM</p>
      <button class="btn-close" onclick="closeModal()">¡Genial! 🚀</button>
    `;
    overlay.classList.add("show");
    confetti();
  } else {
    card.innerHTML = `
      <span class="big">${seg.label.split("\n")[0]}</span>
      <h2>${spinsLeft > 0 ? "¡Sigue buscando!" : "¡Fin de intentos!"}</h2>
      <p>${spinsLeft > 0
        ? "El código sigue escondido… ¡Aún tienes intentos!"
        : "No lo encontraste esta vez.<br>Sigue atento a las próximas historias 👀"}</p>
      <button class="btn-close" onclick="closeModal()">
        ${spinsLeft > 0 ? "¡Otro intento! 🌀" : "Entendido 🍦"}
      </button>
    `;
    overlay.classList.add("show");
  }
}

function closeModal() {
  document.getElementById("overlay").classList.remove("show");
  if (spinsLeft > 0) {
    document.getElementById("btn-spin").disabled = false;
  }
}

// ─── CONFETTI ────────────────────────────────────────────
function confetti() {
  const c  = document.getElementById("confetti-canvas");
  const cx = c.getContext("2d");
  c.width  = window.innerWidth;
  c.height = window.innerHeight;

  const cols = ["#FFD23F","#7B4FD4","#FF4040","#2ECC71","#ffffff","#F5B800","#5A35A8"];
  const bits = Array.from({ length: 180 }, () => ({
    x: Math.random() * c.width,
    y: Math.random() * -c.height * 0.5,
    w: Math.random() * 13 + 5,
    h: Math.random() * 7 + 3,
    col: cols[Math.floor(Math.random() * cols.length)],
    spd: Math.random() * 4.5 + 2,
    ang: Math.random() * 360,
    spn: (Math.random() - 0.5) * 9,
    drift: (Math.random() - 0.5) * 2,
    circ: Math.random() > 0.5,
  }));

  let f = 0;
  (function draw() {
    cx.clearRect(0, 0, c.width, c.height);
    bits.forEach(b => {
      cx.save();
      cx.translate(b.x, b.y);
      cx.rotate(b.ang * Math.PI / 180);
      cx.fillStyle = b.col;
      if (b.circ) {
        cx.beginPath(); cx.arc(0, 0, b.w / 2, 0, Math.PI * 2); cx.fill();
      } else {
        cx.fillRect(-b.w / 2, -b.h / 2, b.w, b.h);
      }
      cx.restore();
      b.y += b.spd; b.x += b.drift; b.ang += b.spn;
    });
    if (++f < 240) requestAnimationFrame(draw);
    else cx.clearRect(0, 0, c.width, c.height);
  })();
}
</script>
</body>
</html>

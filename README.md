<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Te amo, mi Luz</title>
<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  body {
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    background: radial-gradient(circle at center, #330b66 0%, #0e0522 56%, #04010b 100%);
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    color: #ffffff;
    user-select: none;
    touch-action: none;
  }

  canvas {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
    z-index: 1;
  }

  .encabezado {
    position: fixed;
    top: 5%;
    left: 50%;
    transform: translateX(-50%);
    z-index: 3;
    text-align: center;
    pointer-events: none;
    width: 94%;
  }

  .encabezado h1 {
    font-size: clamp(2.2rem, 8vw, 4.4rem);
    font-weight: 900;
    letter-spacing: 2px;
    color: #ffffff;
    text-shadow:
      0 0 12px rgba(224, 170, 255, 0.95),
      0 0 28px rgba(157, 78, 221, 0.88),
      0 0 58px rgba(255, 110, 200, 0.65);
    animation: flotarTitulo 3.4s ease-in-out infinite;
  }

  .subtitulo {
    margin-top: 5px;
    font-size: clamp(0.88rem, 3.4vw, 1.18rem);
    color: #f6ceff;
    letter-spacing: 0.7px;
    text-shadow: 0 0 14px rgba(199, 125, 255, 0.8);
  }

  @keyframes flotarTitulo {
    0%, 100% { transform: translateY(0px) scale(1); }
    50% { transform: translateY(-7px) scale(1.02); }
  }

  .tarjeta-inferior {
    position: fixed;
    bottom: 22px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 4;
    width: min(92vw, 440px);
    background: rgba(25, 10, 50, 0.76);
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    border: 1px solid rgba(218, 142, 255, 0.36);
    border-radius: 22px;
    padding: 13px 16px;
    box-shadow: 0 12px 35px rgba(0, 0, 0, 0.62), 0 0 28px rgba(157, 78, 221, 0.28);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  .dedicatoria {
    flex: 1;
    min-width: 0;
  }

  .dedicatoria-titulo {
    font-size: 0.94rem;
    font-weight: 700;
    color: #ffffff;
  }

  .dedicatoria-frase {
    font-size: 0.78rem;
    color: rgba(246, 218, 255, 0.88);
    margin-top: 2px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .btn-sorpresa {
    border: none;
    border-radius: 999px;
    padding: 10px 15px;
    background: linear-gradient(135deg, #c77dff, #ff5ca8);
    color: #ffffff;
    font-weight: 700;
    font-size: 0.8rem;
    cursor: pointer;
    flex-shrink: 0;
    box-shadow: 0 0 18px rgba(199, 125, 255, 0.68);
    transition: transform 0.15s ease;
  }

  .btn-sorpresa:active {
    transform: scale(0.94);
  }
</style>
</head>
<body>

<canvas id="escena"></canvas>

<div class="encabezado">
  <h1>Te amo</h1>
  <div class="subtitulo">Para mi Luz · Mi galaxia morada</div>
</div>

<div class="tarjeta-inferior">
  <div class="dedicatoria">
    <div class="dedicatoria-titulo">Eres mi Luz ✨</div>
    <div class="dedicatoria-frase" id="fraseActiva">Más de 1,000 palabras lindas girando para ti</div>
  </div>
  <button class="btn-sorpresa" id="btnSorpresa">+ Galaxia</button>
</div>

<script>
const canvas = document.getElementById('escena');
const ctx = canvas.getContext('2d');

let width, height, cx, cy, minDim;

function resize() {
  width = canvas.width = window.innerWidth;
  height = canvas.height = window.innerHeight;
  cx = width / 2;
  cy = height * 0.53;
  minDim = Math.min(width, height);
}
window.addEventListener('resize', resize);
resize();

const palabrasLindas = [
  "Te amo", "Mi Luz", "Preciosa", "Hermosa", "Mi vida", "Eres magia",
  "Dulce", "Única", "Mi cielo", "Encanto", "Radiante", "Amor mío",
  "Ternura", "Mi estrella", "Linda", "Adorada", "Mi paz", "Maravilla",
  "Corazón", "Brillante", "Mi todo", "Sueño", "Belleza", "Infinita",
  "Mi alegría", "Cielito", "Fascinante", "Tesoro", "Cariño", "Pura luz",
  "Reina", "Princesa", "Sol", "Destino", "Eterna", "Divina", "Chula"
];

const tonosMorados = [
  "#e0aaff", "#c77dff", "#9d4edd", "#f3c6ff",
  "#ff85d0", "#b5179e", "#d8b4fe", "#ffffff"
];

// Estrellas cósmicas de fondo y espiral
const estrellas = Array.from({ length: 420 }, () => {
  const esEspiral = Math.random() < 0.75;
  return {
    esEspiral,
    angle: Math.random() * Math.PI * 2,
    radius: esEspiral
      ? 40 + Math.pow(Math.random(), 0.75) * minDim * 0.55
      : Math.random() * Math.max(width, height) * 0.78,
    speed: (0.0007 + Math.random() * 0.0022) * (Math.random() < 0.5 ? 1 : -1),
    size: 0.7 + Math.random() * 2.4,
    color: tonosMorados[Math.floor(Math.random() * tonosMorados.length)],
    alpha: 0.35 + Math.random() * 0.65,
    x: Math.random() * width,
    y: Math.random() * height
  };
});

// Más de 1,000 palabras lindas (1,080) en múltiples anillos y capas de galaxia
const TOTAL_PALABRAS = 1080;
const palabrasGalaxia = Array.from({ length: TOTAL_PALABRAS }, (_, i) => {
  const anillo = i % 12;
  const sentido = anillo % 2 === 0 ? 1 : -1;
  return {
    texto: palabrasLindas[(i * 7 + anillo) % palabrasLindas.length],
    angle: (i / TOTAL_PALABRAS) * Math.PI * 2 * 6 + anillo * 0.5,
    baseRadius: minDim * (0.17 + anillo * 0.048) + (Math.random() - 0.5) * 28,
    speed: sentido * (0.00045 + (11 - anillo) * 0.00014),
    fontSize: Math.max(8, Math.round(minDim * (0.017 + (11 - anillo) * 0.0012))),
    color: tonosMorados[(i + anillo) % tonosMorados.length],
    ySpread: (Math.random() - 0.5) * 70
  };
});

let rotacionY = 0;
let inclinacionX = 0.38;
let pulsoFlor = 0;
let arrastrando = false;
let lastX = 0, lastY = 0;

function explotarPalabras(x, y, cantidad = 65) {
  for (let i = 0; i < cantidad; i++) {
    const idx = Math.floor(Math.random() * palabrasGalaxia.length);
    const p = palabrasGalaxia[idx];
    p.texto = palabrasLindas[Math.floor(Math.random() * palabrasLindas.length)];
    p.angle = Math.atan2(y - cy, x - cx) + (Math.random() - 0.5) * 1.4;
    p.baseRadius = Math.max(52, Math.min(minDim * 0.68, Math.hypot(x - cx, y - cy) * 0.88 + (Math.random() - 0.5) * 65));
    p.color = tonosMorados[Math.floor(Math.random() * tonosMorados.length)];
  }
  pulsoFlor = 1;
}

function onDown(x, y) {
  arrastrando = true;
  lastX = x;
  lastY = y;
  explotarPalabras(x, y, 55);
}

function onMove(x, y) {
  if (!arrastrando) return;
  const dx = x - lastX;
  const dy = y - lastY;
  rotacionY += dx * 0.0065;
  inclinacionX = Math.max(-0.95, Math.min(0.95, inclinacionX + dy * 0.0055));
  lastX = x;
  lastY = y;
}

function onUp() {
  arrastrando = false;
}

canvas.addEventListener('mousedown', e => onDown(e.clientX, e.clientY));
window.addEventListener('mousemove', e => onMove(e.clientX, e.clientY));
window.addEventListener('mouseup', onUp);

canvas.addEventListener('touchstart', e => {
  if (e.touches.length > 0) onDown(e.touches[0].clientX, e.touches[0].clientY);
}, { passive: true });
window.addEventListener('touchmove', e => {
  if (e.touches.length > 0) onMove(e.touches[0].clientX, e.touches[0].clientY);
}, { passive: true });
window.addEventListener('touchend', onUp);

document.getElementById('btnSorpresa').addEventListener('click', () => {
  const ang = Math.random() * Math.PI * 2;
  const dist = minDim * 0.25;
  explotarPalabras(cx + Math.cos(ang) * dist, cy + Math.sin(ang) * dist, 95);
});

function dibujarFlorMoradaGalaxia(tiempo) {
  const escala = (minDim * 0.0022) * (1 + Math.sin(tiempo * 0.0022) * 0.04 + pulsoFlor * 0.15);
  pulsoFlor *= 0.94;

  ctx.save();
  ctx.translate(cx, cy);
  ctx.scale(escala, escala);

  // Halo cósmico detrás de la flor
  const aura = ctx.createRadialGradient(0, 0, 10, 0, 0, 165);
  aura.addColorStop(0, "rgba(224, 170, 255, 0.58)");
  aura.addColorStop(0.45, "rgba(157, 78, 221, 0.3)");
  aura.addColorStop(1, "rgba(123, 44, 191, 0)");
  ctx.fillStyle = aura;
  ctx.beginPath();
  ctx.arc(0, 0, 165, 0, Math.PI * 2);
  ctx.fill();

  // Capa exterior de pétalos morados grandes (8 pétalos)
  const petalosExternos = 8;
  for (let i = 0; i < petalosExternos; i++) {
    ctx.save();
    ctx.rotate((i * Math.PI * 2) / petalosExternos + Math.sin(tiempo * 0.001 + i) * 0.03);

    const grad = ctx.createLinearGradient(0, 0, 0, -112);
    grad.addColorStop(0, "#5a189a");
    grad.addColorStop(0.55, "#9d4edd");
    grad.addColorStop(1, "#f3c6ff");

    ctx.fillStyle = grad;
    ctx.shadowColor = "#c77dff";
    ctx.shadowBlur = 18;

    ctx.beginPath();
    ctx.moveTo(0, 0);
    ctx.bezierCurveTo(-38, -35, -44, -90, 0, -114);
    ctx.bezierCurveTo(44, -90, 38, -35, 0, 0);
    ctx.closePath();
    ctx.fill();
    ctx.restore();
  }

  // Capa interior de pétalos luminosos (8 pétalos desfasados)
  const petalosInternos = 8;
  for (let i = 0; i < petalosInternos; i++) {
    ctx.save();
    ctx.rotate((i * Math.PI * 2) / petalosInternos + Math.PI / 8 - Math.sin(tiempo * 0.0012 + i) * 0.03);

    const grad = ctx.createLinearGradient(0, 0, 0, -78);
    grad.addColorStop(0, "#7b2cbf");
    grad.addColorStop(0.6, "#c77dff");
    grad.addColorStop(1, "#ffffff");

    ctx.fillStyle = grad;
    ctx.shadowColor = "#ff85d0";
    ctx.shadowBlur = 14;

    ctx.beginPath();
    ctx.moveTo(0, 0);
    ctx.bezierCurveTo(-25, -22, -27, -62, 0, -80);
    ctx.bezierCurveTo(27, -62, 25, -22, 0, 0);
    ctx.closePath();
    ctx.fill();
    ctx.restore();
  }

  // Centro brillante tipo galaxia
  const centroGrad = ctx.createRadialGradient(0, 0, 2, 0, 0, 25);
  centroGrad.addColorStop(0, "#ffffff");
  centroGrad.addColorStop(0.45, "#ffd6ff");
  centroGrad.addColorStop(1, "#9d4edd");

  ctx.shadowColor = "#ffffff";
  ctx.shadowBlur = 22;
  ctx.fillStyle = centroGrad;
  ctx.beginPath();
  ctx.arc(0, 0, 23, 0, Math.PI * 2);
  ctx.fill();

  ctx.restore();
}

function animar(tiempo) {
  ctx.fillStyle = "rgba(8, 3, 20, 0.25)";
  ctx.fillRect(0, 0, width, height);

  rotacionY += 0.002;

  // Estrellas
  for (const s of estrellas) {
    if (s.esEspiral) {
      s.angle += s.speed;
      const x3d = Math.cos(s.angle) * s.radius;
      const z3d = Math.sin(s.angle) * s.radius;
      const sx = cx + x3d * Math.cos(rotacionY) - z3d * Math.sin(rotacionY) * 0.35;
      const sy = cy + z3d * Math.sin(inclinacionX) * 0.65;

      ctx.globalAlpha = s.alpha;
      ctx.fillStyle = s.color;
      ctx.beginPath();
      ctx.arc(sx, sy, s.size, 0, Math.PI * 2);
      ctx.fill();
    } else {
      ctx.globalAlpha = s.alpha * (0.65 + 0.35 * Math.sin(tiempo * 0.003 + s.x));
      ctx.fillStyle = s.color;
      ctx.beginPath();
      ctx.arc(s.x, s.y, s.size * 0.8, 0, Math.PI * 2);
      ctx.fill();
    }
  }

  // Miles de palabras lindas en órbita
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";

  for (const p of palabrasGalaxia) {
    p.angle += p.speed;
    const x3d = Math.cos(p.angle) * p.baseRadius;
    const z3d = Math.sin(p.angle) * p.baseRadius;
    const profundidad = (z3d + p.baseRadius) / (2 * p.baseRadius);
    const escalaTexto = 0.72 + profundidad * 0.42;

    const sx = cx + x3d * Math.cos(rotacionY);
    const sy = cy + z3d * Math.sin(inclinacionX) * 0.62 + p.ySpread * 0.22;

    ctx.globalAlpha = 0.24 + profundidad * 0.68;
    ctx.font = `700 ${Math.max(8, Math.round(p.fontSize * escalaTexto))}px 'Segoe UI', sans-serif`;
    ctx.fillStyle = p.color;
    ctx.fillText(p.texto, sx, sy);
  }

  ctx.globalAlpha = 1;

  // Flor morada grande tipo galaxia al centro
  dibujarFlorMoradaGalaxia(tiempo);

  requestAnimationFrame(animar);
}

requestAnimationFrame(animar);
</script>
</body>
</html>

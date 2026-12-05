<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes">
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
    background: radial-gradient(circle at center, #2a0954 0%, #0c041d 58%, #04010a 100%);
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
    top: 4%;
    left: 50%;
    transform: translateX(-50%);
    z-index: 3;
    text-align: center;
    pointer-events: none;
    width: 94%;
  }

  .encabezado h1 {
    font-size: clamp(2rem, 7.2vw, 4rem);
    font-weight: 900;
    letter-spacing: 2px;
    color: #ffffff;
    text-shadow:
      0 0 12px rgba(224, 170, 255, 0.95),
      0 0 28px rgba(157, 78, 221, 0.85),
      0 0 52px rgba(255, 110, 200, 0.55);
    animation: flotarTitulo 3.4s ease-in-out infinite;
  }

  .subtitulo {
    margin-top: 3px;
    font-size: clamp(0.82rem, 3vw, 1.08rem);
    color: #f6ceff;
    letter-spacing: 0.6px;
    text-shadow: 0 0 12px rgba(199, 125, 255, 0.75);
  }

  @keyframes flotarTitulo {
    0%, 100% { transform: translateY(0px) scale(1); }
    50% { transform: translateY(-6px) scale(1.02); }
  }

  .controles-zoom {
    position: fixed;
    right: 14px;
    top: 50%;
    transform: translateY(-50%);
    z-index: 4;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .btn-zoom {
    width: 38px;
    height: 38px;
    border-radius: 12px;
    border: 1px solid rgba(224, 170, 255, 0.4);
    background: rgba(24, 10, 48, 0.78);
    backdrop-filter: blur(10px);
    color: #ffffff;
    font-size: 1rem;
    font-weight: 800;
    cursor: pointer;
    display: grid;
    place-items: center;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
  }

  .btn-zoom:active {
    transform: scale(0.94);
  }

  .reproductor {
    position: fixed;
    bottom: 18px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 4;
    width: min(92vw, 440px);
    background: rgba(25, 10, 50, 0.82);
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    border: 1px solid rgba(218, 142, 255, 0.38);
    border-radius: 22px;
    padding: 12px 16px;
    box-shadow: 0 12px 35px rgba(0, 0, 0, 0.65), 0 0 28px rgba(157, 78, 221, 0.25);
  }

  .fila-superior {
    display: flex;
    align-items: center;
    gap: 11px;
  }

  .btn-play {
    width: 44px;
    height: 44px;
    border-radius: 50%;
    border: none;
    background: linear-gradient(135deg, #c77dff, #ff5ca8);
    color: #ffffff;
    font-size: 1.05rem;
    cursor: pointer;
    flex-shrink: 0;
    display: grid;
    place-items: center;
    box-shadow: 0 0 16px rgba(199, 125, 255, 0.65);
  }

  .info-cancion {
    flex: 1;
    min-width: 0;
  }

  .titulo-cancion {
    font-size: 0.9rem;
    font-weight: 700;
    color: #ffffff;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .estado-cancion {
    font-size: 0.72rem;
    color: rgba(246, 218, 255, 0.85);
    margin-top: 2px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .indicador-zoom {
    border: 1px solid rgba(243, 198, 255, 0.4);
    border-radius: 999px;
    padding: 6px 10px;
    background: rgba(157, 78, 221, 0.32);
    color: #ffffff;
    font-weight: 700;
    font-size: 0.72rem;
    flex-shrink: 0;
  }

  .barra-progreso {
    margin-top: 9px;
    display: flex;
    align-items: center;
    gap: 9px;
    font-size: 0.72rem;
    color: rgba(246, 218, 255, 0.85);
  }

  input[type="range"] {
    flex: 1;
    accent-color: #ff69b4;
    cursor: pointer;
    height: 5px;
  }
</style>
</head>
<body>

<canvas id="escena"></canvas>

<div class="encabezado">
  <h1>Te amo</h1>
  <div class="subtitulo">Para mi Luz · Pellizca o usa + / - para leer cada palabra</div>
</div>

<div class="controles-zoom">
  <button class="btn-zoom" id="zoomIn" title="Ampliar">+</button>
  <button class="btn-zoom" id="zoomOut" title="Alejar">−</button>
  <button class="btn-zoom" id="zoomReset" title="Restablecer">↺</button>
</div>

<div class="reproductor">
  <div class="fila-superior">
    <button class="btn-play" id="btnPlay" aria-label="Reproducir o pausar">▶</button>
    <div class="info-cancion">
      <div class="titulo-cancion">Para mi Luz</div>
      <div class="estado-cancion" id="estadoCancion">Arrastra para mover · Pellizca para ampliar</div>
    </div>
    <div class="indicador-zoom" id="textoZoom">100%</div>
  </div>
  <div class="barra-progreso">
    <span id="tiempoActual">0:00</span>
    <input type="range" id="progreso" min="0" max="100" value="0" step="0.1">
    <span id="duracionTotal">0:00</span>
  </div>
</div>

<audio id="audio" preload="metadata" src="cancion.mp3"></audio>

<script>
const canvas = document.getElementById('escena');
const ctx = canvas.getContext('2d');

let width, height, baseCx, baseCy, minDim;

function resize() {
  width = canvas.width = window.innerWidth;
  height = canvas.height = window.innerHeight;
  baseCx = width / 2;
  baseCy = height * 0.52;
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
  "Reina", "Princesa", "Sol", "Destino", "Eterna", "Divina", "Mi lugar"
];

const tonosMorados = [
  "#e0aaff", "#c77dff", "#b57edc", "#f3c6ff",
  "#ff85d0", "#d8b4fe", "#a855f7", "#ffffff"
];

// Estrellas cósmicas
const estrellas = Array.from({ length: 320 }, () => ({
  angle: Math.random() * Math.PI * 2,
  radius: 55 + Math.pow(Math.random(), 0.78) * minDim * 0.72,
  speed: (0.0005 + Math.random() * 0.0016) * (Math.random() < 0.5 ? 1 : -1),
  size: 0.7 + Math.random() * 2,
  color: tonosMorados[Math.floor(Math.random() * tonosMorados.length)],
  alpha: 0.28 + Math.random() * 0.62
}));

// Más de 1,000 palabras (1,020) bien espaciadas en anillos amplios alrededor de la flor
const TOTAL_PALABRAS = 1020;
const palabrasGalaxia = Array.from({ length: TOTAL_PALABRAS }, (_, i) => {
  const anillo = i % 15;
  const sentido = anillo % 2 === 0 ? 1 : -1;
  // Empiezan fuera del centro para no chocar con la flor
  const radioBase = minDim * (0.24 + anillo * 0.055) + ((i * 19) % 26) - 13;
  return {
    texto: palabrasLindas[(i * 11 + anillo) % palabrasLindas.length],
    angle: (i / TOTAL_PALABRAS) * Math.PI * 2 * 8 + anillo * 0.65,
    baseRadius: radioBase,
    speed: sentido * (0.00022 + (14 - anillo) * 0.00006),
    fontSize: Math.max(10, Math.round(minDim * (0.022 + (14 - anillo) * 0.0008))),
    color: tonosMorados[(i + anillo) % tonosMorados.length],
    ySpread: (((i * 37) % 100) / 100 - 0.5) * 95
  };
});

// Estado de zoom y paneo (para ampliar y leer cada palabra)
let zoom = 1;
let targetZoom = 1;
let panX = 0;
let panY = 0;
let rotacionY = 0;
let inclinacionX = 0.34;

const textoZoom = document.getElementById('textoZoom');

function actualizarEtiquetaZoom() {
  textoZoom.textContent = `${Math.round(targetZoom * 100)}%`;
}

function ajustarZoom(delta) {
  targetZoom = Math.max(0.65, Math.min(3.5, targetZoom + delta));
  actualizarEtiquetaZoom();
}

document.getElementById('zoomIn').addEventListener('click', () => ajustarZoom(0.35));
document.getElementById('zoomOut').addEventListener('click', () => ajustarZoom(-0.35));
document.getElementById('zoomReset').addEventListener('click', () => {
  targetZoom = 1;
  panX = 0;
  panY = 0;
  actualizarEtiquetaZoom();
});

// Zoom con rueda del mouse
canvas.addEventListener('wheel', (e) => {
  e.preventDefault();
  ajustarZoom(e.deltaY < 0 ? 0.18 : -0.18);
}, { passive: false });

// Arrastre con 1 dedo/mouse y pellizco (pinch-to-zoom) con 2 dedos en celular
let arrastrando = false;
let lastX = 0, lastY = 0;
let distanciaPinchInicial = null;
let zoomPinchInicial = 1;

function distanciaDedos(touches) {
  const dx = touches[0].clientX - touches[1].clientX;
  const dy = touches[0].clientY - touches[1].clientY;
  return Math.hypot(dx, dy);
}

canvas.addEventListener('mousedown', (e) => {
  arrastrando = true;
  lastX = e.clientX;
  lastY = e.clientY;
});

window.addEventListener('mousemove', (e) => {
  if (!arrastrando) return;
  const dx = e.clientX - lastX;
  const dy = e.clientY - lastY;
  panX += dx;
  panY += dy;
  rotacionY += dx * 0.0025;
  lastX = e.clientX;
  lastY = e.clientY;
});

window.addEventListener('mouseup', () => {
  arrastrando = false;
});

canvas.addEventListener('touchstart', (e) => {
  if (e.touches.length === 2) {
    arrastrando = false;
    distanciaPinchInicial = distanciaDedos(e.touches);
    zoomPinchInicial = targetZoom;
  } else if (e.touches.length === 1) {
    arrastrando = true;
    lastX = e.touches[0].clientX;
    lastY = e.touches[0].clientY;
  }
}, { passive: true });

window.addEventListener('touchmove', (e) => {
  if (e.touches.length === 2 && distanciaPinchInicial) {
    const distActual = distanciaDedos(e.touches);
    const factor = distActual / distanciaPinchInicial;
    targetZoom = Math.max(0.65, Math.min(3.5, zoomPinchInicial * factor));
    actualizarEtiquetaZoom();
  } else if (e.touches.length === 1 && arrastrando) {
    const dx = e.touches[0].clientX - lastX;
    const dy = e.touches[0].clientY - lastY;
    panX += dx;
    panY += dy;
    rotacionY += dx * 0.0025;
    lastX = e.touches[0].clientX;
    lastY = e.touches[0].clientY;
  }
}, { passive: true });

window.addEventListener('touchend', (e) => {
  if (e.touches.length < 2) {
    distanciaPinchInicial = null;
  }
  if (e.touches.length === 0) {
    arrastrando = false;
  }
});

// Flor morada tipo galaxia de tamaño equilibrado para dejar ver las letras
function dibujarFlorMoradaGalaxia(tiempo, cx, cy) {
  const escala = (minDim * 0.00115) * zoom * (1 + Math.sin(tiempo * 0.0022) * 0.03);

  ctx.save();
  ctx.translate(cx, cy);
  ctx.scale(escala, escala);

  const aura = ctx.createRadialGradient(0, 0, 6, 0, 0, 120);
  aura.addColorStop(0, "rgba(224, 170, 255, 0.45)");
  aura.addColorStop(0.5, "rgba(157, 78, 221, 0.18)");
  aura.addColorStop(1, "rgba(123, 44, 191, 0)");
  ctx.fillStyle = aura;
  ctx.beginPath();
  ctx.arc(0, 0, 120, 0, Math.PI * 2);
  ctx.fill();

  const petalosExternos = 8;
  for (let i = 0; i < petalosExternos; i++) {
    ctx.save();
    ctx.rotate((i * Math.PI * 2) / petalosExternos + Math.sin(tiempo * 0.001 + i) * 0.025);

    const grad = ctx.createLinearGradient(0, 0, 0, -92);
    grad.addColorStop(0, "#5a189a");
    grad.addColorStop(0.6, "#9d4edd");
    grad.addColorStop(1, "#f3c6ff");

    ctx.fillStyle = grad;
    ctx.shadowColor = "#c77dff";
    ctx.shadowBlur = 12;

    ctx.beginPath();
    ctx.moveTo(0, 0);
    ctx.bezierCurveTo(-30, -28, -35, -72, 0, -92);
    ctx.bezierCurveTo(35, -72, 30, -28, 0, 0);
    ctx.closePath();
    ctx.fill();
    ctx.restore();
  }

  const petalosInternos = 8;
  for (let i = 0; i < petalosInternos; i++) {
    ctx.save();
    ctx.rotate((i * Math.PI * 2) / petalosInternos + Math.PI / 8 - Math.sin(tiempo * 0.0012 + i) * 0.025);

    const grad = ctx.createLinearGradient(0, 0, 0, -62);
    grad.addColorStop(0, "#7b2cbf");
    grad.addColorStop(0.65, "#c77dff");
    grad.addColorStop(1, "#ffffff");

    ctx.fillStyle = grad;
    ctx.shadowColor = "#ff85d0";
    ctx.shadowBlur = 10;

    ctx.beginPath();
    ctx.moveTo(0, 0);
    ctx.bezierCurveTo(-20, -18, -22, -48, 0, -64);
    ctx.bezierCurveTo(22, -48, 20, -18, 0, 0);
    ctx.closePath();
    ctx.fill();
    ctx.restore();
  }

  const centroGrad = ctx.createRadialGradient(0, 0, 2, 0, 0, 18);
  centroGrad.addColorStop(0, "#ffffff");
  centroGrad.addColorStop(0.5, "#ffd6ff");
  centroGrad.addColorStop(1, "#9d4edd");

  ctx.shadowColor = "#ffffff";
  ctx.shadowBlur = 14;
  ctx.fillStyle = centroGrad;
  ctx.beginPath();
  ctx.arc(0, 0, 17, 0, Math.PI * 2);
  ctx.fill();

  ctx.restore();
}

function animar(tiempo) {
  zoom += (targetZoom - zoom) * 0.14;
  ctx.fillStyle = "rgba(8, 3, 20, 0.28)";
  ctx.fillRect(0, 0, width, height);

  const cx = baseCx + panX;
  const cy = baseCy + panY;

  rotacionY += 0.0012;

  // Estrellas
  for (const s of estrellas) {
    s.angle += s.speed;
    const r = s.radius * zoom;
    const x3d = Math.cos(s.angle) * r;
    const z3d = Math.sin(s.angle) * r;
    const sx = cx + x3d * Math.cos(rotacionY) - z3d * Math.sin(rotacionY) * 0.35;
    const sy = cy + z3d * Math.sin(inclinacionX) * 0.65;

    ctx.globalAlpha = s.alpha;
    ctx.fillStyle = s.color;
    ctx.beginPath();
    ctx.arc(sx, sy, Math.max(0.6, s.size * Math.sqrt(zoom)), 0, Math.PI * 2);
    ctx.fill();
  }

  // Palabras lindas nítidas y ampliables
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";

  for (const p of palabrasGalaxia) {
    p.angle += p.speed;
    const r = p.baseRadius * zoom;
    const x3d = Math.cos(p.angle) * r;
    const z3d = Math.sin(p.angle) * r;
    const profundidad = (z3d + r) / Math.max(1, 2 * r);
    const escalaTexto = (0.78 + profundidad * 0.38) * zoom;
    const tamFuente = Math.max(9, Math.min(44, Math.round(p.fontSize * escalaTexto)));

    const sx = cx + x3d * Math.cos(rotacionY);
    const sy = cy + z3d * Math.sin(inclinacionX) * 0.62 + p.ySpread * zoom * 0.24;

    if (sx < -120 || sx > width + 120 || sy < -60 || sy > height + 60) continue;

    ctx.globalAlpha = 0.35 + profundidad * 0.65;
    ctx.font = `700 ${tamFuente}px 'Segoe UI', sans-serif`;
    ctx.fillStyle = p.color;
    ctx.fillText(p.texto, sx, sy);
  }

  ctx.globalAlpha = 1;
  dibujarFlorMoradaGalaxia(tiempo, cx, cy);
  requestAnimationFrame(animar);
}

requestAnimationFrame(animar);

// Reproductor de audio
const audio = document.getElementById('audio');
const btnPlay = document.getElementById('btnPlay');
const progreso = document.getElementById('progreso');
const tiempoActualEl = document.getElementById('tiempoActual');
const duracionTotalEl = document.getElementById('duracionTotal');
const estadoCancion = document.getElementById('estadoCancion');

function formatoTiempo(sec) {
  if (!isFinite(sec) || sec < 0) return "0:00";
  const m = Math.floor(sec / 60);
  const s = Math.floor(sec % 60);
  return `${m}:${s < 10 ? "0" : ""}${s}`;
}

audio.addEventListener('error', () => {
  estadoCancion.textContent = "Sube cancion.mp3 para escucharla";
});

audio.addEventListener('canplay', () => {
  estadoCancion.textContent = "Lista · Toca ▶";
});

btnPlay.addEventListener('click', async () => {
  try {
    if (audio.paused) {
      await audio.play();
      btnPlay.textContent = "❚❚";
      estadoCancion.textContent = "Sonando para mi Luz...";
    } else {
      audio.pause();
      btnPlay.textContent = "▶";
      estadoCancion.textContent = "Pausada";
    }
  } catch (e) {
    estadoCancion.textContent = "Revisa cancion.mp3 en el repo";
  }
});

audio.addEventListener('loadedmetadata', () => {
  duracionTotalEl.textContent = formatoTiempo(audio.duration);
});

audio.addEventListener('timeupdate', () => {
  if (audio.duration) {
    progreso.value = (audio.currentTime / audio.duration) * 100;
    tiempoActualEl.textContent = formatoTiempo(audio.currentTime);
  }
});

progreso.addEventListener('input', () => {
  if (audio.duration) {
    audio.currentTime = (progreso.value / 100) * audio.duration;
  }
});

audio.addEventListener('ended', () => {
  btnPlay.textContent = "▶";
  progreso.value = 0;
  estadoCancion.textContent = "Terminó · Toca ▶ para repetir";
});
</script>
</body>
</html>

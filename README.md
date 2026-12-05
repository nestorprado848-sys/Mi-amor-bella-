<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes" />
  <title>Mi amor bella | Para mi Luz</title>
  <style>
    :root {
      --bg-dark: #090414;
      --bg-mid: #1a0933;
      --accent: #d977ff;
      --accent-soft: rgba(217, 119, 255, 0.25);
      --text-main: #ffffff;
      --text-muted: #cbb8e6;
      --card-bg: rgba(24, 11, 44, 0.78);
      --border-glass: rgba(255, 255, 255, 0.14);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100dvh;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at 50% 35%, #2b0f54 0%, var(--bg-mid) 45%, var(--bg-dark) 100%);
      color: var(--text-main);
      overflow-x: hidden;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      position: relative;
    }

    header {
      position: relative;
      z-index: 20;
      text-align: center;
      padding: 1.25rem 1rem 0.5rem;
      pointer-events: none;
    }

    header h1 {
      font-size: clamp(1.8rem, 5vw, 2.8rem);
      font-weight: 800;
      letter-spacing: 0.04em;
      text-shadow: 0 0 24px rgba(217, 119, 255, 0.65);
    }

    header p {
      margin-top: 0.35rem;
      font-size: 0.9rem;
      letter-spacing: 0.02em;
      color: var(--text-muted);
    }

    /* Escena central con zoom */
    .stage-wrapper {
      position: relative;
      flex: 1;
      width: 100%;
      min-height: 440px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      touch-action: none;
    }

    .canvas-scene {
      position: relative;
      width: 100%;
      height: 100%;
      min-height: 440px;
      display: flex;
      align-items: center;
      justify-content: center;
      transform-origin: center center;
      transition: transform 0.12s ease-out;
      will-change: transform;
    }

    .words-layer {
      position: absolute;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
    }

    .floating-word {
      position: absolute;
      transform: translate(-50%, -50%);
      font-weight: 700;
      letter-spacing: 0.06em;
      word-spacing: 0.22em;
      padding: 0.15rem 0.45rem;
      color: rgba(255, 255, 255, 0.9);
      text-shadow: 0 0 12px rgba(217, 119, 255, 0.45);
      white-space: nowrap;
      user-select: none;
      animation: pulseWord var(--dur, 4s) ease-in-out infinite alternate;
    }

    @keyframes pulseWord {
      0% {
        opacity: 0.5;
      }
      100% {
        opacity: 0.96;
      }
    }

    /* Flor central */
    .flower-container {
      position: relative;
      z-index: 10;
      width: clamp(135px, 30vw, 205px);
      aspect-ratio: 1 / 1;
      display: flex;
      align-items: center;
      justify-content: center;
      filter: drop-shadow(0 0 28px rgba(192, 108, 255, 0.65));
    }

    .flower-svg {
      width: 100%;
      height: 100%;
      animation: spinSlow 28s linear infinite;
    }

    @keyframes spinSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    /* Controles de zoom */
    .zoom-controls {
      position: fixed;
      right: 1rem;
      bottom: 8.5rem;
      z-index: 30;
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
    }

    .zoom-btn {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      border: 1px solid var(--border-glass);
      background: var(--card-bg);
      color: var(--text-main);
      font-size: 1.2rem;
      font-weight: 700;
      cursor: pointer;
      backdrop-filter: blur(10px);
      display: grid;
      place-items: center;
      transition: transform 0.15s ease, background 0.2s ease;
    }

    .zoom-btn:hover {
      background: rgba(145, 65, 220, 0.45);
      transform: scale(1.05);
    }

    .zoom-btn:active {
      transform: scale(0.96);
    }

    /* Reproductor inferior */
    .player-wrapper {
      position: relative;
      z-index: 25;
      padding: 0.75rem 1rem 1.25rem;
      width: 100%;
      max-width: 640px;
      margin: 0 auto;
    }

    .player-card {
      background: var(--card-bg);
      border: 1px solid var(--border-glass);
      border-radius: 22px;
      padding: 0.9rem 1.1rem;
      backdrop-filter: blur(14px);
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.5);
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
    }

    .player-top {
      display: flex;
      align-items: center;
      gap: 0.85rem;
    }

    .play-btn {
      width: 48px;
      height: 48px;
      flex-shrink: 0;
      border-radius: 50%;
      border: none;
      background: linear-gradient(135deg, #e08cff, #9333ea);
      color: #fff;
      font-size: 1.15rem;
      cursor: pointer;
      display: grid;
      place-items: center;
      box-shadow: 0 0 18px rgba(217, 119, 255, 0.5);
      transition: transform 0.15s ease, opacity 0.2s ease;
    }

    .play-btn:hover {
      transform: scale(1.05);
    }

    .play-btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      transform: none;
    }

    .track-info {
      flex: 1;
      min-width: 0;
    }

    .track-title {
      font-weight: 700;
      font-size: 1rem;
      letter-spacing: 0.02em;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .track-status {
      font-size: 0.82rem;
      color: var(--text-muted);
      margin-top: 0.15rem;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .track-status.error {
      color: #ff9eb5;
    }

    .zoom-badge {
      font-size: 0.8rem;
      font-weight: 700;
      padding: 0.35rem 0.65rem;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid var(--border-glass);
      color: #f3d9ff;
      flex-shrink: 0;
    }

    .progress-row {
      display: flex;
      align-items: center;
      gap: 0.65rem;
      font-size: 0.78rem;
      color: var(--text-muted);
    }

    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      flex: 1;
      height: 6px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.18);
      outline: none;
      cursor: pointer;
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 15px;
      height: 15px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 10px rgba(217, 119, 255, 0.8);
      cursor: pointer;
    }

    input[type="range"]::-moz-range-thumb {
      width: 15px;
      height: 15px;
      border: none;
      border-radius: 50%;
      background: var(--accent);
      cursor: pointer;
    }
  </style>
</head>
<body>
  <header>
    <h1>Te amo</h1>
    <p>Para mi Luz · Pellizca o usa + / − para leer cada palabra</p>
  </header>

  <main class="stage-wrapper" id="stageWrapper">
    <div class="canvas-scene" id="canvasScene">
      <div class="words-layer" id="wordsLayer"></div>

      <div class="flower-container" aria-hidden="true">
        <svg class="flower-svg" viewBox="0 0 200 200">
          <defs>
            <radialGradient id="petalGrad" cx="50%" cy="20%" r="80%">
              <stop offset="0%" stop-color="#f5c2ff" />
              <stop offset="55%" stop-color="#b85cff" />
              <stop offset="100%" stop-color="#6b21a8" />
            </radialGradient>
            <radialGradient id="centerGrad" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="#ffffff" />
              <stop offset="60%" stop-color="#f0abfc" />
              <stop offset="100%" stop-color="#9333ea" />
            </radialGradient>
          </defs>
          <g id="petalsGroup"></g>
          <circle cx="100" cy="100" r="22" fill="url(#centerGrad)" />
        </svg>
      </div>
    </div>
  </main>

  <div class="zoom-controls" aria-label="Controles de zoom">
    <button class="zoom-btn" id="zoomInBtn" title="Acercar">+</button>
    <button class="zoom-btn" id="zoomOutBtn" title="Alejar">−</button>
    <button class="zoom-btn" id="zoomResetBtn" title="Restablecer zoom">↺</button>
  </div>

  <footer class="player-wrapper">
    <div class="player-card">
      <div class="player-top">
        <button class="play-btn" id="playBtn" aria-label="Reproducir o pausar" disabled>▶</button>
        <div class="track-info">
          <div class="track-title">Para mi Luz</div>
          <div class="track-status" id="trackStatus">Cargando cancion.mp3...</div>
        </div>
        <div class="zoom-badge" id="zoomBadge">100%</div>
      </div>

      <div class="progress-row">
        <span id="currentTime">0:00</span>
        <input type="range" id="seekBar" min="0" max="100" value="0" step="0.1" aria-label="Progreso de la canción" />
        <span id="durationTime">0:00</span>
      </div>

      <!-- Cambia src="cancion.mp3" si tu archivo está en otra carpeta, por ejemplo src="audio/cancion.mp3" -->
      <audio id="audioPlayer" src="cancion.mp3" preload="metadata"></audio>
    </div>
  </footer>

  <script>
    // 1. Generar pétalos de la flor
    const petalsGroup = document.getElementById("petalsGroup");
    const petalCount = 8;
    for (let i = 0; i < petalCount; i++) {
      const angle = (360 / petalCount) * i;
      const petal = document.createElementNS("http://www.w3.org/2000/svg", "path");
      petal.setAttribute("d", "M100 100 C 72 58, 72 22, 100 12 C 128 22, 128 58, 100 100 Z");
      petal.setAttribute("fill", "url(#petalGrad)");
      petal.setAttribute("opacity", "0.92");
      petal.setAttribute("transform", `rotate(${angle} 100 100)`);
      petalsGroup.appendChild(petal);
    }

    // 2. Generar palabras separadas dejando libre el centro de la flor
    const wordsLayer = document.getElementById("wordsLayer");
    const phrases = [
      "Te amo", "Mi cielo", "Luz", "Reina", "Mi estrella", "Infinita",
      "Hermosa", "Fascinante", "Radiante", "Ternura", "Mi vida", "Única",
      "Preciosa", "Adorada", "Maravilla", "Mi paz", "Destino", "Brillante"
    ];

    const isMobile = window.innerWidth < 640;
    const cols = isMobile ? 4 : 7;
    const rows = isMobile ? 9 : 6;
    const cellW = 88 / cols;
    const cellH = 82 / rows;

    let phraseIndex = 0;
    for (let r = 0; r < rows; r++) {
      for (let c = 0; c < cols; c++) {
        const jitterX = (Math.random() - 0.5) * (cellW * 0.25);
        const jitterY = (Math.random() - 0.5) * (cellH * 0.25);

        const left = 6 + (c + 0.5) * cellW + jitterX;
        const top = 9 + (r + 0.5) * cellH + jitterY;

        // Evitar que las palabras caigan encima de la flor central
        const dx = (left - 50) / (isMobile ? 22 : 16);
        const dy = (top - 50) / (isMobile ? 16 : 22);
        if (dx * dx + dy * dy < 1) {
          continue;
        }

        const span = document.createElement("span");
        span.className = "floating-word";
        span.textContent = phrases[phraseIndex % phrases.length];
        phraseIndex++;

        const fontSize = isMobile
          ? 0.68 + Math.random() * 0.24
          : 0.85 + Math.random() * 0.4;
        const dur = 3.2 + Math.random() * 3.5;

        span.style.left = `${left}%`;
        span.style.top = `${top}%`;

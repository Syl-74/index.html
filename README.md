<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>MRS — Guide Sonore</title>
<style>
  :root {
    --bg: #0d1117;
    --surface: #161b22;
    --surface2: #1e2530;
    --blue: #4d9de0;
    --blue-glow: rgba(77,157,224,0.18);
    --orange: #e07a4d;
    --green: #4de0a0;
    --text: #e8edf4;
    --text-dim: #7a8799;
    --radius: 16px;
  }

  * { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, 'SF Pro Text', 'Helvetica Neue', sans-serif;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 20px 10px 40px;
    overflow-x: hidden;
  }

  .container {
    width: 100%;
    max-width: 450px;
    background: var(--surface);
    border: 1px solid var(--surface2);
    border-radius: var(--radius);
    padding: 24px;
    text-align: center;
    box-shadow: 0 8px 32px rgba(0,0,0,0.4);
    margin-top: 20px;
  }

  h1 { font-size: 22px; margin-bottom: 8px; color: var(--blue); }
  p.subtitle { color: var(--text-dim); font-size: 14px; margin-bottom: 24px; }

  /* Écrans */
  .screen { display: block; }
  .hidden { display: none !important; }

  /* Boutons */
  button {
    background: var(--blue);
    color: var(--bg);
    border: none;
    padding: 14px 28px;
    font-size: 16px;
    font-weight: 600;
    border-radius: 30px;
    cursor: pointer;
    width: 100%;
    transition: transform 0.1s, opacity 0.2s;
    margin-top: 15px;
  }
  button:active { transform: scale(0.98); }
  button.secondary { background: transparent; border: 1px solid var(--text-dim); color: var(--text); }
  button.danger { background: var(--orange); color: var(--text); }

  /* Visuel Minuteur */
  .timer-box {
    position: relative;
    width: 200px;
    height: 200px;
    margin: 30px auto;
  }
  svg { transform: rotate(-90deg); width: 200px; height: 200px; }
  circle { fill: none; stroke-width: 8; stroke-linecap: round; }
  circle.bg { stroke: var(--surface2); }
  circle.progress { stroke: var(--blue); stroke-dasharray: 565.48; stroke-dashoffset: 565.48; transition: stroke-dashoffset 0.1s linear; }

  .timer-text {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    text-align: center;
  }
  .timer-title { font-size: 24px; font-weight: bold; }
  .timer-sub { font-size: 14px; color: var(--text-dim); margin-top: 4px; }

  .banner { background: var(--surface2); padding: 16px; border-radius: var(--radius); margin-bottom: 20px; }
  .banner-title { font-size: 18px; font-weight: 600; color: var(--orange); }
  .banner-sub { font-size: 14px; color: var(--text-dim); margin-top: 4px; }
</style>
</head>
<body>

<div class="container">
  <div id="screenHome" class="screen">
    <h1>MRS — Guide Sonore</h1>
    <p class="subtitle">Protocole d'accompagnement de bien-être</p>
    <div style="text-align: left; background: var(--surface2); padding: 16px; border-radius: var(--radius); font-size: 14px; line-height: 1.5; margin-bottom: 20px;">
      • Installez-vous confortablement.<br>
      • Augmentez le volume de votre appareil.<br>
      • Vous pouvez garder les yeux fermés tout au long du cycle.
    </div>
    <button id="btnStart">▶ Commencer la séance</button>
  </div>

  <div id="screenSession" class="screen hidden">
    <div class="banner">
      <div id="bannerTitle" class="banner-title">-</div>
      <div id="bannerSub" class="banner-sub">-</div>
    </div>

    <div class="timer-box">
      <svg>
        <circle class="bg" cx="100" cy="100" r="90"></circle>
        <circle id="circleProgress" class="progress" cx="100" cy="100" r="90"></circle>
      </svg>
      <div class="timer-text">
        <div id="timerTitle" class="timer-title">00:00</div>
        <div id="timerSub" class="timer-sub">Étape 1/7</div>
      </div>
    </div>

    <button id="btnPause" class="secondary">⏸ Pause</button>
    <button id="btnStop" class="danger">Stop</button>
  </div>

  <div id="screenDone" class="screen hidden">
    <h1 style="color: var(--green);">Séance Terminée</h1>
    <p class="subtitle" style="margin-bottom: 30px;">Prenez le temps de revenir à vous en douceur.</p>
    <button id="btnReturn">Retour à l'accueil</button>
  </div>
</div>

<script>
const $ = id => document.getElementById(id);

// CONFIGURATION DES ÉTAPES DE LA SÉANCE (en secondes pour le test)
const STEPS = [
  { name: "Ancrage", desc: "Mise en place et respiration", dur: 15, banner: "Étape 1 : Présence", sub: "Prenez contact avec vos appuis corporels" },
  { name: "Inspiration", desc: "Phase d'expansion", dur: 10, banner: "Étape 2 : Respiration", sub: "Accueillez l'air librement" },
  { name: "Expiration", desc: "Phase de relâchement", dur: 10, banner: "Étape 2 : Respiration", sub: "Laissez aller les tensions" },
  { name: "Intégration", desc: "Fin du cycle", dur: 15, banner: "Retour", sub: "Savourez l'état de présence globale" }
];

// GESTIONNAIRE AUDIO CORRECTIF (Activé strictement sur clic)
let audioCtx = null;

function initAudio() {
  if (!audioCtx) {
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  }
  if (audioCtx.state === 'suspended') {
    audioCtx.resume();
  }
}

function playTone(freq, duration, type = 'sine') {
  try {
    initAudio();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    
    osc.type = type;
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
    
    gain.gain.setValueAtTime(0.3, audioCtx.currentTime);
    // Anti-claquement numérique à la fin du son
    gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + duration);
    
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    
    osc.start();
    osc.stop(audioCtx.currentTime + duration);
  } catch (e) {
    console.error("Erreur de lecture audio : ", e);
  }
}

// SONS THÉMATIQUES
const SND = {
  start: () => playTone(523.25, 0.8, 'sine'), // Note Do claire
  transition: () => playTone(440, 0.4, 'sine'), // Note La douce
  done: () => {
    playTone(523.25, 0.5);
    setTimeout(() => playTone(659.25, 0.5), 200);
    setTimeout(() => playTone(783.99, 0.8), 400); // Accord majeur de fin
  }
};

// LOGIQUE DE L'APPLICATION
let currentStepIdx = 0;
let elapsed = 0;
let total = 0;
let paused = false;
let sessionActive = false;
let stepTimer = null;
let globalTimerInterval = null;
let globalSeconds = 0;

function formatTime(s) {
  const m = Math.floor(s / 60);
  const sec = Math.floor(s % 60);
  return `${m.toString().padStart(2, '0')}:${sec.toString().padStart(2, '0')}`;
}

function updateArc(current, max) {
  const circle = $('circleProgress');
  const radius = circle.r.baseVal.value;
  const circumference = 2 * Math.PI * radius;
  const progress = current / max;
  const offset = circumference - (progress * circumference);
  circle.style.strokeDashoffset = offset;
}

function startSession() {
  initAudio(); // Déblocage indispensable de la sécurité navigateur
  SND.start();
  
  $('screenHome').classList.add('hidden');
  $('screenSession').classList.remove('hidden');
  
  sessionActive = true;
  paused = false;
  currentStepIdx = 0;
  globalSeconds = 0;
  
  globalTimerInterval = setInterval(() => {
    if (!paused && sessionActive) {
      globalSeconds++;
    }
  }, 1000);

  runStep(0);
}

function runStep(idx) {
  if (idx >= STEPS.length) {
    finishSession();
    return;
  }
  currentStepIdx = idx;
  const step = STEPS[idx];
  
  $('bannerTitle').textContent = step.banner;
  $('bannerSub').textContent = step.sub;
  $('timerSub').textContent = `Étape ${idx + 1}/${STEPS.length} — ${step.name}`;
  
  elapsed = 0;
  total = step.dur;
  $('timerTitle').textContent = formatTime(total);
  updateArc(0, total);

  if (idx > 0) SND.transition();

  const tick = () => {
    if (!sessionActive) return;
    if (paused) {
      stepTimer = setTimeout(tick, 100);
      return;
    }
    elapsed += 0.1;
    let remaining = Math.max(0, total - elapsed);
    $('timerTitle').textContent = formatTime(remaining);
    updateArc(elapsed, total);
    
    if (elapsed >= total) {
      runStep(idx + 1);
    } else {
      stepTimer = setTimeout(tick, 100);
    }
  };
  stepTimer = setTimeout(tick, 100);
}

function togglePause() {
  paused = !paused;
  $('btnPause').textContent = paused ? '▶ Reprendre' : '⏸ Pause';
  if (paused) {
    $('bannerTitle').textContent = 'En pause';
    $('bannerSub').textContent = 'Appuyez sur Reprendre quand vous serez prêt.';
  } else {
    const step = STEPS[currentStepIdx];
    $('bannerTitle').textContent = step.banner;
    $('bannerSub').textContent = step.sub;
  }
}

function stopSession() {
  sessionActive = false;
  clearTimeout(stepTimer);
  clearInterval(globalTimerInterval);
  $('screenSession').classList.add('hidden');
  $('screenHome').classList.remove('hidden');
}

function finishSession() {
  sessionActive = false;
  clearTimeout(stepTimer);
  clearInterval(globalTimerInterval);
  SND.done();
  $('screenSession').classList.add('hidden');
  $('screenDone').classList.remove('hidden');
}

// BINDING DES BOUTONS
$('btnStart').addEventListener('click', startSession);
$('btnPause').addEventListener('click', togglePause);
$('btnStop').addEventListener('click', stopSession);
$('btnReturn').addEventListener('click', () => {
  $('screenDone').classList.add('hidden');
  $('screenHome').classList.remove('hidden');
});
</script>
</body>
</html>

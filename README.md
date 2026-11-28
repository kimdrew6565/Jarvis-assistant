
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport"
content="width=device-width, initial-scale=1.0">

<title>JARVIS Mobile AI</title>

<style>
* {
  box-sizing: border-box;
}

html {
  width: 100%;
  overflow-x: hidden;
}

body {
  margin: 0;
  width: 100%;
  min-height: 100vh;
  overflow-x: hidden;

  background:
    radial-gradient(
      circle at top,
      #102b55,
      #050b1c 55%,
      #01040c
    );

  color: #00eaff;
  font-family: Arial, sans-serif;
}

/* Mobile layout */

.container {
  width: 100%;
  max-width: 420px;
  min-height: 100vh;
  margin: 0 auto;
  padding: 22px 16px 30px;
  text-align: center;
  position: relative;
}

/* Background stars */

body::before {
  content: "";
  position: fixed;
  inset: 0;

  background-image:
    radial-gradient(1px 1px at 20% 20%, white, transparent),
    radial-gradient(2px 2px at 80% 30%, #00eaff, transparent),
    radial-gradient(1px 1px at 40% 70%, white, transparent),
    radial-gradient(2px 2px at 90% 80%, #00eaff, transparent);

  background-size: 180px 180px;
  animation: stars 25s linear infinite;
  pointer-events: none;
  z-index: -1;
}

@keyframes stars {
  from {
    background-position: 0 0;
  }
  to {
    background-position: 180px 180px;
  }
}

/* Header */

h1 {
  font-size: 28px;
  letter-spacing: 5px;
  margin: 8px 0;
  text-shadow: 0 0 18px #00eaff;
}

.subtitle {
  font-size: 10px;
  letter-spacing: 3px;
  color: #8defff;
  margin-bottom: 25px;
}

/* Reactor */

.reactor {
  width: min(190px, 55vw);
  aspect-ratio: 1;
  margin: 25px auto;
  position: relative;

  display: flex;
  align-items: center;
  justify-content: center;
}

.ring {
  position: absolute;
  border-radius: 50%;
  border: 2px solid #00eaff;
  box-shadow: 0 0 15px #00eaff;
}

.ring1 {
  width: 100%;
  height: 100%;
  border-style: dashed;
  animation: rotate 18s linear infinite;
}

.ring2 {
  width: 78%;
  height: 78%;
  border-color: #7c3cff;
  animation: reverseRotate 12s linear infinite;
}

.ring3 {
  width: 58%;
  height: 58%;
  border-width: 4px;
  border-color: #00eaff;
  box-shadow:
    0 0 25px #00eaff,
    inset 0 0 20px #00eaff;
}

.core {
  width: 40%;
  height: 40%;
  border-radius: 50%;

  background:
    radial-gradient(
      circle,
      white,
      #00eaff 35%,
      #0066ff 70%,
      transparent
    );

  box-shadow: 0 0 35px #00eaff;
  animation: pulse 2s infinite;
}

@keyframes rotate {
  to {
    transform: rotate(360deg);
  }
}

@keyframes reverseRotate {
  from {
    transform: rotate(360deg);
  }
  to {
    transform: rotate(0deg);
  }
}

@keyframes pulse {
  50% {
    transform: scale(1.12);
    box-shadow: 0 0 55px #00eaff;
  }
}

/* Status */

#status {
  font-size: 14px;
  letter-spacing: 2px;
  margin: 22px 0;
  text-shadow: 0 0 12px #00eaff;
}

/* Buttons */

.buttons {
  display: flex;
  gap: 10px;
  width: 100%;
  margin: 20px auto;
}

button {
  flex: 1;
  min-width: 0;

  padding: 13px 8px;
  border-radius: 9px;
  border: 1px solid #00eaff;

  background: rgba(0, 50, 90, 0.8);
  color: #00eaff;

  font-size: 12px;
  font-weight: bold;
  letter-spacing: 1px;

  box-shadow: 0 0 12px rgba(0, 234, 255, 0.25);
}

button:active {
  background: #00eaff;
  color: #001020;
}

/* Panels */

.panel {
  width: 100%;
  margin: 18px auto;
  padding: 15px 12px;

  border: 1px solid rgba(0, 234, 255, 0.5);
  border-radius: 12px;

  background: rgba(3, 17, 40, 0.88);

  box-shadow:
    0 0 15px rgba(0, 234, 255, 0.08);
}

.panel h3 {
  font-size: 12px;
  letter-spacing: 2px;
  margin-top: 5px;
}

.panel p {
  color: #b7efff;
  font-size: 13px;
  margin: 10px 0;
}

#log {
  color: white;
  font-size: 13px;
  line-height: 1.5;
  min-height: 35px;
  overflow-wrap: anywhere;
}

.footer {
  font-size: 9px;
  letter-spacing: 2px;
  color: #528ba8;
  margin-top: 25px;
}

/* Extra small phones */

@media (max-width: 360px) {
  .container {
    padding: 18px 12px;
  }

  h1 {
    font-size: 24px;
  }

  .reactor {
    width: 165px;
  }

  button {
    font-size: 11px;
  }
}
</style>
</head>

<body>

<div class="container">

<h1>J.A.R.V.I.S</h1>

<div class="subtitle">
PERSONAL AI ASSISTANT
</div>

<div class="reactor" id="reactor">
  <div class="ring ring1"></div>
  <div class="ring ring2"></div>
  <div class="ring ring3"></div>
  <div class="core"></div>
</div>

<div id="status">
SYSTEM STANDBY
</div>

<div class="buttons">
  <button onclick="startJarvis()">
    ACTIVATE
  </button>

  <button onclick="sleepJarvis()">
    SLEEP
  </button>
</div>

<div class="panel">
<h3>VOICE COMMANDS</h3>

<p>Hey Jarvis</p>
<p>Open WhatsApp</p>
<p>Open TikTok</p>
<p>Open YouTube</p>
<p>What can you do?</p>
<p>Go to sleep</p>
</div>

<div class="panel">
<h3>SYSTEM RESPONSE</h3>
<div id="log">
Waiting for activation...
</div>
</div>

<div class="footer">
JARVIS MOBILE SYSTEM
</div>

</div>

<script>
let active = false;
let recognition = null;
let audioContext = null;
let clapCount = 0;
let clapTimer = null;
let lastClap = 0;

const statusText =
  document.getElementById("status");

const log =
  document.getElementById("log");

const reactor =
  document.getElementById("reactor");

function speak(message) {
  if (!("speechSynthesis" in window)) return;

  speechSynthesis.cancel();

  const speech =
    new SpeechSynthesisUtterance(message);

  speech.rate = 1;
  speech.pitch = 0.9;

  speechSynthesis.speak(speech);
}

function startJarvis() {
  if (active) return;

  active = true;

  statusText.innerText = "JARVIS ONLINE";
  log.innerText = "Listening for commands...";

  reactor.classList.add("active");

  speak("Jarvis online. I am listening.");

  startListening();
}

function sleepJarvis() {
  active = false;

  if (recognition) {
    try {
      recognition.stop();
    } catch(e) {}
  }

  statusText.innerText = "SYSTEM STANDBY";
  log.innerText = "Jarvis is sleeping.";

  reactor.classList.remove("active");

  speak("System going to standby.");
}

function startListening() {
  const SpeechRecognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!SpeechRecognition) {
    log.innerText =
      "Please use Google Chrome.";
    return;
  }

  if (!active) return;

  recognition =
    new SpeechRecognition();

  recognition.lang = "en-US";
  recognition.continuous = true;
  recognition.interimResults = false;

  recognition.onresult = function(event) {
    const command =
      event.results[
        event.results.length - 1
      ][0].transcript.toLowerCase().trim();

    log.innerText = "You said: " + command;

    handleCommand(command);
  };

  recognition.onend = function() {
    if (active) {
      setTimeout(() => {
        if (active) startListening();
      }, 700);
    }
  };

  recognition.onerror = function(event) {
    log.innerText =
      "Voice error: " + event.error;
  };

  try {
    recognition.start();
  } catch(e) {}
}

function handleCommand(command) {
  if (
    command.includes("go to sleep") ||
    command.includes("sleep jarvis")
  ) {
    sleepJarvis();
    return;
  }

  if (command.includes("open whatsapp")) {
    speak("Opening WhatsApp.");

    window.location.href =
      "intent://send/#Intent;scheme=whatsapp;package=com.whatsapp;end";

    return;
  }

  if (command.includes("open tiktok")) {
    speak("Opening TikTok.");

    window.location.href =
      "https://www.tiktok.com/";

    return;
  }

  if (command.includes("open youtube")) {
    speak("Opening YouTube.");

    window.location.href =
      "https://www.youtube.com/";

    return;
  }

  if (command.includes("hey jarvis")) {
    speak("Yes. I am listening.");
    return;
  }

  if (command.includes("what can you do")) {
    speak(
      "I can open WhatsApp, TikTok and YouTube."
    );
    return;
  }

  speak("Command not recognized.");
}

/* Clap detection */

async function enableClapping() {
  try {
    const stream =
      await navigator.mediaDevices.getUserMedia({
        audio: true
      });

    audioContext = new (
      window.AudioContext ||
      window.webkitAudioContext
    )();

    await audioContext.resume();

    const source =
      audioContext.createMediaStreamSource(stream);

    const analyser =
      audioContext.createAnalyser();

    analyser.fftSize = 512;
    source.connect(analyser);

    const data =
      new Uint8Array(analyser.fftSize);

    function detectClap() {
      analyser.getByteTimeDomainData(data);

      let energy = 0;

      for (let i = 0; i < data.length; i++) {
        const value = (data[i] - 128) / 128;
        energy += value * value;
      }

      const volume =
        Math.sqrt(energy / data.length);

      const now = Date.now();

      if (
        volume > 0.30 &&
        now - lastClap > 350
      ) {
        lastClap = now;
        clapCount++;

        clearTimeout(clapTimer);

        clapTimer = setTimeout(() => {
          if (clapCount === 1 && !active) {
            startJarvis();
          }

          if (clapCount >= 2 && active) {
            sleepJarvis();
          }

          clapCount = 0;
        }, 650);
      }

      requestAnimationFrame(detectClap);
    }

    detectClap();

  } catch(error) {
    log.innerText =
      "Allow microphone access for clap activation.";
  }
}

window.addEventListener(
  "load",
  enableClapping
);
</script>

</body>
</html>

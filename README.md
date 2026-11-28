
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS AI Assistant</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  overflow-x: hidden;
  background: #020611;
  color: #00eaff;
  font-family: Arial, sans-serif;
  text-align: center;
  position: relative;
  isolation: isolate;
}

/* Futuristic animated background */

body::before {
  content: "";
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(
      rgba(0, 234, 255, 0.08) 1px,
      transparent 1px
    ),
    linear-gradient(
      90deg,
      rgba(0, 234, 255, 0.08) 1px,
      transparent 1px
    );
  background-size: 40px 40px;
  animation: gridMove 20s linear infinite;
  pointer-events: none;
  z-index: -2;
}

body::after {
  content: "";
  position: fixed;
  inset: -50%;
  background:
    radial-gradient(
      circle,
      rgba(0, 200, 255, 0.18),
      transparent 40%
    );
  animation: atmosphere 8s ease-in-out infinite alternate;
  pointer-events: none;
  z-index: -1;
}

@keyframes gridMove {
  from {
    background-position: 0 0;
  }
  to {
    background-position: 40px 40px;
  }
}

@keyframes atmosphere {
  from {
    transform: translate(-5%, -3%);
  }
  to {
    transform: translate(5%, 3%);
  }
}

.container {
  position: relative;
  z-index: 1;
  padding: 25px 15px;
  max-width: 600px;
  margin: auto;
}

h1 {
  font-size: 34px;
  letter-spacing: 6px;
  text-shadow: 0 0 15px #00eaff;
}

.subtitle {
  letter-spacing: 3px;
  font-size: 12px;
  color: #7cefff;
}

.circle {
  width: 190px;
  height: 190px;
  border: 3px solid #00eaff;
  border-radius: 50%;
  margin: 35px auto;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 55px;
  background: rgba(0, 30, 60, 0.5);
  box-shadow:
    0 0 25px #00eaff,
    inset 0 0 25px #00eaff;
}

.active {
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  50% {
    box-shadow:
      0 0 55px #00eaff,
      inset 0 0 40px #00eaff;
  }
}

#status {
  font-size: 17px;
  margin: 20px;
  text-shadow: 0 0 10px #00eaff;
}

button {
  background: #00eaff;
  color: #001018;
  border: none;
  border-radius: 10px;
  padding: 14px 20px;
  margin: 7px;
  font-weight: bold;
  font-size: 15px;
  box-shadow: 0 0 15px rgba(0, 234, 255, 0.4);
}

button:active {
  transform: scale(.95);
}

.panel {
  background: rgba(0, 15, 35, 0.75);
  border: 1px solid #00eaff;
  border-radius: 12px;
  padding: 15px;
  margin-top: 25px;
  box-shadow: 0 0 15px rgba(0, 234, 255, 0.15);
}

.panel h3 {
  letter-spacing: 2px;
}

.panel p {
  color: #b6f7ff;
}

#log {
  color: white;
  min-height: 45px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}
</style>
</head>

<body>

<div class="container">

<h1>J.A.R.V.I.S</h1>
<p class="subtitle">YOUR PERSONAL AI ASSISTANT</p>

<div class="circle" id="circle">J</div>

<div id="status">SYSTEM STANDBY</div>

<button onclick="startJarvis()">START JARVIS</button>
<button onclick="sleepJarvis()">SLEEP</button>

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
<div id="log">Waiting for activation...</div>
</div>

</div>

<script>
let active = false;
let recognition = null;
let clapCount = 0;
let clapTimer = null;
let lastClap = 0;
let audioContext = null;
let listeningForClaps = false;

const statusText = document.getElementById("status");
const log = document.getElementById("log");
const circle = document.getElementById("circle");

function speak(message) {
  if (!("speechSynthesis" in window)) return;

  speechSynthesis.cancel();

  const speech = new SpeechSynthesisUtterance(message);
  speech.rate = 1;
  speech.pitch = 0.9;
  speech.volume = 1;

  speechSynthesis.speak(speech);
}

function updateStatus(message) {
  statusText.innerText = message;
}

function startJarvis() {
  if (active) return;

  active = true;
  circle.classList.add("active");

  updateStatus("JARVIS IS ACTIVE");
  log.innerText = "Listening for commands...";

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

  circle.classList.remove("active");

  updateStatus("SYSTEM SLEEPING");
  log.innerText = "Jarvis is sleeping.";

  speak("Going to sleep. Clap once to wake me.");
}

function startListening() {
  const SpeechRecognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!SpeechRecognition) {
    updateStatus("VOICE RECOGNITION NOT SUPPORTED");
    log.innerText =
      "Use Google Chrome on Android.";
    return;
  }

  if (!active) return;

  if (recognition) {
    try {
      recognition.abort();
    } catch(e) {}
  }

  recognition = new SpeechRecognition();

  recognition.lang = "en-US";
  recognition.continuous = true;
  recognition.interimResults = false;

  recognition.onresult = function(event) {
    const result =
      event.results[event.results.length - 1][0]
      .transcript.toLowerCase().trim();

    log.innerText = "You said: " + result;

    handleCommand(result);
  };

  recognition.onerror = function(event) {
    log.innerText = "Microphone: " + event.error;
  };

  recognition.onend = function() {
    if (active) {
      setTimeout(() => {
        if (active) startListening();
      }, 500);
    }
  };

  try {
    recognition.start();
  } catch(e) {
    console.log(e);
  }
}

function handleCommand(command) {
  if (
    command.includes("go to sleep") ||
    command.includes("sleep jarvis") ||
    command.includes("deactivate")
  ) {
    sleepJarvis();
    return;
  }

  if (
    command.includes("open whatsapp") ||
    command.includes("launch whatsapp")
  ) {
    speak("Opening WhatsApp.");
    log.innerText = "Launching WhatsApp...";

    window.location.href =
      "intent://send/#Intent;scheme=whatsapp;package=com.whatsapp;end";

    return;
  }

  if (
    command.includes("open tiktok") ||
    command.includes("launch tiktok")
  ) {
    speak("Opening TikTok.");

    window.location.href =
      "https://www.tiktok.com/";

    return;
  }

  if (
    command.includes("open youtube") ||
    command.includes("launch youtube")
  ) {
    speak("Opening YouTube.");

    window.location.href =
      "https://www.youtube.com/";

    return;
  }

  if (
    command.includes("hey jarvis") ||
    command.includes("hello jarvis")
  ) {
    speak("Yes. I am listening.");
    return;
  }

  if (command.includes("what can you do")) {
    speak(
      "I can open WhatsApp, TikTok and YouTube. I can also respond to your voice commands."
    );
    return;
  }

  speak("I did not understand that command.");
}

/* Clap activation */

async function enableClapping() {
  if (listeningForClaps) return;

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

    listeningForClaps = true;

    function detectClap() {
      if (!listeningForClaps) return;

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
          } else if (clapCount >= 2 && active) {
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
      "Allow microphone access to use clapping.";
  }
}

window.addEventListener("load", () => {
  enableClapping();
});
</script>

</body>
</html>

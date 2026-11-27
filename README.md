
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>JARVIS AI Assistant</title>

<style>
body {
  background: #030914;
  color: #00eaff;
  font-family: Arial, sans-serif;
  text-align: center;
  padding: 20px;
}

h1 {
  font-size: 36px;
  letter-spacing: 6px;
  margin-top: 35px;
}

.circle {
  width: 185px;
  height: 185px;
  border: 3px solid #00eaff;
  border-radius: 50%;
  margin: 35px auto;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 65px;
  box-shadow: 0 0 25px #00eaff;
  transition: 0.3s;
}

.active {
  box-shadow: 0 0 45px #00ff88;
  border-color: #00ff88;
}

button {
  background: #00eaff;
  color: #001018;
  border: none;
  padding: 15px 25px;
  border-radius: 30px;
  font-size: 16px;
  font-weight: bold;
  margin: 10px;
}

#status {
  color: white;
  margin: 20px;
}

#response {
  font-size: 18px;
  margin-top: 25px;
  min-height: 45px;
}

.small {
  color: #8295a8;
  font-size: 13px;
}
</style>
</head>

<body>

<h1>J.A.R.V.I.S</h1>

<p>YOUR PERSONAL AI ASSISTANT</p>

<div class="circle" id="circle">🤖</div>

<p id="status">Jarvis is sleeping.</p>

<button onclick="activateJarvis()">
ACTIVATE CLAP MODE 👏
</button>

<button onclick="stopJarvis()">
STOP JARVIS
</button>

<p id="response">
Hello! Clap once to wake me up.
</p>

<p class="small">
Microphone must remain enabled.
</p>

<script>

// =================================
// JARVIS SETTINGS
// =================================

let audioContext;
let analyser;
let microphone;
let audioStream;
let clapMode = false;
let commandMode = false;
let lastClap = 0;

const statusText =
document.getElementById("status");

const responseText =
document.getElementById("response");

const circle =
document.getElementById("circle");

const SpeechRecognition =
window.SpeechRecognition ||
window.webkitSpeechRecognition;

let recognition;

if (SpeechRecognition) {

  recognition = new SpeechRecognition();

  recognition.lang = "en-US";
  recognition.continuous = false;
  recognition.interimResults = false;

  recognition.onresult = function(event) {

    const command =
    event.results[0][0].transcript.toLowerCase();

    responseText.innerText =
    "You said: " + command;

    processCommand(command);

  };

  recognition.onerror = function(event) {

    statusText.innerText =
    "Voice error: " + event.error;

  };

  recognition.onend = function() {

    commandMode = false;

    if (clapMode) {
      statusText.innerText =
      "Clap once to wake Jarvis again.";
      circle.classList.remove("active");
    }

  };

}


// =================================
// VOICE RESPONSE
// =================================

function speak(message) {

  speechSynthesis.cancel();

  const voice =
  new SpeechSynthesisUtterance(message);

  voice.lang = "en-US";
  voice.rate = 1;
  voice.pitch = 0.9;

  speechSynthesis.speak(voice);

  responseText.innerText = message;

}


// =================================
// ACTIVATE CLAP DETECTION
// =================================

async function activateJarvis() {

  try {

    if (!SpeechRecognition) {

      speak("Please use Google Chrome for voice recognition.");
      return;

    }

    statusText.innerText =
    "Requesting microphone permission...";

    audioStream =
    await navigator.mediaDevices.getUserMedia({
      audio: true
    });

    audioContext =
    new (window.AudioContext ||
    window.webkitAudioContext)();

    await audioContext.resume();

    microphone =
    audioContext.createMediaStreamSource(audioStream);

    analyser =
    audioContext.createAnalyser();

    analyser.fftSize = 1024;

    microphone.connect(analyser);

    clapMode = true;

    statusText.innerText =
    "Jarvis is listening for a clap.";

    responseText.innerText =
    "Clap once to wake me up!";

    detectClap();

  }

  catch(error) {

    statusText.innerText =
    "Microphone permission failed.";

    speak("Please allow microphone access.");

  }

}


// =================================
// SINGLE CLAP DETECTOR
// =================================

function detectClap() {

  if (!clapMode) return;

  const data =
  new Uint8Array(analyser.fftSize);

  analyser.getByteTimeDomainData(data);

  let sum = 0;
  let peak = 0;

  for (let i = 0; i < data.length; i++) {

    const sample =
    (data[i] - 128) / 128;

    sum += sample * sample;

    peak = Math.max(peak, Math.abs(sample));

  }

  const rms =
  Math.sqrt(sum / data.length);

  const now = Date.now();

  // Detect one loud, sudden sound.
  // Adjust these thresholds if needed.

  if (
    rms > 0.13 &&
    peak > 0.55 &&
    now - lastClap > 1500 &&
    !commandMode
  ) {

    lastClap = now;

    wakeJarvis();

  }

  requestAnimationFrame(detectClap);

}


// =================================
// WAKE JARVIS AFTER ONE CLAP
// =================================

function wakeJarvis() {

  if (!clapMode || commandMode) return;

  commandMode = true;

  circle.classList.add("active");

  statusText.innerText =
  "CLAP DETECTED!";

  speak("Yes, I'm listening.");

  // Give the spoken response time to finish.

  setTimeout(function() {

    if (!clapMode) return;

    statusText.innerText =
    "Speak your command now.";

    try {

      recognition.start();

    }

    catch(error) {

      statusText.innerText =
      "Voice recognition could not start. Try again.";

      commandMode = false;

    }

  }, 1200);

}


// =================================
// OPEN APPS AND PROCESS COMMANDS
// =================================

function openApp(url, message) {

  speak(message);

  setTimeout(function() {

    window.location.href = url;

  }, 900);

}


function processCommand(command) {

  if (
    command.includes("open tiktok") ||
    command.includes("open tik tok")
  ) {

    openApp(
      "https://www.tiktok.com/",
      "Opening TikTok."
    );

  }

  else if (
    command.includes("open whatsapp") ||
    command.includes("open whats app")
  ) {

    openApp(
      "https://wa.me/",
      "Opening WhatsApp."
    );

  }

  else if (
    command.includes("open youtube") ||
    command.includes("open you tube")
  ) {

    openApp(
      "https://www.youtube.com/",
      "Opening YouTube."
    );

  }

  else if (
    command.includes("good morning") ||
    command.includes("morning briefing")
  ) {

    morningBriefing();

  }

  else if (
    command.includes("what time is it")
  ) {

    speak(
      "The time is " +
      new Date().toLocaleTimeString()
    );

  }

  else if (
    command.includes("who are you")
  ) {

    speak(
      "I am Jarvis, your personal AI assistant."
    );

  }

  else if (
    command.includes("hello") ||
    command.includes("hey jarvis")
  ) {

    speak("Hello! How can I help you?");

  }

  else {

    speak(
      "Sorry, I don't understand that command yet."
    );

  }

}


// =================================
// MORNING BRIEFING
// =================================

function morningBriefing() {

  const today =
  new Date().toDateString();

  const time =
  new Date().toLocaleTimeString();

  speak(
    "Good morning! " +
    "Today is " + today +
    ". The time is " + time +
    ". Your Jarvis assistant is ready. " +
    "Have a wonderful day!"
  );

}


// =================================
// STOP JARVIS
// =================================

function stopJarvis() {

  clapMode = false;
  commandMode = false;

  if (recognition) {

    try {
      recognition.stop();
    } catch(error) {}

  }

  if (audioStream) {

    audioStream.getTracks().forEach(track => {
      track.stop();
    });

  }

  if (audioContext) {
    audioContext.close();
  }

  speechSynthesis.cancel();

  circle.classList.remove("active");

  statusText.innerText =
  "Jarvis is sleeping.";

  responseText.innerText =
  "Clap mode disabled.";

}

</script>

</body>
</html>

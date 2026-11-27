
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS AI</title>

<style>
body {
  background: #050b16;
  color: #00eaff;
  font-family: Arial, sans-serif;
  text-align: center;
  padding: 20px;
}

h1 {
  font-size: 35px;
  letter-spacing: 5px;
  margin-top: 35px;
}

.circle {
  width: 180px;
  height: 180px;
  border: 4px solid #00eaff;
  border-radius: 50%;
  margin: 35px auto;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 0 25px #00eaff;
  font-size: 65px;
}

button {
  background: #00eaff;
  color: #001018;
  border: none;
  padding: 15px 25px;
  border-radius: 30px;
  font-size: 16px;
  font-weight: bold;
  margin: 8px;
}

#status {
  margin: 20px;
  color: white;
}

#response {
  color: #00eaff;
  font-size: 18px;
  margin-top: 25px;
}

</style>
</head>

<body>

<h1>J.A.R.V.I.S</h1>
<p>YOUR PERSONAL AI ASSISTANT</p>

<div class="circle">🤖</div>

<p id="status">Jarvis is waiting...</p>

<button onclick="startListening()">
ACTIVATE JARVIS 🎤
</button>

<button onclick="stopListening()">
STOP
</button>

<p id="response">
Hello! I am Jarvis. How can I help you?
</p>

<script>

const statusText = document.getElementById("status");
const responseText = document.getElementById("response");

const SpeechRecognition =
window.SpeechRecognition ||
window.webkitSpeechRecognition;

let recognition;
let listening = false;

if (SpeechRecognition) {

  recognition = new SpeechRecognition();

  recognition.lang = "en-US";
  recognition.continuous = true;
  recognition.interimResults = false;

  recognition.onstart = function() {
    listening = true;
    statusText.innerText = "Jarvis is listening...";
  };

  recognition.onend = function() {
    listening = false;
    statusText.innerText = "Listening stopped.";

  };

  recognition.onresult = function(event) {

    const last =
    event.results[event.results.length - 1];

    if (!last.isFinal) return;

    const command =
    last[0].transcript.toLowerCase().trim();

    responseText.innerText = "You said: " + command;

    processCommand(command);

  };

  recognition.onerror = function(event) {
    statusText.innerText =
    "Microphone error: " + event.error;
  };

} else {

  statusText.innerText =
  "Please use Google Chrome for voice recognition.";

}


function speak(message) {

  speechSynthesis.cancel();

  const speech =
  new SpeechSynthesisUtterance(message);

  speech.lang = "en-US";
  speech.rate = 1;
  speech.pitch = 0.9;

  speechSynthesis.speak(speech);

  responseText.innerText = message;

}


function startListening() {

  if (!recognition) {
    speak("Voice recognition is not supported.");
    return;
  }

  if (!listening) {
    recognition.start();
  }

}


function stopListening() {

  if (recognition && listening) {
    recognition.stop();
  }

  speechSynthesis.cancel();

  statusText.innerText = "Jarvis is sleeping.";

}


function openApp(app, url, message) {

  speak(message);

  window.location.href = url;

}


function processCommand(command) {

  if (
    command.includes("open tiktok") ||
    command.includes("open tik tok")
  ) {

    openApp(
      "TikTok",
      "https://www.tiktok.com/",
      "Opening TikTok."
    );

  }

  else if (
    command.includes("open whatsapp") ||
    command.includes("open whats app")
  ) {

    openApp(
      "WhatsApp",
      "https://wa.me/",
      "Opening WhatsApp."
    );

  }

  else if (
    command.includes("open youtube") ||
    command.includes("open you tube")
  ) {

    openApp(
      "YouTube",
      "https://www.youtube.com/",
      "Opening YouTube."
    );

  }

  else if (
    command.includes("hello jarvis") ||
    command.includes("hey jarvis")
  ) {

    speak("Hello! I am online. What can I do for you?");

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

    const now = new Date();

    speak("The time is " +
    now.toLocaleTimeString());

  }

  else if (
    command.includes("who are you")
  ) {

    speak("I am Jarvis, your personal voice assistant.");

  }

  else if (
    command.includes("stop listening")
  ) {

    stopListening();

  }

  else {

    speak("Sorry, I do not understand that command yet.");

  }

}


function morningBriefing() {

  const now = new Date();

  const time = now.toLocaleTimeString();

  const date = now.toDateString();

  speak(
    "Good morning! Welcome back. " +
    "Today is " + date +
    ". The current time is " + time +
    ". Your Jarvis assistant is ready. " +
    "Have a wonderful day!"
  );

}

</script>

</body>
</html>

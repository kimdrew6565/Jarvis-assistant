
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS AI</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #050b18;
  color: #00eaff;
  text-align: center;
}

header {
  padding: 25px 10px;
  border-bottom: 1px solid #00eaff;
}

h1 {
  font-size: 35px;
  letter-spacing: 5px;
  text-shadow: 0 0 15px #00eaff;
}

.circle {
  width: 170px;
  height: 170px;
  border: 3px solid #00eaff;
  border-radius: 50%;
  margin: 45px auto 25px;
  box-shadow: 0 0 25px #00eaff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 65px;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  50% {
    box-shadow: 0 0 45px #00eaff;
  }
}

button {
  background: #00eaff;
  color: #00111a;
  border: none;
  padding: 14px 25px;
  border-radius: 30px;
  font-size: 16px;
  font-weight: bold;
  margin: 10px;
  cursor: pointer;
}

input {
  width: 85%;
  padding: 15px;
  border-radius: 25px;
  border: 1px solid #00eaff;
  background: #101c30;
  color: white;
  margin-top: 20px;
  font-size: 16px;
}

#response {
  padding: 20px;
  color: white;
  min-height: 60px;
}
</style>
</head>

<body>

<header>
<h1>J.A.R.V.I.S</h1>
<p>YOUR PERSONAL AI ASSISTANT</p>
</header>

<div class="circle">◉</div>

<h2>System Online</h2>
<p id="status">Ready for your command.</p>

<button onclick="startJarvis()">🎤 ACTIVATE JARVIS</button>

<div>
<input id="command" placeholder="Type your command here...">
<button onclick="sendCommand()">SEND</button>
</div>

<div id="response">Awaiting instructions...</div>

<script>
function speak(text) {
  let speech = new SpeechSynthesisUtterance(text);
  speechSynthesis.speak(speech);
}

function startJarvis() {
  const Recognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!Recognition) {
    document.getElementById("response").innerText =
      "Voice recognition is not supported in this browser. Please type your command.";
    return;
  }

  let recognition = new Recognition();
  recognition.lang = "en-US";

  recognition.onstart = function() {
    document.getElementById("status").innerText =
      "Listening...";
  };

  recognition.onresult = function(event) {
    let command = event.results[0][0].transcript;
    document.getElementById("command").value = command;
    processCommand(command);
  };

  recognition.onerror = function() {
    document.getElementById("status").innerText =
      "Voice recognition error. Try typing.";
  };

  recognition.start();
}

function sendCommand() {
  let command = document.getElementById("command").value;
  processCommand(command);
}

function processCommand(command) {
  command = command.toLowerCase();

  let answer = "I am still learning that command.";

  if (command.includes("hello")) {
    answer = "Hello! I am Jarvis. How can I help you?";
  }

  else if (command.includes("your name")) {
    answer = "My name is Jarvis, your personal assistant.";
  }

  else if (command.includes("time")) {
    answer = "The time is " +
      new Date().toLocaleTimeString();
  }

  else if (command.includes("date")) {
    answer = "Today's date is " +
      new Date().toDateString();
  }

  else if (command.includes("open youtube")) {
    answer = "Opening YouTube.";
    window.open("https://www.youtube.com", "_blank");
  }

  else if (command.includes("open google")) {
    answer = "Opening Google.";
    window.open("https://www.google.com", "_blank");
  }

  else if (command.includes("who are you")) {
    answer = "I am Jarvis, your digital assistant.";
  }

  else if (command.includes("thank you")) {
    answer = "You are welcome!";
  }

  document.getElementById("response").innerText = answer;
  document.getElementById("status").innerText =
    "Command processed.";

  speak(answer);
}
</script>

</body>
</html>


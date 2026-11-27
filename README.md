
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS AI</title>
<style>
body {
  background: #050b18;
  color: #00eaff;
  font-family: Arial;
  text-align: center;
  padding: 30px 15px;
}
h1 {
  margin-top: 50px;
  font-size: 38px;
}
button {
  background: #00eaff;
  color: #001018;
  border: none;
  padding: 15px 25px;
  border-radius: 25px;
  font-size: 18px;
  margin: 15px;
}
#status {
  margin-top: 30px;
  font-size: 18px;
}
</style>
</head>
<body>

<h1>J.A.R.V.I.S</h1>
<p>Your Personal AI Assistant</p>

<button onclick="startJarvis()">ACTIVATE JARVIS</button>
<p id="status">Waiting for activation...</p>

<script>
const statusText = document.getElementById("status");

function speak(text) {
  statusText.innerText = text;
  let voice = new SpeechSynthesisUtterance(text);
  voice.lang = "en-US";
  speechSynthesis.speak(voice);
}

function openApp(app) {
  const links = {
    whatsapp: "whatsapp://",
    tiktok: "snssdk1233://",
    youtube: "vnd.youtube://"
  };

  window.location.href = links[app];
}

function startJarvis() {
  const SpeechRecognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!SpeechRecognition) {
    speak("Sorry, voice recognition is not supported in this browser.");
    return;
  }

  const recognition = new SpeechRecognition();
  recognition.lang = "en-US";
  recognition.continuous = true;
  recognition.interimResults = false;

  recognition.onresult = function(event) {
    const command = event.results[event.results.length - 1][0].transcript.toLowerCase();

    statusText.innerText = "You said: " + command;

    if (command.includes("hey jarvis")) {
      speak("Yes, I am listening.");
    }

    else if (command.includes("open whatsapp")) {
      speak("Opening WhatsApp.");
      setTimeout(() => openApp("whatsapp"), 1000);
    }

    else if (command.includes("open tiktok")) {
      speak("Opening TikTok.");
      setTimeout(() => openApp("tiktok"), 1000);
    }

    else if (command.includes("open youtube")) {
      speak("Opening YouTube.");
      setTimeout(() => openApp("youtube"), 1000);
    }

    else if (command.includes("your name")) {
      speak("My name is Jarvis, your personal assistant.");
    }

    else if (command.includes("what time")) {
      speak("The time is " + new Date().toLocaleTimeString());
    }

    else if (command.includes("how are you")) {
      speak("I am functioning perfectly. How can I help you?");
    }

    else if (command.includes("stop listening")) {
      recognition.stop();
      speak("Going offline. Goodbye.");
    }

    else {
      speak("I don't know that command yet. Teach me something new.");
    }
  };

  recognition.onerror = function(event) {
    statusText.innerText = "Microphone error: " + event.error;
  };

  recognition.onend = function() {
    statusText.innerText += " (Voice recognition stopped)";
  };

  recognition.start();
  speak("Jarvis is now online. I am listening.");
}
</script>

</body>
</html>

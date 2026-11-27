
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS AI</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#050b18;color:#00eaff;
 font-family:Arial;text-align:center
}
header{padding:20px;border-bottom:1px solid #00eaff}
h1{letter-spacing:6px;text-shadow:0 0 15px #00eaff}
.circle{
 width:170px;height:170px;border:3px solid #00eaff;
 border-radius:50%;margin:40px auto;
 display:flex;align-items:center;justify-content:center;
 font-size:60px;box-shadow:0 0 25px #00eaff;
 animation:pulse 2s infinite
}
@keyframes pulse{50%{box-shadow:0 0 45px #00eaff}}
button{
 background:#00eaff;color:#00111a;border:0;
 padding:15px 25px;border-radius:30px;
 font-size:16px;font-weight:bold;margin:10px
}
input{
 width:85%;padding:15px;border-radius:25px;
 background:#101c30;color:white;border:1px solid #00eaff
}
#response{color:white;padding:20px;min-height:60px}
</style>
</head>
<body>

<header>
<h1>J.A.R.V.I.S</h1>
<p>YOUR PERSONAL AI ASSISTANT</p>
</header>

<div class="circle">◉</div>
<h2>System Online</h2>
<p id="status">Tap activate and say "Hey Jarvis"</p>

<button onclick="startJarvis()">🎤 ACTIVATE JARVIS</button>

<div>
<input id="command" placeholder="Type your command">
<button onclick="sendCommand()">SEND</button>
</div>

<div id="response">Awaiting instructions...</div>

<script>
const Recognition =
 window.SpeechRecognition ||
 window.webkitSpeechRecognition;

let recognition;
let listening = false;

function speak(text){
 let speech = new SpeechSynthesisUtterance(text);
 speech.lang = "en-US";
 speechSynthesis.speak(speech);
}

function startJarvis(){
 if(!Recognition){
  document.getElementById("status").innerText =
  "Voice recognition unavailable. Try Chrome.";
  return;
 }

 if(listening) return;

 recognition = new Recognition();
 recognition.lang = "en-US";
 recognition.continuous = true;
 recognition.interimResults = false;

 recognition.onstart = () => {
  listening = true;
  document.getElementById("status").innerText =
  "Listening for Hey Jarvis...";
 };

 recognition.onresult = (event) => {
  let transcript =
  event.results[event.results.length-1][0].transcript
  .toLowerCase().trim();

  if(transcript.includes("hey jarvis")){
   document.getElementById("status").innerText =
   "Jarvis activated!";
   speak("Yes, I am listening. How can I help?");
  } else if(
   document.getElementById("status").innerText.includes("activated")
  ){
   processCommand(transcript);
  }
 };

 recognition.onerror = () => {
  listening = false;
  document.getElementById("status").innerText =
  "Voice error. Tap activate again.";
 };

 recognition.onend = () => {
  listening = false;
  document.getElementById("status").innerText =
  "Listening stopped. Tap activate again.";
 };

 recognition.start();
}

function sendCommand(){
 processCommand(document.getElementById("command").value);
}

function processCommand(command){
 command = command.toLowerCase();
 let answer = "I am still learning that command.";

 if(command.includes("hello"))
  answer = "Hello! How can I help you?";
 else if(command.includes("time"))
  answer = "The time is " + new Date().toLocaleTimeString();
 else if(command.includes("date"))
  answer = "Today is " + new Date().toDateString();
 else if(command.includes("your name"))
  answer = "I am Jarvis, your personal assistant.";
 else if(command.includes("who are you"))
  answer = "I am your personal digital assistant.";
 else if(command.includes("thank you"))
  answer = "You are welcome!";
 else if(command.includes("open youtube")){
  answer = "Opening YouTube.";
  window.open("https://youtube.com","_blank");
 }
 else if(command.includes("open google")){
  answer = "Opening Google.";
  window.open("https://google.com","_blank");
 }

 document.getElementById("response").innerText = answer;
 speak(answer);
}
</script>

</body>
</html>

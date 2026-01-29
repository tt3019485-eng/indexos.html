<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>System Breach Warning</title>
<style>
body{
  margin:0;
  background:black;
  color:red;
  font-family:monospace;
  overflow:hidden;
}
#terminal{
  position:fixed;
  inset:0;
  font-size:12px;
  opacity:0.25;
  color:#0f0;
  white-space:pre-wrap;
  pointer-events:none;
}
#warning{
  position:absolute;
  top:10%;
  left:50%;
  transform:translateX(-50%);
  padding:20px;
  width:320px;
  background:rgba(50,0,0,0.8);
  border:2px solid red;
  animation:flicker 0.15s infinite;
  text-align:center;
}
#pinBox{
  margin-top:10px;
  font-size:22px;
  letter-spacing:10px;
  border:1px solid red;
  padding:10px;
  background:rgba(0,0,0,0.6);
}
#timer{
  margin-top:15px;
  font-size:26px;
  color:#ff2222;
}
#scan{
  margin-top:20px;
  padding:15px;
  border:1px solid red;
  background:rgba(20,0,0,0.6);
  font-size:14px;
  animation:scanFail 2s infinite;
}
#flash{
  position:fixed;
  inset:0;
  background:red;
  opacity:0;
  pointer-events:none;
}
#exit{
  position:fixed;
  bottom:8px;
  right:8px;
  width:15px;
  height:15px;
  opacity:0.08;
  background:white;
  border-radius:50%;
  z-index:9999;
}
@keyframes flicker{0%{opacity:1}50%{opacity:.7}100%{opacity:1}}
@keyframes scanFail{0%{border-color:red}50%{border-color:darkred}100%{border-color:red}}
@keyframes shake{
  0%{transform:translate(0,0)}
  25%{transform:translate(3px,-3px)}
  50%{transform:translate(-3px,3px)}
  75%{transform:translate(4px,2px)}
  100%{transform:translate(0,0)}
}
</style>
</head>
<body>

<div id="terminal"></div>

<div id="warning">
  <h2>⚠ SYSTEM BREACH DETECTED</h2>
  <p>Data anda berpotensi bocor.</p>
  <p>Validasi Keamanan Dibutuhkan :</p>
  <div id="pinBox">• • • •</div>
  <div id="timer">02:00</div>
  <div id="scan">Scanning wajah...<br>❌ Gagal</div>
  <small>(tap layar untuk mulai)</small>
</div>

<div id="flash"></div>
<button id="exit"></button>

<!-- AUDIO -->
<audio id="sirine" loop src="https://actions.google.com/sounds/v1/alarms/alarm_clock.ogg"></audio>
<audio id="beep" src="https://actions.google.com/sounds/v1/alarms/beep_short.ogg"></audio>
<audio id="error" src="https://actions.google.com/sounds/v1/alarms/alarm_short.ogg"></audio>

<script>
const terminal = document.getElementById("terminal");
const sirine = document.getElementById("sirine");
const beep = document.getElementById("beep");
const errorSound = document.getElementById("error");

let soundUnlocked = false;

// UNLOCK SOUND (1 TAP)
document.body.addEventListener("click",()=>{
  if(soundUnlocked) return;
  soundUnlocked = true;
  sirine.play();
},{once:true});

// TERMINAL TEXT + BEEP
setInterval(()=>{
  terminal.textContent += "\n> " + Math.random().toString(16).slice(2,20);
  terminal.scrollTop = terminal.scrollHeight;
  if(soundUnlocked){
    beep.currentTime = 0;
    beep.play();
  }
  if(terminal.textContent.length>3000) terminal.textContent="";
},120);

// FLASH + ERROR SOUND
function flash(){
  const f=document.getElementById("flash");
  f.style.opacity=0.8;
  if(soundUnlocked){
    errorSound.currentTime=0;
    errorSound.play();
  }
  setTimeout(()=>f.style.opacity=0,150);
}
setInterval(flash,900);

// SHAKE SCREEN
setInterval(()=>{
  document.body.style.animation="shake 0.2s";
  setTimeout(()=>document.body.style.animation="",250);
},1300);

// TIMER
let time=120;
setInterval(()=>{
  time--;
  if(time<0) return;
  let m=String(Math.floor(time/60)).padStart(2,"0");
  let s=String(time%60).padStart(2,"0");
  timer.innerText=`${m}:${s}`;
  if(time===30 && soundUnlocked) errorSound.play();
},1000);

// EXIT
exit.onclick=()=>{
  alert("Simulasi selesai!");
  location.reload();
};
</script>

</body>
</html>

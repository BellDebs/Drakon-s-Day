<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>System Awakening</title>

<style>
body{
background:#000;
color:#00ffcc;
font-family:monospace;
margin:0;
text-align:center;
overflow:hidden;
}

/* CENTER */
.center{
position:absolute;
top:50%;
left:50%;
transform:translate(-50%,-50%);
width:90%;
max-width:650px;
}

/* SYSTEM TEXT */
.system{
font-weight:bold;
font-size:18px;
white-space:pre-line;
text-shadow:0 0 8px #00ffcc;
}

/* INPUT */
input{
padding:12px;
width:80%;
background:black;
border:1px solid #00ffcc;
color:#00ffcc;
font-size:18px;
text-align:center;
}

/* BUTTON */
button{
margin-top:15px;
padding:12px 25px;
background:#00ffcc;
border:none;
font-weight:bold;
cursor:pointer;
}

/* STATUS WINDOW */
.status{
border:2px solid #00ffcc;
padding:25px;
margin-top:20px;
box-shadow:0 0 20px #00ffcc;
display:none;
animation:fade 1s forwards;
}

@keyframes fade{
from{opacity:0;transform:scale(.9);}
to{opacity:1;transform:scale(1);}
}

.hidden{display:none;}
</style>
</head>

<body>

<div id="screen" class="center system"></div>

<div id="inputBox" class="center hidden">
<p>>> AUTHENTICATION REQUIRED</p>
<input id="password" placeholder="Enter Password">
<br>
<button onclick="login()">CONFIRM</button>
<p id="error"></p>
</div>

<div id="rewardBtnBox" class="center hidden">
<button onclick="askCode()">ACCEPT REWARD</button>
</div>

<div id="statusBox" class="center status">
<h2>STATUS WINDOW</h2>

<p>Name: <b>Drakon</b></p>
<p>Race: Human</p>

<p id="perkText"></p>

<p>>> REWARD SUCCESSFULLY APPLIED</p>
<p>I hope you like it 🎉</p>
</div>

<script>

/* SYSTEM TYPE EFFECT */
const lines=[
">>> SYSTEM REBOOTING...",
">>> CORE RESTORED",
">>> MEMORY LINK ESTABLISHED",
"",
"IDENTITY RECORD FOUND",
"",
"Emmanuel",
"Praise",
"Sunbola",
"",
"Codename Detected:",
"DRAKON",
""
];

let i=0;
function type(){
if(i<lines.length){
document.getElementById("screen").innerHTML+=lines[i]+"\n";
i++;
setTimeout(type,400);
}else{
setTimeout(()=>{
document.getElementById("screen").classList.add("hidden");
document.getElementById("inputBox").classList.remove("hidden");
},800);
}
}
type();

/* LOGIN */
function login(){
let pass=document.getElementById("password").value.toLowerCase();

if(pass==="drakon"){
document.getElementById("inputBox").classList.add("hidden");

showGreeting();
}else{
document.getElementById("error").innerText="ACCESS DENIED";
}
}

/* GREETING */
function showGreeting(){
let msg=`>>> ACCESS GRANTED

SYSTEM ANNOUNCEMENT

Today marks the activation anniversary
of Host: Drakon.

May your life be filled with joy,
success and happiness.

Your dreams shall manifest.
Your future shall rise.

>>> SYSTEM BLESSING AVAILABLE`;

let box=document.getElementById("screen");
box.innerHTML="";
box.classList.remove("hidden");

let n=0;
function write(){
if(n<msg.length){
box.innerHTML+=msg.charAt(n);
n++;
setTimeout(write,30);
}else{
document.getElementById("rewardBtnBox")
.classList.remove("hidden");
}
}
write();
}

/* SECRET CODE */
function askCode(){
let code=prompt("ENTER SECRET CODE:");

if(code && code.toUpperCase()==="D"){
applyReward();
}else{
alert("INVALID CODE");
}
}

/* REWARD SYSTEM */
function applyReward(){

document.getElementById("rewardBtnBox")
.classList.add("hidden");

let perks=[
"Perks Added:",
"Wealth +100",
"Health +100",
"Happiness +100"
];

let p=0;
let text="";

document.getElementById("statusBox")
.style.display="block";

function addPerk(){
if(p<perks.length){
text+=perks[p]+"\n";
document.getElementById("perkText").innerText=text;
p++;
setTimeout(addPerk,700);
}
}
addPerk();
}

</script>

</body>
</html>

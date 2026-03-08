<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>GLOBAL SEARCH SYSTEM</title>

<style>

body{
background:black;
color:#00ff00;
font-family:monospace;
padding:20px;
margin:0;
}

canvas{
position:fixed;
top:0;
left:0;
z-index:-1;
pointer-events:none;
}

button{
background:black;
color:#00ff00;
border:1px solid #00ff00;
padding:10px;
margin:5px;
cursor:pointer;
}

button:hover{
background:#00ff00;
color:black;
}

input{
background:black;
border:1px solid #00ff00;
color:#00ff00;
padding:8px;
}

#terminal{
border:1px solid #00ff00;
height:300px;
overflow:auto;
padding:10px;
margin-top:20px;
background:rgba(0,0,0,0.8);
}

#progress{
width:100%;
height:18px;
border:1px solid #00ff00;
margin-top:10px;
}

#bar{
height:100%;
width:0%;
background:#00ff00;
}

</style>
</head>

<body>

<canvas id="matrix"></canvas>

<h2>GLOBAL SEARCH PANEL</h2>

<input id="query" placeholder="Введите данные">

<br><br>

<button onclick="runProcess('Поиск по БД')">Найти по БД</button>
<button onclick="runProcess('Поиск по номеру телефона')">Поиск по номеру телефона</button>
<button onclick="runProcess('Поиск по VK')">Поиск по VK</button>
<button onclick="runProcess('Поиск по фото')">Поиск по фото</button>
<button onclick="clearTerminal()">Очистить терминал</button>

<div id="progress">
<div id="bar"></div>
</div>

<div id="terminal"></div>

<script>

const terminal=document.getElementById("terminal");
const bar=document.getElementById("bar");

function typeText(text){

let div=document.createElement("div");
terminal.appendChild(div);

let i=0;

let interval=setInterval(()=>{

div.textContent="> "+text.substring(0,i);
i++;

if(i>text.length) clearInterval(interval);

terminal.scrollTop=terminal.scrollHeight;

},20);

}

function runProcess(name){

bar.style.width="0%";

typeText(name+" запущен...");
typeText("Подключение к серверу...");

let progress=0;

let interval=setInterval(()=>{

progress+=10;
bar.style.width=progress+"%";

if(progress==30) typeText("Сканирование базы...");
if(progress==60) typeText("Анализ информации...");
if(progress==90) typeText("Формирование отчета...");

if(progress>=100){

clearInterval(interval);

typeText("Поиск завершён ✔");

setTimeout(fakeData,800);

}

},300);

}

function fakeData(){

const names=["Alex","Max","Ivan","Daniel","Nikita"];
const cities=["Helsinki","Berlin","Warsaw","Prague","Tallinn"];
const domains=["mail.com","proton.me","datahub.net","cyber.io"];

let name=names[Math.floor(Math.random()*names.length)];
let city=cities[Math.floor(Math.random()*cities.length)];

let phone="+7"+Math.floor(9000000000+Math.random()*1000000000);

let email=name.toLowerCase()+Math.floor(Math.random()*99)+"@"+domains[Math.floor(Math.random()*domains.length)];

typeText("----- RESULT -----");
typeText("Name: "+name);
typeText("City: "+city);
typeText("Phone: "+phone);
typeText("Email: "+email);
typeText("Status: Active");
typeText("------------------");

}

function clearTerminal(){
terminal.innerHTML="";
}

const canvas=document.getElementById("matrix");
const ctx=canvas.getContext("2d");

function resizeCanvas(){
canvas.width=window.innerWidth;
canvas.height=window.innerHeight;
}

resizeCanvas();
window.addEventListener("resize",resizeCanvas);

const letters="01ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const fontSize=14;

let columns=Math.floor(canvas.width/fontSize);
let drops=[];

for(let x=0;x<columns;x++){
drops[x]=1;
}

function draw(){

ctx.fillStyle="rgba(0,0,0,0.05)";
ctx.fillRect(0,0,canvas.width,canvas.height);

ctx.fillStyle="#0f0";
ctx.font=fontSize+"px monospace";

for(let i=0;i<drops.length;i++){

let text=letters[Math.floor(Math.random()*letters.length)];

ctx.fillText(text,i*fontSize,drops[i]*fontSize);

if(drops[i]*fontSize>canvas.height && Math.random()>0.975)
drops[i]=0;

drops[i]++;

}

}

setInterval(draw,33);

</script>

</body>
</html>

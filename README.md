# hill-climb-game
this game similar to hill climd racing and i took 12+ make hours
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hill Climb Ultra Graphics</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{
overflow:hidden;
background:black;
}

canvas{
display:block;
}

.menu{
position:absolute;
width:100%;
height:100%;
background:linear-gradient(#1e88e5,#0d47a1);
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
z-index:20;
}

.title{
font-size:75px;
font-weight:bold;
color:white;
text-shadow:5px 5px 15px black;
margin-bottom:40px;
}

.menu button{
width:280px;
padding:18px;
margin:12px;
border:none;
border-radius:16px;
font-size:28px;
cursor:pointer;
background:white;
transition:0.2s;
font-weight:bold;
}

.menu button:hover{
transform:scale(1.06);
}

.ui{
position:absolute;
top:15px;
left:15px;
color:white;
font-size:22px;
font-weight:bold;
line-height:1.5;
text-shadow:3px 3px 10px black;
z-index:10;
display:none;
}

.controls{
position:absolute;
bottom:20px;
width:100%;
display:none;
justify-content:space-between;
padding:0 35px;
z-index:15;
}

.btn{
width:100px;
height:100px;
border:none;
border-radius:50%;
font-size:40px;
background:rgba(255,255,255,0.12);
color:white;
backdrop-filter:blur(10px);
}

.btn:active{
transform:scale(0.92);
}

.gameover{
position:absolute;
top:50%;
left:50%;
transform:translate(-50%,-50%);
color:white;
text-align:center;
display:none;
z-index:30;
}

.gameover h1{
font-size:85px;
text-shadow:5px 5px 20px black;
}

.gameover button{
margin-top:20px;
padding:15px 35px;
font-size:25px;
border:none;
border-radius:12px;
cursor:pointer;
}
</style>
</head>

<body>

<div class="menu" id="menu">

<div class="title">
HILL CLIMB ULTRA
</div>

<button onclick="startGame()">
▶ PLAY
</button>

<button>
🚗 GARAGE
</button>

<button>
⚙ SETTINGS
</button>

</div>

<div class="ui" id="ui">
🚗 Distance: <span id="distance">0</span>m <br>
🪙 Coins: <span id="coins">0</span> <br>
⛽ Fuel: <span id="fuel">100</span> <br>
⚡ Speed: <span id="speed">0</span>
</div>

<div class="controls" id="controls">
<button class="btn" id="leftBtn">⬅️</button>
<button class="btn" id="rightBtn">➡️</button>
</div>

<div class="gameover" id="gameover">

<h1>💥 CRASHED</h1>

<button onclick="location.reload()">
Restart
</button>

</div>

<canvas id="game"></canvas>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

canvas.width=window.innerWidth;
canvas.height=window.innerHeight;

function startGame(){

document.getElementById("menu").style.display="none";

document.getElementById("ui").style.display="block";

document.getElementById("controls").style.display="flex";
}

let keys={};

document.addEventListener("keydown",e=>{
keys[e.key]=true;
});

document.addEventListener("keyup",e=>{
keys[e.key]=false;
});

document.getElementById("leftBtn").ontouchstart=()=>{
keys["ArrowLeft"]=true;
};

document.getElementById("leftBtn").ontouchend=()=>{
keys["ArrowLeft"]=false;
};

document.getElementById("rightBtn").ontouchstart=()=>{
keys["ArrowRight"]=true;
};

document.getElementById("rightBtn").ontouchend=()=>{
keys["ArrowRight"]=false;
};

const terrain=[];

for(let i=0;i<12000;i++){

terrain.push(
Math.sin(i*0.05)*140 +
Math.sin(i*0.016)*120 +
Math.sin(i*0.22)*25 +
530
);
}

function groundY(x){

return terrain[Math.floor(x/20)] || 530;
}

const car={
x:100,
y:200,
width:130,
height:48,
speed:0,
velY:0,
gravity:0.65,
rotation:0,
wheelRotation:0,
fuel:100,
maxSpeed:15
};

let cameraX=0;
let coinsCount=0;
let crashed=false;

const coins=[];

for(let i=500;i<100000;i+=260){

coins.push({
x:i,
y:groundY(i)-100,
taken:false,
spin:Math.random()*5
});
}

function crash(){

crashed=true;

document.getElementById("gameover").style.display="block";
}

function update(){

if(crashed) return;

if(keys["ArrowRight"] && car.fuel>0){

car.speed+=0.18;
car.fuel-=0.04;
}

if(keys["ArrowLeft"]){

car.speed-=0.13;
}

car.speed*=0.994;

if(car.speed>car.maxSpeed)
car.speed=car.maxSpeed;

if(car.speed<-6)
car.speed=-6;

car.x+=car.speed;

let front=groundY(car.x+car.width);
let back=groundY(car.x);

car.rotation=Math.atan2(front-back,car.width);

car.velY+=car.gravity;
car.y+=car.velY;

let ground=groundY(car.x);

if(car.y+car.height+22>ground){

car.y=ground-car.height-22;
car.velY*= -0.2;
}

if(car.rotation>1.3 || car.rotation<-1.3){

crash();
}

car.wheelRotation+=car.speed*0.08;

cameraX += ((car.x-320)-cameraX)*0.08;

document.getElementById("distance").innerText=
Math.floor(car.x/10);

document.getElementById("coins").innerText=
coinsCount;

document.getElementById("fuel").innerText=
Math.floor(car.fuel);

document.getElementById("speed").innerText=
Math.floor(Math.abs(car.speed*10));

coins.forEach(c=>{

c.spin+=0.08;

if(!c.taken){

let dx=(car.x+60)-c.x;
let dy=(car.y)-c.y;

if(Math.sqrt(dx*dx+dy*dy)<45){

c.taken=true;
coinsCount++;
}
}
});
}

function drawSky(){

let sky=ctx.createLinearGradient(0,0,0,canvas.height);

sky.addColorStop(0,"#42a5f5");
sky.addColorStop(1,"#e3f2fd");

ctx.fillStyle=sky;
ctx.fillRect(0,0,canvas.width,canvas.height);

ctx.fillStyle="yellow";

ctx.shadowColor="yellow";
ctx.shadowBlur=40;

ctx.beginPath();
ctx.arc(130,110,65,0,Math.PI*2);
ctx.fill();

ctx.shadowBlur=0;
}

function drawClouds(){

ctx.fillStyle="rgba(255,255,255,0.92)";

for(let i=0;i<15;i++){

let x=(i*450-cameraX*0.2)%7000;

ctx.beginPath();

ctx.arc(x,100,35,0,Math.PI*2);
ctx.arc(x+50,90,45,0,Math.PI*2);
ctx.arc(x+100,100,35,0,Math.PI*2);

ctx.fill();
}
}

function drawMountains(){

for(let i=0;i<25;i++){

let x=i*500-cameraX*0.15;

let mountain=ctx.createLinearGradient(0,0,0,500);

mountain.addColorStop(0,"#607d8b");
mountain.addColorStop(1,"#37474f");

ctx.fillStyle=mountain;

ctx.beginPath();

ctx.moveTo(x,canvas.height);

ctx.lineTo(x+250,180);

ctx.lineTo(x+500,canvas.height);

ctx.fill();

ctx.fillStyle="rgba(255,255,255,0.15)";

ctx.beginPath();

ctx.moveTo(x+170,260);
ctx.lineTo(x+250,180);
ctx.lineTo(x+330,260);

ctx.fill();
}
}

function drawGround(){

ctx.beginPath();

ctx.moveTo(0,canvas.height);

for(let i=0;i<terrain.length;i++){

ctx.lineTo(i*20-cameraX,terrain[i]);
}

ctx.lineTo(canvas.width,canvas.height);

let ground=ctx.createLinearGradient(0,250,0,canvas.height);

ground.addColorStop(0,"#4caf50");
ground.addColorStop(1,"#1b5e20");

ctx.fillStyle=ground;

ctx.fill();

ctx.strokeStyle="#81c784";
ctx.lineWidth=4;

ctx.stroke();
}

function drawCoins(){

coins.forEach(c=>{

if(!c.taken){

let x=c.x-cameraX;

ctx.save();

ctx.translate(x,c.y);

ctx.rotate(c.spin);

ctx.shadowColor="gold";
ctx.shadowBlur=20;

ctx.fillStyle="gold";

ctx.beginPath();
ctx.arc(0,0,17,0,Math.PI*2);
ctx.fill();

ctx.fillStyle="#fff59d";

ctx.beginPath();
ctx.arc(0,0,9,0,Math.PI*2);
ctx.fill();

ctx.restore();
}
});
}

function drawWheel(x,y){

ctx.save();

ctx.translate(x,y);

ctx.rotate(car.wheelRotation);

ctx.shadowColor="black";
ctx.shadowBlur=12;

ctx.fillStyle="#111";

ctx.beginPath();
ctx.arc(0,0,24,0,Math.PI*2);
ctx.fill();

ctx.strokeStyle="gray";
ctx.lineWidth=3;

for(let i=0;i<8;i++){

ctx.rotate(Math.PI/4);

ctx.beginPath();
ctx.moveTo(0,0);
ctx.lineTo(20,0);
ctx.stroke();
}

ctx.restore();
}

function drawCar(){

let drawX=car.x-cameraX;

ctx.save();

ctx.translate(drawX+60,car.y+20);

ctx.rotate(car.rotation);

ctx.shadowColor="black";
ctx.shadowBlur=20;

let body=ctx.createLinearGradient(-70,0,70,0);

body.addColorStop(0,"#b71c1c");
body.addColorStop(1,"#ff7043");

ctx.fillStyle=body;

ctx.beginPath();
ctx.roundRect(-65,-24,130,50,15);
ctx.fill();

ctx.fillStyle="#ff8a65";

ctx.beginPath();
ctx.roundRect(-18,-55,48,32,10);
ctx.fill();

ctx.fillStyle="#81d4fa";

ctx.beginPath();
ctx.roundRect(-12,-48,38,20,6);
ctx.fill();

ctx.fillStyle="#f5cfa0";

ctx.beginPath();
ctx.arc(-2,-60,12,0,Math.PI*2);
ctx.fill();

ctx.fillStyle="blue";
ctx.fillRect(-8,-48,12,20);

ctx.fillStyle="yellow";

ctx.fillRect(57,-8,8,10);

ctx.strokeStyle="black";
ctx.lineWidth=5;

ctx.beginPath();
ctx.moveTo(-38,5);
ctx.lineTo(-36,25);
ctx.stroke();

ctx.beginPath();
ctx.moveTo(38,5);
ctx.lineTo(36,25);
ctx.stroke();

drawWheel(-38,30);
drawWheel(38,30);

ctx.restore();
}

function drawSpeedLines(){

if(Math.abs(car.speed)>10){

ctx.strokeStyle="rgba(255,255,255,0.25)";

for(let i=0;i<25;i++){

ctx.beginPath();

ctx.moveTo(
Math.random()*canvas.width,
Math.random()*canvas.height
);

ctx.lineTo(
Math.random()*canvas.width-60,
Math.random()*canvas.height
);

ctx.stroke();
}
}
}

function draw(){

ctx.clearRect(0,0,canvas.width,canvas.height);

drawSky();
drawClouds();
drawMountains();
drawGround();
drawCoins();
drawCar();
drawSpeedLines();
}

function gameLoop(){

update();
draw();

requestAnimationFrame(gameLoop);
}

gameLoop();

window.addEventListener("resize",()=>{

canvas.width=window.innerWidth;
canvas.height=window.innerHeight;
});
</script>

</body>
</html>******

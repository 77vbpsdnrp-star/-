# -<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🍽️ 오늘 뭐 먹지? 룰렛</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:"맑은 고딕",sans-serif;
}

body{
    background:linear-gradient(135deg,#ffecd2,#fcb69f);
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    min-height:100vh;
}

h1{
    margin:20px;
    color:#333;
}

#wheel{
    border-radius:50%;
    box-shadow:0 0 25px rgba(0,0,0,.3);
    background:white;
}

.pointer{
    width:0;
    height:0;
    border-left:18px solid transparent;
    border-right:18px solid transparent;
    border-top:40px solid red;
    margin-bottom:-8px;
    z-index:5;
}

button{
    margin:20px 10px;
    padding:12px 35px;
    border:none;
    border-radius:10px;
    font-size:18px;
    cursor:pointer;
    color:white;
}

.start{
    background:#2ecc71;
}

.stop{
    background:#e74c3c;
}

button:hover{
    transform:scale(1.05);
}

#result{
    position:fixed;
    left:0;
    top:0;
    width:100%;
    height:100%;
    background:rgba(0,0,0,.7);
    display:none;
    justify-content:center;
    align-items:center;
    z-index:1000;
}

.popup{
    background:white;
    padding:40px;
    border-radius:20px;
    text-align:center;
    animation:pop .4s;
}

.popup h2{
    font-size:32px;
}

.popup h1{
    font-size:55px;
    color:#ff4d4d;
    margin:20px;
}

.popup button{
    background:#3498db;
}

@keyframes pop{
    from{
        transform:scale(.2);
        opacity:0;
    }
    to{
        transform:scale(1);
        opacity:1;
    }
}

#fireworks{
    position:fixed;
    left:0;
    top:0;
    width:100%;
    height:100%;
    pointer-events:none;
}
</style>
</head>

<body>

<h1>🍽️ 오늘 뭐 먹지?</h1>

<div class="pointer"></div>

<canvas id="wheel" width="650" height="650"></canvas>

<div>
<button class="start" onclick="startSpin()">▶ 시작</button>
<button class="stop" onclick="stopSpin()">⏹ 멈춤</button>
</div>

<canvas id="fireworks"></canvas>

<div id="result">
<div class="popup">
<h2>🎉 오늘의 메뉴 🎉</h2>
<h1 id="foodName"></h1>
<button onclick="closeResult()">확인</button>
</div>
</div>

<script>

const foods=[
"치킨","피자","햄버거","짜장면","짬뽕",
"탕수육","삼겹살","족발","보쌈","떡볶이",
"김밥","라면","돈까스","초밥","회",
"파스타","쌀국수","마라탕","샤브샤브","불고기",
"비빔밥","제육볶음","냉면","닭갈비","곱창",
"순대국","감자탕","부대찌개","칼국수","갈비"
];

const canvas=document.getElementById("wheel");
const ctx=canvas.getContext("2d");

const colors=[
"#ff7675","#74b9ff","#55efc4","#ffeaa7",
"#fd79a8","#81ecec","#fab1a0","#a29bfe"
];

let angle=0;
let spinning=false;
let speed=0.3;
let ani;

function draw(){

const radius=290;
const center=325;
const arc=2*Math.PI/foods.length;

ctx.clearRect(0,0,650,650);

for(let i=0;i<foods.length;i++){

const start=angle+i*arc;

ctx.beginPath();
ctx.moveTo(center,center);
ctx.arc(center,center,radius,start,start+arc);
ctx.closePath();

ctx.fillStyle=colors[i%colors.length];
ctx.fill();
ctx.stroke();

ctx.save();

ctx.translate(center,center);
ctx.rotate(start+arc/2);

ctx.fillStyle="#000";
ctx.font="15px sans-serif";
ctx.textAlign="right";
ctx.fillText(foods[i],250,5);

ctx.restore();
}

}

function rotate(){

if(!spinning)return;

angle+=speed;

draw();

ani=requestAnimationFrame(rotate);

}

function startSpin(){

if(spinning)return;

spinning=true;

rotate();

}

function stopSpin(){

if(!spinning)return;

spinning=false;

cancelAnimationFrame(ani);

const winner=Math.floor(Math.random()*foods.length);

const arc=2*Math.PI/foods.length;

let target=Math.PI*1.5-winner*arc-arc/2;

function finish(){

let diff=target-angle;

while(diff<0) diff+=Math.PI*2;

if(diff<0.002){

angle=target;

draw();

showResult(foods[winner]);

return;

}

angle+=diff*0.1;

draw();

requestAnimationFrame(finish);

}

finish();

}

draw();

function showResult(food){

document.getElementById("foodName").innerText=food;

document.getElementById("result").style.display="flex";

fireworks();

}

function closeResult(){

document.getElementById("result").style.display="none";

}

const fw=document.getElementById("fireworks");
const fx=fw.getContext("2d");

function resize(){

fw.width=window.innerWidth;
fw.height=window.innerHeight;

}

resize();

window.onresize=resize;

function fireworks(){

let particles=[];

for(let i=0;i<350;i++){

particles.push({

x:fw.width/2,
y:fw.height/2,

dx:(Math.random()-0.5)*18,

dy:(Math.random()-0.5)*18,

life:100,

r:2+Math.random()*4,

color:`hsl(${Math.random()*360},100%,60%)`

});

}

function animate(){

fx.clearRect(0,0,fw.width,fw.height);

particles.forEach(p=>{

p.x+=p.dx;

p.y+=p.dy;

p.dy+=0.05;

p.life--;

fx.beginPath();

fx.arc(p.x,p.y,p.r,0,Math.PI*2);

fx.fillStyle=p.color;

fx.fill();

});

particles=particles.filter(p=>p.life>0);

if(particles.length){

requestAnimationFrame(animate);

}else{

fx.clearRect(0,0,fw.width,fw.height);

}

}

animate();

}

</script>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Forever Valentine ❤️</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif;}
body{
    height:100vh;
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ff416c,#ff4b2b);
    color:white;
    text-align:center;
}
.container{
    background:rgba(0,0,0,0.45);
    padding:40px;
    border-radius:20px;
    width:90%;
    max-width:520px;
    box-shadow:0 0 30px rgba(0,0,0,0.4);
    z-index:2;
}
h1{margin-bottom:15px;font-size:28px;}
#typewriter{min-height:80px;margin-bottom:25px;font-size:17px;}
button{
    padding:12px 28px;
    font-size:17px;
    border:none;
    border-radius:30px;
    cursor:pointer;
    margin:10px;
    transition:.3s;
}
.yes{background:#28a745;}
.yes:hover{transform:scale(1.1);}
.no{background:#dc3545;position:absolute;}
#response{margin-top:20px;font-size:20px;font-weight:bold;}

/* Floating Hearts */
.heart{
    position:absolute;
    color:rgba(255,255,255,0.7);
    animation:float 6s linear infinite;
}
@keyframes float{
    0%{transform:translateY(100vh);opacity:1;}
    100%{transform:translateY(-10vh);opacity:0;}
}

/* Fireworks Canvas */
canvas{
    position:absolute;
    top:0;
    left:0;
    pointer-events:none;
}

@media(max-width:500px){
    h1{font-size:22px;}
}
</style>
</head>
<body>

<audio autoplay loop>
<source src= "audio/mp3">
</audio>

<canvas id="fireworks"></canvas>

<div class="container">
    <h1>Happy Valentine's Day ❤️</h1>
    <div id="typewriter"></div>

    <button class="yes" onclick="celebrate()">Yes 💍</button>
    <button class="no" id="noBtn">No 😢</button>

    <div id="response"></div>
</div>

<script>
const yourName = "Sohail Sherpa";
const partnerName = Baobao;

const message = `Dear ${Shwe tike maw}, 
From the moment you entered my life, everything became brighter.
You are my happiness, my peace, and my forever.
Will you be my Valentine — today, tomorrow, and always? ❤️`;

let i=0;
function typeWriter(){
    if(i<message.length){
        document.getElementById("typewriter").innerHTML += message.charAt(i);
        i++;
        setTimeout(typeWriter,40);
    }
}
typeWriter();

/* Floating Hearts */
function createHeart(){
    const heart=document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML="❤️";
    heart.style.left=Math.random()*100+"vw";
    heart.style.fontSize=(Math.random()*20+15)+"px";
    heart.style.animationDuration=(Math.random()*3+3)+"s";
    document.body.appendChild(heart);
    setTimeout(()=>heart.remove(),6000);
}
setInterval(createHeart,300);

  
/* Escaping No Button */
const noBtn=document.getElementById("noBtn");
noBtn.addEventListener("mouseover",()=>{
    noBtn.style.left=Math.random()*(window.innerWidth-100)+"px";
    noBtn.style.top=Math.random()*(window.innerHeight-50)+"px";
});

/* Fireworks */
const canvas=document.getElementById("fireworks");
const ctx=canvas.getContext("2d");
canvas.width=window.innerWidth;
canvas.height=window.innerHeight;
let particles=[];

function Particle(x,y){
    this.x=x;
    this.y=y;
    this.speed=Math.random()*5+2;
    this.angle=Math.random()*2*Math.PI;
    this.radius=2;
    this.life=100;
}
Particle.prototype.update=function(){
    this.x+=this.speed*Math.cos(this.angle);
    this.y+=this.speed*Math.sin(this.angle);
    this.life--;
};
Particle.prototype.draw=function(){
    ctx.fillStyle="white";
    ctx.beginPath();
    ctx.arc(this.x,this.y,this.radius,0,Math.PI*2);
    ctx.fill();
};

function explode(x,y){
    for(let i=0;i<100;i++){
        particles.push(new Particle(x,y));
    }
}

function animate(){
    ctx.clearRect(0,0,canvas.width,canvas.height);
    particles.forEach((p,index)=>{
        p.update();
        p.draw();
        if(p.life<=0)particles.splice(index,1);
    });
    requestAnimationFrame(animate);
}
animate();

function celebrate(){
    document.getElementById("response").innerHTML=
    `🎉 ${partnerName} said YES! ❤️ Forever starts now!`;
    for(let i=0;i<5;i++){
        explode(Math.random()*canvas.width,Math.random()*canvas.height/2);
    }
}
</script>

</body>
</html>

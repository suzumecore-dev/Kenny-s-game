#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Kenny's Valentine Quest</title>  
  
<style>  
body {  
    margin: 0;  
    font-family: Georgia, serif;  
    background: radial-gradient(circle at top, #ff6b81, #2b2b2b);  
    color: white;  
    text-align: center;  
    height: 100vh;  
    overflow: hidden;  
}  
  
.screen {  
    display: none;  
    height: 100vh;  
    justify-content: center;  
    align-items: center;  
    flex-direction: column;  
    padding: 20px;  
    position: relative;  
}  
  
.active { display: flex; }  
  
h1 { font-size: 3em; margin-bottom: 20px; }  
  
p {  
    font-size: 1.4em;  
    max-width: 650px;  
    line-height: 1.6em;  
}  
  
button {  
    padding: 15px 30px;  
    margin-top: 25px;  
    border: none;  
    border-radius: 40px;  
    font-size: 1.2em;  
    cursor: pointer;  
    background: #ff4b6e;  
    color: white;  
}  
  
#gameArea {  
    position: relative;  
    width: 90vw;  
    height: 60vh;  
    border: 2px solid white;  
    border-radius: 15px;  
    overflow: hidden;  
}  
  
.heart {  
    position: absolute;  
    font-size: 30px;  
    cursor: pointer;  
    user-select: none;  
}  
  
#score { font-size: 1.5em; margin-top: 15px; }  
  
/* Rose Petals */  
.petal {  
    position: fixed;  
    top: -20px;  
    font-size: 20px;  
    animation: fall linear forwards;  
}  
  
@keyframes fall {  
    to {  
        transform: translateY(110vh) rotate(360deg);  
        opacity: 0.8;  
    }  
}  
  
/* Secret Message Box */  
#secretBox {  
    margin-top: 20px;  
    font-size: 1.3em;  
    max-width: 600px;  
    opacity: 0;  
    transition: opacity 2s ease;  
}  
</style>  
</head>  
  
<body>  
  
<!-- INTRO -->  
<div id="intro" class="screen active">  
    <h1>💔 Our Story...</h1>  
    <p>  
        Kenny…<br><br>  
        Out of every world… every game… every possibility…<br>  
        Somehow we found each other… in Minecraft.<br><br>  
  
        And somewhere between the blocks, the laughs, and the late nights…<br>  
        I found someone whose smile makes everything better.<br><br>  
  
        You are strong… even when you feel weak.<br>  
        And I’m so proud of you.  
    </p>  
    <button onclick="next('story2')">Continue</button>  
</div>  
  
<!-- MEMORY -->  
<div id="story2" class="screen">  
    <h1>💖 My Favorite Memory</h1>  
    <p>  
        I knew I loved being with you when…<br><br>  
        I fell in the closet and couldn’t get out 😭<br><br>  
        And somehow… even that moment became a happy memory.<br><br>  
        Because it was with you…<br><br>  
        My Gold Fish 💕  
    </p>  
    <button onclick="next('story3')">One More Thing…</button>  
</div>  
  
<!-- QUEST -->  
<div id="story3" class="screen">  
    <h1>❤️ The Love Quest</h1>  
    <p>  
        To reach the final question…<br>  
        You must collect the pieces of my heart.<br><br>  
        Catch 12 hearts 💘  
    </p>  
    <button onclick="startGame()">Start Quest</button>  
</div>  
  
<!-- GAME -->  
<div id="game" class="screen">  
    <h1>💘 Collect The Hearts</h1>  
    <div id="gameArea"></div>  
    <div id="score">Hearts: 0 / 12</div>  
</div>  
  
<!-- FINAL -->  
<div id="final" class="screen">  
    <h1>💖 Kenny...</h1>  
    <p>  
        You found all the pieces of my heart.<br><br>  
        I choose you.<br><br>  
        Will you be my Valentine?  
    </p>  
  
    <button onclick="yes()">YES 💍</button>  
    <button onclick="noMove(this)">No 😢</button>  
  
    <h2 id="finalMsg"></h2>  
    <div id="secretBox"></div>  
</div>  
  
<script>  
let score = 0;  
let gameInterval;  
  
/* Screen Switching */  
function next(id) {  
    document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));  
    document.getElementById(id).classList.add("active");  
}  
  
/* Game */  
function startGame() {  
    next("game");  
    spawnHearts();  
}  
  
function spawnHearts() {  
    const area = document.getElementById("gameArea");  
  
    gameInterval = setInterval(() => {  
        const heart = document.createElement("div");  
        heart.className = "heart";  
        heart.innerHTML = "💖";  
  
        heart.style.left = Math.random() * 90 + "%";  
        heart.style.top = Math.random() * 90 + "%";  
  
        heart.onclick = () => {  
            heart.remove();  
            score++;  
            document.getElementById("score").innerText = `Hearts: ${score} / 12`;  
  
            if (score >= 12) {  
                clearInterval(gameInterval);  
                setTimeout(() => {  
                    next("final");  
                    startPetals();  
                }, 800);  
            }  
        };  
  
        area.appendChild(heart);  
        setTimeout(() => heart.remove(), 3000);  
    }, 800);  
}  
  
/* Rose Petals */  
function startPetals() {  
    setInterval(() => {  
        const petal = document.createElement("div");  
        petal.className = "petal";  
        petal.innerHTML = "🌹";  
  
        petal.style.left = Math.random() * 100 + "vw";  
        petal.style.animationDuration = (Math.random() * 3 + 4) + "s";  
  
        document.body.appendChild(petal);  
  
        setTimeout(() => petal.remove(), 7000);  
    }, 300);  
}  
  
/* YES Button */  
function yes() {  
    document.getElementById("finalMsg").innerHTML =  
        "💕 You just made me the happiest person ever 💕";  
  
    const secret = document.getElementById("secretBox");  
    secret.innerHTML =  
        "Kenny… thank you for being you. Thank you for loving me. " +  
        "I can’t wait to make more memories with you — in games and in life. " +  
        "I love you more than words can explain. 💖";  
  
    secret.style.opacity = 1;  
}  
  
/* NO Button Moves */  
function noMove(btn) {  
    btn.style.position = "relative";  
    btn.style.left = (Math.random() * 200 - 100) + "px";  
    btn.style.top = (Math.random() * 200 - 100) + "px";  
}  
</script>  
  
</body>  
</html>  

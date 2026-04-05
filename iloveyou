#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>to a pretty boy 💜</title>  
  
<style>  
body {  
  margin: 0;  
  font-family: "Georgia", serif;  
  background: linear-gradient(135deg, #f3e8ff, #e0f7fa);  
  text-align: center;  
  padding: 30px;  
  overflow-x: hidden;  
  color: #4a4a4a;  
}  
  
/* top image */  
.top-pic {  
  width: 230px;  
  border-radius: 25px;  
  margin-bottom: 15px;  
  box-shadow: 0 15px 35px rgba(0,0,0,0.15);  
  animation: floatImage 4s ease-in-out infinite;  
}  
  
@keyframes floatImage {  
  0% { transform: translateY(0); }  
  50% { transform: translateY(-8px); }  
  100% { transform: translateY(0); }  
}  
  
/* title */  
.title {  
  font-size: 2.6rem;  
  color: #6a4c93;  
  font-weight: 500;  
  animation: glowText 3s ease-in-out infinite alternate;  
}  
  
@keyframes glowText {  
  from { text-shadow: 0 0 5px rgba(183,147,221,0.3); }  
  to { text-shadow: 0 0 15px rgba(183,147,221,0.7); }  
}  
  
/* letter */  
.letter {  
  max-width: 600px;  
  margin: 20px auto;  
  padding: 25px;  
  background: rgba(255,255,255,0.75);  
  border-radius: 25px;  
  backdrop-filter: blur(12px);  
  box-shadow: 0 10px 35px rgba(0,0,0,0.1);  
  line-height: 1.6;  
}  
  
/* buttons */  
button {  
  margin: 10px;  
  padding: 12px 22px;  
  border: none;  
  border-radius: 30px;  
  background: linear-gradient(135deg, #cdb4db, #ffc8dd);  
  color: white;  
  cursor: pointer;  
  transition: 0.3s;  
}  
  
button:hover {  
  transform: scale(1.08);  
}  
  
/* hidden messages */  
.hidden {  
  display: none;  
  margin-top: 15px;  
  padding: 15px;  
  background: rgba(255,255,255,0.6);  
  border-radius: 15px;  
  max-width: 500px;  
  margin-left: auto;  
  margin-right: auto;  
}  
  
/* floating elements */  
.star, .flower {  
  position: fixed;  
  pointer-events: none;  
  animation: float 12s linear infinite;  
}  
  
@keyframes float {  
  0% { transform: translateY(100vh); }  
  100% { transform: translateY(-10vh); }  
}  
</style>  
</head>  
  
<body>  
  
<img src="https://files.catbox.moe/8rvn6b.jpeg" class="top-pic">  
  
<h1 class="title">to a pretty boy 💜</h1>  
  
<div class="letter">  
<p>  
I don’t think you realize how much you matter to me.  
Not in a loud way, not in a dramatic way  
but in the quiet, everyday way where you just exist  
and somehow make everything feel softer.  
  
And for that I wanted to make this.  
I spent a lot of time trying to find something perfect,  
but then I realized I could just build it myself.  
  
I want you to remember you're deeply loved —  
and if not by anyone else,  
then at least by me,  
a little more than I probably should.  
</p>  
</div>  
  
<h2>Open when…</h2>  
  
<button onclick="toggle('sad')">You’re sad</button>  
<button onclick="toggle('miss')">You miss me</button>  
<button onclick="toggle('overthink')">You’re overthinking</button>  
  
<div id="sad" class="hidden">  
I wish I was there to sit next to you and make it better.  
But since I’m not, read this slowly:  
you’re allowed to feel everything,  
and you don’t have to go through it alone.  
I’m always on your side.  
</div>  
  
<div id="miss" class="hidden">  
Missing me just means what we have is real.  
And I promise, I’m not going anywhere.  
</div>  
  
<div id="overthink" class="hidden">  
Your mind makes things louder than they are.  
Come back to this:  
I’m here, I care, and I choose you.  
</div>  
  
<audio id="music" loop>  
  <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_c8e7c1e4d3.mp3" type="audio/mp3">  
</audio>  
  
<script>  
// toggle sections  
function toggle(id) {  
  ["sad","miss","overthink"].forEach(sec=>{  
    document.getElementById(sec).style.display="none";  
  });  
  document.getElementById(id).style.display="block";  
}  
  
// floating stars + flowers  
for (let i = 0; i < 25; i++) {  
  let el = document.createElement("div");  
  el.className = Math.random() > 0.5 ? "star" : "flower";  
  el.innerHTML = Math.random() > 0.5 ? "⭐" : "🌸";  
  
  el.style.left = Math.random() * 100 + "vw";  
  el.style.fontSize = 12 + Math.random() * 18 + "px";  
  el.style.opacity = 0.4 + Math.random() * 0.6;  
  el.style.animationDuration = (8 + Math.random()*12) + "s";  
  
  document.body.appendChild(el);  
}  
  
// music on click  
const music = document.getElementById("music");  
document.body.addEventListener("click", () => {  
  if (music.paused) {  
    music.volume = 0.35;  
    music.play();  
  }  
}, { once: true });  
  
// sparkle effect  
document.addEventListener("click", (e) => {  
  let s = document.createElement("div");  
  s.innerHTML = "✨";  
  s.style.position = "fixed";  
  s.style.left = e.clientX + "px";  
  s.style.top = e.clientY + "px";  
  s.style.transition = "0.8s";  
  document.body.appendChild(s);  
  
  setTimeout(()=>{  
    s.style.transform="translateY(-20px)";  
    s.style.opacity="0";  
  },10);  
  
  setTimeout(()=> s.remove(),800);  
});  
</script>  
  
</body>  
</html>  

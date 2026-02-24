<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>EduBridge Premium</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',sans-serif;}
body{background:#0f172a;color:white;overflow-x:hidden;}

nav{
position:fixed;
width:100%;
background:rgba(15,23,42,0.9);
backdrop-filter:blur(10px);
padding:15px 40px;
display:flex;
justify-content:space-between;
z-index:1000;
}

nav h1{color:#a78bfa;}
nav ul{display:flex;gap:25px;list-style:none;}
nav ul li{cursor:pointer;}

.hero{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
background:linear-gradient(135deg,#4f46e5,#7c3aed);
animation:fadeIn 2s ease;
}

.hero h2{
font-size:48px;
margin-bottom:20px;
animation:slideUp 1.5s ease;
}

.hero p{
margin-bottom:30px;
opacity:0.9;
}

.hero button{
padding:15px 35px;
border:none;
border-radius:40px;
background:white;
color:#4f46e5;
font-weight:bold;
cursor:pointer;
transition:0.3s;
}

.hero button:hover{
transform:scale(1.1);
}

.section{
padding:120px 40px;
text-align:center;
}

.cards{
display:flex;
justify-content:center;
gap:40px;
flex-wrap:wrap;
margin-top:50px;
}

.card{
background:#1e293b;
padding:35px;
width:300px;
border-radius:20px;
transition:0.5s;
opacity:0;
transform:translateY(50px);
}

.card.show{
opacity:1;
transform:translateY(0);
}

.card:hover{
transform:scale(1.05);
background:#334155;
}

.stats{
background:#111827;
padding:80px;
text-align:center;
font-size:22px;
}

footer{
background:#020617;
text-align:center;
padding:20px;
}

@keyframes fadeIn{
from{opacity:0;}
to{opacity:1;}
}

@keyframes slideUp{
from{transform:translateY(50px);opacity:0;}
to{transform:translateY(0);opacity:1;}
}
</style>
</head>

<body>

<nav>
<h1>EduBridge</h1>
<ul>
<li>Problem</li>
<li>Solution</li>
<li>Impact</li>
</ul>
</nav>

<section class="hero">
<h2>사교육 격차를<br>기술로 해결하다</h2>
<p>모든 학생에게 공평한 학습 기회를 제공하는 디지털 플랫폼</p>
<button onclick="scrollToSection()">참여하기</button>
</section>

<section class="section">
<h2>Our Solution</h2>
<div class="cards">
<div class="card">무료 질문 시스템</div>
<div class="card">대학생 멘토 연결</div>
<div class="card">학습 자료 공유</div>
</div>
</section>

<section class="stats">
현재 1,247명 참여 | 누적 질문 5,392개
</section>

<footer>
© 2026 EduBridge | Made by 소율
</footer>

<script>
function scrollToSection(){
window.scrollTo({top:window.innerHeight,behavior:"smooth"});
}

const cards=document.querySelectorAll(".card");
window.addEventListener("scroll",()=>{
cards.forEach(card=>{
const rect=card.getBoundingClientRect();
if(rect.top<window.innerHeight-100){
card.classList.add("show");
}
});
});
</script>

</body>
</html>

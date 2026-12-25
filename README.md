[MatrixDirt_rules_button.html](https://github.com/user-attachments/files/36838569/MatrixDirt_rules_button.html)
# MatrixDirt<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#160d2b">
<title>MatrixDirt — Minecraft Community</title>
<style>
:root{--bg:#10091f;--panel:#1d1234;--panel2:#281747;--purple:#a970ff;--pink:#df8cff;--text:#f8f3ff;--muted:#c8b9dc;--green:#73d58a}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(ellipse at 50% -15%,#48246e 0%,transparent 48%),var(--bg);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Arial,sans-serif}
a{color:inherit;text-decoration:none}.wrap{width:min(1080px,92%);margin:auto}
header{display:flex;align-items:center;justify-content:space-between;padding:22px 0;gap:20px}.brand{font-weight:1000;letter-spacing:1px;font-size:1.25rem}.brand span{color:var(--purple)}nav{display:flex;gap:22px;color:var(--muted);font-weight:700;font-size:.92rem}nav a:hover{color:white}
.hero{padding:70px 0 64px;text-align:center;position:relative;overflow:hidden}.tag{display:inline-block;border:1px solid #8153b5;background:#291844;padding:8px 14px;border-radius:999px;color:#e4caff;font-weight:800;font-size:.8rem;letter-spacing:1.5px}
h1{font-size:clamp(3rem,10vw,6.6rem);line-height:.95;margin:24px 0 16px;letter-spacing:-4px;text-shadow:0 5px 0 #4b2870,0 12px 35px #8b43ff55}h1 span{color:#c28bff}.lead{max-width:620px;margin:0 auto;color:var(--muted);font-size:1.12rem;line-height:1.7}
.actions{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;margin-top:28px}.btn{border:0;border-radius:12px;padding:13px 20px;font-weight:900;cursor:pointer;font-size:.95rem}.primary{background:linear-gradient(135deg,#b77aff,#8244d6);color:#160d25;box-shadow:0 8px 25px #9d5cff44}.secondary{background:#291844;border:1px solid #674494;color:white}.btn:hover{transform:translateY(-2px)}
.world{height:190px;margin:50px auto 0;max-width:720px;position:relative;display:flex;align-items:end;justify-content:center;gap:8px;perspective:500px}.block{width:90px;height:90px;background:linear-gradient(135deg,#65428c,#34204e);border:3px solid #9870c5;box-shadow:0 18px 30px #0008;transform:rotateX(8deg) rotateY(-12deg);position:relative}.block:before{content:"";position:absolute;left:-3px;right:-3px;top:-25px;height:25px;background:repeating-linear-gradient(90deg,#5eae68 0 18px,#7bd27c 18px 36px);border:3px solid #9be49a;border-bottom:0}.block:nth-child(2){width:110px;height:110px;background:linear-gradient(135deg,#8259ad,#392054)}.block:nth-child(3){height:75px}.spark{position:absolute;color:#e0baff;font-size:24px;animation:float 3s ease-in-out infinite}.s1{left:18%;top:20px}.s2{right:20%;top:5px;animation-delay:1s}.s3{left:32%;top:65px;animation-delay:1.7s}@keyframes float{50%{transform:translateY(-12px) rotate(15deg)}}
section{padding:34px 0 58px}.section-title{text-align:center;font-size:2rem;margin:0 0 10px}.sub{text-align:center;color:var(--muted);margin:0 auto 28px;max-width:600px;line-height:1.6}.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.card{background:linear-gradient(145deg,var(--panel2),var(--panel));border:1px solid #513477;border-radius:18px;padding:23px;min-height:170px}.icon{font-size:1.8rem}.card h3{margin:12px 0 7px}.card p{color:var(--muted);line-height:1.55;margin:0;font-size:.95rem}
.join{background:linear-gradient(135deg,#2d1948,#1a102d);border:1px solid #684596;border-radius:22px;padding:30px;text-align:center}.server{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;margin:18px 0}.server code{background:#10091f;border:1px solid #63438c;padding:13px 16px;border-radius:10px;color:#e8d5ff;font-size:1rem}.small{font-size:.85rem;color:var(--muted)}
footer{border-top:1px solid #38244f;padding:25px 0;color:var(--muted);text-align:center;font-size:.88rem}

.rules-modal{display:none;position:fixed;inset:0;z-index:1000;background:#080512dd;
align-items:center;justify-content:center;padding:20px}
.rules-modal.open{display:flex}
.rules-dialog{width:min(620px,100%);max-height:85vh;overflow:auto;background:linear-gradient(145deg,#281747,#160d2b);
border:1px solid #8153b5;border-radius:20px;padding:26px;box-shadow:0 20px 70px #000b}
.rules-dialog h2{margin:0 0 8px;text-align:center;font-size:2rem}
.rules-dialog p{color:var(--muted);line-height:1.6}
.rules-dialog .rule{background:#10091f;border:1px solid #513477;border-radius:12px;padding:14px;margin:12px 0}
.rules-dialog .rule h3{margin:0 0 5px}
.rules-dialog .rule p{margin:0}
.rules-dialog .close-row{display:flex;justify-content:flex-end;margin-top:18px}

@media(max-width:700px){header{flex-direction:column}nav{gap:15px;flex-wrap:wrap;justify-content:center}.hero{padding-top:45px}.cards{grid-template-columns:1fr}.world{transform:scale(.8);margin-top:20px}.block{width:70px;height:70px}}
</style>
</head>
<body>
<div class="wrap">
<header>
  <a class="brand" href="#">⛏️ MATRIX<span>DIRT</span></a>
  <nav><a href="#about">About</a><a href="#features">Features</a><a href="#join">Join</a><a href="#rules" onclick="openRules(event)">Rules</a></nav>
</header>
<main>
<section class="hero">
  <div class="tag">JAVA EDITION • COMMUNITY</div>
  <h1>MATRIX<span>DIRT</span></h1>
  <p class="lead">Your adventure starts here. Build, explore, team up with friends, and make your mark in the MatrixDirt world.</p>
  <div class="actions"><a class="btn primary" href="#join">Join the server ⛏️</a><a class="btn secondary" href="#about">Explore MatrixDirt</a></div>
  <div class="world" aria-label="Decorative floating Minecraft-inspired blocks">
    <span class="spark s1">✦</span><span class="spark s2">✧</span><span class="spark s3">✦</span>
    <div class="block"></div><div class="block"></div><div class="block"></div>
  </div>
</section>
<section id="about">
  <h2 class="section-title">Welcome to the community</h2>
  <p class="sub">MatrixDirt is a place for players to have fun, create amazing builds, and enjoy adventures together.</p>
  <div class="cards">
    <article class="card"><div class="icon">🌍</div><h3>Explore</h3><p>Discover the world, find new places, and make your own adventure.</p></article>
    <article class="card"><div class="icon">🧱</div><h3>Create</h3><p>Build something brilliant, from starter homes to giant castles.</p></article>
    <article class="card"><div class="icon">🤝</div><h3>Play together</h3><p>Team up, make friends, and help make the community welcoming.</p></article>
  </div>
</section>
<section id="features">
  <h2 class="section-title">The MatrixDirt experience</h2>
  <p class="sub">A Minecraft community made for creativity, teamwork, and good times.</p>
  <div class="cards">
    <article class="card"><div class="icon">⚔️</div><h3>Adventure</h3><p>Set out on quests of your own and see what you can discover.</p></article>
    <article class="card"><div class="icon">💜</div><h3>Good community</h3><p>Be kind, respect other players, and help everyone feel welcome.</p></article>
    <article class="card"><div class="icon">🎮</div><h3>Java Edition</h3><p>Join the MatrixDirt server on Minecraft Java Edition.</p></article>
  </div>
</section>
<section id="join">
  <div class="join">
    <h2 class="section-title">Ready to join?</h2>
    <p class="sub">Use the official server address shared by the MatrixDirt owner.</p>
    <div class="server"><code id="server-address">matrixdirt.minehut.gg</code><button class="btn primary" onclick="copyAddress()">Copy address</button></div>
    <p class="small" id="copy-status" aria-live="polite">Replace the placeholder in this website with your exact server address before publishing.</p>
    <div class="actions"><button class="btn secondary" type="button" onclick="openRules()">Read the rules</button><a class="btn secondary" href="https://discord.gg/qbrnj2nVY" target="_blank" rel="noopener">Open Discord</a></div>
  </div>
</section>
<section id="rules">
  <h2 class="section-title">Play fair. Be kind.</h2>
  <p class="sub">A great server starts with a great community.</p>
  <div class="cards">
    <article class="card"><div class="icon">💬</div><h3>Be respectful</h3><p>No bullying, harassment, or mean behaviour.</p></article>
    <article class="card"><div class="icon">🛡️</div><h3>Play fairly</h3><p>No cheating, hacking, or ruining another player's builds.</p></article>
    <article class="card"><div class="icon">🔒</div><h3>Stay safe</h3><p>Keep passwords, real names, addresses, and other private details to yourself.</p></article>
  </div>
</section>
</main>

<div class="rules-modal" id="rules-modal" role="dialog" aria-modal="true" aria-labelledby="rules-modal-title" onclick="if(event.target===this)closeRules()">
  <div class="rules-dialog">
    <h2 id="rules-modal-title">📜 MatrixDirt Rules</h2>
    <p>Please follow these rules so everyone can enjoy the server.</p>
    <div class="rule"><h3>💬 Be respectful</h3><p>No bullying, harassment, hate speech, or mean behaviour. Treat everyone kindly.</p></div>
    <div class="rule"><h3>🛡️ Play fairly</h3><p>No cheating, hacking, exploiting, or using unfair advantages.</p></div>
    <div class="rule"><h3>🏡 Respect builds</h3><p>Do not grief, steal from, or ruin another player's builds or belongings.</p></div>
    <div class="rule"><h3>🔒 Stay safe</h3><p>Never share passwords, real names, addresses, or other private information.</p></div>
    <div class="rule"><h3>🤝 Keep the community friendly</h3><p>Listen to staff and help keep MatrixDirt welcoming for everyone.</p></div>
    <div class="close-row"><button class="btn primary" type="button" onclick="closeRules()">Close rules</button></div>
  </div>
</div>

<footer>© <span id="year"></span> MatrixDirt • Made for the community 💜<br><span class="small">Minecraft is a trademark of Mojang. This is a fan-made community website.</span></footer>
</div>
<script>

function openRules(event){
 if(event) event.preventDefault();
 const modal=document.getElementById('rules-modal');
 modal.classList.add('open');
 document.body.style.overflow='hidden';
}
function closeRules(){
 const modal=document.getElementById('rules-modal');
 modal.classList.remove('open');
 document.body.style.overflow='';
}
document.addEventListener('keydown',function(event){
 if(event.key==='Escape') closeRules();
});

function copyAddress(){
 const value=document.getElementById('server-address').textContent.trim();
 const status=document.getElementById('copy-status');
 if(value.startsWith('ADD-YOUR')){status.textContent='Add your real server address to the website first.';return;}
 navigator.clipboard.writeText(value).then(()=>status.textContent='Server address copied!').catch(()=>status.textContent='Please select and copy the address manually.');
}
document.getElementById('year').textContent=new Date().getFullYear();
</script>
</body>
</html>

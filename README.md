# Un-peu-de-djandjouya
Plateforme de quiz social.
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#090909">
<title>Un peu de djandjouya</title>
<style>
:root{--bg:#080808;--panel:#121212;--line:#29231b;--gold:#d8ad61;--muted:#9b968d;--white:#f7f4ee}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 50% -20%,#332515 0,transparent 45%),var(--bg);color:var(--white);font:16px/1.5 Inter,system-ui,Arial,sans-serif;min-height:100vh}
header{display:flex;justify-content:space-between;align-items:center;padding:20px clamp(18px,5vw,70px);border-bottom:1px solid #ffffff12}
.brand{font-family:Georgia,serif;font-size:19px;letter-spacing:.04em}.brand span{color:var(--gold)}
.tag{font-size:11px;letter-spacing:.16em;color:var(--gold);text-transform:uppercase}
main{width:min(900px,92vw);margin:60px auto 80px}.hero{text-align:center;margin-bottom:35px}.eyebrow{color:var(--gold);font-size:12px;letter-spacing:.22em;text-transform:uppercase}
h1{font:clamp(38px,7vw,68px)/1.04 Georgia,serif;font-weight:400;margin:14px 0}.hero p{color:var(--muted);max-width:560px;margin:0 auto}
.panel{background:linear-gradient(145deg,#171512,#101010);border:1px solid var(--line);border-radius:22px;padding:clamp(22px,5vw,42px);box-shadow:0 24px 90px #0008}
h2{font:30px Georgia,serif;font-weight:400;margin:0 0 10px}.sub{color:var(--muted);margin:0 0 25px}
label{display:block;color:#d6d0c5;font-size:13px;margin:16px 0 7px}
input,select{width:100%;background:#090909;color:white;border:1px solid #39342c;border-radius:11px;padding:14px;font:inherit;outline:none}
input:focus,select:focus{border-color:var(--gold)}
.btn{border:0;border-radius:999px;background:var(--gold);color:#17110a;padding:14px 24px;font-weight:700;font-size:14px;cursor:pointer;margin-top:22px}
.btn.secondary{background:transparent;color:var(--gold);border:1px solid #6d5430;margin-left:8px}
.note{font-size:12px;color:#8f897f;margin-top:18px}
.hidden{display:none!important}.progress{height:4px;background:#302b24;border-radius:5px;margin:22px 0}.bar{height:100%;width:0;background:var(--gold);border-radius:5px;transition:.25s}
.qcount{font-size:12px;color:var(--gold);letter-spacing:.12em;text-transform:uppercase}.question{font:clamp(24px,4vw,34px) Georgia,serif;margin:14px 0 24px}
.choices{display:grid;gap:10px}.choice{background:#0b0b0b;border:1px solid #39342c;color:#eee;text-align:left;border-radius:12px;padding:15px;cursor:pointer;font:inherit}.choice:hover,.choice.selected{border-color:var(--gold);background:#211a10}
.result{border:1px solid #44351e;background:#0d0c0a;border-radius:14px;padding:18px;margin:12px 0}.result strong{color:var(--gold);display:block;font-size:12px;letter-spacing:.1em;text-transform:uppercase;margin-bottom:6px}
.pill{display:inline-block;border:1px solid #4c3b22;color:var(--gold);border-radius:99px;padding:5px 10px;font-size:11px;margin:4px 4px 0 0}
footer{text-align:center;color:#716b61;font-size:12px;margin-top:25px}
@media(max-width:600px){main{margin-top:38px}.panel{border-radius:17px}.btn{width:100%}.btn.secondary{margin-left:0}}
</style>
</head>
<body>
<header><div class="brand">Un peu de <span>djandjouya</span></div><div class="tag">Le feeling avant tout</div></header>
<main>
<section class="hero"><div class="eyebrow">Deux inconnus · Des réponses · Un feeling</div><h1>Et si on se<br><i>découvrait ?</i></h1><p>Réponds aux mêmes questions qu'une personne mystère. Vos réponses se dévoilent ensemble, puis vous choisissez librement de continuer.</p></section>
<section class="panel" id="start">
<h2>On commence ?</h2><p class="sub">Crée ton profil de démonstration pour découvrir le parcours.</p>
<label for="age">Ton âge</label><input id="age" type="number" min="17" max="120" placeholder="17 ou plus">
<label for="pseudo">Ton pseudo</label><input id="pseudo" maxlength="20" placeholder="Ex. : Kora">
<label for="space">Espace</label><select id="space"><option value="teen">17 ans — espace protégé</option><option value="adult">18 ans et plus — espace adulte</option></select>
<p class="note">Les personnes de 17 ans restent dans un espace séparé et ne sont jamais proposées aux adultes. Cette démo ne vérifie pas réellement l'âge.</p>
<button class="btn" onclick="begin()">Découvrir le quiz</button>
</section>
<section class="panel hidden" id="quiz">
<div class="qcount" id="qcount">Question 1 sur 6</div><div class="progress"><div class="bar" id="bar"></div></div>
<div class="question" id="question"></div><div class="choices" id="choices"></div>
<button class="btn" id="next" disabled onclick="advance()">Valider ma réponse</button>
</section>
<section class="panel hidden" id="finish">
<div class="eyebrow">Fin de la première série</div><h2>Vos réponses sont prêtes.</h2><p class="sub">Dans le vrai concept, elles ne s'affichent qu'une fois que les deux personnes ont terminé. Ici, voici un aperçu fictif.</p>
<div id="answers"></div>
<p class="note">Le profil en face est un exemple fictif : aucun autre utilisateur n'est connecté à cette démo.</p>
<button class="btn" onclick="alert('Démo : le match mutuel nécessitera un serveur et deux vrais comptes.')">Je veux continuer</button>
<button class="btn secondary" onclick="location.reload()">Recommencer</button>
</section>
<footer>Prototype de démonstration · Respect, consentement et confidentialité</footer>
</main>
<script>
const questions=[
["Pour un premier échange, tu préfères…",["Parler de musique","Raconter nos journées","Parler de nos projets","Faire un quiz drôle"]],
["Ton week-end idéal ?",["Sortie entre amis","Film et détente","Découvrir un nouvel endroit","Sport ou activité"]],
["Chez quelqu'un, tu apprécies surtout…",["L'humour","La sincérité","L'écoute","L'ambition"]],
["Si on n'est pas d'accord, tu préfères…",["En discuter calmement","Prendre un peu de recul","Chercher un compromis","En rire si possible"]],
["Tu communiques plutôt…",["Par messages","Par appels","Un peu des deux","Selon le moment"]],
["Pour apprendre à connaître quelqu'un, il faut…",["Du temps","Des discussions honnêtes","Des activités partagées","Un peu de tout"]]
];
let index=0,answers=[],selected=-1;
function begin(){const age=Number(document.getElementById('age').value),space=document.getElementById('space').value,pseudo=document.getElementById('pseudo').value.trim();if(!Number.isInteger(age)||age<17||age>120){alert('Indique un âge valide à partir de 17 ans.');return}if((age===17&&space!=='teen')||(age>=18&&space!=='adult')){alert('Choisis l’espace correspondant à ton âge.');return}if(!pseudo){alert('Choisis un pseudo.');return}document.getElementById('start').classList.add('hidden');document.getElementById('quiz').classList.remove('hidden');showQuestion()}
function showQuestion(){selected=-1;document.getElementById('qcount').textContent=`Question ${index+1} sur ${questions.length}`;document.getElementById('bar').style.width=`${index/questions.length*100}%`;document.getElementById('question').textContent=questions[index][0];const c=document.getElementById('choices');c.innerHTML='';questions[index][1].forEach((v,i)=>{const b=document.createElement('button');b.className='choice';b.textContent=v;b.onclick=()=>{selected=i;document.querySelectorAll('.choice').forEach(x=>x.classList.remove('selected'));b.classList.add('selected');document.getElementById('next').disabled=false};c.appendChild(b)});document.getElementById('next').textContent=index===questions.length-1?'Terminer la série':'Valider ma réponse';document.getElementById('next').disabled=true}
function advance(){if(selected<0)return;answers.push(questions[index][1][selected]);index++;if(index<questions.length)showQuestion();else finish()}
function finish(){document.getElementById('quiz').classList.add('hidden');document.getElementById('finish').classList.remove('hidden');document.getElementById('bar').style.width='100%';const box=document.getElementById('answers');box.innerHTML='';answers.forEach((a,i)=>{const d=document.createElement('div');d.className='result';const s=document.createElement('strong');s.textContent=`Question ${i+1} · Ta réponse`;const p=document.createElement('div');p.textContent=a;d.append(s,p);box.appendChild(d)});const demo=document.createElement('div');demo.className='result';demo.innerHTML='<strong>Personne mystère · Exemple fictif</strong><div>Les réponses de l’autre personne apparaîtraient ici, après validation des deux côtés.</div>';box.appendChild(demo)}
</script>
</body></html>

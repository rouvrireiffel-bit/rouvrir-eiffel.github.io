[index.html](https://github.com/user-attachments/files/36116943/index.html)
# rouvrir-eiffel.github.io<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rouvrir Eiffel – Collectif pour la réouverture de l’Université Gustave Eiffel</title>
<meta name="description" content="Collectif asyndical et apartisan d’étudiants, de personnels et d’enseignants pour la réouverture de l’Université Gustave Eiffel, par le dialogue.">
<meta property="og:title" content="Rouvrir Eiffel">
<meta property="og:description" content="Étudiants, personnels et enseignants pour la réouverture de l’Université Gustave Eiffel, par le dialogue. Première assemblée ouverte le 17 décembre 2026 à 14 h.">
<meta property="og:type" content="website">
<meta property="og:locale" content="fr_FR">
<meta name="theme-color" content="#14284B">
<link rel="icon" href="favicon.svg" type="image/svg+xml">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700;12..96,800&family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,500;1,6..72,400&display=swap" rel="stylesheet">
<style>
:root{
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
  --bg:#F5F9FB; --surface:#FFFFFF; --ink:#14284B; --muted:#4B5D78; --line:#D3E0E8;
  --sun:#F2B33D; --sun-ink:#14284B; --leaf:#2A7A68; --sky1:#FCE9B8; --sky2:#BFE0EA; --iron:#14284B;
  --display:"Bricolage Grotesque","Trebuchet MS",system-ui,sans-serif;
  --text:"Newsreader",Georgia,"Times New Roman",serif;
  color-scheme:light;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#0E1A33; --surface:#16264A; --ink:#EEF4F8; --muted:#A9B9CE; --line:#28395F;
    --sun:#F4BE55; --sun-ink:#10203F; --leaf:#6CC2AC; --sky1:#7A5A24; --sky2:#27527A; --iron:#C9D8E6;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#0E1A33; --surface:#16264A; --ink:#EEF4F8; --muted:#A9B9CE; --line:#28395F;
  --sun:#F4BE55; --sun-ink:#10203F; --leaf:#6CC2AC; --sky1:#7A5A24; --sky2:#27527A; --iron:#C9D8E6;
  color-scheme:dark;
}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1.15rem/1.65 var(--text);-webkit-font-smoothing:antialiased}
a{color:inherit}
:focus-visible{outline:3px solid var(--sun);outline-offset:3px;border-radius:3px}
h1,h2,h3{font-family:var(--display);line-height:1.08;letter-spacing:-.02em;margin:0}
p{margin:0 0 1em;max-width:62ch}
.wrap{max-width:1080px;margin:0 auto;padding:0 1.4rem}

/* En-tête */
header.top{display:flex;justify-content:space-between;align-items:center;gap:1rem;padding:1.1rem 0}
.brand{font:800 1.15rem var(--display);text-decoration:none;letter-spacing:-.01em;display:inline-flex;align-items:center;gap:.6rem}
.logo{width:34px;height:36px;flex:none}
.brand span{color:var(--leaf)}
nav{display:flex;gap:1.4rem;font:500 .98rem var(--display)}
nav a{text-decoration:none;padding:.3rem 0;border-bottom:2px solid transparent}
nav a:hover{border-color:var(--sun)}
@media(max-width:640px){nav a:not(.keep){display:none}}

/* Hero */
.hero{display:grid;grid-template-columns:1.1fr .9fr;gap:2.5rem;align-items:center;padding:2.5rem 0 4.5rem}
.hero h1{font-size:clamp(2.9rem,7.4vw,5.6rem);font-weight:800}
.hero .lede{font-size:1.3rem;color:var(--muted);margin-top:1.4rem}
.actions{display:flex;flex-wrap:wrap;gap:.8rem;margin-top:1.8rem}
.btn{font:700 1.05rem var(--display);text-decoration:none;padding:.9rem 1.5rem;border-radius:999px;display:inline-block}
.btn.main{background:var(--sun);color:var(--sun-ink)}
.btn.main:hover{filter:brightness(1.06)}
.btn.alt{border:2px solid var(--ink)}
.btn.alt:hover{background:var(--ink);color:var(--bg)}
.door{width:100%;max-width:420px;justify-self:end;height:auto}
.leaf-l,.leaf-r{animation:open 2.2s .5s cubic-bezier(.5,0,.15,1) forwards}
.leaf-l{transform-origin:70px 0}
.leaf-r{transform-origin:330px 0}
.rays{animation:glow 2.6s .6s ease-out both}
@keyframes open{to{transform:scaleX(.07)}}
@keyframes glow{from{opacity:.15}to{opacity:1}}
@media(max-width:820px){.hero{grid-template-columns:1fr}.door{justify-self:center;max-width:300px;order:-1}}
@media(prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  .leaf-l,.leaf-r{animation:none;transform:scaleX(.07)}
  .rays{animation:none}
}

/* Sections */
section{padding:4.2rem 0;border-top:1px solid var(--line)}
section h2{font-size:clamp(2rem,4.4vw,3rem);font-weight:700;max-width:18ch;margin-bottom:1.6rem}
.cols{display:grid;grid-template-columns:repeat(3,1fr);gap:2.2rem}
.cols h3{font-size:1.35rem;font-weight:700;margin-bottom:.5rem;padding-top:.9rem;border-top:4px solid var(--sun)}
.cols p{color:var(--muted)}
@media(max-width:820px){.cols{grid-template-columns:1fr;gap:1.6rem}}

.manifest{background:var(--iron);color:var(--bg);border:0}
.manifest .wrap{max-width:820px}
.manifest h2{color:var(--bg)}
.manifest p{font-size:1.3rem;max-width:none}
.manifest em{color:var(--sun);font-style:italic}

.method{display:grid;grid-template-columns:1fr 1fr;gap:1.4rem}
.method>div{background:var(--surface);border:1px solid var(--line);border-radius:18px;padding:1.8rem}
.method h3{font-size:1.4rem;margin-bottom:1rem}
.method ul{margin:0;padding:0;list-style:none}
.method li{padding:.55rem 0 .55rem 1.9rem;position:relative;border-top:1px solid var(--line)}
.method li:first-child{border-top:0}
.method li::before{content:"";position:absolute;left:0;top:1.05rem;width:.9rem;height:.9rem;border-radius:50%}
.yes li::before{background:var(--leaf)}
.no{opacity:.92}
.no li::before{border:2px solid var(--muted)}
@media(max-width:820px){.method{grid-template-columns:1fr}}

ol.steps{list-style:none;margin:0;padding:0;counter-reset:s;max-width:760px}
ol.steps li{counter-increment:s;position:relative;padding:0 0 2rem 4.2rem;border-left:0}
ol.steps li::before{content:counter(s);position:absolute;left:0;top:-.1rem;width:2.8rem;height:2.8rem;border-radius:50%;background:var(--sun);color:var(--sun-ink);font:800 1.2rem/2.8rem var(--display);text-align:center}
ol.steps li::after{content:"";position:absolute;left:1.4rem;top:3rem;bottom:.3rem;width:2px;background:var(--line)}
ol.steps li:last-child::after{display:none}
ol.steps h3{font-size:1.35rem;margin-bottom:.3rem}
ol.steps p{color:var(--muted);margin:0}

.point{background:var(--surface);border:1px solid var(--line);border-radius:18px;padding:1.6rem 1.8rem;max-width:760px}
.point h3{font-size:1.25rem;margin-bottom:.6rem}
.point ul{margin:0 0 .8rem;padding-left:1.2rem}
.point small{color:var(--muted);font-size:.95rem}

.join{text-align:left}
.join .box{display:grid;grid-template-columns:1.2fr 1fr;gap:2.5rem;align-items:start}
.join form{display:grid;gap:.9rem}
label{font:600 .98rem var(--display);display:grid;gap:.35rem}
input,select{font:400 1.05rem var(--text);padding:.8rem 1rem;border-radius:12px;border:1.5px solid var(--line);background:var(--surface);color:var(--ink)}
input:focus,select:focus{border-color:var(--sun)}
button.btn{border:0;cursor:pointer;justify-self:start}
.note{color:var(--muted);font-size:.95rem}
@media(max-width:820px){.join .box{grid-template-columns:1fr}}

.news{list-style:none;margin:0;padding:0;max-width:820px}
.news li{display:grid;grid-template-columns:9rem 1fr;gap:1.4rem;padding:1.5rem 0;border-top:1px solid var(--line)}
.news li:first-child{border-top:0;padding-top:0}
.news time{font:700 1rem var(--display);color:var(--leaf)}
.news h3{font-size:1.3rem;margin-bottom:.3rem}
.news p{color:var(--muted);margin:0}
.news .soon time{color:var(--muted)}
@media(max-width:640px){.news li{grid-template-columns:1fr;gap:.3rem}}
.faq{max-width:820px;border-top:1px solid var(--line)}
.faq details{border-bottom:1px solid var(--line);padding:1.1rem 0}
.faq summary{font:700 1.2rem var(--display);cursor:pointer;list-style:none;display:flex;justify-content:space-between;gap:1rem;align-items:center}
.faq summary::-webkit-details-marker{display:none}
.faq summary::after{content:"+";font-size:1.7rem;line-height:1;color:var(--leaf);transition:transform .2s}
.faq details[open] summary::after{transform:rotate(45deg)}
.faq details p{margin:.8rem 0 0;color:var(--muted)}
footer{border-top:1px solid var(--line);padding:2rem 0 3rem;color:var(--muted);font-size:.98rem}
footer .wrap{display:flex;flex-wrap:wrap;justify-content:space-between;gap:1rem}
.ph{background:color-mix(in srgb,var(--sun) 35%,transparent);padding:0 .25em;border-radius:4px}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <a class="brand" href="#haut" aria-label="Rouvrir Eiffel, accueil"><svg class="logo" viewBox="0 0 48 52" aria-hidden="true"><path d="M8 48V22a16 16 0 0 1 32 0v26" fill="none" stroke="var(--iron)" stroke-width="5" stroke-linejoin="round"/><circle cx="26" cy="41" r="8" fill="var(--sun)"/><path d="M26 28v-4M17 31l-3-3M35 31l3-3" stroke="var(--sun)" stroke-width="2.6" stroke-linecap="round"/><path d="M11 48V22.5l7-3.5V45z" fill="var(--iron)"/><path d="M11 30l7 4M11 40l7 4M18 30l-7 4M18 40l-7 4" stroke="var(--bg)" stroke-width="1.4"/><path d="M3 49.5h42" stroke="var(--leaf)" stroke-width="3" stroke-linecap="round"/></svg><span>Rouvrir <span style="color:var(--leaf)">Eiffel</span></span></a>
    <nav aria-label="Navigation principale">
      <a href="#appel">Notre appel</a>
      <a href="#methode">Notre méthode</a>
      <a href="#etapes">Nos propositions</a>
      <a href="#formations">Se former</a>
      <a href="#actualites">Actualités</a>
      <a href="#faq">FAQ</a>
      <a class="keep" href="#rejoindre">Rejoindre</a>
    </nav>
  </header>

  <main id="haut">
    <div class="hero">
      <div>
        <h1>Rouvrons les portes.</h1>
        <p class="lede">Étudiantes, étudiants, personnels et enseignants de l’Université Gustave Eiffel, nous voulons retrouver nos amphis, nos labos, nos bibliothèques et nos couloirs. Et nous voulons le faire en parlant, ensemble.</p>
        <div class="actions">
          <a class="btn main" href="#rejoindre">Rejoindre le collectif</a>
          <a class="btn alt" href="#appel">Lire notre appel</a>
        </div>
      </div>

      <svg class="door" viewBox="0 0 400 470" role="img" aria-label="Une grande porte à treillis métallique qui s’ouvre sur un lever de soleil">
        <defs>
          <linearGradient id="sky" x1="0" y1="1" x2="0" y2="0">
            <stop offset="0" stop-color="var(--sky1)"/><stop offset="1" stop-color="var(--sky2)"/>
          </linearGradient>
          <pattern id="lat" width="26" height="26" patternUnits="userSpaceOnUse">
            <path d="M0 0L26 26M26 0L0 26" stroke="var(--iron)" stroke-width="2.4" fill="none"/>
          </pattern>
          <clipPath id="arch"><path d="M70 450V190a130 130 0 0 1 260 0V450z"/></clipPath>
        </defs>
        <g clip-path="url(#arch)">
          <rect x="60" y="40" width="280" height="420" fill="url(#sky)"/>
          <g class="rays" style="transform-origin:200px 360px">
            <circle cx="200" cy="360" r="56" fill="var(--sun)"/>
            <g stroke="var(--sun)" stroke-width="5" stroke-linecap="round" opacity=".75">
              <path d="M200 270V200M130 290L95 235M270 290L305 235M105 340H55M295 340H345"/>
            </g>
          </g>
          <path d="M0 420Q120 380 200 405T400 395V470H0z" fill="var(--leaf)"/>
          <g class="leaf-l"><rect x="70" y="40" width="130" height="420" fill="var(--surface)" fill-opacity=".92"/><rect x="70" y="40" width="130" height="420" fill="url(#lat)"/></g>
          <g class="leaf-r"><rect x="200" y="40" width="130" height="420" fill="var(--surface)" fill-opacity=".92"/><rect x="200" y="40" width="130" height="420" fill="url(#lat)"/></g>
        </g>
        <path d="M70 450V190a130 130 0 0 1 260 0V450" fill="none" stroke="var(--iron)" stroke-width="14" stroke-linejoin="round"/>
        <path d="M40 456H360" stroke="var(--iron)" stroke-width="10" stroke-linecap="round"/>
      </svg>
    </div>

    <section id="enjeu">
      <h2>Une université fermée, ce sont des projets en suspens</h2>
      <div class="cols">
        <div>
          <h3>Pour les étudiants</h3>
          <p>Des partiels qui se préparent à distance, des stages et des alternances à concilier avec un calendrier incertain, des travaux pratiques qu’aucun écran ne remplace.</p>
        </div>
        <div>
          <h3>Pour les personnels</h3>
          <p>Des équipes administratives, techniques et de bibliothèque qui font vivre le campus au quotidien et qui attendent de savoir comment reprendre.</p>
        </div>
        <div>
          <h3>Pour la recherche et l’enseignement</h3>
          <p>Des laboratoires, des plateformes et des cours qui s’appuient sur des lieux, des instruments et des rencontres, pas seulement sur des fichiers partagés.</p>
        </div>
      </div>
    </section>
  </main>
</div>

<section class="manifest" id="appel">
  <div class="wrap">
    <h2>Notre appel</h2>
    <p>Nous savons que beaucoup d’étudiants sont inquiets, en colère parfois, et qu’ils ont des choses à dire. Nous voulons les entendre.</p>
    <p>Mais une université n’est pas un lieu où l’on empêche les autres d’entrer. Elle appartient à toutes celles et ceux qui y étudient, y enseignent et y travaillent. Quand les portes se ferment, c’est le débat lui-même qui s’arrête.</p>
    <p>Nous croyons qu’il existe un autre chemin : <em>une université ouverte, où les désaccords se discutent à voix haute.</em> Nous appelons la direction, les étudiants mobilisés et l’ensemble de la communauté à le construire avec nous.</p>
  </div>
</section>

<div class="wrap">
  <section id="methode">
    <h2>Ce que nous choisissons de faire</h2>
    <div class="method">
      <div class="yes">
        <h3>Nous choisissons</h3>
        <ul>
          <li>Écouter chaque point de vue, y compris ceux qui ne sont pas les nôtres</li>
          <li>Organiser des assemblées ouvertes à toutes et tous</li>
          <li>Proposer des solutions concrètes à la direction</li>
          <li>Défendre le droit de chacun à étudier, enseigner et travailler</li>
          <li>Former les volontaires à la prise de parole, à la négociation et au tutorat</li>
        </ul>
      </div>
      <div class="no">
        <h3>Nous laissons de côté</h3>
        <ul>
          <li>Les blocages et les occupations</li>
          <li>Les invectives et les procès d’intention</li>
          <li>Tout ce qui met en danger les personnes ou les lieux</li>
          <li>Le « tout ou rien » entre la fermeture et l’affrontement</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="etapes">
    <h2>Quatre étapes pour rouvrir ensemble</h2>
    <ol class="steps">
      <li><h3>Rouvrir progressivement</h3><p>Rétablir l’accès aux bâtiments par étapes, en commençant par les lieux essentiels : salles d’examen, bibliothèques, laboratoires.</p></li>
      <li><h3>Se parler dans un cadre clair</h3><p>Réunir une assemblée ouverte où étudiants mobilisés, personnels, enseignants et direction peuvent s’exprimer avec des règles simples et partagées.</p></li>
      <li><h3>Faire appel à une médiation</h3><p>Associer une personne ou une instance de confiance, reconnue de toutes les parties, pour aider à trouver un accord durable.</p></li>
      <li><h3>Rattraper le temps perdu</h3><p>Aménager les examens et les enseignements pour que personne ne paie la facture de cette période.</p></li>
    </ol>
  </section>

  <section id="point">
    <h2>Où en est-on&nbsp;?</h2>
    <div class="point">
      <h3>Situation connue au 9 décembre 2026</h3>
      <ul>
        <li>L’université a été fermée administrativement le 3 décembre.</li>
        <li>Les cours se poursuivent à distance jusqu’au 20 décembre.</li>
        <li>La maison des étudiants et la bibliothèque universitaire de la Cité Descartes restent accessibles.</li>
      </ul>
    </div>
  </section>

  <section id="formations">
    <h2>Se former ensemble</h2>
    <p>Rouvrir l’université, c’est aussi donner à chacun les moyens de se faire entendre et de construire des accords. Le collectif formera les membres volontaires.</p>
    <div class="cols">
      <div><h3>Prendre la parole</h3><p>Apprendre à s’exprimer en public, à défendre une idée avec clarté et à rester audible dans un débat vif.</p></div>
      <div><h3>Négocier</h3><p>Découvrir les techniques de négociation et de médiation pour passer du désaccord à un compromis tenable.</p></div>
      <div><h3>S’entraider</h3><p>Mettre en place du tutorat entre étudiants pour que personne ne décroche, surtout après cette période de fermeture.</p></div>
    </div>
    <p style="margin-top:1.6rem">D’autres ateliers verront le jour selon vos envies et vos compétences. Vous avez une idée, ou vous souhaitez animer un atelier&nbsp;? <a href="mailto:rouvrir.eiffel@gmail.com">Écrivez-nous</a>.</p>
  </section>

  <section id="actualites">
    <h2>Actualités</h2>
    <ul class="news">
      <li><time datetime="2026-12-17">17 décembre</time><div><h3>Première assemblée ouverte</h3><p>Rendez-vous le jeudi 17 décembre 2026 à 14 h, ouvert à tous les étudiants, personnels et enseignants. <span class="ph">Lieu à préciser.</span> Écrivez-nous pour être prévenu en premier.</p></div></li>
      <li><time datetime="2026-12-09">9 décembre</time><div><h3>Le collectif prend la parole</h3><p>Étudiants, personnels et enseignants lancent <em>Rouvrir Eiffel</em> et publient leur appel pour une université ouverte, où l’on débat sans bloquer.</p></div></li>
      <li><time datetime="2026-12-03">3 décembre</time><div><h3>L’université est fermée administrativement</h3><p>Les cours se poursuivent à distance, et la maison des étudiants ainsi que la bibliothèque universitaire de la Cité Descartes restent accessibles.</p></div></li>
    </ul>
  </section>

  <section id="faq">
    <h2>Questions fréquentes</h2>
    <div class="faq">
      <details open><summary>Qui sommes-nous&nbsp;?</summary><p>Un collectif d’étudiants, de personnels et d’enseignants de l’Université Gustave Eiffel. Nous voulons que l’université rouvre et que les désaccords se règlent par le dialogue.</p></details>
      <details><summary>Êtes-vous contre les mobilisations étudiantes&nbsp;?</summary><p>Non. Nous respectons le droit de s’exprimer et de manifester. Nous refusons en revanche les blocages et les occupations, parce qu’ils empêchent les autres d’étudier, d’enseigner et de travailler.</p></details>
      <details><summary>Que demandez-vous exactement&nbsp;?</summary><p>Une réouverture progressive et sécurisée, un cadre de dialogue clair, une médiation reconnue par toutes les parties et un rattrapage des enseignements et des examens. Le détail est dans nos quatre étapes.</p></details>
      <details><summary>Qui peut rejoindre le collectif&nbsp;?</summary><p>Toute personne liée à l’université : étudiants, doctorants, enseignants, chercheurs, personnels administratifs, techniques et de bibliothèque. Le collectif étant asyndical et apartisan, nous n’accueillons pas de personnes se revendiquant de tout mouvement extrémiste.</p></details>
      <details><summary>Proposez-vous des formations&nbsp;?</summary><p>Oui. Le collectif forme ses membres volontaires à la prise de parole en public et à la négociation, et organise du tutorat entre étudiants. D’autres ateliers suivront.</p></details>
      <details><summary>Qu’en est-il de mes cours et de mes examens&nbsp;?</summary><p>Nous ne sommes pas l’administration : seules les communications officielles de l’université font foi. Nous relayons ici ce que nous savons, dans les actualités.</p></details>
      <details><summary>Le collectif est-il rattaché à un syndicat ou à un parti&nbsp;?</summary><p>Non. Le collectif est asyndical et apartisan : il n’est rattaché à aucun syndicat ni à aucun parti. Nous refusons par ailleurs la présence de personnes se revendiquant de tout mouvement extrémiste.</p></details>
      <details><summary>Que deviennent mes données si je signe l’appel&nbsp;?</summary><p>Elles ne servent qu’à vous tenir informé des actions du collectif. Elles ne sont ni vendues ni transmises.</p></details>
      <details><summary>Comment vous contacter&nbsp;?</summary><p>Par e-mail à <a href="mailto:rouvrir.eiffel@gmail.com">rouvrir.eiffel@gmail.com</a>.</p></details>
    </div>
  </section>

  <section class="join" id="rejoindre">
    <div class="box">
      <div>
        <h2>Rejoignez-nous</h2>
        <p>Étudiant, doctorant, enseignant, chercheur, personnel administratif ou technique : toutes les bonnes volontés comptent. Signez l’appel, venez à nos rencontres ou proposez vos idées.</p>
        <p class="note">Nous ne demandons que l’essentiel. Vos informations ne servent qu’à vous tenir au courant du collectif.</p>
        <p>Une question&nbsp;? Écrivez-nous à <a href="mailto:rouvrir.eiffel@gmail.com"><strong>rouvrir.eiffel@gmail.com</strong></a></p>
      </div>
      <form onsubmit="event.preventDefault();var f=this;location.href='mailto:rouvrir.eiffel@gmail.com?subject='+encodeURIComponent('Signature de l’appel')+'&body='+encodeURIComponent('Nom : '+f.nom.value+'\nE-mail : '+f.mail.value+'\nStatut : '+f.statut.value+'\n\nJe signe l’appel et je souhaite rejoindre le collectif.');f.querySelector('.ok').hidden=false;">
        <label>Prénom et nom<input type="text" name="nom" autocomplete="name" required></label>
        <label>Adresse e-mail<input type="email" name="mail" autocomplete="email" required></label>
        <label>Vous êtes
          <select name="statut">
            <option>Étudiant ou étudiante</option>
            <option>Enseignant ou enseignante</option>
            <option>Chercheur ou chercheuse</option>
            <option>Personnel administratif ou technique</option>
            <option>Autre</option>
          </select>
        </label>
        <button class="btn main" type="submit">Signer l’appel</button>
        <p class="ok note" hidden>Votre messagerie s’ouvre avec un message prêt à envoyer. Il ne reste qu’à valider. Merci !</p>
      </form>
    </div>
  </section>
</div>

<footer>
  <div class="wrap">
    <span>Rouvrir Eiffel · collectif asyndical et apartisan d’étudiants, de personnels et d’enseignants</span>
    <span>Contact : <a href="mailto:rouvrir.eiffel@gmail.com">rouvrir.eiffel@gmail.com</a> · <span class="ph">Mentions légales</span></span>
  </div>
</footer>
</body>
</html>

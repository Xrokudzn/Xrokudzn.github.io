<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Portafolio Roblox</title>
<meta name="claude:search" content="Portafolio web de un desarrollador de Roblox especializado en modelado 3D, VFX y animación. Se abre con un personaje 3D interactivo que da un golpe de martillo y se puede ver como modelo, como animación o con efectos. Incluye galería de trabajos con filtros y visor, servicios, proceso y contacto. Colores planos amarillo, azul y rojo, estilo bloques de juguete.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bowlby+One&family=Rubik:wght@400;500;700&display=swap">
<style>
/* Plástico de juguete: amarillo domina, azul para la energía, rojo para el personaje */
:root{color-scheme:light dark;--yel:#ffcb14;--blu:#2340ff;--red:#d92a14;--ink:#14123a;--cream:#fff3dc;--bg:light-dark(#fff,#17171b);--tx:light-dark(#14123a,#f7f3ea);--soft:light-dark(#4b4970,#bdb9c9)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
html{scroll-behavior:smooth;scroll-padding-top:24px}
body{margin:0;background:var(--bg);color:var(--tx);font:17px/1.55 Rubik,system-ui,sans-serif;overflow-x:clip}
h1,h2,h3{font-family:"Bowlby One",Rubik,sans-serif;font-weight:400;line-height:1.08;margin:0;text-wrap:balance}
h2{font-size:clamp(30px,4.4vw,48px)}
p{margin:0;max-width:60ch}a{color:inherit}
.band{padding:clamp(48px,7vw,96px) max(5vw,16px)}.in{max-width:1240px;margin:auto}
button{font:inherit;color:inherit;cursor:pointer}
:focus-visible{outline:3px solid var(--blu);outline-offset:3px}
.btn{display:inline-flex;align-items:center;min-height:48px;padding:10px 20px;border:0;border-radius:10px;background:var(--ink);color:#fff;font-weight:500;text-decoration:none}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<style>
#top{position:relative;background:var(--yel);color:var(--ink);min-height:min(100vh,860px);overflow:hidden;display:flex;flex-direction:column}
#top nav{position:relative;z-index:2;display:flex;flex-wrap:wrap;gap:4px 22px;align-items:center;padding:14px max(5vw,16px);pointer-events:none}
#top nav a{pointer-events:auto;display:inline-flex;align-items:center;min-height:44px;font-weight:500;text-decoration:none}
#top nav a:hover{text-decoration:underline;text-underline-offset:5px;text-decoration-thickness:2px}
#top nav a:first-child{font:400 20px "Bowlby One",Rubik,sans-serif;margin-right:auto}
#stage{position:absolute;inset:0;touch-action:pan-y;cursor:grab}
#stage:active{cursor:grabbing}#stage canvas{display:block;width:100%;height:100%}
.pitch{position:relative;z-index:1;pointer-events:none;width:min(40%,520px);margin:auto 0;padding:16px 0 60px max(5vw,16px)}
.pitch h1{font-size:clamp(32px,3.9vw,52px)}
.pitch p{margin:18px 0 26px;font-size:18px;max-width:38ch}
.pitch .btn{pointer-events:auto;margin:0 8px 8px 0}.pitch .btn+.btn{background:#fff;color:var(--ink)}
#deck{position:absolute;z-index:2;right:max(5vw,16px);bottom:26px;width:min(54%,600px);background:var(--ink);color:#fff;border-radius:16px;padding:10px}
#modes{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px}
#modes button{min-height:46px;border:0;border-radius:9px;background:#2c2a5c;color:#fff;font-weight:500}
#modes button[aria-pressed=true]{background:var(--yel);color:var(--ink)}
.track{display:flex;align-items:center;gap:12px;padding:6px 4px 0}
#play{flex:none;width:76px;min-height:44px;border:0;background:none;color:#fff;text-align:left;font-weight:500}
#scrub{flex:1;height:44px;margin:0;accent-color:var(--yel);cursor:pointer}
#read{padding:0 4px 4px;font-size:15px;color:#dcdaf5;font-variant-numeric:tabular-nums;max-width:none}
#deck :focus-visible{outline-color:#fff}
@media(max-width:900px){#top{min-height:0}.pitch{width:auto;margin:0;padding:4px max(5vw,16px) 0}.pitch h1{font-size:clamp(32px,6vw,46px)}.pitch p{margin:12px 0 16px;max-width:52ch}
#stage{position:relative;inset:auto;height:clamp(300px,52vh,480px)}#deck{position:relative;right:auto;bottom:auto;width:auto;margin:0 max(5vw,16px) 24px}}
@media(max-width:560px){#top nav{gap:0 16px}#top nav a:first-child{width:100%}.pitch p{font-size:17px}}
</style>
<header id="top">
  <nav aria-label="Principal"><a href="#top">Tu nombre</a><a href="#trabajos">Trabajos</a><a href="#servicios">Servicios</a><a href="#proceso">Proceso</a><a href="#contacto">Contacto</a></nav>
  <div class="pitch">
    <h1>Modelos 3D, VFX y animación para tu juego de Roblox</h1>
    <p>Un mismo golpe pasa por mis tres especialidades. Cambia de etapa, mueve el tiempo y gira la escena.</p>
    <a class="btn" href="#trabajos">Ver trabajos</a><a class="btn" href="#contacto">Contactar</a>
  </div>
  <div id="stage" role="img" aria-label="Escena 3D: un pequeño caballero con casco golpea el suelo con un martillo gigante"></div>
  <div id="deck">
    <div id="modes" role="group" aria-label="Etapa que se muestra"><button id="m0" aria-pressed="false">Modelo</button><button id="m1" aria-pressed="false">Animación</button><button id="m2" aria-pressed="true">VFX</button></div>
    <div class="track"><button id="play">Pausar</button><input id="scrub" type="range" min="0" max="1000" value="0" aria-label="Momento de la animación"></div>
    <p id="read">Cargando la escena 3D</p>
  </div>
</header>

<style>
.head{display:flex;flex-wrap:wrap;gap:18px 40px;align-items:end;justify-content:space-between;margin-bottom:26px}
#filters{display:flex;flex-wrap:wrap;gap:8px}
#filters button{min-height:44px;padding:8px 16px;border-radius:9px;border:2px solid var(--tx);background:none;font-weight:500}
#filters button[aria-pressed=true]{background:var(--tx);color:var(--bg)}
#grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
#grid button{position:relative;display:block;padding:0;border:0;border-radius:14px;overflow:hidden;aspect-ratio:4/3;background:var(--c);color:var(--t);text-align:left}
#grid button:first-child{grid-column:span 2;grid-row:span 2;aspect-ratio:auto}
#grid :is(canvas,img,video){position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
#grid span{position:absolute;left:0;right:0;bottom:0;padding:9px 16px 11px;background:var(--c);font-weight:700;font-size:18px;line-height:1.25}
#grid small{display:block;font-weight:400;font-size:15px}
#grid button:first-child span{font-size:24px}
.note{margin-top:16px;font-size:15px;color:var(--soft)}
@media(max-width:900px){#grid{grid-template-columns:repeat(2,minmax(0,1fr))}#grid button:first-child{grid-row:auto;aspect-ratio:16/9}}
@media(max-width:480px){#grid{gap:8px}#grid span{padding:6px 10px 7px;font-size:14px}#grid button:not(:first-child){aspect-ratio:1}#grid button:first-child span{font-size:18px}#grid small{font-size:13px}}
#view{width:min(980px,94vw);max-height:94vh;padding:0;border:0;border-radius:18px;background:var(--bg);color:var(--tx);overflow:auto}
#view::backdrop{background:rgb(20 18 58/.8)}
#vm{aspect-ratio:16/10;max-height:62vh;width:100%;background:var(--ink)}
#vm>*{display:block;width:100%;height:100%;object-fit:cover}#vm>:is(img,video){object-fit:contain}
.info{padding:20px 22px 22px}.info h3{font-size:26px}.info p{margin:8px 0 16px}
.info .btn{margin:0 6px 6px 0;background:var(--tx);color:var(--bg)}
</style>
<main>
<section class="band" id="trabajos"><div class="in">
  <div class="head"><h2>Trabajos</h2><div id="filters" role="group" aria-label="Filtrar por especialidad"></div></div>
  <div id="grid"></div>
  <p class="note">Piezas de muestra, dibujadas en vivo. Cada una se reemplaza por una imagen, un GIF o un video real.</p>
</div></section>
<dialog id="view" aria-labelledby="vt"><div id="vm"></div><div class="info"><h3 id="vt"></h3><p id="vd"></p><button class="btn" id="prev">Anterior</button><button class="btn" id="next">Siguiente</button><button class="btn" id="close">Cerrar</button></div></dialog>

<style>
#servicios{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));color:#fff}
#servicios article{padding:clamp(40px,5vw,72px) clamp(20px,3vw,44px)}
#servicios article:first-child{background:var(--red);padding-left:max(5vw,16px)}
#servicios article:nth-child(2){background:var(--blu)}
#servicios article:nth-child(3){background:var(--ink);padding-right:max(5vw,16px)}
#servicios h2{font-size:clamp(26px,2.9vw,38px)}
#servicios p{margin:14px 0 20px}
#servicios ul{list-style:none;margin:0;padding:0}
#servicios li{padding:11px 0;border-top:2px solid rgb(255 255 255/.28)}
#servicios b{display:block;font-weight:700}
@media(max-width:820px){#servicios{grid-template-columns:minmax(0,1fr)}#servicios article{padding:40px max(5vw,16px)}}
</style>
<section id="servicios" aria-label="Servicios">
  <article><h2>Modelado 3D</h2><p>Personajes, armas, props y escenarios con la silueta clara y la malla liviana.</p>
    <ul><li><b>Malla lista para importar</b>FBX o OBJ, dentro del límite de triángulos de Roblox</li><li><b>UV y texturas</b>Color plano, pintado a mano o mapas PBR</li><li><b>Pivotes y colisiones</b>Ajustados para que la pieza funcione al colocarla</li></ul></article>
  <article><h2>VFX</h2><p>Golpes, habilidades, auras y ambientes que se entienden en medio del combate.</p>
    <ul><li><b>Efectos nativos de Studio</b>ParticleEmitter, Beam, Trail y mallas animadas</li><li><b>Texturas propias</b>Flipbooks, ruido y formas hechas para cada efecto</li><li><b>Versión para celular</b>Menos partículas, misma lectura</li></ul></article>
  <article><h2>Animación</h2><p>Movimiento con peso: anticipación, impacto y recuperación bien marcados.</p>
    <ul><li><b>Rigs R6, R15 y a medida</b>También criaturas, armas y objetos</li><li><b>Sets de combate y locomoción</b>Combos, reposo, carrera, salto y emotes</li><li><b>Eventos en la línea de tiempo</b>Marcadores para sincronizar daño, sonido y efectos</li></ul></article>
</section>

<style>
#proceso ol{list-style:none;margin:44px 0 0;padding:0;display:grid;grid-template-columns:repeat(4,minmax(0,1fr))}
#proceso li{position:relative;padding:44px 26px 0 0}
#proceso li::before{content:"";position:absolute;top:10px;left:0;right:0;height:6px;background:var(--yel)}
#proceso li:last-child::before{right:auto;width:26px}
#proceso li::after{content:"";position:absolute;top:2px;left:3px;width:22px;height:22px;background:var(--red);transform:rotate(45deg);border-radius:4px}
#proceso h3{font-size:21px;margin-bottom:8px}
@media(max-width:820px){#proceso ol{grid-template-columns:minmax(0,1fr);margin-top:30px}#proceso li{padding:0 0 28px 48px}#proceso li::before,#proceso li:last-child::before{top:6px;bottom:-6px;left:11px;right:auto;width:6px;height:auto}#proceso li:last-child::before{display:none}}
</style>
<section class="band" id="proceso"><div class="in">
  <h2>De la idea a tu juego en cuatro fotogramas clave</h2>
  <ol>
    <li><h3>Referencias</h3><p>Me cuentas el estilo del juego, para qué es la pieza y la fecha. Respondo con precio y plazo.</p></li>
    <li><h3>Boceto en 3D</h3><p>Formas simples, poses clave o el efecto en gris. Aquí se corrige la silueta, cuando cambiarla cuesta poco.</p></li>
    <li><h3>Pulido</h3><p>Texturas, curvas de movimiento y partículas finales. Ves avances en video.</p></li>
    <li><h3>Entrega en Studio</h3><p>Recibes los archivos y la pieza montada y probada dentro de Roblox Studio.</p></li>
  </ol>
</div></section>
</main>

<style>
#contacto{background:var(--yel);color:var(--ink)}
#contacto .in{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.15fr);gap:36px clamp(28px,6vw,88px)}
#contacto p{margin:16px 0 10px}#contacto .in>div>ul{margin:0;padding-left:20px}
#links{display:grid;gap:8px;align-content:start}
#links>*{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:2px 16px;width:100%;min-height:68px;padding:12px 20px;border:0;border-radius:14px;background:var(--ink);color:#fff;text-decoration:none;text-align:left}
#links>:hover{background:var(--blu)}
#links b{font:400 21px "Bowlby One",Rubik,sans-serif}
#contacto .note{color:var(--ink)}
footer{background:var(--yel);color:var(--ink);padding:0 max(5vw,16px) 28px;font-size:15px}
footer p{max-width:none}
footer .in{border-top:2px solid var(--ink);padding-top:16px;display:flex;flex-wrap:wrap;gap:8px 24px;justify-content:space-between}
@media(max-width:760px){#contacto .in{grid-template-columns:minmax(0,1fr)}}
</style>
<section class="band" id="contacto"><div class="in">
  <div><h2>Cuéntame qué necesita tu juego</h2><p>Para darte un precio en la primera respuesta, incluye:</p>
  <ul><li>Qué pieza es y dónde se usa</li><li>Imágenes o videos de referencia</li><li>Tipo de rig, si lleva animación</li><li>Fecha en que la necesitas</li></ul></div>
  <div><div id="links"></div><p class="note" id="copied" role="status">Datos de contacto de muestra.</p></div>
</div></section>
<footer><div class="in"><p>Tu nombre, desarrollador de Roblox</p><p>Roblox es una marca de Roblox Corporation. Este sitio es independiente.</p></div></footer>

<script src="https://cdn.jsdelivr.net/npm/three@0.149.0/build/three.min.js"></script>
<script>
{
/* ===== CONTENIDO EDITABLE =====
   media: ruta de una imagen, GIF o video (ej. 'media/cofre.gif'). Vacío = pieza de muestra en 3D. */
const TRABAJOS=[
 {id:'cofre',n:'Cofre de recompensa',tipo:'Modelado 3D',c:'#2340ff',t:'#fff',media:'',d:'Prop con tapa articulada y monedas sueltas, pensado para abrirse en pantalla. Hecho en Blender.'},
 {id:'corte',n:'Corte de energía',tipo:'VFX',c:'#14123a',t:'#fff',media:'',d:'Estela en media luna con borde que se deshace. Funciona como golpe básico de espada.'},
 {id:'carrera',n:'Ciclo de carrera',tipo:'Animación',c:'#ffcb14',t:'#14123a',media:'',d:'Carrera en bucle para un personaje cabezón, con rebote del cuerpo y brazos en contrapeso.'},
 {id:'espada',n:'Espada de cristal',tipo:'Modelado 3D',c:'#d92a14',t:'#fff',media:'',d:'Arma de fantasía con hoja facetada y guarda de metal. Pocos triángulos, silueta reconocible.'},
 {id:'portal',n:'Portal',tipo:'VFX',c:'#fff3dc',t:'#14123a',media:'',d:'Remolino en bucle dentro de un arco de piedra, para cambiar de zona o de mapa.'},
 {id:'voltereta',n:'Salto con voltereta',tipo:'Animación',c:'#2340ff',t:'#fff',media:'',d:'Doble salto con anticipación, giro completo y aterrizaje con peso.'},
 {id:'isla',n:'Isla flotante',tipo:'Modelado 3D',c:'#7fd0ff',t:'#14123a',media:'',d:'Pieza modular de escenario en estilo low poly, lista para combinar con otras islas.'},
 {id:'impacto',n:'Impacto en el suelo',tipo:'VFX',c:'#ffcb14',t:'#14123a',media:'',d:'Onda, púas, humo y escombros sincronizados en menos de un segundo.'},
 {id:'victoria',n:'Pose de victoria',tipo:'Animación',c:'#d92a14',t:'#fff',media:'',d:'Emote en bucle: el personaje celebra y hace girar el martillo sobre la cabeza.'}
];
const CONTACTO=[
 {n:'Discord',v:'tu_usuario',copiar:true},
 {n:'Perfil de Roblox',v:'@tu_usuario',url:'https://www.roblox.com/'},
 {n:'X',v:'@tu_usuario',url:'https://x.com/'},
 {n:'Correo',v:'tu@correo.com',url:'mailto:tu@correo.com'}
];

/* ===== PÁGINA ===== */
const $=i=>document.getElementById(i),el=(t,p={},...k)=>{const e=Object.assign(document.createElement(t),p);e.append(...k);return e};
const calm=matchMedia('(prefers-reduced-motion:reduce)').matches;
const isVid=m=>/\.(mp4|webm)$/i.test(m);
const mediaEl=(w,big)=>{
  if(!w.media)return el('canvas',{width:big?1000:560,height:big?750:420});
  if(isVid(w.media))return el('video',{src:w.media,muted:true,loop:true,autoplay:!calm,playsInline:true,controls:!!big});
  return el('img',{src:w.media,alt:w.n,loading:'lazy'});
};
let filtro='Todos',shown=[],live=[],cur=0,bigCv=null;
const seen=new Set(),io=new IntersectionObserver(es=>es.forEach(e=>e.isIntersecting?seen.add(e.target):seen.delete(e.target)),{rootMargin:'80px'});
function drawGrid(){
  io.disconnect();seen.clear();live=[];
  shown=TRABAJOS.filter(w=>filtro==='Todos'||w.tipo===filtro);
  $('grid').replaceChildren(...shown.map((w,i)=>{
    const m=mediaEl(w),b=el('button',{onclick:()=>openAt(i)},m,el('span',{},w.n,el('small',{textContent:w.tipo})));
    b.style.setProperty('--c',w.c);b.style.setProperty('--t',w.t);
    if(!w.media){live.push({w,cv:m,b});io.observe(b)}
    return b}));
  $('filters').replaceChildren(...['Todos','Modelado 3D','VFX','Animación'].map(f=>{
    const b=el('button',{textContent:f,onclick:()=>{filtro=f;drawGrid();paintAll();[...$('filters').children].find(x=>x.textContent===f).focus()}});
    b.setAttribute('aria-pressed',f===filtro);return b}));
}
let paintAll=()=>{},paintBig=()=>{};
function openAt(i){cur=(i+shown.length)%shown.length;const w=shown[cur],m=mediaEl(w,true);
  $('vm').replaceChildren(m);bigCv=w.media?null:{w,cv:m};$('vt').textContent=w.n;$('vd').textContent=w.d;
  if(!$('view').open)$('view').showModal();paintBig()}
$('prev').onclick=()=>openAt(cur-1);$('next').onclick=()=>openAt(cur+1);$('close').onclick=()=>$('view').close();
$('view').onclose=()=>{bigCv=null;$('vm').replaceChildren()};
$('view').onclick=e=>{if(e.target===$('view'))$('view').close()};
$('view').onkeydown=e=>{if(e.key==='ArrowLeft')openAt(cur-1);if(e.key==='ArrowRight')openAt(cur+1)};
$('links').append(...CONTACTO.map(c=>{
  const k=[el('b',{textContent:c.n}),el('span',{textContent:c.copiar?'Copiar '+c.v:c.v})];
  return c.copiar?el('button',{onclick:()=>navigator.clipboard.writeText(c.v).then(()=>{$('copied').textContent='Copiado: '+c.v},()=>{$('copied').textContent='No se pudo copiar. Mi usuario es '+c.v})},...k):el('a',{href:c.url},...k)}));
drawGrid();

/* ===== 3D ===== */
let ok=!!window.THREE,R,G;
if(ok)try{
  if('legacyMode'in THREE.ColorManagement)THREE.ColorManagement.legacyMode=false;else THREE.ColorManagement.enabled=true;
  const mk=(a)=>{const r=new THREE.WebGLRenderer({antialias:true,alpha:a});r.outputEncoding=THREE.sRGBEncoding;r.shadowMap.enabled=true;r.shadowMap.type=THREE.PCFSoftShadowMap;return r};
  R=mk(true);G=mk(false);G.setSize(1000,750,false);
}catch(e){ok=false}
if(!ok){$('deck').hidden=true;$('stage').hidden=true}
else{
const V=(x,y,z)=>new THREE.Vector3(x,y,z),UP=V(0,1,0),PI=Math.PI,{sin,cos,min,max,abs,floor,exp}=Math;
const clamp=(x,a=0,b=1)=>min(b,max(a,x)),mix=(a,b,k)=>a+(b-a)*k,sm=x=>(x=clamp(x),x*x*(3-2*x)),rnd=i=>{const s=sin(i*127.1+11.7)*43758.5;return s-floor(s)};
const RED='#f0371f',BLU='#2340ff',YEL='#ffcb14',INK='#1b1848',CRE='#fff3dc';
const mat=(c,o={})=>new THREE.MeshStandardMaterial({color:c,roughness:.5,...o});
const glow=c=>new THREE.MeshBasicMaterial({color:c});
function rb(w,h,d,r=.07){const a=w/2-r,b=h/2-r,q=min(a,b,r),s=new THREE.Shape();
  s.moveTo(-a+q,-b);s.lineTo(a-q,-b);s.lineTo(a,-b+q);s.lineTo(a,b-q);s.lineTo(a-q,b);s.lineTo(-a+q,b);s.lineTo(-a,b-q);s.lineTo(-a,-b+q);s.closePath();
  const g=new THREE.ExtrudeGeometry(s,{depth:max(.001,d-2*r),bevelThickness:r,bevelSize:r,bevelSegments:2,curveSegments:1});g.center();return g}
const M=(g,m,x=0,y=0,z=0,p)=>{const o=new THREE.Mesh(g,m);o.position.set(x,y,z);o.castShadow=o.receiveShadow=true;if(p)p.add(o);return o};
function lights(sc,span=5){sc.add(new THREE.HemisphereLight('#ffffff','#c9b48a',.72));const d=new THREE.DirectionalLight('#fff6e0',1.05);d.position.set(-4,8,5);d.castShadow=true;d.shadow.mapSize.set(1024,1024);d.shadow.normalBias=.03;
  Object.assign(d.shadow.camera,{left:-span,right:span,top:span,bottom:-span,near:.5,far:24});sc.add(d);return d}
const stick=(m,a,b)=>{const d=b.clone().sub(a),l=d.length()||.001;m.position.copy(a).addScaledVector(d,.5);m.scale.set(1,l,1);m.quaternion.setFromUnitVectors(UP,d.divideScalar(l))};

/* Personaje: manos y pies sueltos, brazos y piernas se estiran entre puntos */
function knight(){
  const g=new THREE.Group(),body=new THREE.Group(),head=new THREE.Group(),ham=new THREE.Group();g.add(body,ham);
  const mR=mat(RED),mI=mat(INK),mC=mat(CRE),mB=mat(BLU,{roughness:.35}),mY=mat(YEL),limb=new THREE.CylinderGeometry(.13,.13,1,8);
  M(rb(.95,.85,.68,.12),mR,0,.42,0,body);M(rb(1.02,.17,.74,.05),mI,0,.12,0,body);M(rb(.24,.24,.1,.03),mY,0,.12,.38,body);
  M(rb(.84,.2,.72,.08),mB,0,.86,0,body);const cola=M(rb(.26,.8,.1,.04),mB,.2,.5,-.42,body);cola.rotation.x=.35;
  [-1,1].forEach(s=>M(rb(.42,.34,.52,.1),mC,s*.6,.74,0,body));
  head.position.y=.95;body.add(head);
  M(rb(1.2,1.02,1.1,.16),mC,0,.5,0,head);M(rb(.92,.32,.14,.05),mI,0,.46,.53,head);
  [-1,1].forEach(s=>{M(rb(.15,.19,.06,.02),glow(YEL),s*.2,.46,.61,head);
    const c=M(new THREE.ConeGeometry(.17,.6,6),mI,s*.78,.82,0,head);c.rotation.z=-s*.75});
  M(rb(.2,.34,.95,.07),mR,0,1.08,-.05,head);
  const mL=mat(INK),glL=M(rb(.36,.36,.36,.09),mB,0,0,0,g),glR=M(rb(.36,.36,.36,.09),mB,0,0,0,g),bL=M(rb(.4,.32,.62,.1),mI,0,0,0,g),bR=M(rb(.4,.32,.62,.1),mI,0,0,0,g);
  const aL=M(limb,mL,0,0,0,g),aR=M(limb,mL,0,0,0,g),lL=M(limb,mL,0,0,0,g),lR=M(limb,mL,0,0,0,g);
  M(new THREE.CylinderGeometry(.075,.085,1.8,8),mat('#7a3b1d'),0,.7,0,ham);
  M(rb(.78,.78,1.05,.1),mB,0,1.6,0,ham);[-1,1].forEach(s=>M(rb(.92,.92,.26,.08),mC,0,1.6,s*.55,ham));M(rb(.84,.84,.18,.04),mY,0,1.6,0,ham);M(rb(.24,.2,.24,.06),mY,0,-.25,0,ham);
  const J={},w=(o,x,y,z)=>o.localToWorld(V(x,y,z));
  function pose(p){
    body.position.set(0,.75+p.y,p.z);body.rotation.set(p.lean,p.tw||0,0);head.rotation.set(p.hd??-p.lean*.6,p.ht||0,0);
    cola.rotation.x=.35+(p.cola||0);
    bL.position.set(-.27,.16+p.ly,p.lz);bL.rotation.x=p.lr||0;bR.position.set(.27,.16+p.ry,p.rz);bR.rotation.x=p.rr||0;
    body.updateMatrix();
    const at=(x,y,z)=>V(x,y,z).applyMatrix4(body.matrix);
    ham.visible=!p.free;
    if(p.free){glL.position.set(...p.gl);glR.position.set(...p.gr)}
    else{ham.position.set(p.gx,p.gy+p.y,p.gz+p.z);ham.rotation.set(p.a,p.hy||0,p.hz||0);ham.updateMatrix();
      glR.position.copy(V(0,.42,0).applyMatrix4(ham.matrix));glL.position.copy(V(0,.02,0).applyMatrix4(ham.matrix));glR.rotation.copy(ham.rotation);glL.rotation.copy(ham.rotation)}
    J.hip=at(0,0,0);J.ch=at(0,.8,0);J.hd=at(0,.95,0).add(V(0,.55,0));J.sL=at(-.55,.7,0);J.sR=at(.55,.7,0);J.hL=at(-.24,.05,0);J.hR=at(.24,.05,0);
    J.gL=glL.position.clone();J.gR=glR.position.clone();J.fL=bL.position.clone();J.fR=bR.position.clone();J.ham=p.free?J.gR:V(0,1.6,0).applyMatrix4(ham.matrix);
    stick(aL,J.sL,J.gL);stick(aR,J.sR,J.gR);stick(lL,J.hL,J.fL);stick(lR,J.hR,J.fR);
  }
  return{g,pose,J,ham};
}
/* Golpe: t, alto, avance, inclinación, agarre x/y/z, ángulo, pies */
const F=['y','z','lean','gx','gy','gz','a','ly','lz','ry','rz','tw'];
const K=[[0,0,0,.04,.95,1,.45,-.62,0,.12,0,-.12,-.15],[.12,-.05,0,.06,.95,1,.45,-.66,0,.12,0,-.12,-.15],[.28,-.26,-.12,-.22,.3,1.3,.2,-1.45,0,.35,0,-.42,.25],[.34,-.3,-.15,-.26,.25,1.32,.18,-1.6,0,.35,0,-.42,.28],[.45,1.05,.05,-.12,.12,1.62,.3,-.75,1,.35,1.2,-.45,.1],[.5,-.28,.35,.62,.08,.98,.75,1.5,0,.8,0,-.4,0],[.53,-.22,.35,.55,.08,.98,.75,1.42,0,.8,0,-.4,0],[.56,-.28,.35,.62,.08,.98,.75,1.5,0,.8,0,-.4,0],[.72,-.24,.33,.55,.1,.98,.75,1.48,0,.8,0,-.4,0],[.88,-.04,.05,.1,.8,1.05,.5,-.3,.06,.3,0,-.2,-.1],[1,0,0,.04,.95,1,.45,-.62,0,.12,0,-.12,-.15]];
function slam(t){let i=1;while(i<K.length-1&&t>K[i][0])i++;const a=K[i-1],b=K[i];let k=clamp((t-a[0])/(b[0]-a[0]));k=b[0]===.5?k*k*k:sm(k);
  const p={};F.forEach((f,j)=>p[f]=mix(a[j+1],b[j+1],k));p.cola=t>.4&&t<.5?1.1*sm((t-.4)/.06):t>=.5?1.1*exp(-(t-.5)*14):0;return p}

/* Efectos, todos función del tiempo */
const NOISE='float h(vec2 p){return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5);}float n(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*(3.-2.*f);return mix(mix(h(i),h(i+vec2(1,0)),f.x),mix(h(i+vec2(0,1)),h(i+vec2(1,1)),f.x),f.y);}';
const sh=(frag,u)=>new THREE.ShaderMaterial({side:2,transparent:true,uniforms:{t:{value:0},A:{value:new THREE.Color(BLU)},B:{value:new THREE.Color('#fff')},...u},
  vertexShader:'varying vec2 v;void main(){v=uv*2.-1.;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',
  fragmentShader:'varying vec2 v;uniform float t;uniform vec3 A,B;'+NOISE+frag+'\n'});
const END='#include <encodings_fragment>\n}';
function impact(A=BLU){
  const g=new THREE.Group(),mA=glow(A),mW=glow('#ffffff'),spk=[],puf=[],deb=[];
  const ring=new THREE.Mesh(new THREE.PlaneGeometry(7.6,7.6),sh('void main(){float r=length(v),a=atan(v.y,v.x),k=1.-pow(1.-t,3.);float R=.1+.82*k,w=.2*(1.-t)*(.55+.6*n(vec2(a*3.,t*3.)+5.));float d=abs(r-R);if(d>w||n(v*9.)<t*1.3-.45)discard;gl_FragColor=vec4(d<w*.42?B:A,1.);\n'+END,{A:{value:new THREE.Color(A)}}));
  ring.rotation.x=-PI/2;ring.position.y=.14;g.add(ring);
  for(let i=0;i<15;i++){const a=i/15*PI*2+rnd(i)*.3,o=new THREE.Group(),L=.9+rnd(i+30)*1.1,big=i%3===0;o.rotation.set(0,-a,0);
    const c=new THREE.Mesh(new THREE.ConeGeometry(.2+.08*rnd(i+9),1,5),big?mW:mA);c.geometry.translate(0,.5,0);c.position.x=.55;c.rotation.z=-(.55+.35*rnd(i+50));o.add(c);g.add(o);spk.push({c,L})}
  const ico=new THREE.IcosahedronGeometry(1,1),mP=mat('#ffffff',{roughness:1,flatShading:true});
  for(let i=0;i<16;i++){const m=new THREE.Mesh(ico,mP);m.castShadow=true;g.add(m);puf.push({m,a:i/16*PI*2+rnd(i+3),r:.9+rnd(i+70)*1.5,s:.2+.22*rnd(i+90)})}
  const cols=[RED,CRE,A,'#f5a800'].map(c=>mat(c));
  for(let i=0;i<26;i++){const s=.1+.17*rnd(i+5),m=new THREE.Mesh(rb(s,s,s,s*.15),cols[i%4]);m.castShadow=true;g.add(m);deb.push({m,a:rnd(i+200)*PI*2,v:1.2+rnd(i+220)*2.6,u:3.6+rnd(i+240)*3.6})}
  g.up=s=>{ // s: segundos desde el golpe
    let n=0;const on=s>=0&&s<1.25;g.visible=on;if(!on)return 0;
    ring.visible=s<.62;ring.material.uniforms.t.value=clamp(s/.62);n+=ring.visible;
    spk.forEach(({c,L},i)=>{const k=s/(.3+.12*rnd(i));c.visible=k<1;const up=sm(min(1,k*5));c.scale.set(1-k*k,max(.001,L*up*(1.15-.5*k)),1-k*k);n+=c.visible});
    puf.forEach(({m,a,r,s:z},i)=>{const k=s/(.75+.4*rnd(i+8)),e=1-(1-clamp(k))**3;m.visible=k<1;const q=z*(k<.25?.4+2.4*k:1)*(1-clamp((k-.3)/.7)**2);m.scale.setScalar(max(.001,q));m.position.set(cos(a)*(.4+r*e),.16+.45*e*rnd(i+4)+q*.5,sin(a)*(.4+r*e));m.rotation.set(a,k*2,0);n+=m.visible});
    deb.forEach(({m,a,v,u},i)=>{const y=u*s-6.8*s*s;m.visible=y>-.05&&s<1.2;m.position.set(cos(a)*(.3+v*s),.2+max(0,y),sin(a)*(.3+v*s));m.rotation.set(s*9*rnd(i),s*7,s*8*rnd(i+1));n+=m.visible});
    return n};
  return g}

/* ----- Portada ----- */
const T=2.6,S=new THREE.Scene(),sun=lights(S,5.5),cam=new THREE.PerspectiveCamera(28,1,.1,80),kn=knight(),HIT=V(0,0,1.45);
kn.g.position.z=-1.25;S.add(kn.g);
const tiles=[],tg=rb(.9,.5,.9,.06),tm=[mat('#ffb300'),mat(CRE),mat('#ffdb5c')];
for(let x=-3;x<=3;x++)for(let z=-3;z<=3;z++){if(abs(x)+abs(z)>5)continue;const o=M(tg,tm[(x*x*3+z*z+abs(x*z)+x+9)%3],x*.94,-.25,z*.94,S);tiles.push({o,d:Math.hypot(x*.94-HIT.x,z*.94-HIT.z)})}
const sombra=new THREE.Mesh(new THREE.CircleGeometry(4.3,40),new THREE.MeshBasicMaterial({color:'#dc9d00',transparent:true,opacity:.55}));sombra.rotation.x=-PI/2;sombra.position.set(.4,-.9,-.3);S.add(sombra);
const boom=impact();boom.position.copy(HIT);S.add(boom);
/* estela del martillo */
const N=26,tb=new THREE.BufferGeometry();tb.setAttribute('position',new THREE.BufferAttribute(new Float32Array(N*2*3),3));
{const uv=[],ix=[];for(let i=0;i<N;i++){const u=i/(N-1);uv.push(u,0,u,1);if(i<N-1){const a=i*2;ix.push(a,a+1,a+2,a+1,a+3,a+2)}}tb.setAttribute('uv',new THREE.Float32BufferAttribute(uv,2));tb.setIndex(ix)}
const trail=new THREE.Mesh(tb,sh('void main(){float u=v.x*.5+.5,e=abs(v.y);float w=(1.-u)*(.75+.35*n(vec2(u*7.,t*4.)));if(e>w||n(vec2(u*9.,v.y*3.+t*9.))<u*1.1-.35)discard;gl_FragColor=vec4(e<w*.4?B:A,1.);\n'+END));trail.frustumCulled=false;S.add(trail);
const chispas=[...Array(12)].map((_,i)=>{const m=new THREE.Mesh(new THREE.OctahedronGeometry(.11),glow(i%3?BLU:'#fff'));S.add(m);return m});
const headAt=(t,l)=>{const p=slam(clamp(t));return V(p.gx,p.gy+p.y+l*cos(p.a),p.gz+p.z+l*sin(p.a)-1.25)};
/* huesos, arcilla y malla de alambre */
const bones=new THREE.Group();bones.renderOrder=9;kn.g.add(bones);
const bm=new THREE.MeshBasicMaterial({color:'#fff',depthTest:false,transparent:true}),bj=new THREE.MeshBasicMaterial({color:BLU,depthTest:false,transparent:true});
const links=[['hip','ch'],['ch','hd'],['ch','sL'],['ch','sR'],['sL','gL'],['sR','gR'],['hip','hL'],['hip','hR'],['hL','fL'],['hR','fR'],['gR','ham']].map(l=>{const m=new THREE.Mesh(new THREE.CylinderGeometry(.03,.06,1,6),bm);m.renderOrder=9;bones.add(m);return[m,...l]});
const jn=['hip','ch','hd','sL','sR','gL','gR','hL','hR','fL','fR','ham'].map(k=>{const m=new THREE.Mesh(new THREE.SphereGeometry(.095,10,8),bj);m.renderOrder=10;bones.add(m);return[m,k]});
const parts=[];kn.g.traverse(o=>{if(o.isMesh&&!bones.children.includes(o))parts.push(o)});
const clay=mat('#ffffff',{roughness:.9}),wl=new THREE.LineBasicMaterial({color:BLU});let tris=0;
parts.forEach(o=>{o.userData.m=o.material;const g=o.geometry;tris+=(g.index?g.index.count:g.attributes.position.count)/3;const w=new THREE.LineSegments(new THREE.WireframeGeometry(g),wl);w.scale.setScalar(1.004);o.add(w);o.userData.w=w});
let mode=2,time=calm?.555:.2,playing=!calm,yaw=.85,pitch=.24,spin=0,W=1,H=1,wide=false;
function setMode(m){mode=m;[0,1,2].forEach(i=>$('m'+i).setAttribute('aria-pressed',i===m));
  parts.forEach(o=>{o.material=m?o.userData.m:clay;o.userData.w.visible=!m});bones.visible=m===1;
  $('scrub').setAttribute('aria-label',m?'Momento de la animación':'Giro del modelo');frame()}
function frame(){
  const t=time,hero=mode===0,s=(t-.5)*T;
  if(hero)kn.pose({...slam(0)});else kn.pose(slam(t));
  kn.g.rotation.y=hero?spin*PI*2:0;kn.g.position.z=hero?0:-1.25;
  if(mode===1){links.forEach(([m,a,b])=>stick(m,kn.J[a],kn.J[b]));jn.forEach(([m,k])=>m.position.copy(kn.J[k]))}
  const fx=mode===2;let n=boom.up(fx?s:-1);
  tiles.forEach(({o,d})=>{const k=s-d*.085;o.position.y=-.25+(fx&&k>0?sin(k*15)*exp(-k*6)*.42*exp(-d*.22):0)});
  trail.visible=fx&&t>.4&&t<.62;if(trail.visible){n++;const a=tb.attributes.position,e=min(t,.5),back=.085*clamp((.62-t)/.1);for(let i=0;i<N;i++){const q=e-back*i/(N-1);const o=headAt(q,2.05),c=headAt(q,1.05);a.setXYZ(i*2,o.x,o.y,o.z);a.setXYZ(i*2+1,c.x,c.y,c.z)}a.needsUpdate=true;trail.material.uniforms.t.value=t}
  const hp=headAt(t,1.6);chispas.forEach((m,i)=>{const k=((t-.14)/.24*1.6-rnd(i)*.6);m.visible=fx&&k>0&&k<1;if(m.visible){n++;const r=1.7*(1-k)**1.5+.5,a=i*2.4+k*3;m.position.set(hp.x+cos(a)*r,hp.y+sin(a)*r,hp.z+sin(a*1.7)*r*.6);m.scale.setScalar(.5+1.3*sin(k*PI))}});
  sun.intensity=1.05+(fx&&s>0?.9*exp(-s*12):0);
  const q=fx&&s>0?exp(-s*8)*.13:0,D=(wide?18.5:16.5)*max(1,1.02/(W/H));
  cam.position.set(sin(yaw)*cos(pitch)*D+sin(s*90)*q,1.5+sin(pitch)*D+cos(s*77)*q,cos(yaw)*cos(pitch)*D);cam.lookAt(0,1.5,.1);
  R.render(S,cam);
  if(document.activeElement!==$('scrub')||playing)$('scrub').value=1000*(hero?spin:t);
  $('read').textContent=hero?`${tris.toLocaleString('es-CL')} triángulos en ${parts.length} piezas`:mode===1?`Cuadro ${floor(t*T*30)} de ${T*30}, a 30 por segundo`:`${n} ${n===1?'elemento':'elementos'} de efecto en pantalla`;
}
function size(){const b=$('stage');W=b.clientWidth;H=b.clientHeight;if(!W||!H)return;wide=innerWidth>900;R.setPixelRatio(min(devicePixelRatio,2));R.setSize(W,H,false);cam.aspect=W/H;
  if(wide)cam.setViewOffset(W,H,-W*.21,H*.05,W,H);else cam.clearViewOffset();cam.updateProjectionMatrix();frame()}
$('stage').append(R.domElement);
[0,1,2].forEach(i=>$('m'+i).onclick=()=>setMode(i));
const setPlay=p=>{playing=p;$('play').textContent=p?'Pausar':'Mover'};setPlay(playing);
$('play').onclick=()=>setPlay(!playing);
$('scrub').oninput=e=>{setPlay(false);if(mode)time=e.target.value/1000;else spin=e.target.value/1000;frame()};
{let d=null;const st=$('stage');st.onpointerdown=e=>{d=[e.clientX,e.clientY];st.setPointerCapture(e.pointerId)};st.onpointermove=e=>{if(!d)return;yaw-=(e.clientX-d[0])*.008;pitch=clamp(pitch+(e.clientY-d[1])*.005,.05,1.1);d=[e.clientX,e.clientY];if(!playing)frame()};st.onpointerup=st.onpointercancel=()=>d=null}

/* ----- Piezas de muestra ----- */
const ease=x=>1-(1-clamp(x))**3;
const base=(c,cy=1,D=9,yw=.6,pt=.3,sp=4)=>{const s=new THREE.Scene();s.background=new THREE.Color(c);lights(s,sp);const k=new THREE.PerspectiveCamera(28,4/3,.1,60);k.position.set(sin(yw)*cos(pt)*D,cy+sin(pt)*D,cos(yw)*cos(pt)*D);k.lookAt(0,cy,0);k.setViewOffset(1000,750,0,62,1000,750);return{s,k}};
const floorOf=(b,c,r=2.6)=>{const m=M(new THREE.CylinderGeometry(r,r,.3,48),mat(c),0,-.15,0,b.s);return m};
const DEMO={
 cofre(c){const b=base(c,.95,9.5,.55,.36);floorOf(b,'#1a30d0');const w=mat('#e0591f'),y=mat(YEL,{roughness:.3}),d=mat('#8a2c10'),lid=new THREE.Group(),g=new THREE.Group();b.s.add(g);
  M(rb(2.3,1,1.5,.07),w,0,.5,0,g);M(rb(2,.12,1.2,.04),glow('#ffe88a'),0,1,0,g);[-1,1].forEach(s=>{M(rb(.24,1.08,1.6,.05),y,s*.85,.52,0,g);M(rb(.24,.62,1.6,.05),y,s*.85,.3,.75,lid)});M(rb(2.3,.55,1.5,.12),w,0,.28,.75,lid);M(rb(2.4,.12,1.56,.03),d,0,.04,.75,lid);M(rb(.42,.5,.16,.04),y,0,.02,1.55,lid);
  lid.position.set(0,1.02,-.75);g.add(lid);const co=[...Array(14)].map((_,i)=>{const m=M(new THREE.CylinderGeometry(.19,.19,.07,14),y,0,0,0,g);return m});
  return{...b,L:3,still:.5,up(t){const o=sm(t/.18)*(1-sm((t-.86)/.12));lid.rotation.x=-1.75*o;g.rotation.y=sin(t*PI*2)*.25;co.forEach((m,i)=>{const h=1.02+o*(.12+.75*rnd(i+3)),a=i*2.4+t*PI*2;m.position.set(cos(a)*.75*rnd(i+9),h+.1*sin(t*PI*4+i)*o,sin(a)*.4*rnd(i+5));m.rotation.set(a+i,i,t*PI*2);m.visible=o>.05})}}},
 espada(c){const b=base(c,.1,9.5,.35,.12);const g=new THREE.Group();b.s.add(g);const s=new THREE.Shape();[[0,2.5],[.34,1.9],[.24,1.3],[.42,.7],[.28,0],[-.28,0],[-.42,.7],[-.24,1.3],[-.34,1.9]].forEach((p,i)=>i?s.lineTo(...p):s.moveTo(...p));
  const bl=new THREE.ExtrudeGeometry(s,{depth:.02,bevelThickness:.16,bevelSize:.13,bevelSegments:1});bl.translate(0,0,-.01);M(bl,mat('#8fe6ff',{flatShading:true,roughness:.15,emissive:'#1d7bff',emissiveIntensity:.35}),0,-.15,0,g);
  M(rb(1.5,.26,.42,.08),mat(YEL,{roughness:.3}),0,-.35,0,g);[-1,1].forEach(q=>{const k=M(new THREE.ConeGeometry(.17,.5,5),mat(YEL,{roughness:.3}),q*.72,-.12,0,g);k.rotation.z=-q*.35});M(new THREE.OctahedronGeometry(.25),mat(BLU,{flatShading:true,roughness:.2}),0,-.35,.22,g);
  M(new THREE.CylinderGeometry(.11,.12,.95,8),mat(INK),0,-.95,0,g);M(new THREE.OctahedronGeometry(.25),mat(YEL,{flatShading:true}),0,-1.5,0,g);
  const cr=[...Array(7)].map((_,i)=>M(new THREE.OctahedronGeometry(.08+.08*rnd(i)),mat('#8fe6ff',{flatShading:true,roughness:.15}),0,0,0,b.s));g.rotation.z=-.5;
  return{...b,L:5,still:.08,up(t){g.rotation.y=sin(t*PI*2)*.9;g.position.y=.08*sin(t*PI*4);cr.forEach((m,i)=>{const a=i*.9+t*PI*2;m.position.set(cos(a)*1.9,-.6+i*.35+.1*sin(a*2),sin(a)*1.4);m.rotation.set(a,a,0)})}}},
 isla(c){const b=base(c,.1,11.5,.6,.32);const g=new THREE.Group();b.s.add(g);const r=mat('#8b5a3c',{flatShading:true}),gr=mat('#57c04a',{flatShading:true}),rk=new THREE.CylinderGeometry(1.95,.25,2.3,9,3),p=rk.attributes.position;
  for(let i=0;i<p.count;i++){const y=p.getY(i),a=Math.atan2(p.getZ(i),p.getX(i)),k=1+.18*sin(a*3+y*2)*(y<1?1:.3);p.setX(i,p.getX(i)*k);p.setZ(i,p.getZ(i)*k)}rk.computeVertexNormals();M(rk,r,0,-1.2,0,g);M(new THREE.CylinderGeometry(2.12,2,.35,9),gr,0,.05,0,g);
  const tk=mat('#7a3b1d'),tree=(x,z,s)=>{const q=new THREE.Group();q.position.set(x,.2,z);q.scale.setScalar(s);g.add(q);M(new THREE.CylinderGeometry(.13,.19,1,6),tk,0,.5,0,q);M(new THREE.IcosahedronGeometry(.72),mat('#ff7a3c',{flatShading:true}),0,1.45,0,q);M(new THREE.IcosahedronGeometry(.45),mat('#ffa24a',{flatShading:true}),.42,1.1,.2,q)};tree(-.75,-.45,1.15);tree(.95,-.85,.75);
  M(rb(.8,.6,.7,.04),mat(CRE),.7,.52,.45,g);const rf=M(new THREE.ConeGeometry(.75,.6,4),mat(RED,{flatShading:true}),.7,1.1,.45,g);rf.rotation.y=PI/4;M(rb(.2,.36,.06,.02),mat(INK),.7,.42,.81,g);[[-.3,1.1,.2],[-.8,.8,.13],[.1,-1.2,.2]].forEach(([x,z,s])=>M(new THREE.DodecahedronGeometry(s),mat('#d9d3c7',{flatShading:true}),x,.27,z,g));
  const mi=[...Array(5)].map((_,i)=>M(new THREE.DodecahedronGeometry(.16+.14*rnd(i)),r,0,0,0,b.s));
  return{...b,L:8,still:.05,up(t){g.rotation.y=t*PI*2;g.position.y=.12*sin(t*PI*4);mi.forEach((m,i)=>{const a=i*1.26-t*PI*2;m.position.set(cos(a)*2.7,-1.2+.5*rnd(i+3)+.1*sin(a*2),sin(a)*2.7);m.rotation.set(a,i,0)})}}},
 corte(c){const b=base(c,0,9.6,0,0);const F='void main(){float r=length(v),a=atan(v.y,v.x)/6.2832+.5,k=fract(a-H);float w=.3*sin(k*3.1416)*L;float d=abs(r-.78+w*.5);float e=n(vec2(k*8.,r*7.+t*6.));if(r>.8||d>w*.5||k>L||e<E)discard;gl_FragColor=vec4(d<w*.2?B:A,1.);\n'+END;
  const mk=(col,z,rx,ry)=>{const m=new THREE.Mesh(new THREE.PlaneGeometry(4.4,4.4),sh('uniform float H,L,E;'+F,{A:{value:new THREE.Color(col)},H:{value:0},L:{value:0},E:{value:0}}));m.rotation.set(rx,ry,z);b.s.add(m);return m};
  const a=mk('#2f6bff',.3,-.75,.25),d=mk('#ffcb14',2.6,-.6,-.6),pt=[...Array(26)].map((_,i)=>{const m=new THREE.Mesh(new THREE.OctahedronGeometry(.07+.06*rnd(i)),glow(i%2?'#7fb0ff':'#fff'));b.s.add(m);return m});
  return{...b,L:1.7,still:.2,up(t){[[a,t],[d,t-.36]].forEach(([m,q])=>{const k=clamp(q/.42),u=m.material.uniforms;m.visible=k>0&&k<1;u.t.value=t;u.L.value=.72*ease(k*2.2);u.H.value=ease(k*1.4)*.55;u.E.value=max(0,k-.35)*1.6;m.scale.setScalar(.85+.3*ease(k))});
   pt.forEach((m,i)=>{const o=i%2?.08:.44,k=clamp((t-o)/.5),q=rnd(i)*PI*2,r=1.3+1.7*ease(k)*rnd(i+7);m.visible=k>0&&k<1;m.position.set(cos(q)*r,sin(q)*r*.75,.3);m.scale.set(1-k,(1-k)*2.4,1-k);m.rotation.z=q-PI/2})}}},
 portal(c){const b=base(c,1.55,10,.35,.12);floorOf(b,'#f0d9ae',2.7);const st=mat('#5a5794',{flatShading:true}),n=13;for(let i=0;i<n;i++){const a=-.35*PI+i/(n-1)*1.7*PI,m=M(rb(.6,.5+.12*rnd(i),.7,.08),st,cos(a)*1.55,1.62+sin(a)*1.55,0,b.s);m.rotation.z=a+PI/2+.12*(rnd(i)-.5)}
  [-1,1].forEach(q=>M(rb(.9,.42,1.1,.08),st,q*1.0,.2,0,b.s));
  const d=new THREE.Mesh(new THREE.CircleGeometry(1.42,48),sh('uniform vec3 C;void main(){float r=length(v),a=atan(v.y,v.x);float q=a+4.5*(1.-r)+t*6.2832;float s=n(vec2(cos(q)*2.+3.,sin(q)*2.+r*4.));float w=.5+.5*sin(q*3.+s*3.);vec3 c=mix(C,A,step(.32,w));c=mix(c,B,step(.8,w+.35*(1.-r)*s));if(r<.2+.05*s)c=B;gl_FragColor=vec4(c,1.);\n'+END,{C:{value:new THREE.Color('#14123a')},A:{value:new THREE.Color(BLU)},B:{value:new THREE.Color('#9fe3ff')}}));d.position.set(0,1.62,0);b.s.add(d);
  const pt=[...Array(18)].map((_,i)=>{const m=new THREE.Mesh(rb(.12,.12,.12,.02),glow(i%3?BLU:RED));b.s.add(m);return m});
  return{...b,L:4,still:.3,up(t){d.material.uniforms.t.value=t;pt.forEach((m,i)=>{const k=(t*2+rnd(i))%1,a=i*2.4;m.position.set(cos(a)*1.3*(1-k*.4),1.62+sin(a)*1.3*(1-k*.4),.2+k*2);m.scale.setScalar(max(.001,sin(k*PI)*1.3));m.rotation.set(k*5,k*4,0)})}}},
 impacto(c){const b=base(c,.6,12.5,.5,.42,5);const f=M(rb(9,.3,9,.05),mat('#ffb300'),0,-.15,0,b.s),g=impact(RED);b.s.add(g);return{...b,L:1.6,still:.13,up(t){g.up(t*1.6-.08)}}},
 carrera(c){const b=base(c,1.35,10.5,1.0,.14);const k=knight();b.s.add(k.g);const fl=M(rb(3.4,.3,5.2,.06),mat('#ffb300'),0,-.15,0,b.s),st=[0,1,2,3].map(()=>M(rb(3.2,.06,.5,.02),mat(CRE),0,.01,0,b.s));
  const du=[0,1,2,3,4].map(()=>M(new THREE.IcosahedronGeometry(.2,1),mat('#fff',{flatShading:true}),0,0,0,b.s));
  return{...b,L:.62,still:.12,up(t){const q=t*PI*2,f=(o)=>({y:max(0,sin(q+o))*.62,z:cos(q+o)*.72}),l=f(0),r=f(PI),h=.1+.13*abs(sin(q+.5));k.pose({free:1,y:h,z:0,lean:.3,hd:-.12,tw:.28*cos(q),ly:l.y,lz:l.z,lr:-.7*cos(q)*(l.y>.02?-1:.1),ry:r.y,rz:r.z,rr:.7*cos(q)*(r.y>.02?-1:.1),cola:1+.2*sin(q*2),gl:[-.72,1.3+h+.25*cos(q+PI),.25+.72*cos(q+PI)],gr:[.72,1.3+h+.25*cos(q),.25+.72*cos(q)]});
   st.forEach((m,i)=>m.position.z=2.3-((i/4+t*.25)%1)*4.7);du.forEach((m,i)=>{const e=(t+i/5)%1;m.position.set(.3*(i%2?1:-1),.12+.4*e,-.8-1.3*e);m.scale.setScalar(max(.001,1.1*(1-e)))})}}},
 voltereta(c){const b=base(c,1.75,12.5,1.1,.12);const k=knight(),pv=new THREE.Group();b.s.add(pv);pv.add(k.g);floorOf(b,'#1a30d0',2.4);
  return{...b,L:1.9,still:.4,up(t){const a=sm(t/.18),j=clamp((t-.2)/.45),air=j>0&&j<1,h=air?4*j*(1-j)*1.7:0,ld=t>=.65?exp(-(t-.65)*14):0,cr=t<.2?a*.34:ld*.4,tk=air?sin(j*PI):0;
   k.pose({free:1,y:-cr-tk*.12,z:0,lean:.3*(cr/.34)+tk*.55,hd:-.1,ly:tk*.45,lz:.12+tk*.35,ry:tk*.4,rz:-.12+tk*.42,cola:tk,gl:[-.8,1.15-cr+tk*.05+(air?0:-.1),-.5*(t<.2?a:0)+.45*tk+.1],gr:[.8,1.15-cr+tk*.05+(air?0:-.1),-.5*(t<.2?a:0)+.45*tk+.1]});
   const an=sm(clamp((j-.08)/.84))*PI*2;pv.position.y=h+1.3;pv.rotation.x=an;k.g.position.y=-1.3}}},
 victoria(c){const b=base(c,1.75,12,.45,.14);const k=knight();b.s.add(k.g);floorOf(b,'#a81c0a',2.3);const cf=[...Array(24)].map((_,i)=>M(rb(.13,.13,.04,.01),mat([YEL,CRE,BLU][i%3]),0,0,0,b.s));
  return{...b,L:1.6,still:.18,up(t){const q=t*PI*2,h=abs(sin(q))*.22;k.pose({y:h-.06,z:0,lean:-.1,hd:-.15,ht:.15*sin(q),tw:.25*sin(q),gx:.75,gy:2.15,gz:.2,a:0,hz:-.45+.3*sin(q),ly:max(0,sin(q))*.3,lz:.05,ry:max(0,-sin(q))*.3,rz:-.05,cola:.3+.3*h});
   cf.forEach((m,i)=>{const e=(t+rnd(i))%1,a=i*2.4;m.position.set(cos(a)*(1.3+1.3*rnd(i+2)),4.6-4.5*e,sin(a)*(1.3+1.3*rnd(i+2)));m.rotation.set(q+i,q*2,0)})}}}
};
const cache={},demo=w=>cache[w.id]??=(DEMO[w.id]||DEMO.cofre)(w.c);
function paint(o,ms){const d=demo(o.w),t=ms==null?d.still:(ms/1000/d.L)%1;d.up(t);G.render(d.s,d.k);o.cv.getContext('2d').drawImage(G.domElement,0,0,o.cv.width,o.cv.height)}
paintAll=()=>live.forEach(o=>paint(o));paintBig=()=>{if(bigCv)paint(bigCv)};
paintAll();
setMode(2);const ro=new ResizeObserver(size);ro.observe($('stage'));size();
/* La portada corre a velocidad completa; la galería, por turnos, como GIF */
let last=0,turn=0,topOn=true;const tio=new IntersectionObserver(e=>topOn=e[0].isIntersecting);tio.observe($('stage'));
function loop(ms){requestAnimationFrame(loop);const dt=min(.05,(ms-last)/1000);last=ms;
  if(bigCv){if(!calm)paint(bigCv,ms);return}
  if(topOn&&playing){if(mode){const slow=mode===2&&time>.5&&time<.56?.45:1;time=(time+dt/T*slow)%1}else spin=(spin+dt/9)%1;frame()}
  if(!calm){const v=live.filter(o=>seen.has(o.b));for(let i=0;i<min(2,v.length);i++)paint(v[turn++%v.length],ms)}}
requestAnimationFrame(loop);
}
}
</script>
</body>
</html>

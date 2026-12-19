<!DOCTYPE html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Área gourmet sertaneja</title>
<meta name="description" content="Modelo 3D interativo de uma área gourmet rústica no estilo do sertão nordestino, para aluguel ou bar, com 10 por 8 metros. A pessoa gira e aproxima a cena, troca a luz entre dia, entardecer e noite, tira o telhado e visita cada canto. Traz planta baixa com medidas, plano de iluminação e materiais. Maquete virtual, projeto de varanda gourmet, 3D rustic outdoor kitchen.">
<link href="https://fonts.googleapis.com/css2?family=Karla:wght@400;700&family=Rakkas&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--anil:#173f86;--fundo:#0f2d63;--cal:#fff;--ocre:#efb13e;--tinta:#2a1408;--urucum:#d8401f}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--anil);color:var(--cal);font:16px/1.5 Karla,system-ui,sans-serif;overflow-x:clip}
h1,h2{font-family:Rakkas,Georgia,serif;font-weight:400;line-height:1.05;margin:0}
h1{font-size:clamp(32px,6vw,50px)}h2{font-size:clamp(30px,5vw,42px);margin-bottom:14px}
p{margin:0;max-width:66ch}
.band{padding:clamp(28px,4vw,56px) max(5vw,16px)}.in{max-width:1180px;margin:auto}
button:focus-visible,canvas:focus-visible{outline:3px solid var(--ocre);outline-offset:2px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style></head><body>
<style>
header{padding:18px max(5vw,16px) 14px}
#palco{position:relative;height:min(58vh,680px);min-height:330px;background:#c9683a}
#palco canvas{display:block;width:100%;height:100%;touch-action:none;cursor:grab}
#aviso{position:absolute;inset:0;display:grid;place-items:center;padding:20px;text-align:center}
#luz{position:absolute;left:max(16px,2vw);top:12px;display:flex;background:var(--fundo);border-radius:8px;overflow:hidden}
#telha,#cheia{position:absolute;right:max(16px,2vw);top:12px}#cheia{top:64px}
button{font:700 15px Karla,system-ui,sans-serif;color:#fff;background:var(--fundo);border:0;border-radius:8px;min-height:44px;padding:0 13px;cursor:pointer}
#luz button{border-radius:0}
button[aria-pressed=true]{background:var(--ocre);color:var(--tinta)}
#vistas{display:flex;gap:8px;overflow-x:auto;padding:12px max(5vw,16px) 0}#vistas button{flex:none}
#nota{padding:12px max(5vw,16px) 26px;min-height:104px}
</style>
<header><h1>Área gourmet sertaneja</h1><p>10 × 8 m, para aluguel ou bar, com 40 lugares. Arraste para girar e use dois dedos para aproximar.</p></header>
<div id="palco"><div id="aviso">Montando a maquete…</div>
<div id="luz" role="group" aria-label="Luz"><button data-l="dia" aria-pressed="false">Dia</button><button data-l="tarde" aria-pressed="true">Tarde</button><button data-l="noite" aria-pressed="false">Noite</button></div>
<button id="telha" aria-pressed="true">Telhado</button><button id="cheia" aria-pressed="false">Casa cheia</button></div>
<div id="vistas" role="group" aria-label="Vistas"></div>
<p id="nota" aria-live="polite"></p>

<style>
#planta{background:var(--ocre);color:var(--tinta)}
#planta .in{display:grid;grid-template-columns:minmax(0,1.5fr) minmax(0,1fr);gap:28px;align-items:center}
#planta svg{width:100%;display:block}
#planta ol{list-style:none;margin:0;padding:0}
#planta li{display:flex;gap:12px;padding:6px 0;border-bottom:1px solid #2a140840}
#planta li b{flex:none;width:1.4em;font:400 24px/1 Rakkas,serif;color:#8d210b}
#planta li span{flex:1}
@media(max-width:760px){#planta .in{grid-template-columns:minmax(0,1fr)}}
</style>
<section id="planta" class="band"><div class="in"><div><h2>Planta com medidas</h2>
<svg viewBox="-90 -75 1140 1060" role="img" aria-label="Planta baixa de 10 por 8 metros, com os itens numerados da lista">
<path d="M0-60H1000V950H0Z" fill="none" stroke="#2a1408" stroke-width="3" stroke-dasharray="14 10"/>
<rect width="1000" height="800" fill="#f6dca0"/><rect x="250" y="30" width="380" height="240" fill="#cfd6df"/><rect x="18" y="18" width="190" height="220" fill="#cfd6df"/>
<g fill="#b5542c"><path d="M0 0H1000V800H982V18H18V800H0Z"/><path d="M208 18H220V250H155V238H208ZM18 238H65V250H18Z"/></g>
<g stroke="#173f86" stroke-width="9"><path d="M65 244H155M80 9H140"/></g><path d="M20 9H980" stroke="#fff" stroke-width="5" stroke-dasharray="20 20"/>
<g stroke="#2a1408" stroke-width="3"><rect x="222" y="18" width="448" height="10" fill="#8f7a63"/><rect x="690" y="18" width="210" height="40" fill="#95602f"/><rect x="911" y="30" width="71" height="150" fill="#7a4a26"/><rect x="918" y="190" width="64" height="250" fill="#4a4340"/><rect x="902" y="455" width="80" height="130" fill="#b5542c"/><rect x="918" y="588" width="64" height="75" fill="#4a4340"/><rect x="769" y="180" width="62" height="420" fill="#7a4a26"/><rect x="290" y="100" width="300" height="100" fill="#7a4a26"/><rect x="320" y="54" width="240" height="36" fill="#95602f"/><rect x="85" y="435" width="80" height="80" fill="#7a4a26"/><rect x="85" y="645" width="80" height="80" fill="#7a4a26"/><rect x="310" y="435" width="80" height="80" fill="#7a4a26"/><rect x="310" y="645" width="80" height="80" fill="#7a4a26"/><rect x="565" y="435" width="80" height="80" fill="#7a4a26"/><rect x="565" y="645" width="80" height="80" fill="#7a4a26"/><g fill="#a8622e"><rect x="105" y="393" width="40" height="40"/><rect x="105" y="517" width="40" height="40"/><rect x="43" y="455" width="40" height="40"/><rect x="167" y="455" width="40" height="40"/><rect x="105" y="603" width="40" height="40"/><rect x="105" y="727" width="40" height="40"/><rect x="43" y="665" width="40" height="40"/><rect x="167" y="665" width="40" height="40"/><rect x="330" y="393" width="40" height="40"/><rect x="330" y="517" width="40" height="40"/><rect x="268" y="455" width="40" height="40"/><rect x="392" y="455" width="40" height="40"/><rect x="330" y="603" width="40" height="40"/><rect x="330" y="727" width="40" height="40"/><rect x="268" y="665" width="40" height="40"/><rect x="392" y="665" width="40" height="40"/><rect x="585" y="393" width="40" height="40"/><rect x="585" y="517" width="40" height="40"/><rect x="523" y="455" width="40" height="40"/><rect x="647" y="455" width="40" height="40"/><rect x="585" y="603" width="40" height="40"/><rect x="585" y="727" width="40" height="40"/><rect x="523" y="665" width="40" height="40"/><rect x="647" y="665" width="40" height="40"/><rect x="315" y="208" width="40" height="40"/><rect x="385" y="208" width="40" height="40"/><rect x="455" y="208" width="40" height="40"/><rect x="525" y="208" width="40" height="40"/><rect x="238" y="130" width="40" height="40"/><rect x="602" y="130" width="40" height="40"/><circle cx="743" cy="215" r="18"/><circle cx="743" cy="285" r="18"/><circle cx="743" cy="355" r="18"/><circle cx="743" cy="425" r="18"/><circle cx="743" cy="495" r="18"/><circle cx="743" cy="565" r="18"/></g></g>
<g fill="#2a1408"><circle cx="500" cy="790" r="19"/><circle cx="500" cy="400" r="19"/></g>
<g font-family="Rakkas,serif" font-size="58" text-anchor="middle" fill="#fff"><text x="947" y="124">2</text><text x="950" y="335">3</text><text x="942" y="540">4</text><text x="800" y="410">5</text><text x="440" y="170">6</text><text x="125" y="495">7</text><text x="125" y="705">7</text><text x="350" y="495">7</text><text x="350" y="705">7</text><text x="605" y="495">7</text><text x="605" y="705">7</text><g fill="#2a1408"><text x="113" y="148">1</text><text x="795" y="112">8</text><text x="462" y="420">9</text><text x="462" y="778">9</text></g></g>
<g font-family="Karla,sans-serif" font-weight="700" font-size="42" fill="#2a1408" text-anchor="middle"><text x="500" y="852">10 m</text><text transform="translate(-30 400) rotate(-90)">8 m</text><text x="500" y="920">beiral de 1,50 m</text></g>
</svg></div>
<ol><li><b>1</b><span>WC, 1,90 × 2,20 m por dentro</span></li><li><b>2</b><span>Freezer horizontal, 1,50 × 0,70 m</span></li><li><b>3</b><span>Bancada com cuba dupla, 2,50 × 0,64 m</span></li><li><b>4</b><span>Churrasqueira, 1,30 × 0,80 m, com apoio de 0,75 m</span></li><li><b>5</b><span>Balcão de 4,20 × 0,62 m, com 6 tamboretes</span></li><li><b>6</b><span>Mesa comunitária para 10, 3,00 × 1,00 m</span></li><li><b>7</b><span>Seis mesas de 80 × 80 cm, com 4 lugares cada</span></li><li><b>8</b><span>Armário e prateleiras do bar, 2,10 m</span></li><li><b>9</b><span>Dois pilares de tronco: um na frente e um no meio do salão</span></li></ol></div></section>

<style>
#luzes .g{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,250px),1fr));gap:22px 34px}
h3{font:700 18px/1.3 Karla,sans-serif;margin:0 0 4px}
#mats ul{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr));gap:14px 30px}
#mats li{display:flex;gap:14px;align-items:center}#mats i{flex:none;width:56px;height:56px;border-radius:6px}
#mats{background:var(--fundo)}
#obra{background:var(--urucum)}#obra{background:#a92c10}#obra ul{margin:0;padding-left:20px;max-width:72ch}#obra li{margin:8px 0}
</style>
<section id="luzes" class="band"><div class="in"><h2>Luz quente, em camadas</h2><div class="g">
<div><h3>Lustre de roda em dois aros</h3><p>1,60 m de diâmetro, 12 candeeiros, sobre a mesa comunitária. A base fica a cerca de 2,10 m do piso.</p></div>
<div><h3>Quatro cabaças furadas</h3><p>Sobre o balcão, a cada 1 m, com a base a 1,90 m.</p></div>
<div><h3>Seis cestos de palha</h3><p>54 cm de diâmetro, um por mesa, a 2,08 m do piso para ninguém bater a cabeça ao mudar as mesas.</p></div>
<div><h3>Quatro arandelas de latão</h3><p>Duas na parede esquerda e uma em cada pilar.</p></div>
<div><h3>Luz indireta</h3><p>Fita de LED no alto da pedra, nas prateleiras do bar e sobre a bancada.</p></div>
<div><h3>Varal externo</h3><p>21 lâmpadas na frente, para os dias de casa cheia.</p></div></div></div></section>
<section id="mats" class="band"><div class="in"><h2>Materiais</h2><ul><li><i style="background:#d9b68d"></i><span>Reboco mineral cor de areia sobre bloco cerâmico</span></li><li><i style="background:#9a8468"></i><span>Pedra em filetes na parede do fundo, no balcão e na base dos pilares</span></li><li><i style="background:#9c4526"></i><span>Piso de tijoleira com resina fosca</span></li><li><i style="background:#24539f"></i><span>Ladrilho hidráulico sob a mesa comunitária, no WC e na faixa da bancada</span></li><li><i style="background:#b5603a"></i><span>Telha colonial de barro, com caimento de 30%</span></li><li><i style="background:#6b4020"></i><span>Madeira maciça nas vigas, mesas, balcão e porta</span></li><li><i style="background:#8c4a20"></i><span>Couro caramelo nas cadeiras e tamboretes</span></li><li><i style="background:#25211f"></i><span>Granito preto escovado na bancada</span></li><li><i style="background:#b98a35"></i><span>Latão envelhecido em torneira, puxadores e luminárias</span></li><li><i style="background:#2459b5"></i><span>Azul-anil só na porta do WC</span></li></ul></div></section>
<section id="obra" class="band"><div class="in"><h2>Antes de construir</h2><ul>
<li>Esta maquete é um estudo. Sem tesouras, o telhado precisa de uma viga no meio, com um segundo pilar dentro do salão. Vigas, pilares, paredes de 5,40 m e fundação pedem cálculo de engenheiro.</li>
<li>Para funcionar como bar, consulte prefeitura, vigilância sanitária e Corpo de Bombeiros. Eles definem lotação, saídas e quantidade de banheiros, e um WC só pode não bastar.</li>
<li>O cobogó e a janela do WC ficam na parede do fundo. Pelo artigo 1.301 do Código Civil, aberturas assim pedem 1,50 m até o terreno vizinho.</li>
<li>O telhado fica rente às paredes laterais. No encontro com construções vizinhas, use rufo.</li>
<li>A chaminé passa acima do telhado e fica isolada da madeira no ponto em que o atravessa.</li>
<li>Palha e cabaça só com LED e tratamento antichama.</li></ul></div></section>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
{
const $=s=>document.querySelector(s),palco=$('#palco'),T=window.THREE;
const VISTAS={
 'Geral':{a:.16,e:.05,d:12.4,t:[0,1.9,.6],n:'Telhado de uma só água, que cai para a frente. Um pilar de tronco divide a viga da frente em dois vãos de 5 m, sem nenhuma tesoura.'},
 'Salão':{a:-.3,e:.05,d:4.6,t:[-1.2,1.6,-1.5],n:'Seis mesas de 4 lugares que podem ser juntadas, mais a mesa comunitária para 10 ao fundo.'},
 'Bar':{a:-.75,e:.08,d:5,t:[2.9,1.4,-1],n:'Balcão de 4,20 m com 6 tamboretes, quatro cabaças acesas e prateleiras de garrafas na parede do fundo.'},
 'Freezer':{a:-.45,e:.22,d:2.7,t:[4.2,1.05,-2.3],n:'Freezer horizontal de duas tampas, com frente revestida de madeira, ao lado da bancada e atrás do balcão.'},
 'Churrasqueira':{a:-1.2,e:.12,d:3.3,t:[4.3,1.4,.6],n:'Churrasqueira e bancada de granito escovado na parede direita, com cuba dupla e prateleiras no lugar da janela.'},
 'Cobogó':{a:.4,e:-.32,d:3,t:[-1.5,4.15,-3.8],n:'Fiada de cobogó em toda a largura do fundo, no ponto mais alto do telhado, por onde sai o ar quente.'},
 'WC':{a:.4,e:.06,d:3.4,t:[-3.9,1.4,-1.4],n:'WC amplo na esquerda, com porta de 90 cm e ventilação pela parede do fundo. As laterais não têm janelas.'},
 'De cima':{a:0,e:1.45,d:14.5,t:[0,0,.3],n:'Visão da planta. O telhado some sozinho quando você olha de cima.'}};
$('#vistas').innerHTML=Object.keys(VISTAS).map((k,i)=>`<button data-v="${k}" aria-pressed="${!i}">${k}</button>`).join('');
$('#nota').textContent=VISTAS.Geral.n;
let R=null;try{R=new T.WebGLRenderer({antialias:true})}catch(e){}
if(!R)$('#aviso').textContent='Este navegador não abriu o 3D. A planta, a luz e os materiais estão logo abaixo.';
else{
R.outputEncoding=T.sRGBEncoding;R.toneMapping=T.ACESFilmicToneMapping;R.shadowMap.enabled=true;R.shadowMap.type=T.PCFSoftShadowMap;R.shadowMap.autoUpdate=false;
const S=new T.Scene(),cam=new T.PerspectiveCamera(48,1,.1,120);
const cv=R.domElement;cv.tabIndex=0;cv.setAttribute('role','img');cv.setAttribute('aria-label','Maquete 3D da área gourmet. Use as setas para girar e mais ou menos para aproximar.');palco.prepend(cv);
// ---------- texturas
let sd=7;const rnd=()=>(sd=(sd*16807)%2147483647)/2147483647,rr=(a,b)=>a+rnd()*(b-a);
const tex=(w,h,f)=>{const c=document.createElement('canvas');c.width=w;c.height=h;f(c.getContext('2d'),w,h);const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.encoding=T.sRGBEncoding;t.anisotropy=4;return t};
const grao=(g,w,h,n,cs,m=3)=>{for(let i=0;i<n;i++){g.globalAlpha=rr(.05,.3);g.fillStyle=cs[i%cs.length];const s=rr(1,m);g.fillRect(rnd()*w,rnd()*h,s*rr(1,3),s)}g.globalAlpha=1};
const mat=(o,s=1)=>{const m=new T.MeshStandardMaterial({roughness:.9,...o});m.userData.s=s;if(!m.map)m.color.convertSRGBToLinear();m.emissive.convertSRGBToLinear();return m};
const tBarro=tex(512,512,(g,w,h)=>{g.fillStyle='#b96c40';g.fillRect(0,0,w,h);for(let i=0;i<70;i++){g.globalAlpha=.1;g.fillStyle=i%2?'#8d4826':'#d8935f';g.beginPath();g.ellipse(rnd()*w,rnd()*h,rr(20,90),rr(10,40),0,0,7);g.fill()}grao(g,w,h,3500,['#7a3d1e','#e0a873','#5e2d14']);g.strokeStyle='#6b3217';for(let i=0;i<16;i++){g.globalAlpha=.4;g.lineWidth=rr(.6,1.8);let x=rnd()*w,y=rnd()*h;g.beginPath();g.moveTo(x,y);for(let k=0;k<6;k++)g.lineTo(x+=rr(-26,26),y+=rr(-22,22));g.stroke()}});
const tMad=tex(512,256,(g,w,h)=>{g.fillStyle='#7d4c28';g.fillRect(0,0,w,h);for(let i=0;i<150;i++){g.globalAlpha=rr(.1,.45);g.strokeStyle=i%3?'#452510':'#b07a48';g.lineWidth=rr(.5,2.6);const y=rnd()*h,a=rr(1,7);g.beginPath();for(let x=0;x<=w;x+=16)g.lineTo(x,y+Math.sin(x/w*6.283+i)*a);g.stroke()}});
const tPiso=tex(512,512,(g,w,h)=>{g.fillStyle='#5f3523';g.fillRect(0,0,w,h);for(let i=0;i<4;i++)for(let j=0;j<4;j++){g.fillStyle=`hsl(${rr(12,20)},${rr(48,60)}%,${rr(31,41)}%)`;g.fillRect(i*128+3,j*128+3,122,122)}grao(g,w,h,2500,['#40180a','#d08a60'])});
const tTij=tex(512,512,(g,w,h)=>{g.fillStyle='#b89c7f';g.fillRect(0,0,w,h);for(let j=0;j<8;j++)for(let i=-1;i<4;i++){g.fillStyle=`hsl(${rr(10,18)},${rr(45,60)}%,${rr(30,42)}%)`;g.fillRect(i*128+(j%2)*64+4,j*64+4,120,56)}grao(g,w,h,2500,['#40180a','#d9a07a'])});
const tChao=tex(512,512,(g,w,h)=>{g.fillStyle='#b57845';g.fillRect(0,0,w,h);grao(g,w,h,6000,['#7a4a26','#dcae7c','#8f5c33'],4)});
const tPalha=tex(256,256,(g,w,h)=>{g.fillStyle='#8f6a34';g.fillRect(0,0,w,h);for(let i=0;i<16;i++)for(let j=0;j<16;j++){g.fillStyle=(i+j)%2?'#dfbd7c':'#b98f4d';(i+j)%2?g.fillRect(i*16,j*16+3,16,10):g.fillRect(i*16+3,j*16,10,16)}});
const tLadr=tex(256,256,(g,w,h)=>{g.fillStyle='#efe6d2';g.fillRect(0,0,w,h);for(const[x,y]of[[0,0],[1,0],[0,1],[1,1]]){const X=x*128+64,Y=y*128+64;g.fillStyle='#24539f';for(let k=0;k<4;k++){g.save();g.translate(X,Y);g.rotate(k*Math.PI/2);g.beginPath();g.ellipse(0,-32,12,27,0,0,7);g.fill();g.beginPath();g.moveTo(64,64);g.lineTo(64,34);g.lineTo(34,64);g.fill();g.restore()}g.fillStyle='#c9542b';g.beginPath();g.arc(X,Y,11,0,7);g.fill();g.strokeStyle='#9d9276';g.lineWidth=2;g.strokeRect(x*128,y*128,128,128)}});
const tChita=tex(256,256,(g,w,h)=>{g.fillStyle='#b91f1a';g.fillRect(0,0,w,h);for(let i=0;i<14;i++){const x=rr(20,236),y=rr(20,236),c=['#f5bf33','#f27fa0','#fff'][i%3];g.fillStyle='#2c7a3e';g.beginPath();g.ellipse(x+18,y+10,18,8,.6,0,7);g.fill();g.fillStyle=c;for(let k=0;k<6;k++){g.beginPath();g.arc(x+Math.cos(k*1.047)*11,y+Math.sin(k*1.047)*11,9,0,7);g.fill()}g.fillStyle='#8a2a10';g.beginPath();g.arc(x,y,6,0,7);g.fill()}});
const tRede=tex(256,256,(g,w,h)=>{const c=['#f2e6cb','#d8401f','#f2e6cb','#efb13e','#24539f','#efb13e','#f2e6cb','#d8401f'];for(let i=0;i<32;i++){g.fillStyle=c[i%8];g.fillRect(0,i*8,w,8)}grao(g,w,h,1500,['#000','#fff'],2)});
const tCab=tex(256,256,(g,w,h)=>{g.fillStyle='#000';g.fillRect(0,0,w,h);for(let j=3;j<11;j++)for(let i=0;i<16;i++){g.fillStyle=j%3?'#ffc060':'#fff0c0';g.beginPath();g.arc(i*16+(j%2)*8,j*20,j%3?2.6:4.4,0,7);g.fill()}});
const tCordel=tex(512,700,(g,w,h)=>{g.fillStyle='#efe0bd';g.fillRect(0,0,w,h);g.fillStyle=g.strokeStyle='#1b120c';g.lineWidth=14;g.strokeRect(24,24,w-48,h-48);
 g.save();g.translate(355,170);g.beginPath();g.arc(0,0,52,0,7);g.fill();for(let k=0;k<16;k++){g.rotate(Math.PI/8);g.beginPath();g.moveTo(-9,-62);g.lineTo(9,-62);g.lineTo(0,k%2?-96:-112);g.fill()}g.restore();
 g.lineCap='round';g.lineWidth=46;g.beginPath();g.moveTo(170,600);g.lineTo(170,210);g.stroke();g.lineWidth=32;g.beginPath();g.moveTo(170,430);g.quadraticCurveTo(88,430,88,300);g.moveTo(170,480);g.quadraticCurveTo(258,480,258,350);g.stroke();
 g.strokeStyle='#efe0bd';g.lineWidth=4;g.setLineDash([12,9]);for(const x of[158,172,184]){g.beginPath();g.moveTo(x,590);g.lineTo(x,215);g.stroke()}g.setLineDash([]);
 g.beginPath();g.ellipse(365,470,58,34,-.2,0,7);g.fill();g.beginPath();g.arc(420,438,21,0,7);g.fill();g.beginPath();g.moveTo(438,430);g.lineTo(472,440);g.lineTo(438,449);g.fill();g.beginPath();g.moveTo(315,478);g.lineTo(262,520);g.lineTo(330,500);g.fill();g.strokeStyle='#1b120c';g.lineWidth=6;g.beginPath();g.moveTo(355,500);g.lineTo(350,590);g.moveTo(378,500);g.lineTo(384,590);g.stroke();
 g.fillRect(40,592,w-80,12);for(let i=0;i<26;i++)g.fillRect(45+i*17,612+(i%3)*8,11,24)});
const tReb=tex(512,512,(g,w,h)=>{g.fillStyle='#d9b68d';g.fillRect(0,0,w,h);for(let i=0;i<90;i++){g.globalAlpha=.07;g.fillStyle=i%2?'#a9794e':'#f3dcb8';g.beginPath();g.ellipse(rnd()*w,rnd()*h,rr(30,110),rr(12,50),rr(-.4,.4),0,7);g.fill()}grao(g,w,h,2200,['#9a6a42','#f6e4c6'],2)});
const tPed=tex(512,512,(g,w,h)=>{g.fillStyle='#4a3526';g.fillRect(0,0,w,h);for(let j=0;j<16;j++)for(let x=-rr(0,90);x<w;){const l=rr(50,150);g.fillStyle=`hsl(${rr(20,34)},${rr(18,36)}%,${rr(40,64)}%)`;g.fillRect(x+1.5,j*32+1.5,l-3,29);g.globalAlpha=.25;g.fillStyle='#fff3d8';g.fillRect(x+1.5,j*32+1.5,l-3,4);g.globalAlpha=1;x+=l}grao(g,w,h,3000,['#4a2f1c','#e8cfa8'])});
const tTV=tex(512,288,(g,w,h)=>{const q=g.createLinearGradient(0,0,0,h);q.addColorStop(0,'#28407e');q.addColorStop(.55,'#e2703f');q.addColorStop(.75,'#f7c069');g.fillStyle=q;g.fillRect(0,0,w,h);g.fillStyle='#fff0c0';g.beginPath();g.arc(340,185,26,0,7);g.fill();g.fillStyle='#3a1c22';g.beginPath();g.moveTo(0,h);g.lineTo(0,215);g.lineTo(130,190);g.lineTo(260,222);g.lineTo(410,200);g.lineTo(w,226);g.lineTo(w,h);g.fill();g.strokeStyle='#1d0e12';g.lineCap='round';g.lineWidth=20;g.beginPath();g.moveTo(110,h);g.lineTo(110,90);g.stroke();g.lineWidth=14;g.beginPath();g.moveTo(110,190);g.quadraticCurveTo(66,190,66,130);g.moveTo(110,210);g.quadraticCurveTo(156,210,156,150);g.stroke()});
const M={barro:mat({map:tBarro},1.6),barroLiso:mat({map:tBarro,color:0xffd9bd},1),mad:mat({map:tMad},1.4),madC:mat({map:tMad,color:0xffd2a0},1.2),madE:mat({map:tMad,color:0x9a7a66},1.2),piso:mat({map:tPiso,roughness:.65},1.2),tij:mat({map:tTij},1),chao:mat({map:tChao},3),palha:mat({map:tPalha,side:T.DoubleSide},.5),ladr:mat({map:tLadr,roughness:.4},.4),chita:mat({map:tChita},.5),cim:mat({color:0x8f8b83,roughness:.5}),ferro:mat({color:0x1d1a19,roughness:.5,metalness:.5}),barroP:mat({color:0xa84c28,roughness:.75}),barroE:mat({color:0x6d2f1b}),anil:mat({color:0x2459b5,roughness:.7}),couro:mat({color:0x8c4a20,roughness:.6}),couroE:mat({color:0x552a12,roughness:.6}),cob:mat({color:0xd6bd92}),cactus:mat({color:0x47713b,flatShading:true}),preto:mat({color:0x120a07}),corda:mat({color:0xa98a58}),lata:mat({color:0xa9a69c,metalness:.6,roughness:.4}),telha:mat({color:0xffffff,side:T.DoubleSide}),latao:mat({color:0xb98a35,metalness:.7,roughness:.35})};
// ---------- peças
const uvs=(g,k,sw)=>{const u=g.attributes.uv;for(let i=0;i<u.count;i++){const a=u.getX(i)*k,b=u.getY(i)*k;sw?u.setXY(i,b,a):u.setXY(i,a,b)}return g};
const add=(g,m,x=0,y=0,z=0,p=S)=>{const o=new T.Mesh(g,m);o.position.set(x,y,z);o.castShadow=o.receiveShadow=true;p.add(o);return o};
const box=(w,h,d,m,x,y,z,p)=>{const g=new T.BoxGeometry(w,h,d),u=g.attributes.uv,s=m.userData.s,D=[[d,h],[d,h],[w,d],[w,d],[w,h],[w,h]],o=rnd();for(let i=0;i<24;i++){const[a,b]=D[i>>2],A=u.getX(i)*a/s,B=u.getY(i)*b/s,sw=m.map===tMad&&b>a;u.setXY(i,(sw?B:A)+(m.map===tMad?o:0),(sw?A:B)+(m.map===tMad?o:0))}return add(g,m,x,y,z,p)};
const cyl=(a,b,h,m,x,y,z,p,n=16)=>add(new T.CylinderGeometry(a,b,h,n),m,x,y,z,p);
const V=(x,y,z)=>new T.Vector3(x,y,z);
const tora=(a,b,r,m=M.madE,j=.04,p=S)=>{const pts=[];for(let i=0;i<=5;i++){const q=V(...a).lerp(V(...b),i/5);if(i&&i<5)q.add(V(rr(-j,j),rr(-j,j),rr(-j,j)));pts.push(q)}const L=V(...a).distanceTo(V(...b));const g=new T.TubeGeometry(new T.CatmullRomCurve3(pts),12,r,9);const u=g.attributes.uv;for(let i=0;i<u.count;i++)u.setX(i,u.getX(i)*L/1.2);return add(g,m,0,0,0,p)};
const pino=(a,b,r,m,p)=>{const A=V(...a),B=V(...b),o=add(new T.CylinderGeometry(r,r,A.distanceTo(B),8),m,0,0,0,p);o.position.copy(A).add(B).multiplyScalar(.5);o.quaternion.setFromUnitVectors(V(0,1,0),B.sub(A).normalize());return o};
const torno=(pts,m,x,y,z,s=1,p=S)=>{const g=new T.LatheGeometry(new T.SplineCurve(pts.map(q=>new T.Vector2(q[0]*s,q[1]*s))).getPoints(22),24);return add(g,m,x,y,z,p)};
const POTE=[[0,0],[.12,0],[.2,.14],[.22,.28],[.13,.44],[.1,.48],[.14,.53]],PANELA=[[0,0],[.11,.01],[.16,.07],[.15,.13],[.165,.15]],TIGELA=[[0,0],[.05,0],[.11,.04],[.14,.08],[.13,.08],[.05,.03],[0,.02]];
M.barroP.side=M.barroE.side=T.DoubleSide;
// terreno: 10 m de largura (x de -5 a 5) por 8 m de comprimento (z de -4 a 4, frente em z=4)
M.reb=mat({map:tReb},2.2);M.ped=mat({map:tPed},1.5);M.madN=mat({map:tMad,color:0xc59a78},1.3);M.lin=mat({color:0xd9c8a8});M.gran=mat({color:0x25211f,roughness:.35});M.couro.side=M.couroE.side=T.DoubleSide;
const YZ=z=>5.4-.3*(z+4),W=.18,IN=5-W,fixo=[],oculto=o=>{fixo.push(o);return o};
{const g=new T.CircleGeometry(60,48);uvs(g,40);add(g,M.chao,0,-.16,0).rotation.x=-Math.PI/2;box(10.1,.15,9.6,M.cim,0,-.085,.75);box(10,.02,8,M.piso,0,-.005,0);box(10,.02,1.4,M.ped,0,-.004,4.75);
box(3.8,.006,2.4,M.ladr,-.6,.008,-2.5);box(1.9,.006,2.2,M.ladr,-3.87,.008,-2.72)}
const parede=(pts,furos,e)=>{const s=new T.Shape(pts.map(p=>new T.Vector2(...p)));for(const[a,b,c,d]of furos)s.holes.push(new T.Path([[a,b],[a,d],[c,d],[c,b]].map(p=>new T.Vector2(...p))));return uvs(new T.ExtrudeGeometry(s,{depth:e,bevelEnabled:false}),1/2.2)};
const pF=new T.Group();S.add(pF);add(parede([[-5,0],[5,0],[5,5.4],[-5,5.4]],[[-4.8,4.85,4.8,5.25],[-4.2,1.85,-3.6,2.45]],W),M.reb,0,0,-4,pF);
const lado=x=>{const o=add(parede([[-4,0],[4,0],[4,YZ(4)],[-4,YZ(-4)]],[],W),M.reb,x,0,0);o.rotation.y=-Math.PI/2;return o},pE=lado(-IN),pD=lado(5);
// fiada alta de cobogó 40 x 40
{const c=.4,s=new T.Shape([[0,0],[c,0],[c,c],[0,c]].map(p=>new T.Vector2(...p)));for(const[ox,oy]of[[0,0],[.2,0],[0,.2],[.2,.2]])for(let k=0;k<4;k++){const q=new T.Path(),a=k*Math.PI/2+Math.PI/4;q.absellipse(ox+.1+Math.cos(a)*.052,oy+.1+Math.sin(a)*.052,.043,.027,0,6.283,false,a);s.holes.push(q)}
const I=new T.InstancedMesh(new T.ExtrudeGeometry(s,{depth:.1,bevelEnabled:false,curveSegments:6}),M.cob,24),m=new T.Matrix4();for(let i=0;i<24;i++){m.makeTranslation(-4.8+i*c,4.85,-3.94);I.setMatrixAt(i,m)}I.castShadow=I.receiveShadow=true;pF.add(I);box(9.7,.06,.26,M.madN,0,4.82,-3.86,pF)}
// WC amplo
add(parede([[-IN,0],[-2.8,0],[-2.8,2.6],[-IN,2.6]],[[-4.35,.003,-3.45,2.1]],.12),M.reb,0,0,-1.62);
{const o=add(parede([[-IN,0],[-1.62,0],[-1.62,2.6],[-IN,2.6]].map(([a,b])=>[a==-IN?-3.82:a,b]),[],.12),M.reb,-2.8,0,0);o.rotation.y=-Math.PI/2}
oculto(box(2.1,.08,2.4,M.reb,-3.82,2.64,-2.68));
for(let i=0;i<5;i++)box(.172,2.06,.04,M.anil,-4.254+i*.177,1.04,-1.56);for(const y of[.4,1.65])box(.88,.09,.02,M.anil,-3.9,y,-1.53);for(const x of[-4.38,-3.42])box(.07,2.16,.16,M.madE,x,1.08,-1.56);box(1.03,.08,.16,M.madE,-3.9,2.14,-1.56);box(.02,.14,.03,M.latao,-3.55,1,-1.51);
{const lo=mat({color:0xf3efe6,roughness:.2});box(.38,.36,.16,lo,-4.1,.58,-3.72);torno([[0,0],[.12,0],[.13,.2],[.2,.36],[.19,.4],[0,.4]],lo,-4.1,0,-3.4);box(.46,.06,.8,M.madC,-3.16,.8,-2.4);torno(TIGELA,M.barroP,-3.16,.83,-2.4,1.5);pino([-4.75,.75,-3.7],[-4.75,.75,-2.9],.016,M.latao)}
const viga=(a,b,w,h,m=M.madN,p=S)=>{const A=V(...a),B=V(...b),o=box(w,h,A.distanceTo(B),m,0,0,0,p);o.position.copy(A).add(B).multiplyScalar(.5);o.lookAt(B);return o};
// madeiramento em uma água, sem tesouras
for(const x of[-4.9,-2.5,0,2.5,4.9])viga([x,YZ(-4.5)-.285,-4.5],[x,YZ(5.45)-.285,5.45],.12,.25);
viga([-4.9,YZ(0)-.34,0],[4.9,YZ(0)-.34,0],.2,.35);viga([-5,YZ(3.9)-.31,3.9],[5,YZ(3.9)-.31,3.9],.18,.3);
for(let i=0;i<8;i++){const z=-4.4+i*1.4;viga([-5,YZ(z)-.08,z],[5,YZ(z)-.08,z],.08,.16)}
const pilar=(z,h)=>{tora([0,.3,z],[0,h,z],.15,M.madN,.02);cyl(.24,.28,.34,M.ped,0,.17,z,S,20);for(const y of[.4,h-.08])cyl(.165,.165,.05,M.latao,0,y,z,S,20);for(const s of[-1,1])viga([s*.1,h-.62,z],[s*.7,h+.02,z],.1,.12)};pilar(3.9,2.58);pilar(0,3.7);
{const n=Math.hypot(1,.3),c=1/n,q=.3/n,g=new T.Group();g.matrixAutoUpdate=false;g.matrix.makeBasis(V(1,0,0),V(0,c,q),V(0,-q,c)).setPosition(0,YZ(-4.6)+.02,-4.6);S.add(g);g.updateMatrixWorld(true);const C=10.1*n;
for(let i=0;i<21;i++)oculto(box(.05,.06,C,M.mad,-4.97+i*.497,.03,C/2,g));for(let i=0;i<29;i++)oculto(box(10,.015,.05,M.madC,0,.07,.1+i*.37,g));
const t=new T.CylinderGeometry(.115,.095,.5,8,1,true,-Math.PI/2,Math.PI);t.rotateX(Math.PI/2);const N=48*25,I=new T.InstancedMesh(t,M.telha,N*2),m=new T.Matrix4(),k=new T.Color();let u=0;for(let i=0;i<48;i++)for(let j=0;j<25;j++)for(const b of[0,1]){m.makeRotationZ(b?Math.PI:0);m.setPosition(-4.95+i*.21+b*.02,b?.19:.17,.15+j*.425);I.setMatrixAt(u,m);k.setHSL(rr(.035,.06),rr(.4,.55),rr(.33,.46)).convertSRGBToLinear();I.setColorAt(u++,k)}I.castShadow=I.receiveShadow=true;g.add(I);oculto(I);
for(const x of[-4.98,4.98])oculto(box(.06,.2,C,M.madN,x,.1,C/2,g))}
for(let i=0;i<26;i++)oculto(cyl(.12,.12,.44,M.barroP,-4.85+i*.39,YZ(-4.6)+.17,-4.58,S,10)).rotation.z=Math.PI/2+.05;
// cópias leves de um mesmo móvel: lista de [x, z, giro]
const copias=(g,L,p=S)=>{g.updateMatrixWorld(true);const out=[];g.traverse(o=>{if(!o.isMesh)return;const I=new T.InstancedMesh(o.geometry,o.material,L.length),m=new T.Matrix4(),e=V(1,1,1),q=new T.Quaternion();L.forEach(([x,z,r=0],i)=>{m.compose(V(x,0,z),q.setFromAxisAngle(V(0,1,0),r),e).multiply(o.matrixWorld);I.setMatrixAt(i,m)});I.castShadow=I.receiveShadow=true;I.frustumCulled=false;p.add(I)});return out};
const alm=(w,h,d,m,x,y,z,p,r=.05)=>{const a=w/2-r,b=h/2-r,s=new T.Shape([[-a,-b],[a,-b],[a,b],[-a,b]].map(q=>new T.Vector2(...q))),g=new T.ExtrudeGeometry(s,{depth:d-2*r,bevelEnabled:true,bevelSize:r,bevelThickness:r,bevelSegments:2});g.translate(0,0,-d/2+r);return add(g,m,x,y,z,p)};
const cadeira=new T.Group();{const g=cadeira;alm(.44,.06,.42,M.couro,0,.45,0,g,.025);for(const a of[-.19,.19]){pino([a,0,.18],[a,.43,.18],.02,M.madN,g);pino([a,0,-.19],[a,.92,-.24],.02,M.madN,g);pino([a,.2,.18],[a,.2,-.2],.012,M.madN,g)}alm(.4,.28,.035,M.couro,0,.75,-.225,g,.015).rotation.x=-.08}
const mesinha=new T.Group();{const g=mesinha;for(const d of[-.27,0,.27])box(.8,.045,.262,M.madC,0,.74,d,g);cyl(.04,.04,.68,M.ferro,0,.37,0,g);for(const r of[0,1])box(r?.06:.62,.04,r?.62:.06,M.ferro,0,.02,0,g);torno(POTE,M.barroP,0,.765,0,.28,g)}
const emVolta=L=>L.flatMap(([x,z])=>[[x,z-.6,0],[x,z+.6,Math.PI],[x-.6,z,Math.PI/2],[x+.6,z,-Math.PI/2]]);
const MESAS=[-3.75,-1.5,1.05].flatMap(x=>[.75,2.85].map(z=>[x,z]));copias(mesinha,MESAS);
// mesa comunitária para 10
{const X=-.6,Z=-2.5;for(const d of[-.335,0,.335])box(3,.08,.325,M.madC,X,.74,Z+d);for(const x of[-1.1,1.1]){box(.12,.6,.5,M.madN,X+x,.4,Z);box(.14,.1,.8,M.madN,X+x,.05,Z)}box(2.2,.1,.06,M.madN,X,.4,Z);box(2.4,.06,.36,M.madC,X,.45,Z-.78);for(const x of[-.95,.95])box(.08,.42,.32,M.madN,X+x,.21,Z-.78);
copias(cadeira,[...emVolta(MESAS),...[0,1,2,3].map(i=>[X-1.05+i*.7,Z+.78,Math.PI]),[X-1.82,Z,Math.PI/2],[X+1.82,Z,-Math.PI/2]]);
box(2.6,.006,.3,M.lin,X,.784,Z);for(let i=0;i<4;i++)for(const s of[-1,1]){const x=X-1.05+i*.7;cyl(.13,.1,.016,M.barroP,x,.79,Z+s*.33,S,20);torno(TIGELA,M.barroE,x,.8,Z+s*.33,.55)}torno(POTE,M.barroP,X,.79,Z,.5);for(let i=0;i<8;i++)tora([X,1,Z],[X+rr(-.18,.18),rr(1.2,1.4),Z+rr(-.16,.16)],.005,M.corda,.02);for(const s of[-1,1])torno(PANELA,M.barroE,X+s*.65,.79,Z,1)}
// reforço para casa cheia, na frente
const cheia=new T.Group();cheia.visible=false;S.add(cheia);{const L=[-3.6,-1.2,1.2,3.6].map(x=>[x,6.9]);copias(mesinha,L,cheia);copias(cadeira,emVolta(L),cheia);for(const x of[-4.8,4.8])tora([x,-.1,8.4],[x,3,8.4],.06,M.madE,.03,cheia)}
// fundo: pedra, cordel, chapéus
box(4.5,2.8,.08,M.ped,-.55,1.4,-3.78);const led=mat({color:0xffd9a0,emissive:0xffb861,emissiveIntensity:2});box(4.6,.07,.2,M.madC,-.55,2.84,-3.72);box(4.4,.012,.03,led,-.55,2.8,-3.66);
const painel=(x,y,z,ry)=>{const g=new T.Group();g.position.set(x,y,z);g.rotation.y=ry;S.add(g);box(1.06,1.4,.04,M.madN,0,0,.02,g);add(new T.PlaneGeometry(.94,1.28),mat({map:tCordel}),0,0,.046,g)};painel(-.55,1.95,-3.74,0);painel(-IN,1.85,1.8,Math.PI/2);
const chap=(x,y,z,lat,m)=>{const g=new T.Group();g.position.set(x,y,z);lat?g.rotation.z=-Math.PI/2+.12:g.rotation.x=Math.PI/2-.12;S.add(g);torno([[.21,.07],[.2,.02],[.11,.0],[.1,.1],[.06,.14],[0,.145]],m,0,0,0,1,g)};
for(const s of[-1,1])for(const[a,b]of[[.95,2.3],[1.5,1.95],[.95,1.6]])chap(-.55+s*a,b,-3.71,0,b==1.95?M.couroE:M.couro);for(const z of[-.3,.25,.8])chap(-IN+.05,2.25,z,1,z==.25?M.couroE:M.couro);for(const z of[2.8,3.35])chap(-IN+.05,2.1,z,1,M.couro);
// prateleiras do bar, no fundo
const gar=(x,y,z,i)=>{const c=mat({color:[0x7d4a12,0xc98e2e,0x2d4d2a,0xe0d7b8,0x6a1f12][i%5],roughness:.2});cyl(.038,.038,.17,c,x,y+.085,z,S,10);cyl(.013,.03,.07,c,x,y+.205,z,S,10);cyl(.016,.016,.025,M.latao,x,y+.25,z,S,8)};
box(2.1,.86,.4,M.madN,2.95,.43,-3.62);box(2.14,.05,.44,M.gran,2.95,.885,-3.6);for(let i=0;i<4;i++){box(.49,.74,.02,M.madC,2.16+i*.525,.43,-3.41);cyl(.014,.014,.1,M.latao,2.34+i*.525-(i%2?.35:0),.6,-3.39,S,8)}
for(const[y,k]of[[1.4,0],[1.8,1],[2.2,2]]){box(2.1,.045,.24,M.madC,2.95,y,-3.7);box(2,.012,.02,led,2.95,y-.03,-3.62);for(let i=0;i<13;i++){const x=1.99+i*.16;(i+k*2)%6==4?torno(POTE,M.barroP,x,y+.022,-3.7,.42):gar(x,y+.022,-3.7,i*3+k)}}for(const x of[1.94,3.96])box(.05,1.3,.24,M.madN,x,1.75,-3.7);
// parede direita: freezer horizontal, bancada, churrasqueira
{const b=mat({color:0xe9e4d8,roughness:.35});box(.68,.1,1.5,M.ferro,4.46,.06,-2.4-.55);box(.7,.74,1.5,M.madN,4.46,.48,-2.95);for(let i=0;i<9;i++)box(.02,.7,.155,M.madC,4.1,.48,-3.61+i*.165);for(const z of[-3.33,-2.57])box(.72,.07,.74,b,4.46,.89,z);for(const z of[-3.33,-2.57])box(.02,.03,.22,M.latao,4.09,.885,z);torno(TIGELA,M.barroP,4.5,.925,-3.3,1.2)}
box(.64,.05,2.5,M.gran,4.5,.9,-.85);box(.03,.5,2.5,M.ladr,4.805,1.17,-.85);for(const z of[-2.06,-.85,.36])box(.6,.87,.07,M.reb,4.52,.44,z);for(const z of[-1.455,-.245])for(const q of[-.28,.28])box(.03,.8,.53,M.madC,4.23,.45,z+q);for(const z of[-1.49,-1.42,-.28,-.21])cyl(.014,.014,.14,M.latao,4.2,.5,z,S,8);
for(const z of[-1.1,-.5])torno([[0,0],[.12,0],[.21,.08],[.24,.15],[.22,.15],[.1,.04],[0,.03]],M.barroP,4.48,.925,z);pino([4.74,.925,-.8],[4.74,1.24,-.8],.014,M.latao);pino([4.74,1.24,-.8],[4.5,1.24,-.8],.012,M.latao);torno([[0,0],[.13,0],[.14,.2],[.145,.22],[.135,.24],[.14,.44],[.12,.47],[0,.5]],M.barroP,4.5,.925,-1.8,.9);
for(const y of[1.75,2.2]){box(.26,.045,2.4,M.madC,4.68,y,-.85);box(.02,.012,2.3,led,4.62,y-.03,-.85);for(const z of[-1.9,-.85,.2])pino([4.8,y-.2,z],[4.6,y-.02,z],.013,M.latao);for(let i=0;i<11;i++){const z=-1.92+i*.215;i%3==1?torno(i%2?POTE:PANELA,M.barroP,4.68,y+.022,z,i%2?.5:.7):gar(4.68,y+.022,z,i*2+(y>2))}}
const fogo=[];
{const g=new T.Group();g.position.set(IN,0,1.2);g.rotation.y=-Math.PI/2;S.add(g);box(1.3,.85,.8,M.reb,0,.425,.4,g);box(1.36,.06,.86,M.gran,0,.88,.41,g);for(const s of[-1,1])box(.16,.8,.76,M.tij,s*.57,1.31,.38,g);box(1.1,.8,.05,M.tij,0,1.31,.04,g);box(1.4,.16,.84,M.madC,0,1.79,.4,g);
const h=add(new T.CylinderGeometry(.3,.92,.75,4,1),M.reb,0,2.245,.38,g);h.rotation.y=Math.PI/4;box(1.2,.04,.72,M.latao,0,1.89,.38,g);box(.42,2.5,.42,M.reb,0,3.85,.38,g);box(.56,.06,.56,M.gran,0,5.12,.38,g);
const br=mat({color:0x3a0d04,emissive:0xff4a10,emissiveIntensity:2});for(let i=0;i<24;i++)add(new T.DodecahedronGeometry(rr(.03,.055)),i%3?br:M.preto,rr(-.42,.42),.94,.4+rr(-.24,.22),g);for(let i=0;i<9;i++)pino([-.45+i*.1125,1.15,.1],[-.45+i*.1125,1.15,.74],.008,M.ferro,g);for(let i=0;i<3;i++){pino([-.28+i*.28,1.18,.1],[-.28+i*.28,1.18,1],.006,M.lata,g);for(let k=0;k<3;k++)box(.09,.05,.11,M.couroE,-.28+i*.28,1.19,.22+k*.15,g)}
box(.9,.5,.02,M.preto,0,.36,.795,g);for(let i=0;i<5;i++)for(let j=0;j<3-(i%2);j++)cyl(.055,.055,.05,M.madC,-.3+i*.15,.2+j*.12+(i%2)*.06,.81,g,12).rotation.x=Math.PI/2;fogo.push([4.36,.95,1.2,.5])}
box(.64,.05,.75,M.gran,4.5,.9,2.26);box(.6,.87,.07,M.reb,4.52,.44,2.6);box(.5,.04,.66,M.madC,4.5,.45,2.25);torno(PANELA,M.barroE,4.5,.925,2.25,1.2);
// balcão de 4,20 m e tamboretes
box(.62,.09,4.2,M.madC,3,1.04,-.1);box(.34,.98,4,M.ped,3.08,.5,-.1);{const g=new T.Group(),r=.18,h=.74;cyl(r,r,.06,M.couro,0,h,0,g,20);cyl(r+.008,r+.008,.03,M.couroE,0,h-.03,0,g,20);for(let k=0;k<4;k++){const a=k*Math.PI/2+.785,b=a+Math.PI/2,q=r*.98,y=h*.35;pino([Math.cos(a)*r*.65,h-.03,Math.sin(a)*r*.65],[Math.cos(a)*r*1.15,0,Math.sin(a)*r*1.15],.018,M.madN,g);pino([Math.cos(a)*q,y,Math.sin(a)*q],[Math.cos(b)*q,y,Math.sin(b)*q],.011,M.latao,g)}copias(g,[0,1,2,3,4,5].map(i=>[2.43,-1.85+i*.7]))}
torno(TIGELA,M.barroE,2.95,1.09,-1.2,1.2);for(let i=0;i<5;i++)add(new T.SphereGeometry(.045,12,8),mat({color:i%2?0xe08a1e:0xb8c23a}),2.95+Math.cos(i*1.25)*.07,1.17,-1.2+Math.sin(i*1.25)*.07);for(const z of[-.1,.05,.2])cyl(.028,.022,.07,M.barroP,2.9,1.12,z);gar(3.1,1.085,.4,1);gar(3.12,1.085,.55,3);torno(POTE,M.barroP,3,1.085,1.7,.6);
// luminárias
const acesos=[],vidro=()=>{const m=mat({color:0xffe2ac,emissive:0xffa63a,emissiveIntensity:2});acesos.push([m,2.2]);return m},vd=vidro(),lum=[];
const brilho=tex(64,64,g=>{const q=g.createRadialGradient(32,32,0,32,32,32);q.addColorStop(0,'rgba(255,190,90,.75)');q.addColorStop(.35,'rgba(255,150,50,.22)');q.addColorStop(1,'rgba(255,120,30,0)');g.fillStyle=q;g.fillRect(0,0,64,64)});
const halo=(x,y,z,s,p=S)=>{const m=new T.SpriteMaterial({map:brilho,blending:T.AdditiveBlending,depthWrite:false,transparent:true,fog:false}),o=new T.Sprite(m);o.position.set(x,y,z);o.scale.set(s,s,1);p.add(o);lum.push(m)};
const semSombra=g=>g.traverse(o=>o.castShadow=false);
{const g=new T.Group(),X=-.6,Z=-2.5,Y=2.24;g.position.set(X,Y,Z);S.add(g);const aro=(r,y)=>{const a=new T.TorusGeometry(r-.06,.05,8,56);a.rotateX(Math.PI/2);add(a,M.madN,0,y,0,g);const f=new T.TorusGeometry(r,.013,6,56);f.rotateX(Math.PI/2);f.scale(1,4,1);add(f,M.latao,0,y,0,g)};aro(.8,0);aro(.42,.42);cyl(.12,.12,.2,M.madN,0,0,0,g);cyl(.126,.126,.05,M.latao,0,.03,0,g);
for(let k=0;k<12;k++){const t=k*Math.PI/6;pino([Math.cos(t)*.1,0,Math.sin(t)*.1],[Math.cos(t)*.73,0,Math.sin(t)*.73],.022,M.madC,g)}for(let k=0;k<4;k++){const t=k*Math.PI/2+.2;pino([Math.cos(t)*.74,.03,Math.sin(t)*.74],[Math.cos(t)*.37,.42,Math.sin(t)*.37],.007,M.latao,g);pino([Math.cos(t)*.37,.42,Math.sin(t)*.37],[0,.85,0],.007,M.latao,g)}pino([0,.85,0],[0,YZ(Z)-Y-.1,0],.014,M.ferro,g);
for(const[n,r,y]of[[8,.74,0],[4,.36,.42]])for(let k=0;k<n;k++){const t=k*6.2832/n+.4,x=Math.cos(t)*r,z=Math.sin(t)*r;cyl(.045,.055,.05,M.latao,x,y+.08,z,g,12);torno([[.03,0],[.05,.05],[.043,.1],[.026,.17]],vd,x,y+.105,z,1,g);halo(X+x,Y+y+.18,Z+z,.5)}semSombra(g)}
for(const z of[-1.6,-.6,.4,1.4]){const m=mat({color:0xb06a2a,emissive:0xffffff,emissiveMap:tCab,roughness:.45});acesos.push([m,2.4]);const g=new T.Group();g.position.set(2.95,1.9,z);S.add(g);torno([[.04,0],[.13,.04],[.165,.14],[.12,.25],[.06,.31],[.075,.38],[.055,.45],[.015,.5]],m,0,0,0,1,g);pino([0,.5,0],[0,YZ(z)-1.95,0],.006,M.ferro,g);semSombra(g);halo(2.95,2.04,z,.85)}
{const m=mat({map:tPalha,emissive:0xff9a3c,emissiveMap:tPalha,side:T.DoubleSide});acesos.push([m,.75]);for(const[x,z]of MESAS){const g=new T.Group();g.position.set(x,2.08,z);S.add(g);const o=torno([[.27,0],[.26,.07],[.2,.19],[.09,.27],[.02,.29]],m,0,0,0,1,g),u=o.geometry.attributes.uv;for(let i=0;i<u.count;i++)u.setXY(i,u.getX(i)*5,u.getY(i)*1.4);add(new T.SphereGeometry(.045,12,8),vd,0,.08,0,g);pino([0,.29,0],[0,YZ(z)-2.15,0],.006,M.ferro,g);semSombra(g);halo(x,2.14,z,.75)}}
const arand=(x,y,z,ry)=>{const g=new T.Group();g.position.set(x,y,z);g.rotation.y=ry;S.add(g);box(.14,.36,.02,M.latao,0,0,.01,g);add(new T.CylinderGeometry(.07,.07,.2,14,1,true),M.latao,0,-.02,.09,g);cyl(.035,.035,.1,vd,0,.09,.09,g);semSombra(g);halo(x+Math.sin(ry)*.12,y+.14,z+Math.cos(ry)*.12,.5)};
arand(-IN,1.9,-.95,Math.PI/2);arand(-IN,1.9,3.7,Math.PI/2);arand(0,1.75,4.05,0);arand(0,1.9,.15,0);
for(let i=0;i<=20;i++){const t=i/20,z=5.6+2.8*Math.abs(((t*4)%2)-1),x=-4.8+9.6*t,y=2.75-.18*Math.sin(t*4*Math.PI)**2;add(new T.SphereGeometry(.045,8,6),vd,x,y,z,cheia).castShadow=false;halo(x,y,z,.45,cheia)}
// potes e cactos
torno(POTE,M.barroP,-4.4,0,4.75,1.5);torno(POTE,M.barroE,-3.85,0,4.95,1);torno(POTE,M.barroP,4.4,0,4.75,1.6);torno(POTE,M.barroP,-4.45,0,-.85,1.1);torno(POTE,M.barroP,4.4,0,3.4,1.4);
const mand=(x,z,s,y=-.16)=>{const g=new T.Group();g.position.set(x,y,z);g.scale.setScalar(s);g.rotation.y=rnd()*6;S.add(g);const tr=(pts,r)=>{const c=new T.CatmullRomCurve3(pts.map(p=>V(...p))),q=new T.TubeGeometry(c,10,r,12),p=q.attributes.position;for(let i=0;i<=10;i++){const o=c.getPointAt(i/10),e=i==10?.55:1;for(let k=0;k<=12;k++){const n=i*13+k,f=(k%2?.72:1.08)*e;p.setXYZ(n,o.x+(p.getX(n)-o.x)*f,o.y+(p.getY(n)-o.y)*f,o.z+(p.getZ(n)-o.z)*f)}}q.computeVertexNormals();add(q,M.cactus,0,0,0,g);const f=pts[pts.length-1];add(new T.SphereGeometry(r*.6,8,6),M.cactus,...f,g)};
tr([[0,0,0],[.02,1.2,0],[0,2.6,0]],.13);tr([[0,.9,0],[.42,1,0],[.5,1.4,0],[.5,2.2,0]],.1);tr([[0,1.2,0],[-.38,1.3,.05],[-.45,1.6,.05],[-.45,2.4,.05]],.095);tr([[0,.7,0],[0,.85,.35],[0,1.2,.42],[0,1.8,.42]],.09)};
mand(4.4,4.75,.5,.6);mand(6.6,3.4,1.2);mand(8.4,0,1.5);mand(-6.7,3.4,1.1);mand(-8.4,-1,1.5);mand(-10,5,1.2);mand(10.5,-5,1.6);mand(-9,-8,1.7);
for(let i=0;i<26;i++){const a=rnd()*6.28,d=rr(11,20),o=add(new T.DodecahedronGeometry(rr(.1,.38)),M.cim,Math.cos(a)*d,-.1,Math.sin(a)*d);o.scale.y=.6}
const serra=mat({color:0x7a5a6a});for(const[x,z,r,h]of[[-30,-40,22,9],[4,-48,26,7],[34,-38,20,11],[-46,-12,18,8],[48,-8,18,7]])add(new T.ConeGeometry(r,h,7),serra,x,h/2-1,z).castShadow=false;
// chamas
const chamas=[];for(const[x,y,z,s]of fogo)for(let i=0;i<6;i++){const o=add(new T.ConeGeometry(.055*s/.6,.26*s/.6,7),new T.MeshBasicMaterial({toneMapped:false,color:[0xff2a04,0xff6a08,0xffa51c][i%3],transparent:true,opacity:.85}),x+(i-2.5)*.065,y+.1*s,z+rr(-.05,.05));o.material.color.convertSRGBToLinear();o.castShadow=o.receiveShadow=false;chamas.push(o)}
// estrelas
const est=new T.Points(new T.BufferGeometry().setAttribute('position',new T.Float32BufferAttribute(Array.from({length:500},()=>{const a=rnd()*6.28,e=rr(.08,1.4);return[Math.cos(a)*Math.cos(e)*70,Math.sin(e)*70,Math.sin(a)*Math.cos(e)*70]}).flat(),3)),new T.PointsMaterial({color:0xffffff,size:1.6,sizeAttenuation:false,fog:false}));S.add(est);
// luz
const hemi=new T.HemisphereLight(0xffffff,0x9a5a35,.5),sol=new T.DirectionalLight(0xffffff,1);S.add(hemi,sol);sol.castShadow=true;sol.shadow.mapSize.set(2048,2048);Object.assign(sol.shadow.camera,{left:-10,right:10,top:10,bottom:-10,near:1,far:30});sol.shadow.normalBias=.03;
const PL=[];const pl=(x,y,z,i,d,c=0xffa04d,sh)=>{const l=new T.PointLight(c,i,d,2);l.position.set(x,y,z);l.userData.i=i;if(sh){l.castShadow=true;l.shadow.mapSize.set(512,512);l.shadow.bias=-.004;l.shadow.normalBias=.03;l.shadow.radius=3}S.add(l);PL.push(l);return l};
pl(-.6,2.65,-2.5,2.4,9,0xffb26a,true);pl(2.6,1.8,-.1,1.4,6);pl(-2.6,1.95,1.8,1.5,7,0xffb26a);pl(.9,1.95,1.9,1.2,6,0xffb26a);pl(4.2,1.65,-.85,.7,3,0xffc27a);const lf=pl(4.05,1.15,1.2,1,3.5,0xff6a22);pl(0,2,4.7,.7,5,0xffb26a);pl(2.9,1.7,-3.2,.6,3,0xffc27a);
const ceu=cs=>{const t=tex(4,256,(g,w,h)=>{const q=g.createLinearGradient(0,0,0,h);cs.forEach((c,i)=>q.addColorStop(i/(cs.length-1),c));g.fillStyle=q;g.fillRect(0,0,w,h)});t.wrapS=t.wrapT=T.ClampToEdgeWrapping;return t};
const LUZ={dia:{c:['#2d7fd0','#7db9e8','#dcebf0','#e6d3b0'],f:0xdcd6c4,h:[0xe4f0ff,0xb9794c,.85],s:[0xfff0d6,2.3,[6,10,8]],p:.12,e:.35,x:1},tarde:{c:['#33447f','#b0597a','#f08a4b','#f7c069'],f:0xe49a62,h:[0xd9a0b0,0x8a4426,.55],s:[0xff9a55,1.7,[9,4.6,8]],p:.8,e:1,x:1.05},noite:{c:['#050b22','#0e1d48','#1d2f60','#2c3a62'],f:0x1c2a50,h:[0x4a64b0,0x2a1a18,.3],s:[0x7d9cf0,.35,[7,9,6]],p:1.15,e:1,x:1.15}};
const lin=c=>new T.Color(c).convertSRGBToLinear();let forca=1;
const luz=k=>{const l=LUZ[k];S.background=ceu(l.c);S.fog=new T.Fog(lin(l.f),20,66);hemi.color.copy(lin(l.h[0]));hemi.groundColor.copy(lin(l.h[1]));hemi.intensity=l.h[2];sol.color.copy(lin(l.s[0]));sol.intensity=l.s[1];sol.position.set(...l.s[2]);forca=l.p;PL.forEach(p=>p.intensity=p.userData.i*l.p);acesos.forEach(([m,i])=>m.emissiveIntensity=i*l.e);lum.forEach(m=>m.opacity=k=='dia'?.12:k=='tarde'?.7:1);est.visible=k=='noite';R.toneMappingExposure=l.x;R.shadowMap.needsUpdate=true;sujo=true};
// câmera
let sujo=true,telhadoOn=true,camada=0;const C={a:.42,e:.16,d:12.4,t:V(0,1.9,.6)},G={a:.42,e:.16,d:12.4,t:V(0,1.9,.6)};const calmo=matchMedia('(prefers-reduced-motion:reduce)');
const lim=()=>{G.e=Math.max(-.35,Math.min(1.5,G.e));G.d=Math.max(1.6,Math.min(22,G.d));sujo=true};
const fator=()=>cam.aspect<1?Math.min(1.5,1/cam.aspect**.75):1;
const ir=k=>{const v=VISTAS[k];G.a=v.a+Math.round((C.a-v.a)/6.28319)*6.28319;G.e=v.e;G.d=v.d*(k=='Geral'||k=='De cima'?fator():Math.min(1.2,fator()));G.t.set(...v.t);lim();$('#nota').textContent=v.n;document.querySelectorAll('#vistas button').forEach(b=>b.setAttribute('aria-pressed',b.dataset.v==k))};
const pos=()=>{cam.position.set(C.t.x+Math.sin(C.a)*Math.cos(C.e)*C.d,Math.max(.25,C.t.y+Math.sin(C.e)*C.d),C.t.z+Math.cos(C.a)*Math.cos(C.e)*C.d);cam.lookAt(C.t);const alto=C.e<.5;const L=telhadoOn&&alto?0:1;if(L!==camada){camada=L;fixo.forEach(o=>o.layers.set(L))}pD.visible=cam.position.x<6.8;pE.visible=cam.position.x>-6.8;pF.visible=cam.position.z>-4.2};
sol.shadow.camera.layers.enable(1);
const dedos=new Map();let dist=0;
cv.addEventListener('pointerdown',e=>{cv.setPointerCapture(e.pointerId);dedos.set(e.pointerId,[e.clientX,e.clientY]);dist=0});
cv.addEventListener('pointermove',e=>{const p=dedos.get(e.pointerId);if(!p)return;const dx=e.clientX-p[0],dy=e.clientY-p[1];dedos.set(e.pointerId,[e.clientX,e.clientY]);if(dedos.size==1){G.a-=dx*.006;G.e+=dy*.005}else{const[a,b]=[...dedos.values()],d=Math.hypot(a[0]-b[0],a[1]-b[1]);if(dist)G.d*=dist/d;dist=d;const k=G.d*.0007;G.t.x-=dx*k*Math.cos(G.a);G.t.z+=dx*k*Math.sin(G.a);G.t.y=Math.max(.2,Math.min(3.2,G.t.y+dy*k));G.t.x=Math.max(-5,Math.min(5,G.t.x));G.t.z=Math.max(-4,Math.min(4,G.t.z))}lim()});
for(const n of['pointerup','pointercancel'])cv.addEventListener(n,e=>{dedos.delete(e.pointerId);dist=0});
cv.addEventListener('wheel',e=>{e.preventDefault();G.d*=Math.exp(e.deltaY*.001);lim()},{passive:false});
cv.addEventListener('keydown',e=>{const k={ArrowLeft:['a',-.12],ArrowRight:['a',.12],ArrowUp:['e',.08],ArrowDown:['e',-.08],'+':['d',-.6],'=':['d',-.6],'-':['d',.6]}[e.key];if(k){e.preventDefault();G[k[0]]+=k[1];lim()}});
$('#vistas').addEventListener('click',e=>{const b=e.target.closest('button');if(b)ir(b.dataset.v)});
$('#luz').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;document.querySelectorAll('#luz button').forEach(x=>x.setAttribute('aria-pressed',x==b));luz(b.dataset.l)});
$('#telha').addEventListener('click',e=>{telhadoOn=!telhadoOn;e.currentTarget.setAttribute('aria-pressed',telhadoOn);sujo=true});
$('#cheia').addEventListener('click',e=>{cheia.visible=!cheia.visible;e.currentTarget.setAttribute('aria-pressed',cheia.visible);if(cheia.visible){ir('Geral');G.d+=2.2;G.e=.14;lim()}$('#nota').textContent=cheia.visible?'Casa cheia: mais 4 mesas e 16 cadeiras dobráveis na frente, sob um varal de luzes. O total sobe de 40 para 56 lugares.':VISTAS.Geral.n;R.shadowMap.needsUpdate=true;sujo=true});
const tam=()=>{const w=palco.clientWidth,h=palco.clientHeight;R.setPixelRatio(Math.min(devicePixelRatio,1.75));R.setSize(w,h,false);cam.aspect=w/h;cam.updateProjectionMatrix();sujo=true};
const ro=new ResizeObserver(tam);ro.observe(palco);tam();luz('tarde');ir('Geral');C.d=G.d;
let visivel=true,ult=0;const io=new IntersectionObserver(e=>{visivel=e[0].isIntersecting});io.observe(palco);
const quadro=t=>{const k=calmo.matches?1:.14;let mov=Math.abs(G.a-C.a)+Math.abs(G.e-C.e)+Math.abs(G.d-C.d)+G.t.distanceTo(C.t)>.002;for(const q of'aed')C[q]+=(G[q]-C[q])*k;C.t.lerp(G.t,k);pos();if(!calmo.matches){chamas.forEach((o,i)=>{o.scale.y=.75+.4*Math.sin(t*.009+i*2.1)*Math.sin(t*.0053+i);o.rotation.z=Math.sin(t*.006+i)*.15});lf.intensity=lf.userData.i*forca*(.88+.12*Math.sin(t*.011)*Math.sin(t*.0047))}if(mov||sujo||!calmo.matches){R.render(S,cam);sujo=false}};
const laco=t=>{requestAnimationFrame(laco);if(!visivel||window.__pare||t-ult<30)return;ult=t;quadro(t)};requestAnimationFrame(laco);
window.__foto=(v,l)=>{window.__pare=1;if(l)luz(l);ir(v);Object.assign(C,{a:G.a,e:G.e,d:G.d});C.t.copy(G.t);quadro(500);return cv.toDataURL('image/jpeg',.9)};
$('#aviso').remove();
}}
</script></body></html>

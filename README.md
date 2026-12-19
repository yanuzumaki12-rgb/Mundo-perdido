# Mundo-perdido
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<meta name="theme-color" content="#101820">
<title>MUNDO PERDIDO — Protótipo v0.3</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#101820;color:#fff;font-family:system-ui,Arial;touch-action:none}
#game{display:block;width:100vw;height:100vh;background:#203b31}
#hud{position:fixed;inset:10px 10px auto;display:flex;justify-content:space-between;gap:8px;pointer-events:none}
.panel{background:#101820c9;border:1px solid #ffffff2b;border-radius:12px;padding:8px 11px;font-size:12px;box-shadow:0 3px 12px #0005}
#bars{min-width:145px} .bar{height:8px;background:#ffffff30;border-radius:9px;margin:4px 0 6px;overflow:hidden}.fill{height:100%;width:100%;border-radius:9px}#hp{background:#e75a57}#stam{background:#e6c65b}
#hint{position:fixed;top:92px;left:50%;transform:translateX(-50%);max-width:80vw;text-align:center;background:#101820c9;border-radius:10px;padding:7px 10px;font-size:12px;pointer-events:none}
#joystick{position:fixed;left:20px;bottom:22px;width:122px;height:122px;border-radius:50%;background:#ffffff20;border:2px solid #ffffff55;touch-action:none}
#stick{position:absolute;width:48px;height:48px;border-radius:50%;background:#d9e6e0aa;border:2px solid #fff9;left:35px;top:35px}
#buttons{position:fixed;right:14px;bottom:18px;display:grid;grid-template-columns:repeat(2,62px);gap:9px}
button{width:62px;height:62px;border-radius:50%;border:1px solid #ffffff80;background:#142b30df;color:white;font-weight:700;font-size:11px;touch-action:none;box-shadow:0 4px 10px #0005}
button:active{background:#39715d}#topbuttons{position:fixed;right:10px;top:75px;display:flex;gap:7px}#topbuttons button{width:auto;height:35px;border-radius:9px;padding:0 10px;font-size:11px}
#toast{position:fixed;left:50%;bottom:155px;transform:translateX(-50%);background:#0c1515e8;padding:9px 14px;border-radius:10px;font-size:13px;opacity:0;transition:opacity .2s;pointer-events:none;white-space:nowrap}
#inventory{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);width:min(88vw,340px);background:#172522f5;border:1px solid #a6c3b4;border-radius:16px;padding:16px;display:none;box-shadow:0 10px 40px #0009}
#inventory h3{margin:0 0 10px}#inventory p{font-size:13px;line-height:1.5}#inventory button{width:100%;height:40px;border-radius:9px;margin-top:8px}
#footer{position:fixed;bottom:5px;left:50%;transform:translateX(-50%);font-size:10px;color:#ffffff9a;pointer-events:none}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud">
 <div class="panel" id="bars"><b>⚔ MUNDO PERDIDO</b><div>Vida</div><div class="bar"><div class="fill" id="hp"></div></div><div>Energia</div><div class="bar"><div class="fill" id="stam"></div></div></div>
 <div class="panel" id="stats">Dia 1 · 08:00<br>Madeira: <b id="wood">0</b> · Pedra: <b id="stone">0</b><br><span id="coords">Explorando</span></div>
</div>
<div id="hint">Explore a ilha, colete recursos e cuidado com as criaturas!</div>
<div id="topbuttons"><button id="camera">CÂMERA: 3ª</button><button id="bag">MOCHILA</button></div>
<div id="joystick"><div id="stick"></div></div>
<div id="buttons"><button id="jump">PULAR</button><button id="attack">ATACAR</button><button id="collect">COLETAR</button><button id="craft">CRIAR</button></div>
<div id="toast"></div>
<div id="inventory"><h3>🎒 Mochila</h3><p id="invtext"></p><p><b>Receita:</b> 3 madeiras + 2 pedras = 1 espada simples (aumenta o alcance do ataque).</p><button id="make">CRIAR ESPADA</button><button id="close">FECHAR</button></div>
<div id="footer">Protótipo mobile v0.3 · Mundo Perdido</div>
<script>
(()=> {
const c=document.getElementById('game'),ctx=c.getContext('2d');let W=0,H=0,dpr=1;
function resize(){dpr=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;c.width=W*dpr;c.height=H*dpr;c.style.width=W+'px';c.style.height=H+'px';ctx.setTransform(dpr,0,0,dpr,0,0)}addEventListener('resize',resize);resize();
const player={x:0,y:0,z:0,hp:100,energy:100,wood:0,stone:0,sword:false,face:0};
let cam3=true,world=[],mobs=[],particles=[],day=0,toastTimer=0,inv=false,walk=0;
let seed=7341;function rnd(){seed=(seed*1664525+1013904223)>>>0;return seed/4294967296}
for(let i=0;i<95;i++){let x=(rnd()-.5)*1500,y=(rnd()-.5)*1500;world.push({x,y,type:rnd()<.56?'tree':'rock',s:.7+rnd()*.8})}
for(let i=0;i<7;i++)mobs.push({x:(rnd()-.5)*650,y:(rnd()-.5)*650,hp:45,alive:true,phase:rnd()*6})
let joy={x:0,y:0,active:false},keys={};let last=performance.now(),time=0;
function msg(t){let el=document.getElementById('toast');el.textContent=t;el.style.opacity=1;clearTimeout(toastTimer);toastTimer=setTimeout(()=>el.style.opacity=0,1500)}
function project(x,y,z=0){let dx=x-player.x,dy=y-player.y;let scale=cam3?Math.max(.35,1.2-dy/1800):.72;return {x:W/2+dx*scale,y:H*.52+(dy*.48-z)*scale,scale}}
function ellipse(x,y,rx,ry,col){ctx.fillStyle=col;ctx.beginPath();ctx.ellipse(x,y,rx,ry,0,0,Math.PI*2);ctx.fill()}
function drawTree(o){let p=project(o.x,o.y);let s=25*o.s*p.scale;ellipse(p.x,p.y+7*s,.8*s,.22*s,'#10251c88');ctx.fillStyle='#6b4328';ctx.fillRect(p.x-4*p.scale,p.y-30*p.scale,8*p.scale,32*p.scale);ctx.fillStyle='#286b46';ctx.beginPath();ctx.arc(p.x,p.y-32*p.scale,20*p.scale,0,7);ctx.fill();ctx.fillStyle='#3b8955';ctx.beginPath();ctx.arc(p.x-9*p.scale,p.y-42*p.scale,12*p.scale,0,7);ctx.fill()}
function drawRock(o){let p=project(o.x,o.y);let s=17*o.s*p.scale;ellipse(p.x,p.y,s,s*.55,'#777f80');ctx.fillStyle='#a6b0ad';ctx.beginPath();ctx.moveTo(p.x-s,p.y);ctx.lineTo(p.x-s*.4,p.y-s*.9);ctx.lineTo(p.x+s*.55,p.y-s*.7);ctx.lineTo(p.x+s,p.y);ctx.closePath();ctx.fill()}
function drawMob(m){if(!m.alive)return;let p=project(m.x,m.y);let s=15*p.scale;ellipse(p.x,p.y+7*s,1.2*s,.35*s,'#10251c99');ctx.fillStyle='#9a5945';ctx.beginPath();ctx.arc(p.x,p.y-8*s,s,0,7);ctx.fill();ctx.fillStyle='#e9d9a2';ctx.fillRect(p.x-6*s,p.y-11*s,3*s,3*s);ctx.fillRect(p.x+3*s,p.y-11*s,3*s,3*s);ctx.fillStyle='#e75a57';ctx.fillRect(p.x-13*s,p.y-27*s,26*s*p.hp/45,3*p.scale)}
function drawPlayer(){let p=project(player.x,player.y);let s=Math.min(1.3,Math.max(.8,p.scale));ellipse(p.x,p.y+14*s,14*s,6*s,'#0a171388');ctx.fillStyle='#293f69';ctx.fillRect(p.x-9*s,p.y-20*s,18*s,29*s);ctx.fillStyle='#d7a77d';ctx.beginPath();ctx.arc(p.x,p.y-27*s,9*s,0,7);ctx.fill();ctx.fillStyle='#6a3829';ctx.fillRect(p.x-9*s,p.y-35*s,18*s,5*s);ctx.fillStyle='#d6dce5';ctx.fillRect(p.x-3*s,p.y-3*s,6*s,8*s);if(player.sword){ctx.strokeStyle='#d9e4e5';ctx.lineWidth=3*s;ctx.beginPath();ctx.moveTo(p.x+10*s,p.y-12*s);ctx.lineTo(p.x+25*s,p.y-30*s);ctx.stroke()}}
function render(){ctx.clearRect(0,0,W,H);let sky=ctx.createLinearGradient(0,0,0,H);sky.addColorStop(0,'#7bb5c0');sky.addColorStop(.58,'#b2c98b');sky.addColorStop(.59,'#507d4b');sky.addColorStop(1,'#244a37');ctx.fillStyle=sky;ctx.fillRect(0,0,W,H);ctx.fillStyle='#f3d98a';ctx.beginPath();ctx.arc(W*.78,H*.18,27,0,7);ctx.fill();
ctx.strokeStyle='#ffffff12';for(let i=0;i<9;i++){let yy=H*.6+i*36;ctx.beginPath();ctx.moveTo(0,yy);ctx.lineTo(W,yy);ctx.stroke()}
let objects=[...world.filter(o=>Math.abs(o.x-player.x)<850&&Math.abs(o.y-player.y)<950),...mobs.filter(m=>m.alive)].sort((a,b)=>a.y-b.y);for(let o of objects){if(o.type==='tree')drawTree(o);else if(o.type==='rock')drawRock(o);else drawMob(o)}drawPlayer();
ctx.fillStyle='#fff';ctx.font='12px system-ui';ctx.textAlign='center';ctx.fillText(cam3?'Câmera em terceira pessoa':'Câmera em primeira pessoa',W/2,H-150);
}
function update(dt){time+=dt;walk+=dt*(Math.abs(joy.x)+Math.abs(joy.y));let speed=170*(player.energy>0?1:.55);let vx=joy.x,vy=joy.y;if(keys.ArrowUp||keys.w)vy=-1;if(keys.ArrowDown||keys.s)vy=1;if(keys.ArrowLeft||keys.a)vx=-1;if(keys.ArrowRight||keys.d)vx=1;let len=Math.hypot(vx,vy);if(len>1){vx/=len;vy/=len}player.x+=vx*speed*dt;player.y+=vy*speed*dt;if(len>.1){player.energy=Math.max(0,player.energy-7*dt)}else player.energy=Math.min(100,player.energy+12*dt);
for(let m of mobs){if(!m.alive)continue;let dx=player.x-m.x,dy=player.y-m.y,d=Math.hypot(dx,dy);if(d<150){m.x+=dx/d*35*dt;m.y+=dy/d*35*dt}if(d<32&&Math.random()<dt*.5){player.hp=Math.max(0,player.hp-4)}}
document.getElementById('hp').style.width=player.hp+'%';document.getElementById('stam').style.width=player.energy+'%';document.getElementById('wood').textContent=player.wood;document.getElementById('stone').textContent=player.stone;document.getElementById('coords').textContent='Terreno desconhecido';document.getElementById('stats').innerHTML=`Dia ${1+Math.floor(time/180)} · ${String(8+Math.floor(time/12)%12).padStart(2,'0')}:00<br>Madeira: <b id="wood">${player.wood}</b> · Pedra: <b id="stone">${player.stone}</b><br>Explorando`;if(player.hp<=0){player.hp=100;player.x=0;player.y=0;msg('Você voltou ao acampamento!')}}
function loop(now){let dt=Math.min(.04,(now-last)/1000);last=now;update(dt);render();requestAnimationFrame(loop)}requestAnimationFrame(loop);
const joyEl=document.getElementById('joystick'),stick=document.getElementById('stick');function setJoy(e){let r=joyEl.getBoundingClientRect(),dx=e.clientX-(r.left+r.width/2),dy=e.clientY-(r.top+r.height/2),max=38,d=Math.hypot(dx,dy);if(d>max){dx=dx/d*max;dy=dy/d*max}joy.x=dx/max;joy.y=dy/max;stick.style.transform=`translate(${dx}px,${dy}px)`}joyEl.addEventListener('pointerdown',e=>{joy.active=true;joyEl.setPointerCapture(e.pointerId);setJoy(e)});joyEl.addEventListener('pointermove',e=>{if(joy.active)setJoy(e)});function resetJoy(){joy.active=false;joy.x=joy.y=0;stick.style.transform=''}joyEl.addEventListener('pointerup',resetJoy);joyEl.addEventListener('pointercancel',resetJoy);
function bind(id,fn){let el=document.getElementById(id);el.addEventListener('pointerdown',e=>{e.preventDefault();fn()})}
bind('jump',()=>{player.energy=Math.max(0,player.energy-5);msg('Pulo!')});
bind('attack',()=>{let hit=mobs.filter(m=>m.alive&&Math.hypot(m.x-player.x,m.y-player.y)<(player.sword?125:75)).sort((a,b)=>Math.hypot(a.x-player.x,a.y-player.y)-Math.hypot(b.x-player.x,b.y-player.y))[0];if(hit){hit.hp-=player.sword?30:18;if(hit.hp<=0){hit.alive=false;msg('Criatura derrotada!')}else msg('Você acertou a criatura!')}else msg('Nenhuma criatura por perto.')});
bind('collect',()=>{let o=world.filter(o=>Math.hypot(o.x-player.x,o.y-player.y)<65).sort((a,b)=>Math.hypot(a.x-player.x,a.y-player.y)-Math.hypot(b.x-player.x,b.y-player.y))[0];if(!o){msg('Chegue perto de uma árvore ou pedra.');return}if(o.type==='tree'){player.wood+=1;msg('+1 madeira')}else{player.stone+=1;msg('+1 pedra')}world.splice(world.indexOf(o),1)});
function showInv(){inv=true;document.getElementById('inventory').style.display='block';document.getElementById('invtext').textContent=`Madeira: ${player.wood} | Pedra: ${player.stone} | Espada: ${player.sword?'sim':'não'}`}
bind('bag',showInv);bind('craft',showInv);bind('camera',()=>{cam3=!cam3;document.getElementById('camera').textContent='CÂMERA: '+(cam3?'3ª':'1ª')});bind('close',()=>{inv=false;document.getElementById('inventory').style.display='none'});bind('make',()=>{if(player.wood>=3&&player.stone>=2&&!player.sword){player.wood-=3;player.stone-=2;player.sword=true;msg('Espada criada!');showInv()}else msg(player.sword?'Você já tem uma espada.':'Faltam recursos!')});
addEventListener('keydown',e=>keys[e.key]=true);addEventListener('keyup',e=>keys[e.key]=false);
})();
</script>
</body>
</html>
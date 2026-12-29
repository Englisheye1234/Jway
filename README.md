# Jway_is_on_the_way
  [벽돌깨기.html](https://github.com/user-attachments/files/36949998/default.html)
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>벽돌깨기</title>
<meta name="claude:search" content="벽돌깨기(브레이크아웃) 게임. 마우스, 터치, 방향키로 막대를 움직여 공을 튕기고 벽돌을 모두 깨면 다음 단계로 넘어간다.">
<style>
:root{--bg:#e9eef6;--ink:#17213a;--board:#17213a;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d1322;--ink:#e9eef6;--board:#1b2540}}
:root[data-theme="dark"]{--bg:#0d1322;--ink:#e9eef6;--board:#1b2540}
body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,"Malgun Gothic",sans-serif;display:flex;flex-direction:column;align-items:center;padding:12px}
.bar{width:100%;max-width:420px;display:flex;justify-content:space-between;font-weight:700;margin-bottom:8px}
canvas{width:100%;max-width:420px;aspect-ratio:420/560;background:var(--board);border-radius:12px;touch-action:none}
p{font-size:14px;text-align:center}
</style>
</head>
<body>
<div class="bar"><span id="s"></span><span id="l"></span><span id="h"></span></div>
<canvas id="c" width="420" height="560" tabindex="0" aria-label="벽돌깨기 게임판"></canvas>
<p>마우스나 손가락, ← → 키로 움직여요. 누르거나 스페이스바를 치면 시작해요.</p>
<script>
const c=document.getElementById('c'),g=c.getContext('2d'),colors=['#ff6b6b','#ffa94d','#ffd43b','#69db7c','#4dabf7'];
let score,lives,level,bricks,px=210,b,run=false,msg,keys={};
function wall(){bricks=[];for(let r=0;r<5;r++)for(let i=0;i<7;i++)bricks.push({x:10+i*58,y:50+r*26,col:colors[r]})}
function serve(){run=false;b={x:px,y:520,vx:0,vy:0}}
function reset(){score=0;lives=3;level=1;msg='눌러서 시작';wall();serve();hud()}
function hud(){s.textContent='점수 '+score;l.textContent=level+'단계';h.textContent='목숨 '+lives}
const s=document.getElementById('s'),l=document.getElementById('l'),h=document.getElementById('h');
function start(){if(run)return;if(!lives)reset();const v=4.5+level*.6;b.vx=v*(Math.random()<.5?-.6:.6);b.vy=-v*.8;run=true;msg=''}
function move(e){const r=c.getBoundingClientRect();px=(e.clientX-r.left)*420/r.width}
c.addEventListener('pointermove',move);
c.addEventListener('pointerdown',e=>{move(e);start()});
addEventListener('keydown',e=>{if(['ArrowLeft','ArrowRight',' '].includes(e.key)){e.preventDefault();keys[e.key]=true;if(e.key===' ')start()}});
addEventListener('keyup',e=>keys[e.key]=false);
function step(){
 if(keys.ArrowLeft)px-=7;if(keys.ArrowRight)px+=7;
 px=Math.max(42,Math.min(378,px));
 if(!run){b.x=px;return}
 b.x+=b.vx;b.y+=b.vy;
 if(b.x<8){b.x=8;b.vx=Math.abs(b.vx)}
 if(b.x>412){b.x=412;b.vx=-Math.abs(b.vx)}
 if(b.y<8){b.y=8;b.vy=Math.abs(b.vy)}
 if(b.vy>0&&b.y>=522&&b.y<=540&&Math.abs(b.x-px)<50){
  const v=Math.hypot(b.vx,b.vy),a=Math.max(-1,Math.min(1,(b.x-px)/50))*1.1;
  b.vx=v*Math.sin(a);b.vy=-v*Math.cos(a)}
 const i=bricks.findIndex(k=>b.x>k.x-7&&b.x<k.x+59&&b.y>k.y-7&&b.y<k.y+27);
 if(i>=0){const k=bricks[i];if(b.x<k.x||b.x>k.x+52)b.vx=-b.vx;else b.vy=-b.vy;bricks.splice(i,1);score+=10;
  if(!bricks.length){level++;wall();serve();msg=level+'단계, 눌러서 시작'}hud()}
 if(b.y>570){lives--;hud();serve();msg=lives?'눌러서 다시':'게임 끝! 점수 '+score}
}
function draw(){
 g.clearRect(0,0,420,560);
 for(const k of bricks){g.fillStyle=k.col;g.fillRect(k.x,k.y,52,20)}
 g.fillStyle='#fff';g.fillRect(px-42,530,84,10);
 g.beginPath();g.arc(b.x,b.y,8,0,7);g.fill();
 g.font='700 22px system-ui';g.textAlign='center';g.fillText(msg,210,330)
}
let last=0,acc=0;
function loop(t){acc+=Math.min(100,t-last);last=t;while(acc>=16.67){step();acc-=16.67}draw();requestAnimationFrame(loop)}
reset();requestAnimationFrame(loop);
</script>
</body>
</html>

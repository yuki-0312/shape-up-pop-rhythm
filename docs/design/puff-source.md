# Puff の単体 HTML を組み立てる

[演出の確認方法](puff.md)

対象は [main の 2b13c0d](https://github.com/yuki-0312/shape-up-pop-rhythm/commit/2b13c0d460f53dc10763f3ec9f10f68b7a311b65)。Git と Python 3 を使い、リポジトリのルートで実行する。作業中の index.html は変更しない。配布版は依頼に添付された試作 HTML を元にしているため、本体の版によっては演出以外に差がある。

```bash
set -eu
work=$(mktemp -d)
git show 2b13c0d460f53dc10763f3ec9f10f68b7a311b65:index.html | sed 's/\r$//' > "$work/index.html"
sed -n '/^```diff$/,/^```$/p' docs/design/puff-source.md | sed '1d;$d' > "$work/puff.diff"
(cd "$work" && git apply --check puff.diff && git apply --whitespace=nowarn puff.diff)
python3 - "$work" <<'PY'
from pathlib import Path
import base64, sys
work = Path(sys.argv[1])
html = (work / 'index.html').read_text(encoding='utf-8')
for who in ('night','day'):
    token = '@@' + who + '-land@@'
    assert html.count(token) == 1
    image = Path('assets/design', who + '-land.png').read_bytes()
    html = html.replace(token,base64.b64encode(image).decode('ascii'))
out = work / 'ShapeUp-Puff.html'
out.write_bytes(html.encode('utf-8'))
print(out)
PY
```

```diff
--- a/index.html
+++ b/index.html
@@ -5,7 +5,7 @@
 <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
 <meta name="color-scheme" content="dark" />
 <link rel="icon" href="data:," />
-<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Spark</title>
+<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Puff</title>
 
 <style>
 *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
@@ -1398,50 +1398,177 @@
    changePose(fever?'fever':'idle');
    if($('partner').dataset.fx)$('partner').dataset.fx='';
  }
- castDance(t,beat,fever,mainAct,ctx,geo,pose,feverStart,false);
-}
-function castDance(t,beat,fever,chosen,g,geo,action,entry,demo){
- // Put the guest behind the lead. Both are drawn below the note layer.
- if(fever)actor(true,chosen==='day'?'night':'day','fever');
+ castDance(t,beat,mainAct,ctx,geo,pose,feverFxAt,feverVisualUntilBeat,false);
+}
+
+// The dancers, the landing and even the last flecks of smoke use the song clock.
+// Only the preview supplies a synthetic start/end. No gameplay state is written.
+const landingFrames={};
+for(const [who,url] of Object.entries({
+ night:'data:image/png;base64,@@night-land@@',
+ day:'data:image/png;base64,@@day-land@@'
+})){
+ const im=new Image();im.src=url;landingFrames[who]=im;
+}
+function castDance(t,beat,chosen,g,geo,action,entry,end,demo){
+ const ease=x=>{x=clamp01(x);return x*x*(3-2*x)};
+ const hump=x=>Math.sin(Math.PI*clamp01(x));
+ function track(b){
+  const p=Math.floor(b/4),s=clamp01((b-4*p-1.55)/1.95);
+  return .5-.5*(p%2?-1:1)*Math.cos(Math.PI*s);
+ }
+ const b=reducedMotion?0:Math.max(0,beat),phrase=Math.floor(b/4),phase=b-4*phrase;
+ const start=beat-(t-entry)/BEAT;
+ // A slightly early/late triggering tap still gives an exact exit on the last beat.
+ const finish=demo?end:Math.min(end,beatNowOf(SONG_LEN));
+ const q=finish>0&&t>=entry&&finish>start?8*(beat-start)/(finish-start):-1;
+ const on=q>=0&&q<8,visible=q>=0&&q<8.95;
+ const size0=demo?246:Math.min(.46*geo.w,geo.h*(geo.w>geo.h?.24:.211));
+ const span=Math.min(geo.w*.57,geo.h*.58),ground=geo.h*.357;
+ const duet=visible?ease(q/.63)*(1-ease((q-7.94)/.98)):0;
+ const home=reducedMotion||track(Math.max(0,end-8))<.5?0:1;
+ const swap=reducedMotion?0:ease((q-2.65)/1.78)-ease((q-5.06)/1.78);
+ const pair=home?1-swap:swap;
+ const lead=track(b)*(1-duet)+pair*duet;
+ const other=chosen==='day'?'night':'day';
+ const guestSize=size0*.742*.94;
+ const guestX=geo.w*.5+span*(.5-pair);
+ const tint=other==='day'?'#86ffe3':'#d3abff';
+ if(visible){
+  if(reducedMotion){
+   g.save();g.globalAlpha*=ease(q/.55)*(1-ease((q-7.45)/.55));
+   if(on)actor(true,other,'fever');
+   g.restore();
+  }else{
+   if(q<1.8)plop();
+   else if(q<7.96)actor(true,other,'fever');
+   if(q>=7.48)poof();
+  }
+ }
  actor(false,chosen,action);
+
+ // Local units are fractions of the guest's standing height.
+ function cloud(x,y,r){
+  if(r<.003)return;
+  g.save();g.translate(x,y);g.scale(r,r);
+  g.beginPath();g.moveTo(-.72,.44);
+  g.bezierCurveTo(-1.32,.34,-1.09,-.46,-.59,-.44);
+  g.bezierCurveTo(-.45,-1.04,.42,-1.01,.53,-.49);
+  g.bezierCurveTo(1.18,-.56,1.3,.38,.71,.48);
+  g.bezierCurveTo(.42,.9,-.48,.92,-.72,.44);
+  g.closePath();g.strokeStyle='#422051';g.lineWidth=.14;g.stroke();
+  g.fillStyle=tint;g.fill();
+  oval(g,-.02,-.21,.5,.51,'#fffaff');
+  oval(g,-.51,-.04,.43,.34,'#fffaff');
+  oval(g,.48,-.06,.44,.35,'#fffaff');
+  oval(g,0,.1,.57,.36,'#fffaff');g.restore();
+ }
+ function starAt(x,y,r,a){
+  if(r<.002)return;
+  g.save();g.translate(x,y);g.rotate(a);g.beginPath();
+  for(let i=0;i<10;i++){
+   const k=i*Math.PI/5,d=i%2?r*.52:r;
+   g.lineTo(Math.sin(k)*d,-Math.cos(k)*d);
+  }
+  g.closePath();g.lineJoin='round';g.lineWidth=r*.32;g.strokeStyle='#983654';g.stroke();
+  g.fillStyle='#ffdb54';g.fill();g.lineWidth=r*.13;g.strokeStyle='#fffada';g.stroke();g.restore();
+ }
+ function plop(){
+  const pic=landingFrames[other];
+  if(!pic.naturalWidth){actor(true,other,'fever');return}
+  const f=clamp01(q/.82),d=q-.82,hit=hump(d/.26),recoil=hump((d-.22)/.34);
+  const ready=hump((q-1.48)/.34),lift=1-f*f;
+  const air=.06*recoil+(demo?.92:Math.min(.92,geo.h*.228/guestSize-.8))*lift;
+  const face=home?1:-1;
+  const h=.816+.07*lift-.113*hit+.046*recoil-.09*ready;
+  const w=.816*pic.naturalWidth/pic.naturalHeight*(1+.13*hit+.08*ready);
+  g.save();g.translate(guestX,ground);g.scale(guestSize*face,guestSize);
+  oval(g,0,0,.08+.14*f,.025,'#ff81bb66');
+  g.save();
+  g.globalAlpha*=ease(q/.37);
+  g.translate(-.06*lift,-air);g.rotate(.22*lift-.052*recoil);
+  if(d<0){
+   g.lineWidth=.022;g.lineCap='round';g.strokeStyle=tint;
+   for(const i of [-1,1]){
+    g.beginPath();g.moveTo(i*.33,-.53);g.lineTo(i*.33,-.84-.12*i);g.stroke();
+    shine(g,i*.4,-.65+.13*i,.056,'#fff9ad');
+   }
+  }
+  g.drawImage(pic,-w/2,-h,w,h);g.restore();
+  if(d>=0){
+   const u=clamp01(d/.85),v=1-(1-u)**3;
+   for(const i of [-1,1]){
+    cloud(i*(.14+.29*v),-.07-.093*hump(u),.148*hump(Math.sqrt(u)));
+    cloud(i*(.23+.29*v),-.035-.045*v,.068*hump(u));
+    starAt(i*(.18+.22*v),-.68-.23*hump(u),.084*hump(Math.sqrt(u)),i*(v*1.45-.55));
+   }
+  }
+  g.restore();
+ }
+ function poof(){
+  const u=clamp01((q-7.48)/1.46),bloom=ease(u/.33),drift=ease((u-.25)/.75);
+  g.save();g.translate(guestX,ground);g.scale(guestSize,guestSize);
+  g.globalAlpha*=1-ease((u-.69)/.31);
+  // Outline all lobes first so they read as one billowing cloud. They
+  // gradually separate, leaving a handful of stars in the negative space.
+  const cy=-.57-.12*drift;
+  const center=.405*bloom*(1-ease((u-.38)/.36));
+  const puffs=[];
+  for(let i=0;i<8;i++){
+   const a=i*Math.PI/4+.06,z=i%2?.92:1;
+   const r=(.254*bloom+.32*drift)*z;
+   puffs.push([r*Math.sin(a),cy+1.24*r*Math.cos(a),(.19+.026*(i%3))*bloom*(1-drift)]);
+  }
+  for(const [pad,color,dy] of [[1.1,'#501e52',.01],[1,tint,0],[.88,'#fff7ff',-.048]]){
+   for(const [x,y,k] of puffs)oval(g,x,y+dy*bloom*(1-drift),pad*k,k*pad,color);
+   oval(g,0,cy+dy*bloom,center*pad,center*1.1*pad,color);
+  }
+  for(const [x,y,k] of puffs)oval(g,x-k*.22,y-k*.67,k*.33,k*.17,'#ffffff');
+  const badge=hump((u-.18)/.53);
+  starAt(0,cy,.167*badge,1.7*u-.85);
+  for(let i=0;i<6;i++){
+   const a=i*Math.PI/3+.33,r=.27+.3*ease(u/.74);
+   const x=Math.sin(a)*r,y=cy+Math.cos(a)*r*.95;
+   const k=hump((u-.1)/.87);
+   if(i%2)starAt(x,y,.095*k,i+2*u);
+   else shine(g,x,y,.09*k,'#fffac1');
+  }
+  g.restore();
+ }
  function actor(guest,who,pose){
- // Each four-beat phrase starts with a hop, then a crossing and a landing.
- const b=reducedMotion?0:Math.max(0,beat),phrase=Math.floor(b/4),phase=b-4*phrase;
- const step=clamp01((phase-1.55)/1.95);
- const flight=(1-Math.cos(step*Math.PI))*.5;
- const leadSide=phrase%2===0?flight:1-flight;
- const side=guest?1-leadSide:leadSide;
- const arc=4*flight*(1-flight);
- const sway=Math.sin(Math.PI*b)*.012;
- 
- // Keep yaw continuous when fever begins or ends during a crossing.
- const yaw=540*side;
- const twirl=fever&&!reducedMotion&&entry>=0?(guest?-360:360)*clamp01((t-entry)/.64):0;
+ const side=guest?1-pair:lead;
+ const arc=4*side*(1-side);
+ const sway=Math.sin(Math.PI*b)*.012*(guest?ease((q-2)/.7)*(1-ease((q-6.8)/.5)):1);
+ const yaw=guest?360*side+180*home:540*side;
+ const twirl=guest||reducedMotion||!visible?0:360*ease(q/1.62);
  const dt=Math.max(0,t-reactAt),v=Math.min(1,dt/.35),jump=demo||guest?0:4*v*(1-v);
  const kick=pose==='perfect'?jump*6:pose==='great'?jump*3:pose==='miss'?-jump*2:0;
  const pulse=(1-Math.cos(2*Math.PI*b))*.5;
- const squash=Math.sin(Math.PI*clamp01((phase-3.5)/.43));
- // 疾走感: 拍ごとに跳ねて着地でつぶれる。フィーバー中はもっと大きく。
+ const squash=hump((phase-3.5)/.43);
  const land=reducedMotion?0:Math.pow((Math.cos(2*Math.PI*b)+1)*.5,6);
- const y=-arc*10-kick-pulse*(who==='day'?(fever?7:5):fever?6.5:3.2);
+ const y=-arc*10-kick-pulse*(who==='day'?(on?7:5):on?6.5:3.2);
  const x=pose==='miss'?Math.sin(v*Math.PI*5)*(1-v)*3:0;
  const lean=(guest?-1:1)*((phrase%2===0?1:-1)*arc*8+Math.sin(Math.PI*b)*1.8);
- const span=Math.min(geo.w*.57,geo.h*.58);
  const frame=casts[who].get(pose);
  if(!frame?.naturalWidth)return;
- const entryScale=guest&&!reducedMotion?clamp01((t-entry)/.24):1;
- const size=(demo?246:Math.min(.46*geo.w,geo.h*(geo.w>geo.h?.24:.211)))*(fever?.742:1)*(guest?.94:1)*entryScale;
+ const size=guest?guestSize:size0*(1-.258*duet);
  const mid=geo.w*.5+span*(side-.5+sway);
- const floor=geo.h*.357+(fever?size*arc*(guest?-.49:.22):0);
+ const floor=ground+size*arc*(guest?-.49:.22*duet);
  const turn=(yaw+twirl)*Math.PI/180;
  const scale=Math.max(.028,Math.abs(Math.cos(turn)));
  const shade=reducedMotion?.9:.92-arc*.44-kick*.025;
+ const spring=guest&&!reducedMotion?hump((q-1.8)/.8):0;
+ const dip=guest&&!reducedMotion?hump((q-6.99)/.36):0;
+ const bye=guest&&!reducedMotion?hump((q-7.32)/.86):0;
+ const vanish=guest&&!reducedMotion?ease((q-7.53)/.42):0;
  g.save();
+ g.globalAlpha*=1-vanish;
  oval(g,mid,floor,size*.2*shade,size*.024,'#ff64b238');
  oval(g,mid,floor,size*.135*shade,size*.012,'#ffd5f04d');
- g.translate(mid+(reducedMotion?0:size*x/100),floor+(reducedMotion?0:size*y/100));
- g.rotate(lean*Math.PI/180);
- g.scale((Math.cos(turn)<0?-1:1)*(1+squash*.07+land*(fever?.075:.045)),1-squash*.09-land*(fever?.085:.05));
+ g.translate(mid+(reducedMotion?0:size*x/100),floor+(reducedMotion?0:size*(y/100-.184*spring-.137*bye-.55*vanish)));
+ g.rotate(lean*Math.PI/180+.12*(home?1:-1)*(spring-bye));
+ g.scale(1-vanish,1-vanish);
+ g.scale((Math.cos(turn)<0?-1:1)*(1+squash*.07+land*(on?.075:.045)+.09*dip),1-squash*.09-land*(on?.085:.05)-.13*dip);
  // Project the rotating card into the same canvas as the notes.
  // Image strips sample a single rigid plane with depth-dependent scale.
  const tilt=Math.sin(turn)*.115;
@@ -1454,7 +1581,7 @@
   if(size>0)g.drawImage(frame,base*j/segments,0,base/segments,frame.naturalHeight,x1,-size*.5*(1+z),x2-x1+.34,size*z);
  }
  g.restore();
- if((pose==='perfect'||pose==='fever')&&scale>.46){
+ if((pose==='perfect'||pose==='fever')&&scale>.46&&!vanish){
   const glow=size*(.029+.015*pulse);
   shine(g,mid-size*.36,floor-size*.59,glow,'#ffea87');
   shine(g,mid+size*.35,floor-size*.8,glow*.8,'#ffbdde');
@@ -1497,7 +1624,9 @@
   if(!modal.open||mode!=='fever')return;
   const t=(ts-since)/1000;
   pen.clearRect(0,0,720,382);
-  castDance(t,t/BEAT,true,draft,pen,{w:720,h:980},'fever',0,true);
+  const beat=t/BEAT,start=10*Math.floor(beat/10)+.7;
+  const dancing=beat>=start&&beat<start+8;
+  castDance(t,beat,draft,pen,{w:720,h:980},dancing?'fever':'idle',start*BEAT,start+8,true);
   raf=requestAnimationFrame(demo);
  }
  function repaint(){
@@ -2097,7 +2226,7 @@
  '♪ タップで音ズレを測る':'♪ Calibrate by tapping','もう一度':'Try again','補正を使う':'Apply offset',
  '音に合わせて8回タップ':'Tap in time with 8 clicks','音に合わせてもう一度試そう':'Try again with a steady beat',
  'おすすめの補正':'Suggested offset','▶ 音を出す':'▶ Listen','音を出して8回タップ':'Enable sound & tap 8 times',
- 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Spark':'SHAPE UP! Pop ☆ Rhythm | Spark',
+ 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Puff':'SHAPE UP! Pop ☆ Rhythm | Puff',
  'SHAPE UP! ぽっぷ☆リズム':'SHAPE UP! Pop ☆ Rhythm',
  'ぽっぷ':'POP','♪ ぽっぷ☆':'♪ POP ☆ ','リズム':'RHYTHM',
  '形がリングの中央に来たらタップ、長押し、横スライド、上フリック':'Tap, hold, slide or flick as the note reaches the center.',
```

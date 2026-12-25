# Splash の単体 HTML を作る

[衣装と操作](splash.md)

確認時の [main](https://github.com/yuki-0312/shape-up-pop-rhythm/commit/3ca49c32cf28e32dcf38c4dacfe9d36154b7a91b) の index.html は Spark。今回の差分の土台は添付された「SHAPE UP! ぽっぷ☆リズム.html」（Puff 表記、4曲・16拍の FEVER）。main へ統合するときは土台の違いに注意。音源や譜面は差分に含めていない。

以下の Bash をリポジトリのルートで実行する。BASE に添付 HTML のパスを指定する。既存の index.html と入力ファイルは変更しない。

```bash
set -eu
: "${BASE:?添付HTMLのパスをBASEに指定してください}"
work=$(mktemp -d)
sed 's/\r$//' "$BASE" > "$work/index.html"
sed -n '/^```diff$/,/^```$/p' docs/design/splash-source.md | sed '1d;$d' > "$work/swim.diff"
(cd "$work" && git apply --check swim.diff && git apply --whitespace=nowarn swim.diff)
python3 - "$work" <<'PY'
from pathlib import Path
import base64,sys,re,hashlib
w=Path(sys.argv[1])
s=(w/'index.html').read_text(encoding='utf-8')
def embed(m):
    png=Path('assets/design/splash',m[1]+'.png')
    return base64.b64encode(png.read_bytes()).decode('ascii')
s,n=re.subn(r'@@((?:night|day|pair)-[a-z]+)@@',embed,s)
assert n==17
out=w/'ShapeUp-Splash.html'
out.write_bytes(s.encode('utf-8'))
print(out,hashlib.sha256(out.read_bytes()).hexdigest())
PY
```

配布版の SHA-256 は `e54c242c91aba94260dcc69d59336cca41910ddcaff1b226a97224fc359160d6`。

```diff
--- a/index.html
+++ b/index.html
@@ -6,5 +6,5 @@
 <meta name="color-scheme" content="dark" />
 <link rel="icon" href="data:," />
-<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Puff</title>
+<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Splash</title>
 
 <style>
@@ -1054,4 +1054,61 @@
 #resultOverlay.duet .shape-stats{background:#1b0f31a8;border-radius:12px}
 #resultOverlay #resultFx{mask-image:linear-gradient(to right,#000 1%,#0006 24%,#0002 50%,#0006 76%,#000 99%)}
+/* Dressing room */
+#cast h2{margin-bottom:10px}
+#cast .demoModes{margin:8px 0 12px}
+#cast #lineup{margin:0 0 9px}
+#wardrobe{display:flex;align-items:center;gap:7px;margin:0 0 14px}
+#wardrobe strong{font-size:13px;padding:0 3px;letter-spacing:.04em;color:#ffdeef}
+#wardrobe button{flex:1;position:relative;display:flex;align-items:center;justify-content:center;gap:7px;min-height:46px;border-radius:15px;font-size:15px;color:#eadaff;background:#210e37;border:1px solid #855aa9;transition:background .15s}
+#wardrobe svg{width:26px;height:26px;stroke:#fff3fa;stroke-linejoin:round;stroke-linecap:round;stroke-width:1.4;fill:#aa72db}
+#cast[data-draft=day] #wardrobe svg{fill:#ff6f98}
+#wardrobe [data-look=swim] svg{fill:#b673e5}
+#cast[data-draft=day] [data-look=swim] svg{fill:#26c3bb}
+#wardrobe button[aria-pressed=true]{background:linear-gradient(120deg,#692950,#3e174e);border:2px solid #ff85c4;color:white;box-shadow:inset 0 0 11px #ff589c35}
+#wardrobe [data-look=swim][aria-pressed=true]{background:linear-gradient(120deg,#164b68,#352453);border-color:var(--mint);box-shadow:inset 0 0 12px #6affe644}
+#cast[data-look=swim] #miniStage{
+ background:radial-gradient(circle at 14% 69%,#ffffff16 3%,#e3ffffaa 3.4%,transparent 3.9%),
+ radial-gradient(circle at 21% 59%,transparent 1.2%,#efffff99 1.5%,transparent 2%),
+ radial-gradient(circle at 85% 28%,#fefce814 2.3%,#fcfff499 2.7%,transparent 3.2%),
+ radial-gradient(ellipse 40% 6% at 50% 91%,#c4ffff85,transparent),
+ radial-gradient(ellipse 79% 25% at 24% 100%,#194685 66%,#78e5e8 68%,transparent 70%),
+ radial-gradient(ellipse 82% 37% at 85% 105%,#1873a0 70%,#96ffed 71%,transparent 73%),
+ linear-gradient(155deg,#231449,#564097 49%,#f975a4 83%,#ffcf93);
+ border-color:#6adeef99}
+#cast[data-look=swim] #cyclePose{color:#ffef9a;text-shadow:0 1px 3px #150027,1px 2px #3a1244}
+#cast #lineup b{font-size:clamp(15px,4.9vw,21px)}
+#cast #lineup i{top:1%;width:77%;left:-13%}
+#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).idle{--pic:var(--sw-idle)}
+#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).perfect{--pic:var(--sw-perfect)}
+#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).great{--pic:var(--sw-great)}
+#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).good{--pic:var(--sw-good)}
+#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).miss{--pic:var(--sw-miss)}
+#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).fever{--pic:var(--sw-fever)}
+@media(max-height:665px),(max-width:349px){
+ #cast{padding:11px}
+ #cast h2{font-size:17px;margin:2px 0 9px}
+ #cast .demoModes,#cast #lineup,#wardrobe{margin-bottom:8px}
+ #wardrobe{gap:5px}
+ #wardrobe strong{font-size:11px}
+ #wardrobe button{min-height:41px;font-size:13px;gap:4px}
+ #wardrobe svg{width:22px;height:22px}
+ #cast #lineup button{height:clamp(60px,11.7dvh,77px)}
+ #cast #pickAct{min-height:42px;font-size:16px}
+}
+@media(max-height:510px) and (min-width:540px){
+ #cast[open]{gap:8px 11px;grid-template-rows:auto 1fr auto auto}
+ #miniStage{grid-area:1/1/4/2;height:100%;min-height:140px}
+ #cast h2{grid-area:1/2;margin:2px 0 6px;font-size:16px}
+ #cast .demoModes{grid-area:4/1;margin:0}
+ #cast #lineup{margin:0;gap:6px}
+ #wardrobe{grid-area:3/2;margin:0}
+ #cast #pickAct{grid-area:4/2;margin:0}
+}
+#cast[data-draft=day] #wardrobe button[data-look=swim] svg{fill:#26c3bb}
+#showPose span{padding-inline:.65em;font-size:clamp(11px,min(1.8vh,3.65vw),16px)}
+@media(max-height:510px) and (min-width:540px){
+ #cast #lineup b{font-size:clamp(14px,2.55vw,19px)}
+ #cast #lineup button{padding-left:49%}
+}
 </style>
 </head>
@@ -1136,5 +1193,10 @@
   <button data-act="day"><i class="sprite sun idle"></i><b>あかり</b></button>
  </div>
- <button class="start-btn" id="pickAct">この子に決定！</button>
+ <div id="wardrobe" role="group" aria-label="衣装">
+  <strong>衣装</strong>
+  <button data-look="usual" aria-pressed="true"><svg aria-hidden="true" viewBox="0 0 32 32"><path d="M8 10Q7 2 16 2T24 10L30 15 27 25 23 24V29H9V24L5 25 2 15Z"/><path fill="#3e2049" d="M9 9Q16 3 23 9L16 14Z"/><path d="M14 14v5m4-5v4m-6 7 1-3h6l1 3" fill="none"/></svg><span>普段着</span></button>
+  <button data-look="swim" aria-pressed="false"><svg aria-hidden="true" viewBox="0 0 32 32"><path d="M8 3h4q4 10 8 0h4q-2 6 2 10L22 18 28 26Q16 31 4 26L10 18 6 13Q10 9 8 3Z"/><path d="M10 18Q16 20 22 18M7 24Q16 27 25 24" fill="none"/><path d="m16 10 1 2 2 .2-1.5 1.4.3 2-1.8-1-1.8 1 .3-2-1.5-1.4 2-.2Z" style="fill:#ffe368;stroke:#ffea8a;stroke-width:1"/></svg><span>水着</span></button>
+ </div>
+ <button class="start-btn" id="pickAct">これで決定！</button>
 </dialog>
 <dialog id="drill" class="panel panel-light" aria-label="親指の操作練習">
@@ -1195,5 +1257,5 @@
     <div id="cover" class="sprite idle"></div>
 
-    <button id="showPose" aria-label="キャラを選ぼう"><span><b>⇄</b> キャラ変更</span></button>
+    <button id="showPose" aria-label="キャラを選ぼう"><span><b>⇄</b> キャラ・衣装</span></button>
    </div>
    <div class="tips"><div class="mini"><div><canvas class="mascot-canvas" width="100" height="100" data-type="tap"></canvas>タップ</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="hold"></canvas>長押し</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="slide"></canvas>横スライド</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="star"></canvas>上フリック</div></div><div class="inputhint">白い輪のついた形が中央に着いたら、好きな場所で操作！
@@ -1401,5 +1463,5 @@
  const im=new Image();im.src=url;landingFrames[who]=im;
 }
-function castDance(t,beat,chosen,g,geo,action,entry,end,demo){
+function castDance(t,beat,chosen,g,geo,action,entry,end,demo,picks=looks){
  const ease=x=>{x=clamp01(x);return x*x*(3-2*x)};
  const hump=x=>Math.sin(Math.PI*clamp01(x));
@@ -1467,5 +1529,5 @@
  }
  function plop(){
-  const pic=landingFrames[other];
+  const pic=outfitFrame(picks,other,'land');
   if(!pic.naturalWidth){actor(true,other,'fever');return}
   const f=clamp01(q/.82),d=q-.82,hit=hump(d/.26),recoil=hump((d-.22)/.34);
@@ -1542,5 +1604,5 @@
  const x=pose==='miss'?Math.sin(v*Math.PI*5)*(1-v)*3:0;
  const lean=(guest?-1:1)*((phrase%2===0?1:-1)*arc*8+Math.sin(Math.PI*b)*1.8);
- const frame=casts[who].get(pose);
+ const frame=outfitFrame(picks,who,pose);
  if(!frame?.naturalWidth)return;
  const size=guest?guestSize:size0*(1-.258*duet);
@@ -1600,5 +1662,54 @@
 let mainAct='night';
 try{if(localStorage.getItem('shapeup.act')==='day')mainAct='day'}catch{}
-stage.dataset.act=mainAct;
+// Costumes are independent of the lead. Only the confirm button commits the draft.
+const looks={night:'usual',day:'usual'};
+try{
+ const saved=JSON.parse(localStorage.getItem('shapeup.outfits.v1'));
+ for(const who of ['night','day'])if(saved?.[who]==='swim')looks[who]='swim';
+}catch{}
+const swim={night:new Map(),day:new Map()};
+const swimArt={
+ 'day-fever':'data:image/png;base64,@@day-fever@@',
+ 'day-good':'data:image/png;base64,@@day-good@@',
+ 'day-great':'data:image/png;base64,@@day-great@@',
+ 'day-idle':'data:image/png;base64,@@day-idle@@',
+ 'day-land':'data:image/png;base64,@@day-land@@',
+ 'day-miss':'data:image/png;base64,@@day-miss@@',
+ 'day-perfect':'data:image/png;base64,@@day-perfect@@',
+ 'night-fever':'data:image/png;base64,@@night-fever@@',
+ 'night-good':'data:image/png;base64,@@night-good@@',
+ 'night-great':'data:image/png;base64,@@night-great@@',
+ 'night-idle':'data:image/png;base64,@@night-idle@@',
+ 'night-land':'data:image/png;base64,@@night-land@@',
+ 'night-miss':'data:image/png;base64,@@night-miss@@',
+ 'night-perfect':'data:image/png;base64,@@night-perfect@@',
+ 'pair-both':'data:image/png;base64,@@pair-both@@',
+ 'pair-day':'data:image/png;base64,@@pair-day@@',
+ 'pair-night':'data:image/png;base64,@@pair-night@@'
+};
+for(const who of ['night','day']){
+ for(const k of ['idle','perfect','great','good','miss','fever','land']){
+  const im=new Image();im.src=swimArt[who+'-'+k];swim[who].set(k,im);
+ }
+}
+function outfitFrame(picks,who,k){
+ const alt=picks[who]==='swim'&&swim[who].get(k);
+ return alt?.naturalWidth?alt:k==='land'?landingFrames[who]:casts[who].get(k);
+}
+const casualPair=getComputedStyle(stage).getPropertyValue('--duet');
+function dressPair(el,picks){
+ const a=picks.night==='swim',b=picks.day==='swim';
+ // Keep the original high-five for two everyday costumes.
+ if(a||b)el.style.setProperty('--duet','url('+swimArt['pair-'+(a&&b?'both':a?'night':'day')]+')');
+ else el.style.setProperty('--duet',casualPair);
+}
+function applyLooks(){
+ stage.dataset.act=mainAct;
+ stage.dataset.outfit=looks[mainAct];
+ for(const [k,im] of swim[mainAct]){
+  if(k!=='land')stage.style.setProperty('--sw-'+k,'url('+im.src+')');
+ }
+ dressPair(stage,looks);
+}
 function installCast(){
  const poses=['idle','perfect','great','good','miss','fever'];
@@ -1612,4 +1723,11 @@
   casts.day.set(kind,im);
  }
+ applyLooks();
+ const buttons=[...$('wardrobe').querySelectorAll('button')];
+ let trial={...looks};
+ function tryOn(el,who,k){
+  if(trial[who]==='swim')el.style.setProperty('--pic','url('+swim[who].get(k).src+')');
+  else el.style.removeProperty('--pic');
+ }
  let draft=mainAct,mode='solo',idx=0,raf=0,since=0;
  function demo(ts){
@@ -1619,9 +1737,15 @@
   const beat=t/BEAT,cycle=FEVER_BEATS+2,start=cycle*Math.floor(beat/cycle)+.7;
   const dancing=beat>=start&&beat<start+FEVER_BEATS;
-  castDance(t,beat,draft,pen,{w:720,h:980},dancing?'fever':'idle',start*BEAT,start+FEVER_BEATS,true);
+  castDance(t,beat,draft,pen,{w:720,h:980},dancing?'fever':'idle',start*BEAT,start+FEVER_BEATS,true,trial);
   raf=requestAnimationFrame(demo);
  }
  function repaint(){
   cancelAnimationFrame(raf);
+  modal.dataset.draft=draft;
+  modal.dataset.look=trial[draft];
+  for(const b of buttons)b.setAttribute('aria-pressed',String(b.dataset.look===trial[draft]));
+  for(const card of cards)tryOn(card.querySelector('i'),card.dataset.act,'idle');
+  tryOn(solo,draft,poses[idx]);
+  dressPair($('highArt'),trial);
   for(const b of cards)b.setAttribute('aria-pressed',String(b.dataset.act===draft));
   for(const b of modes)b.setAttribute('aria-pressed',String(b.dataset.show===mode));
@@ -1635,5 +1759,9 @@
  }
  $('showPose').onclick=()=>{
-  draft=mainAct;idx=0;mode='solo';modal.showModal();modal.scrollTop=0;repaint();switchSound('open')
+  trial={...looks};draft=mainAct;idx=0;mode='solo';modal.showModal();modal.scrollTop=0;repaint();switchSound('open')
+ };
+ for(const b of buttons)b.onclick=()=>{
+  trial[draft]=b.dataset.look;
+  repaint();
  };
  for(const b of modes)b.onclick=()=>{mode=b.dataset.show;repaint()};
@@ -1641,5 +1769,6 @@
  $('cyclePose').onclick=()=>{idx=(idx+1)%poses.length;repaint()};
  $('pickAct').onclick=()=>{
-  mainAct=draft;stage.dataset.act=mainAct;
+  mainAct=draft;Object.assign(looks,trial);applyLooks();
+  try{localStorage.setItem('shapeup.outfits.v1',JSON.stringify(looks))}catch{}
   try{localStorage.setItem('shapeup.act',mainAct)}catch{}
   $('cover').className='sprite idle';
@@ -2019,6 +2148,6 @@
  'どこでもタップ':'Tap anywhere','上へ1回フリック':'Flick up once','押したまま待つ':'Press and hold',
  '輪が満ちたら離す！':'Release when the ring fills!',
- 'キャラを選ぼう':'Choose a partner','キャラ変更':'Partner','閉じる':'Close','ポーズ':'Poses','演出プレビュー':'Preview',
- 'すみれ':'Violet','あかり':'Sunny','この子に決定！':'Select partner',
+ 'キャラを選ぼう':'Choose a partner','キャラ・衣装':'Dress up','衣装':'Outfit','普段着':'Casual','水着':'Swimwear','閉じる':'Close','ポーズ':'Poses','演出プレビュー':'Preview',
+ 'すみれ':'Violet','あかり':'Sunny','これで決定！':'Confirm',
  '最高のハイタッチ！':'High five!','次は一緒に決めよう！':'We’ll get it next time!','やったー！ 大勝利！':'We nailed it!',
  'リズムぴったり！':'Right on the beat!','いいね、もうひと踊り！':'One more dance!','おつかれ！ また遊ぼっ！':'Let’s play again!',
@@ -2026,5 +2155,5 @@
  '音に合わせて8回タップ':'Tap in time with 8 clicks','音に合わせてもう一度試そう':'Try again with a steady beat',
  'おすすめの補正':'Suggested offset','▶ 音を出す':'▶ Listen','音を出して8回タップ':'Enable sound & tap 8 times',
- 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Puff':'SHAPE UP! Pop ☆ Rhythm | Puff',
+ 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Splash':'SHAPE UP! Pop ☆ Rhythm | Splash',
  'SHAPE UP! ぽっぷ☆リズム':'SHAPE UP! Pop ☆ Rhythm',
  'ぽっぷ':'POP','♪ ぽっぷ☆':'♪ POP ☆ ','リズム':'RHYTHM',
```

# ShapeUp-Festa-Debug.html の組み立て

[遊び方とテスト方法](festa.md)

ベースは [Tide](tide-source.md) の単体 HTML。確認時の main のゲーム本体は Spark なので、直接この差分を当てず、リポジトリのルートで BASE に ShapeUp-Tide.html のパスを指定して実行する。入力と index.html は変更しない。

```bash
set -eu
: "${BASE:?ShapeUp-Tide.htmlのパスをBASEに指定してください}"
work=$(mktemp -d)
sed 's/\r$//' "$BASE" > "$work/index.html"
sed -n '/^```diff$/,/^```$/p' docs/design/festa-debug.md | sed '1d;$d' > "$work/swim.diff"
(cd "$work" && git apply --check swim.diff && git apply --whitespace=nowarn swim.diff)
python3 - "$work" <<'PY'
from pathlib import Path
import base64,sys,re,hashlib
w=Path(sys.argv[1])
s=(w/'index.html').read_text(encoding='utf-8')
def embed(m):
    png=Path('assets/design/fest',m[1]+'.png')
    return base64.b64encode(png.read_bytes()).decode('ascii')
s,n=re.subn(r'@@([a-z-]+)@@',embed,s)
assert n==22
out=w/'ShapeUp-Festa-Debug.html'
out.write_bytes(s.encode('utf-8'))
print(out,hashlib.sha256(out.read_bytes()).hexdigest())
PY
```

```diff
--- a/index.html
+++ b/index.html
@@ -7,3 +7,3 @@
 <link rel="icon" href="data:," />
-<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Tide</title>
+<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Festa-Debug</title>
 
@@ -1068,3 +1068,3 @@
 #wardrobe [data-look=swim][aria-pressed=true]{background:linear-gradient(120deg,#164b68,#352453);border-color:var(--mint);box-shadow:inset 0 0 12px #6affe644}
-#cast:is([data-look=swim],[data-look=bikini]) #miniStage{
+#cast:is([data-look=swim],[data-look=bikini],[data-look=fest]) #miniStage{
  background:radial-gradient(circle at 14% 69%,#ffffff16 3%,#e3ffffaa 3.4%,transparent 3.9%),
@@ -1077,11 +1077,11 @@
  border-color:#6adeef99}
-#cast:is([data-look=swim],[data-look=bikini]) #cyclePose{color:#ffef9a;text-shadow:0 1px 3px #150027,1px 2px #3a1244}
+#cast:is([data-look=swim],[data-look=bikini],[data-look=fest]) #cyclePose{color:#ffef9a;text-shadow:0 1px 3px #150027,1px 2px #3a1244}
 #cast #lineup b{font-size:clamp(15px,4.9vw,21px)}
 #cast #lineup i{top:1%;width:77%;left:-13%}
-#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).idle{--pic:var(--sw-idle)}
-#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).perfect{--pic:var(--sw-perfect)}
-#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).great{--pic:var(--sw-great)}
-#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).good{--pic:var(--sw-good)}
-#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).miss{--pic:var(--sw-miss)}
-#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).fever{--pic:var(--sw-fever)}
+#stage:is([data-outfit=swim],[data-outfit=bikini],[data-outfit=fest]) :is(#cover,#lastPose,#fxSinger).idle{--pic:var(--sw-idle)}
+#stage:is([data-outfit=swim],[data-outfit=bikini],[data-outfit=fest]) :is(#cover,#lastPose,#fxSinger).perfect{--pic:var(--sw-perfect)}
+#stage:is([data-outfit=swim],[data-outfit=bikini],[data-outfit=fest]) :is(#cover,#lastPose,#fxSinger).great{--pic:var(--sw-great)}
+#stage:is([data-outfit=swim],[data-outfit=bikini],[data-outfit=fest]) :is(#cover,#lastPose,#fxSinger).good{--pic:var(--sw-good)}
+#stage:is([data-outfit=swim],[data-outfit=bikini],[data-outfit=fest]) :is(#cover,#lastPose,#fxSinger).miss{--pic:var(--sw-miss)}
+#stage:is([data-outfit=swim],[data-outfit=bikini],[data-outfit=fest]) :is(#cover,#lastPose,#fxSinger).fever{--pic:var(--sw-fever)}
 @media(max-height:665px),(max-width:349px){
@@ -1123,2 +1123,73 @@
 }
+#cast #wardrobe #festLook{
+ grid-column:1/-1;display:flex;align-items:center;justify-content:space-between;
+ overflow:hidden;position:relative;border-radius:16px;isolation:isolate;
+ background:radial-gradient(ellipse at 12% 130%,#d873ff,transparent 58%),linear-gradient(105deg,#442984,#52204d 70%,#401943);
+ border:1.5px solid #f5b355;min-height:56px;gap:4px;padding:0 10px 0 0
+}
+#cast #wardrobe #festLook:before{content:"";position:absolute;inset:0;z-index:-1;background:radial-gradient(#ffffff1c 1px,transparent 1.2px) 0 0/9px 9px}
+#cast #wardrobe #festLook[aria-pressed=true]{border:2px solid #ffec8a;background:linear-gradient(117deg,#007682,#085070 44%,#692163 76%,#8a2d48);box-shadow:0 0 9px #ff99bd75}
+#festHeads{width:26%;height:100%;min-height:51px;position:relative}
+#festHeads i,#festCast i{background:var(--festN) center top/contain no-repeat;display:block}
+#festHeads i{position:absolute;top:4%;left:-18%;width:96%;aspect-ratio:1;transform:rotate(-8deg)}
+#festHeads i+i,#festCast i+i{background-image:var(--festD)}
+#festHeads i+i{left:25%;transform:rotate(9deg)}
+.locked #festHeads i,.locked #festCast i{filter:brightness(0) drop-shadow(0 0 2px #ffe2bf)}
+#festLook.locked #festHeads:after{content:'?';position:absolute;inset:30% 0 0;font:1000 21px/1.1 var(--num);color:#ffe788}
+.festCopy{flex:1;display:grid;gap:1px;text-align:left;white-space:normal}
+.festCopy b{color:#ffe689;font-size:clamp(13px,3.7vw,16px);letter-spacing:.03em}
+#festHint{color:white;font-size:clamp(10px,2.96vw,12px)}
+#festCount{border:1px solid #ffd983;padding:4px 7px;border-radius:18px;background:#1b0e2ec9;color:#ffe372;font:1000 13px/1.1 var(--num)}
+#cast[data-look=fest] #miniStage{background:radial-gradient(ellipse 60% 20% at 47% 100%,#aafff7,#0c7894 77%,transparent 80%),linear-gradient(#492681,#e1568d 58%,#ffd884 80%,#28c5ce 81%);border-color:#ffdf7e}
+#cast[data-look=fest] #cyclePose{text-shadow:1px 2px 2px #251149}
+.trackRow.festS .art{position:relative}
+.trackRow.festS .art:after{content:"S";font:italic 1000 11px/16px var(--num);color:#562143;text-align:center;position:absolute;right:0;bottom:0;background:#ffda55;box-shadow:0 0 0 1px #ffd;min-width:16px;border-radius:50%}
+dialog.festivalPopup{position:fixed;inset:0;margin:auto;max-height:93dvh;width:min(91vw,415px);padding:17px;border:2px solid #ffda79;border-radius:24px;color:#fff;text-align:center;background:radial-gradient(ellipse 83% 72% at 15% 0%,#653071,transparent),linear-gradient(155deg,#37164a,#170c2b);box-shadow:0 0 45px #fa438c44;overflow:auto}
+dialog.festivalPopup::backdrop{background:#120420df}
+.festivalPopup h2{margin:5px auto 12px;font-size:clamp(19px,5.5vw,26px);line-height:1.18;color:#fff;text-shadow:0 3px #982857}
+#festEyebrow{font:italic 1000 13px var(--num);letter-spacing:.17em;color:#ffde69}
+#festPhoto{position:relative;overflow:hidden;border-radius:15px;border:2px solid #fef0d4;background:radial-gradient(circle at 50% 90%,#fa86ba,#3c1766)}
+#festPrint{display:block;width:100%;max-height:48dvh;object-fit:contain}
+#festCast{height:min(22dvh,206px);display:flex;justify-content:center}
+#festCast i{height:100%;aspect-ratio:1;margin-inline:-6%}
+#festRule{margin:11px 0;font-size:14px;line-height:1.48;color:#ffefce;text-wrap:balance}
+#festList{margin-bottom:10px}
+#festList div{display:flex;align-items:center;gap:10px;padding:6px 4px;font-size:14px;text-align:left;border-bottom:1px solid #ffffff20}
+#festList b{min-width:26px;text-align:center;border-radius:50%;background:#503d63;color:#eddfff;font:italic 1000 15px/26px var(--num)}
+#festList b.earned{background:#ffdf69;color:#512541}
+#festConfirm{width:100%;min-height:45px;margin:2px auto 5px;font-size:17px}
+#festival[open] #festPhoto{animation:prizeBounce .45s cubic-bezier(.2,.94,.46,1.35) both}
+@keyframes prizeBounce{from{opacity:0;transform:scale(.7) rotate(-6deg)}to{opacity:1;transform:none}}
+@media(max-height:735px){
+ #cast #miniStage{height:clamp(115px,24dvh,190px)}
+ #cast #wardrobe{margin-bottom:9px}
+ #cast #wardrobe #festLook{min-height:49px}
+ #festHeads{min-height:45px}
+ #cast .demoModes{margin:6px 0}
+ #cast #lineup button{height:clamp(54px,10dvh,74px)}
+}
+@media(max-height:510px) and (min-width:540px){
+ #cast[open]{gap:5px 10px;padding:8px 11px}
+ #cast #miniStage{height:100%}
+ #cast #wardrobe,#cast .demoModes{margin:0}
+ #cast #wardrobe #festLook{min-height:46px}
+ #cast #lineup button{height:clamp(46px,16dvh,78px)}
+ #cast h2{margin:0 0 4px}
+ #cast #wardrobe button{min-height:37px}
+ #festHint{font-size:10px}
+ .festCopy b{font-size:13px}
+ #festHeads{min-height:42px}
+ dialog#festival[open]{width:min(94vw,720px);display:grid;grid-template-columns:1fr 1fr;gap:4px 12px;align-items:center;padding:12px}
+ #festPhoto{grid-area:1/1/6/2}
+ #festCast{height:49dvh}
+ #festList div{font-size:12px;padding:1px}
+ #festRule,#festList,#festival h2{margin:0}
+ #festival h2{font-size:18px}
+ #festRule{font-size:12px}
+}
+#testOpen{position:fixed;z-index:120;top:max(3px,env(safe-area-inset-top));left:50%;transform:translateX(-50%);color:white;border:1px solid white;border-radius:19px;background:#321c44;padding:6px 15px;font:900 12px var(--num);touch-action:manipulation}
+#testOpen.active{background:#ffe671;color:#231239}
+#testPanel button{display:block;width:100%;min-height:42px;border:1px solid #af8fbd;background:#382352;border-radius:12px;margin:6px 0;color:white;font-size:14px}
+#testPanel [data-test=all]{background:#4befce;color:#130e34}
+#testPanel [data-test=off]{color:#ffdf68}
 </style>
@@ -1189,2 +1260,20 @@
 </dialog>
+<dialog id="festival" class="festivalPopup" aria-labelledby="festivalTitle">
+ <div id="festEyebrow">SUMMER FES</div>
+ <h2 id="festivalTitle"></h2>
+ <div id="festPhoto"><img alt="" id="festPrint"><div id="festCast"><i></i><i></i></div></div>
+ <p id="festRule"></p>
+ <div id="festList"></div>
+ <button class="start-btn" id="festConfirm"></button>
+</dialog>
+<dialog class="festivalPopup" id="testPanel">
+ <h2>DEBUG</h2><p id="testStatus"></p>
+ <button data-test="all">全曲S・2人とも着替え</button>
+ <button data-test="unlock">解禁演出を見る</button>
+ <button data-test="card">フルコンボの一枚絵</button>
+ <button data-test="last">選曲中の1曲だけ未達成</button>
+ <button data-test="none">未解禁を試す</button>
+ <button data-test="off">デバッグOFF・元に戻す</button>
+ <button data-test="close">閉じる</button>
+</dialog>
 <dialog id="cast" aria-labelledby="castTitle">
@@ -1210,2 +1299,7 @@
   <button data-look="bikini" aria-pressed="false"><svg viewBox="0 0 32 32" aria-hidden="true"><path d="M8 3H5L3 13Q16 18 29 13L27 3H24Q16 13 8 3Z"/><path d="M4 19Q16 22 28 19L27 26L18 29L16 27L14 29L5 26Z"/><path d="M5 22Q16 25 27 22" fill="none"/><path d="M16 8L17 10L20 10L18 12L18 14L16 13L14 14L14 12L12 10L15 10Z" style="stroke:#ffea78;fill:#ffea78"/></svg><span>ビキニ</span></button>
+  <button id="festLook" data-look="fest" aria-pressed="false">
+   <span id="festHeads" aria-hidden="true"><i></i><i></i></span>
+   <span class="festCopy"><b>サマーフェス</b><small id="festHint"></small></span>
+   <span id="festCount"></span>
+  </button>
  </div>
@@ -1237,2 +1331,3 @@
 <div class="overlay show" id="titleOverlay">
+<button id="testOpen">DEBUG</button>
  <div class="lobby">
@@ -1722,4 +1817,28 @@
 };
-const wardrobe={swim,bikini:{night:new Map(),day:new Map()}};
-for(const [look,art] of [['swim',swimArt],['bikini',twoPieceArt]]){
+const festArt={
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
+ 'pair-bikini-fest':'data:image/png;base64,@@pair-bikini-fest@@',
+ 'pair-fest-bikini':'data:image/png;base64,@@pair-fest-bikini@@',
+ 'pair-fest-fest':'data:image/png;base64,@@pair-fest-fest@@',
+ 'pair-fest-swim':'data:image/png;base64,@@pair-fest-swim@@',
+ 'pair-fest-usual':'data:image/png;base64,@@pair-fest-usual@@',
+ 'pair-swim-fest':'data:image/png;base64,@@pair-swim-fest@@',
+ 'pair-usual-fest':'data:image/png;base64,@@pair-usual-fest@@',
+ 'postcard':'data:image/png;base64,@@postcard@@'
+};
+const wardrobe={swim,fest:{night:new Map(),day:new Map()},bikini:{night:new Map(),day:new Map()}};
+for(const [look,art] of [['swim',swimArt],['bikini',twoPieceArt],['fest',festArt]]){
  for(const who of ['night','day']){
@@ -1737,3 +1856,3 @@
  const {night,day}=picks;
- const image=night==='bikini'||day==='bikini'
+ const image=night==='fest'||day==='fest'?festArt['pair-'+night+'-'+day]:night==='bikini'||day==='bikini'
    ? twoPieceArt['pair-'+night+'-'+day]
@@ -1761,2 +1880,3 @@
  }
+ initFestival();
  applyLooks();
@@ -1776,2 +1896,3 @@
   const dancing=beat>=start&&beat<start+FEVER_BEATS;
+  if(dancing&&Object.values(trial).includes('fest'))summerFx(pen,720,980,beat);
   castDance(t,beat,draft,pen,{w:720,h:980},dancing?'fever':'idle',start*BEAT,start+FEVER_BEATS,true,trial);
@@ -1781,2 +1902,3 @@
   cancelAnimationFrame(raf);
+  paintMedals();
   modal.dataset.draft=draft;
@@ -1801,2 +1923,3 @@
  for(const b of buttons)b.onclick=()=>{
+  if(b.id==='festLook'&&!allS()){festivalPanel('progress');return}
   trial[draft]=b.dataset.look;
@@ -1809,4 +1932,6 @@
   mainAct=draft;Object.assign(looks,trial);applyLooks();
+  if(!testMedals){
   try{localStorage.setItem('shapeup.outfits.v1',JSON.stringify(looks))}catch{}
   try{localStorage.setItem('shapeup.act',mainAct)}catch{}
+  }
   $('cover').className='sprite idle';
@@ -2143,2 +2268,122 @@
 }
+// An S is permanent for a song, even if an A later earns a higher score.
+const medalKey='shapeup.songsS.v1', songKeys=vocals.map((_,i)=>'V'+i);
+let testMedals=null,unlockedThisRun=false;
+const realMedals=new Set();
+function saveMedals(){
+ try{localStorage.setItem(medalKey,JSON.stringify([...realMedals]))}catch{}
+}
+function readMedals(){
+ try{
+  const saved=JSON.parse(localStorage.getItem(medalKey));
+  if(Array.isArray(saved))for(const key of saved)if(songKeys.includes(key))realMedals.add(key);
+ }catch{}
+ const previous=realMedals.size;
+ for(const [id,rec] of Object.entries(loadBest())){
+  const [key,part,diff]=id.split(':');
+  if(songKeys.includes(key)&&['short','full'].includes(part)&&['easy','normal'].includes(diff)&&rec.rank==='S')realMedals.add(key);
+ }
+ // Defer migration in this build until debug is turned off.
+}
+const medals=()=>testMedals||realMedals;
+const allS=()=>songKeys.every(k=>medals().has(k));
+const bi=(ja,en)=>language==='en'?en:ja;
+function markSong(key,rank){
+ if(rank!=='S'||!songKeys.includes(key)||medals().has(key))return;
+ medals().add(key);
+ if(!testMedals)saveMedals();
+ unlockedThisRun=allS();
+ paintMedals();
+}
+function paintMedals(){
+ if(testMedals)$('testOpen').textContent='DEBUG · '+testMedals.size+'/'+songKeys.length;
+ const ok=allS(),btn=$('festLook');
+ btn.classList.toggle('locked',!ok);
+ $('festCount').textContent=ok?'✓ S':'S '+medals().size+'/'+songKeys.length;
+ $('festHint').textContent=ok?bi('解禁済み・タップで試着','Unlocked · Try on'):bi('全曲Sランクで解禁！','Rank S on every song');
+ rows.forEach((r,i)=>r.classList.toggle('festS',medals().has(songKeys[i])));
+}
+function festivalPanel(kind){
+ const locked=kind==='progress',photo=kind==='card'||kind==='both';
+ const panel=$('festival');
+ panel.classList.toggle('locked',locked);
+ $('festPrint').hidden=!photo;$('festCast').hidden=photo;
+ if(photo)$('festPrint').src=festArt.postcard;
+ $('festEyebrow').textContent=locked?'SUMMER FES  ✦  '+medals().size+' / '+songKeys.length:photo?'SUMMER FES  ✦  FULL COMBO':'★  ALL SONGS S  ★';
+ $('festivalTitle').textContent=locked?bi('サマーフェス','Summer Festival'):kind==='card'?bi('夏の記念ショット！','Summer snapshot!'):bi('サマーフェス解禁！','Summer Festival unlocked!');
+ $('festRule').textContent=locked?bi('全曲でSを取ろう！「サビ」や「かんたん」でもOK。','Earn S once on each song. Any length or difficulty counts.'):kind==='card'?bi('2人で最高の夏にしたね！','Best summer together!'):bi('2人の限定衣装が「キャラ・衣装」に追加されたよ！','Both outfits are now available in Dress up!');
+ const list=$('festList');list.replaceChildren();list.hidden=!locked;
+ if(locked)for(const [i,song] of vocals.entries()){
+  const row=document.createElement('div'),tag=document.createElement('b');
+  const earned=medals().has(songKeys[i]);tag.textContent=earned?'S':'–';
+  tag.classList.toggle('earned',earned);row.append(tag,document.createTextNode(tr(song.name)));list.append(row);
+ }
+ $('festConfirm').textContent=locked?bi('衣装に戻る','Back to outfits'):bi('閉じる','Close');
+ $('festConfirm').onclick=()=>panel.close();
+ if(!panel.open)panel.showModal();panel.scrollTop=0;
+}
+function initFestival(){
+ readMedals();
+ for(const [id,who] of [['N','night'],['D','day']]){
+  stage.style.setProperty('--fest'+id,'url('+festArt[who+'-idle']+')');
+ }
+ if(allS())try{
+  const saved=JSON.parse(localStorage.getItem('shapeup.outfits.v1'));
+  for(const who of ['night','day'])if(saved?.[who]==='fest')looks[who]='fest';
+ }catch{}
+}
+function summerFx(g,w,h,beat){
+ const r=Math.min(w*.43,h*.225),cy=h*.36;
+ g.save();g.lineCap='round';
+ const pulse=reducedMotion?0:.5-.5*Math.cos(Math.PI*beat);
+ g.globalAlpha=.58+pulse*.16;
+ const rainbow=['#ff668f','#ffac69','#ffec76','#6df3bc','#63ccff','#db9cff'];
+ rainbow.forEach((col,i)=>{
+  g.strokeStyle=col;g.lineWidth=r*.032;
+  g.beginPath();g.ellipse(w/2,cy,r*(1-i*.033),r*(.79-i*.033),0,Math.PI,Math.PI*2);g.stroke();
+ });
+ g.globalAlpha=.9;
+ for(const side of [-1,1]){
+  const x=w/2+side*r,y=cy-.012*h;
+  for(let i=0;i<7;i++){
+   const p=reducedMotion?.48:((beat*.5+i*.237)%1+1)%1;
+   const dx=(i%2?1:-1)*(.08+.026*i),dy=(.16+.023*i);
+   g.save();g.translate(x+r*side*dx*p,y-r*dy*4*p*(1-p));g.rotate(dx*(2*p-1)*4);
+   const d=r*.026*(1-p*.69);
+   oval(g,0,0,d,d*1.5,'#6beeff','#ebffff',d*.31);g.restore();
+  }
+  shine(g,x,y,r*.075,'#fffbc8');
+ }
+ g.restore();
+}
+// Only the test file includes these controls. No simulated record is committed.
+function installTester(){
+ let snapshot=null;
+ const lab=$('testPanel'),trigger=$('testOpen');
+ function setTest(preset){
+  if(!snapshot)snapshot={...looks,mainAct};
+  if(preset==='off'){
+   testMedals=null;
+   looks.night=snapshot.night;looks.day=snapshot.day;mainAct=snapshot.mainAct;snapshot=null;
+  }else{
+   testMedals=new Set(songKeys.filter((k,i)=>preset==='all'||preset==='last'&&i!==recordId));
+   looks.night=looks.day=allS()?'fest':'usual';
+  }
+  trigger.textContent=testMedals?'DEBUG · '+testMedals.size+'/'+songKeys.length:'DEBUG · OFF';
+  trigger.classList.toggle('active',!!testMedals);
+  applyLooks();paintMedals();
+ }
+ trigger.onclick=()=>{
+  if(state!=='title')return;
+  $('testStatus').textContent=testMedals?bi('テスト中・成績と衣装は保存しません','Testing · Scores and outfits are not saved'):bi('通常モード・記録を保存します','Normal mode · Saving results');
+  lab.showModal();
+ };
+ lab.onclick=e=>{
+  const k=e.target.closest('button')?.dataset.test;if(!k)return;
+  lab.close();if(k==='close')return;
+  setTest(['unlock','card'].includes(k)?'all':k);
+  if(k==='unlock'||k==='card')festivalPanel(k);
+ };
+ setTest('all');
+}
 function currentBestId(songKey){
@@ -2148,2 +2393,3 @@
 function refreshBest(){
+ paintMedals();
  const list=vocals,best=loadBest();
@@ -2166,2 +2412,5 @@
  if(!runBestId)runBestId=currentBestId(identity());
+ markSong(runBestId.split(':')[0],rank);
+ if(testMedals)return false;
+ if(realMedals.size)saveMedals();
  const best=loadBest(),prev=best[runBestId];
@@ -2187,2 +2436,4 @@
  '輪が満ちたら離す！':'Release when the ring fills!',
+ 'サマーフェス':'Summer Fes','全曲S・2人とも着替え':'All S · Equip both','解禁演出を見る':'Preview unlock',
+ 'フルコンボの一枚絵':'Full combo art','選曲中の1曲だけ未達成':'All S except current song','未解禁を試す':'Test locked state','デバッグOFF・元に戻す':'Debug OFF · Restore',
  'キャラを選ぼう':'Choose a partner','キャラ・衣装':'Dress up','衣装':'Outfit','普段着':'Casual','ワンピ':'One-piece','ビキニ':'Bikini','閉じる':'Close','ポーズ':'Poses','演出プレビュー':'Preview',
@@ -2194,3 +2445,3 @@
  'おすすめの補正':'Suggested offset','▶ 音を出す':'▶ Listen','音を出して8回タップ':'Enable sound & tap 8 times',
- 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Tide':'SHAPE UP! Pop ☆ Rhythm | Tide',
+ 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Festa-Debug':'SHAPE UP! Pop ☆ Rhythm | Festa-Debug',
  'SHAPE UP! ぽっぷ☆リズム':'SHAPE UP! Pop ☆ Rhythm',
@@ -3410,3 +3661,3 @@
   chart = buildChart(difficulty);
-  runBestId=currentBestId(identity());bestCommitted=false;resultIsNewRecord=false;
+  unlockedThisRun=false;runBestId=currentBestId(identity());bestCommitted=false;resultIsNewRecord=false;
   document.getElementById("newRecord").hidden=true;
@@ -4142,2 +4393,3 @@
  drawBeatPulse(g,cx,cy,r,beat,fever,pulse);
+ if(fever&&Object.values(looks).includes('fest'))summerFx(g,w,h,beat);
  dance(now,beat);
@@ -4367,2 +4619,3 @@
   if(!muted)themeBuffer(failed?5:4).catch(()=>{});
+  const postcard=!failed&&counts.miss===0&&counts.perfect+counts.great+counts.good===chart.length&&chart.length>0;
   renderResult(failed);
@@ -4371,2 +4624,9 @@
     stage.classList.remove("ingame");$('resultOverlay').classList.add("show");$('resultOverlay').scrollTop=0;playResultFx(failed);switchSound(failed?'fail':'clear');syncTheme();
+    if(!failed&&allS()&&(unlockedThisRun||postcard)){
+     const run=chart;
+     setTimeout(()=>{
+      if(state==='finished'&&chart===run&&$('resultOverlay').classList.contains('show'))
+       festivalPanel(postcard?(unlockedThisRun?'both':'card'):'unlock');
+     },1100);
+    }
   },500);
@@ -4629,2 +4889,3 @@
 setupLanguage();
+installTester();
 resetStats();
```

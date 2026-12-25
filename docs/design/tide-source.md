# Tide の組み立て

[衣装一覧](tide.md)

確認時の [main](https://github.com/yuki-0312/shape-up-pop-rhythm/commit/4579d80be3553c0498c028c841d13c8f346f610f) の index.html は Spark。次の差分は [Splash](splash-source.md) の単体 HTML 用。リポジトリのルートで BASE に ShapeUp-Splash.html のパスを指定して実行する。元の HTML は変更しない。

```bash
set -eu
: "${BASE:?ShapeUp-Splash.htmlのパスをBASEに指定してください}"
work=$(mktemp -d)
sed 's/\r$//' "$BASE" > "$work/index.html"
sed -n '/^```diff$/,/^```$/p' docs/design/tide-source.md | sed '1d;$d' > "$work/swim.diff"
(cd "$work" && git apply --check swim.diff && git apply --whitespace=nowarn swim.diff)
python3 - "$work" <<'PY'
from pathlib import Path
import base64,sys,re,hashlib
w=Path(sys.argv[1])
s=(w/'index.html').read_text(encoding='utf-8')
def embed(m):
    png=Path('assets/design/tide',m[1]+'.png')
    return base64.b64encode(png.read_bytes()).decode('ascii')
s,n=re.subn(r'@@((?:night|day|pair)-[a-z-]+)@@',embed,s)
assert n==19
out=w/'ShapeUp-Tide.html'
out.write_bytes(s.encode('utf-8'))
print(out,hashlib.sha256(out.read_bytes()).hexdigest())
PY
```

```diff
--- a/index.html
+++ b/index.html
@@ -7,3 +7,3 @@
 <link rel="icon" href="data:," />
-<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Splash</title>
+<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Tide</title>
 
@@ -1068,3 +1068,3 @@
 #wardrobe [data-look=swim][aria-pressed=true]{background:linear-gradient(120deg,#164b68,#352453);border-color:var(--mint);box-shadow:inset 0 0 12px #6affe644}
-#cast[data-look=swim] #miniStage{
+#cast:is([data-look=swim],[data-look=bikini]) #miniStage{
  background:radial-gradient(circle at 14% 69%,#ffffff16 3%,#e3ffffaa 3.4%,transparent 3.9%),
@@ -1077,11 +1077,11 @@
  border-color:#6adeef99}
-#cast[data-look=swim] #cyclePose{color:#ffef9a;text-shadow:0 1px 3px #150027,1px 2px #3a1244}
+#cast:is([data-look=swim],[data-look=bikini]) #cyclePose{color:#ffef9a;text-shadow:0 1px 3px #150027,1px 2px #3a1244}
 #cast #lineup b{font-size:clamp(15px,4.9vw,21px)}
 #cast #lineup i{top:1%;width:77%;left:-13%}
-#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).idle{--pic:var(--sw-idle)}
-#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).perfect{--pic:var(--sw-perfect)}
-#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).great{--pic:var(--sw-great)}
-#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).good{--pic:var(--sw-good)}
-#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).miss{--pic:var(--sw-miss)}
-#stage[data-outfit=swim] :is(#cover,#lastPose,#fxSinger).fever{--pic:var(--sw-fever)}
+#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).idle{--pic:var(--sw-idle)}
+#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).perfect{--pic:var(--sw-perfect)}
+#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).great{--pic:var(--sw-great)}
+#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).good{--pic:var(--sw-good)}
+#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).miss{--pic:var(--sw-miss)}
+#stage:is([data-outfit=swim],[data-outfit=bikini]) :is(#cover,#lastPose,#fxSinger).fever{--pic:var(--sw-fever)}
 @media(max-height:665px),(max-width:349px){
@@ -1111,2 +1111,13 @@
  #cast #lineup button{padding-left:49%}
+}
+#cast #wardrobe{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px}
+#wardrobe strong{display:none}
+#cast #wardrobe button{font-size:clamp(12px,3.38vw,14px);gap:4px;white-space:nowrap;min-height:47px}
+#cast #wardrobe svg{width:22px;height:22px}
+#cast #wardrobe [data-look=bikini][aria-pressed=true]{background:linear-gradient(115deg,#872649,#482256);border-color:#ffdc64;box-shadow:inset 0 0 13px #ff7b3740}
+#cast[data-draft=day] #wardrobe button[data-look=bikini] svg{fill:#1dceba}
+#cast[data-look=bikini] #miniStage{border-color:#ffc273;box-shadow:inset 0 0 20px #ff82ae30}
+@media(max-width:360px),(max-height:510px) and (max-width:720px){
+ #cast #wardrobe button{gap:2px;font-size:12px;min-height:42px}
+ #cast #wardrobe svg{height:18px;width:18px}
 }
@@ -1197,3 +1208,4 @@
   <button data-look="usual" aria-pressed="true"><svg aria-hidden="true" viewBox="0 0 32 32"><path d="M8 10Q7 2 16 2T24 10L30 15 27 25 23 24V29H9V24L5 25 2 15Z"/><path fill="#3e2049" d="M9 9Q16 3 23 9L16 14Z"/><path d="M14 14v5m4-5v4m-6 7 1-3h6l1 3" fill="none"/></svg><span>普段着</span></button>
-  <button data-look="swim" aria-pressed="false"><svg aria-hidden="true" viewBox="0 0 32 32"><path d="M8 3h4q4 10 8 0h4q-2 6 2 10L22 18 28 26Q16 31 4 26L10 18 6 13Q10 9 8 3Z"/><path d="M10 18Q16 20 22 18M7 24Q16 27 25 24" fill="none"/><path d="m16 10 1 2 2 .2-1.5 1.4.3 2-1.8-1-1.8 1 .3-2-1.5-1.4 2-.2Z" style="fill:#ffe368;stroke:#ffea8a;stroke-width:1"/></svg><span>水着</span></button>
+  <button data-look="swim" aria-pressed="false"><svg aria-hidden="true" viewBox="0 0 32 32"><path d="M8 3h4q4 10 8 0h4q-2 6 2 10L22 18 28 26Q16 31 4 26L10 18 6 13Q10 9 8 3Z"/><path d="M10 18Q16 20 22 18M7 24Q16 27 25 24" fill="none"/><path d="m16 10 1 2 2 .2-1.5 1.4.3 2-1.8-1-1.8 1 .3-2-1.5-1.4 2-.2Z" style="fill:#ffe368;stroke:#ffea8a;stroke-width:1"/></svg><span>ワンピ</span></button>
+  <button data-look="bikini" aria-pressed="false"><svg viewBox="0 0 32 32" aria-hidden="true"><path d="M8 3H5L3 13Q16 18 29 13L27 3H24Q16 13 8 3Z"/><path d="M4 19Q16 22 28 19L27 26L18 29L16 27L14 29L5 26Z"/><path d="M5 22Q16 25 27 22" fill="none"/><path d="M16 8L17 10L20 10L18 12L18 14L16 13L14 14L14 12L12 10L15 10Z" style="stroke:#ffea78;fill:#ffea78"/></svg><span>ビキニ</span></button>
  </div>
@@ -1667,3 +1679,3 @@
  const saved=JSON.parse(localStorage.getItem('shapeup.outfits.v1'));
- for(const who of ['night','day'])if(saved?.[who]==='swim')looks[who]='swim';
+ for(const who of ['night','day'])if(['swim','bikini'].includes(saved?.[who]))looks[who]=saved[who];
 }catch{}
@@ -1689,5 +1701,29 @@
 };
-for(const who of ['night','day']){
- for(const k of ['idle','perfect','great','good','miss','fever','land']){
-  const im=new Image();im.src=swimArt[who+'-'+k];swim[who].set(k,im);
+const twoPieceArt={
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
+ 'pair-bikini-bikini':'data:image/png;base64,@@pair-bikini-bikini@@',
+ 'pair-bikini-swim':'data:image/png;base64,@@pair-bikini-swim@@',
+ 'pair-bikini-usual':'data:image/png;base64,@@pair-bikini-usual@@',
+ 'pair-swim-bikini':'data:image/png;base64,@@pair-swim-bikini@@',
+ 'pair-usual-bikini':'data:image/png;base64,@@pair-usual-bikini@@'
+};
+const wardrobe={swim,bikini:{night:new Map(),day:new Map()}};
+for(const [look,art] of [['swim',swimArt],['bikini',twoPieceArt]]){
+ for(const who of ['night','day']){
+  for(const k of ['idle','perfect','great','good','miss','fever','land']){
+   const im=new Image();im.src=art[who+'-'+k];wardrobe[look][who].set(k,im);
+  }
  }
@@ -1695,3 +1731,3 @@
 function outfitFrame(picks,who,k){
- const alt=picks[who]==='swim'&&swim[who].get(k);
+ const alt=wardrobe[picks[who]]?.[who].get(k);
  return alt?.naturalWidth?alt:k==='land'?landingFrames[who]:casts[who].get(k);
@@ -1700,6 +1736,7 @@
 function dressPair(el,picks){
- const a=picks.night==='swim',b=picks.day==='swim';
- // Keep the original high-five for two everyday costumes.
- if(a||b)el.style.setProperty('--duet','url('+swimArt['pair-'+(a&&b?'both':a?'night':'day')]+')');
- else el.style.setProperty('--duet',casualPair);
+ const {night,day}=picks;
+ const image=night==='bikini'||day==='bikini'
+   ? twoPieceArt['pair-'+night+'-'+day]
+   : swimArt['pair-'+(night===day?'both':night==='swim'?'night':'day')];
+ el.style.setProperty('--duet',night==='usual'&&day==='usual'?casualPair:'url('+image+')');
 }
@@ -1707,4 +1744,4 @@
  stage.dataset.act=mainAct;
- stage.dataset.outfit=looks[mainAct];
- for(const [k,im] of swim[mainAct]){
+ const look=stage.dataset.outfit=looks[mainAct];
+ for(const [k,im] of wardrobe[look]?.[mainAct]||[]){
   if(k!=='land')stage.style.setProperty('--sw-'+k,'url('+im.src+')');
@@ -1728,3 +1765,4 @@
  function tryOn(el,who,k){
-  if(trial[who]==='swim')el.style.setProperty('--pic','url('+swim[who].get(k).src+')');
+  const chosen=wardrobe[trial[who]];
+  if(chosen)el.style.setProperty('--pic','url('+chosen[who].get(k).src+')');
   else el.style.removeProperty('--pic');
@@ -2149,3 +2187,3 @@
  '輪が満ちたら離す！':'Release when the ring fills!',
- 'キャラを選ぼう':'Choose a partner','キャラ・衣装':'Dress up','衣装':'Outfit','普段着':'Casual','水着':'Swimwear','閉じる':'Close','ポーズ':'Poses','演出プレビュー':'Preview',
+ 'キャラを選ぼう':'Choose a partner','キャラ・衣装':'Dress up','衣装':'Outfit','普段着':'Casual','ワンピ':'One-piece','ビキニ':'Bikini','閉じる':'Close','ポーズ':'Poses','演出プレビュー':'Preview',
  'すみれ':'Violet','あかり':'Sunny','これで決定！':'Confirm',
@@ -2156,3 +2194,3 @@
  'おすすめの補正':'Suggested offset','▶ 音を出す':'▶ Listen','音を出して8回タップ':'Enable sound & tap 8 times',
- 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Splash':'SHAPE UP! Pop ☆ Rhythm | Splash',
+ 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Tide':'SHAPE UP! Pop ☆ Rhythm | Tide',
  'SHAPE UP! ぽっぷ☆リズム':'SHAPE UP! Pop ☆ Rhythm',
```

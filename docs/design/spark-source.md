# Spark 版を一時フォルダに組み立てる

[変更点とプレイ例](spark.md)

制作時に確認した main は [0e7e158](https://github.com/yuki-0312/shape-up-pop-rhythm/commit/0e7e1582fb569a3fac0924c85affac0c3b650989)。配布用 HTML の基準は、ガイドのフェードや連続 PERFECT の効果音などが加わった添付試作。下の差分は添付版で加わっていた分も含む。

リポジトリのルートで実行する。既存の index.html は書き換えない。

```bash
set -eu
work=$(mktemp -d)
git show 0e7e1582fb569a3fac0924c85affac0c3b650989:index.html | sed 's/\r$//' > "$work/index.html"
sed -n '/^```diff$/,/^```$/p' docs/design/spark-source.md | sed '1d;$d' > "$work/spark.diff"
(
 cd "$work"
 git apply --check spark.diff
 git apply --whitespace=nowarn spark.diff
 mv index.html ShapeUp-Spark.html
 sha256sum ShapeUp-Spark.html
)
printf '%s\n' "$work/ShapeUp-Spark.html"
```

配布版 SHA-256 は `a34c74518f841614312100b56a9e2652cdeabbb067d01ac2ba4cbb83f051d768`。

```diff
--- a/index.html
+++ b/index.html
@@ -6,5 +6,5 @@
 <meta name="color-scheme" content="dark" />
 <link rel="icon" href="data:," />
-<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Duo</title>
+<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Spark</title>
 
 <style>
@@ -192,5 +192,10 @@
 .shape-stats{grid-template-columns:repeat(4,1fr);font-size:13px}
 .shape-stats canvas{width:clamp(34px,6vh,58px)}
-.shape-stats .count{font-size:16px;color:var(--gold)}
+.shape-stats .count{font-size:16px;color:var(--gold);margin-top:2px;line-height:1.25}
+/* Keep the SHAPE label clear of the mascot row below it: the icons hop up
+   to 17px (mascotHop) and bob 9px, and the shape-mark pokes ~5px above
+   its canvas, so reserve that travel as margin under the label on top of
+   the summary gap. Short screens get a fixed margin further down. */
+.result-shape{position:relative;z-index:1;line-height:1.35;margin-bottom:clamp(10px,2vh,18px)}
 .summary .ghost-btn{margin-top:3px}
 @media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
@@ -275,5 +280,5 @@
  .section-banner .quote{display:none}.section-banner canvas{width:23px;height:23px}
  .fever-banner{font-size:14px}.shape-badge{font-size:11px}
- #endHero{width:100%;height:clamp(130px,23vh,235px);aspect-ratio:auto;display:block}
+ #endHero{width:100%;height:clamp(118px,calc(23vh - 14px),221px);aspect-ratio:auto;display:block}
  #endHero .disc{inset:auto 4% 7% auto;height:85%}
  #lastPose{top:0;right:-3%;width:auto;height:96%}
@@ -300,5 +305,5 @@
  .hud{padding-top:12px}
  #partner{top:12%}
- #endHero{height:20vh}.stat{padding-block:5px}.summary{gap:6px}
+ #endHero{height:calc(20vh - 12px)}.stat{padding-block:5px}.summary{gap:6px}
  .result-comment{font-size:10px}.summary button{min-height:40px}
  .shape-stats .name{display:none}
@@ -327,4 +332,5 @@
  .shape-stats canvas{width:30px}
  .summary{gap:4px}
+ .result-shape{margin-bottom:16px}
  .summary .ghost-btn{min-height:35px;margin-top:6px}
 }
@@ -390,4 +396,5 @@
  .stat-grid,.stat-pair{gap:5px}
  .stat{padding-block:4px}
+ .result-shape{margin-bottom:16px}
  .shape-stats .name{display:none}
  .gauge-wrap{bottom:7%}
@@ -643,4 +650,14 @@
 #stage.ingame #keysMini canvas{height:3.75dvh}
 #keysMini div:not(.lit){opacity:.72}
+/* 冒頭ガイド表示中は下部の説明を控えめに、ガイド終了後は消す */
+#stage.ingame #keysMini{transition:opacity .9s ease}
+#stage.ingame #cue{transition:opacity .9s ease}
+#cue small{transition:opacity .7s ease}
+#stage.ingame.guiding #keysMini{opacity:.3}
+#stage.ingame.guiding #cue small{opacity:.75}
+#stage.ingame.settled #keysMini{opacity:0}
+#stage.ingame.settled #cue{opacity:.58}
+#stage.ingame.settled #cue small{opacity:0}
+@media(prefers-reduced-motion:reduce){#stage.ingame #keysMini,#stage.ingame #cue,#cue small{transition:none}}
 @media(min-height:690px) and (max-aspect-ratio:3/4){.mini canvas{width:31px}}
 @media(max-height:520px){#stage.ingame #cue canvas{display:none}#stage.ingame #cue{top:69%}}
@@ -832,5 +849,6 @@
 #resultOverlay.show .stat-pair .stat:nth-child(1) .v{animation-delay:.62s}
 #resultOverlay.show .stat-pair .stat:nth-child(2) .v{animation-delay:.7s}
-#resultOverlay.show #resultShape{animation-delay:.78s}
+#resultOverlay.show #resultShape{animation-delay:.78s;animation-name:resultShapeIn}
+@keyframes resultShapeIn{from{opacity:0;transform:scale(.96)}}
 #resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(1) .count,#resultOverlay.show.failed .shape-stats .cell:nth-child(1) .count{animation-delay:.86s}
 #resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(2) .count,#resultOverlay.show.failed .shape-stats .cell:nth-child(2) .count{animation-delay:.93s}
@@ -956,4 +974,87 @@
 /* 疾走感: PERFECTの画面バウンス(JSのWAAPI、reduced-motionでは止める)用 */
 #stage.ingame{will-change:transform}
+/* The warm-up is a separate visual rehearsal. No notes or score are consumed. */
+#warm{background:radial-gradient(ellipse at 50% 47%,#491a51,#1c0e34 52%,#100720);border:0;max-height:none;max-width:none;width:100%;height:100dvh;position:fixed;inset:0;color:white;margin:0;padding:0;touch-action:none;outline:0}
+#warm[open]{display:grid;place-items:center}
+#warm::backdrop{background:#120922}
+.lesson{text-align:center;width:min(92vw,440px);user-select:none;position:relative}
+.lessonTop{display:flex;align-items:center;justify-content:space-between;margin-bottom:clamp(10px,4vh,40px)}
+.lessonTop b{font:italic 1000 18px var(--num);color:var(--mint);letter-spacing:.05em}
+#warmSkip{padding:10px 18px;color:#fff;font-size:14px;border:1px solid #c7a9f688;border-radius:24px;background:#37234a}
+.lesson h2{font-size:clamp(21px,min(7.3vw,4.5vh),32px);line-height:1.2;text-shadow:0 3px #bf1860;margin:0 0 10px}
+#where{color:#ffe6f3;font-size:clamp(14px,4.2vw,18px);margin:0}
+#example{display:block;margin:0 auto;max-height:47dvh;max-width:100%;aspect-ratio:720/640}
+#coach{font-size:clamp(17px,5.1vw,24px);display:block;line-height:1.4}
+.lesson small{display:block;color:#dacbea;font-size:13px;margin-top:7px}
+.timer{height:5px;border-radius:6px;background:#ffffff22;overflow:hidden;margin:2.4dvh auto 0;width:64%}
+.timer i{display:block;height:100%;transform-origin:left;transform:scaleX(0);background:linear-gradient(90deg,var(--pink),var(--gold),var(--mint))}
+@media(max-height:500px) and (min-aspect-ratio:6/5){
+ .lesson{display:grid;grid-template-columns:1fr 1fr;width:min(96vw,780px);align-items:center}
+ #example{grid-column:1;grid-row:1/7;max-height:86dvh}
+ .lessonTop{margin-bottom:6px}
+ .lesson h2{font-size:clamp(17px,3.2vw,26px)}
+ #where,#coach{font-size:16px}
+ #coach{margin-top:14px}
+}
+html[lang=en] .prefs>div{grid-template-columns:max(5em,50px) 1fr 1fr}
+html[lang=en] .prefs span{white-space:nowrap;font-size:12px}
+html[lang=en] .trackname{line-height:1.08;overflow-wrap:normal;text-wrap:balance}
+html[lang=en] .trackinfo{margin-top:2px;letter-spacing:.02em}
+@media(max-width:759px),(max-height:620px){
+ html[lang=en] .prefs>div{grid-template-columns:48px 1fr 1fr;gap:5px}
+ html[lang=en] .prefs span{font-size:11px}
+ html[lang=en] .choose{gap:5px}
+ html[lang=en] .trackname{font-size:clamp(11px,min(3.55vw,1.86dvh),15px)}
+ html[lang=en] .trackinfo{font-size:8px;line-height:1.1;letter-spacing:0}
+}
+@media(max-width:370px),(max-height:630px) and (max-width:950px){
+ html[lang=en] .trackinfo{display:none}
+ html[lang=en] .trackRow{gap:4px;padding-inline:4px}
+ html[lang=en] .art{height:69%}
+}
+#stage.ingame.guiding #cue small{opacity:1;font-size:clamp(12px,min(3.6vw,1.92dvh),19px);letter-spacing:0;color:#fff9f9}
+#stage.ingame.guiding #cue{top:68.7%}
+#stage.ingame.guiding #keysMini{opacity:0}
+#stage.ingame.settled #cue{opacity:.8}
+#stage.ingame #combo:after{display:block;font:italic 1000 clamp(10px,1.65dvh,18px)/1 var(--num);letter-spacing:.04em;white-space:nowrap;color:#ffdc65;text-shadow:0 2px #811746,0 0 8px #fc3b89;margin-top:.34em}
+#stage.ingame #combo.levelUp:after{content:'SHAPE UP!'}
+#stage.ingame.fever #combo:after{content:'★ FEVER ★';color:#fff8a0}
+#stage.ingame.fever #combo small{color:var(--mint)}
+#resultOverlay>.panel{position:relative;z-index:2}
+#resultOverlay #resultFx{z-index:1;opacity:.62}
+#resultFx i.drift{opacity:.32}
+#resultOverlay.duet .scoreTitle{display:none}
+#resultOverlay.duet .summary{gap:clamp(5px,1.05dvh,11px)}
+#resultOverlay.duet #award{
+ font:italic 1000 clamp(26px,min(8.35vw,5.9vh),56px)/1.14 var(--num);
+ color:#ffdf64;letter-spacing:-.032em;padding:1px 5px 5px;white-space:nowrap;
+ text-shadow:0 .08em #b62068,0 .125em #4f184e,0 0 18px #ff6f9466;
+}
+#resultOverlay.duet #resultScore{font-size:clamp(26px,4.3vh,50px);letter-spacing:.085em}
+#resultOverlay.duet #newRecord{font-size:clamp(14px,2.3vh,21px)}
+#resultOverlay.duet #resultRecord{color:#a5ffec}
+#resultOverlay.duet .stat{background:#1c1032f5}
+#sceneFx.duet.live{--d:1160ms}
+#sceneFx.duet #fxWord{font-size:.94em;color:#fff3bd;text-shadow:0 0 20px #ffbd55aa}
+#sceneFx.duet #fxSinger{background:none;filter:none;inset:-14% -22% 4%}
+#sceneFx.duet #fxSinger:before,#sceneFx.duet #fxSinger:after{content:'';position:absolute;inset:0;background:var(--duet) center/contain no-repeat;clip-path:inset(0 49.9% 0 0);animation:joinHands .43s cubic-bezier(.24,.82,.36,1) both;--from:-50%}
+#sceneFx.duet #fxSinger:after{clip-path:inset(0 0 0 50%);--from:50%}
+#sceneFx.duet .spinArt:after{content:"✦";position:absolute;color:#fffdd2;top:9%;left:50%;font:1000 1.9em/1 var(--num);text-shadow:0 0 10px gold,0 0 18px #ff729e;animation:spark .37s .32s both}
+#sceneFx.duet.live .curtain{animation-name:peelLate}
+#sceneFx.duet.live .spinArt{animation:awardStamp 1.16s both}
+@keyframes joinHands{0%{transform:translateX(var(--from)) translateY(25%);opacity:0}65%{opacity:1}85%{transform:none}94%{transform:translateY(-3%)}100%{transform:none}}
+@keyframes spark{0%,100%{opacity:0;transform:translate(-50%,-50%) scale(.2)}42%{opacity:1;transform:translate(-50%,-50%) scale(1.16)}}
+@keyframes peelLate{0%,69%{transform:skewX(-14deg)}100%{transform:translateX(116%) skewX(-14deg)}}
+@keyframes awardStamp{0%{opacity:0;transform:scale(.75)}20%,32%{opacity:1;transform:none}40%{transform:scale(1.075)}56%,70%{transform:none;opacity:1}88%,100%{opacity:0;transform:translateX(22%) scale(.9)}}
+@media(min-width:760px){#resultOverlay.duet #award{font-size:clamp(26px,min(4.6vw,7vh),58px)}}
+@media(max-height:520px){#resultOverlay.duet #award{font-size:6vh}#resultOverlay.duet #resultScore{font-size:6vh}}
+@media(max-height:745px) and (max-width:759px){#resultOverlay.duet .summary{gap:4px}}
+html[lang=en] #lessonTitle{font-size:clamp(19px,min(6vw,4vh),29px);text-wrap:balance}
+@media(max-width:759px) and (max-height:660px){
+ #resultOverlay.duet .rank{font-size:min(14vw,8vh);bottom:26%}
+ #resultOverlay.duet .result-comment{padding:4px 7px}
+}
+#resultOverlay.duet .shape-stats{background:#1b0f31a8;border-radius:12px}
+#resultOverlay #resultFx{mask-image:linear-gradient(to right,#000 1%,#0006 24%,#0002 50%,#0006 76%,#000 99%)}
 </style>
 </head>
@@ -964,4 +1065,11 @@
     <div id="ambientShapes" aria-hidden="true"><span style="--x:3%;--y:8%;--s:26px;--c:#ff549e;--d:9s;--dl:-2s;--dx:22px;--dy:-30px">●</span><span style="--x:11%;--y:70%;--s:18px;--c:#56f5dd;--d:11s;--dl:-5s;--dx:-16px;--dy:-24px">■</span><span style="--x:6%;--y:38%;--s:20px;--c:#ffda55;--d:8s;--dl:-1s;--dx:18px;--dy:20px">▲</span><span style="--x:16%;--y:16%;--s:30px;--c:#ffda55;--d:12s;--dl:-7s;--dx:-20px;--dy:26px">★</span><span style="--x:24%;--y:86%;--s:16px;--c:#c37bff;--d:10s;--dl:-3s;--dx:24px;--dy:-18px">●</span><span style="--x:88%;--y:10%;--s:24px;--c:#56f5dd;--d:9.5s;--dl:-4s;--dx:-22px;--dy:28px">▲</span><span style="--x:94%;--y:42%;--s:20px;--c:#ff549e;--d:11.5s;--dl:-6s;--dx:-14px;--dy:-26px">★</span><span style="--x:91%;--y:78%;--s:26px;--c:#ffda55;--d:8.5s;--dl:-2.5s;--dx:16px;--dy:-22px">■</span><span style="--x:80%;--y:90%;--s:18px;--c:#fef9ff;--d:12.5s;--dl:-8s;--dx:-24px;--dy:-16px">●</span><span style="--x:70%;--y:5%;--s:16px;--c:#ff549e;--d:10.5s;--dl:-1.5s;--dx:20px;--dy:24px">▲</span><span style="--x:42%;--y:4%;--s:15px;--c:#56f5dd;--d:9s;--dl:-6.5s;--dx:-18px;--dy:20px">■</span><span style="--x:55%;--y:92%;--s:22px;--c:#c37bff;--d:11s;--dl:-3.5s;--dx:18px;--dy:-24px">★</span><span style="--x:96%;--y:64%;--s:15px;--c:#56f5dd;--d:10s;--dl:-9s;--dx:-20px;--dy:18px">●</span><span style="--x:2%;--y:90%;--s:22px;--c:#ff549e;--d:12s;--dl:-5.5s;--dx:22px;--dy:-20px">▲</span></div>
     <div class="dusk" aria-hidden="true"></div><div id="sky" aria-hidden="true"></div>
+    <canvas id="field" aria-label="形がリングの中央に来たらタップ、長押し、横スライド、上フリック"></canvas>
+
+    <div class="progress"><div class="progress-fill" id="progressFill"></div></div>
+
+    <div class="hud">
+      <div class="score-box">
+        <div class="score-label">SCORE</div>
         <div class="score-value" id="scoreValue">0000000</div>
         <div class="time-left" id="timeLeft">のこり 2:58</div>
@@ -1004,4 +1112,15 @@
 <div id="cue"><canvas id="cueIcon" width="144" height="144" aria-hidden="true"></canvas><b id="cueMain"></b><small id="cueHelp"></small></div>
 <div id="keysMini"><div><canvas width="100" height="100" data-key="tap"></canvas>タップ</div><div><canvas width="100" height="100" data-key="hold"></canvas>長押し</div><div><canvas width="100" height="100" data-key="slide"></canvas>横スライド</div><div><canvas width="100" height="100" data-key="star"></canvas>上フリック</div></div>
+<dialog id="warm" aria-labelledby="lessonTitle">
+ <div class="lesson">
+  <div class="lessonTop"><b>★ WARM UP</b><button id="warmSkip">スキップ</button></div>
+  <h2 id="lessonTitle">中央に来たらタップ！</h2>
+  <p id="where"></p>
+  <canvas id="example" width="720" height="640" aria-hidden="true"></canvas>
+  <strong id="coach" role="status"></strong>
+  <small>おためし中はライフが減りません</small>
+  <div class="timer"><i></i></div>
+ </div>
+</dialog>
 <dialog id="cast" aria-labelledby="castTitle">
  <h2 id="castTitle">キャラを選ぼう</h2><button id="castBack" aria-label="閉じる">×</button>
@@ -1127,6 +1246,5 @@
         <div class="summary">
           <div class="menuTools"><div class="langSwitch" role="group" aria-label="Language"><button type="button" data-lang="ja" lang="ja" aria-label="日本語">日本語</button><button type="button" data-lang="en" lang="en" aria-label="English">EN</button></div><button type="button" class="soundKey">▶ BGM</button></div><p id="resultRecord"></p>
-          <div class="scoreTitle">TOTAL SCORE</div><div id="resultScore"></div><div id="newRecord" hidden>★ NEW RECORD! ★</div>
-          <div id="award"></div>
+          <div id="award"></div><div class="scoreTitle">TOTAL SCORE</div><div id="resultScore"></div><div id="newRecord" hidden>★ NEW RECORD! ★</div>
         <div class="stat-grid">
           <div class="stat"><div class="k perfect">PERFECT</div><div class="v" id="stPerfect">0</div></div>
@@ -1309,5 +1427,5 @@
  if(!frame?.naturalWidth)return;
  const entryScale=guest&&!reducedMotion?clamp01((t-entry)/.24):1;
- const size=(demo?246:Math.min(.42*geo.w,geo.h*(geo.w>geo.h?.22:.188)))*(fever?.83:1)*(guest?.94:1)*entryScale;
+ const size=(demo?246:Math.min(.46*geo.w,geo.h*(geo.w>geo.h?.24:.211)))*(fever?.742:1)*(guest?.94:1)*entryScale;
  const mid=geo.w*.5+span*(side-.5+sway);
  const floor=geo.h*.357+(fever?size*arc*(guest?-.49:.22):0);
@@ -1806,4 +1924,5 @@
       worker=new Worker(uri);
       worker.onmessage=ev=>{dispose();resolve(ev.data)};
+      worker.onerror=e=>{e.preventDefault();fallback()};
       timer=setTimeout(fallback,15000);
     }catch(e){fallback()}
@@ -1829,6 +1948,7 @@
   master = AC.createGain(); master.gain.value = muted ? 0 : 0.9;
   master.connect(comp); comp.connect(AC.destination);
-  musicGain = AC.createGain(); musicGain.gain.value = 0.8; musicGain.connect(master);
-  sfxGain = AC.createGain(); sfxGain.gain.value = 0.9; sfxGain.connect(master);
+  // ボーカル＋オケに判定SEが埋もれないよう、曲をわずかに下げてSEを前に出す。
+  musicGain = AC.createGain(); musicGain.gain.value = 0.72; musicGain.connect(master);
+  sfxGain = AC.createGain(); sfxGain.gain.value = 1.05; sfxGain.connect(master);
   noiseBuf = AC.createBuffer(1, AC.sampleRate * 0.5, AC.sampleRate);
   var data = noiseBuf.getChannelData(0);
@@ -1894,4 +2014,5 @@
 // Song selection, chart timing and user offset.
 let vocal=true,recordId=0,cut='full',offsetMs=0;
+let previewStart=0;
 let songBuffer=null,loadedKey='',want=0,previewSrc=null,loading=false,serial=Promise.resolve();
 const $=id=>document.getElementById(id);
@@ -1956,4 +2077,12 @@
 try{const saved=localStorage.getItem('shapeup.language');if(saved==='ja'||saved==='en')language=saved}catch{}
 const strings={
+ '中央に来たらタップ！':'Tap when it hits the center!',
+ 'スキップ':'Skip','親指は画面のどこでもOK':'Tap anywhere with one thumb.',
+ 'どこでもクリック、または Space':'Click anywhere or press Space.',
+ 'おためし中はライフが減りません':'Practice only · No hearts lost',
+ '見本に合わせてタップ':'Follow the hand','今！':'TAP NOW!','中央を見てね':'Watch the center',
+ '左か右、どちらかに1回':'Swipe once, left or right',
+ 'どこでもタップ':'Tap anywhere','上へ1回フリック':'Flick up once','押したまま待つ':'Press and hold',
+ '輪が満ちたら離す！':'Release when the ring fills!',
  'キャラを選ぼう':'Choose a partner','キャラ変更':'Partner','閉じる':'Close','ポーズ':'Poses','演出プレビュー':'Preview',
  '夜の星':'Starlight','昼の太陽':'Sunshine','この子に決定！':'Select partner',
@@ -1963,5 +2092,5 @@
  '音に合わせて8回タップ':'Tap in time with 8 clicks','音に合わせてもう一度試そう':'Try again with a steady beat',
  'おすすめの補正':'Suggested offset','▶ 音を出す':'▶ Listen','音を出して8回タップ':'Enable sound & tap 8 times',
- 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Duo':'SHAPE UP! Pop ☆ Rhythm | Duo',
+ 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Spark':'SHAPE UP! Pop ☆ Rhythm | Spark',
  'SHAPE UP! ぽっぷ☆リズム':'SHAPE UP! Pop ☆ Rhythm',
  'ぽっぷ':'POP','♪ ぽっぷ☆':'♪ POP ☆ ','リズム':'RHYTHM',
@@ -1986,10 +2115,10 @@
  'いいかんじ〜':'Nice!','その調子、その調子':'Keep it up!','すごいじゃん…！':'Amazing!','ねむ気、とんだ':'Wide awake now!',
  'SHAPE UP TIMEだよ〜！':'SHAPE UP TIME!','■は、はなさないで…':'Keep holding the square!','▲は左か右に１回すべらせよう':'Slide either way!','あ…':'Oops…',
- 'タップ':'Tap','ぽん、とひと押し':'Tap once.','長押し':'Hold','輪が満ちるまで押す':'Hold until the ring fills.',
- '横スライド':'Slide','左か右に１回すべらせよう':'Slide left or right.','上フリック':'Flick up','上にシュッと打ち上げる':'Flick upward.','SPACE 長押し':'Hold SPACE',
+ 'タップ':'TAP','ぽん、とひと押し':'Tap once.','長押し':'HOLD','輪が満ちるまで押す':'Hold until the ring fills.',
+ '横スライド':'SLIDE','左か右に１回すべらせよう':'Slide left or right.','上フリック':'FLICK','上にシュッと打ち上げる':'Flick upward.','SPACE 長押し':'Hold SPACE',
  '練習   ':'Practice  ','OK！  選曲にもどる':'Done · Song select','4つとも成功！ 本番は形がリングの中央に来た瞬間に。':'All four done! Play when the shape reaches the center.',
- 'いいかんじ！':'Nice work!','ここで試す':'Try it here','そのまま…':'Keep holding…','ふぅ…':'Whew…','そのまま！':'Hold on!',
- '左か右に１回すべらせる':'Slide left or right','中央に来たら上へシュッ':'Flick up at the center','中央に来たら１回押す':'Tap once at the center',
- '中央に来たら押し続けよう':'Start holding at the center','おつかれさま！':'Well played!','輪が満ちたら離す':'Release when full','　次は':' · Then ',
+ 'いいかんじ！':'Nice work!','ここで試す':'Try it here','そのまま…':'Keep holding…','ふぅ…':'Whew…','そのまま！':'HOLD!',
+ '左か右に１回すべらせる':'Swipe \u25C0 or \u25B6','中央に来たら上へシュッ':'Flick \u2191 at center','中央に来たら１回押す':'At the center',
+ '中央に来たら押し続けよう':'Hold at center','おつかれさま！':'Well played!','輪が満ちたら離す':'Release when full','　次は':' · Then ',
  'ライフ 0　・　':'No lives left · ','あと一回、いっしょにやろ？':'One more try?','びっくりして目が覚めた…！':'Wow! Wide awake now!',
  '形の読み分け、ばっちりだったよ〜':'You nailed those shapes!','いい感じ。横スライド、慣れてきた？':'Nice slides!','おつかれさま…プリン食べよ':'Pudding break?',
@@ -2182,5 +2311,5 @@
   $('fxWord').textContent=major[0];$('fxSinger').className='sprite '+major[1];
   splash.hidden=false;void splash.offsetWidth;splash.classList.add('live');
-  clearSplash=setTimeout(()=>{splash.hidden=true;splash.classList.remove('live')},620);
+  clearSplash=setTimeout(()=>{splash.hidden=true;splash.classList.remove('live')},pair?1190:620);
   return;
  }
@@ -2481,5 +2610,5 @@
     row.classList.add('listening');stage.classList.add('listenOn');
     btn.innerHTML='<i></i><i></i><i></i><i></i>';btn.setAttribute('aria-pressed',true);
-    source.start(t,offset);
+    previewStart=t-offset;source.start(t,offset);
   }catch(e){
     if(ticket!==want)return;
@@ -2489,5 +2618,92 @@
   }
 }
-function requestStart(){if(state==='title')activate(false);else if(songBuffer)startGame()}
+const warm=$('warm');
+let watched=false;
+try{watched=localStorage.getItem('shapeup.warm.v1')==='yes'}catch{}
+function teach(){
+ if(warm.open)return;
+ wakeMenu();
+ const pc=!matchMedia('(pointer:coarse)').matches;
+ $('where').textContent=pc?tr('どこでもクリック、または Space'):tr('親指は画面のどこでもOK');
+ const c=$('example'),g=c.getContext('2d'),coach=$('coach'),meter=warm.querySelector('i');
+ // Use the current preview beat if it is already audible.
+ const cycle=1000*BEAT*Math.round(1.96/BEAT),hit=cycle-620;
+ let skew=0;
+ if(!muted&&previewSrc&&AC?.state==='running'){
+  const cursor=(heardTime()-previewStart)%previewSrc.buffer.duration;
+  const beat0=vocal?(active().phase+baseShift[recordId])*.001:0;
+  const units=(cursor+hit/1000-beat0)/BEAT;
+  skew=(units-Math.round(units))*BEAT*1000;
+ }
+ let elapsed=skew,last=0,won=-1,early=-1,raf,pressAt=-1;
+ function stop(start){
+  if(!warm.open)return;
+  cancelAnimationFrame(raf);
+  warm.onpointerdown=warm.onkeydown=warm.oncancel=null;
+  warm.close();
+  if(start){
+   watched=true;
+   try{localStorage.setItem('shapeup.warm.v1','yes')}catch{}
+   activate(false);
+  }
+ }
+ function press(){
+  if(won>=0)return;
+  pressAt=elapsed;
+  const err=elapsed%cycle-hit;
+  if(err>=-185&&err<=400)won=elapsed;
+  else early=elapsed;
+ }
+ warm.oncancel=e=>{e.preventDefault();stop(false)};
+ warm.onkeydown=e=>{
+  if(e.code==='Space'){e.preventDefault();if(!e.repeat)press()}
+ };
+ warm.onpointerdown=e=>{if(!e.target.closest('button')&&e.button===0)press()};
+ $('warmSkip').onclick=()=>stop(true);
+ function tick(ts){
+  if(!warm.open)return;
+  if(!document.hidden&&last)elapsed+=Math.min(95,ts-last);
+  last=document.hidden?0:ts;
+  if((won<0&&elapsed>=cycle*2)||(won>=0&&elapsed-won>535)){stop(true);return}
+  const phase=Math.max(0,elapsed)%cycle,dt=hit-phase,success=won>=0;
+  const contact=success||dt<55&&dt> -340;
+  const s=success?'NICE!':contact?tr('今！'):elapsed-early<390&&early>=0?tr('中央を見てね'):tr('見本に合わせてタップ');
+  if(coach.textContent!==s)coach.textContent=s;
+  coach.style.color=contact?'#ffda55':'#fff9ff';
+  meter.style.transform='scaleX('+clamp01(elapsed/(cycle*2))+')';
+  g.clearRect(0,0,720,640);
+  g.save();g.translate(360,259);
+  g.drawImage(hoop||(hoop=hoopLayer()),-265,-265,530,530);
+  oval(g,0,0,74,74,'#ff54882a','#fff1ff',4);
+  const u=clamp01(dt/hit);
+  const side=elapsed>=cycle?1:-1;
+  const travel=reducedMotion?0:clamp01(dt/1160);
+  const nx=side*travel*298,ny=-travel*190;
+  if(!reducedMotion&&dt>0){
+   g.setLineDash([5,16]);g.strokeStyle='#ffe4eeaa';g.lineWidth=4;
+   g.beginPath();g.moveTo(nx,ny);g.lineTo(0,0);g.stroke();g.setLineDash([]);
+  }
+  if(dt>0)oval(g,0,0,74+u*84,74+u*84,null,'#ff91b9',5);
+  if(contact){
+   const q=clamp01((success?elapsed-won:55-dt)/500);
+   for(let j=0;j<12;j++){
+    const a=j*tau/12,rad=112+(reducedMotion?0:72*q);
+    shine(g,rad*Math.cos(a),rad*Math.sin(a),17*(1-q),j%2?'#ffda55':'#5cffe5');
+   }
+  }
+  g.globalAlpha=success?1:clamp01((dt+520)/280);
+  jelly(g,'tap',success?0:nx,success?0:ny,contact?72:65-25*u);g.restore();
+  const down=contact||pressAt>=0&&elapsed-pressAt<155;
+  g.save();g.translate(360,521);
+  oval(g,0,0,155,42,down?'#ff5489':'#81295e','#ff86ca',4);
+  oval(g,0,0,120,29,null,'#ffe0ee',3);
+  if(down)oval(g,0,0,184,59,null,'#64ffe3',6);
+  g.translate(-48,down||reducedMotion?-18:-58);g.scale(1.9,1.9);
+  g.strokeStyle='#2e0c3b';g.lineWidth=9;g.stroke(cursorPath);g.fillStyle='#fff6ed';g.fill(cursorPath);g.restore();
+  raf=requestAnimationFrame(tick);
+ }
+ warm.showModal();warm.focus();raf=requestAnimationFrame(tick);
+}
+function requestStart(){if(state==='title'){if(!watched)teach();else activate(false)}else if(songBuffer)startGame()}
 function chooseTrack(i,explicit=false){
   const same=i===(vocal?recordId:selected);
@@ -2530,5 +2746,5 @@
 function scheduleCues(at){
   const first=at+FIRST_BEAT;
-  for(let c=4;c>=1;c--)tone({freq:c===1?1046:784,at:first-c*BEAT,dur:.115,gain:.117,harmonic:.28,sustain:.35,dest:sfxGain});
+  for(let c=4;c>=1;c--)tone({freq:c===1?1046:784,at:first-c*BEAT,dur:.115,gain:.14,harmonic:.28,sustain:.35,dest:sfxGain});
 }
 function setTiming(ms){
@@ -2644,10 +2860,13 @@
    }
   }
-  function brush(duration,gain,attack){
+  // 帯域ノイズ。from→toで下側カットオフを動かすとスイープになる。
+  function brush(duration,gain,attack,from=6000,to){
+   if(to===undefined)to=from;
    let seed=309,low=0,upper=0;
    for(let j=0;j<duration*sr;j++){
     const x=(seed=seed*16807%2147483647)/1073741824-1;
-    low+=(x-low)*(1-Math.exp(-6000/sr));upper+=(x-upper)*(1-Math.exp(-27000/sr));
     const t=j/sr;
+    const cut=from*Math.pow(to/from,Math.min(1,t/duration));
+    low+=(x-low)*(1-Math.exp(-cut/sr));upper+=(x-upper)*(1-Math.exp(-27000/sr));
     pcm[j]+=gain*(upper-low)*Math.min(1,t/attack)*Math.exp(-5*t/duration);
    }
@@ -2657,27 +2876,41 @@
   // 上フリック=上へ駆け上がるチャイム。
   if(key==='tap'){
-   brush(.034,.32,.0006);
-   bell(0,540,880,.0035,.20,.013,.0006);
-   bell(0,1620,320,.002,.055,.008,.0007);
+   // パチッ: 高域ノイズの鋭い立ち上がり＋短い倍音でサビでも埋もれない。
+   brush(.045,.5,.00035,7000);
+   bell(0,540,880,.0035,.24,.013,.0005);
+   bell(0,1620,320,.002,.085,.008,.0005);
+   bell(0,3200,900,.0015,.1,.006,.0004);
+   bell(0,5400,0,.002,.05,.004,.0003);
   }else if(key==='press'){
-   brush(.05,.11,.004);
-   bell(0,262,190,.014,.24,.046);
-   bell(.004,523,130,.012,.10,.04);
+   brush(.05,.2,.0015,4500);
+   bell(0,262,190,.014,.3,.046);
+   bell(.004,523,130,.012,.14,.04);
+   bell(0,2100,300,.002,.05,.01,.0005);
   }else if(key==='hold'){
-   brush(.045,.10,.012);
-   bell(0,784,-150,.01,.165,.052);
-   bell(.032,1175,-70,.01,.115,.06);
+   // 離す瞬間のポップ＋上昇の確認音をはっきりさせる。
+   brush(.05,.3,.0008,6500);
+   bell(0,784,-150,.01,.22,.052,.0008);
+   bell(.032,1175,-70,.01,.17,.06);
+   bell(.064,1568,-90,.008,.09,.055);
+   bell(0,2600,0,.002,.04,.008,.0004);
   }else if(key==='slide'){
-   brush(.24,.34,.055);
-   bell(0,1320,-720,.075,.125,.085);
-   bell(.05,1760,-640,.06,.05,.05);
+   // 帯域と音程が下から上へ抜けるスイープ（パンも払った方向へ）。
+   brush(.26,.46,.03,1600,9800);
+   bell(0,1560,-1080,.09,.16,.09);
+   bell(.05,2093,-900,.07,.075,.055);
+   bell(.1,2637,-700,.05,.04,.04);
   }else if(key==='star'){
-   brush(.05,.13,.006);
-   [880,1175,1568,2093].forEach((f,i)=>bell(i*.036,f,-40,.01,.15-i*.024,.062));
+   // 上へ駆け上がるベル/チャイムを強める。
+   brush(.06,.22,.0012,5000,11000);
+   [880,1175,1568,2093,2637].forEach((f,i)=>{
+    bell(i*.036,f,-40,.01,.19-i*.026,.075);
+    bell(i*.036,f*2,-60,.006,.045,.03);
+   });
   }else if(key==='perfect'){
-   bell(.006,1710,100,.002,.06,.024);
-   bell(.008,2565,0,.005,.033,.026);
+   bell(.003,1710,100,.002,.095,.024);
+   bell(.005,2565,0,.005,.055,.026);
+   bell(.007,3420,0,.004,.03,.02);
   }else if(key==='restore'){
-   [831,1109,1661].forEach((f,i)=>bell(.055+i*.054,f,-36,.012,.095,.044));
+   [831,1109,1661].forEach((f,i)=>bell(.055+i*.054,f,-36,.012,.11,.044));
   }else{
    [523,392,262].forEach((f,i)=>bell(i*.101,f,35,.017,.151,.074));
@@ -2691,5 +2924,5 @@
  const at=AC.currentTime;
  const gain=AC.createGain();
- gain.gain.value=hitVolume/100*(kind==='good'?.71:kind==='great'?.89:1);
+ gain.gain.value=hitVolume/100*1.28*(kind==='good'?.71:kind==='great'?.89:1);
  // 横スライドは払った方向へ音も抜ける。
  let dest=sfxGain;
@@ -2708,11 +2941,27 @@
   if (!AC) return;
   [1046, 1318, 1568].forEach(function (f, i) {
-    tone({ freq: f, at: AC.currentTime + i * 0.06, dur: 0.16, gain: 0.055, harmonic: 0.45, sustain: 0.35, dest: sfxGain });
+    tone({ freq: f, at: AC.currentTime + i * 0.06, dur: 0.16, gain: 0.075, harmonic: 0.45, sustain: 0.35, dest: sfxGain });
+  });
+}
+/* PERFECT連続の節目（20/50/100…）に、ごく短い上昇シマーを重ねる。
+   ボーカルの隙間に入るよう小さく短く、節目が大きいほど少し高く。 */
+function sfxComboShimmer(streak) {
+  if (!AC || !hitVolume || muted) return;
+  var tier = streak >= 100 ? 2 : streak >= 50 ? 1 : 0;
+  var base = 1568 * Math.pow(2, tier * 2 / 12);
+  var level = 0.042 * hitVolume / 100;
+  [1, 1.26, 1.5, 2].forEach(function (ratio, i) {
+    tone({ freq: base * ratio, at: AC.currentTime + i * 0.042, dur: 0.24,
+           gain: level * (1 - i * 0.14), harmonic: 0.4, sustain: 0.3, dest: sfxGain });
   });
+  noise({ at: AC.currentTime, dur: 0.18, gain: 0.014 * hitVolume / 100,
+          filterType: "highpass", filterFreq: 7000, dest: sfxGain });
 }
 function sfxMiss() {
   if (!AC) return;
-  // 大きなブザーにせず、ローパスでくぐもらせた低い音だけにする。
-  tone({ freq: 164, slideTo: 92, at: AC.currentTime, dur: 0.22, gain: 0.045, type: "triangle", sustain: 0.4, filterFreq: 420, dest: sfxGain });
+  // 大きなブザーにせず、短いローカット鈍音で気づける程度に目立たせる。
+  var level = 0.4 + 0.6 * hitVolume / 100;
+  tone({ freq: 150, slideTo: 84, at: AC.currentTime, dur: 0.24, gain: 0.085 * level, type: "triangle", attack: 0.004, sustain: 0.4, filterFreq: 520, dest: sfxGain });
+  tone({ freq: 96, slideTo: 64, at: AC.currentTime, dur: 0.13, gain: 0.07 * level, type: "sine", attack: 0.003, sustain: 0.3, filterFreq: 300, dest: sfxGain });
 }
 /* 長押しの持続音。開始のプレス音とは別に、押している間だけ静かに鳴り続け、
@@ -2721,12 +2970,12 @@
 function sfxHoldStart(){
  if(!AC||!hitVolume||muted||holdVoice)return;
- const at=AC.currentTime,level=.042*hitVolume/100;
+ const at=AC.currentTime,level=.068*hitVolume/100;
  const gain=AC.createGain();
  gain.gain.setValueAtTime(.0001,at);
- gain.gain.exponentialRampToValueAtTime(level,at+.045);
+ gain.gain.exponentialRampToValueAtTime(level,at+.03);
  const filter=AC.createBiquadFilter();
- filter.type='lowpass';filter.frequency.value=1150;filter.Q.value=.6;
+ filter.type='lowpass';filter.frequency.value=1500;filter.Q.value=.6;
  gain.connect(filter);filter.connect(sfxGain);
- const oscs=[[330,'sine',1],[495,'sine',.42],[660,'triangle',.16]].map(function(spec){
+ const oscs=[[330,'sine',1],[495,'sine',.42],[660,'triangle',.16],[990,'sine',.08]].map(function(spec){
   const o=AC.createOscillator();o.type=spec[1];o.frequency.value=spec[0];
   const og=AC.createGain();og.gain.value=spec[2];
@@ -2734,5 +2983,5 @@
  });
  const lfo=AC.createOscillator();lfo.frequency.value=5.5;
- const lfoGain=AC.createGain();lfoGain.gain.value=level*.28;
+ const lfoGain=AC.createGain();lfoGain.gain.value=level*.34;
  lfo.connect(lfoGain);lfoGain.connect(gain.gain);lfo.start(at);
  holdVoice={gain:gain,oscs:oscs.concat(lfo)};
@@ -2745,6 +2994,6 @@
  try{
   v.gain.gain.cancelScheduledValues(at);
-  v.gain.gain.setTargetAtTime(.0001,at,.018);
-  v.oscs.forEach(function(o){try{o.stop(at+.09)}catch(e){}});
+  v.gain.gain.setTargetAtTime(.0001,at,.012);
+  v.oscs.forEach(function(o){try{o.stop(at+.07)}catch(e){}});
  }catch(e){}
 }
@@ -2920,5 +3169,5 @@
 var chart = [];
 var startAt = 0;
-var score, combo, maxCombo, counts, gauge, feverFromBeat, feverUntilBeat, feverVisualUntilBeat, lastBeat, missSpeechAt;
+var score, combo, maxCombo, perfectStreak, counts, gauge, feverFromBeat, feverUntilBeat, feverVisualUntilBeat, lastBeat, missSpeechAt;
 var shapeHits, shapeTotals, shapeLevel, maxShapeLevel, lastSection;
 var rings = [];
@@ -2995,5 +3244,5 @@
   clearTimeout(finishTimer);setLife(lifeMax,true);
   resetPose();
-  score = 0; combo = 0; maxCombo = 0;
+  score = 0; combo = 0; maxCombo = 0; perfectStreak = 0;
   counts = { perfect: 0, great: 0, good: 0, miss: 0 };
   gauge = 30; feverFromBeat = -1; feverUntilBeat = -1; feverVisualUntilBeat = -1; lastBeat = -99; missSpeechAt = -99;
@@ -3087,4 +3336,6 @@
     introSeen[n.type]++;
   });
+  guideUntil=chart.reduce((m,n)=>n.intro>=0?Math.max(m,n.endTime):m,0);
+  guidePhase='';
 
   resetStats();
@@ -3205,4 +3456,9 @@
 
   sfxHit(note.type,kind,dx);
+  if (kind === "perfect") {
+    perfectStreak++;
+    if (perfectStreak === 20 || perfectStreak === 50 || (perfectStreak >= 100 && perfectStreak % 50 === 0))
+      sfxComboShimmer(perfectStreak);
+  } else perfectStreak = 0;
   if(combo%10===0&&lives<lifeMax){setLife(lives+1);sfxHit('restore')}
   if (COMBO_LINES[combo]) { say(tr(COMBO_LINES[combo])); milestoneAt = songTime(); }
@@ -3223,5 +3479,5 @@
   note.holding = false;
   counts.miss++;
-  combo = 0;
+  combo = 0; perfectStreak = 0;
   settleFever(note);
   if (!feverActiveFor(note)) gauge = Math.max(0, gauge - 4);
@@ -3243,4 +3499,5 @@
 const drill=$('drill'),steps=Object.keys(guides);
 let finger=null,step=0,stepTimer=0,feedback=[],ripples=[],lastHint=null,stepOK=false,lastJudge=-10;
+let guideUntil=0,guidePhase='';
 function updateStep(){
  clearTimeout(stepTimer);finger=null;stepOK=false;
@@ -3348,5 +3605,5 @@
 }
 document.addEventListener('keydown',e=>{
- if(e.repeat||$('timingDialog').open||$('cast').open)return;
+ if(e.repeat||warm.open||$('timingDialog').open||$('cast').open)return;
  if((state==='playing'||drill.open)&&['Space','ArrowLeft','ArrowRight','ArrowUp'].includes(e.code)){
   e.preventDefault();
@@ -3651,5 +3908,5 @@
 function drawEdgeLines(g,w,h,cx,cy,fever,pulse){
  if(reducedMotion)return;
- const rush=rushShown;
+ const rush=Math.min(1.4,rushShown)*(combo<10&&!fever?.45:1);
  g.save();g.lineCap='round';
  for(let i=0;i<44;i++){
@@ -3658,6 +3915,6 @@
   const rr=.8+.32*q;
   const x1=cx+Math.cos(a)*w*.52*rr,y1=cy+Math.sin(a)*h*.52*rr;
-  const stretch=1+(.05+.11*rush)*(.4+q);
-  g.globalAlpha=(.05+.17*rush)*Math.sin(Math.PI*q)*(fever?1.25:1);
+  const stretch=1+(.036+.14*rush)*(.4+q);
+  g.globalAlpha=(.026+.22*rush)*Math.sin(Math.PI*q)*(fever?1.25:1);
   g.strokeStyle=['#ff8fbe','#7ff7e2','#ffe28a','#fff3fb'][i%4];
   g.lineWidth=1.4+(i%3)*.7;
@@ -3694,4 +3951,61 @@
 /* 冒頭ガイド: 各種別の最初の2ノーツだけ、形のそばに操作名と方向を出す。
    1回目ははっきり、2回目は薄く。それ以降は出さない。 */
+// Fixed timing hoop; only its outer frame changes with the existing SHAPE level.
+const hulls=[[4,-Math.PI/4,1.59],[3,-Math.PI/2,1.88],[5,-Math.PI/2,1.42],[10,-Math.PI/2,1.65]].map(([count,a,outer],i)=>{
+ const pts=Array.from({length:count},(_,j)=>{
+  const angle=a+j*tau/count,rad=i===3&&j%2?1.005:outer;
+  return [Math.cos(angle)*rad,Math.sin(angle)*rad];
+ });
+ const path=new Path2D(),mix=(a,b,v)=>a.map((x,n)=>x+(b[n]-x)*v);
+ path.moveTo(...mix(pts[0],pts[count-1],.5));
+ pts.forEach((p,j)=>{
+  const next=pts[(j+1)%count],last=pts[(j+count-1)%count],cut=[.18,.255,.14,.065][i];
+  path.lineTo(...mix(p,last,cut));path.quadraticCurveTo(...p,...mix(p,next,cut));
+ });
+ path.closePath();return path;
+});
+function outline(g,cx,cy,r,beat,fever,pulse){
+ const level=fever?4:shapeLevel;
+ if(!level)return;
+ const path=hulls[level-1],tint=['','#63ffe5','#ffd365','#e5a3ff','#ff87be'][level];
+ g.save();g.translate(cx,cy);
+ const k=r*(1+(reducedMotion?0:.022*pulse));
+ g.scale(k,k*.805);
+ let paint=tint;
+ if(fever||level===4){
+  const a=reducedMotion?0:beat*.27;
+  const x=Math.cos(a)*1.37,y=Math.sin(a)*1.37;
+  paint=g.createLinearGradient(-x,-y,x,y);
+  ['#ff498c','#ffc955','#fff5aa','#52ffdf','#77c6ff','#d598ff','#ff498c'].forEach((c,i)=>paint.addColorStop(i/6,c));
+ }
+ g.lineJoin='round';
+ for(const [s,w,a] of [['#130827',.11,.83],[paint,.105,.23],[paint,.048,.9],['#fffde9',.013,.8]]){
+  g.strokeStyle=s;g.lineWidth=w;g.globalAlpha=a;g.stroke(path)
+ }
+ g.restore();
+}
+function aurora(g,w,h,r,cx,cy,beat,pulse){
+ g.save();g.globalCompositeOperation='lighter';
+ for(let i of [-1,1]){
+  const x=i<0?0:w;
+  const glow=g.createRadialGradient(x,cy-r*.6,0,x,cy-r*.6,Math.min(w*.8,h*.65));
+  glow.addColorStop(0,i===1?'#0bc6cb':'#c72e93');glow.addColorStop(1,'#28034c00');
+  g.fillStyle=glow;g.globalAlpha=.36+.09*pulse;g.fillRect(0,0,w,h);
+ }
+ if(!reducedMotion){
+  g.translate(cx,cy);g.scale(1,.86);
+  for(let i=0;i<28;i++){
+   const a=i*tau/28+beat*.036,frac=(beat*.64+i*.381)%1;
+   const l=r*(1.35+frac*1.07);
+   g.globalAlpha=.31*Math.sin(Math.PI*frac);
+   g.fillStyle=['#ff92ef','#ffec9b','#a5ffff'][i%3];
+   g.beginPath();g.moveTo(l*Math.cos(a),l*Math.sin(a));
+   for(let s of [-1,1])g.lineTo((l+r*.84)*Math.cos(a+s*.018),(l+r*.84)*Math.sin(a+s*.018));
+   g.fill();
+  }
+ }
+ g.restore();
+}
+
 const GUIDE_TEXT={
  en:{tap:'TAP',hold:'HOLD',slide:'\u25C0 SLIDE \u25B6',star:'FLICK \u2191'},
@@ -3731,5 +4045,5 @@
  const frameDt=lastDrawNow<0?0:Math.min(.05,Math.max(0,now-lastDrawNow));lastDrawNow=now;
  rushShown+=(rushTarget()-rushShown)*Math.min(1,frameDt*2.6);
- if(!reducedMotion)warpClock+=frameDt*(.16+.30*rushShown);
+ if(!reducedMotion)warpClock+=frameDt*(.13+.42*rushShown);
  const fever=stage.classList.contains('fever');
  const pulse=reducedMotion?0:Math.pow((Math.cos(tau*beat)+1)*.5,4);
@@ -3737,4 +4051,5 @@
  const zoom=1+pulse*(fever?.016:.009); // 背景が拍でわずかに迫る
  g.save();g.drawImage(skyCache,cx-w*zoom/2,cy-h*zoom/2,w*zoom,h*zoom);
+ if(fever)aurora(g,w,h,r,cx,cy,beat,pulse);
  drawWarp(g,w,h,cx,cy);
  drawEdgeLines(g,w,h,cx,cy,fever,pulse);
@@ -3743,4 +4058,11 @@
  const n=nextNote(),k=n?.type||'tap',held=n?.holding,c=jewels[k][0];
  const dt=n?n.time-now:99;
+ // 冒頭ガイド中は下部の説明を控えめにし、終わったら消して視線を中央へ。
+ const phase=!n?'done':now<guideUntil||held?'guide':'settled';
+ if(phase!==guidePhase){
+  guidePhase=phase;
+  stage.classList.toggle('guiding',phase==='guide');
+  stage.classList.toggle('settled',phase==='settled');
+ }
  const stateKey=!n?'done':held?'held':k;
  if(lastHint!==stateKey){
@@ -3748,7 +4070,6 @@
   stage.style.setProperty('--tint',c);
   $('cueMain').textContent=!n?'FINISH!':held?tr('そのまま！'):tr(guides[k][0])+(language==='en'?'!':'！');
-  const hint=k==='slide'?tr('左か右に１回すべらせる'):k==='star'?tr('中央に来たら上へシュッ'):k==='tap'?tr('中央に来たら１回押す'):tr('中央に来たら押し続けよう');
-  const after=held&&chart[chart.indexOf(n)+1];
-  $('cueHelp').textContent=!n?tr('おつかれさま！'):held?tr('輪が満ちたら離す')+(after?tr('　次は')+tr(guides[after.type][0]):''):hint+(matchMedia('(pointer:coarse)').matches?'':'  ・  '+tr(hints[k]));
+  const hint=tr(({slide:'左か右、どちらかに1回',star:'上へ1回フリック',tap:'どこでもタップ',hold:'押したまま待つ'})[k]);
+  $('cueHelp').textContent=!n?tr('おつかれさま！'):held?tr('輪が満ちたら離す！'):hint+(matchMedia('(pointer:coarse)').matches?'':'  ·  '+tr(hints[k]));
   for(const v of legend)v.parentNode.classList.toggle('lit',!!n&&k===v.dataset.key);
  }
@@ -3764,4 +4085,6 @@
  g.restore();
  g.save();g.globalAlpha=.97+pulse*.03;
+ outline(g,cx,cy,r,beat,fever,pulse);
+ comboEl.classList.toggle("levelUp",combo>0&&now>=milestoneAt&&now-milestoneAt<1.12);
  const hoopScale=1+pulse*(fever?.03:.017);
  g.drawImage(hoop,cx-r0*hoopScale,cy-r0*hoopScale,2*r0*hoopScale,2*r0*hoopScale);g.restore();
@@ -3864,7 +4187,7 @@
   g.restore();
   // 冒頭ガイド。2回目は最前列に来たときだけ薄く出す。
-  if(v.intro>=0&&!v.holding&&(v.intro===0||front))
+  if(v.intro>=0&&!v.holding&&i===first&&delta<1.36&&delta>.10&&now-lastJudge>.21)
    drawGuideLabel(g,x,y,radius,r,v.type,v.intro,
-    clamp01(u/.1)*(v.intro===0?1:.72),w,h,now);
+    clamp01((delta-.1)/.09)*clamp01((1.36-delta)/.12)*(v.intro===0?1:.72),w,h,now);
  }
  if(held){
@@ -4041,4 +4364,5 @@
   cancelAnimationFrame(resultCountRaf);
   if(reducedMotion)return;
+  var wait=$('resultOverlay').classList.contains('duet')?820:0;
   var types=["tap","hold","slide","star"];
   if(failed){
@@ -4068,5 +4392,5 @@
     p.style.setProperty("--rot",((Math.random()*2-1)*540)+"deg");
     p.style.animationDuration=(2.5+Math.random()*1.4)+"s";
-    p.style.animationDelay=(Math.random()*.9)+"s";
+    p.style.animationDelay=(wait/1000+Math.random()*.9)+"s";
     layer.appendChild(p);
   }
@@ -4088,9 +4412,9 @@
   resultFxTimer=setTimeout(function(){
     Array.prototype.forEach.call(layer.querySelectorAll("i:not(.drift)"),function(n){n.remove()});
-  },5200);
-  var el=document.getElementById("resultScore"),target=Math.floor(score),t0=performance.now();
+  },5200+wait);
+  var el=document.getElementById("resultScore"),target=Math.floor(score),t0=performance.now()+wait;
   el.textContent="0000000";
   var tick=function(now){
-    var u=Math.min(1,(now-t0)/1150),e=1-Math.pow(1-u,3);
+    var u=clamp01((now-t0)/1150),e=1-Math.pow(1-u,3);
     el.textContent=String(Math.floor(target*e)).padStart(7,"0");
     if(u<1)resultCountRaf=requestAnimationFrame(tick);
```

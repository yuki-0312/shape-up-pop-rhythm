# 親指版を一時ディレクトリに組み立てる

[操作・確認結果](thumb.md)

元のファイルは [65af5ca](https://github.com/yuki-0312/shape-up-pop-rhythm/commit/65af5ca43f40e2bb20b3c0c35ad4956fedae1eb8) の index.html。音源とキャラはそのまま使用し、以下の差分でプレイ画面と入力方式を変更する。リポジトリのルートで実行すると現在の作業ツリーを変えずに試せる。

```bash
set -eu
work=$(mktemp -d)
git show 65af5ca43f40e2bb20b3c0c35ad4956fedae1eb8:index.html > "$work/index.html"
sed -n '/^```diff$/,/^```$/p' docs/design/thumb-source.md | sed '1d;$d' > "$work/thumb.diff"
(
 cd "$work"
 git apply --check thumb.diff
 git apply --whitespace=nowarn thumb.diff
 mv index.html ShapeUp-Thumb.html
 sha256sum ShapeUp-Thumb.html
)
printf '%s\n' "$work/ShapeUp-Thumb.html"
```

照合用 SHA-256 は `78cb2ce45430953414ed974e937a3528f7a2f72d76bd2e4d83e9b24e0b10f287`。

```diff
--- a/index.html
+++ b/index.html
@@ -5,7 +5,7 @@
 <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
 <meta name="color-scheme" content="dark" />
 <link rel="icon" href="data:," />
-<title>SHAPE UP! ぽっぷ☆リズム</title>
+<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード</title>
 
 <style>
 *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
@@ -393,6 +393,95 @@
  .gauge-wrap{bottom:7%}
 }
 
+#field,#drillPad{touch-action:none;-webkit-touch-callout:none}
+.startPair{display:grid;grid-template-columns:30% 1fr;gap:12px;align-items:center}
+#practice{border:2px solid #9965ce;background:#33194f;border-radius:15px;font-size:clamp(12px,3.5vw,16px);font-weight:900;height:calc(100% - 9px);box-shadow:0 4px #180829}
+#startBtn{letter-spacing:.04em}
+#startBtn:after,#startBtn:before{font-size:14px}
+#drill{width:min(92%,380px);padding:20px;--tint:var(--mint)}
+#drill::backdrop{background:#10091edb}
+#drillName{color:var(--tint);margin:6px 0}
+#drill #stepCount{color:var(--dim);letter-spacing:2px}
+#drillPic{width:min(120px,21dvh)}
+#drillPad{background:linear-gradient(155deg,#3c214e,#1d0e33);border:2px dashed var(--tint);height:min(150px,22dvh);display:grid;place-items:center;margin:16px 0 0;border-radius:20px;color:var(--tint);font-weight:900}
+#drillPad:active{border-style:solid}
+#drillMsg{font-size:14px}
+#drillExit{font-size:14px}
+#titleOverlay .headline h2{font-size:clamp(17px,4vw,27px)}
+#titleOverlay .inputhint{white-space:normal}
+#thumbArea,.nextUp,#prompt,#miniTrack{display:none;pointer-events:none;position:absolute;z-index:4;text-align:center;left:50%;transform:translateX(-50%)}
+.ingame #prompt{display:block;top:65%;font-size:clamp(20px,3.35dvh,33px);color:var(--tint);font-weight:1000;white-space:nowrap;letter-spacing:.04em;text-shadow:0 3px #1b0a34}
+#prompt small{display:block;font-size:clamp(11px,1.65dvh,16px);font-weight:700;color:white;letter-spacing:.03em;margin-top:.45dvh}
+.ingame #thumbArea{display:flex;align-items:center;justify-content:center;gap:14px;bottom:8.7%;height:14%;width:min(87%,500px);color:#fff;border:1.5px solid #ffffff3d;border-radius:36px;background:linear-gradient(120deg,#ffffff10,#fff1);box-shadow:inset 0 0 24px #ffffff08}
+#thumbArea b{font-size:clamp(12px,1.85dvh,18px);font-weight:800}
+#thumbArea small{display:block;font-size:clamp(10px,1.38dvh,14px);color:#d5c7ef;margin-top:4px}
+#thumbArea svg{height:min(55%,65px);color:var(--tint)}
+#thumbArea.active{background:color-mix(in srgb,var(--tint) 14%,transparent);border-color:var(--tint)}
+.ingame .nextUp{display:flex;align-items:center;gap:6px;top:23%;color:#d7ccea;font:900 clamp(10px,1.4dvh,14px) var(--num);letter-spacing:.13em;line-height:1;height:5.5%}
+.nextUp canvas{height:94%;aspect-ratio:1;background:#180c31;border-radius:50%;border:1px solid #ffffff57}
+.nextUp canvas+canvas{opacity:.76;height:80%}
+.ingame .judge-zone{top:11%;left:25%;width:50%}
+.ingame .judgment{font-size:clamp(20px,min(6vw,5dvh),48px)}
+.ingame .combo{font-size:clamp(17px,min(5vw,4dvh),38px)}
+.ingame .countdown.show{inset:11% auto auto 50%;transform:translateX(-50%);font-size:6dvh}
+.ingame .shape-badge,.ingame .fever-banner{top:4%;left:50%}
+.ingame #partner{width:min(29vw,46dvh);right:17%;bottom:23%;top:auto}
+.ingame .metrics,.ingame .gauge-wrap{width:min(23vw,265px)}
+.ingame .gauge-wrap{bottom:12%}
+.ingame{--tint:#ff539d;--side:30%;background:radial-gradient(ellipse at 50% 47%,#6b2475 0%,#2f1455 40%,#110824 93%)}
+.ingame.fever{background:radial-gradient(ellipse at 50% 47%,#9b345e,#441040 45%,#170527 88%)}
+.ingame #sky{top:30%}
+@media(max-width:930px),(max-aspect-ratio:1/1){
+ .ingame .metrics,.ingame .shape-badge,.ingame #partner strong{display:none}
+ .ingame #partner{width:min(32vw,16dvh);right:14%;top:11.3%;bottom:auto}
+ .ingame .judge-zone{left:7%;width:62%;top:12%}
+ .ingame .nextUp{left:38%;top:22.5%}
+ .ingame .gauge-wrap{width:55%;bottom:max(3.5%,env(safe-area-inset-bottom));left:22.5%}
+ .ingame .gauge-label{display:none}
+ .ingame .gauge{height:7px}
+ .ingame .fever-banner{top:4%;font-size:11px;letter-spacing:.04em;padding:4px 8px}
+ .ingame #miniTrack{display:block;top:4.7%;font-size:clamp(10px,2.7vw,14px);width:39%;white-space:nowrap;text-overflow:ellipsis;overflow:hidden;color:#e8dbff}
+ .ingame.fever #miniTrack{display:none}
+ .ingame .countdown.show{left:38%}
+ .ingame .hud{padding:13px 3vw 0}
+ .ingame .score-value{font-size:clamp(18px,5.4vw,24px)}
+ .ingame .score-label{font-size:10px}
+ .ingame .time-left{font-size:10px}
+ .ingame .icon-btn{width:38px;height:38px}
+}
+@media(max-height:660px){
+ .ingame .judge-zone{top:12.8%}
+ .ingame #partner{top:13%}
+ .ingame .nextUp{top:23%}
+ .ingame .combo{font-size:16px}
+ .ingame .judgment{font-size:19px}
+ #thumbArea small{margin-top:1px}
+ .ingame #prompt{font-size:17px}
+ .ingame #thumbArea{border-radius:22px}
+}
+@media(max-height:520px){
+ .ingame .metrics,.ingame #miniTrack,.ingame .shape-badge,.ingame .gauge-label{display:none}
+ .ingame .judge-zone,.ingame .countdown.show{top:29%;width:30%;left:1%}
+ .ingame .countdown.show{left:15%}
+ .ingame .nextUp{left:16%;top:50%;height:10%}
+ .ingame #partner{top:25%;width:min(30vw,43vh)}
+ .ingame #thumbArea{height:16%;bottom:6%;width:62%}
+ .ingame .gauge-wrap{bottom:2.3%;width:34%;left:33%}
+ .ingame .gauge{height:4px}
+ .ingame #prompt{top:64%}
+ .ingame #prompt small{font-size:10px}
+ #thumbArea small{display:none}
+ #drill{padding:10px}#drillPad{margin:6px 0 0}
+}
+@media(max-width:370px){
+ .ingame #miniTrack{width:34%;font-size:9px}
+ .ingame .icon-btn{width:33px;height:33px}
+ #startBtn:after,#startBtn:before{display:none}
+}
+.headline h2:first-child{letter-spacing:.02em;-webkit-text-stroke:0}
+.ingame .judge-zone .judgment{transition:opacity .09s}
+#drillPad{cursor:pointer}
+@media(max-height:520px){.ingame .judge-zone{top:32%}}
 </style>
 </head>
 <body>
@@ -400,7 +489,7 @@
   <section class="stage" id="stage" aria-label="SHAPE UP! ぽっぷ☆リズム">
     <div class="stars" id="stars"></div>
     <div class="dusk" aria-hidden="true"></div><div id="sky" aria-hidden="true"></div>
-    <canvas id="field" aria-label="プレイ画面。ノーツは奥から近づいて大きくなりながら丸から変形し、形によって叩き方が変わります"></canvas>
+    <canvas id="field" aria-label="輪が重なったらタップ、長押し、横スライド、上フリック"></canvas>
 
     <div class="progress"><div class="progress-fill" id="progressFill"></div></div>
 
@@ -442,12 +531,25 @@
      <div id="liveStats"><div class="perfect">PERFECT<b id="lperfect">0</b></div><div class="great">GREAT<b id="lgreat">0</b></div><div class="good">GOOD<b id="lgood">0</b></div><div class="miss">MISS<b id="lmiss">0</b></div></div>
     </div>
     <div id="speech" hidden></div>
+<div class="nextUp" id="forecast"><span>NEXT</span><canvas id="next1" width="104" height="104"></canvas><canvas id="next2" width="104" height="104"></canvas></div>
+<div id="miniTrack"></div>
+<div id="prompt"></div>
+<div id="thumbArea">
+ <svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15 23a13 13 0 1 1 21 0M20 36V15a5 5 0 0 1 10 0v14c2-5 9-4 9 1 3-4 9-2 9 2 4-3 9-1 9 4v5q0 10-8 17H28L10 38c-4-6 1-11 6-6l4 4Z"/></svg>
+ <div><b>輪が重なったら操作！</b><small id="thumbHelp"></small></div>
+</div>
+<dialog id="drill" class="panel panel-light" aria-label="親指の操作練習">
+ <p id="stepCount"></p><canvas id="drillPic" width="230" height="230"></canvas>
+ <h2 id="drillName"></h2><p id="drillMsg"></p>
+ <div id="drillPad"></div>
+ <form method="dialog"><button class="ghost-btn" id="drillExit">選曲にもどる</button></form>
+</dialog>
 <div class="countdown" id="countdown"></div>
 
     <dialog id="timingDialog" class="panel panel-light" aria-labelledby="adjTitle">
       <h2 id="adjTitle">音ズレ調整</h2>
       <div class="offset"><button id="less">−10</button><button id="resetAdj" aria-label="調整をゼロに戻す"></button><button id="more">＋10</button>
-      <small>音より先に枠に着くなら＋、遅いなら−<br>中央を押すと 0 ms に戻ります</small></div>
+      <small>音より先に輪が重なるなら＋、遅いなら−<br>中央を押すと 0 ms に戻ります</small></div>
       <form method="dialog"><button class="start-btn">決定</button></form>
     </dialog>
 <div class="overlay show" id="titleOverlay">
@@ -486,10 +588,11 @@
     <div class="sign">SUMIRE<span>★</span><small id="poseLabel">紫藤すみれ</small></div>
     <button id="showPose" aria-label="すみれのポーズを切り替え" title="タップでポーズをチェック"></button><b id="poseText" aria-live="polite"></b>
    </div>
-   <div class="tips"><div class="mini"><div><canvas class="mascot-canvas" width="100" height="100" data-type="tap"></canvas>タップ</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="hold"></canvas>長押し</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="slide"></canvas>移動先で</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="star"></canvas>ボーナス</div></div><div class="inputhint">枠に重なったらタップ！ <kbd>D</kbd> <kbd>F</kbd> <kbd>J</kbd> <kbd>K</kbd></div></div>
+   <div class="tips"><div class="mini"><div><canvas class="mascot-canvas" width="100" height="100" data-type="tap"></canvas>タップ</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="hold"></canvas>長押し</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="slide"></canvas>横スライド</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="star"></canvas>上フリック</div></div><div class="inputhint">白い輪と光の輪が重なったら、好きな場所で操作！
+</div></div>
   </div>
   <section class="picker">
-   <div class="headline"><h2>MUSIC <i>SELECT</i></h2><button id="openTiming" aria-haspopup="dialog">音ズレ調整 <b id="adjVal"></b></button></div>
+   <div class="headline"><h2>親指で <i>PLAY!</i></h2><button id="openTiming" aria-haspopup="dialog">音ズレ調整 <b id="adjVal"></b></button></div>
    <div class="albums" role="group" aria-label="曲の種類"><button id="albumV">ボーカル <b>04</b></button><button id="albumO">オリジナル <b>03</b></button></div>
    <div class="tracklist" role="group" aria-label="曲を選ぶ">
       <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div>
@@ -498,10 +601,10 @@
       <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div></div>
    <div class="prefs">
     <div class="lengths" id="lengths"><span>長さ</span><button data-cut="full">フル</button><button data-cut="short">サビ 約30秒</button></div>
-    <div id="diffSeg"><span>難易度</span><button data-diff="easy" aria-pressed="false">かんたん<small id="cnt-easy"></small></button><button data-diff="normal" aria-pressed="true">ふつう<small id="cnt-normal"></small></button></div>
+    <div id="diffSeg"><span>難易度</span><button data-diff="easy" aria-pressed="true">かんたん<small id="cnt-easy"></small></button><button data-diff="normal" aria-pressed="false">ふつう<small id="cnt-normal"></small></button></div>
    </div>
    <p id="playNotice" role="status"></p>
-   <button class="start-btn" id="startBtn">▶ スタート</button>
+   <div class="startPair"><button id="practice">操作練習</button><button class="start-btn" id="startBtn">▶ スタート</button></div>
   </section>
  </div>
 </div>
@@ -510,7 +613,7 @@
     <div class="overlay" id="pauseOverlay">
       <div class="panel panel-light">
         <h2>ひとやすみ…</h2>
-        <div class="offset"><b>ノーツのタイミング調整</b><br><button id="earlier">−10</button><button id="timing" aria-label="調整をゼロに戻す">0 ms</button><button id="later">＋10</button><small>音より先に枠に着くなら＋、遅いなら−<br>中央でリセット ／ 再開後から反映</small></div>
+        <div class="offset"><b>光の輪のタイミング調整</b><br><button id="earlier">−10</button><button id="timing" aria-label="調整をゼロに戻す">0 ms</button><button id="later">＋10</button><small>音より先に輪が重なるなら＋、遅いなら−<br>中央でリセット ／ 再開後から反映</small></div>
         <button class="start-btn" id="resumeBtn">▶ つづける</button>
         <button class="ghost-btn" id="restartBtn">↻ はじめから</button>
         <button class="ghost-btn" id="quitBtn">タイトルにもどる</button>
@@ -551,19 +654,7 @@
 
 <script>
 "use strict";
-/* ============================================================
-   SHAPE UP! ぽっぷ☆リズム
-   テーマ「SHAPE UP」= ノーツが奥から近づいて大きくなりながら
-   ● から変形し、完成した形が叩き方（判定）を決める音ゲー。
-   落下ではなく、手前に迫ってくる形。音も8bitではなく、
-   丸いポップなシンセ（サイン＋倍音のプラック、やわらかい
-   パッド、丸いベース）で鳴らす。
-     ● まる   : タップ
-     ■ しかく : 長押し（しっぽが届くまで押し続ける）
-     ▲ さんかく: 隣のターゲットへ移動する。移動先で判定
-     ★ ほし   : 判定ウィンドウが広く、ボーナス付き
-   曲の進行で形が解禁される（●→■40秒→▲80秒→★120秒）ので、
-   曲別の譜面は音源の再生位置と共通の時計で測る。 */
+/* ぽっぷ☆リズム 親指版。中央の形を見て、任意の位置で入力。 */
 var BPM=150, BEAT=60/BPM, FIRST_BEAT=.14, SONG_LEN=0;
 var WIN = { perfect: 0.065, great: 0.115, good: 0.17 };
 var STAR_WIN = { perfect: 0.095, great: 0.155, good: 0.235 }; // ★は判定が広い
@@ -1099,7 +1190,7 @@
    判定の時計は AudioContext.currentTime ひとつで、音源の再生開始
    （startAt）を基準にするので、ずれが出ない。一時停止は
    AudioContext ごと止めるので、再開しても音と判定が一緒に進む。 */
-let vocal=true,recordId=0,cut='full',offsetMs=0;
+let vocal=true,recordId=0,cut='short',offsetMs=0;
 let songBuffer=null,loadedKey='',want=0,previewSrc=null,loading=false,serial=Promise.resolve();
 const $=id=>document.getElementById(id);
 const rows=Array.from(document.querySelectorAll('.trackRow'));
@@ -1111,7 +1202,40 @@
 function active(){return vocal?vocals[recordId]:records[selected]}
 function identity(){return vocal?'V'+recordId:'O'+selected}
 function currentSpan(){return vocal?active()[cut]:{start:0,duration:66000*BEAT}}
+// Fold each simultaneous accent into one gesture, preserve song times, leave thumb recovery.
 function buildChart(diff){
+ const out=[],easy=diff==='easy',src=sourceChart(diff);
+ for(const a of src){
+  const n={...a},t=n.beat*BEAT;
+  if(n.type==='hold')n.durBeats=Math.min(n.durBeats,2);
+  const prev=out.at(-1);
+  if(prev){
+   const gap=t-prev.beat*BEAT;
+   if(gap<.01)continue;
+   // Keep paired taps on selected vocal accents. Give every gesture a longer lead.
+   const bar=Math.floor((n.beat+.08)/4),slot=Math.round(n.beat)%4;
+   const accent=vocal&&easy&&n.type==='tap'&&prev.type==='tap'&&(
+    recordId===1&&bar%4===3&&slot===1 ||
+    recordId===2&&bar%4===1&&slot===3 ||
+    recordId===3&&bar%4===3&&slot===3);
+   const min=easy&&!accent?.485:.319;
+   if(gap<min){
+    if(prev.type!=='tap'||n.type==='tap')continue;
+    out.pop();
+   }
+   const p=out.at(-1);
+   if(p&&p.type==='hold'){
+    const available=t-p.beat*BEAT-(easy?.32:.235);
+    if(available<.275)continue;
+    p.durBeats=Math.min(p.durBeats,available/BEAT);
+   }
+  }
+  out.push(n);
+ }
+ return out;
+}
+
+function sourceChart(diff){
   if(!vocal)return trioChart(diff);
   return currentSpan()[diff].map(([t,l,k,h,o])=>({
     beat:(t/1000-FIRST_BEAT)/BEAT,lane:l,type:({T:'tap',H:'hold',M:'slide',S:'star'})[k],
@@ -1140,6 +1264,7 @@
   });
   ['normal','easy'].forEach(d=>$('cnt-'+d).textContent=buildChart(d).length+' ノーツ');
   $('songGlyph').innerHTML=sleeve(vocal?recordId:selected);$('chipName').textContent=s.name;
+  $('miniTrack').textContent=s.name;
   $('chipTempo').textContent='BPM '+BPM+' ／ '+clock(SONG_LEN);
   updateTimeLeft(0);
 }
@@ -1277,7 +1402,7 @@
 /* ---------------- shape geometry (モーフィング用) ----------------
    全ての形を「頂点から時計回りに等間隔サンプルした20点」で表すと、
    点同士を補間するだけで ●→■/▲/★ の変形アニメーションになる。 */
-var SHAPE_PTS = 20;
+var SHAPE_PTS = 60;
 function resampleClosed(verts) {
   var segs = [], total = 0, i;
   for (i = 0; i < verts.length; i++) {
@@ -1368,10 +1493,10 @@
 
   /* 左上のツヤ */
   g.save();
-  g.translate(cx - r * 0.42, cy - r * (type === "slide" ? 0.18 : 0.52));
+  g.translate(cx - r * (type==="slide"?.21:.37), cy - r * (type==="slide"?.13:.51));
   g.rotate(-0.6);
   g.fillStyle = type === "hold" ? hexA(C_GOLD, 0.75) : hexA(C_MILK, 0.85);
-  g.beginPath(); g.ellipse(0, 0, r * 0.20, r * 0.09, 0, 0, Math.PI * 2); g.fill();
+  g.beginPath(); g.ellipse(0, 0, r * (type==="slide"?.115:.16), r * .065, 0, 0, Math.PI * 2); g.fill();
   g.restore();
 
   /* ほっぺの二本線 */
@@ -1440,8 +1565,8 @@
 
 /* ---------------- game state ---------------- */
 var state = "title"; // title | playing | paused | finished
-var difficulty = "normal";
-var approach = 2.15; // ノーツが奥から近づいてくる秒数（変形と接近を見せるため少し長め）
+var difficulty = "easy";
+
 var chart = [];
 var startAt = 0;
 var score, combo, maxCombo, counts, gauge, feverUntilBeat, lastBeat, missSpeechAt;
@@ -1451,12 +1576,6 @@
 var geo = { w: 0, h: 0, x0: 0, laneW: 0, hitY: 0, radius: 30, vpX: 0, vpY: 0 };
 var reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
 
-var SECTIONS = [
-  { at: 0,   type: "tap",   html: '<span class="quote">ぽん「いくよっ！」</span> <span class="g" style="color:' + C_PINK + '">●</span> <b>タップ！</b>', say: "●をタップだよ〜" },
-  { at: 40,  type: "hold",  html: '<span class="quote">とろん「もうちょっと〜」</span> <span class="g">■</span> <b>しっぽまで長押し！</b>', say: "■は長押し！しっぽが届くまで" },
-  { at: 80,  type: "slide", html: '<span class="quote">すい「こっちだよっ」</span> <span class="g" style="color:' + C_MINT + '">▲</span> <b>移動先でタップ！</b>', say: "▲は隣へ動くよ、追って！" },
-  { at: 120, type: "star",  html: '<span class="quote">きらり「おまけっ☆」</span> <span class="g" style="color:' + C_GOLD + '">★</span> <b>判定ひろめ＋ボーナス！</b>', say: "★は判定ひろいよ〜" }
-];
 
 function resize() {
   var dpr = Math.min(window.devicePixelRatio || 1, 2);
@@ -1466,41 +1585,12 @@
   canvas.style.width = w + "px";
   canvas.style.height = h + "px";
   ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
-  var lanesW = w>=760||w>=620&&h<=520?Math.min(690,w*.51,h*1.04):Math.min(550,w*.97);
-  HIT_RATIO=h<530?.79:.835;
-  stage.style.setProperty("--road",lanesW+"px");
-  geo = {
-    w: w, h: h,
-    x0: (w - lanesW) / 2,
-    laneW: lanesW / 4,
-    hitY: h * HIT_RATIO,
-    radius: Math.max(18,Math.min(40,h*.064,lanesW*.083)),
-    vpX: w / 2,          /* 消失点: ノーツはここら辺から生まれて手前に迫る */
-    vpY: h * (w>=760||w>=620&&h<=520?.308:.355)
-  };
+  geo={w,h};
 }
 window.addEventListener("resize", resize);
 resize();
 
-function laneCenterX(lane) { return geo.x0 + geo.laneW * (lane + 0.5); }
-function clamp01(x) { return Math.max(0, Math.min(1, x)); }
-/* 遠近: p=0 が奥（消失点付近）、p=1 が手前（ターゲット）。
-   位置は後半ほど速く迫り、大きさも後半でぐっと育つ。 */
-function depthT(p) { return Math.pow(clamp01(p), 1.35); }
-function laneXAt(lane, t) {
-  var topX = geo.vpX + (lane - 1.5) * geo.laneW * 0.245;
-  var bottomX = geo.x0 + geo.laneW * (lane + 0.5);
-  return topX + (bottomX - topX) * t;
-}
-function posFor(lane, p) {
-  var t = depthT(p);
-  return {
-    x: laneXAt(lane, t),
-    y: geo.vpY + (geo.hitY - geo.vpY) * t,
-    scale: 0.30 + 0.70 * Math.pow(clamp01(p), 1.45),
-    t: t
-  };
-}
+function clamp01(x){return Math.max(0,Math.min(1,x))}
 function songTime() { return AC ? AC.currentTime - startAt - offsetMs/1000 : -99; }
 function beatNowOf(now) { return (now - FIRST_BEAT) / BEAT; }
 
@@ -1514,8 +1604,7 @@
   chart.forEach(function (n) { shapeTotals[n.type]++; });
   shapeLevel = 0; maxShapeLevel = 0; lastSection = -1;
   rings = [];
-  lanePressAt = [-9e9, -9e9, -9e9, -9e9];
-  laneMissAt = [-9e9, -9e9, -9e9, -9e9];
+
   updateHud();
   updateShapeBadge(false);
   judgmentEl.textContent = ""; comboEl.textContent = "";
@@ -1538,15 +1627,6 @@
 }
 function say(text) { speechEl.textContent = text; }
 
-var bannerTimer = null;
-function showBanner(sec) {
-
-  document.getElementById("bannerText").innerHTML = sec.html;
-  drawMascotCanvas(document.getElementById("bannerMascot"), sec.type, false);
-  bannerEl.classList.add("show");
-  clearTimeout(bannerTimer);
-  bannerTimer = setTimeout(function () { bannerEl.classList.remove("show"); }, 1400);
-}
 
 function levelForCombo(c) {
   var lv = 0;
@@ -1582,8 +1662,8 @@
   if (!songBuffer) { requestStart(); return; }
   if (AC.state === "suspended") AC.resume();
   stopAllSources();
-  approach = difficulty === "easy" ? 2.4 : 2.15;
-  keyDown.fill(false);pointerLanes={};
+
+  finger=null;lastHint=null;feedback=[];ripples=[];lastJudge=-10;
   chart = buildChart(difficulty);
   $('resultRecord').textContent=active().name+" ／ "+labelMode()+" ／ "+(difficulty==='easy'?'かんたん':'ふつう');
   chart.forEach(function (n) {
@@ -1591,10 +1671,7 @@
     n.endTime = n.time + n.durBeats * BEAT;
     n.judged = false; n.holding = false; n.headKind = null; n.tickAt = 0;
   });
-  SECTIONS.forEach((sec,i)=>{
-    const n=chart.find(v=>v.type===sec.type);
-    sec.at=i&&n?Math.max(0,n.time-1.15):0;
-  });
+
   resetStats();
   resize();
   document.getElementById("titleOverlay").classList.remove("show");
@@ -1642,71 +1719,7 @@
   }
   comboEl.innerHTML = combo >= 2 ? combo + " <small>COMBO</small>" : "";
 }
-/* 判定エフェクト「はじける」: 成功した場所から輪を一度だけ広げる。
-   横はレーン幅46%以内、縦はノーツ半径1.75倍まで。 */
-function spawnRing(lane, kind) {
-  var spec = {
-    perfect: { color: C_GOLD, dur: 190, rx: 0.23, ry: 1.75, width: 5 },
-    great:   { color: C_MINT, dur: 145, rx: 0.20, ry: 1.45, width: 2.5 },
-    good:    { color: C_MILK, dur: 110, rx: 0.16, ry: 1.10, width: 3 },
-    hold:    { color: LANE_COLORS[lane], dur: 175, rx: 0.23, ry: 1.40, width: 4 }
-  }[kind];
-  if (!spec) return;
-  rings.push({
-    x: laneCenterX(lane), y: geo.hitY, kind: kind,
-    color: spec.color, dur: spec.dur, width: spec.width,
-    maxRx: geo.laneW * spec.rx, maxRy: geo.radius * spec.ry,
-    start: performance.now()
-  });
-}
-function drawRings() {
-  var nowMs = performance.now();
-  rings = rings.filter(function (r) { return nowMs - r.start < r.dur; });
-  rings.forEach(function (r) {
-    var t = (nowMs - r.start) / r.dur;
-    var e = 1 - Math.pow(1 - t, 2.2); // ease-out
-    var rx = r.maxRx * (0.35 + 0.65 * e);
-    var ry = r.maxRy * (0.35 + 0.65 * e);
-    ctx.save();
-    ctx.globalAlpha = 1 - t;
-    if (r.kind === "perfect") {
-      /* 中央の光 */
-      var glow = ctx.createRadialGradient(r.x, r.y, 0, r.x, r.y, ry);
-      glow.addColorStop(0, hexA(C_GOLD, 0.55 * (1 - t)));
-      glow.addColorStop(1, hexA(C_GOLD, 0));
-      ctx.fillStyle = glow;
-      ctx.beginPath();
-      ctx.ellipse(r.x, r.y, rx, ry, 0, 0, Math.PI * 2);
-      ctx.fill();
-      /* 小さな輝き6個 */
-      ctx.fillStyle = C_GOLD;
-      for (var i = 0; i < 6; i++) {
-        var ang = i / 6 * Math.PI * 2 + 0.5;
-        var sx = r.x + Math.cos(ang) * rx * 1.12;
-        var sy = r.y + Math.sin(ang) * ry * 1.05;
-        var sr = 3.2 * (1 - t * 0.5);
-        ctx.beginPath();
-        ctx.moveTo(sx, sy - sr * 1.8); ctx.lineTo(sx + sr * 0.55, sy - sr * 0.55);
-        ctx.lineTo(sx + sr * 1.8, sy); ctx.lineTo(sx + sr * 0.55, sy + sr * 0.55);
-        ctx.lineTo(sx, sy + sr * 1.8); ctx.lineTo(sx - sr * 0.55, sy + sr * 0.55);
-        ctx.lineTo(sx - sr * 1.8, sy); ctx.lineTo(sx - sr * 0.55, sy - sr * 0.55);
-        ctx.closePath(); ctx.fill();
-      }
-    }
-    ctx.strokeStyle = r.color;
-    ctx.lineWidth = r.width * (1 - t * 0.45);
-    ctx.lineJoin = "round";
-    ctx.beginPath();
-    if (r.kind === "hold") {
-      /* 四角い輪 */
-      ctx.rect(r.x - rx, r.y - ry, rx * 2, ry * 2);
-    } else {
-      ctx.ellipse(r.x, r.y, rx, ry, 0, 0, Math.PI * 2);
-    }
-    ctx.stroke();
-    ctx.restore();
-  });
-}
+
 var COMBO_LINES = { 10: "いいかんじ〜", 25: "その調子、その調子", 45: "すごいじゃん…！", 70: "ねむ気、とんだ" };
 
 function addScore(base) {
@@ -1715,7 +1728,7 @@
 }
 function addGauge(kind) {
   if (stage.classList.contains("fever")) return;
-  gauge += kind === "perfect" ? 1.1 : kind === "great" ? 0.75 : 0.45;  // 3分曲用にゆっくり溜まる
+  gauge += Math.max(1,115/chart.length)*(kind === "perfect" ? 1.1 : kind === "great" ? 0.75 : 0.45);
   if (gauge >= 100) {
     gauge = 100;
     feverUntilBeat = beatNowOf(songTime()) + 8;
@@ -1735,14 +1748,14 @@
   addGauge(kind);
   reactTo(kind);
   showJudgment(kind);
-  spawnRing(note.lane, kind);
+
   sfxHit(note.lane, kind === "perfect");
   if (COMBO_LINES[combo]) say(COMBO_LINES[combo]);
   updateShapeBadge(true);
   updateHud();
 }
 function judgeMiss(note, beatNow, label) {
-  laneMissAt[note.lane] = performance.now(); // バーだけ105ms色を変える
+  lastJudge=songTime(); // バーだけ105ms色を変える
   note.judged = true;
   note.holding = false;
   counts.miss++;
@@ -1753,131 +1766,125 @@
   sfxMiss();
   if (beatNow - missSpeechAt > 8) {
     say(note.type === "hold" ? "■は、はなさないで…" :
-        note.type === "slide" ? "▲は移動先で叩くよ" : "あ…");
+        note.type === "slide" ? "▲は左右どちらでもOK" : "あ…");
     missSpeechAt = beatNow;
   }
   updateShapeBadge(false);
   updateHud();
 }
-function completeHold(note) {
-  note.judged = true;
-  note.holding = false;
-  shapeHits.hold++;
-  addScore(500);
-  reactTo("great");
-  showJudgment("hold", "HOLD OK!");
-  spawnRing(note.lane, "hold");
-  sfxHit(note.lane, true);
-  updateHud();
-}
-function failHold(note, beatNow) {
-  /* 頭の判定を取り消してミスに変える */
-  if (note.headKind) counts[note.headKind]--;
-  judgeMiss(note, beatNow, "はなすのが早い!");
-}
-
-/* ---------------- input ---------------- */
-var keyDown = [false, false, false, false];
-var pointerLanes = {}; // pointerId -> lane
-function lanePressed(lane) {
-  if (keyDown[lane]) return true;
-  for (var id in pointerLanes) if (pointerLanes[id] === lane) return true;
-  return false;
-}
-var lanePressAt = [-9e9, -9e9, -9e9, -9e9];
-var laneMissAt = [-9e9, -9e9, -9e9, -9e9];
-function pressEdge(lane) {
-  if (state !== "playing" || !AC) return;
-  lanePressAt[lane] = performance.now(); // 空打ちでも足元のバーは反応する
-  var now = songTime();
-  if (now < -0.2) return;
-  var best = null, bestAbs = Infinity;
-  for (var i = 0; i < chart.length; i++) {
-    var n = chart[i];
-    if (n.judged || n.holding || n.lane !== lane) continue;
-    var diff = Math.abs(n.time - now);
-    if (diff < bestAbs) { bestAbs = diff; best = n; }
-    if (n.time - now > 0.3) break;
-  }
-  if (!best) return;
-  var win = winFor(best);
-  if (bestAbs > win.good) return; // 空打ちはノーペナルティ
-  var kind = bestAbs <= win.perfect ? "perfect" : bestAbs <= win.great ? "great" : "good";
-  if (best.type === "hold") {
-    best.holding = true;
-    best.headKind = kind;
-    best.tickAt = now;
-    judgeHit(best, kind);
-    showJudgment(kind, kind.toUpperCase() + " …");
-  } else {
-    best.judged = true;
-    shapeHits[best.type]++;
-    judgeHit(best, kind);
-  }
+const guides={tap:['タップ','ぽん、とひと押し'],hold:['長押し','輪が満ちるまで押す'],slide:['横スライド','左右どちらでもOK'],star:['上フリック','上にシュッと打ち上げる']};
+const hints={tap:'SPACE',hold:'SPACE 長押し',slide:'←  /  →',star:'↑'};
+const drill=$('drill'),steps=Object.keys(guides);
+let finger=null,step=0,stepTimer=0,feedback=[],ripples=[],lastHint=null,stepOK=false,lastJudge=-10;
+function updateStep(){
+ clearTimeout(stepTimer);finger=null;stepOK=false;
+ const type=steps[step];
+ $('stepCount').textContent=type?'練習   '+(step+1)+' / 4':'READY!';
+ $('drillPic').hidden=!type;
+ $('drillPad').hidden=!type;
+ $('drillExit').textContent=type?'選曲にもどる':'OK！  選曲にもどる';
+ $('drillMsg').textContent=type?guides[type][1]:'4つとも成功！ 本番は輪が重なった瞬間に。';
+ $('drillName').textContent=type?guides[type][0]:'いいかんじ！';
+ if(type){drawMascotCanvas($('drillPic'),type,true);$('drillPad').textContent='ここで試す';drill.style.setProperty('--tint',TYPE_COLOR[type])}
+}
+$('practice').onclick=()=>{stopPreview();step=0;updateStep();drill.showModal()};
+drill.onclose=()=>{clearTimeout(stepTimer);finger=null};
+function passStep(){
+ if(!drill.open||stepOK)return;
+ clearTimeout(stepTimer);stepOK=true;finger=null;
+ $('drillPad').textContent='★ OK!';stepTimer=setTimeout(()=>{step++;updateStep()},550);
+}
+function nextNote(){return chart.find(n=>!n.judged)}
+function gestureStart(id,x,y){
+ if(finger)return;
+ if(drill.open){
+  if(stepOK||step>=4)return;
+  const type=steps[step];finger={id,x,y,type};
+  if(type==='tap')passStep();
+  if(type==='hold'){$('drillPad').textContent='そのまま…';stepTimer=setTimeout(passStep,600)}
+  return;
+ }
+ if(state!=='playing')return;
+ const t=songTime();settle(t);
+ const n=nextNote();if(!n||n.holding)return;
+ const err=Math.abs(t-n.time),win=winFor(n);
+ const kind=err<=win.perfect?'perfect':err<=win.great?'great':'good';
+ ripples.push({x,y,t});
+ if(err>win.good&&!(n.grace>=t))return;
+ const f=finger={id,x,y,type:n.type,n,at:t,kind:n.headKind||kind};
+ if(n.type==='tap')hitOne(n,kind);
+ if(n.type==='hold'){
+  n.holding=true;n.headKind=f.kind;
+  showJudgment('hold','HOLD');lastJudge=t;
+  sfxHit(n.lane,false);reactTo('good');
+ }
 }
-function releaseEdge(lane) {
-  if (state !== "playing" || lanePressed(lane)) return;
-  var now = songTime();
-  chart.forEach(function (n) {
-    if (n.holding && n.lane === lane && now < n.endTime - 0.12) {
-      failHold(n, beatNowOf(now));
-    }
-  });
+function gestureMove(id,x,y){
+ const f=finger;
+ if(!f||id!==f.id||f.done)return;
+ const dx=x-f.x,dy=y-f.y;
+ const ok=f.type==='slide'?Math.abs(dx)>=18&&Math.abs(dx)>=Math.abs(dy)*.78:f.type==='star'&&dy<=-18&&-dy>=Math.abs(dx)*.78;
+ if(!ok)return;
+ f.done=true;
+ if(drill.open){passStep();return}
+ if(state==='playing'&&!f.n.judged&&songTime()-f.at<=.21)hitOne(f.n,f.kind,Math.sign(dx));
+}
+function gestureEnd(id,cancel=false){
+ const f=finger;if(!f||f.id!==id)return;
+ finger=null;
+ if(drill.open){clearTimeout(stepTimer);$('drillPad').textContent=guides[f.type][1];return}
+ if(state!=='playing'||f.n.judged)return;
+ if(f.n.holding){
+  if(songTime()>=f.n.endTime-.095)hitOne(f.n,f.kind);
+  else judgeMiss(f.n,beatNowOf(songTime()),'MISS');
+ }else if(!cancel&&f.type!=='tap'){
+  judgeMiss(f.n,beatNowOf(songTime()),'MISS');
+ }
 }
-function laneFromClientX(clientX) {
-  var rect = stage.getBoundingClientRect();
-  var x = clientX - rect.left;
-  var lane = Math.floor((x - geo.x0) / geo.laneW);
-  return (lane >= 0 && lane <= 3) ? lane : -1;
+function hitOne(n,kind,dx=0){
+ if(n.judged)return;
+ n.holding=false;n.judged=true;shapeHits[n.type]++;
+ if(n.type==='hold')addScore(500);
+ judgeHit(n,kind);
+ const t=songTime();
+ lastJudge=t;feedback.push({t,type:n.type,dx,kind});
+}
+function settle(t){
+ const n=nextNote();if(!n)return;
+ if(n.holding){
+  if(t>=n.endTime)hitOne(n,n.headKind);
+  return;
+ }
+ const moving=finger?.n===n&&!finger.done;
+ if(!(n.grace>=t)&&t>n.time+winFor(n).good&&(!moving||t>finger.at+.21))judgeMiss(n,beatNowOf(t),'MISS');
 }
-canvas.addEventListener("pointerdown", function (e) {
+for(const area of [canvas,$('drillPad')]){
+ area.addEventListener('pointerdown',e=>{
+  if(e.button!==0)return;e.preventDefault();
+  try{area.setPointerCapture(e.pointerId)}catch{}
+  gestureStart(e.pointerId,e.clientX,e.clientY);
+ });
+ area.addEventListener('pointermove',e=>gestureMove(e.pointerId,e.clientX,e.clientY));
+ area.addEventListener('pointerup',e=>{gestureMove(e.pointerId,e.clientX,e.clientY);gestureEnd(e.pointerId)});
+ for(const evt of ['pointercancel','lostpointercapture'])area.addEventListener(evt,e=>gestureEnd(e.pointerId,true));
+ area.addEventListener('contextmenu',e=>e.preventDefault());
+}
+document.addEventListener('keydown',e=>{
+ if(e.repeat||$('timingDialog').open)return;
+ if((state==='playing'||drill.open)&&['Space','ArrowLeft','ArrowRight','ArrowUp'].includes(e.code)){
   e.preventDefault();
-  var lane = laneFromClientX(e.clientX);
-  if (lane < 0) return;
-  pointerLanes[e.pointerId] = lane;
-  try { canvas.setPointerCapture(e.pointerId); } catch (err) {}
-  pressEdge(lane);
-});
-function pointerEnd(e) {
-  var lane = pointerLanes[e.pointerId];
-  if (lane == null) return;
-  delete pointerLanes[e.pointerId];
-  releaseEdge(lane);
-}
-canvas.addEventListener("pointerup", pointerEnd);
-canvas.addEventListener("pointercancel", pointerEnd);
-stage.addEventListener("contextmenu", function (e) { e.preventDefault(); });
-
-var KEYMAP = { d: 0, f: 1, j: 2, k: 3, arrowleft: 0, arrowdown: 1, arrowup: 2, arrowright: 3 };
-var KEY_LABELS = ["D", "F", "J", "K"];
-document.addEventListener("keydown", function (e) {
-  if ($("timingDialog").open) return;
-  var key = e.key.toLowerCase();
-  if (key in KEYMAP) {
-    if (e.repeat) return;
-    e.preventDefault();
-    keyDown[KEYMAP[key]] = true;
-    pressEdge(KEYMAP[key]);
-  } else if (key === "p" || key === "escape") {
-    if (state === "playing") pauseGame();
-    else if (state === "paused") resumeGame();
-  } else if (key === "m") {
-    toggleMute();
-  } else if ((key === " " || key === "enter") && state === "title") {
-    if (!e.repeat && document.activeElement.tagName !== "BUTTON") { e.preventDefault(); requestStart(); }
-  }
-});
-document.addEventListener("keyup", function (e) {
-  if ($("timingDialog").open) return;
-  var key = e.key.toLowerCase();
-  if (key in KEYMAP) {
-    keyDown[KEYMAP[key]] = false;
-    releaseEdge(KEYMAP[key]);
-  }
-});
-document.addEventListener("visibilitychange", function () {
-  if (document.hidden && state === "playing") pauseGame();
+  const k=e.code;
+  gestureStart(k,geo.w/2,geo.h*.84);
+  if(k!=='Space')gestureMove(k,geo.w/2+(k==='ArrowLeft'?-32:k==='ArrowRight'?32:0),geo.h*.84-(k==='ArrowUp'?32:0));
+  return;
+ }
+ if(drill.open)return;
+ if(e.code==='KeyP'||e.code==='Escape'){if(state==='playing')pauseGame();else if(state==='paused')resumeGame()}
+ if(e.code==='KeyM')toggleMute();
+ if((e.code==='Space'||e.code==='Enter')&&state==='title'&&document.activeElement.tagName!=='BUTTON'){e.preventDefault();requestStart()}
 });
+document.addEventListener('keyup',e=>gestureEnd(e.code));
+document.addEventListener('visibilitychange',()=>{if(document.hidden&&state==='playing')pauseGame()});
 
 /* ---------------- update ---------------- */
 function update() {
@@ -1898,14 +1905,6 @@
     
   }
 
-  /* 形の解禁バナー */
-  SECTIONS.forEach(function (sec, i) {
-    if (now >= sec.at && lastSection < i) {
-      lastSection = i;
-      showBanner(sec);
-      say(sec.say);
-    }
-  });
 
   if (stage.classList.contains("fever")) {
     gauge = Math.max(0, (feverUntilBeat - beatNow) / 8 * 100);
@@ -1913,85 +1912,110 @@
     updateHud();
   }
 
-  for (var i = 0; i < chart.length; i++) {
-    var n = chart[i];
-    if (n.judged) continue;
-    if (n.holding) {
-      if (now >= n.endTime) { completeHold(n); continue; }
-      if (now - n.tickAt >= 0.1) {           // 長押し中は少しずつ加点
-        n.tickAt = now;
-        score += 30 * (stage.classList.contains("fever") ? 2 : 1);
-        updateHud();
-      }
-      continue;
-    }
-    if (now - n.time > winFor(n).good) judgeMiss(n, beatNow);
-  }
-
+  settle(now);
   progressFill.style.width = Math.max(0, Math.min(100, now / SONG_LEN * 100)) + "%";
   updateTimeLeft(now);
   if (now >= SONG_LEN + 0.25) finishGame();
 }
 
 /* ---------------- rendering ---------------- */
-function drawLanes(beatNow){
- const {vpY:y,hitY:bottom,laneW:w,w:width,h}=geo;
- const fever=stage.classList.contains('fever');
- const x=(i,t)=>width*.5+(i-2)*w*(.245+.755*t);
- const Y=t=>y+(bottom-y)*t;
- const edge=(h-y)/(bottom-y);
- const path=(i,j,a,b)=>{
-   ctx.beginPath();ctx.moveTo(x(i,a),Y(a));ctx.lineTo(x(j,a),Y(a));ctx.lineTo(x(j,b),Y(b));ctx.lineTo(x(i,b),Y(b));ctx.closePath();
- };
- const line=(x1,y1,x2,y2,c,l)=>{
-  ctx.strokeStyle=c;ctx.lineWidth=l;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.stroke();
- };
- ctx.save();
- let halo=ctx.createRadialGradient(geo.vpX,y,0,geo.vpX,y,w*1.65);
- halo.addColorStop(0,fever?'#ffcb6488':'#ff53ac77');halo.addColorStop(1,'#46209100');
- ctx.fillStyle=halo;ctx.fillRect(0,0,width,h);
- path(0,4,0,edge);ctx.fillStyle='#0c0922ec';ctx.fill();
- for(let i=0;i<4;i++){
-  const c=LANE_COLORS[i];path(i,i+1,0,edge);
-  const g=ctx.createLinearGradient(0,y,0,bottom);
-  g.addColorStop(0,hexA(c,.045));g.addColorStop(1,hexA(c,lanePressed(i)?.35:.11));
-  ctx.fillStyle=g;ctx.fill();
-  const lapse=performance.now()-lanePressAt[i];
-  if(lapse<150&&!reducedMotion){
-   const t=1-lapse/150;path(i,i+1,.66,1);
-   const flash=ctx.createLinearGradient(0,Y(.66),0,bottom);
-   flash.addColorStop(0,hexA(c,0));flash.addColorStop(1,hexA(c,t*.44));ctx.fillStyle=flash;ctx.fill();
+function drawPulse(now,beat){
+ const w=geo.w,h=geo.h,cx=w/2,cy=h*.468;
+ const r=Math.min(h*.116,w*.276),g=ctx,tau=Math.PI*2;
+ const n=nextNote(),k=n?.type||'star',c=TYPE_COLOR[k];
+ const held=n?.holding,dt=n?n.time-now:5;
+ const waiting=finger?.n===n&&n&&!held;
+ const id=n?chart.indexOf(n):-1;
+ const charge=held?clamp01((now-n.time)/(n.endTime-n.time)):0;
+ const phase=beat-Math.floor(beat);
+ const label=id+':'+!!held+':'+!!waiting;
+ if(label!==lastHint){
+  lastHint=label;
+  stage.style.setProperty('--tint',c);
+  $('prompt').innerHTML=!n?'FINISH!':held?'そのまま！<small>輪が満ちたら離してね</small>':
+    guides[k][0]+'<small>'+guides[k][1]+'</small>';
+  $('thumbHelp').textContent=matchMedia('(pointer:coarse)').matches?'好きな場所で操作OK':n?'キーでも遊べる　'+hints[k]:'おつかれさま！';
+  for(let i=1;i<=2;i++){
+   const v=$('next'+i),m=id>=0&&chart[id+i];
+   v.style.visibility=m?'visible':'hidden';if(m)drawMascotCanvas(v,m.type,true);
   }
+  $('forecast').style.visibility=id>=0&&chart[id+1]?'visible':'hidden';
+ }
+ $('thumbArea').classList.toggle('active',!!finger);
+ const ring=(radius,col,width,start=-Math.PI*.5,extent=tau)=>{
+  g.beginPath();g.arc(cx,cy,radius,start,start+extent);g.strokeStyle=col;g.lineWidth=width;g.stroke();
+ };
+ g.save();g.lineCap='round';
+ const glow=g.createRadialGradient(cx,cy,r*.6,cx,cy,r*1.62);
+ glow.addColorStop(0,hexA(c,.35));glow.addColorStop(1,hexA(c,0));
+ g.fillStyle=glow;g.fillRect(cx-r*1.65,cy-r*1.65,r*3.3,r*3.3);
+ g.beginPath();g.arc(cx,cy,r,0,tau);g.fillStyle='#130c2d';g.fill();
+ for(let i=0;i<60;i++){
+  const a=i*tau/60;
+  const m=i%5===0, v=1.13+(m?.085:.025)+(reducedMotion?0:.036*Math.cos(a*8+phase*tau));
+  g.beginPath();g.moveTo(cx+Math.cos(a)*r*1.105,cy+Math.sin(a)*r*1.105);
+  g.lineTo(cx+Math.cos(a)*r*v,cy+Math.sin(a)*r*v);
+  g.lineWidth=m?3:1.5;g.strokeStyle=hexA(c,m?.72:.35);g.stroke();
  }
- for(let i=0;i<=4;i++){
-  const outer=i===0||i===4;
-  if(outer){ctx.shadowColor=fever?C_GOLD:C_PINK;ctx.shadowBlur=10}
-  line(x(i,0),y,x(i,edge),h,outer?(fever?'#ffcf71':'#c78dff'):'#eedbff45',outer?2.6:1.4);
-  ctx.shadowBlur=0;
-  if(outer){
-   const j=i===0?-.085:4.085;
-   line(x(j,0),y,x(j,edge),h,fever?'#ffe57c99':'#ff65c993',1.6);
+ ring(r,'#fff9ff',3);
+ if(n){
+  const prev=chart[id-1],start=Math.max(n.time-BEAT*2.3,(prev?.endTime??-9)+.03);
+  const u=clamp01(dt/Math.max(.16,n.time-start));
+  const radius=r*(1+u*.46);
+  g.save();g.shadowBlur=13;g.shadowColor=c;
+  if(held){
+   ring(r,hexA(c,.27),11);ring(r,C_GOLD,10,-Math.PI/2,charge*tau);
+  }else{
+   ring(radius,c,dt<=.055?9:5);
+   if(dt<.065&&dt>-.11)ring(r,'white',3);
+  }
+  g.restore();
+  const dtPop=now-(feedback.at(-1)?.t??-10);
+  const pulse=reducedMotion?0:.04*Math.cos(phase*tau)-.2*(1-clamp01(dtPop/.13));
+  const base=r*(k==='slide'||k==='star'?.76:k==='hold'?.62:.65);
+  const squeeze=held?.18*Math.sin(Math.PI*charge):0;
+  g.save();g.translate(cx,cy);g.scale(1+squeeze,1-squeeze);
+  drawMascotFace(g,0,0,base*(1+pulse),k,true);g.restore();
+  if((k==='slide'||k==='star')&&!held){
+   const dirs=k==='slide'?[0,Math.PI]:[-Math.PI/2];
+   for(const a of dirs){
+    g.save();g.translate(cx,cy);g.rotate(a);
+    g.strokeStyle=c;g.lineWidth=Math.max(3,r*.045);
+    for(const z of [.80,.90]){
+     g.beginPath();g.moveTo(r*(z-.055),-r*.09);g.lineTo(r*z,0);g.lineTo(r*(z-.055),r*.09);g.stroke();
+    }
+    g.restore();
+   }
   }
  }
- for(let j=0;j<5;j++){
-  const t=depthT((j+(reducedMotion?0:beatNow-Math.floor(beatNow)))/5);
-  line(x(0,t),Y(t),x(4,t),Y(t),'#ebdeff20',1+t);
+ feedback=feedback.filter(f=>now-f.t<.31);
+ for(const f of feedback){
+  const u=clamp01((now-f.t)/.31),color=TYPE_COLOR[f.type];g.save();
+  g.globalAlpha=1-u;
+  ring(r*(1+(reducedMotion?0:.45*u)),color,5*(1-u));
+  if(!reducedMotion){
+   if(f.type==='slide'||f.type==='star'){
+    const flight=1-(1-u)**2;
+    const xp=f.type==='slide'?cx+f.dx*r*(.51+flight*1.22):cx;
+    const yp=cy-r*(f.type==='star'?.50+1.32*flight:.16*Math.sin(u*Math.PI));
+    g.save();g.translate(xp,yp);g.rotate(u*(f.dx||1)*2.4);
+    drawMascotFace(g,0,0,r*(.36-.2*u),f.type,true);g.restore();
+   }
+   for(let i=0;i<12;i++){
+    const a=tau*i/12+.1,m=r*(1.09+u*(.32+.18*(i%2)));
+    const x=cx+Math.cos(a)*m+(f.type==='slide'?f.dx*r*u*.49:0),y=cy+Math.sin(a)*m-(f.type==='star'?r*u*.75:0);
+    drawShape(x,y,r*(i%2?.038:.073),'star',1,u*2,i%2?color:C_GOLD);
+   }
+  }
+  g.restore();
  }
- ctx.shadowBlur=14;ctx.shadowColor=C_PINK;
- line(x(0,1)-5,bottom,x(4,1)+5,bottom,'white',3);
- line(x(0,0)-3,y,x(4,0)+3,y,'#ffc1f8',2);
- ctx.restore();
-}
-function drawFootBars(){
- const now=performance.now();
- for(let l=0;l<4;l++){
-  const down=lanePressed(l),c=LANE_COLORS[l],w=geo.laneW*.63,h=down?11:7;
-  const x=laneCenterX(l)-w/2,y=geo.hitY+geo.radius+12+(now-lanePressAt[l]<95?3:0);
-  ctx.save();
-  ctx.fillStyle=now-laneMissAt[l]<105?C_PINK:c;ctx.shadowColor=c;ctx.shadowBlur=down?14:4;
-  ctx.beginPath();if(ctx.roundRect)ctx.roundRect(x,y,w,h,h/2);else ctx.rect(x,y,w,h);ctx.fill();
-  ctx.restore();
+ ripples=ripples.filter(v=>now-v.t<.22);
+ for(const p of ripples){
+  const v=clamp01((now-p.t)/.22);
+  g.beginPath();g.arc(p.x,p.y,reducedMotion?15:11+v*42,0,tau);g.lineWidth=3;g.strokeStyle=hexA('#ffffff',.65*(1-v));g.stroke();
  }
+ g.restore();
+ judgmentEl.style.opacity=now-lastJudge>.64?'0':'1';
 }
 
 function hexA(hex, alpha) {
@@ -1999,180 +2023,12 @@
   return "rgba(" + r + "," + g + "," + b + "," + alpha + ")";
 }
 
-/* 判定枠は「次に来るノーツの形」に変形して叩き方を予告する（切替約85ms）。
-   枠はノーツより先に描き、上から塗らない。■押下中は太い枠で支える。 */
-var receptorState = [0, 1, 2, 3].map(function () {
-  return { type: "tap", from: "tap", morph: 1 };
-});
-var lastDtSec = 0.016;
-function drawReceptors(now, beatNow) {
-  var beatPhase = beatNow - Math.floor(beatNow);
-  var pulse = (state === "playing" && !reducedMotion) ? 1 + 0.07 * Math.exp(-beatPhase * 5) : 1;
-  for (var lane = 0; lane < 4; lane++) {
-    var nextType = "tap";
-    var holdingHere = false;
-    if (state === "playing" || state === "paused") {
-      for (var i = 0; i < chart.length; i++) {
-        var n = chart[i];
-        if (n.holding && n.lane === lane) holdingHere = true;
-        if (!n.judged && n.lane === lane && n.time >= now - 0.25) { nextType = n.type; break; }
-      }
-    }
-    var rs = receptorState[lane];
-    if (rs.type !== nextType) { rs.from = rs.type; rs.type = nextType; rs.morph = 0; }
-    rs.morph = Math.min(1, rs.morph + lastDtSec / 0.085);
-    var pressed = lanePressed(lane);
-    var cx = laneCenterX(lane);
-    var r = (geo.radius + 6) * pulse * (pressed ? 1.06 : 1);
-    var from = SHAPES[rs.from], to = SHAPES[rs.type];
-    ctx.beginPath();
-    for (var j = 0; j < SHAPE_PTS; j++) {
-      var x = from[j][0] + (to[j][0] - from[j][0]) * rs.morph;
-      var y = from[j][1] + (to[j][1] - from[j][1]) * rs.morph;
-      var px = x * r + cx, py = y * r + geo.hitY;
-      if (j === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
-    }
-    ctx.closePath();
-    ctx.save();
-    ctx.shadowColor=LANE_COLORS[lane];ctx.shadowBlur=pressed||holdingHere?22:9;
-    ctx.fillStyle = pressed ? hexA(LANE_COLORS[lane], 0.29) : hexA(C_NIGHT, 0.55);
-    ctx.fill();
-    ctx.restore();
-    ctx.strokeStyle = LANE_COLORS[lane];
-    ctx.lineWidth = holdingHere ? 8 : 4.5;
-    ctx.lineJoin = "round";
-    ctx.stroke();
-    drawShape(cx, geo.hitY, r * 0.34, rs.type, 1, 0,
-              pressed ? C_NIGHT : hexA(LANE_COLORS[lane], 0.85), null);
-    if (!window.matchMedia("(pointer: coarse)").matches) {
-      ctx.fillStyle = hexA(C_MILK, 0.8);
-      ctx.font = "800 14px 'Baloo 2', sans-serif";
-      ctx.textAlign = "center";
-      ctx.fillText(KEY_LABELS[lane], cx, geo.hitY + geo.radius + (geo.h<520?35:46));
-    }
-  }
-}
-
-function noteDrawPos(n, now) {
-  /* 戻り値: {x, y, morph, rot, scale, dt, p}。
-     p は接近の進み具合（0=奥で小さい … 1=手前でターゲットと重なる）。 */
-  var dt = n.time - now;
-  var p = n.holding ? 1 : clamp01(1 - dt / approach);
-  var morph = smoothstep(0.06, 0.42, p);   // 奥で小さいうちに形が決まる
-  var laneFloat = n.lane;
-  var rot = 0;
-  if (n.type === "slide" && n.originLane >= 0) {
-    /* ▲は隣のターゲット側から迫りながら横へ滑り、判定0.65秒前に定位置へ */
-    var slideStart = difficulty === "easy" ? 1.55 : 1.35;
-    var slideEnd = difficulty === "easy" ? 0.8 : 0.65;
-    var t = easeInOut(clamp01((slideStart - dt) / (slideStart - slideEnd)));
-    laneFloat = n.originLane + (n.lane - n.originLane) * t;
-    rot = n.dir * 0.38 * Math.sin(t * Math.PI) + n.dir * 0.18 * (1 - t);
-  }
-  if (n.type === "star" && !reducedMotion) rot = Math.sin(now * 6 + n.beat) * 0.14;
-  var pos = posFor(laneFloat, p);
-  if (n.holding) { pos.x = laneCenterX(n.lane); pos.y = geo.hitY; pos.scale = 1; }
-  return { x: pos.x, y: pos.y, morph: morph, rot: rot, scale: pos.scale, dt: dt, p: p };
-}
-
-function drawNotes(now) {
-  var fever = stage.classList.contains("fever");
-  /* 奥のノーツから描く（手前の大きいノーツが上に重なる） */
-  var visible = chart.filter(function (n) {
-    if (n.judged) return false;
-    var dt = n.time - now;
-    return n.holding || (dt <= approach && dt >= -0.25);
-  }).sort(function (a, b) { return (b.time - now) - (a.time - now); });
-
-  visible.forEach(function (n) {
-    var pos = noteDrawPos(n, now);
-    ctx.save();
-    ctx.globalAlpha = n.holding ? 1 : smoothstep(0, 0.10, pos.p);
-
-    /* ■ 長押しのしっぽ（奥へ細くなるリボン） */
-    if (n.type === "hold") {
-      var tailP = clamp01(1 - (n.endTime - now) / approach);
-      var tail = posFor(n.lane, tailP);
-      var headW = geo.radius * 0.95 * pos.scale;
-      var tailW = geo.radius * 0.95 * tail.scale;
-      var dx = pos.x - tail.x, dy = pos.y - tail.y;
-      var len = Math.hypot(dx, dy) || 1;
-      var px = -dy / len, py = dx / len;
-      var ribbon = ctx.createLinearGradient(tail.x, tail.y, pos.x, pos.y);
-      ribbon.addColorStop(0, hexA(LANE_COLORS[n.lane], 0.16));
-      ribbon.addColorStop(1, hexA(LANE_COLORS[n.lane], n.holding ? 0.78 : 0.52));
-      ctx.fillStyle = ribbon;
-      ctx.beginPath();
-      ctx.moveTo(tail.x + px * tailW / 2, tail.y + py * tailW / 2);
-      ctx.lineTo(pos.x + px * headW / 2, pos.y + py * headW / 2);
-      ctx.lineTo(pos.x - px * headW / 2, pos.y - py * headW / 2);
-      ctx.lineTo(tail.x - px * tailW / 2, tail.y - py * tailW / 2);
-      ctx.closePath();
-      ctx.fill();
-      ctx.strokeStyle = hexA(C_MILK, 0.5);
-      ctx.lineWidth = 2;
-      ctx.setLineDash([6, 7]);
-      ctx.stroke();
-      ctx.setLineDash([]);
-      /* しっぽの終わりにも■（奥なので小さい） */
-      if (tailP > 0.03) {
-        drawShape(tail.x, tail.y, geo.radius * tail.scale * 0.85, "hold", 1, 0,
-                  LANE_COLORS[n.lane], C_NIGHT, Math.max(2, 3.5 * tail.scale));
-        drawShape(tail.x, tail.y, geo.radius * tail.scale * 0.30, "hold", 1, 0, C_NIGHT, null);
-      }
-    }
-
-    /* ▲ 移動先へのガイド */
-    if (n.type === "slide" && n.originLane >= 0 && pos.dt > 0.55) {
-      ctx.save();
-      ctx.strokeStyle = hexA(LANE_COLORS[n.lane], 0.75); // 行き先の色を保つ点線
-      ctx.lineWidth = 3;
-      ctx.lineCap = "round";
-      ctx.setLineDash([1, 9]);
-      ctx.beginPath();
-      ctx.moveTo(pos.x, pos.y);
-      ctx.lineTo(laneCenterX(n.lane), geo.hitY);
-      ctx.stroke();
-      ctx.restore();
-    }
-
-    var fill = n.type === "star" ? C_GOLD : LANE_COLORS[n.lane]; // ●■▲は行き先レーン色、★は全レーンでゴールド
-    var r = geo.radius * pos.scale * (n.type === "star" ? 1.12 : 1);
-    ctx.save();
-    ctx.shadowColor = fever ? C_GOLD : hexA(C_NIGHT, 0.5);
-    ctx.shadowBlur = (fever ? 22 : 14) * pos.scale;
-    ctx.shadowOffsetY = 6 * pos.scale;
-    drawShape(pos.x, pos.y, r, n.type, pos.morph, pos.rot, fill,
-              C_NIGHT, Math.max(2.5, 4 * pos.scale));
-    ctx.restore();
-    /* 内側の小さな同形マークは夜色（顔は載せない） */
-    drawShape(pos.x, pos.y, r * 0.36, n.type, pos.morph, pos.rot, C_NIGHT, null);
-    if (n.holding) {
-      drawShape(pos.x, pos.y, r * 1.18, "hold", 1, 0, null, C_MILK, 4);
-    }
-    ctx.restore();
-  });
-}
-
-
-var lastFrameMs = 0;
-function frame(ms) {
-  requestAnimationFrame(frame);
-  var dtSec = Math.min(0.05, (ms - lastFrameMs) / 1000 || 0.016);
-  lastFrameMs = ms;
-  lastDtSec = state === "paused" ? 0 : dtSec;
-  if (state !== "playing") return;
-  if (state === "playing") update();
-  var now = (state === "playing" || state === "paused" || state === "finished") ? songTime() : -99;
-  var beatNow = beatNowOf(now);
-  ctx.clearRect(0, 0, geo.w, geo.h);
-  dance(now,beatNow);
-
-  drawLanes(beatNow);
-  drawFootBars();
-  drawReceptors(now, beatNow); // 判定枠はノーツより先に描く
-  if (state === "playing" || state === "paused") drawNotes(now);
-  drawRings();
+function frame(){
+ requestAnimationFrame(frame);
+ if(state!=="playing")return;
+ update();
+ const t=songTime(),beat=beatNowOf(t);
+ ctx.clearRect(0,0,geo.w,geo.h);dance(t,beat);drawPulse(t,beat);
 }
 requestAnimationFrame(frame);
 
@@ -2194,7 +2050,7 @@
   document.getElementById("resultComment").textContent =
     rank === "S" ? "すみれ、びっくりして目が覚めた…！" :
     rank === "A" ? "形の読み分け、ばっちりだったよ〜" :
-    rank === "B" ? "いい感じ。▲の移動先、見えてきた？" :
+    rank === "B" ? "いい感じ。横スライド、慣れてきた？" :
                    "おつかれさま…プリン食べよ";
   var reached = SHAPE_LEVELS[maxShapeLevel];
   document.getElementById("resultShape").innerHTML =
@@ -2223,6 +2079,8 @@
 }
 function pauseGame() {
   if (state !== "playing" || !AC) return;
+  if(finger?.n&&!finger.n.judged)finger.n.suspended=true;
+  finger=null;
   state = "paused";
   AC.suspend();
   document.getElementById("pauseOverlay").classList.add("show");
@@ -2231,6 +2089,18 @@
   if (state !== "paused") return;
   document.getElementById("pauseOverlay").classList.remove("show");
   state = "playing";
+  const n=nextNote();
+  if(n?.suspended){
+   delete n.suspended;
+   if(n.holding){
+    n.holding=false;
+    n.grace=songTime()+.28;
+    if(n.endTime<=n.grace)n.endTime=n.grace;
+    showJudgment("hold","もう一度押す");
+    lastJudge=songTime();
+   }
+   else n.grace=songTime()+.25;
+  }
   AC.resume();
 }
 function toTitle() {
```

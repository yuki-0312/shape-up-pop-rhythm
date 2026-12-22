# ボーカル版の再現手順

[試遊メモ](vocal.md) ・ [固定譜面](vocal-charts.md)

リポジトリのルートで、以下の Python コードを一時ファイルに保存し、`python3 /tmp/rebuild.py /path/to/mp3-folder` のように4曲が入ったフォルダーを指定して実行する。Git の履歴から試作用のディレクトリに前回の Trio を復元して、次の差分と譜面を組み込む。現在の作業ツリーと main の index.html は変更しない。差分の適用先は Trio 専用。実際の統合では最新の main に必要な箇所を移す。

## 照合用 SHA-256

- 最高のコンボを君に.mp3　`7755e381c72b7a4cca0d48a05a14d6a8117b8855ee24b1ed05ccc217deefc550`
- 宇宙イチのスピードで.mp3　`f032b1991b6de10ece7ceba48cd1be3102755172fa68c01673e8a2652f26fde6`
- 未来のトビラ.mp3　`a1b61a91361c717b3d31a284fabe02eeb7c1fa6150a5f23e9f57dec0a0494a69`
- 閃光の彼方へ.mp3　`284a713bff447c5e81ef49a1b1770918cd06a25dfe43c406c91fdcb50c7aeefe`
- ShapeUp-Vocal.html　`d077e4963e57055ec5fc2e535f37878250750da5e567ec7b14e12fec13869597`

## 再現用スクリプト

```python
import base64, hashlib, json, subprocess, sys, tempfile
from pathlib import Path
audio = Path(sys.argv[1])
root = Path("docs/design")
work = Path(tempfile.mkdtemp(prefix="shapeup-"))
def block(file, kind):
    return (root/file).read_text(encoding="utf-8").split("```"+kind+"\n",1)[1].split("\n```",1)[0]+"\n"
original = subprocess.check_output(["git","show","83543fe591b46b28c8702c072dfc3c19edb72f87:index.html"])
(work/"index.html").write_bytes(original)
for src in ["trio-source.md","vocal-source.md"]:
    patch = block(src,"diff").encode()
    subprocess.run(["git","apply","--whitespace=nowarn","-"],input=patch,cwd=work,check=True)
h = (work/"index.html").read_text(encoding="utf-8")
songs = json.loads(block("vocal-charts.md","json"))
tags = []
for i,s in enumerate(songs):
    song = (audio/(s["name"]+".mp3")).read_bytes()
    tags.append('<script type="application/octet-stream" id="audio%d">'%i + base64.b64encode(song).decode() + '</script>')
h = h.replace("__CHART_DATA__",json.dumps(songs,ensure_ascii=False,separators=(",",":"))).replace("__SONG_TAGS__","\n".join(tags))
out = work/"ShapeUp-Vocal.html"
out.write_bytes(h.encode())
print(out,hashlib.sha256(h.encode()).hexdigest())
```

## Trio からの差分

```diff
--- a/index.html
+++ b/index.html
@@ -85,6 +85,7 @@
     box-shadow: 0 10px 26px rgba(24,15,34,.45); backdrop-filter: blur(8px); padding: 6px 16px 8px; min-width: 152px; }
   .score-label { font-family: "Baloo 2", "M PLUS Rounded 1c", sans-serif; font-weight: 700; font-size: 11px; letter-spacing: 2.5px; color: #FF609D; }
   .score-value { font-family: "Baloo 2", "M PLUS Rounded 1c", sans-serif; font-weight: 800; font-size: 24px; line-height: 1.2; color: #FFF5E5; }
+  .time-left { font-size: 12.5px; font-weight: 700; color: rgba(255,245,229,.66); line-height: 1.35; }
   .icon-btn {
     pointer-events: auto;
     width: 48px; height: 48px; padding: 0; border-radius: 50%;
@@ -270,6 +271,14 @@
   .panel-light .ghost-btn { color: #180F22; border-color: rgba(24,15,34,.28); }
   .panel-light .ghost-btn:hover { border-color: #FF609D; }
   .panel-light .start-btn { box-shadow: 0 8px 0 rgba(24,15,34,.9); }
+  .preview-btn {
+    margin-top: 10px; padding: 7px 20px; background: transparent; color: #180F22;
+    border: 2px solid rgba(24,15,34,.28); border-radius: 999px; font-size: 15px;
+    transition: transform .1s ease, border-color .1s ease;
+  }
+  .preview-btn:hover { border-color: #FF609D; }
+  .preview-btn:active { transform: scale(.97); }
+  .start-btn:disabled, .preview-btn:disabled { opacity: .55; cursor: wait; }
 
   /* ---------- result ---------- */
   .result-head { margin: 0; font-size: 15px; font-weight: 800; letter-spacing: 4px; color: rgba(255,245,229,.66); }
@@ -411,6 +420,93 @@
 @media(max-width:370px){.section-banner .quote{display:none}}
 @media(max-height:520px){.section-banner,.fever-banner,#call{top:3%}.section-banner .quote{display:none}.judge-zone{top:18%}.judgment{font-size:22px}.combo{font-size:16px}.gauge-wrap,.mascot-wrap{display:none}}
 @media(min-width:641px) and (max-height:850px){.section-banner{top:12%;padding-block:4px}.section-banner canvas{width:37px;height:37px}}
+[hidden]{display:none!important}
+#titleOverlay{overscroll-behavior:contain}
+#titleOverlay .panel{max-width:496px}
+#titleOverlay .mascot-band{margin-top:8px;padding-block:4px}
+.mascot-band canvas{width:43px;height:43px}
+#titleOverlay .game-title{font-size:clamp(33px,10vw,48px)}
+#titleOverlay .game-subtitle{font-size:16px}
+#titleOverlay .milk-sheet{margin-top:7px}
+.albums,.lengths{display:flex;gap:4px;align-items:center;padding:3px;background:#180F2211;border-radius:14px}
+.albums{margin-bottom:7px}
+.albums button,.lengths button{flex:1;background:transparent;border:none;color:#180f22;font-size:14px;font-weight:800;border-radius:11px;min-height:36px}
+.albums button[aria-pressed=true]{background:#180f22;color:#FFF5E5}
+.albums button[aria-pressed=true] b{color:#ff609d}
+.albums b{margin-left:7px}
+.lengths{margin-top:8px}
+.lengths button[aria-pressed=true]{background:#5eead4;box-shadow:0 0 0 1.5px #180f22}
+.lengths button{min-height:34px;font-size:13px}
+.trackRow .choose{min-height:48px;padding-block:3px}
+.trackRow{margin-top:4px}
+.trackinfo{white-space:pre;font-size:10px}
+#titleOverlay .start-btn{margin-top:13px;font-size:20px;padding:8px}
+#titleOverlay .title-how{margin-top:6px;font-size:13px}
+#titleOverlay .albumLabel{font-size:12px;margin-bottom:5px}
+#titleOverlay .diffLine{margin-top:8px}
+#titleOverlay .howto{font-size:11px}
+#titleOverlay button:focus-visible{outline:3px solid #FF609D;outline-offset:-3px}
+.offset{margin:12px 0;padding:9px;background:#180f2212;border-radius:15px;font-size:13px}
+.offset button{min-width:60px;padding:8px;border:0;border-radius:12px;color:#180f22;background:#ffd166;font-size:15px;margin:5px 2px}
+.offset #timing{background:#180f22;color:#fff5e5;min-width:85px}
+.offset small{display:block;line-height:1.5}
+#resultRecord{font-size:14px}
+.stage:has(.overlay.show) .time-left{visibility:hidden}
+@media(max-height:740px){
+#titleOverlay .panel{padding-block:6px}
+#titleOverlay .trackRow .choose{min-height:42px}
+#titleOverlay .mascot-band canvas{width:35px;height:35px}
+#titleOverlay .game-title{font-size:32px}
+#titleOverlay .milk-sheet{padding-block:6px 12px}
+#titleOverlay .mascot-band{margin-top:4px}
+#titleOverlay .title-meta{display:none}
+#titleOverlay .game-subtitle{font-size:13px}
+.albums button,.lengths button{min-height:30px;font-size:13px}
+.trackRow .listen{height:36px;width:36px}
+#titleOverlay .albumLabel{margin:0 2px 3px;font-size:11px}
+#titleOverlay .howto{display:none}
+}
+@media(max-height:620px) and (max-width:719px){
+#titleOverlay .game-title{font-size:24px}
+#titleOverlay .game-subtitle{display:none}
+#titleOverlay .title-how{font-size:11px;margin:3px auto}
+#titleOverlay .mascot-band canvas{width:26px;height:26px}
+#titleOverlay .mascot-band{padding-block:2px}
+#titleOverlay .milk-sheet{margin-top:4px}
+#titleOverlay .trackRow .choose{min-height:38px}
+#titleOverlay .albumLabel{display:none}
+#titleOverlay .albums{margin-bottom:4px}
+#titleOverlay .trackRow{margin-top:3px}
+#titleOverlay .lengths{margin-top:5px}
+}
+@media(min-width:720px) and (max-height:560px){
+#titleOverlay .panel{max-width:990px;grid-template-columns:.85fr 1.15fr;gap:5px 13px}
+#titleOverlay .lengths,#titleOverlay .albums{grid-column:1}
+#titleOverlay .milk-sheet{display:contents}#titleOverlay .albumLabel{display:none}
+#titleOverlay .tracklist{grid-column:2;grid-row:1/5}#titleOverlay .diffLine{grid-column:2;grid-row:5}
+#titleOverlay .start-btn{grid-column:2;grid-row:6;margin-top:0;padding:4px}
+#titleOverlay .trackRow:not(.picked),#titleOverlay .albums,#titleOverlay .lengths{background:#FFF5E5}
+#titleOverlay .diffLine button:not([aria-pressed=true]){color:#180F22;background:#FFF5E5}
+#titleOverlay .diffLine button[aria-pressed=true]{color:#180F22}
+#titleOverlay .trackRow .choose{min-height:42px}
+#titleOverlay .howto{display:none}
+}
+#openTiming{font-size:11px;line-height:1.5;border-radius:12px;padding:3px 6px;min-height:44px;background:#180f2210;color:#180f22;border:1px solid #180f2233;font-weight:800}
+#adjVal{display:block;font-size:12px}
+#timingDialog{width:min(360px,95vw);margin:auto}
+#timingDialog::backdrop{background:#180f22ce}
+#resetAdj{background:#180f22;color:#fff5e5;min-width:85px}
+@media(min-width:641px) and (min-height:616px) and (max-height:800px){
+ #titleOverlay{padding:5px}
+ #titleOverlay .panel{padding:9px 14px}
+ #titleOverlay .howto{display:block;margin-top:8px}
+ #titleOverlay .game-title{font-size:38px}
+}
+@media(min-width:720px) and (max-height:560px){
+ #openTiming{background:#fff5e5}
+ #titleOverlay .panel{width:min(970px,100%);display:grid;align-items:center;padding:6px 10px}
+}
+@media(max-width:370px){.diffLine{gap:6px}.diffLine .seg button{font-size:13px}.diffLine .seg{gap:5px}}
 </style>
 </head>
 <body>
@@ -431,6 +527,7 @@
       <div class="score-box">
         <div class="score-label">SCORE</div>
         <div class="score-value" id="scoreValue">0000000</div>
+        <div class="time-left" id="timeLeft">のこり 2:58</div>
       </div>
       <div class="spacer"></div>
       <button class="icon-btn" id="muteBtn" aria-label="音を消す" title="音 ON/OFF (M)">♪</button>
@@ -464,8 +561,15 @@
       <div class="s"><span id="chipTempo"></span><br><span id="chipDiff">ふつう</span>・<span id="chipCount"></span>ノーツ</div>
     </div>
 
-    <div id="call"></div><div class="countdown" id="countdown"></div>
+    
+<div class="countdown" id="countdown"></div>
 
+    <dialog id="timingDialog" class="panel panel-light" aria-labelledby="adjTitle">
+      <h2 id="adjTitle">音ズレ調整</h2>
+      <div class="offset"><button id="less">−10</button><button id="resetAdj" aria-label="調整をゼロに戻す"></button><button id="more">＋10</button>
+      <small>音より先に枠に着くなら＋、遅いなら−<br>中央を押すと 0 ms に戻ります</small></div>
+      <form method="dialog"><button class="start-btn">決定</button></form>
+    </dialog>
     <!-- title -->
     <div class="overlay show" id="titleOverlay">
       <div class="panel">
@@ -482,8 +586,9 @@
         <p class="title-how">奥からくる形が、<b>枠に重なったらタップ！</b></p>
 
         <div class="milk-sheet">
-          <div class="albumLabel">曲を選ぶ <span>▶ で試聴　■ で停止</span></div>
-          <div role="group" aria-label="選曲">
+          <div class="albums" role="group" aria-label="曲の種類"><button id="albumV">ボーカル<b>4</b></button><button id="albumO">オリジナル<b>3</b></button></div>
+          <div class="albumLabel">曲を選ぶ <span>▶ 試聴　■ 停止</span></div>
+          <div class="tracklist" role="group" aria-label="選曲">
           <div class="trackRow">
             <button type="button" class="choose"><span class="vinyl">01</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
             <button type="button" class="listen">▶</button>
@@ -496,8 +601,13 @@
             <button type="button" class="choose"><span class="vinyl">03</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
             <button type="button" class="listen">▶</button>
           </div>
+          <div class="trackRow">
+            <button type="button" class="choose"><span class="vinyl">04</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
+            <button type="button" class="listen">▶</button>
+          </div>
           </div>
-          <div class="diffLine"><span>難易度</span>
+          <div id="lengths" class="lengths" role="group" aria-label="演奏時間"><button data-cut="full">フル</button><button data-cut="short">サビ 約30秒</button></div>
+          <div class="diffLine"><button id="openTiming" aria-haspopup="dialog">音ズレ調整<small id="adjVal"></small></button>
 <div class="seg" id="diffSeg" role="group" aria-label="むずかしさ">
             <button type="button" data-diff="easy" aria-pressed="false">かんたん<small id="cnt-easy"></small></button>
             <button type="button" data-diff="normal" aria-pressed="true">ふつう<small id="cnt-normal"></small></button>
@@ -505,8 +615,9 @@
           </div>
           <p id="playNotice" role="status"></p><button class="start-btn" id="startBtn">▶ スタート</button>
         </div>
-        <p class="howto">
-          キーボードは <kbd>D</kbd> <kbd>F</kbd> <kbd>J</kbd> <kbd>K</kbd> ／ スマホは枠をタップ・長押し
+        
+<p class="howto">
+          PC は <kbd>D</kbd> <kbd>F</kbd> <kbd>J</kbd> <kbd>K</kbd> ／ スマホは枠をタップ・長押し
         </p>
       </div>
     </div>
@@ -515,7 +626,7 @@
     <div class="overlay" id="pauseOverlay">
       <div class="panel panel-light">
         <h2>ひとやすみ…</h2>
-        <p class="game-sub">すみれも、ちょっとねむい</p>
+        <div class="offset"><b>ノーツのタイミング調整</b><br><button id="earlier">−10</button><button id="timing" aria-label="調整をゼロに戻す">0 ms</button><button id="later">＋10</button><small>音より先に枠に着くなら＋、遅いなら−<br>中央でリセット ／ 再開後から反映</small></div>
         <button class="start-btn" id="resumeBtn">▶ つづける</button>
         <button class="ghost-btn" id="restartBtn">↻ はじめから</button>
         <button class="ghost-btn" id="quitBtn">タイトルにもどる</button>
@@ -561,14 +672,9 @@
      ■ しかく : 長押し（しっぽが届くまで押し続ける）
      ▲ さんかく: 隣のターゲットへ移動する。移動先で判定
      ★ ほし   : 判定ウィンドウが広く、ボーナス付き
-   曲の進行で形が解禁される（4小節ごと）ので、読み方が
-   段階的に変わっていく。音楽も譜面も WebAudio でその場生成。
-   ============================================================ */
-var BPM = 150;
-var BEAT = 60 / BPM;
-var BARS = 16;
-var SONG_BEATS = BARS * 4;
-var END_BEATS = SONG_BEATS + 2;
+   曲の進行で形が解禁される（●→■40秒→▲80秒→★120秒）ので、
+   曲別の譜面は音源の再生位置と共通の時計で測る。 */
+var BPM=150, BEAT=60/BPM, FIRST_BEAT=.14, SONG_LEN=0;
 var WIN = { perfect: 0.065, great: 0.115, good: 0.17 };
 var STAR_WIN = { perfect: 0.095, great: 0.155, good: 0.235 }; // ★は判定が広い
 
@@ -580,6 +686,7 @@
 var comboEl = document.getElementById("combo");
 var gaugeFill = document.getElementById("gaugeFill");
 var progressFill = document.getElementById("progressFill");
+var timeLeftEl = document.getElementById("timeLeft");
 var countdownEl = document.getElementById("countdown");
 var speechEl = document.getElementById("speech");
 var bannerEl = document.getElementById("sectionBanner");
@@ -617,9 +724,6 @@
   }
 })();
 
-
-// Each line is a bar. Eight cells per bar, "-" sustains, "." leaves space.
-// Upper-case notes are an octave above lower-case. Accidentals are explicit.
 const records = [
   {name:'せーのっ！SHAPE UP!', genre:'KAWAII FUTURE BASS', bpm:150, swing:0.5, base:72, color:'#FF609D',
    progression:'F G Em Am F G Am C F G Em G F G Am C',
@@ -669,7 +773,7 @@
   return notes;
 }
 let selected=0;
-function buildChart(diff){
+function trioChart(diff){
   const s=records[selected], easy=diff==='easy', notes=[], busy=[-10,-10,-10,-10];
   let prev=-1, lastBeat=-10, slide=0;
   for(const v of stepsOf(s)){
@@ -918,6 +1022,33 @@
   return {channels:rhythm,rate:R};
 }
 
+const vocals=__CHART_DATA__;
+const prepared=new Map();
+function freq(m){return 440*Math.pow(2,(m-69)/12)}
+function renderAsync(id){
+  if(prepared.has(id))return prepared.get(id);
+  const promise=new Promise((resolve,reject)=>{
+    const task='const records='+JSON.stringify(records)+',voicings='+JSON.stringify(voicings)+';\n'+
+      stepsOf.toString()+'\n'+makeRecord.toString()+'\nconst r=makeRecord('+id+');postMessage(r,r.channels.map(c=>c.buffer));';
+    let worker,uri,timer;
+    function dispose(){if(worker)worker.terminate();if(uri)URL.revokeObjectURL(uri);clearTimeout(timer)}
+    function fallback(){
+      dispose();
+      setTimeout(()=>{try{resolve(makeRecord(id))}catch(e){reject(e)}},20);
+    }
+    try{
+      uri=URL.createObjectURL(new Blob([task],{type:'text/javascript'}));
+      worker=new Worker(uri);
+      worker.onmessage=ev=>{dispose();resolve(ev.data)};
+      worker.onerror=e=>{e.preventDefault();fallback()};
+      timer=setTimeout(fallback,15000);
+    }catch(e){fallback()}
+  });
+  prepared.set(id,promise);
+  promise.catch(()=>prepared.delete(id));
+  return promise;
+}
+
 /* ---------------- audio ---------------- */
 var AC = null, master = null, musicGain = null, sfxGain = null, noiseBuf = null;
 var sources = [];
@@ -931,13 +1062,17 @@
   comp.threshold.value = -16; comp.ratio.value = 6;
   master = AC.createGain(); master.gain.value = muted ? 0 : 0.9;
   master.connect(comp); comp.connect(AC.destination);
-  musicGain = AC.createGain(); musicGain.gain.value = 0.76; musicGain.connect(master);
+  musicGain = AC.createGain(); musicGain.gain.value = 0.8; musicGain.connect(master);
   sfxGain = AC.createGain(); sfxGain.gain.value = 0.9; sfxGain.connect(master);
   noiseBuf = AC.createBuffer(1, AC.sampleRate * 0.5, AC.sampleRate);
   var data = noiseBuf.getChannelData(0);
   for (var i = 0; i < data.length; i++) data[i] = Math.random() * 2 - 1;
 }
-function track(src) { sources.push(src); return src; }
+function track(src) {
+  sources.push(src);
+  src.addEventListener("ended",()=>{const i=sources.indexOf(src);if(i>=0)sources.splice(i,1)},{once:true});
+  return src;
+}
 function stopAllSources() {
   sources.forEach(function (s) { try { s.stop(); } catch (e) {} });
   sources = [];
@@ -990,124 +1125,164 @@
   src.start(opts.at); src.stop(opts.at + opts.dur + 0.05);
 }
 
-// The song and the note chart share a beat clock. Keep synthesis out of the animation loop.
-const byId=id=>document.getElementById(id);
-const trackRows=Array.from(document.querySelectorAll('.trackRow'));
-const prepared=new Map();
-let audition=null, pendingId=0;
-function renderAsync(id){
-  if(prepared.has(id))return prepared.get(id);
-  const promise=new Promise((resolve,reject)=>{
-    const task='const records='+JSON.stringify(records)+',voicings='+JSON.stringify(voicings)+';\n'+
-      stepsOf.toString()+'\n'+makeRecord.toString()+'\nconst r=makeRecord('+id+');postMessage(r,r.channels.map(c=>c.buffer));';
-    let worker,uri,timer;
-    function dispose(){if(worker)worker.terminate();if(uri)URL.revokeObjectURL(uri);clearTimeout(timer)}
-    function fallback(){
-      dispose();
-      setTimeout(()=>{try{resolve(makeRecord(id))}catch(e){reject(e)}},20);
-    }
-    try{
-      uri=URL.createObjectURL(new Blob([task],{type:'text/javascript'}));
-      worker=new Worker(uri);
-      worker.onmessage=ev=>{dispose();resolve(ev.data)};
-      worker.onerror=e=>{e.preventDefault();fallback()};
-      timer=setTimeout(fallback,15000);
-    }catch(e){fallback()}
+/* カウントダウンの合図＋解禁ジングル。曲本体は音源をそのまま再生する。
+   判定の時計は AudioContext.currentTime ひとつで、音源の再生開始
+   （startAt）を基準にするので、ずれが出ない。一時停止は
+   AudioContext ごと止めるので、再開しても音と判定が一緒に進む。 */
+let vocal=true,recordId=0,cut='full',offsetMs=0;
+let songBuffer=null,loadedKey='',want=0,previewSrc=null,loading=false,serial=Promise.resolve();
+const $=id=>document.getElementById(id);
+const rows=Array.from(document.querySelectorAll('.trackRow'));
+const sounds=['#FF609D','#5EEAD4','#FFD166','#FFF5E5'];
+const genres=['ARCADE POP','SPEED POP','DANCE POP','ELECTRO ROCK'];
+const modes=['full','short'];
+const labelMode=()=>vocal?(cut==='full'?'フル':'サビ'):'オリジナル';
+function clock(s){s=Math.round(s);return Math.floor(s/60)+':'+String(s%60).padStart(2,'0')}
+function active(){return vocal?vocals[recordId]:records[selected]}
+function identity(){return vocal?'V'+recordId:'O'+selected}
+function currentSpan(){return vocal?active()[cut]:{start:0,duration:66000*BEAT}}
+function buildChart(diff){
+  if(!vocal)return trioChart(diff);
+  return currentSpan()[diff].map(([t,l,k,h,o])=>({
+    beat:(t/1000-FIRST_BEAT)/BEAT,lane:l,type:({T:'tap',H:'hold',M:'slide',S:'star'})[k],
+    durBeats:h/1000/BEAT,originLane:o,dir:o<0?0:l-o
+  }));
+}
+function updatePicker(){
+  const s=active();BPM=s.bpm;BEAT=60/BPM;
+  FIRST_BEAT=vocal?(cut==='full'?s.phase/1000:.2):0;
+  SONG_LEN=currentSpan().duration/1000;
+  $('albumV').setAttribute('aria-pressed',vocal);$('albumO').setAttribute('aria-pressed',!vocal);
+  $('lengths').hidden=!vocal;
+  document.querySelectorAll('[data-cut]').forEach(b=>b.setAttribute('aria-pressed',b.dataset.cut===cut));
+  const list=vocal?vocals:records;
+  rows.forEach((row,i)=>{
+    row.hidden=!list[i]; if(row.hidden)return;
+    const item=list[i],sel=item===s;
+    row.classList.toggle('picked',sel);
+    row.querySelector('.choose').setAttribute('aria-pressed',sel);
+    row.style.setProperty('--hue',vocal?sounds[i]:item.color);
+    row.querySelector('.trackname').textContent=item.name;
+    row.querySelector('.trackinfo').textContent=(vocal?genres[i]:item.genre)+'   /   '+clock(vocal?item[cut].duration/1000:3960/item.bpm);
+    row.querySelector('.tempo').innerHTML=item.bpm+'<small>BPM</small>';
+    row.querySelector('.listen').setAttribute('aria-label',item.name+'の試聴・停止');
   });
-  prepared.set(id,promise);
-  promise.catch(()=>prepared.delete(id));
-  return promise;
+  ['normal','easy'].forEach(d=>$('cnt-'+d).textContent=buildChart(d).length+' ノーツ');
+  $('chipName').textContent='♪ '+s.name;
+  $('chipTempo').textContent='BPM '+BPM+' ／ '+clock(SONG_LEN);
+  $('titleMeta').textContent=(vocal?'VOCAL':'ORIGINAL')+'  /  0'+((vocal?recordId:selected)+1)+'    ✦    '+clock(SONG_LEN);
+  updateTimeLeft(0);
+}
+function stopPreview(){
+  ++want;loading=false;
+  if(previewSrc){previewSrc.onended=null;try{previewSrc.stop()}catch(e){}previewSrc.disconnect();previewSrc=null}
+  rows.forEach(row=>{
+    row.classList.remove('listening');let button=row.querySelector('.listen');
+    button.setAttribute('aria-pressed','false');button.textContent='▶';
+  });
+  $('playNotice').textContent='';$('startBtn').textContent='▶ スタート';
 }
-const decoded=[];
-async function obtainBuffer(id){
-  if(decoded[id])return decoded[id];
-  const pcm=await renderAsync(id);
-  if(!decoded[id]){
-    const buf=AC.createBuffer(2,pcm.channels[0].length,pcm.rate);
-    pcm.channels.forEach((a,c)=>buf.copyToChannel(a,c));
-    decoded[id]=buf;prepared.delete(id);
-  }
-  return decoded[id];
-}
-function resetListen(){
-  pendingId++;
-  if(audition){
-    audition.onended=null;
-    try{audition.stop()}catch(e){}
-    audition.disconnect();audition=null;
-  }
-  for(let row of trackRows){
-    row.classList.remove('listening');
-    const b=row.querySelector('.listen');
-    b.textContent='▶';b.setAttribute('aria-pressed','false');
-  }
-  byId('startBtn').textContent='▶ スタート';
-  byId('playNotice').textContent='';
-}
-function selectSong(id){
-  resetListen();selected=id;
-  let s=records[id];
-  BPM=s.bpm;BEAT=60/BPM;
-  for(let i=0;i<trackRows.length;i++){
-    const row=trackRows[i],r=records[i];
-    row.classList.toggle('picked',id===i);
-    row.querySelector('.choose').setAttribute('aria-pressed',String(i===id));
-    row.style.setProperty('--hue',r.color);
-    row.querySelector('.trackname').textContent=r.name;
-    row.querySelector('.trackinfo').textContent=r.genre;
-    row.querySelector('.tempo').innerHTML=r.bpm+'<small>BPM</small>';
-    row.querySelector('.listen').setAttribute('aria-label',r.name+'を試聴・停止');
-  }
-  for(let difficulty of ['easy','normal'])byId('cnt-'+difficulty).textContent=buildChart(difficulty).length+' ノーツ';
-  byId('chipName').textContent='♪ '+s.name;
-  byId('chipTempo').textContent='BPM '+s.bpm+' ／ 約'+Math.round(END_BEATS*BEAT)+'秒';
-  byId('titleMeta').textContent='TRACK 0'+(id+1)+' / 03　✦　約'+Math.round(END_BEATS*BEAT)+'秒';
+function releaseTrack(){
+  if(state!=='title')return;
+  stopAllSources();songBuffer=null;loadedKey='';
+}
+async function loadSound(key,ticket){
+  if(key===loadedKey&&songBuffer)return;
+  if(ticket!==want)return;
+  releaseTrack();
+  let buffer;
+  if(key[0]==='V'){
+    const raw=atob($('audio'+key[1]).textContent),bytes=new Uint8Array(raw.length);
+    for(let i=0;i<bytes.length;i++)bytes[i]=raw.charCodeAt(i);
+    buffer=await new Promise((ok,fail)=>AC.decodeAudioData(bytes.buffer,ok,fail));
+    if(Math.abs(buffer.duration-vocals[+key[1]].full.duration/1000)>.09)throw Error('Audio duration mismatch');
+  }else{
+    const id=+key[1],pcm=await renderAsync(id);prepared.delete(id);
+    buffer=AC.createBuffer(2,pcm.channels[0].length,pcm.rate);
+    pcm.channels.forEach((a,c)=>buffer.copyToChannel(a,c));
+  }
+  if(ticket===want){songBuffer=buffer;loadedKey=key}
 }
 async function activate(listen){
-  resetListen();
-  const ticket=pendingId, id=selected;
-  const row=trackRows[id],btn=row.querySelector('.listen');
-  if(listen){btn.textContent='…';btn.setAttribute('aria-pressed','true')}
-  else byId('startBtn').textContent='曲を準備中…';
+  if(listen&&state!=='title')return;
+  stopPreview();
+  const ticket=want,key=identity(),row=rows[vocal?recordId:selected],btn=row.querySelector('.listen');
+  loading=true;
+  if(listen){btn.textContent='…';btn.setAttribute('aria-pressed',true)}
+  else $('startBtn').textContent='よみこみ中…';
   try{
     initAudio();
+    const wake=AC.resume();
     if(listen&&muted)toggleMute();
-    const [buffer]=await Promise.all([obtainBuffer(id),AC.resume()]);
-    if(ticket!==pendingId)return;
-    resetListen();
-    if(listen){
-      const src=AC.createBufferSource();src.buffer=buffer;src.connect(musicGain);
-      audition=src;
-      src.onended=()=>{if(audition===src)resetListen()};
-      row.classList.add('listening');btn.textContent='■';btn.setAttribute('aria-pressed','true');
-      row.style.setProperty('--playtime',buffer.duration+'s');
-      src.start();
-    }else{
-      launchGame();
-    }
+    serial=serial.catch(()=>{}).then(()=>loadSound(key,ticket));
+    await Promise.all([wake,serial]);
+    if(ticket!==want||key!==identity())return;
+    if(document.hidden){stopPreview();return}
+    loading=false;
+    if(!listen){startGame();return}
+    const source=AC.createBufferSource(),volume=AC.createGain(),t=AC.currentTime+.035;
+    const offset=vocal?active().chorus/1000-BEAT*2:0;
+    const len=vocal?BEAT*40:Math.min(18,songBuffer.duration);
+    volume.gain.setValueAtTime(0,t);volume.gain.linearRampToValueAtTime(.91,t+.13);
+    volume.gain.setValueAtTime(.91,t+len-.45);volume.gain.linearRampToValueAtTime(0,t+len);
+    source.buffer=songBuffer;source.connect(volume);volume.connect(musicGain);
+    previewSrc=source;source.onended=()=>{if(source===previewSrc)stopPreview()};
+    row.style.setProperty('--playtime',len+'s');row.classList.add('listening');
+    btn.textContent='■';btn.setAttribute('aria-pressed',true);
+    source.start(t,offset,len);
   }catch(e){
-    if(ticket!==pendingId)return;
-    resetListen();byId('playNotice').textContent='音声を準備できません。もう一度タップしてください。';
-  }
+    if(ticket!==want)return;
+    stopPreview();
+    $('playNotice').textContent='音源を開けません。ファイルを保存して、ChromeかSafariで開き直してください。';
+    console.error(e);
+  }
+}
+function requestStart(){if(state==='title')activate(false);else if(songBuffer)startGame()}
+function chooseTrack(i,listen=false){
+  const follow=!!previewSrc;
+  stopPreview();
+  if(vocal)recordId=i;else selected=i;
+  if(identity()!==loadedKey)releaseTrack();
+  updatePicker();
+  if(listen||follow)activate(true);
 }
-function startGame(){
-  if(state==='title')activate(false);
-  else if(decoded[selected])launchGame();
-}
-function scheduleSong(at){
-  for(let j=4;j>=1;j--)tone({freq:j===1?1046:784,at:at-j*BEAT,dur:.11,gain:.113,harmonic:.28,sustain:.32,dest:sfxGain});
-  const src=track(AC.createBufferSource());
-  src.buffer=decoded[selected];src.connect(musicGain);src.start(at);
-}
-trackRows.forEach((row,i)=>{
-  row.querySelector('.choose').onclick=()=>{const follow=!!audition;selectSong(i);if(follow)activate(true)};
+rows.forEach((row,i)=>{
+  row.querySelector('.choose').onclick=()=>chooseTrack(i);
   row.querySelector('.listen').onclick=()=>{
-    if(i===selected&&row.querySelector('.listen').getAttribute('aria-pressed')==='true'){resetListen();return}
-    selectSong(i);activate(true);
+    if(row.querySelector('.listen').getAttribute('aria-pressed')==='true'){stopPreview();return}
+    chooseTrack(i,true);
   };
 });
-document.addEventListener('visibilitychange',()=>{if(document.hidden&&state==='title')resetListen()});
-window.addEventListener('pagehide',()=>{if(state==='title')resetListen()});
+for(const id of ['albumV','albumO'])$(id).onclick=()=>{
+  stopPreview();vocal=id==='albumV';if(identity()!==loadedKey)releaseTrack();updatePicker();
+};
+document.querySelectorAll('[data-cut]').forEach(b=>b.onclick=()=>{stopPreview();cut=b.dataset.cut;updatePicker()});
+document.addEventListener('visibilitychange',()=>{if(document.hidden&&state==='title')stopPreview()});
+addEventListener('pagehide',()=>{if(state==='title')stopPreview()});
+function playSong(at){
+  const src=track(AC.createBufferSource());src.buffer=songBuffer;
+  const fade=AC.createGain();src.connect(fade);fade.connect(musicGain);
+  const offset=currentSpan().start/1000;
+  if(vocal&&cut==='short'){
+    fade.gain.setValueAtTime(0,at);fade.gain.linearRampToValueAtTime(1,at+.14);
+    fade.gain.setValueAtTime(1,at+SONG_LEN-.34);fade.gain.linearRampToValueAtTime(0,at+SONG_LEN-.008);
+  }
+  src.start(at,offset,SONG_LEN);
+}
+function scheduleCues(at){
+  const first=at+FIRST_BEAT;
+  for(let c=4;c>=1;c--)tone({freq:c===1?1046:784,at:first-c*BEAT,dur:.115,gain:.117,harmonic:.28,sustain:.35,dest:sfxGain});
+}
+function setTiming(ms){
+  offsetMs=Math.max(-200,Math.min(200,ms));
+  $('timing').textContent=(offsetMs>0?'+':'')+offsetMs+' ms';
+  $('adjVal').textContent=$('resetAdj').textContent=$('timing').textContent;
+  try{localStorage.setItem('shapeup.adjust',String(offsetMs))}catch(e){}
+}
+$('earlier').onclick=()=>setTiming(offsetMs-10);$('later').onclick=()=>setTiming(offsetMs+10);$('timing').onclick=()=>setTiming(0);
+try{setTiming(parseInt(localStorage.getItem('shapeup.adjust')??localStorage.getItem('shape-up-timing-offset-ms'),10)||0)}catch(e){setTiming(0)}
+$('openTiming').onclick=()=>{$('timingDialog').showModal()};
+$('less').onclick=$('earlier').onclick;$('more').onclick=$('later').onclick;$('resetAdj').onclick=$('timing').onclick;
 
 function sfxHit(lane, perfect) {
   if (!AC) return;
@@ -1307,10 +1482,10 @@
 var reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
 
 var SECTIONS = [
-  { beat: 0,  type: "tap",   html: '<span class="quote">ぽん「いくよっ！」</span> <span class="g" style="color:' + C_PINK + '">●</span> <b>タップ！</b>', say: "●をタップだよ〜" },
-  { beat: 16, type: "hold",  html: '<span class="quote">とろん「もうちょっと〜」</span> <span class="g">■</span> <b>しっぽまで長押し！</b>', say: "■は長押し！しっぽが届くまで" },
-  { beat: 32, type: "slide", html: '<span class="quote">すい「こっちだよっ」</span> <span class="g" style="color:' + C_MINT + '">▲</span> <b>移動先でタップ！</b>', say: "▲は隣へ動くよ、追って！" },
-  { beat: 48, type: "star",  html: '<span class="quote">きらり「おまけっ☆」</span> <span class="g" style="color:' + C_GOLD + '">★</span> <b>判定ひろめ＋ボーナス！</b>', say: "★は判定ひろいよ〜" }
+  { at: 0,   type: "tap",   html: '<span class="quote">ぽん「いくよっ！」</span> <span class="g" style="color:' + C_PINK + '">●</span> <b>タップ！</b>', say: "●をタップだよ〜" },
+  { at: 40,  type: "hold",  html: '<span class="quote">とろん「もうちょっと〜」</span> <span class="g">■</span> <b>しっぽまで長押し！</b>', say: "■は長押し！しっぽが届くまで" },
+  { at: 80,  type: "slide", html: '<span class="quote">すい「こっちだよっ」</span> <span class="g" style="color:' + C_MINT + '">▲</span> <b>移動先でタップ！</b>', say: "▲は隣へ動くよ、追って！" },
+  { at: 120, type: "star",  html: '<span class="quote">きらり「おまけっ☆」</span> <span class="g" style="color:' + C_GOLD + '">★</span> <b>判定ひろめ＋ボーナス！</b>', say: "★は判定ひろいよ〜" }
 ];
 
 function resize() {
@@ -1354,7 +1529,8 @@
     t: t
   };
 }
-function songTime() { return AC ? AC.currentTime - startAt : -99; }
+function songTime() { return AC ? AC.currentTime - startAt - offsetMs/1000 : -99; }
+function beatNowOf(now) { return (now - FIRST_BEAT) / BEAT; }
 
 function resetStats() {
   score = 0; combo = 0; maxCombo = 0;
@@ -1372,16 +1548,25 @@
   judgmentEl.textContent = ""; comboEl.textContent = "";
   stage.classList.remove("fever");
   progressFill.style.width = "0%";
+  lastTimeLeftSec = -1;
+  updateTimeLeft(0);
 }
 function updateHud() {
   scoreEl.textContent = String(Math.floor(score)).padStart(7, "0");
   gaugeFill.style.width = Math.max(0, Math.min(100, gauge)) + "%";
 }
+var lastTimeLeftSec = -1;
+function updateTimeLeft(now) {
+  var remain = Math.max(0, Math.ceil(SONG_LEN - Math.max(0, now)));
+  if (remain === lastTimeLeftSec) return;
+  lastTimeLeftSec = remain;
+  timeLeftEl.textContent = "のこり " + Math.floor(remain / 60) + ":" + String(remain % 60).padStart(2, "0");
+}
 function say(text) { speechEl.textContent = text; }
 
 var bannerTimer = null;
 function showBanner(sec) {
-  drawMascotCanvas(byId("mascot"), sec.type, true);
+  drawMascotCanvas($("mascot"), sec.type, true);
   document.getElementById("bannerText").innerHTML = sec.html;
   drawMascotCanvas(document.getElementById("bannerMascot"), sec.type, false);
   bannerEl.classList.add("show");
@@ -1417,20 +1602,25 @@
     next ? ("あと" + (next.combo - combo) + "コンボで " + next.glyph) : "さいしゅうけいたい ★";
 }
 
-function launchGame() {
-  keyDown.fill(false);pointerLanes={};
-  byId("call").textContent="";
-  byId("resultRecord").textContent=records[selected].name+" ／ "+(difficulty==="easy"?"かんたん":"ふつう");
+function startGame() {
   initAudio();
+  stopPreview();
+  if (!songBuffer) { requestStart(); return; }
   if (AC.state === "suspended") AC.resume();
   stopAllSources();
   approach = difficulty === "easy" ? 2.4 : 2.15;
+  keyDown.fill(false);pointerLanes={};
   chart = buildChart(difficulty);
+  $('resultRecord').textContent=active().name+" ／ "+labelMode()+" ／ "+(difficulty==='easy'?'かんたん':'ふつう');
   chart.forEach(function (n) {
-    n.time = n.beat * BEAT;
+    n.time = FIRST_BEAT + n.beat * BEAT;
     n.endTime = n.time + n.durBeats * BEAT;
     n.judged = false; n.holding = false; n.headKind = null; n.tickAt = 0;
   });
+  SECTIONS.forEach((sec,i)=>{
+    const n=chart.find(v=>v.type===sec.type);
+    sec.at=i&&n?Math.max(0,n.time-1.15):0;
+  });
   resetStats();
   resize();
   document.getElementById("titleOverlay").classList.remove("show");
@@ -1441,7 +1631,8 @@
   say("いくよ〜…");
   state = "playing";
   startAt = AC.currentTime + 4 * BEAT + 0.08;
-  scheduleSong(startAt);
+  scheduleCues(startAt);
+  playSong(startAt);
 }
 
 /* ---------------- judgment ---------------- */
@@ -1548,10 +1739,10 @@
 }
 function addGauge(kind) {
   if (stage.classList.contains("fever")) return;
-  gauge += kind === "perfect" ? 2.6 : kind === "great" ? 1.8 : 1.0;
+  gauge += kind === "perfect" ? 1.1 : kind === "great" ? 0.75 : 0.45;  // 3分曲用にゆっくり溜まる
   if (gauge >= 100) {
     gauge = 100;
-    feverUntilBeat = songTime() / BEAT + 8;
+    feverUntilBeat = beatNowOf(songTime()) + 8;
     stage.classList.add("fever");
     say("SHAPE UP TIMEだよ〜！");
     sfxShapeUp();
@@ -1579,7 +1770,7 @@
   note.holding = false;
   counts.miss++;
   combo = 0;
-  if (!stage.classList.contains("fever")) gauge = Math.max(0, gauge - 5);
+  if (!stage.classList.contains("fever")) gauge = Math.max(0, gauge - 4);
   showJudgment("miss", label || "MISS");
   sfxMiss();
   if (beatNow - missSpeechAt > 8) {
@@ -1650,7 +1841,7 @@
   var now = songTime();
   chart.forEach(function (n) {
     if (n.holding && n.lane === lane && now < n.endTime - 0.12) {
-      failHold(n, now / BEAT);
+      failHold(n, beatNowOf(now));
     }
   });
 }
@@ -1681,6 +1872,7 @@
 var KEYMAP = { d: 0, f: 1, j: 2, k: 3, arrowleft: 0, arrowdown: 1, arrowup: 2, arrowright: 3 };
 var KEY_LABELS = ["D", "F", "J", "K"];
 document.addEventListener("keydown", function (e) {
+  if ($("timingDialog").open) return;
   var key = e.key.toLowerCase();
   if (key in KEYMAP) {
     if (e.repeat) return;
@@ -1693,10 +1885,11 @@
   } else if (key === "m") {
     toggleMute();
   } else if ((key === " " || key === "enter") && state === "title") {
-    if (document.activeElement.tagName !== "BUTTON") { e.preventDefault(); startGame(); }
+    if (!e.repeat && document.activeElement.tagName !== "BUTTON") { e.preventDefault(); requestStart(); }
   }
 });
 document.addEventListener("keyup", function (e) {
+  if ($("timingDialog").open) return;
   var key = e.key.toLowerCase();
   if (key in KEYMAP) {
     keyDown[KEYMAP[key]] = false;
@@ -1710,12 +1903,10 @@
 /* ---------------- update ---------------- */
 function update() {
   var now = songTime();
-  var beatNow = now / BEAT;
+  var beatNow = beatNowOf(now);
 
-  const call=selected===0&&beatNow>=45&&beatNow<48?(beatNow<46.55?"せーのっ！":"SHAPE UP!"):"";
-  if(byId("call").textContent!==call)byId("call").textContent=call;
-  if (now < 0) {
-    var c = Math.ceil(-now / BEAT);
+  if (now < FIRST_BEAT) {
+    var c = Math.min(4,Math.ceil((FIRST_BEAT-now) / BEAT));
     countdownEl.textContent = c >= 1 ? String(c) : "";
     countdownEl.classList.add("show");
   } else {
@@ -1739,7 +1930,7 @@
 
   /* 形の解禁バナー */
   SECTIONS.forEach(function (sec, i) {
-    if (beatNow >= sec.beat && lastSection < i) {
+    if (now >= sec.at && lastSection < i) {
       lastSection = i;
       showBanner(sec);
       say(sec.say);
@@ -1767,8 +1958,9 @@
     if (now - n.time > winFor(n).good) judgeMiss(n, beatNow);
   }
 
-  progressFill.style.width = Math.max(0, Math.min(100, beatNow / END_BEATS * 100)) + "%";
-  if (beatNow >= END_BEATS) finishGame();
+  progressFill.style.width = Math.max(0, Math.min(100, now / SONG_LEN * 100)) + "%";
+  updateTimeLeft(now);
+  if (now >= SONG_LEN + 0.25) finishGame();
 }
 
 /* ---------------- rendering ---------------- */
@@ -2065,10 +2257,10 @@
   var dtSec = Math.min(0.05, (ms - lastFrameMs) / 1000 || 0.016);
   lastFrameMs = ms;
   lastDtSec = state === "paused" ? 0 : dtSec;
+  if (state === "title" || state === "finished") return;
   if (state === "playing") update();
-  if (state === "title" && document.hidden) return;
   var now = (state === "playing" || state === "paused" || state === "finished") ? songTime() : -99;
-  var beatNow = now / BEAT;
+  var beatNow = beatNowOf(now);
   ctx.clearRect(0, 0, geo.w, geo.h);
   drawBackground(ms / 1000);
   var tunnelPhase = (state === "title") ? (ms / 1000) / (BEAT * 4) : beatNow / 4;
@@ -2137,10 +2329,10 @@
   AC.resume();
 }
 function toTitle() {
+  stopPreview();
   stopAllSources();
   if (AC && AC.state === "suspended") AC.resume();
   state = "title";
-  byId("call").textContent="";
   countdownEl.classList.remove("show");
   bannerEl.classList.remove("show");
   stage.classList.remove("fever");
@@ -2158,15 +2350,16 @@
   btn.textContent = muted ? "✕" : "♪";
   btn.setAttribute("aria-label", muted ? "音を出す" : "音を消す");
 }
+
 document.getElementById("muteBtn").addEventListener("click", function () { initAudio(); toggleMute(); });
 document.getElementById("pauseBtn").addEventListener("click", function () {
   if (state === "playing") pauseGame();
   else if (state === "paused") resumeGame();
 });
-document.getElementById("startBtn").addEventListener("click", startGame);
+document.getElementById("startBtn").addEventListener("click", requestStart);
 document.getElementById("resumeBtn").addEventListener("click", resumeGame);
-document.getElementById("restartBtn").addEventListener("click", startGame);
-document.getElementById("retryBtn").addEventListener("click", startGame);
+document.getElementById("restartBtn").addEventListener("click", requestStart);
+document.getElementById("retryBtn").addEventListener("click", requestStart);
 document.getElementById("quitBtn").addEventListener("click", toTitle);
 document.getElementById("toTitleBtn").addEventListener("click", toTitle);
 
@@ -2186,9 +2379,9 @@
 Array.prototype.forEach.call(document.querySelectorAll(".result-mascot"), function (c) {
   drawMascotCanvas(c, c.getAttribute("data-type"), true);
 });
-selectSong(0);
-renderAsync(0).then(()=>{if(state==='title'&&!decoded[1])return renderAsync(1)}).then(()=>{if(state==='title'&&!decoded[2])return renderAsync(2)}).catch(()=>{});
+updatePicker();
 resetStats();
 </script>
+__SONG_TAGS__
 </body>
 </html>
```

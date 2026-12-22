# 3曲入り試作版の再現用差分

[選曲・曲別ノーツ数・試遊のポイント](trio.md)

基準は [83543fe の index.html](https://github.com/yuki-0312/shape-up-pop-rhythm/blob/83543fe591b46b28c8702c072dfc3c19edb72f87/index.html)。以下はすみれが別の作業コピーで確認できる unified diff。HTMLに音源合成、3曲分のメロディと伴奏、譜面、選曲、試聴の処理を収める。外部ファイルなしで動く。

- 音楽データは `records` と `voicings`。1行8枠の楽譜で、ハイフンは音を伸ばし、ピリオドは休符。 `stepsOf` が秒変換前の発音位置を返す。
- `makeRecord` は32kHzのステレオ音声を作る。合成処理は通常Web Workerで実行し、利用できない場合はページ内で実行する。 `obtainBuffer` で再生用に保持する。別途渡した試聴用MP3はゲームに不要。
- 基準ファイルのGit blobは `2cfebfe89ff361a43f53b59d6247986d8baf4cfe`。試作版のSHA-256は `719221f6a0fe203cea320109dd9ea28e5e54674c1b712a38f073fa5a3cb2ac50`。

リポジトリのルートから、以下の手順で一時ディレクトリに試作版を組み立てられる。元の作業ツリーには書き込まない。

```bash
set -eu
work=$(mktemp -d)
git show 83543fe591b46b28c8702c072dfc3c19edb72f87:index.html > "$work/index.html"
sed -n '/^```diff$/,/^```$/p' docs/design/trio-source.md | sed '1d;$d' > "$work/trio.diff"
(
  cd "$work"
  git apply --check trio.diff
  git apply trio.diff
  sha256sum index.html
)
printf '%s\n' "$work/index.html"
```

<details>
<summary>差分を開く</summary>

```diff
--- a/index.html
+++ b/index.html
@@ -7,7 +7,5 @@
 <link rel="icon" href="data:," />
 <title>SHAPE UP! ぽっぷ☆リズム</title>
-<link rel="preconnect" href="https://fonts.googleapis.com">
-<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
-<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;700;800&family=M+PLUS+Rounded+1c:wght@500;700;800&display=swap" rel="stylesheet">
+
 <style>
   /* よなかのプリンセッション: 夜色 #180F22 / いちごピンク #FF609D / ミルク #FFF5E5 /
@@ -335,4 +333,83 @@
     .mascot-band canvas, .game-title { animation: none !important; }
   }
+.stage{touch-action:auto}
+#field{touch-action:none}
+.overlay{touch-action:pan-y;overflow-x:hidden;overscroll-behavior:contain}
+#titleOverlay .panel{background:#180f22f7;padding:15px 18px 17px;width:min(488px,100%);min-width:0}
+.title-meta{font-size:11px;letter-spacing:2px;color:#FFD166}
+.game-title{font-family:"Arial Black",Arial,sans-serif;font-weight:1000;font-size:clamp(38px,11vw,57px);-webkit-text-stroke:1.5px}
+.game-subtitle{font-size:19px;margin-top:1px}
+.mascot-band{margin:12px -18px 0;padding:7px 6px;align-items:center}
+.mascot-band canvas{width:52px;height:52px}
+.mascot-band .how{font-size:12px}.mascot-band .name{font-size:14px}
+.title-how{font-size:14px;margin-top:8px}
+.milk-sheet{padding:12px 14px 20px;margin-top:10px}
+.albumLabel,.diffLine{display:flex;align-items:center;justify-content:space-between;gap:6px;font-size:14px;font-weight:800}
+.albumLabel span{font-size:12px;letter-spacing:.04em}
+.albumLabel{margin:0 2px 7px}
+.trackRow{display:flex;align-items:center;border:2px solid #180F2228;border-radius:16px;position:relative;overflow:hidden;margin-top:5px;padding-right:5px;background:#180F2207}
+.trackRow.picked{background:#180F22;color:#FFF5E5;border-color:#180F22}
+.trackRow button{min-height:0;cursor:pointer;border:none;background:none;color:inherit}
+.trackRow button:focus-visible{outline-offset:-3px;border-radius:12px;outline:2px solid #FF609D}
+.trackRow .choose{display:flex;align-items:center;text-align:left;flex:1;padding:6px;gap:10px;min-width:0;min-height:54px}
+.vinyl{font:900 11px/36px Arial;text-align:center;width:36px;height:36px;border-radius:50%;color:#180F22;flex:none;
+ background:radial-gradient(circle,var(--hue) 0 43%,#180F22 44% 54%,transparent 55% 59%,#180F22 60%),conic-gradient(#180F22,#FFF5E5,#180F22,#FFF5E5,#180F22);box-shadow:0 0 0 1px #fff5e566}
+.trackname{font-size:clamp(14px,3.85vw,18px);line-height:1.28;font-weight:900;display:block;letter-spacing:-.025em}
+.trackinfo{display:block;font:800 10px/1.4 Arial;letter-spacing:.07em;opacity:.75;margin-top:2px}
+.picked .trackinfo,.picked .tempo{color:var(--hue);opacity:1}
+.tempo{margin-left:auto;text-align:center;font:900 16px/1.05 Arial}.tempo small{font-size:9px;display:block;letter-spacing:.07em}
+.trackRow .listen{background:#180f2214;font-size:16px;border-radius:50%;height:40px;width:40px;flex:none;color:#180F22}
+.trackRow.picked .listen{background:var(--hue)}
+.trackRow.listening:after{content:'';height:3px;position:absolute;bottom:0;left:0;background:var(--hue);width:100%;transform-origin:left;animation:listenProgress var(--playtime) linear both}
+@keyframes listenProgress{from{transform:scaleX(0)}to{transform:scaleX(1)}}
+@media(prefers-reduced-motion:no-preference){.listening .vinyl{animation:turn 3s linear infinite}}
+@keyframes turn{to{transform:rotate(360deg)}}
+.diffLine{margin-top:12px;gap:10px}
+.diffLine .seg{flex:1;gap:8px}
+.diffLine .seg button{font-size:15px;line-height:1.3;padding:4px 0;border-radius:12px;min-height:46px}
+.diffLine .seg button small{font-size:11px}
+.start-btn{font-size:22px;padding:10px 4px;margin-top:15px}
+#playNotice:empty{display:none}#playNotice{margin:10px 0 0;font-size:14px}
+.howto{font-size:12px;margin-top:10px;line-height:1.45}
+#resultRecord{font-weight:800;font-size:15px;color:#5EEAD4;margin:5px 0 0}
+#call{position:absolute;left:50%;transform:translateX(-50%) rotate(-4deg);top:16%;z-index:28;color:#FFD166;pointer-events:none;font:1000 clamp(20px,5vw,36px) Arial,sans-serif;text-shadow:0 3px #180F22;white-space:nowrap}
+.stage:has(#call:not(:empty)) .fever-banner{display:none}
+.stage:has(.overlay.show) .hud{visibility:hidden}
+@media(max-width:440px){
+  #titleOverlay{padding:6px}
+  #titleOverlay .panel{padding:12px 9px 10px}
+  .mascot-band{margin:8px -9px 0}.mascot-band .how{font-size:10.5px}
+  .milk-sheet{padding:10px 8px 15px}
+  .trackRow .choose{gap:6px}.trackRow .listen{width:38px;height:38px}
+  .trackname{font-size:clamp(12px,3.59vw,15.5px)}
+  .trackinfo{font-size:9px}.diffLine{font-size:13px}
+}
+@media(max-height:740px){
+  .mascot-band canvas{width:38px;height:38px}.mascot-band .name{display:none}
+  .game-title{font-size:38px}.game-subtitle{font-size:16px}.mascot-band{margin-top:7px;padding-block:4px}.title-how{margin-top:5px;font-size:13px}
+  .trackRow .choose{min-height:45px;padding-block:4px}.milk-sheet{margin-top:6px}
+  #titleOverlay .howto{margin-top:9px;font-size:11px}.start-btn{margin-top:11px;padding:7px 4px}
+  .diffLine{margin-top:7px}.rank{font-size:54px}.stat{padding:4px}.result-comment{font-size:14px}.shape-stats canvas{width:35px;height:35px}
+}
+@media(max-height:615px){.title-meta{display:none}.howto{display:none}.section-banner{top:17%}.shape-badge{display:none}
+ #titleOverlay .panel{padding-block:7px}.game-title{font-size:32px}.title-how{font-size:12px}
+ .trackRow{margin-top:3px}.trackRow .choose{min-height:42px}.vinyl{width:30px;height:30px;line-height:30px}
+}
+@media(max-width:350px){.vinyl{display:none}.trackRow .choose{gap:2px}.mascot-band .how{font-size:9px}}
+@media(min-width:720px) and (max-height:550px){
+ #titleOverlay .panel{width:min(970px,100%);display:grid;grid-template-columns:.85fr 1fr;column-gap:18px;align-items:center;padding:6px 10px}
+ .milk-sheet{grid-column:2;grid-row:1/7;margin-top:0;padding:6px 8px 13px}.mascot-band{margin:8px 0}
+ .title-meta{display:block}.trackname{font-size:14px}.trackinfo{font-size:9px}.diffLine{font-size:12px}
+ .trackRow .choose{gap:4px}.mascot-band .how{font-size:10px}
+}
+.stage:has(#titleOverlay.show,#resultOverlay.show) :is(.gauge-wrap,.shape-badge,.mascot-wrap,.song-chip,.judge-zone,.progress,.fever-banner,#field){visibility:hidden}
+#titleOverlay,#resultOverlay{background:radial-gradient(#fff5e509 1px,transparent 1.5px) 0 0 / 12px 12px,rgba(24,15,34,.24)}
+.stage:has(.section-banner.show) .fever-banner{display:none}
+#call{top:14%;font-size:clamp(21px,4dvh,31px)}
+@media(max-width:640px){#call{top:16%}.mascot-wrap{display:none}.section-banner{top:14%;max-width:95vw}.shape-badge{top:69px}}
+@media(max-height:735px){.shape-badge{display:none}.section-banner{top:12%}.section-banner canvas{width:28px;height:28px}.section-banner{font-size:14px}.judge-zone{top:22%}.judgment{font-size:25px}.combo{font-size:19px}}
+@media(max-width:370px){.section-banner .quote{display:none}}
+@media(max-height:520px){.section-banner,.fever-banner,#call{top:3%}.section-banner .quote{display:none}.judge-zone{top:18%}.judgment{font-size:22px}.combo{font-size:16px}.gauge-wrap,.mascot-wrap{display:none}}
+@media(min-width:641px) and (max-height:850px){.section-banner{top:12%;padding-block:4px}.section-banner canvas{width:37px;height:37px}}
 </style>
 </head>
@@ -380,18 +457,18 @@
     <div class="mascot-wrap" aria-hidden="true">
       <div class="speech" id="speech">ねむいけど、かたち変えるよ…</div>
-      <div id="mascot"></div>
+      <canvas id="mascot" class="mascot" width="200" height="200"></canvas>
     </div>
 
     <div class="song-chip" aria-hidden="true">
-      <div class="t">♪ SHAPE UP☆ぽっぷ</div>
-      <div class="s">BPM 140 ／ 約30秒<br><span id="chipDiff">ふつう</span>・<span id="chipCount"></span>ノーツ</div>
+      <div class="t" id="chipName"></div>
+      <div class="s"><span id="chipTempo"></span><br><span id="chipDiff">ふつう</span>・<span id="chipCount"></span>ノーツ</div>
     </div>
 
-    <div class="countdown" id="countdown"></div>
+    <div id="call"></div><div class="countdown" id="countdown"></div>
 
     <!-- title -->
     <div class="overlay show" id="titleOverlay">
       <div class="panel">
-        <p class="title-meta">BPM 140 ／ 約30秒</p>
+        <p class="title-meta" id="titleMeta"></p>
         <h1 class="game-title">SHAPE <span class="up">UP</span><span class="bang">!</span></h1>
         <p class="game-subtitle">ぽっぷ☆リズム</p>
@@ -406,12 +483,26 @@
 
         <div class="milk-sheet">
-          <p class="song-name"><span class="note">♪</span> SHAPE UP☆ぽっぷ</p>
-          <p class="song-meta">すみれと一緒 ／ 曲が進むと形が解禁されるよ（●→■→▲→★）</p>
-          <p class="opt-label">むずかしさ</p>
-          <div class="seg" id="diffSeg" role="group" aria-label="むずかしさ">
+          <div class="albumLabel">曲を選ぶ <span>▶ で試聴　■ で停止</span></div>
+          <div role="group" aria-label="選曲">
+          <div class="trackRow">
+            <button type="button" class="choose"><span class="vinyl">01</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
+            <button type="button" class="listen">▶</button>
+          </div>
+          <div class="trackRow">
+            <button type="button" class="choose"><span class="vinyl">02</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
+            <button type="button" class="listen">▶</button>
+          </div>
+          <div class="trackRow">
+            <button type="button" class="choose"><span class="vinyl">03</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
+            <button type="button" class="listen">▶</button>
+          </div>
+          </div>
+          <div class="diffLine"><span>難易度</span>
+<div class="seg" id="diffSeg" role="group" aria-label="むずかしさ">
             <button type="button" data-diff="easy" aria-pressed="false">かんたん<small id="cnt-easy"></small></button>
             <button type="button" data-diff="normal" aria-pressed="true">ふつう<small id="cnt-normal"></small></button>
           </div>
-          <button class="start-btn" id="startBtn">▶ スタート</button>
+          </div>
+          <p id="playNotice" role="status"></p><button class="start-btn" id="startBtn">▶ スタート</button>
         </div>
         <p class="howto">
@@ -436,5 +527,5 @@
       <div class="panel">
         <p class="result-head">けっかはっぴょう</p>
-        <div class="rank" id="rank">S</div>
+        <p id="resultRecord"></p><div class="rank" id="rank">S</div>
         <div class="result-score" id="resultScore">0000000</div>
         <p class="result-comment" id="resultComment">おつかれさま〜</p>
@@ -452,5 +543,5 @@
         <div class="shape-stats" id="shapeStats" aria-label="形ごとの成功数"><div class="cell"><canvas class="result-mascot" data-type="tap" width="128" height="128" role="img" aria-label="●ぽん"></canvas><div class="name">ぽん</div><div class="count">0 / 0</div></div><div class="cell"><canvas class="result-mascot" data-type="hold" width="128" height="128" role="img" aria-label="■とろん"></canvas><div class="name">とろん</div><div class="count">0 / 0</div></div><div class="cell"><canvas class="result-mascot" data-type="slide" width="128" height="128" role="img" aria-label="▲すい"></canvas><div class="name">すい</div><div class="count">0 / 0</div></div><div class="cell"><canvas class="result-mascot" data-type="star" width="128" height="128" role="img" aria-label="★きらり"></canvas><div class="name">きらり</div><div class="count">0 / 0</div></div></div>
         <button class="start-btn retry-btn" id="retryBtn">↻ もういっかい</button>
-        <button class="ghost-btn" id="toTitleBtn">タイトルへ</button>
+        <button class="ghost-btn" id="toTitleBtn">曲を選びなおす</button>
       </div>
     </div>
@@ -474,5 +565,5 @@
    段階的に変わっていく。音楽も譜面も WebAudio でその場生成。
    ============================================================ */
-var BPM = 140;
+var BPM = 150;
 var BEAT = 60 / BPM;
 var BARS = 16;
@@ -527,173 +618,304 @@
 })();
 
-/* ---------------- mascot (蛾娘すみれ風・なめらか版) ---------------- */
-(function makeMascot() {
-  var svg = '<svg class="mascot" viewBox="0 0 200 224" role="img" aria-label="蛾娘すみれ">'
-    /* 羽（ふもふも） */
-    + '<g class="wing-l"><ellipse cx="34" cy="118" rx="34" ry="52" fill="#FFF5E5" opacity="0.92" transform="rotate(18 34 118)"/>'
-    + '<ellipse cx="44" cy="158" rx="24" ry="34" fill="#FFD166" opacity="0.9" transform="rotate(24 44 158)"/>'
-    + '<circle cx="30" cy="104" r="7" fill="#FF609D" opacity="0.75"/><circle cx="46" cy="140" r="5" fill="#FF609D" opacity="0.7"/></g>'
-    + '<g class="wing-r"><ellipse cx="166" cy="118" rx="34" ry="52" fill="#FFF5E5" opacity="0.92" transform="rotate(-18 166 118)"/>'
-    + '<ellipse cx="156" cy="158" rx="24" ry="34" fill="#FFD166" opacity="0.9" transform="rotate(-24 156 158)"/>'
-    + '<circle cx="170" cy="104" r="7" fill="#FF609D" opacity="0.75"/><circle cx="154" cy="140" r="5" fill="#FF609D" opacity="0.7"/></g>'
-    /* 触角 */
-    + '<path d="M84 34 Q70 12 52 10" fill="none" stroke="#180F22" stroke-width="5" stroke-linecap="round"/>'
-    + '<path d="M116 34 Q130 12 148 10" fill="none" stroke="#180F22" stroke-width="5" stroke-linecap="round"/>'
-    + '<circle cx="50" cy="10" r="9" fill="#FFF5E5"/><circle cx="150" cy="10" r="9" fill="#FFF5E5"/>'
-    /* 後ろ髪とツインお団子 */
-    + '<path d="M100 30 C58 30 46 62 50 96 C52 118 60 132 68 140 L132 140 C140 132 148 118 150 96 C154 62 142 30 100 30 Z" fill="#FF609D"/>'
-    + '<circle cx="52" cy="46" r="25" fill="#FF609D"/><circle cx="148" cy="46" r="25" fill="#FF609D"/>'
-    + '<circle cx="44" cy="38" r="8" fill="#FFF5E5"/><circle cx="140" cy="38" r="8" fill="#FFF5E5"/>'
-    + '<path d="M52 66 q6 8 0 14 M148 66 q-6 8 0 14" fill="none" stroke="#180F22" stroke-width="4" stroke-linecap="round"/>'
-    /* 顔 */
-    + '<ellipse cx="100" cy="92" rx="43" ry="39" fill="#FFF5E5"/>'
-    /* 前髪 */
-    + '<path d="M57 88 C54 52 74 38 100 38 C126 38 146 52 143 88 C136 70 128 66 122 78 C116 64 106 62 100 76 C94 62 84 64 78 78 C72 66 64 70 57 88 Z" fill="#FF609D"/>'
-    /* ジト目（金色・半目） */
-    + '<ellipse cx="82" cy="98" rx="7.5" ry="6" fill="#FFD166"/><ellipse cx="118" cy="98" rx="7.5" ry="6" fill="#FFD166"/>'
-    + '<circle cx="82" cy="99" r="3" fill="#180F22"/><circle cx="118" cy="99" r="3" fill="#180F22"/>'
-    + '<path d="M72 93 Q82 89 92 93 M108 93 Q118 89 128 93" fill="none" stroke="#180F22" stroke-width="4.5" stroke-linecap="round"/>'
-    + '<circle cx="84.5" cy="96" r="1.8" fill="#FFF5E5"/><circle cx="120.5" cy="96" r="1.8" fill="#FFF5E5"/>'
-    /* ほっぺ・口 */
-    + '<ellipse cx="70" cy="110" rx="9" ry="5.5" fill="#FF609D" opacity="0.8"/><ellipse cx="130" cy="110" rx="9" ry="5.5" fill="#FF609D" opacity="0.8"/>'
-    + '<path d="M95 113 Q100 117 105 113" fill="none" stroke="#FF609D" stroke-width="3.5" stroke-linecap="round"/>'
-    /* 体（ふわふわ襟＋ワンピース） */
-    + '<path d="M100 128 C78 128 70 146 66 176 C64 192 76 198 100 198 C124 198 136 192 134 176 C130 146 122 128 100 128 Z" fill="#180F22"/>'
-    + '<ellipse cx="100" cy="134" rx="30" ry="13" fill="#FFF5E5"/>'
-    + '<path d="M100 150 l4.5 9.5 10.5 1.2 -7.8 7 2.2 10.3 -9.4 -5.4 -9.4 5.4 2.2 -10.3 -7.8 -7 10.5 -1.2 Z" fill="#FFD166"/>'
-    + '<ellipse cx="63" cy="158" rx="10" ry="16" fill="#FFF5E5" transform="rotate(18 63 158)"/>'
-    + '<ellipse cx="137" cy="158" rx="10" ry="16" fill="#FFF5E5" transform="rotate(-18 137 158)"/>'
-    /* ニーソと靴 */
-    + '<rect x="80" y="194" width="13" height="18" rx="6" fill="#FFF5E5"/><rect x="107" y="194" width="13" height="18" rx="6" fill="#FFF5E5"/>'
-    + '<rect x="80" y="194" width="13" height="6" rx="3" fill="#FF609D"/><rect x="107" y="194" width="13" height="6" rx="3" fill="#FF609D"/>'
-    + '<ellipse cx="86" cy="216" rx="11" ry="6" fill="#180F22"/><ellipse cx="114" cy="216" rx="11" ry="6" fill="#180F22"/>'
-    + '</svg>';
-  document.getElementById("mascot").innerHTML = svg;
-})();
-
-/* ---------------- song data ---------------- */
-function midi(name) {
-  var table = { C:0, "C#":1, Db:1, D:2, "D#":3, Eb:3, E:4, F:5, "F#":6, Gb:6, G:7, "G#":8, Ab:8, A:9, "A#":10, Bb:10, B:11 };
-  var m = /^([A-G][#b]?)(-?\d)$/.exec(name);
-  return table[m[1]] + (parseInt(m[2], 10) + 1) * 12;
-}
-function freq(m) { return 440 * Math.pow(2, (m - 69) / 12); }
-
-/* 1小節 = 8分音符 x8。 "-" は休符 */
-var MELODY = [
-  "E5 G5 C6 -  B5 G5 A5 G5",
-  "A5 E5 A5 C6 B5 A5 G5 E5",
-  "F5 A5 C6 A5 G5 F5 E5 F5",
-  "D5 G5 B5 G5 A5 B5 D6 B5",
-  "E5 G5 C6 G5 A5 G5 E5 D5",
-  "C5 E5 A5 E5 F5 E5 D5 B4",
-  "F5 A5 C6 A5 Bb5 A5 G5 F5",
-  "G5 B5 D6 B5 A5 G5 E5 D5",
-  "A5 C6 E6 C6 B5 A5 G5 A5",
-  "A5 F5 A5 C6 B5 A5 G5 F5",
-  "G5 E5 G5 C6 D6 C6 B5 G5",
-  "B5 D6 G5 B5 A5 B5 D6 -",
-  "F5 A5 C6 A5 G5 A5 Bb5 A5",
-  "B5 G5 B5 D6 C6 B5 A5 G5",
-  "E5 G5 C6 G5 A5 B5 C6 -",
-  "D6 B5 G5 B5 C6 -  -  -"
+
+// Each line is a bar. Eight cells per bar, "-" sustains, "." leaves space.
+// Upper-case notes are an octave above lower-case. Accidentals are explicit.
+const records = [
+  {name:'せーのっ！SHAPE UP!', genre:'KAWAII FUTURE BASS', bpm:150, swing:0.5, base:72, color:'#FF609D',
+   progression:'F G Em Am F G Am C F G Em G F G Am C',
+   score:[
+    'a a C . a g . e', 'g - d e g . a b', 'g g B . g e d .', 'e - C b a . g .',
+    'a - - g e . f a', 'b - - a g . d e', 'C - - b a e . a', 'g - e d c . e g',
+    'a C . a C D C a', 'b D . b D E D b', 'g b D E . D b g', 'g . . . . . . .',
+    'a a C . a g . e', 'g - d e g . a b', 'C C E . D C a g', 'e g C - - . . .'
+   ]},
+  {name:'とろける午前０時', genre:'CAFÉ SWING', bpm:118, swing:0.608, base:72, color:'#FFD166',
+   progression:'C A7 Dm G C A7 Dm G Em A7 Dm G C A7 Dm C',
+   score:[
+    'e . g a . g e .', '#c e . g a . e #c', 'd - f a . f d .', 'b . a g . d b .',
+    'g - - e d . e g', 'a - - g e #c . e', 'f - - a f . d f', 'g - . b a g d .',
+    'e g . b g e . d', '#c . e g a . C #C', 'D . C a . f a C', 'b a g . . . d .',
+    'e . g a . g e .', '#c e . g a . C #C', 'D - a f d f a .', 'g e d . c - - .'
+   ]},
+  {name:'ミント・オーバードライブ', genre:'DRUM & BASS', bpm:174, swing:0.5, base:72, color:'#5EEAD4',
+   progression:'Am F C G Am F Dm E7 F G Am E7 Am F G Am',
+   score:[
+    'a e a b C . b a', 'f . a C . a g e', 'g e g a C . D C', 'b . a g d g . b',
+    'C - - b a e a b', 'a - - g f a g e', 'f - - a D C a f', 'e - #g b e . #g b',
+    'a f a C . a C D', 'b g b D . b D E', 'C a C E D C b a', '#g b D E . . . .',
+    'a e a b C . b a', 'f . a C . a g e', 'g d g a b C D b', 'C b a e a - - .'
+   ]}
 ];
-var CHORDS = [
-  ["C3","C4","E4","G4"], ["A2","A3","C4","E4"], ["F3","F3","A3","C4"], ["G3","G3","B3","D4"],
-  ["C3","C4","E4","G4"], ["A2","A3","C4","E4"], ["F3","F3","A3","C4"], ["G3","G3","B3","D4"],
-  ["A2","A3","C4","E4"], ["F3","F3","A3","C4"], ["C3","C4","E4","G4"], ["G3","G3","B3","D4"],
-  ["F3","F3","A3","C4"], ["G3","G3","B3","D4"], ["C3","C4","E4","G4"], ["G3","G3","B3","D4"]
-];
-var melodySteps = [];
-MELODY.forEach(function (bar, bi) {
-  bar.trim().split(/\s+/).forEach(function (tok, si) {
-    if (tok !== "-") melodySteps.push({ beat: bi * 4 + si * 0.5, midi: midi(tok), step: bi * 8 + si });
-  });
-});
-
-/* ---------------- chart generation ----------------
-   形の解禁スケジュール（読み方が段階的に変わる）:
-     小節 1-4  : ● タップだけ
-     小節 5-8  : ■ 長押しが登場（小節頭）
-     小節 9-12 : ▲ レーン移動が登場（裏拍）
-     小節13-16 : ★ ボーナス＋全種ミックスのフィナーレ        */
-function laneForPitch(m) {
-  var lane = Math.floor((m - 71) / 4);
-  return Math.max(0, Math.min(3, lane));
-}
-function buildChart(diff) {
-  var notes = [];
-  melodySteps.forEach(function (s) {
-    var bar = Math.floor(s.step / 8);
-    var inBar = s.step % 8;
-    var include;
-    if (diff === "easy") include = (inBar % 2 === 0);                    // 4分中心
-    else include = (inBar % 2 === 0) || (inBar % 4 === 1) || (bar >= 12 && inBar === 6);
-    if (!include) return;
-
-    var type = "tap";
-    if (bar >= 4 && bar < 8) {
-      if (inBar === 0) type = "hold";
-      else if (diff === "normal" && bar >= 6 && inBar === 4) type = "hold";
-    } else if (bar >= 8 && bar < 12) {
-      if (inBar === 2 || (diff === "normal" && inBar === 6)) type = "slide";
-    } else if (bar >= 12) {
-      if (inBar === 0) type = "star";
-      else if (inBar === 4) type = (bar === 12 || bar === 14) ? "hold" : (bar === 13 ? "slide" : "star");
-    }
-    notes.push({
-      beat: s.beat, lane: laneForPitch(s.midi), type: type,
-      durBeats: type === "hold" ? (diff === "easy" ? 1.25 : 1.5) : 0,
-      originLane: -1, dir: 0
+const voicings={
+  C:[36,55,60,64,71],F:[41,57,60,64,67],G:[43,55,59,62,69],
+  Am:[45,57,60,64,67],Em:[40,55,59,62,64],Dm:[38,53,57,60,64],
+  A7:[45,55,61,64,69],E7:[40,56,59,62,64]
+};
+function stepsOf(s){
+  const notes=[];
+  s.score.forEach((line,bar)=>{
+    const cells=line.split(' ');
+    if(cells.length!==8)throw Error('bar '+bar);
+    const time=i=>bar*4+Math.floor(i/2)+(i%2?s.swing:0);
+    cells.forEach((k,i)=>{
+      if(k==='-'||k==='.')return;
+      let j=i+1;
+      while(cells[j]==='-')j++;
+      const letter=k.slice(-1);
+      const m=s.base+({c:0,d:2,e:4,f:5,g:7,a:9,b:11})[letter.toLowerCase()]+(letter===letter.toUpperCase()?12:0)+(k[0]==='#'?1:0);
+      notes.push({bar,i,m,beat:time(i),len:time(j)-time(i)});
     });
   });
-
-  /* 長押し中は邪魔なノーツを間引く（同じレーンは全区間、他レーンは頭の0.75拍） */
-  var holds = notes.filter(function (n) { return n.type === "hold"; });
-  notes = notes.filter(function (n) {
-    return !holds.some(function (h) {
-      if (h === n || n.beat <= h.beat) return false;
-      if (n.lane === h.lane || diff === "easy") return n.beat < h.beat + h.durBeats;
-      return n.beat < h.beat + 0.75;
-    });
-  });
-
-  /* ▲ の移動元レーンを決める（隣のレーン。同拍で重なるなら反対側、それも無理なら●に戻す） */
-  var slideCount = 0;
-  notes.forEach(function (n) {
-    if (n.type !== "slide") return;
-    var preferred = (slideCount++ % 2 === 0) ? 1 : -1; // 移動方向（target から見て origin は逆）
-    var candidates = [n.lane - preferred, n.lane + preferred];
-    for (var i = 0; i < candidates.length; i++) {
-      var origin = candidates[i];
-      if (origin < 0 || origin > 3) continue;
-      var clash = notes.some(function (o) {
-        return o !== n && o.beat === n.beat && (o.lane === origin || o.originLane === origin);
-      });
-      if (!clash) { n.originLane = origin; n.dir = n.lane - origin; break; }
-    }
-    if (n.originLane < 0) n.type = "tap";
-  });
-
-  /* ふつうだけ、フィナーレの★に同時押しを添える */
-  if (diff === "normal") {
-    notes.slice().forEach(function (n) {
-      var bar = Math.floor(n.beat / 4);
-      if (n.type === "star" && (bar === 12 || bar === 15) && n.beat % 4 === 0 || (n.type === "star" && n.beat === 62)) {
-        var lane2 = (n.lane + 2) % 4;
-        var exists = notes.some(function (o) { return o.beat === n.beat && o.lane === lane2; });
-        if (!exists) notes.push({ beat: n.beat, lane: lane2, type: "star", durBeats: 0, originLane: -1, dir: 0 });
+  return notes;
+}
+let selected=0;
+function buildChart(diff){
+  const s=records[selected], easy=diff==='easy', notes=[], busy=[-10,-10,-10,-10];
+  let prev=-1, lastBeat=-10, slide=0;
+  for(const v of stepsOf(s)){
+    const {beat,bar,i,len,m}=v;
+    if(easy && (beat-lastBeat<.79 || (i===7&&bar!==15)))continue;
+    let type='tap';
+    if(bar>=4&&bar<8&&i===0&&len>=1)type='hold';
+    if(bar>=8&&bar<12&&i===0&&bar!==11)type='slide';
+    if(!easy&&bar>=8&&bar<11&&i===5)type='slide';
+    if(bar>=12&&i===0)type='star';
+    if(bar===15&&len>=1)type='star';
+    if(bar===13&&i===3&&type==='tap')type='slide';
+    if(bar===14&&len>=1&&i!==0)type='hold';
+    // Use alternating hands for runs, with a predictable repeat for a returning phrase.
+    const seed=(bar===12||bar===13?bar-12:bar);
+    const motif=[[0,2,1,3,0,2,1,3],[1,3,0,2,1,2,0,3],[2,0,3,1,2,0,3,1]][selected];
+    let lane=(motif[i]+(seed%2)*2)%4;
+    if(easy)lane=[[0,2,1,3],[1,3,2,0],[2,1,3,0],[3,0,2,1]][(seed+selected)%4][Math.floor(i/2)];
+    else if(m>=84)lane=lane%2+2;
+    if(prev===lane)lane=(lane+2)%4;
+    if(beat-lastBeat<.65 && prev>=0 && Math.floor(lane/2)===Math.floor(prev/2))lane=(lane+2)%4;
+    if(busy[lane]>beat)lane=[lane^1,lane^2,lane^3].find(x=>busy[x]<=beat);
+    if(lane===undefined)continue;
+    const dur=type==='hold'?Math.max(.7,len-.13):0;
+    let origin=-1;
+    if(type==='slide'){
+      let d=slide++%2?1:-1;
+      origin=lane+d;
+      if(origin<0||origin>3)origin=lane-d;
+    }
+    function put(x){
+      notes.push({beat,lane:x,type,durBeats:dur,originLane:origin,dir:origin<0?0:x-origin});
+      busy[x]=beat+dur+(type==='hold'?.32:.32/(60/s.bpm));
+    }
+    put(lane);
+    if(!easy&&type==='star'&&(bar===12||bar===15)&&busy[lane^2]<=beat)put(lane^2);
+    prev=lane;lastBeat=beat;
+  }
+  return notes.sort((a,b)=>a.beat-b.beat||a.lane-b.lane);
+}
+// Pure PCM generator. No codecs, samples, requests, or timing loops during a song.
+function makeRecord(id){
+  const s=records[id], beat=60/s.bpm, R=32000, N=Math.ceil(66*beat*R), tau=2*Math.PI;
+  const swing=id===1, fast=id===2, pop=id===0;
+  const newBus=()=>[new Float32Array(N),new Float32Array(N)];
+  const rhythm=newBus(), backing=newBus(), melody=newBus(), room=newBus();
+  const root=s.progression.split(' ').map(chord=>voicings[ chord ]);
+  const S=new Float32Array(32768), warm=new Float32Array(32768), bright=new Float32Array(32768);
+  for(let j=0;j<S.length;j++){
+    let x=tau*j/S.length;
+    S[j]=Math.sin(x);
+    for(let k=1;k<16;k++){
+      warm[j]+=Math.sin(k*x)*Math.pow(.63,k-1)/k;
+      bright[j]+=Math.sin(k*x)*Math.pow(.91,k-1)/k;
+    }
+  }
+  let seed=45845+id; const rand=()=>((seed=Math.imul(1664525,seed)+1013904223|0)>>>0)/2147483648-1;
+  const hz=m=>440*2**((m-69)/12), idx=t=>Math.round(t*beat*R);
+  const sin=x=>S[(x*32768)&32767];
+  function note(voice,m,at,len,g,pan=0,bus=backing){
+    let F=hz(m), a=idx(at), dur=len*beat, rel=({keys:.19,lead:.072,mallet:.20,bass:.052,reed:.075,wide:.095,pad:.22,bell:.25})[voice];
+    const attack=voice==='pad'?.051:voice==='wide'?.013:voice==='bass'?.004:.0035;
+    let n=Math.min(N-a,Math.ceil((dur+rel)*R)), L=g*Math.sqrt(1-pan), H=g*Math.sqrt(1+pan);
+    let phi=0, p=rand(),v=0;
+    for(let j=0;j<n;j++){
+      const t=j/R,x=t*F, e=Math.min(1,t/attack)*Math.max(0,Math.min(1,1-(t-dur)/rel))**2;
+      let y;
+      switch(voice){
+      case 'lead':
+        phi+=F/R*(1+.025*Math.exp(-t*99)+.004*sin(t*5.6)*Math.min(1,t*7));
+        y=(.8*sin(phi)+.31*sin(phi*2)*Math.exp(-t*9)+.16*sin(phi*3.01)+.24*sin(phi*.5)+.20*sin(phi*.995))*(.53+.47*Math.exp(-t*7));
+        break;
+      case 'reed':
+        phi+=F/R*(1-.049*Math.exp(-t*100)+.003*sin(t*5.2));
+        y=(.55*warm[(phi*32768)&32767]+.28*bright[(phi*.995*32768)&32767]+.28*sin(phi*1.005)+.22*sin(phi*.5))*(.58+.42*Math.exp(-t*7));
+        break;
+      case 'mallet':
+        y=(sin(x)+.35*sin(4.006*x)*Math.exp(-t*28)+.12*sin(1.997*x)+.12*sin(6.11*x)*Math.exp(-t*45))*(.82+.18*sin(5.4*t+.27))*Math.exp(-t*2.4);
+        break;
+      case 'keys':
+        y=sin(x+.18*sin(x*1.001)+.22*Math.exp(-t*13)*sin(x*3))*.76+.25*sin(x*2.003)*Math.exp(-t*9);
+        y*=Math.exp(-t*2.4);break;
+      case 'wide':
+        y=.38*bright[((x*.988+p)*32768)&32767]+.46*bright[((x+.14)*32768)&32767]+.31*bright[((x*1.009-p)*32768)&32767];
+        y*=.65+.35*Math.exp(-t*10);break;
+      case 'pad':
+        y=.58*warm[((x*.995+p)*32768)&32767]+.55*warm[((x*1.005-p)*32768)&32767];break;
+      case 'bass':
+        phi+=F/R*(1+.19*Math.exp(-t*105));
+        if(swing)y=(sin(phi)+.46*sin(phi*2)*Math.exp(-t*7)+.25*sin(phi*3.007)*Math.exp(-t*13)+.075*rand()*Math.exp(-t*80))*Math.exp(-t*3.8);
+        else if(fast)y=.72*sin(phi)+.21*bright[(phi*32768*1.99)&32767]+.24*bright[(phi*32768*2.02)&32767]+.09*sin(phi*3);
+        else y=.84*sin(phi)+.32*warm[(phi*65536)&32767]+.18*sin(phi*3)*Math.exp(-t*8);
+        break;
+      case 'bell': y=(sin(x)+.26*sin(2.015*x)+.10*sin(3.502*x))*Math.exp(-t*6);break;
       }
-    });
-  }
-
-  notes.sort(function (a, b) { return a.beat - b.beat || a.lane - b.lane; });
-  return notes.filter(function (n, i) {
-    return i === 0 || !(n.beat === notes[i - 1].beat && n.lane === notes[i - 1].lane);
-  });
-}
-["easy", "normal"].forEach(function (d) {
-  document.getElementById("cnt-" + d).textContent = buildChart(d).length + "ノーツ";
-});
+      v=e*y;
+      bus[0][a+j]+=v*L;bus[1][a+j]+=v*H;
+    }
+  }
+  const duck=new Float32Array(N);duck.fill(1);
+  function drum(type,at,g,pan=0){
+    let a=idx(at),n=Math.min(N-a,Math.floor(R*({k:.345,s:.228,h:.088,o:.25,x:.8,r:.075,t:.16})[type]));
+    let last=0,low=0,mid=0,phase=0;
+    const l=g*Math.sqrt(1-pan),r=g*Math.sqrt(1+pan);
+    for(let j=0;j<n;j++){
+      let t=j/R, z=rand(),hp=z-last;last=z;
+      low+=.105*(z-low);mid+=.61*(z-mid);
+      let bp=mid-low,y=0;
+      if(type==='k'){
+        phase+=(swing?62:fast?51:48)/R+139/R*Math.exp(-t*51)+610/R*Math.exp(-t*260);
+        y=Math.tanh(1.72*sin(phase))*Math.exp(-t*(swing?16:10.5))+.17*hp*Math.exp(-t*380);
+        duck[a+j]=Math.min(duck[a+j],1-(swing?.23:fast?.54:.80)*Math.exp(-t*(fast?18:12)));
+      }else if(type==='s'){
+        phase+=(191+90*Math.exp(-t*66))/R;
+        y=.69*sin(phase)*Math.exp(-t*22)+bp*1.32*Math.exp(-t*17)+.27*hp*Math.exp(-t*49);
+        if(pop)y+=.86*bp*(Math.exp(-Math.abs(t-.012)*290)+Math.exp(-Math.abs(t-.026)*180));
+      }else if(type==='r'){
+        y=(.8*sin(t*477)+.65*sin(t*1023)+bp*.7)*Math.exp(-t*69);
+      }else if(type==='t'){
+        y=(sin(132*t)+.58*sin(176*t)+.12*bp)*Math.exp(-t*24);
+      }else y=(hp*.67+bp*.21)*Math.exp(-t*(type==='x'?5:type==='o'?17:74));
+      y*=Math.min(1,j/14,(n-j)/128);
+      rhythm[0][a+j]+=y*l;rhythm[1][a+j]+=y*r;
+    }
+  }
+  function sweep(at,dur,g){
+    let a=idx(at),n=idx(dur),u=0,v=0;
+    for(let j=0;j<n;j++){
+      let p=j/n,z=rand();u+=(.014+.44*p*p)*(z-u);v+=.019*(z-v);
+      let y=(u-v)*p*g*Math.min(1,(n-j)/200);
+      rhythm[0][a+j]+=y*(1+.32*sin(5*p));rhythm[1][a+j]+=y*(1-.32*sin(5*p));
+    }
+  }
+  // Tiny original synthetic call built from vowel formants and breath.
+  function syllable(at,len,m,vowel,start,end){
+    const form={e:[545,2150,2910],o:[510,925,2670],a:[856,1440,2900],i:[351,2520,3160],u:[403,1240,2500],n:[310,1120,2380]}[vowel];
+    let f=hz(m),a=idx(at),n=idx(len),ph=0,last=0;
+    const weights=Array.from({length:17},(_,k)=>.47/(k+1)+form.reduce((t,h,i)=>t+Math.exp(-.5*((f*(k+1)-h)/(i?196:148))**2)*[.75,.52,.18][i],0));
+    for(let j=0;j<n;j++){
+      let t=j/R,q=j/n,z=rand(), y=0;
+      ph+=f/R*(.955+.057*Math.min(1,t*25)+.007*sin(6*t)-.043*q*q);
+      let env=Math.min(1,(n-j)/650,Math.max(0,t-start)*110);
+      for(let k=0;k<weights.length;k++)y+=weights[k]*sin((k+1)*ph);
+      y*=.16*env;
+      if(t<start)y+=(z-last)*end*Math.sin(Math.PI*t/start);
+      last=z;
+      melody[0][a+j]+=y;melody[1][a+j]+=y;
+    }
+  }
+  for(const v of stepsOf(s)){
+    let {beat:b,m,len,bar,i}=v, drop=bar>=12;
+    let d=len>=1?len-.09:len*(swing?.78:fast?.73:.76);
+    let g=(i===0?1.08:i%2?.89:1)*(drop?1.1:1);
+    note(swing?'mallet':fast?'reed':'lead',m,b,d,g*(swing?.295:.233),0,melody);
+    if(swing)note('keys',m-12,b,d,.092,-.16,melody);
+    if(drop||(!swing&&bar<4&&i===0))note('bell',m+(swing?0:12),b,d*.76,.063,.32,melody);
+    if(drop&&!swing)note('reed',m-12,b,d,.093,-.25,melody);
+  }
+  for(let b=0;b<16;b++){
+    let at=b*4,ch=root[b],base=ch[0],drop=b>=12,soft=b>=4&&b<8,cut=b===11,final=b===15;
+    const stop=cut?(pop?1:swing?2:2):final?2.8:4;
+    function chord(kind,t,d,g){
+      if(t>=stop)return;
+      ch.slice(1).forEach((m,i)=>note(kind,m,at+t+(swing?i*.012:0),Math.min(stop-t,d),g,[-.58,.38,-.30,.63][i]));
+    }
+    if(b===0||b===12||(!swing&&b===8))drum('x',at,.126,.18);
+    if(swing){
+      chord('keys',0,1.24,.123);chord('keys',1+s.swing,.28,.117);chord('keys',b%2?2.98:2+s.swing,.53,.125);
+      if(b%2===0)chord('keys',3+s.swing,.22,.085);
+      if(soft||drop)chord('pad',0,3.7,.037);
+      let next=root[(b+1)%16][0];
+      let walk=[base,base+7,base+(ch[2]%12===((base+3)%12)?3:4),next+(base<next?-1:1)];
+      for(let j=0;j<stop;j++){
+        note('bass',walk[j],at+j,.81,.334);
+        drum('h',at+j,.045,-.23);
+        drum(j%2?'o':'h',at+j+s.swing,j%2?.044:.036,.34);
+        if(j%2){drum('r',at+j,.26);drum('s',at+j,.126,-.2)}
+        else drum('k',at+j,.33);
+        if(drop&&j%2===0)drum('r',at+j+s.swing,.083,.34);
+      }
+      if(b%4===3&&!final){[2.55,3,3.61].forEach((p,j)=>drum('r',at+p,.12+j*.044,.32-j*.3))}
+      if(soft)note('bell',ch[4]+12,at+2.6,.5,.072,.38);
+    }else{
+      if(soft){chord('pad',0,3.8,.103);chord('keys',0,1.4,.118);chord('keys',2.5,.62,.117)}
+      else if(pop){
+        for(let p of (drop?[0,.75,1.5,2,2.75,3.5]:[0,1.5,2.5]))chord('wide',p,drop?.44:.65,drop?.104:.079);
+        chord('pad',0,3.6,.046);
+      }else{
+        chord('pad',0,3.68,.084);
+        for(let p of [0,1.5,2.75,3.5])chord('wide',p,.31,drop?.101:.071);
+      }
+      const baseNote=base>40?base-12:base;
+      const line=soft?[[0,1.34,0],[2,.71,7],[3,.42,12]]:
+        fast?[[0,1.28,0],[1.5,.65,12],[2.5,.67,0],[3.25,.34,7],[3.75,.19,12]]:
+        [[0,.64,0],[.75,.42,12],[1.5,.35,0],[2,.66,0],[2.75,.5,7],[3.5,.33,12]];
+      for(let [p,d,k] of line)if(p<stop)note('bass',baseNote+k,at+p,Math.min(d,stop-p),fast?.358:.34);
+      const kicks=soft?[0,2.5]:fast?(b%2?[0,1.75,2.5,3.5]:[0,1.5,2.5]):drop?[0,1,2,3]:[0,1.5,2,3.5];
+      for(let p of kicks)if(p<stop)drum('k',at+p,.63);
+      for(let p of (soft?[2]:[1,3]))if(p<stop){drum('s',at+p,.41);drum('r',at+p+.018,.099,-.2)}
+      for(let p=0;p<stop;p+=.5){
+        drum(p%1&&(!fast||p===3.5)?'o':'h',at+p,p%1?.075:.047,p%1?.31:-.19);
+        if(fast&&!soft&&p%1)drum('h',at+p+.25,.036,-.4);
+      }
+      if(fast&&!soft&&!cut&&!final){drum('s',at+1.75,.083,.32);drum('s',at+3.75,.096,-.19)}
+      if((b===3||b===7||b===10)&&!swing){
+        for(let j=0;j<4;j++)drum(j%2?'s':'t',at+3+j*.25,.104+.049*j,.4-.24*j);
+      }
+      if(soft||b===9||b===10||drop){
+        for(let j=0;j<stop*4;j++){
+          if(j%2===0&&!drop)continue;
+          let key=ch[1+([0,1,3,2,1,2,3,1][j%8])];
+          note('bell',key+12,at+j*.25,.18,.048+(j%4===0?.014:0),.56*sin(j/7));
+        }
+      }
+    }
+  }
+  if(pop){
+    sweep(42,2.9,.165);
+    syllable(45,.77,64,'e',.066,.13);syllable(45.78,.18,67,'n',0,0);
+    syllable(45.93,.48,67,'o',0,0);syllable(46.56,.55,69,'e',.083,.13);
+    syllable(47.09,.21,69,'i',0,0);syllable(47.4,.34,72,'a',.018,.13);
+    syllable(47.78,.14,72,'u',.012,.065);
+  }else if(fast){
+    sweep(43,3,.11);
+    for(let j=0;j<6;j++)drum('s',46+j*.25,.16+j*.042,-.43+.16*j);
+  }else{drum('r',46,.23,.17);drum('r',47,.27,-.2)}
+  const last=fast?[45,52,57,60,64,69]:[36,55,60,64,67,72];
+  last.forEach((m,j)=>note(j===0?'bass':'keys',m,64+j*.019,1.14,j===0?.24:.103,.11*(j-2)));
+  note('bell',fast?81:84,64,.8,.13,.18);drum('k',64,.41);drum('x',64,.112,.4);
+  // Stereo cross-delay and short diffuse room, with the break before the last chorus left clear.
+  let echo=idx(swing?.666:.75), max=0;
+  for(let j=0;j<N;j++){
+    for(let c=0;c<2;c++){
+      const d=j>echo?room[1-c][j-echo]:0;
+      room[c][j]=melody[c][j]+backing[c][j]*.14+d*.27;
+      const refl=(j>1671?room[1-c][j-1671]*.066:0)+(j>2570?room[c][j-2570]*.048:0);
+      let y=backing[c][j]*duck[j]+rhythm[c][j]+melody[c][j]+refl+d*(swing?.12:.18);
+      const t=j/(R*beat);
+      if(pop&&t>45.2&&t<48)y=melody[c][j]*.88+refl*.37;
+      if(fast&&t>47.35&&t<48)y*=Math.max(0,1-(t-47.35)*8);
+      let z=Math.tanh(y*(swing?1.38:1.22))*Math.min(1,(N-j)/(beat*R*.69));
+      max=Math.max(max,Math.abs(z));rhythm[c][j]=z;
+    }
+  }
+  for(let ch of rhythm)for(let i=0;i<N;i++)ch[i]*=.87/max;
+  return {channels:rhythm,rate:R};
+}
 
 /* ---------------- audio ---------------- */
@@ -710,5 +932,5 @@
   master = AC.createGain(); master.gain.value = muted ? 0 : 0.9;
   master.connect(comp); comp.connect(AC.destination);
-  musicGain = AC.createGain(); musicGain.gain.value = 0.85; musicGain.connect(master);
+  musicGain = AC.createGain(); musicGain.gain.value = 0.76; musicGain.connect(master);
   sfxGain = AC.createGain(); sfxGain.gain.value = 0.9; sfxGain.connect(master);
   noiseBuf = AC.createBuffer(1, AC.sampleRate * 0.5, AC.sampleRate);
@@ -769,71 +991,122 @@
 }
 
-function scheduleSong(startAt) {
-  for (var c = 4; c >= 1; c--) {
-    tone({ freq: c === 1 ? 1046 : 784, at: startAt - c * BEAT, dur: 0.16, gain: 0.10, harmonic: 0.3, sustain: 0.35, dest: sfxGain });
-  }
-  /* メロディ: 丸いプラック（サイン＋倍音）。8bitの矩形波は使わない */
-  melodySteps.forEach(function (s) {
-    var at = startAt + s.beat * BEAT;
-    var long = (s.beat >= 62);
-    tone({ freq: freq(s.midi), at: at, dur: long ? BEAT * 3.4 : BEAT * 0.62, gain: 0.20,
-           harmonic: 0.38, attack: 0.007, sustain: long ? 0.65 : 0.42, filterFreq: 5200 });
-    tone({ freq: freq(s.midi - 12), at: at, dur: BEAT * 0.5, gain: 0.045, type: "triangle", attack: 0.01, sustain: 0.5 });
+// The song and the note chart share a beat clock. Keep synthesis out of the animation loop.
+const byId=id=>document.getElementById(id);
+const trackRows=Array.from(document.querySelectorAll('.trackRow'));
+const prepared=new Map();
+let audition=null, pendingId=0;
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
   });
-  for (var bar = 0; bar < BARS; bar++) {
-    var chord = CHORDS[bar];
-    var root = midi(chord[0]);
-    var tones = chord.slice(1).map(midi);
-    var barAt = startAt + bar * 4 * BEAT;
-    /* ベース: 丸く弾む三角波＋倍音 */
-    var bassPat = [0, 0, 12, 0, 7, 0, 12, 10];
-    for (var i = 0; i < 8; i++) {
-      tone({ freq: freq(root + bassPat[i]), at: barAt + i * BEAT * 0.5, dur: BEAT * 0.5,
-             gain: 0.23, type: "triangle", harmonic: 0.22, attack: 0.01, sustain: 0.65, filterFreq: 1400 });
-    }
-    if (bar >= 4) {
-      /* アルペジオ: オルゴール寄りのサイン */
-      for (var a = 0; a < 16; a++) {
-        var m = tones[a % tones.length] + 12;
-        tone({ freq: freq(m), at: barAt + a * BEAT * 0.25, dur: BEAT * 0.3, gain: 0.030,
-               harmonic: 0.5, attack: 0.004, sustain: 0.3 });
-      }
-    } else {
-      /* パッド: デチューンした三角波をローパスで丸める */
-      tones.forEach(function (mm) {
-        [-7, 7].forEach(function (det) {
-          tone({ freq: freq(mm), at: barAt, dur: BEAT * 3.9, gain: 0.021, type: "triangle",
-                 detune: det, attack: 0.16, sustain: 0.9, filterFreq: 1100 });
-        });
-      });
-    }
-    /* ドラム: 丸いキック、やわらかいスネア/ハット */
-    [0, 2].forEach(function (b) {
-      tone({ freq: 150, slideTo: 48, at: barAt + b * BEAT, dur: 0.15, gain: 0.46, sustain: 0.35 });
-    });
-    if (bar % 2 === 1) {
-      tone({ freq: 150, slideTo: 48, at: barAt + 3.5 * BEAT, dur: 0.13, gain: 0.30, sustain: 0.35 });
-    }
-    [1, 3].forEach(function (b) {
-      noise({ at: barAt + b * BEAT, dur: 0.10, gain: 0.105, filterType: "bandpass", filterFreq: 1650 });
-      tone({ freq: 196, at: barAt + b * BEAT, dur: 0.07, gain: 0.035, sustain: 0.3 });
-    });
-    for (var h = 0; h < 8; h++) {
-      noise({ at: barAt + h * BEAT * 0.5, dur: h % 2 ? 0.05 : 0.028, gain: h % 2 ? 0.042 : 0.022, filterFreq: 8200 });
-    }
-    /* 新しい形が解禁される小節で「SHAPE UP!」ジングル */
-    if (bar === 4 || bar === 8 || bar === 12) {
-      [72, 76, 79, 84].forEach(function (mm, i2) {
-        tone({ freq: freq(mm), at: barAt - BEAT + i2 * BEAT * 0.25, dur: BEAT * 0.42, gain: 0.075,
-               harmonic: 0.45, sustain: 0.4, dest: sfxGain });
-      });
-    }
-  }
-  var endAt = startAt + SONG_BEATS * BEAT;
-  [72, 76, 79, 84, 88].forEach(function (m, i) {
-    tone({ freq: freq(m), at: endAt + i * BEAT * 0.25, dur: BEAT * 1.8, gain: 0.13, harmonic: 0.4, sustain: 0.6 });
-  });
-  noise({ at: endAt, dur: 0.5, gain: 0.035, filterFreq: 9000 });
-}
+  prepared.set(id,promise);
+  promise.catch(()=>prepared.delete(id));
+  return promise;
+}
+const decoded=[];
+async function obtainBuffer(id){
+  if(decoded[id])return decoded[id];
+  const pcm=await renderAsync(id);
+  if(!decoded[id]){
+    const buf=AC.createBuffer(2,pcm.channels[0].length,pcm.rate);
+    pcm.channels.forEach((a,c)=>buf.copyToChannel(a,c));
+    decoded[id]=buf;prepared.delete(id);
+  }
+  return decoded[id];
+}
+function resetListen(){
+  pendingId++;
+  if(audition){
+    audition.onended=null;
+    try{audition.stop()}catch(e){}
+    audition.disconnect();audition=null;
+  }
+  for(let row of trackRows){
+    row.classList.remove('listening');
+    const b=row.querySelector('.listen');
+    b.textContent='▶';b.setAttribute('aria-pressed','false');
+  }
+  byId('startBtn').textContent='▶ スタート';
+  byId('playNotice').textContent='';
+}
+function selectSong(id){
+  resetListen();selected=id;
+  let s=records[id];
+  BPM=s.bpm;BEAT=60/BPM;
+  for(let i=0;i<trackRows.length;i++){
+    const row=trackRows[i],r=records[i];
+    row.classList.toggle('picked',id===i);
+    row.querySelector('.choose').setAttribute('aria-pressed',String(i===id));
+    row.style.setProperty('--hue',r.color);
+    row.querySelector('.trackname').textContent=r.name;
+    row.querySelector('.trackinfo').textContent=r.genre;
+    row.querySelector('.tempo').innerHTML=r.bpm+'<small>BPM</small>';
+    row.querySelector('.listen').setAttribute('aria-label',r.name+'を試聴・停止');
+  }
+  for(let difficulty of ['easy','normal'])byId('cnt-'+difficulty).textContent=buildChart(difficulty).length+' ノーツ';
+  byId('chipName').textContent='♪ '+s.name;
+  byId('chipTempo').textContent='BPM '+s.bpm+' ／ 約'+Math.round(END_BEATS*BEAT)+'秒';
+  byId('titleMeta').textContent='TRACK 0'+(id+1)+' / 03　✦　約'+Math.round(END_BEATS*BEAT)+'秒';
+}
+async function activate(listen){
+  resetListen();
+  const ticket=pendingId, id=selected;
+  const row=trackRows[id],btn=row.querySelector('.listen');
+  if(listen){btn.textContent='…';btn.setAttribute('aria-pressed','true')}
+  else byId('startBtn').textContent='曲を準備中…';
+  try{
+    initAudio();
+    if(listen&&muted)toggleMute();
+    const [buffer]=await Promise.all([obtainBuffer(id),AC.resume()]);
+    if(ticket!==pendingId)return;
+    resetListen();
+    if(listen){
+      const src=AC.createBufferSource();src.buffer=buffer;src.connect(musicGain);
+      audition=src;
+      src.onended=()=>{if(audition===src)resetListen()};
+      row.classList.add('listening');btn.textContent='■';btn.setAttribute('aria-pressed','true');
+      row.style.setProperty('--playtime',buffer.duration+'s');
+      src.start();
+    }else{
+      launchGame();
+    }
+  }catch(e){
+    if(ticket!==pendingId)return;
+    resetListen();byId('playNotice').textContent='音声を準備できません。もう一度タップしてください。';
+  }
+}
+function startGame(){
+  if(state==='title')activate(false);
+  else if(decoded[selected])launchGame();
+}
+function scheduleSong(at){
+  for(let j=4;j>=1;j--)tone({freq:j===1?1046:784,at:at-j*BEAT,dur:.11,gain:.113,harmonic:.28,sustain:.32,dest:sfxGain});
+  const src=track(AC.createBufferSource());
+  src.buffer=decoded[selected];src.connect(musicGain);src.start(at);
+}
+trackRows.forEach((row,i)=>{
+  row.querySelector('.choose').onclick=()=>{const follow=!!audition;selectSong(i);if(follow)activate(true)};
+  row.querySelector('.listen').onclick=()=>{
+    if(i===selected&&row.querySelector('.listen').getAttribute('aria-pressed')==='true'){resetListen();return}
+    selectSong(i);activate(true);
+  };
+});
+document.addEventListener('visibilitychange',()=>{if(document.hidden&&state==='title')resetListen()});
+window.addEventListener('pagehide',()=>{if(state==='title')resetListen()});
 
 function sfxHit(lane, perfect) {
@@ -1109,4 +1382,5 @@
 var bannerTimer = null;
 function showBanner(sec) {
+  drawMascotCanvas(byId("mascot"), sec.type, true);
   document.getElementById("bannerText").innerHTML = sec.html;
   drawMascotCanvas(document.getElementById("bannerMascot"), sec.type, false);
@@ -1144,5 +1418,8 @@
 }
 
-function startGame() {
+function launchGame() {
+  keyDown.fill(false);pointerLanes={};
+  byId("call").textContent="";
+  byId("resultRecord").textContent=records[selected].name+" ／ "+(difficulty==="easy"?"かんたん":"ふつう");
   initAudio();
   if (AC.state === "suspended") AC.resume();
@@ -1436,4 +1713,6 @@
   var beatNow = now / BEAT;
 
+  const call=selected===0&&beatNow>=45&&beatNow<48?(beatNow<46.55?"せーのっ！":"SHAPE UP!"):"";
+  if(byId("call").textContent!==call)byId("call").textContent=call;
   if (now < 0) {
     var c = Math.ceil(-now / BEAT);
@@ -1788,4 +2067,5 @@
   lastDtSec = state === "paused" ? 0 : dtSec;
   if (state === "playing") update();
+  if (state === "title" && document.hidden) return;
   var now = (state === "playing" || state === "paused" || state === "finished") ? songTime() : -99;
   var beatNow = now / BEAT;
@@ -1861,4 +2141,5 @@
   if (AC && AC.state === "suspended") AC.resume();
   state = "title";
+  byId("call").textContent="";
   countdownEl.classList.remove("show");
   bannerEl.classList.remove("show");
@@ -1906,5 +2187,6 @@
   drawMascotCanvas(c, c.getAttribute("data-type"), true);
 });
-document.getElementById("chipCount").textContent = buildChart(difficulty).length;
+selectSong(0);
+renderAsync(0).then(()=>{if(state==='title'&&!decoded[1])return renderAsync(1)}).then(()=>{if(state==='title'&&!decoded[2])return renderAsync(2)}).catch(()=>{});
 resetStats();
 </script>
```

</details>

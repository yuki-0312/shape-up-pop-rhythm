# Spin 版を一時ディレクトリに組み立てる

[操作・確認結果](spin.md)

元のファイルは [fe99078](https://github.com/yuki-0312/shape-up-pop-rhythm/commit/fe99078d637d30280508ad46f85213fff4614d3a) の index.html。音源とキャラはそのまま使用し、以下の差分でプレイ画面と入力方式を変更する。リポジトリのルートで実行すると現在の作業ツリーを変えずに試せる。

削除する旧名が差分に残らないよう、指定コミットの該当行だけ一時コピーで置き換えてから差分を適用する。

```bash
set -eu
work=$(mktemp -d)
git show fe99078d637d30280508ad46f85213fff4614d3a:index.html | sed '435s/.*/REMOVED_NAME_LINE/;438s/.*/REMOVED_NAME_LINE/;486s/.*/REMOVED_NAME_LINE/;487s/.*/REMOVED_NAME_LINE/;600s/.*/REMOVED_NAME_LINE/;660s/.*/REMOVED_NAME_LINE/;2195s/.*/REMOVED_NAME_LINE/' > "$work/index.html"
sed -n '/^```diff$/,/^```$/p' docs/design/spin-source.md | sed '1d;$d' > "$work/spin.diff"
(
 cd "$work"
 git apply --check spin.diff
 git apply --whitespace=nowarn spin.diff
 mv index.html ShapeUp-Spin.html
 sha256sum ShapeUp-Spin.html
)
printf '%s\n' "$work/ShapeUp-Spin.html"
```

照合用 SHA-256 は `c5504e98632f388b5aa9af529a07a43ebb652d96e6056883243cbf3b5f9d2994`。

```diff
--- a/index.html
+++ b/index.html
@@ -5,7 +5,7 @@
 <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
 <meta name="color-scheme" content="dark" />
 <link rel="icon" href="data:," />
-<title>SHAPE UP! ぽっぷ☆リズム</title>
+<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Spin</title>
 
 <style>
 *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
@@ -393,6 +393,213 @@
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
+/* Candy orbit */
+#field{touch-action:none}
+#brandMini,#runInfo,#keysMini,#cue,#leadInfo{display:none}
+#stage.ingame{background:#120518;--foam:#ffebed;--aqua:#84ffdb;--s:min(1vw,.59dvh);--top:max(2dvh,env(safe-area-inset-top));--edge:max(3.8vw,calc(50% - 42dvh))}
+#stage.ingame :is(.nextUp,.shape-badge,.metrics,.dusk,#sky,.stars,.halo,.platform,.fever-banner,#prompt,#thumbArea,.gauge-label){display:none}
+#stage.ingame :is(#brandMini,#runInfo,#keysMini,#cue,#leadInfo,#miniTrack){display:block;pointer-events:none;position:absolute;z-index:5}
+#stage.ingame #brandMini{left:var(--edge);top:var(--top);font:1000 calc(4.65 * var(--s))/.98 var(--num);color:#fff5ef;letter-spacing:-.04em;-webkit-text-stroke:.035em #fff2ef;text-shadow:0 0 .12em #fa69a2,0 .061em .02em #ee357a,0 0 .27em #ff3d89;transform:rotate(-2deg)}
+#brandMini em{color:#ffe488;font-style:normal;font-size:.8em;vertical-align:top;-webkit-text-stroke:0}
+#brandMini span{display:block;font:1000 .78em/1.33 var(--jp);letter-spacing:.02em;color:#ffb5d0;-webkit-text-stroke:0}
+#brandMini i{color:#9bffe1;font-style:normal;text-shadow:0 1px #2db093,0 0 8px #65efcf88}
+#stage.ingame .progress{left:var(--edge);top:calc(var(--top) + 10.85 * var(--s));height:calc(1.1 * var(--s));width:calc(28 * var(--s));border-radius:50px;overflow:hidden;border:1px solid #ffedd8b8;background:#412130}
+#stage.ingame .progress-fill{background:linear-gradient(90deg,#fa4c90,#ffe3a4,#72fada)}
+#stage.ingame #miniTrack{left:var(--edge);transform:none;text-align:left;top:calc(var(--top) + 12.95 * var(--s));font-size:clamp(9px,2.27 * var(--s),14px);color:#ecd7e6;white-space:nowrap;width:calc(42 * var(--s));overflow:hidden;text-overflow:ellipsis}
+#miniTrack:before{content:'♫  ';color:#ffaacb}
+#stage.ingame .hud{inset:0;padding:0;display:block;z-index:7}
+#stage.ingame .score-box{position:absolute;right:var(--edge);top:var(--top);text-align:right}
+#stage.ingame .score-label{color:var(--aqua);letter-spacing:.12em;font-size:clamp(9px,2.15 * var(--s),17px);text-shadow:0 0 .45em #5ffbcd99}
+#stage.ingame .score-value{color:#fff4eb;font:1000 calc(5.55 * var(--s))/1.06 var(--num);letter-spacing:.025em;text-shadow:0 0 11px #fe608355;-webkit-text-stroke:.035em}
+#stage.ingame .time-left{display:none}
+#stage.ingame .icon-btn{position:absolute;top:calc(var(--top) + var(--s) * 16.7);width:clamp(33px,8 * var(--s),52px);height:clamp(33px,8 * var(--s),52px);font:900 clamp(13px,3.4 * var(--s),20px) var(--num);background:#16091ead;color:var(--foam);border:1.5px solid #ffe3eddb;box-shadow:0 0 10px #fc487635}
+#stage.ingame #pauseBtn{left:var(--edge)}
+#stage.ingame #muteBtn{left:calc(var(--edge) + clamp(40px,10 * var(--s),62px))}
+#stage.ingame #runInfo{display:flex;gap:calc(var(--s)*1.3);top:calc(var(--top) + var(--s)*9.8);right:var(--edge);color:#2b0d23;align-items:center}
+#runInfo b{border:1px solid #fff6f3;border-radius:2em;padding:.35em .65em;font:900 clamp(8px,1.97 * var(--s),14px)/1 var(--num);background:linear-gradient(90deg,#ff89b8,#ff679f);box-shadow:0 0 10px #ff68bc50}
+#runInfo #streak{background:linear-gradient(100deg,#62e4c5,#c4ffdc);min-width:9.2em;text-align:center}
+#stage.ingame .gauge-wrap{left:auto;right:var(--edge);width:calc(18.4 * var(--s));bottom:auto;top:calc(var(--top) + var(--s)*14.25)}
+#stage.ingame .gauge{height:calc(1.37 * var(--s));border:1px solid #fff1f2b3;box-shadow:none;margin:0;background:#39222b}
+#stage.ingame .gauge-fill{background:linear-gradient(90deg,#69f9e4,#ff89b6)}
+#stage.ingame .judge-zone{inset:0;width:100%;transform:none;z-index:6}
+#stage.ingame .combo{position:absolute;top:16.5%;right:var(--edge);font:1000 calc(11 * var(--s))/.97 var(--num);color:#fff6f1;letter-spacing:-.01em;-webkit-text-stroke:.045em #fff1f0;text-shadow:0 .06em #da4481,0 0 .2em #ff5899a0;min-width:calc(var(--s)*20)}
+#stage.ingame .combo small{display:block;letter-spacing:.105em;color:var(--aqua);font-size:.31em;margin-top:.29em;text-shadow:0 0 .32em #50e1c476;-webkit-text-stroke:.025em}
+#stage.ingame .judgment{position:absolute;top:calc(51.2% - var(--s)*17.25);width:100%;text-align:center;font:1000 calc(5.4 * var(--s))/1 var(--num);letter-spacing:.015em;filter:drop-shadow(0 2px 0 #7c2339) drop-shadow(0 0 5px #ff418d);-webkit-text-stroke:.04em #fff8e5;text-shadow:none;transition:none;paint-order:stroke fill}
+#stage.ingame .judgment.perfect{background:linear-gradient(100deg,#ff8091 30%,#ffde6b 43%,#97ffda 51%,#76c5fa 58%,#ff76bc 67%);background-clip:text;-webkit-background-clip:text;color:transparent}
+#stage.ingame #partner{width:min(47vw,24dvh);aspect-ratio:1;left:calc(var(--edge) - min(6vw,3dvh));right:auto;top:13.7%;bottom:auto;transform:none}
+#stage.ingame #performer{filter:drop-shadow(0 0 5px #ff86c078) drop-shadow(0 3px 0 #250820)}
+#stage.ingame #partner strong{display:block;top:94%;left:50%;transform:translateX(-50%) rotate(-2deg);font:900 clamp(10px,2.5 * var(--s),18px)/1.15 var(--jp);width:max-content;padding:.3em 1.1em;color:#fff0f0;letter-spacing:.03em;border:1.5px solid transparent;background:linear-gradient(#230a23,#230a23) padding-box,linear-gradient(110deg,#ff75a6,#fff4f4,#64ffd9) border-box;border-radius:50px;box-shadow:0 0 9px #ff478ca6;text-shadow:none}
+#stage.ingame #cue{top:70.3%;width:100%;left:0;display:flex;align-items:center;flex-direction:column;text-align:center;color:#fff4e6;font:1000 min(6vw,3.4dvh)/1.25 var(--jp);filter:drop-shadow(0 2px 0 #aa3058) drop-shadow(0 0 6px #ff73ac)}
+#cue svg{height:3.7dvh;overflow:visible;margin-bottom:.6dvh}
+#cue b{letter-spacing:.055em;-webkit-text-stroke:.022em #fff0ed}
+#cue small{font-size:clamp(10px,2.7 * var(--s),18px);margin-top:.5dvh;letter-spacing:.035em;color:white}
+#stage.ingame #keysMini{bottom:max(1.1%,env(safe-area-inset-bottom));left:50%;transform:translateX(-50%);width:min(86%,50dvh);display:grid;grid-template-columns:repeat(4,1fr);gap:1%;text-align:center}
+#keysMini div{font-size:clamp(9px,2.35 * var(--s),16px);line-height:1.12;color:#fff5f9;opacity:.75;white-space:nowrap}
+#keysMini canvas{height:3dvh;display:block;margin:0 auto .15em}
+#keysMini .lit{opacity:1;text-shadow:0 0 6px #ff97ba;color:var(--tint)}
+#stage.ingame .countdown.show{left:50%;top:47%;font-size:7.1dvh;transform:translateX(-50%);text-shadow:0 3px #ff4083,0 0 11px #bb2a77}
+#stage.ingame .countdown.show.ready{font-size:3.3dvh;top:49%;font-style:italic}
+#stage.ingame #leadInfo{display:none}
+#leadCtl{margin:8px auto 17px;font-size:14px}
+#leadCtl div{display:flex;gap:5px;margin-top:6px}
+#leadCtl button{flex:1;background:#3b244e;border:1px solid #9882b1;color:#fff9ff;padding:9px 2px;border-radius:12px;font-size:13px}
+#leadCtl button[aria-pressed=true]{background:#70f9df;color:#23091e;border-color:transparent}
+#leadCtl small{display:block;font-size:10px}
+@media(max-height:520px){#stage.ingame{--s:.68dvh;--top:3dvh;--edge:7vw}#stage.ingame #partner{width:36dvh;top:31%}#stage.ingame .combo{top:28%}#stage.ingame .gauge-wrap{top:20%}#stage.ingame #keysMini{width:66dvh}#stage.ingame .icon-btn{top:18%;width:32px;height:32px}#stage.ingame #cue{font-size:4.2dvh}#stage.ingame .judgment{top:40%}#stage.ingame #keysMini canvas{height:4dvh}}
+@media(max-width:360px) and (min-height:521px){#stage.ingame #partner{top:16%;width:22dvh}#stage.ingame .gauge-wrap{top:11%}#stage.ingame .judgment{font-size:5vw}}
+#stage.ingame{--unit:min(1vw,.582dvh)}
+#stage.ingame .judgment.below{top:calc(51.2% + 12 * var(--unit));font-size:calc(4.75 * var(--unit))}
+#stage.ingame .judgment{top:calc(51.2% - 17.6 * var(--unit));font-size:calc(5.45 * var(--unit))}
+#stage.ingame .countdown.show{width:max-content;top:51.2%;transform:translate(-50%,-50%);font-size:min(10vw,6dvh)}
+#stage.ingame .countdown.show.ready{font-size:min(7vw,3.3dvh)}
+#stage.ingame #partner{top:max(14.4%,calc(var(--top) + 16.7 * var(--s) + clamp(36px,8.8 * var(--s),55px)));width:min(46vw,22dvh);left:var(--edge)}
+#stage.ingame .combo{top:max(16.5%,calc(var(--top) + var(--s)*18))}
+#stage.ingame #keysMini{bottom:max(.9%,env(safe-area-inset-bottom))}
+#stage.ingame .gauge-wrap{top:calc(var(--top) + var(--s)*14.85)}
+#stage.ingame #cue svg{width:4dvh}
+#stage.ingame #cue small{font-size:clamp(10px,2.85 * var(--s),18px)}
+#stage.ingame #cue{top:70%}
+#stage.ingame.fever #bonus{background:linear-gradient(100deg,#ffe993,#ff8fbc);box-shadow:0 0 12px #ff89b4}
+@media(min-aspect-ratio:3/4){#stage.ingame #partner{width:24dvh;top:19.5%}#stage.ingame #keysMini{bottom:.65%}}
+@media(max-height:520px){#stage.ingame #partner{width:35dvh;top:30.5%}#stage.ingame .combo{top:30%}#stage.ingame #keysMini{width:68dvh;bottom:1.5%}#stage.ingame #keysMini canvas{height:3.65dvh}#stage.ingame #cue svg{display:none}#stage.ingame #cue{top:71%}#stage.ingame #cue small{font-size:2.65dvh}#stage.ingame .gauge-wrap{top:19%}}
+
+@media(max-aspect-ratio:3/4){
+ #stage.ingame #partner{width:min(42vw,20dvh);left:calc(var(--edge) - 1.7vw)}
+ #stage.ingame .countdown.show.ready{top:51.2%}
+}
+@media(min-aspect-ratio:3/4){
+ #stage.ingame #partner{width:min(19dvh,20vw);top:19%}
+}
+@media(max-height:520px){
+ #stage.ingame #partner{width:26dvh;top:28%}
+}
+#stage.ingame #partner{display:none}
+#stage.ingame .combo{left:50%;right:auto;transform:translateX(-50%);top:calc(var(--top) + var(--s)*6.8);font-size:calc(7.55 * var(--s));min-width:0}
+#stage.ingame .combo small{font-size:.325em}
+#stage.ingame #runInfo{gap:calc(1.15 * var(--s))}
+#stage.ingame #lifeBar{display:flex;gap:calc(.5 * var(--s));position:relative;padding:calc(.65 * var(--s)) calc(1.15 * var(--s));border-radius:1.5em;background:#3c102c;border:1px solid #ff95b899;align-items:center}
+#lifeBar i{display:block;color:#ff4684;--edgeColor:#ffd6e1;filter:drop-shadow(0 0 3px #ff448c77)}
+#lifeBar svg{width:clamp(10px,3.05 * var(--s),22px);display:block}
+#lifeBar .empty{color:#431836;--edgeColor:#9c708b;filter:none}
+#stage.ingame #lifeBar.danger{border-color:#ff6381;background:#620b28;box-shadow:0 0 9px #ff306d85}
+#stage.ingame .gauge-wrap{top:calc(var(--top) + var(--s)*15.4)}
+#pauseOverlay .panel{padding:clamp(12px,3dvh,23px)}
+#pauseOverlay .offset{padding:10px 0}
+#hitCtl{display:flex;align-items:center;justify-content:center;gap:10px;font-size:13px;margin:10px 0 14px}
+#hitCtl input{accent-color:#ff70ac;width:46%;cursor:pointer}
+#hitCtl output{min-width:42px;color:var(--mint);font-variant-numeric:tabular-nums}
+#pauseOverlay #rules{font-size:12px;color:#ffe0ec;margin-top:6px}
+#resultOverlay.failed .result-head{white-space:nowrap;font-size:clamp(25px,min(5.3vw,6.4vh),62px);color:#fff5f8}
+#resultOverlay.failed #award{font:900 clamp(12px,1.9vh,18px) var(--jp);color:#ff94b8}
+#stage.ingame #bonus{font-variant-numeric:tabular-nums}
+@media(max-aspect-ratio:3/4){
+ #stage.ingame .combo{top:calc(var(--top) + 6.6 * var(--s))}
+}
+@media(max-height:520px){
+ #stage.ingame .combo{top:3.5%;font-size:7dvh}
+ #stage.ingame .gauge-wrap{top:19.5%}
+}
+@media(max-width:759px){
+ #resultOverlay.failed .result-head{font-size:min(7.7vw,6.7dvh);top:18%;left:2%}
+ #resultOverlay.failed .result-comment{left:3%;max-width:65%;font-size:11px}
+}
+@media(max-height:620px){
+ #pauseOverlay .offset{padding-block:4px}
+ #pauseOverlay .offset small{line-height:1.25}
+ #pauseOverlay h2{font-size:18px}
+ #pauseOverlay .ghost-btn{min-height:36px;margin-top:8px}
+ #pauseOverlay #leadCtl{margin-bottom:5px}
+ #pauseOverlay #hitCtl{margin:5px 0 8px}
+}
 </style>
 </head>
 <body>
@@ -400,7 +607,7 @@
   <section class="stage" id="stage" aria-label="SHAPE UP! ぽっぷ☆リズム">
     <div class="stars" id="stars"></div>
     <div class="dusk" aria-hidden="true"></div><div id="sky" aria-hidden="true"></div>
-    <canvas id="field" aria-label="プレイ画面。ノーツは奥から近づいて大きくなりながら丸から変形し、形によって叩き方が変わります"></canvas>
+    <canvas id="field" aria-label="形がリングの中央に来たらタップ、長押し、横スライド、上フリック"></canvas>
 
     <div class="progress"><div class="progress-fill" id="progressFill"></div></div>
 
@@ -432,22 +639,33 @@
       <div class="combo" id="combo"></div>
     </div>
 
-REMOVED_NAME_LINE
+    <aside id="partner" aria-hidden="true">
       <div class="halo"></div><div class="platform"></div>
       <div id="action"><div id="performer"></div></div>
-REMOVED_NAME_LINE
+
     </aside>
     <div class="metrics"><div class="song-chip"><span id="songGlyph" class="art"></span><div class="songtext"><div id="chipName"></div><div id="chipTempo"></div></div></div>
      <div class="songmeta"><b id="chipDiff"></b> <span><span id="chipCount"></span> NOTES</span></div>
      <div id="liveStats"><div class="perfect">PERFECT<b id="lperfect">0</b></div><div class="great">GREAT<b id="lgreat">0</b></div><div class="good">GOOD<b id="lgood">0</b></div><div class="miss">MISS<b id="lmiss">0</b></div></div>
     </div>
     <div id="speech" hidden></div>
+<div id="brandMini">SHAPE UP!<em>★</em><span>♪ ぽっぷ☆<i>リズム</i></span></div>
+<div id="runInfo"><b id="bonus"></b><div id="lifeBar" role="meter" aria-label="ライフ" aria-valuemin="0" aria-valuemax="5" aria-valuenow="5"></div></div>
+<div id="miniTrack"></div>
+<div id="cue"><svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15 23a13 13 0 1 1 21 0M20 36V15a5 5 0 0 1 10 0v14c2-5 9-4 9 1 3-4 9-2 9 2 4-3 9-1 9 4v5q0 10-8 17H28L10 38c-4-6 1-11 6-6l4 4Z"/></svg><b id="cueMain"></b><small id="cueHelp"></small></div>
+<div id="keysMini"><div><canvas width="100" height="100" data-key="tap"></canvas>タップ</div><div><canvas width="100" height="100" data-key="hold"></canvas>長押し</div><div><canvas width="100" height="100" data-key="slide"></canvas>横スライド</div><div><canvas width="100" height="100" data-key="star"></canvas>上フリック</div></div>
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
+      <small>音より先に形が中央に着くなら＋、遅いなら−<br>中央を押すと 0 ms に戻ります</small></div>
       <form method="dialog"><button class="start-btn">決定</button></form>
     </dialog>
 <div class="overlay show" id="titleOverlay">
@@ -483,13 +701,14 @@
     <div class="disc"></div><div class="spin"></div>
     <span class="pop p1">★</span><span class="pop p2">✦</span><span class="pop p3">♪</span><span class="pop p4">✦</span>
     <div id="cover" class="sprite idle"></div>
-REMOVED_NAME_LINE
-REMOVED_NAME_LINE
+
+    <button id="showPose" aria-label="キャラクターのポーズを切り替え" title="タップでポーズをチェック"></button><b id="poseText" aria-live="polite"></b>
    </div>
-   <div class="tips"><div class="mini"><div><canvas class="mascot-canvas" width="100" height="100" data-type="tap"></canvas>タップ</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="hold"></canvas>長押し</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="slide"></canvas>移動先で</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="star"></canvas>ボーナス</div></div><div class="inputhint">枠に重なったらタップ！ <kbd>D</kbd> <kbd>F</kbd> <kbd>J</kbd> <kbd>K</kbd></div></div>
+   <div class="tips"><div class="mini"><div><canvas class="mascot-canvas" width="100" height="100" data-type="tap"></canvas>タップ</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="hold"></canvas>長押し</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="slide"></canvas>横スライド</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="star"></canvas>上フリック</div></div><div class="inputhint">白い輪のついた形が中央に着いたら、好きな場所で操作！
+</div></div>
   </div>
   <section class="picker">
-   <div class="headline"><h2>MUSIC <i>SELECT</i></h2><button id="openTiming" aria-haspopup="dialog">音ズレ調整 <b id="adjVal"></b></button></div>
+   <div class="headline"><h2>親指で <i>PLAY!</i></h2><button id="openTiming" aria-haspopup="dialog">音ズレ調整 <b id="adjVal"></b></button></div>
    <div class="albums" role="group" aria-label="曲の種類"><button id="albumV">ボーカル <b>04</b></button><button id="albumO">オリジナル <b>03</b></button></div>
    <div class="tracklist" role="group" aria-label="曲を選ぶ">
       <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div>
@@ -498,10 +717,10 @@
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
@@ -509,8 +728,11 @@
     <!-- pause -->
     <div class="overlay" id="pauseOverlay">
       <div class="panel panel-light">
-        <h2>ひとやすみ…</h2>
-        <div class="offset"><b>ノーツのタイミング調整</b><br><button id="earlier">−10</button><button id="timing" aria-label="調整をゼロに戻す">0 ms</button><button id="later">＋10</button><small>音より先に枠に着くなら＋、遅いなら−<br>中央でリセット ／ 再開後から反映</small></div>
+        <h2>ひとやすみ…</h2><p id="rules">MISSで♥−1　10コンボごとに♥＋1<br>ライフが0になると演奏終了</p>
+        <div class="offset"><b>判定タイミング調整</b><br><button id="earlier">−10</button><button id="timing" aria-label="調整をゼロに戻す">0 ms</button><button id="later">＋10</button><small>音より先に形が中央に着くなら＋、遅いなら−<br>中央でリセット ／ 再開後から反映</small></div>
+        <div id="leadCtl">ノーツの予告時間
+        <div><button data-lead="3.2">ゆったり<small>3.2 秒</small></button><button data-lead="2.5">標準<small>2.5 秒</small></button><button data-lead="1.8">速め<small>1.8 秒</small></button></div></div>
+        <label id="hitCtl">ヒット音<input id="hitVolume" type="range" min="0" max="100" step="5" value="85"><output id="hitValue">85%</output></label>
         <button class="start-btn" id="resumeBtn">▶ つづける</button>
         <button class="ghost-btn" id="restartBtn">↻ はじめから</button>
         <button class="ghost-btn" id="quitBtn">タイトルにもどる</button>
@@ -521,7 +743,7 @@
     <div class="overlay" id="resultOverlay">
       <div class="panel">
         <div id="endHero">
-           <div class="result-head">RESULT<span>★</span></div>
+           <div class="result-head"><b id="outcome">RESULT</b><span>★</span></div>
            <div class="disc"></div><div class="sprite idle" id="lastPose"></div>
            <div id="rank" class="rank">S</div>
            <div class="result-comment" id="resultComment"></div>
@@ -551,19 +773,7 @@
 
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
@@ -597,7 +807,7 @@
   { combo: 70, glyph: "★", name: "ほし" }
 ];
 
-REMOVED_NAME_LINE
+/* ---------------- Partner ---------------- */
 function skyline(){
  let s=243;const rand=()=>((s=s*16807%2147483647)/2147483647);
  const blocks=[];
@@ -620,6 +830,39 @@
  ];
  return '<svg viewBox="0 0 64 64" aria-hidden="true"><rect width="64" height="64" fill="'+inks[1]+'"/><path fill="'+inks[0]+'" d="M0 0H64V7L0 55ZM64 17L0 64H10L64 25ZM64 34L22 64H64Z"/><g fill="white"><path d="M6 8H16M11 3V13M51 48H61M56 43V53" stroke="#fff" stroke-width="2"/><circle cx="53" cy="8" r="2"/><circle cx="6" cy="43" r="1.6"/></g>'+icons[i]+'</svg>';
 }
+const lifeMax=5, lifeBar=document.getElementById('lifeBar');
+let lives=lifeMax,runSource=null,finishTimer=0;
+for(let i=0;i<lifeMax;i++){
+ const icon=document.createElement('i');
+ icon.setAttribute('aria-hidden','true');
+ icon.innerHTML='<svg viewBox="0 0 24 22"><path d="M12 20C9 17 1 12 1 7A5.8 5.8 0 0 1 12 4A5.8 5.8 0 0 1 23 7C23 12 15 17 12 20Z" fill="currentColor" stroke="var(--edgeColor)" stroke-width="1.25"/><path d="M4.2 7Q4.2 4.4 7 4.4" stroke="#fff" opacity=".72" stroke-width="1.6" fill="none" stroke-linecap="round"/></svg>';
+ lifeBar.append(icon);
+}
+function setLife(value,reset=false){
+ const prev=lives;
+ lives=Math.max(0,Math.min(lifeMax,value));
+ lifeBar.setAttribute('aria-valuenow',String(lives));
+ lifeBar.classList.toggle('danger',lives<=1);
+ [...lifeBar.children].forEach((icon,i)=>{
+  icon.classList.toggle('empty',i>=lives);
+  if(reset)icon.getAnimations?.().forEach(a=>a.cancel());
+  if(!reset&&!reducedMotion&&icon.animate&&prev!==lives&&i===Math.min(prev,lives)){
+   const gain=lives>prev;
+   icon.animate([{transform:'scale(1)'},{transform:gain?'translateY(-22%) scale(1.52)':'rotate(-18deg) scale(.6)',color:gain?'#72ffe4':'#fff'},{transform:'scale(1)'}],{duration:gain?480:305});
+  }
+ });
+}
+function stopRun(){
+ if(!runSource||!AC)return;
+ const t=AC.currentTime,{src,fade}=runSource;
+ const a=fade.gain;
+ if(a.cancelAndHoldAtTime)a.cancelAndHoldAtTime(t);
+ else {const v=a.value;a.cancelScheduledValues(t);a.setValueAtTime(v,t)}
+ a.linearRampToValueAtTime(0,t+.055);
+ try{src.stop(t+.06)}catch{}
+ runSource=null;
+}
+const poseFrames=new Map();
 let pose='idle',reactAt=-10,holdUntil=-10,feverStart=-20;
 function changePose(k){
  if(k===pose)return;
@@ -647,17 +890,61 @@
    changePose(fever?'fever':'idle');
    if($('partner').dataset.fx)$('partner').dataset.fx='';
  }
- if(reducedMotion)return;
- const dt=Math.max(0,t-reactAt);
- const v=Math.min(1,dt/.35), jump=4*v*(1-v);
- const pulse=(1-Math.cos(beat*Math.PI*2))*.5;
- const y=pose==='miss'?jump*2:pose==='perfect'?-2-jump*5:pose==='fever'?-1.6-pulse*4:pose==='great'?-jump*3:-pulse*.95;
- const x=pose==='miss'?Math.sin(v*Math.PI*5)*(1-v)*2:0;
- $('action').style.transform='translate3d('+x.toFixed(2)+'%,'+y.toFixed(2)+'%,0)';
+ // Each four-beat phrase starts with a hop, then a crossing and a landing.
+ const b=reducedMotion?0:Math.max(0,beat),phrase=Math.floor(b/4),phase=b-4*phrase;
+ const step=clamp01((phase-1.55)/1.95);
+ const flight=(1-Math.cos(step*Math.PI))*.5;
+ const side=phrase%2===0?flight:1-flight;
+ const arc=4*flight*(1-flight);
+ const sway=Math.sin(Math.PI*b)*.012;
+ 
+ // Keep yaw continuous when fever begins or ends during a crossing.
+ const yaw=540*(phrase%2===0?flight:1-flight);
+ const twirl=fever&&!reducedMotion&&feverStart>0?360*clamp01((t-feverStart)/.64):0;
+ const dt=Math.max(0,t-reactAt),v=Math.min(1,dt/.35),jump=4*v*(1-v);
+ const kick=pose==='perfect'?jump*6:pose==='great'?jump*3:pose==='miss'?-jump*2:0;
+ const pulse=(1-Math.cos(2*Math.PI*b))*.5;
+ const squash=Math.sin(Math.PI*clamp01((phase-3.5)/.43));
+ const y=-arc*10-kick-pulse*(fever?3.3:1.7);
+ const x=pose==='miss'?Math.sin(v*Math.PI*5)*(1-v)*3:0;
+ const lean=(phrase%2===0?1:-1)*arc*8+Math.sin(Math.PI*b)*1.8;
+ const span=Math.min(geo.w*.57,geo.h*.58);
+ const frame=poseFrames.get(pose);
+ if(!frame?.naturalWidth)return;
+ const g=ctx,size=Math.min(.42*geo.w,geo.h*(geo.w>geo.h?.22:.188));
+ const mid=geo.w*.5+span*(side-.5+sway);
+ const floor=geo.h*.357;
+ const turn=(yaw+twirl)*Math.PI/180;
+ const scale=Math.max(.028,Math.abs(Math.cos(turn)));
+ const shade=reducedMotion?.9:.92-arc*.44-kick*.025;
+ g.save();
+ oval(g,mid,floor,size*.2*shade,size*.024,'#ff64b238');
+ oval(g,mid,floor,size*.135*shade,size*.012,'#ffd5f04d');
+ g.translate(mid+(reducedMotion?0:size*x/100),floor+(reducedMotion?0:size*y/100));
+ g.rotate(lean*Math.PI/180);
+ g.scale((Math.cos(turn)<0?-1:1)*(1+squash*.07),1-squash*.09);
+ // Project the rotating card into the same canvas as the notes.
+ // Image strips sample a single rigid plane with depth-dependent scale.
+ const tilt=Math.sin(turn)*.115;
+ const segments=Math.abs(tilt)<.009?1:16;
+ const base=frame.naturalWidth;
+ for(let j=0;j<segments;j++){
+  const left=j/segments-.5,right=(j+1)/segments-.5;
+  const z=1/(1+tilt*(left+right));
+  const x1=size*scale*left/(1+2*left*tilt),x2=size*scale*right/(1+2*right*tilt);
+  g.drawImage(frame,base*j/segments,0,base/segments,frame.naturalHeight,x1,-size*.5*(1+z),x2-x1+.34,size*z);
+ }
+ g.restore();
+ if((pose==='perfect'||pose==='fever')&&scale>.46){
+  const glow=size*(.029+.015*pulse);
+  shine(g,mid-size*.36,floor-size*.59,glow,'#ffea87');
+  shine(g,mid+size*.35,floor-size*.8,glow*.8,'#ffbdde');
+ }
+
 }
 function preparePartner(){
  const gallery=['idle','perfect','great','good','miss','fever'];
-REMOVED_NAME_LINE
+ const label=['READY','PERFECT','GREAT','GOOD','MISS','FEVER'];
  const cover=document.getElementById('cover');
  let page=0;
  for(const kind of gallery){
@@ -665,11 +952,15 @@
   layer.className='sprite '+kind;
   layer.style.opacity=kind==='idle'?1:0;
   document.getElementById('performer').append(layer);
+  const picture=new Image();
+  const url=getComputedStyle(layer).getPropertyValue('--pic').trim();
+  picture.src=url.slice(4,-1).replace(/^['"]|['"]$/g,'');
+  poseFrames.set(kind,picture);
  }
  document.getElementById('showPose').onclick=()=>{
   page=(page+1)%gallery.length;
   cover.className='sprite '+gallery[page];
-  document.getElementById('poseLabel').textContent=label[page];
+
   document.getElementById('poseText').textContent=label[page];
   if(!reducedMotion&&cover.animate)cover.animate([{translate:'0 0'},{translate:'0 -4%'},{translate:'0 0'}],{duration:240,easing:'ease-out'});
  };
@@ -1027,7 +1318,8 @@
 function initAudio() {
   if (AC) return;
   var Ctx = window.AudioContext || window.webkitAudioContext;
-  AC = new Ctx();
+  AC = new Ctx({latencyHint:'interactive'});
+  makeHits();
   var comp = AC.createDynamicsCompressor();
   comp.threshold.value = -16; comp.ratio.value = 6;
   master = AC.createGain(); master.gain.value = muted ? 0 : 0.9;
@@ -1099,7 +1391,7 @@
    判定の時計は AudioContext.currentTime ひとつで、音源の再生開始
    （startAt）を基準にするので、ずれが出ない。一時停止は
    AudioContext ごと止めるので、再開しても音と判定が一緒に進む。 */
-let vocal=true,recordId=0,cut='full',offsetMs=0;
+let vocal=true,recordId=0,cut='short',offsetMs=0;
 let songBuffer=null,loadedKey='',want=0,previewSrc=null,loading=false,serial=Promise.resolve();
 const $=id=>document.getElementById(id);
 const rows=Array.from(document.querySelectorAll('.trackRow'));
@@ -1111,7 +1403,40 @@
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
@@ -1140,6 +1465,7 @@
   });
   ['normal','easy'].forEach(d=>$('cnt-'+d).textContent=buildChart(d).length+' ノーツ');
   $('songGlyph').innerHTML=sleeve(vocal?recordId:selected);$('chipName').textContent=s.name;
+  $('miniTrack').textContent=s.name;
   $('chipTempo').textContent='BPM '+BPM+' ／ '+clock(SONG_LEN);
   updateTimeLeft(0);
 }
@@ -1237,6 +1563,7 @@
     fade.gain.setValueAtTime(0,at);fade.gain.linearRampToValueAtTime(1,at+.14);
     fade.gain.setValueAtTime(1,at+SONG_LEN-.34);fade.gain.linearRampToValueAtTime(0,at+SONG_LEN-.008);
   }
+  runSource={src,fade};
   src.start(at,offset,SONG_LEN);
 }
 function scheduleCues(at){
@@ -1254,14 +1581,82 @@
 $('openTiming').onclick=()=>{$('timingDialog').showModal()};
 $('less').onclick=$('earlier').onclick;$('more').onclick=$('later').onclick;$('resetAdj').onclick=$('timing').onclick;
 
-function sfxHit(lane, perfect) {
-  if (!AC) return;
-  var base = [880, 1046, 1174, 1318][lane];
-  /* ぽん、と弾むポップ音 */
-  tone({ freq: base * 1.45, slideTo: base, at: AC.currentTime, dur: 0.13, gain: 0.085,
-         harmonic: 0.3, attack: 0.004, sustain: 0.3, dest: sfxGain });
-  if (perfect) tone({ freq: base * 2, at: AC.currentTime + 0.04, dur: 0.14, gain: 0.04,
-                      harmonic: 0.4, sustain: 0.3, dest: sfxGain });
+// Render short percussive samples once. All hit types share a soft transient.
+let hitVolume=85;
+try{const s=localStorage.getItem('shapeup.hitVolume');if(s!==null&&Number.isFinite(+s))hitVolume=Math.min(100,Math.max(0,+s))}catch{}
+$('hitVolume').value=hitVolume;
+$('hitValue').textContent=hitVolume+'%';
+$('hitVolume').oninput=e=>{
+ hitVolume=+e.target.value;
+ $('hitValue').textContent=hitVolume+'%';
+ try{localStorage.setItem('shapeup.hitVolume',hitVolume)}catch{}
+};
+const kit=new Map();
+function makeHits(){
+ const sr=AC.sampleRate;
+ for(const key of ['tap','press','hold','slide','star','perfect','restore','out']){
+  const buf=AC.createBuffer(1,Math.ceil(sr*(key==='out'?.57:key==='restore'?.35:.27)),sr);
+  const pcm=buf.getChannelData(0);
+  // Exponentially settling pitch and independent attack/decay.
+  function bell(start,freq,bend,fall,level,decay,attack=.0014){
+   for(let j=Math.floor(start*sr);j<pcm.length;j++){
+    const t=j/sr-start;if(t<=0)continue;
+    const phase=2*Math.PI*(freq*t+bend*fall*(1-Math.exp(-t/fall)));
+    pcm[j]+=level*Math.sin(phase)*(1-Math.exp(-t/attack))*Math.exp(-t/decay);
+   }
+  }
+  function brush(duration,gain,attack){
+   let seed=309,low=0,upper=0;
+   for(let j=0;j<duration*sr;j++){
+    const x=(seed=seed*16807%2147483647)/1073741824-1;
+    low+=(x-low)*(1-Math.exp(-6000/sr));upper+=(x-upper)*(1-Math.exp(-27000/sr));
+    const t=j/sr;
+    pcm[j]+=gain*(upper-low)*Math.min(1,t/attack)*Math.exp(-5*t/duration);
+   }
+  }
+  if(['tap','press','hold','slide','star'].includes(key)){
+   brush(.047,.235,.00085);
+   bell(0,768,1160,.0024,.146,.012,.0006);
+   bell(0,2110,430,.002,.055,.009,.0008);
+  }
+  if(key==='tap'){
+   bell(0,369,418,.0075,.215,.021);
+   bell(.001,746,530,.005,.084,.019);
+  }else if(key==='press'){
+   bell(0,233,358,.016,.227,.037);
+   bell(.003,466,414,.018,.09,.031);
+  }else if(key==='hold'){
+   bell(0,622,-240,.013,.182,.036);
+   bell(.026,932,-80,.009,.103,.033);
+  }else if(key==='slide'){
+   brush(.155,.25,.014);
+   bell(0,902,-571,.029,.16,.039);
+   bell(.024,1380,-560,.024,.055,.024);
+  }else if(key==='star'){
+   bell(0,550,360,.008,.186,.026);
+   [1109,1661,2217].forEach((f,i)=>bell(.014+i*.028,f,13,.01,.098-i*.021,.039));
+  }else if(key==='perfect'){
+   bell(.006,1710,100,.002,.06,.024);
+   bell(.008,2565,0,.005,.033,.026);
+  }else if(key==='restore'){
+   [831,1109,1661].forEach((f,i)=>bell(.055+i*.054,f,-36,.012,.095,.044));
+  }else{
+   [523,392,262].forEach((f,i)=>bell(i*.101,f,35,.017,.151,.074));
+  }
+  for(let j=0;j<pcm.length;j++)pcm[j]=Math.tanh(pcm[j])*Math.min(1,(pcm.length-1-j)/(.014*sr));
+  kit.set(key,buf);
+ }
+}
+function sfxHit(type,kind){
+ if(!AC||!hitVolume||muted)return;
+ const at=AC.currentTime;
+ const gain=AC.createGain();
+ gain.gain.value=hitVolume/100*(kind==='good'?.71:kind==='great'?.89:1);
+ gain.connect(sfxGain);
+ for(const key of kind==='perfect'?[type,'perfect']:[type]){
+  const src=track(AC.createBufferSource());src.buffer=kit.get(key);
+  src.connect(gain);src.start(at);
+ }
 }
 function sfxShapeUp() {
   if (!AC) return;
@@ -1277,7 +1672,7 @@
 /* ---------------- shape geometry (モーフィング用) ----------------
    全ての形を「頂点から時計回りに等間隔サンプルした20点」で表すと、
    点同士を補間するだけで ●→■/▲/★ の変形アニメーションになる。 */
-var SHAPE_PTS = 20;
+var SHAPE_PTS = 60;
 function resampleClosed(verts) {
   var segs = [], total = 0, i;
   for (i = 0; i < verts.length; i++) {
@@ -1368,10 +1763,10 @@
 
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
@@ -1440,8 +1835,8 @@
 
 /* ---------------- game state ---------------- */
 var state = "title"; // title | playing | paused | finished
-var difficulty = "normal";
-var approach = 2.15; // ノーツが奥から近づいてくる秒数（変形と接近を見せるため少し長め）
+var difficulty = "easy";
+
 var chart = [];
 var startAt = 0;
 var score, combo, maxCombo, counts, gauge, feverUntilBeat, lastBeat, missSpeechAt;
@@ -1451,12 +1846,6 @@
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
@@ -1466,45 +1855,17 @@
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
 
 function resetStats() {
+  clearTimeout(finishTimer);setLife(lifeMax,true);
   resetPose();
   score = 0; combo = 0; maxCombo = 0;
   counts = { perfect: 0, great: 0, good: 0, miss: 0 };
@@ -1514,8 +1875,8 @@
   chart.forEach(function (n) { shapeTotals[n.type]++; });
   shapeLevel = 0; maxShapeLevel = 0; lastSection = -1;
   rings = [];
-  lanePressAt = [-9e9, -9e9, -9e9, -9e9];
-  laneMissAt = [-9e9, -9e9, -9e9, -9e9];
+
+  stage.classList.remove("fever");
   updateHud();
   updateShapeBadge(false);
   judgmentEl.textContent = ""; comboEl.textContent = "";
@@ -1525,6 +1886,7 @@
   updateTimeLeft(0);
 }
 function updateHud() {
+  $("bonus").textContent=stage.classList.contains("fever")?"★ ×2.0":"★ ×1.0";
   for(const k of ["perfect","great","good","miss"])if($("l"+k).textContent!==String(counts[k]))$("l"+k).textContent=counts[k];
   scoreEl.textContent = String(Math.floor(score)).padStart(7, "0");
   gaugeFill.style.width = Math.max(0, Math.min(100, gauge)) + "%";
@@ -1538,15 +1900,6 @@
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
@@ -1582,8 +1935,8 @@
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
@@ -1591,10 +1944,7 @@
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
@@ -1606,7 +1956,7 @@
   say("いくよ〜…");
   stage.classList.add("ingame");
   state = "playing";
-  startAt = AC.currentTime + 4 * BEAT + 0.08;
+  startAt = AC.currentTime + Math.max(4 * BEAT + .08, lead - chart[0].time + .23);
   scheduleCues(startAt);
   playSong(startAt);
 }
@@ -1640,73 +1990,9 @@
         { duration: 175, easing: "ease-out" });
     }
   }
-  comboEl.innerHTML = combo >= 2 ? combo + " <small>COMBO</small>" : "";
-}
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
+  comboEl.innerHTML = combo >= 1 ? combo + " <small>COMBO</small>" : "";
 }
+
 var COMBO_LINES = { 10: "いいかんじ〜", 25: "その調子、その調子", 45: "すごいじゃん…！", 70: "ねむ気、とんだ" };
 
 function addScore(base) {
@@ -1715,7 +2001,7 @@
 }
 function addGauge(kind) {
   if (stage.classList.contains("fever")) return;
-  gauge += kind === "perfect" ? 1.1 : kind === "great" ? 0.75 : 0.45;  // 3分曲用にゆっくり溜まる
+  gauge += Math.max(1,115/chart.length)*(kind === "perfect" ? 1.1 : kind === "great" ? 0.75 : 0.45);
   if (gauge >= 100) {
     gauge = 100;
     feverUntilBeat = beatNowOf(songTime()) + 8;
@@ -1735,14 +2021,17 @@
   addGauge(kind);
   reactTo(kind);
   showJudgment(kind);
-  spawnRing(note.lane, kind);
-  sfxHit(note.lane, kind === "perfect");
+
+  sfxHit(note.type,kind);
+  if(combo%10===0&&lives<lifeMax){setLife(lives+1);sfxHit('restore')}
   if (COMBO_LINES[combo]) say(COMBO_LINES[combo]);
   updateShapeBadge(true);
   updateHud();
 }
 function judgeMiss(note, beatNow, label) {
-  laneMissAt[note.lane] = performance.now(); // バーだけ105ms色を変える
+  if(state!=='playing'||note.judged)return;
+  setLife(lives-1);
+  lastJudge=songTime(); // バーだけ105ms色を変える
   note.judged = true;
   note.holding = false;
   counts.miss++;
@@ -1750,143 +2039,139 @@
   if (!stage.classList.contains("fever")) gauge = Math.max(0, gauge - 4);
   reactTo("miss");
   showJudgment("miss", label || "MISS");
-  sfxMiss();
+  if(lives)sfxMiss();
   if (beatNow - missSpeechAt > 8) {
     say(note.type === "hold" ? "■は、はなさないで…" :
-        note.type === "slide" ? "▲は移動先で叩くよ" : "あ…");
+        note.type === "slide" ? "▲は左右どちらでもOK" : "あ…");
     missSpeechAt = beatNow;
   }
   updateShapeBadge(false);
   updateHud();
+  if(!lives)finishGame(true);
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
+ $('drillMsg').textContent=type?guides[type][1]:'4つとも成功！ 本番は形がリングの中央に来た瞬間に。';
+ $('drillName').textContent=type?guides[type][0]:'いいかんじ！';
+ if(type){paintIcon($('drillPic'),type);$('drillPad').textContent='ここで試す';drill.style.setProperty('--tint',jewels[type][0])}
+}
+$('practice').onclick=()=>{stopPreview();initAudio();if(AC.state==='suspended')AC.resume();step=0;updateStep();drill.showModal()};
+drill.onclose=()=>{clearTimeout(stepTimer);finger=null};
+function passStep(){
+ if(!drill.open||stepOK)return;
+ clearTimeout(stepTimer);stepOK=true;sfxHit(steps[step],'perfect');finger=null;
+ $('drillPad').textContent='★ OK!';stepTimer=setTimeout(()=>{step++;updateStep()},550);
+}
+function nextNote(){return chart.find(n=>!n.judged)}
+function gestureStart(id,x,y){
+ if(finger)return;
+ if(drill.open){
+  if(stepOK||step>=4)return;
+  const type=steps[step];finger={id,x,y,type};
+  if(type==='tap')passStep();
+  if(type==='hold'){sfxHit('press');$('drillPad').textContent='そのまま…';stepTimer=setTimeout(passStep,600)}
+  return;
+ }
+ if(state!=='playing')return;
+ const t=songTime();settle(t);if(state!=="playing")return;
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
+  sfxHit('press');reactTo('good');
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
+ if(state!=="playing"||n.judged)return;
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
   var now = songTime();
   var beatNow = beatNowOf(now);
 
-  if (now < FIRST_BEAT) {
-    var c = Math.min(4,Math.ceil((FIRST_BEAT-now) / BEAT));
-    countdownEl.textContent = c >= 1 ? String(c) : "";
+  if (now < Math.min(FIRST_BEAT,chart[0].time-.38)) {
+    var c = Math.ceil((FIRST_BEAT-now) / BEAT);
+    countdownEl.classList.toggle("ready",c>4);
+    countdownEl.textContent = c > 4 ? "READY" : String(c);
     countdownEl.classList.add("show");
   } else {
     countdownEl.classList.remove("show");
@@ -1898,14 +2183,6 @@
     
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
@@ -1913,288 +2190,367 @@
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
+  settle(now);if(state!=="playing")return;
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
+const jewels={
+ tap:['#ff4a93','#ffcede','#fa2274','#b91258'],
+ hold:['#70ffda','#e7fff6','#34d2ba','#157a85'],
+ slide:['#ffcc57','#fff5b6','#ffac27','#ca6126'],
+ star:['#ff70be','#ffd4f3','#ff429e','#b52388']
+};
+const tau=Math.PI*2;
+const glass=new Map();
+function oval(g,x,y,w,h,fill,stroke,size=1){
+ g.beginPath();g.ellipse(x,y,w,h,0,0,tau);
+ if(fill){g.fillStyle=fill;g.fill()}
+ if(stroke){g.strokeStyle=stroke;g.lineWidth=size;g.stroke()}
+}
+function shine(g,x,y,r,col){
+ g.beginPath();g.moveTo(x,y-r);
+ g.quadraticCurveTo(x+r*.09,y-r*.09,x+r*.82,y);
+ g.quadraticCurveTo(x+r*.09,y+r*.09,x,y+r);
+ g.quadraticCurveTo(x-r*.09,y+r*.09,x-r*.82,y);
+ g.quadraticCurveTo(x-r*.09,y-r*.09,x,y-r);g.fillStyle=col;g.fill();
+}
+function gem(k){
+ if(glass.has(k))return glass.get(k);
+ const pic=document.createElement('canvas');pic.width=pic.height=320;
+ const g=pic.getContext('2d'),[a,b,c,d]=jewels[k];
+ g.translate(160,154);g.lineJoin='round';
+ function silhouette(){
+  g.beginPath();
+  if(k==='tap')g.arc(0,0,100,0,tau);
+  else if(k==='hold'){if(g.roundRect)g.roundRect(-91,-91,182,182,34);else g.rect(-91,-91,182,182)}
+  else{
+   const pts=k==='slide'?[[0,-120],[112,85],[-112,85]]:Array.from({length:10},(_,i)=>{const q=tau*i/10-Math.PI/2,r=i%2?64:119;return [r*Math.cos(q),r*Math.sin(q)]});
+   const f=k==='slide'?.122:.24;
+   pts.forEach(([x,y],i)=>{
+    const p=pts[(i+pts.length-1)%pts.length],n=pts[(i+1)%pts.length];
+    const v=x*(1-f)+p[0]*f,w=y*(1-f)+p[1]*f;
+    if(i)g.lineTo(v,w);else g.moveTo(v,w);
+    g.quadraticCurveTo(x,y,x*(1-f)+n[0]*f,y*(1-f)+n[1]*f);
+   });g.closePath();
+  }
+ }
+ g.save();g.translate(0,10);silhouette();g.fillStyle=d;g.shadowColor=a;g.shadowBlur=36;g.fill();g.fill();g.restore();
+ silhouette();
+ const fill=g.createLinearGradient(-62,-95,58,112);
+ for(const [s,col] of [[0,b],[.22,a],[.64,c],[.89,a],[1,b]])fill.addColorStop(s,col);
+ g.fillStyle=fill;g.fill();g.lineWidth=5;g.strokeStyle=b;g.stroke();
+ g.save();g.clip();
+ const gloss=g.createRadialGradient(-28,-58,0,0,0,111);
+ gloss.addColorStop(0,'#ffffff49');gloss.addColorStop(.57,'#ffffff03');gloss.addColorStop(.84,d+'39');gloss.addColorStop(1,'#ffffff98');
+ g.fillStyle=gloss;g.fillRect(-130,-130,260,260);
+ g.save();g.translate(k==='slide'?-12:k==='star'?-11:-60,k==='slide'?-54:k==='star'?-62:-53);g.rotate(-.82);
+ oval(g,0,0,k==='tap'?19:14,7,'#ffffffcc');oval(g,22,-1,4,4,'#fff9');g.restore();
+ g.translate(0,4);g.scale(.89,.87);silhouette();
+ const rim=g.createLinearGradient(0,-100,0,100);
+ rim.addColorStop(0,'#ffffffb0');rim.addColorStop(.33,'#ffffff00');rim.addColorStop(.69,'#ffffff00');rim.addColorStop(1,'#ffffffe0');
+ g.strokeStyle=rim;g.lineWidth=6;g.stroke();g.restore();
+ glass.set(k,pic);return pic;
+}
+function jelly(g,k,x,y,r,angle=0){
+ g.save();g.translate(x,y);g.rotate(angle);g.drawImage(gem(k),-1.6*r,-1.54*r,r*3.2,r*3.2);g.restore();
+}
+function skyLayer(w,h,dpr){
+ const bg=document.createElement('canvas');bg.width=Math.round(w*dpr);bg.height=canvas.height;
+ const g=bg.getContext('2d');g.scale(bg.width/w,bg.height/h);
+ const mid=w/2,half=Math.min(mid,h*.44);
+ let seed=703;const rand=()=>((seed=seed*16807%2147483647)/2147483647);
+ const colors=['#ff519f','#62ffdc','#ffcb5d','#ffcde6'];
+ const grad=(x,y,X,Y,stops)=>{
+  const a=g.createLinearGradient(x,y,X,Y);stops.forEach((c,i)=>a.addColorStop(i/(stops.length-1),c));return a;
  };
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
-  }
- }
- for(let i=0;i<=4;i++){
-  const outer=i===0||i===4;
-  if(outer){ctx.shadowColor=fever?C_GOLD:C_PINK;ctx.shadowBlur=10}
-  line(x(i,0),y,x(i,edge),h,outer?(fever?'#ffcf71':'#c78dff'):'#eedbff45',outer?2.6:1.4);
-  ctx.shadowBlur=0;
-  if(outer){
-   const j=i===0?-.085:4.085;
-   line(x(j,0),y,x(j,edge),h,fever?'#ffe57c99':'#ff65c993',1.6);
-  }
- }
- for(let j=0;j<5;j++){
-  const t=depthT((j+(reducedMotion?0:beatNow-Math.floor(beatNow)))/5);
-  line(x(0,t),Y(t),x(4,t),Y(t),'#ebdeff20',1+t);
- }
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
+ g.fillStyle=grad(0,0,0,h,['#170514','#0c0616','#19091d','#10091e','#180820']);g.fillRect(0,0,w,h);
+ g.save();g.translate(mid,0);g.scale(half/288,h/1024);
+ g.beginPath();g.rect(-288,0,576,1024);g.clip();
+ function blob(path,paint,edge,width){
+  const p=new Path2D(path);g.fillStyle=paint;g.fill(p);
+  if(edge){g.strokeStyle=edge;g.lineWidth=width;g.stroke(p)}
+ }
+ for(let s of [-1,1]){
+  g.save();g.scale(s,1);
+  g.translate(0,s===1?28:0);
+  blob('M295 191 Q278 221 216 213 C156 201 176 238 223 244 C290 258 168 325 293 370Z',grad(210,194,280,370,['#792041','#cc2958','#ff5682']));
+  blob('M292 574 C215 594 269 649 195 663 Q104 677 131 805 L292 872Z',grad(208,605,225,756,['#75dcc9','#37acaa','#fe83aa']));
+  blob('M292 605 Q255 617 254 660 T152 730 L293 827Z',grad(211,610,268,772,s===1?['#ffc765','#ff9c71']:['#ff467a','#d82765']));
+  blob('M291 689 Q251 671 181 755 L291 876Z',grad(243,687,218,781,['#ffcb7d','#eb6362']));
+  g.restore();
+ }
+ for(let i=0;i<340;i++){
+  const x=rand()*576-288,y=rand()*1010;
+  if(Math.abs(x)<87&&y<645)continue;
+  g.globalAlpha=.14+rand()*.55;
+  const c=colors[i%4];
+  if(i%14===0)shine(g,x,y,2+rand()*6,c);
+  else oval(g,x,y,rand()*1.65+.2,rand()*1.65+.2,c);
+ }
+ g.globalAlpha=1;
+ for(const [x,y,size,mark,col] of [[-222,403,19,'○',0],[-249,534,28,'□',1],[-122,173,22,'♪',0],[190,384,27,'△',2],[227,543,36,'☆',0],[153,220,22,'♫',0],[112,148,21,'♪',1],[-163,278,24,'♫',1],[-134,130,16,'♪',1],[-208,315,25,'✦',2],[178,310,14,'✦',3],[257,600,13,'✦',2]]){
+  g.save();g.translate(x,y);g.rotate((rand()-.5)*.81);g.globalAlpha=.78;g.fillStyle=colors[col];g.font='900 '+size+'px sans-serif';g.shadowBlur=9;g.shadowColor=colors[col];g.fillText(mark,0,0);g.restore();
+ }
+ for(let i=0;i<6;i++)oval(g,0,340,55+i*21,20+i*10,null,'#ffc2ef11',1.6);
+ for(const [x,y,r] of [[-227,612,9],[168,657,15],[206,642,7],[-146,671,12],[230,300,6],[80,144,5],[-269,936,16],[244,952,15]]){
+  const b=g.createRadialGradient(x,y,0,x,y,r);b.addColorStop(0,'#ef569a09');b.addColorStop(.7,'#ee63992c');b.addColorStop(1,'#ffa2ce91');
+  oval(g,x,y,r,r,b);oval(g,x-r*.36,y-r*.55,r*.23,r*.13,'#fff5f2ce');
+ }
+ const pad='M-320 828 C-273 670 -174 686 -55 703 S202 624 301 795 C351 940 186 967 72 944 S-205 1026 -320 845Z';
+ g.shadowBlur=18;g.shadowColor='#ff4796';
+ const border=grad(-233,733,165,966,['#ff5988','#ff467d','#ff6cb3','#58fce0']);
+ blob(pad,grad(-40,683,104,948,['#ed346e','#871853','#5f1754','#30194f','#361842']),border,10);
+ g.shadowBlur=0;blob(pad,'#1c15322a','#ffe2e6',1.8);
+ blob('M-285 766 Q-242 706 -192 708 T30 715 Q-134 734 -154 720 Q-198 714 -285 785Z','#ff95a51f');
+ for(let i=0;i<78;i++){
+  const x=rand()*550-275,y=rand()*178+740;if(Math.abs(x)<94&&y<837)continue;
+  if(i%9===0)shine(g,x,y,rand()*6+1,'#fff1d7bb');else oval(g,x,y,1,1,colors[i%4]+'66');
  }
+ for(const [x,y] of [[-200,895],[130,875],[-75,823],[191,775]]){
+  g.strokeStyle=grad(x,y,x+57,y-63,['#fffffc00','#ff94c088','#fb6ac900']);g.lineWidth=1.8;
+  g.beginPath();g.moveTo(x,y);g.lineTo(x+57,y-63);g.stroke();shine(g,x+29,y-32,4,'#ffdeec');
+ }
+ for(const i of [0,1,2,3])oval(g,0,866,51+i*38,19+i*12,null,'#ffb2ea44',1.2);
+ g.restore();
+ return bg;
+}
+function hoopLayer(){
+ const img=document.createElement('canvas');img.width=img.height=720;
+ const g=img.getContext('2d');g.translate(360,360);
+ const hue=g.createLinearGradient(-260,-80,232,123);
+ ['#ff497f','#ff8fa4','#ff469f','#fcb4c9','#93ffdc','#51dabf'].forEach((c,i)=>hue.addColorStop(i/5,c));
+ for(let i=0;i<4;i++)oval(g,0,0,292+i*19,245+i*15,null,'#ffcbf015',2);
+ g.shadowColor='#ff488c';g.shadowBlur=42;
+ oval(g,0,0,260,218,'#180b2080',hue,32);
+ g.shadowBlur=24;oval(g,0,0,260,218,null,hue,27);
+ g.shadowColor='#fff4d8';g.shadowBlur=10;oval(g,0,0,260,218,null,'#fffdf2',15);
+ g.shadowBlur=0;oval(g,0,0,281,237,null,'#ffe0e3cc',2);
+ g.setLineDash([2,8]);oval(g,0,0,288,244,null,'#fca2d482',2);g.setLineDash([]);
+ for(const [x,y,r,k] of [[-280,8,16,'slide'],[278,-16,20,'hold'],[-177,196,9,'star'],[219,152,14,'star']]){
+  g.shadowColor=jewels[k][0];g.shadowBlur=14;shine(g,x,y,r*1.42,jewels[k][0]);shine(g,x,y,r*.83,'#fffde3');
+ }
+ return img;
 }
-
-function hexA(hex, alpha) {
-  var r = parseInt(hex.slice(1, 3), 16), g = parseInt(hex.slice(3, 5), 16), b = parseInt(hex.slice(5, 7), 16);
-  return "rgba(" + r + "," + g + "," + b + "," + alpha + ")";
+let lead=2.5,skyCache=null,hoop=null;
+const speedBtns=[...document.querySelectorAll('[data-lead]')];
+function selectLead(t){
+ lead=speedBtns.some(b=>+b.dataset.lead===t)?t:2.5;
+ for(const b of speedBtns)b.setAttribute('aria-pressed',String(+b.dataset.lead===lead));
+}
+try{selectLead(Number(localStorage.getItem('shapeup.lead')))}catch{selectLead(2.5)}
+for(const b of speedBtns)b.onclick=()=>{selectLead(+b.dataset.lead);try{localStorage.setItem('shapeup.lead',String(lead))}catch{}};
+function paintIcon(c,k){
+ const g=c.getContext('2d');
+ g.clearRect(0,0,c.width,c.height);
+ jelly(g,k,c.width/2,c.height*.49,c.width*.399,k==='hold'?.12:0);
+}
+const legend=[...document.querySelectorAll('#keysMini canvas')];
+for(const icon of legend)paintIcon(icon,icon.dataset.key);
+// Signed entry positions: top, high sides, horizontal sides and low sides.
+// Phrase patterns are mirrored to trade sides without randomising retries.
+const phrases=[
+ [0,-1,2,-3,1,-2,3,0],
+ [1,-3,2,-1,3,-2,0,2],
+ [-3,1,-2,3,0,-1,2,-3],
+ [1,-2,3,-1,2,-3,0,3]
+];
+function orbitEntry(i){
+ const phrase=Math.floor(i/8);
+ return phrases[phrase%phrases.length][i%8]*(phrase%8>=4?-1:1);
+}
+function orbitPoint(i,delta,w,h,r){
+ const side=orbitEntry(i),s=Math.sign(side);
+ const p=clamp01(delta/lead);
+ const width=Math.min(w*.447,h*.384), level=Math.abs(side);
+ const dx=width*s;
+ const dy=level===0?-.353*h:level===1?-(s<0?.103:.178)*h:level===2?-.004*h:.129*h;
+ const length=Math.hypot(dx,dy);
+ // Equal extra travel in the last beat separates tightly spaced hits.
+ const settle=1-(1-clamp01(delta/.72))**2;
+ const d=length*p + r*.66*settle*(1-p);
+ const bend=reducedMotion?0:Math.sin(p*Math.PI)*(.061+.013*(i%4))*(i%3===0?-1:1);
+ const angle=Math.atan2(dy,dx)+bend;
+ return {x:w/2+Math.cos(angle)*d,y:h*.512+Math.sin(angle)*d};
+}
+function trail(g,i,k,delta,w,h,r,front){
+ if(reducedMotion||delta<=0)return;
+ const at=t=>orbitPoint(i,Math.min(lead,delta+t),w,h,r);
+ const end=at(.53),start=at(0);
+ const glow=g.createLinearGradient(start.x,start.y,end.x,end.y);
+ glow.addColorStop(0,jewels[k][0]+'cc');glow.addColorStop(.6,jewels[k][0]+'44');glow.addColorStop(1,jewels[k][0]+'00');
+ g.save();g.globalAlpha*=front?1:.69;g.lineCap='round';g.strokeStyle=glow;
+ for(const width of [.14,.04]){
+  g.lineWidth=r*width;
+  g.beginPath();g.moveTo(start.x,start.y);
+  for(let j=1;j<=8;j++){const a=at(j*.53/8);g.lineTo(a.x,a.y)}
+  g.stroke();
+ }
+ for(let j=1;j<=3;j++){
+  const t=.25+j*.083;
+  if(delta+t>=lead)continue;
+  const b=at(t);
+  shine(g,b.x+r*(j%2?.066:-.058),b.y+r*(j%2?-.048:.05),r*(.051-.007*j),j===2?'#fff7e6':jewels[k][0]);
+ }
+ g.restore();
 }
-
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
+function drawPulse(now,beat){
+ const {w,h}=geo,cx=w/2,cy=h*.512,g=ctx;
+ if(!w||!h)return;
+ if(!skyCache||skyCache.width!==canvas.width||skyCache.height!==canvas.height)
+   skyCache=skyLayer(w,h,canvas.width/w);
+ hoop=hoop||hoopLayer();
+ g.save();g.drawImage(skyCache,0,0,w,h);dance(now,beat);
+ const r=Math.min(w*.275,h*.16),r0=r*360/260;
+ const n=nextNote(),k=n?.type||'tap',held=n?.holding,c=jewels[k][0];
+ const pulse=reducedMotion?0:Math.pow((Math.cos(tau*beat)+1)*.5,4);
+ const dt=n?n.time-now:99;
+ const stateKey=!n?'done':held?'held':k;
+ if(lastHint!==stateKey){
+  lastHint=stateKey;
+  stage.style.setProperty('--tint',c);
+  $('cueMain').textContent=!n?'FINISH!':held?'そのまま！':guides[k][0]+'！';
+  const hint=k==='slide'?'左でも右でもOK':k==='star'?'中央に来たら上へシュッ':k==='tap'?'白い輪のついた丸が中央に来たら':'中央に来たら押し続けよう';
+  const after=held&&chart[chart.indexOf(n)+1];
+  $('cueHelp').textContent=!n?'おつかれさま！':held?'輪が満ちたら離す'+(after?'　次は'+guides[after.type][0]:''):hint+(matchMedia('(pointer:coarse)').matches?'':'  ・  '+hints[k]);
+  for(const v of legend)v.parentNode.classList.toggle('lit',!!n&&k===v.dataset.key);
+ }
+ g.save();g.globalAlpha=.97+pulse*.03;
+ g.drawImage(hoop,cx-r0,cy-r0,2*r0,2*r0);g.restore();
+ const accent=1-clamp01(dt/.52);
+ if(n){
+  g.save();
+  oval(g,cx,cy,r*.341,r*.341,c+'1a','#ffe3f3a1',r*.013);
+  g.setLineDash([r*.04,r*.055]);
+  oval(g,cx,cy,r*.38,r*.38,null,'#ffc3e578',r*.014);
+  g.restore();
+  shine(g,cx,cy,r*(.055+.025*pulse),'#ffbfdbe6');
+  if(!held&&dt<.6){
+   const a=r*(.34+.29*(1-accent));
+   oval(g,cx,cy,a,a,null,hexA('#fffada',.86*accent),r*.028);
   }
+ }
+ feedback=feedback.filter(f=>now-f.t<.36);
+ for(const f of feedback){
+  const u=clamp01((now-f.t)/.36),col=jewels[f.type][0],m=1-(1-u)**2;
+  g.save();g.globalAlpha=(1-u)*(1-u);
+  const ring=r*(1+(reducedMotion?0:.28*m));
+  oval(g,cx,cy,ring,.84*ring,null,col,r*.05*(1-u));
+  jelly(g,f.type,cx+(f.type==='slide'?f.dx*r*m:0),cy-(f.type==='star'?m*r:0),r*.31*(1-.78*m),u*(f.dx||1));
+  if(!reducedMotion)for(let i=0;i<16;i++){
+   const a=tau*i/16+.04,rr=r*(.28+m*(.42+.35*(i%2)));
+   shine(g,cx+Math.cos(a)*rr,cy+.8*Math.sin(a)*rr,r*(i%3?.052:.105),[col,'#fffcec','#ffdd8a','#9bffdf'][i%4]);
+  }
+  g.restore();
+ }
+ const first=n?chart.indexOf(n):chart.length;
+ let last=first;
+ while(last<chart.length&&chart[last].time-now<=lead)last++;
+ for(let i=last-1;i>=first;i--){
+  const v=chart[i];if(v.judged)continue;
+  const delta=v.time-now,u=clamp01(1-delta/lead);
+  const {x,y}=orbitPoint(i,delta,w,h,r);
+  const gap=Math.min(chart[i+1]?.time-v.endTime||10,v.time-chart[i-1]?.endTime||10);
+  const size=.22+.09*clamp01((gap-.24)/.39);
+  const radius=r*(.099+(size-.099)*u*u)*(v.holding?.91:1);
+  const spin=reducedMotion?0:v.type==='hold'?.19*(1-u)+.09:v.type==='star'?.14*Math.sin(5*u):0;
+  const front=i===first||held&&i===first+1;
+  g.save();
+  g.globalAlpha=clamp01(u/.08)*(front?1:Math.max(.53,.87-(i-first)*.057));
+  trail(g,i,v.type,delta,w,h,r,front);
+  // Keep the silhouette distinct where its path crosses the bright hoop.
+  oval(g,x,y,radius*1.07,radius*1.07,'#230922b3');
+  if(front&&!v.holding&&delta>.08){
+   g.save();g.globalAlpha*=clamp01((delta-.08)/.13);
+   oval(g,x,y,radius*1.18,radius*1.18,null,'#fff6eddb',Math.max(1.3,r*.016));
+   shine(g,x+radius*.82,y-radius*.84,radius*.305,'#fff8dd');
+   g.restore();
+  }
+  jelly(g,v.type,x,y,radius,spin);
+  g.restore();
+ }
+ if(held){
+  const amount=clamp01((now-n.time)/Math.max(.01,n.endTime-n.time));
+  g.save();g.lineCap='round';g.beginPath();g.arc(cx,cy,r*.45,-tau/4,tau*(amount-.25));
+  g.lineWidth=.058*r;g.strokeStyle='#ffec94';g.shadowColor='#ffbb52';g.shadowBlur=10;g.stroke();g.restore();
+ }
+ if(n&&(k==='slide'||k==='star')&&dt<.72){
+  g.save();g.translate(cx,h*.846);g.lineWidth=r*.039;g.strokeStyle=c;g.lineJoin='round';g.lineCap='round';
+  g.globalAlpha=clamp01((.72-dt)*4);
+  for(const dir of (k==='slide'?[0,Math.PI]:[-Math.PI/2])){
+   g.save();if(k==="star")g.translate(r*.53,r*.092);g.rotate(dir);
+   for(const q of (k==='star'?[.21,.31]:[.64,.76])){
+    g.beginPath();g.moveTo((q-.07)*r,-r*.09);g.lineTo(r*q,0);g.lineTo((q-.07)*r,r*.09);g.stroke();
+   }
+   g.restore();
+  }
+  g.restore();
+ }
+ const padY=h*.846;
+ g.save();g.shadowColor=c;g.shadowBlur=13;
+ const pr=r*(finger?.19:.23+.035*pulse);
+ oval(g,cx,padY,pr,pr*.56,c+'b0','#fff1d9e3',1.4);
+ oval(g,cx,padY,pr*1.34,pr*.8,null,c,1.6);
+ for(let i of [-1,1])shine(g,cx+i*r*.51,padY+i*3,r*(.07+pulse*.04),i===1?'#92ffe2':'#ffdbd6');
+ g.restore();
+ ripples=ripples.filter(p=>now-p.t<.32);
+ for(const p of ripples){
+  const u=clamp01((now-p.t)/.32),rr=r*(.26+(reducedMotion?0:u*.52));
+  oval(g,cx,padY,rr,rr*.46,null,hexA('#fff3fb',.93*(1-u)),r*.027);
+  oval(g,p.x,p.y,rr*.57,rr*.57,null,hexA('#ffecff',.68*(1-u)),2.3);
+ }
+ g.restore();
+ // Leave the vertical approach clear when a note comes from the top.
+ const incoming=first+(held?1:0);
+ const below=chart[incoming]&&Math.abs(orbitEntry(incoming))<=1;
+ judgmentEl.classList.toggle('below',!!below);
+ judgmentEl.style.opacity=String(clamp01((.35-(now-lastJudge))/.085));
 }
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
+function hexA(hex, alpha) {
+  var r = parseInt(hex.slice(1, 3), 16), g = parseInt(hex.slice(3, 5), 16), b = parseInt(hex.slice(5, 7), 16);
+  return "rgba(" + r + "," + g + "," + b + "," + alpha + ")";
 }
 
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
+ ctx.clearRect(0,0,geo.w,geo.h);drawPulse(t,beat);
 }
 requestAnimationFrame(frame);
 
 /* ---------------- finish / pause / title ---------------- */
-function finishGame() {
-  state = "finished";
+function finishGame(failed=false) {
+  if(state!=="playing")return;
+  state="finished";finger=null;
+  if(failed){stopRun();sfxHit('out')}
+  const result=$('resultOverlay');
+  result.classList.toggle('failed',failed);
+  $('outcome').textContent=failed?'GAME OVER':'RESULT';
+  $('rank').hidden=failed;
+  const played=counts.perfect+counts.great+counts.good+counts.miss;
+  const reachedCounts={tap:0,hold:0,slide:0,star:0};
+  if(failed)for(const v of chart)if(v.judged)reachedCounts[v.type]++;
   countdownEl.classList.remove("show");
   bannerEl.classList.remove("show");
   stage.classList.remove("fever");
-  var total = chart.length || 1;
+  var total = (failed?played:chart.length) || 1;
   var acc = (counts.perfect + counts.great * 0.7 + counts.good * 0.4) / total * 100;
   var rank = acc >= 95 ? "S" : acc >= 85 ? "A" : acc >= 70 ? "B" : "C";
-  $("lastPose").className="sprite "+(counts.miss===0?"fever":rank==="S"?"perfect":rank==="A"?"great":"good");
-  $("award").textContent=counts.perfect===total?"ALL PERFECT!":counts.miss===0?"FULL COMBO!":"";
+  $("lastPose").className="sprite "+(failed?"miss":counts.miss===0?"fever":rank==="S"?"perfect":rank==="A"?"great":"good");
+  $("award").textContent=failed?"ライフ 0　・　"+played+" / "+chart.length+" ノーツ":counts.perfect===total?"ALL PERFECT!":counts.miss===0?"FULL COMBO!":"";
   var rankEl = document.getElementById("rank");
-  rankEl.textContent = rank;
+  rankEl.textContent = failed?"":rank;
   rankEl.className = "rank " + rank.toLowerCase();
   document.getElementById("resultScore").textContent = String(Math.floor(score)).padStart(7, "0");
   document.getElementById("resultComment").textContent =
-REMOVED_NAME_LINE
+    failed ? "あと一回、いっしょにやろ？" :
+    rank === "S" ? "びっくりして目が覚めた…！" :
     rank === "A" ? "形の読み分け、ばっちりだったよ〜" :
-    rank === "B" ? "いい感じ。▲の移動先、見えてきた？" :
+    rank === "B" ? "いい感じ。横スライド、慣れてきた？" :
                    "おつかれさま…プリン食べよ";
   var reached = SHAPE_LEVELS[maxShapeLevel];
   document.getElementById("resultShape").innerHTML =
@@ -2211,18 +2567,20 @@
       return '<div class="cell"><canvas class="result-mascot" data-type="' + type +
         '" width="128" height="128" role="img" aria-label="' + TYPE_GLYPH[type] + TYPE_MASCOT[type] + '"></canvas>' +
         '<div class="name">' + TYPE_MASCOT[type] + '</div>' +
-        '<div class="count">' + shapeHits[type] + " / " + shapeTotals[type] + "</div></div>";
+        '<div class="count">' + shapeHits[type] + " / " + (failed?reachedCounts[type]:shapeTotals[type]) + "</div></div>";
     }).join("");
   Array.prototype.forEach.call(document.querySelectorAll(".result-mascot"), function (c) {
-    drawMascotCanvas(c, c.getAttribute("data-type"), true);
+    paintIcon(c,c.dataset.type);
   });
   say(rank === "S" || rank === "A" ? "やったね〜♪" : "おつかれさま〜");
-  setTimeout(function () {
-    if (state === "finished"){stage.classList.remove("ingame");document.getElementById("resultOverlay").classList.add("show");}
+  finishTimer=setTimeout(function () {
+    if (state === "finished"){stage.classList.remove("ingame");result.classList.add("show");result.scrollTop=0;}
   }, 500);
 }
 function pauseGame() {
   if (state !== "playing" || !AC) return;
+  if(finger?.n&&!finger.n.judged)finger.n.suspended=true;
+  finger=null;
   state = "paused";
   AC.suspend();
   document.getElementById("pauseOverlay").classList.add("show");
@@ -2231,6 +2589,18 @@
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
@@ -2280,10 +2650,10 @@
 });
 
 Array.prototype.forEach.call(document.querySelectorAll(".mascot-canvas"), function (c) {
-  drawMascotCanvas(c, c.getAttribute("data-type"), false);
+  paintIcon(c,c.dataset.type);
 });
 Array.prototype.forEach.call(document.querySelectorAll(".result-mascot"), function (c) {
-  drawMascotCanvas(c, c.getAttribute("data-type"), true);
+  paintIcon(c,c.dataset.type);
 });
 updatePicker();
 resetStats();
```

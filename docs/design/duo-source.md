# Duo 版を一時ディレクトリに組み立てる

[操作・確認結果](duo.md)

元のファイルは [7f9288f](https://github.com/yuki-0312/shape-up-pop-rhythm/commit/7f9288fec4f6f500578504e9854d9bf070836f7c) の index.html。添付試作版の変更と2人目のキャラ、共演演出を含む。既存の音源はそのまま使い、追加PNGを埋め込む。Python 3 と Git が必要。リポジトリのルートで実行すると現在の作業ツリーを変えずに試せる。

削除する旧名が差分に残らないよう、指定コミットの該当行だけ一時コピーで置き換えてから差分を適用する。

```bash
set -eu
work=$(mktemp -d)
assets="$PWD/assets/design"
git show 7f9288fec4f6f500578504e9854d9bf070836f7c:index.html | sed '435s/.*/REMOVED_NAME_LINE/;438s/.*/REMOVED_NAME_LINE/;486s/.*/REMOVED_NAME_LINE/;487s/.*/REMOVED_NAME_LINE/;600s/.*/REMOVED_NAME_LINE/;660s/.*/REMOVED_NAME_LINE/;2195s/.*/REMOVED_NAME_LINE/' > "$work/index.html"
sed -n '/^```diff$/,/^```$/p' docs/design/duo-source.md | sed '1d;$d' > "$work/duo.diff"
(
 cd "$work"
 git apply --check duo.diff
 git apply --whitespace=nowarn duo.diff
 python3 - "$assets" <<'PYTHON'
from pathlib import Path
import base64, sys
s = Path('index.html').read_text(encoding='utf-8')
for key in ('day-idle','day-perfect','day-great','day-good','day-miss','day-fever','duo-highfive'):
    marker = '@@' + key + '@@'
    assert s.count(marker) == 1
    data = (Path(sys.argv[1]) / (key + '.png')).read_bytes()
    s = s.replace(marker, base64.b64encode(data).decode('ascii'))
Path('ShapeUp-Duo.html').write_bytes(s.encode('utf-8'))
PYTHON
 sha256sum ShapeUp-Duo.html
)
printf '%s\n' "$work/ShapeUp-Duo.html"
```

照合用 SHA-256 は `0678d4b191a2b69484f3e9cf1f38ca9a06fd56b7fe1cf6943c4ec9a464b554ee`。

```diff
--- a/index.html
+++ b/index.html
@@ -7,3 +7,3 @@
 <link rel="icon" href="data:," />
-<title>SHAPE UP! ぽっぷ☆リズム</title>
+<title>SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Duo</title>
 
@@ -176,3 +176,3 @@
 .result-head{position:absolute;top:0;transform:rotate(-6deg);font-size:clamp(36px,min(7vw,9vh),85px);text-shadow:0 5px 0 var(--pink);z-index:2}
-.result-head span,#award{color:var(--gold)}
+.result-head>span,#award{color:var(--gold)}
 #endHero .disc{inset:14% 6% auto;aspect-ratio:1}
@@ -395,2 +395,562 @@
 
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
+.headline .langSwitch,.langSwitch{display:inline-flex;align-items:center;justify-content:center;padding:3px;background:#170e2e;border:1px solid #987ebb88;border-radius:30px;gap:1px;vertical-align:middle}
+.langSwitch button,.soundKey{font:900 clamp(11px,1.6vh,14px)/1 var(--num);min-height:30px;border-radius:22px;color:#ecdcff;white-space:nowrap}
+.langSwitch button{min-width:43px;padding:0 10px}
+.langSwitch [aria-pressed=true]{background:#72f7de;color:#23102e;box-shadow:0 0 10px #5deed755}
+.soundKey{background:#36173f;color:#ffafd6;border:1px solid #ff6baa99;padding:0 12px;min-height:36px;min-width:76px}
+.soundKey[aria-pressed=true]{background:#ff72ad;color:#230c2d;border-color:#ffc8df}
+.headline #openTiming{margin-left:auto;min-height:36px}
+.menuTools{display:flex;align-items:center;justify-content:center;gap:10px}
+#pauseOverlay .menuTools{margin-bottom:9px;justify-content:space-between}
+#pauseOverlay .menuTools h2{font-size:clamp(17px,3.2vh,24px)}
+#resultOverlay .menuTools{margin:0 auto 3px}
+html[lang=en] .kana{letter-spacing:.04em;font-family:var(--num);font-weight:1000}
+html[lang=en] #brandMini span{letter-spacing:0;font-size:.7em}
+html[lang=en] .trackname{letter-spacing:-.015em;font-size:clamp(13px,min(2.2vh,3.8vw),20px)}
+html[lang=en] #cue b{text-transform:uppercase}
+html[lang=en] #cue small{letter-spacing:0}
+html[lang=en] #resultRecord{font-size:clamp(11px,1.6vh,16px)}
+html[lang=en] #drillMsg{line-height:1.4}
+html[lang=en] .prefs button{font-size:clamp(11px,1.8vh,16px)}
+html[lang=en] .offset small{font-size:11px}
+html[lang=en] #leadCtl button{font-size:12px}
+@media(max-height:735px),(max-width:355px){
+ .langSwitch button,.soundKey{font-size:11px;min-height:26px;padding-inline:7px;min-width:38px}
+ .headline #openTiming{min-height:31px;padding-inline:7px}
+ .soundKey{min-height:31px;min-width:63px}
+ html[lang=en] .trackname{font-size:clamp(11px,3.5vw,14px)}
+ #resultOverlay .menuTools{margin-bottom:0}
+}
+@media(max-width:360px){
+ html[lang=en] .trackname{white-space:normal;line-height:1.1;font-size:12px}
+ html[lang=en] .trackinfo{font-size:8px}
+ html[lang=en] #cue small{font-size:10px}
+}
+@media(max-height:520px){
+ .menuTools .langSwitch button,.menuTools .soundKey{min-height:25px}
+ html[lang=en] .trackname{font-size:12px}
+}
+#cue canvas{height:4.8dvh;width:4.8dvh;filter:drop-shadow(0 1px 3px #370925)}
+#stage.ingame #cue{top:69.4%}
+#stage.ingame #cue small{margin-top:.18dvh}
+#stage.ingame #keysMini canvas{height:3.75dvh}
+#keysMini div:not(.lit){opacity:.72}
+@media(min-height:690px) and (max-aspect-ratio:3/4){.mini canvas{width:31px}}
+@media(max-height:520px){#stage.ingame #cue canvas{display:none}#stage.ingame #cue{top:69%}}
+.listening:after{animation:listen var(--playtime) linear infinite;animation-delay:var(--seek,0s);pointer-events:none}
+.listening .listen{display:flex;align-items:center;justify-content:center;gap:2px}
+.listening .listen i{width:3px;height:48%;border-radius:3px;background:currentColor;transform-origin:center;animation:meter .59s ease-in-out infinite alternate}
+.listening .listen i:nth-child(2){animation-delay:-.55s}
+.listening .listen i:nth-child(3){animation-delay:-.17s}
+.listening .listen i:nth-child(4){animation-delay:-.34s}
+@keyframes meter{from{transform:scaleY(.33)}to{transform:scaleY(1)}}
+@media(prefers-reduced-motion:reduce){.listening .listen i,.listening:after{animation:none}.listening .listen i:nth-child(odd){height:27%}}
+/* A vinyl record springs out, then the candy stripes peel away. */
+#sceneFx{position:absolute;inset:0;z-index:100;overflow:hidden;pointer-events:none;display:grid;place-items:center;--a:#ff438e;--b:#6affdc;--d:560ms;--ink:#180d34;isolation:isolate}
+#sceneFx[data-page=back]{--a:#2bdfc9;--b:#ff70ae;--d:440ms}
+#sceneFx[data-page=clear]{--a:#ffbd3e;--b:#ff54a1}
+#sceneFx[data-page=fail]{--a:#835add;--b:#ff96ca;--d:470ms}
+#sceneFx .curtain{position:absolute;inset:-5% -42%;background:var(--a);transform:skewX(-14deg);border-left:2.2vmin solid #fff2d2;box-shadow:-4vmin 0 var(--b),-6vmin 0 var(--ink),-8vmin 0 var(--a);overflow:hidden}
+#sceneFx .sugar{position:absolute;inset:0 0 0 3.6vmin;background:radial-gradient(#ffffff1b 1px,transparent 1.7px) 0 0/9px 9px,linear-gradient(160deg,transparent 38%,#140d36bb 38% 61%,transparent 61%),repeating-linear-gradient(160deg,transparent 0 6.8vmin,#ffffff08 6.8vmin 9vmin),radial-gradient(ellipse at center,#572275,#241040 52%,#160c30);border-left:1.2vmin solid #fff4e3}
+#sceneFx .sugar:before,#sceneFx .sugar:after{content:'';position:absolute;left:-5%;right:-5%;top:27%;height:2.5vmin;transform:rotate(-14deg);background:var(--a);box-shadow:0 3.2vmin #fff5e4,0 6vmin var(--b)}
+#sceneFx .sugar:after{top:70%;height:1.4vmin}
+#sceneFx[data-page=back] .curtain{scale:-1 1}
+#sceneFx .spinArt{position:relative;width:min(60vmin,340px);aspect-ratio:1;font-size:min(10vmin,56px)}
+#sceneFx .grooves{position:absolute;inset:0;border-radius:50%;background:radial-gradient(circle,var(--a) 0 34%,transparent 35%),repeating-radial-gradient(circle,transparent 0 4%,#ffa7ef2b 4.4% 5.2%),conic-gradient(#1b0a36,#622779 15%,#190d2f 21% 51%,#673277 60%,#190d2f 68%);border:.1em solid #fff9ee;box-shadow:0 0 0 .17em var(--a),0 0 0 .36em var(--ink),0 0 0 .41em var(--b)}
+#sceneFx .orbitBits{position:absolute;inset:0;font:1000 1em/1 var(--num);-webkit-text-stroke:.12em var(--ink);paint-order:stroke fill;filter:drop-shadow(0 .08em var(--ink));color:#ffda55}
+#sceneFx span{position:absolute}
+#sceneFx span:first-child{top:7%;left:-19%;transform:rotate(-15deg);font-size:1.3em}
+#sceneFx span:nth-child(2){top:24%;right:-17%;color:white}
+#sceneFx span:nth-child(3){top:42%;left:-7%;font-size:.62em;color:var(--b)}
+#sceneFx span:nth-child(4){top:-12%;right:3%;color:var(--b);transform:rotate(13deg)}
+#sceneFx span:nth-child(5){top:58%;right:-18%;transform:rotate(15deg)}
+#sceneFx span:nth-child(6){top:59%;left:-18%;color:#ff93d0;transform:rotate(-13deg)}
+#fxSinger{position:absolute;inset:-6% -4% auto;filter:drop-shadow(.04em .08em #fff5ec) drop-shadow(-.04em -.04em #fff5ec)}
+#fxWord{position:absolute;bottom:-4%;left:50%;transform:translateX(-50%) rotate(-8deg);color:#fff9e9;font:italic 1000 1.22em/1 var(--num);letter-spacing:-.04em;white-space:nowrap;-webkit-text-stroke:.15em var(--ink);paint-order:stroke fill;filter:drop-shadow(0 .1em var(--a)) drop-shadow(0 .05em var(--ink))}
+#sceneFx.live .curtain{animation:peel var(--d) cubic-bezier(.6,0,.37,1) both}
+#sceneFx.live .grooves{animation:fastSpin var(--d) ease-out both}
+#sceneFx.live .spinArt{animation:sealPop var(--d) ease-out both}
+#sceneFx.live .orbitBits{animation:twinkles var(--d) ease-out both}
+@keyframes peel{0%,39%{transform:translateX(0) skewX(-14deg)}100%{transform:translateX(115%) skewX(-14deg)}}
+@keyframes fastSpin{to{transform:rotate(250deg)}}
+@keyframes sealPop{0%{opacity:0;transform:scale(.48) rotate(-16deg)}26%{opacity:1;transform:scale(1.075) rotate(3deg)}45%{transform:scale(1) rotate(0)}59%{opacity:1;transform:scale(1.01)}76%,100%{opacity:0;transform:translateX(22%) scale(.72) rotate(10deg)}}
+@keyframes twinkles{0%{transform:scale(.55) rotate(-45deg)}55%{transform:scale(1.2) rotate(4deg)}100%{transform:scale(1.4) rotate(15deg)}}
+@media(min-aspect-ratio:1/2){#sceneFx .curtain{inset-inline:-34%}}
+@media(max-aspect-ratio:2/5){#sceneFx .curtain{inset-inline:-72%}}
+/* Music unlock cue and audio calibration */
+#titleOverlay .soundKey.unlock{color:#241032;background:var(--gold);border-color:#fff3be;box-shadow:0 0 14px #ffbf5166;padding-inline:8px}
+#calibration{margin:0 0 13px}
+#calibration button{font-size:14px;font-weight:900;min-height:42px;border-radius:14px;padding:8px 14px}
+#tapTest,#setMeasured{background:var(--mint);color:#180e36;box-shadow:0 3px #24858d}
+#testAgain{color:var(--mint)}
+#calibration #beatPad{display:grid;justify-items:center;align-content:center;touch-action:none;user-select:none;-webkit-user-select:none;width:100%;height:clamp(78px,14dvh,120px);background:linear-gradient(165deg,#941860,#52164c);border:2px solid var(--pink);font:italic 1000 28px/1 var(--num);letter-spacing:.06em;color:#fff}
+#calibration #beatPad:active{background:#cd287a}
+#tapDots{display:flex;gap:6px;margin-top:11px}
+#tapDots i{width:10px;height:10px;background:#300b35;border:1.5px solid #ffb2cd;border-radius:50%}
+#tapDots i.filled{background:var(--mint);border-color:white}
+#meterMsg{font-size:14px;margin:9px 0;color:#fff}
+#timingDialog{max-height:91dvh;overflow-y:auto}
+#timingDialog .start-btn{width:100%}
+@media(max-height:520px){#timingDialog{padding:12px 22px}#timingDialog:has(#meterPanel:not([hidden])) .offset{display:none}#calibration{margin:5px}}
+/* Result motion: clear celebration / game-over wilt. Keyed on .show so it
+   replays every time the result appears. End states are the base styles,
+   so prefers-reduced-motion (animations off above) still shows them. */
+#resultFx{position:fixed;inset:0;z-index:6;overflow:hidden;pointer-events:none}
+#resultFx i{position:absolute;top:-44px;font:1000 20px/1 var(--num);font-style:normal;text-shadow:0 2px 0 #180d3480;animation:shapeFall linear both;will-change:transform,opacity}
+@keyframes shapeFall{
+ 0%{transform:translate3d(0,-6vh,0) rotate(0deg);opacity:0}
+ 8%{opacity:1}
+ 30%{transform:translate3d(calc(var(--sway)*-.7),32vh,0) rotate(calc(var(--rot)*.35))}
+ 55%{transform:translate3d(var(--sway),58vh,0) rotate(calc(var(--rot)*.6))}
+ 80%{transform:translate3d(calc(var(--sway)*-.4),84vh,0) rotate(calc(var(--rot)*.85));opacity:1}
+ 100%{transform:translate3d(calc(var(--sway)*.5),112vh,0) rotate(var(--rot));opacity:0}
+}
+#resultOverlay.show:not(.failed) .shape-stats .cell canvas{animation:mascotHop .95s ease-in-out both,mascotBob 1.7s ease-in-out 2s infinite;transform-origin:50% 100%}
+#resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(1) canvas{animation-delay:.12s,2.12s}
+#resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(2) canvas{animation-delay:.3s,2.3s}
+#resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(3) canvas{animation-delay:.48s,2.48s}
+#resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(4) canvas{animation-delay:.66s,2.66s}
+@keyframes mascotBob{
+ 0%,100%{transform:translateY(0) scale(1.04,.94)}
+ 32%{transform:translateY(-9px) scale(.97,1.05)}
+ 56%{transform:translateY(-6px) scale(1,1.01)}
+ 78%{transform:translateY(0) scale(1.02,.97)}
+}
+@keyframes mascotHop{
+ 0%,100%{transform:translateY(0) scale(1,1)}
+ 16%{transform:translateY(-17px) scale(.95,1.06)}
+ 34%{transform:translateY(0) scale(1.09,.87)}
+ 50%{transform:translateY(-11px) scale(.97,1.04)}
+ 66%{transform:translateY(0) scale(1.05,.92)}
+ 80%{transform:translateY(-4px) scale(1,1.01)}
+}
+#resultOverlay.show:not(.failed) .rank{animation:rankStamp .5s cubic-bezier(.3,1.35,.45,1) .78s both,rankPulse 2.6s ease-in-out 1.7s infinite alternate}
+@keyframes rankPulse{from{scale:.985;text-shadow:0 8px 0 var(--pink),0 0 10px #ffda554d}to{scale:1.055;text-shadow:0 8px 0 var(--pink),0 0 30px #ffda55d9,0 0 54px #ff549e66}}
+@keyframes rankStamp{
+ 0%{opacity:0;transform:rotate(-26deg) scale(2.7)}
+ 55%{opacity:1;transform:rotate(-10deg) scale(.92,1.06)}
+ 72%{transform:rotate(-10deg) scale(1.07,.94)}
+ 100%{opacity:1;transform:rotate(-10deg) scale(1,1)}
+}
+#resultOverlay.show:not(.failed) .rank:after{content:'';position:absolute;inset:-14% -22%;border:4px solid var(--gold);border-radius:50%;opacity:0;animation:stampRing .55s ease-out .98s both;pointer-events:none}
+@keyframes stampRing{0%{opacity:.85;transform:scale(.45)}100%{opacity:0;transform:scale(1.45)}}
+#resultOverlay.failed:after{content:'';position:fixed;inset:0;z-index:6;background:radial-gradient(ellipse at 50% 42%,#0a0518 0%,#05030f 100%);opacity:.34;pointer-events:none}
+#resultOverlay.show.failed:after{animation:resultDim 1.5s ease-out both,resultDimBreathe 8s ease-in-out 1.5s infinite alternate}
+@keyframes resultDimBreathe{from{opacity:.34}to{opacity:.4}}
+@keyframes resultDim{from{opacity:0}to{opacity:.34}}
+#resultOverlay.failed .shape-stats .cell canvas{transform-origin:50% 100%;transform:translateY(7px) scale(1.05,.79) rotate(-3deg);filter:saturate(.28) brightness(.72)}
+#resultOverlay.failed .shape-stats .cell:nth-child(even) canvas{transform:translateY(7px) scale(1.05,.79) rotate(3deg)}
+#resultOverlay.failed .shape-stats :is(.name,.count){opacity:.5}
+#resultOverlay.show.failed .shape-stats .cell canvas{animation:mascotWilt 1.7s ease both,mascotSink 4.8s ease-in-out 2.6s infinite alternate}
+@keyframes mascotSink{from{translate:0 0}to{translate:0 4px}}
+#resultOverlay.show.failed .shape-stats :is(.name,.count){animation:resultFade 1.7s ease both}
+#resultOverlay.show.failed .shape-stats .cell:nth-child(2) :is(canvas,.name,.count){animation-delay:.2s,2.8s}
+#resultOverlay.show.failed .shape-stats .cell:nth-child(3) :is(canvas,.name,.count){animation-delay:.4s,3s}
+#resultOverlay.show.failed .shape-stats .cell:nth-child(4) :is(canvas,.name,.count){animation-delay:.6s,3.2s}
+@keyframes mascotWilt{from{transform:translateY(0) scale(1,1) rotate(0deg);filter:saturate(1) brightness(1)}}
+@keyframes resultFade{from{opacity:1}}
+/* Ambient motion: still screens stay alive. Transform/opacity only, and the
+   backdrop shapes fade right down in-game so notes stay readable.
+   prefers-reduced-motion stops all of it via the global rule above. */
+#ambientShapes{position:absolute;inset:0;z-index:1;overflow:hidden;pointer-events:none;transition:opacity 1.2s ease}
+#ambientShapes span{position:absolute;left:var(--x);top:var(--y);font:1000 var(--s)/1 var(--num);font-style:normal;color:var(--c);opacity:.3;animation:ambientDrift var(--d) ease-in-out var(--dl,0s) infinite alternate;will-change:transform,opacity}
+@keyframes ambientDrift{0%{transform:translate3d(0,0,0) rotate(-8deg);opacity:.15}50%{opacity:.42}100%{transform:translate3d(var(--dx,18px),var(--dy,-26px),0) rotate(10deg);opacity:.22}}
+.stage.ingame #ambientShapes{opacity:.13}
+.star{animation:starTwinkle 3.6s ease-in-out infinite alternate}
+@keyframes starTwinkle{from{opacity:.26}to{opacity:.76}}
+.stage.ingame .star{animation-duration:7.5s}
+.brand{animation:brandBreathe 4.6s ease-in-out infinite;transform-origin:50% 60%}
+@keyframes brandBreathe{0%,100%{scale:1;translate:0 0}50%{scale:1.028;translate:0 -3px}}
+.pop{animation:popFloat 3.4s ease-in-out infinite alternate}
+.p2{animation-delay:-1.1s}.p3{animation-delay:-2s}.p4{animation-delay:-.6s}
+@keyframes popFloat{from{translate:0 3px}to{translate:0 -7px}}
+#cover{animation:coverBob 3.8s ease-in-out infinite alternate}
+@keyframes coverBob{from{translate:0 2px}to{translate:0 -6px}}
+#titleOverlay .mini canvas{animation:titleMascotBob 1.9s ease-in-out infinite alternate;transform-origin:50% 100%}
+#titleOverlay .mini div:nth-child(2) canvas{animation-delay:-.45s}
+#titleOverlay .mini div:nth-child(3) canvas{animation-delay:-.9s}
+#titleOverlay .mini div:nth-child(4) canvas{animation-delay:-1.35s}
+@keyframes titleMascotBob{0%{transform:translateY(1px) scale(1.05,.93) rotate(-2deg)}100%{transform:translateY(-5px) scale(.96,1.06) rotate(2deg)}}
+/* Result ambience: after the confetti, shapes keep falling gently on clear;
+   on game over they sink slowly through the dim. */
+#resultFx i.drift{animation-name:shapeDrift;animation-iteration-count:infinite}
+@keyframes shapeDrift{0%{transform:translate3d(0,-8vh,0) rotate(0deg);opacity:0}10%{opacity:.55}85%{opacity:.45}100%{transform:translate3d(var(--sway),112vh,0) rotate(var(--rot));opacity:0}}
+#resultFx i.sink{animation-name:shapeSink;animation-iteration-count:infinite;filter:saturate(.25) brightness(.75)}
+@keyframes shapeSink{0%{transform:translate3d(0,-8vh,0) rotate(0deg) scale(1);opacity:0}12%{opacity:.34}100%{transform:translate3d(var(--sway),112vh,0) rotate(var(--rot)) scale(.82);opacity:0}}
+#resultOverlay.show:not(.failed) #lastPose{animation:heroBob 3.2s ease-in-out infinite alternate}
+@keyframes heroBob{from{translate:0 3px}to{translate:0 -7px}}
+#resultOverlay.show.failed #lastPose{animation:heroSink 5.5s ease-in-out infinite alternate}
+@keyframes heroSink{from{translate:0 0;rotate:-1deg}to{translate:0 9px;rotate:1.5deg}}
+
+/* Result headline / evaluation motion. The notes themselves stay still;
+   only the result text, rank, shape mascots and numbers move. Base styles
+   are the settled states, so reduced motion still shows everything. */
+#outcome{display:inline-block}
+#outcome .outcome-letter{display:inline-block;transform-origin:50% 88%;will-change:transform}
+#outcome .outcome-space{display:inline-block;width:.3em}
+.result-head>span{display:inline-block;transform-origin:50% 55%}
+#resultOverlay.show:not(.failed) #outcome .outcome-letter{animation:resultLetterWave 1.85s ease-in-out calc(var(--i)*-.11s) infinite}
+@keyframes resultLetterWave{0%,100%{transform:translateY(0) rotate(-1.2deg)}38%{transform:translateY(-.095em) rotate(1.6deg)}68%{transform:translateY(.025em) rotate(-.6deg)}}
+#resultOverlay.show:not(.failed) .result-head>span{animation:resultStarTwinkle 1.85s ease-in-out -.66s infinite}
+@keyframes resultStarTwinkle{0%,100%{transform:translateY(0) rotate(0deg) scale(1)}38%{transform:translateY(-.08em) rotate(11deg) scale(1.09)}68%{transform:translateY(.02em) rotate(-4deg) scale(.98)}}
+#resultOverlay:not(.failed) .rank{text-shadow:0 8px 0 var(--pink),0 0 18px #ffda5573}
+.shape-stats .cell:nth-child(1){--sway-delay:0s}
+.shape-stats .cell:nth-child(2){--sway-delay:-.38s}
+.shape-stats .cell:nth-child(3){--sway-delay:-.76s}
+.shape-stats .cell:nth-child(4){--sway-delay:-1.14s}
+.shape-stats .shape-figure{position:relative;display:inline-block;line-height:0;transform-origin:50% 90%}
+.shape-stats .shape-mark{position:absolute;z-index:1;top:-.22em;right:-.48em;font:1000 clamp(15px,2.7vh,22px)/1 var(--num);text-shadow:0 2px 0 #180d34,0 0 9px currentColor;pointer-events:none}
+.shape-stats .cell.shape-tap .shape-mark{color:var(--pink)}
+.shape-stats .cell.shape-hold .shape-mark{color:#f9f5ff}
+.shape-stats .cell.shape-slide .shape-mark{color:var(--mint)}
+.shape-stats .cell.shape-star .shape-mark{color:var(--gold)}
+#resultOverlay.show:not(.failed) .shape-stats .shape-figure{animation:shapeSway 2.35s ease-in-out var(--sway-delay) infinite alternate}
+@keyframes shapeSway{from{transform:translateX(-3px) rotate(-4deg)}to{transform:translateX(3px) rotate(4deg)}}
+.result-shape .glyph{display:inline-block;color:var(--gold);text-shadow:0 2px 0 #622466,0 0 10px #ffda5580;transform-origin:50% 80%}
+#resultOverlay.show:not(.failed) .result-shape .glyph{animation:shapeGlyphSway 2.1s ease-in-out infinite alternate}
+@keyframes shapeGlyphSway{from{transform:translateX(-2px) rotate(-7deg)}to{transform:translateX(2px) rotate(7deg)}}
+#resultOverlay.show:not(.failed) .result-comment{animation:resultCommentFloat 3.4s ease-in-out infinite alternate}
+@keyframes resultCommentFloat{from{transform:translateY(2px) rotate(-.6deg)}to{transform:translateY(-3px) rotate(.6deg)}}
+/* Numbers arrive one after another, softly, instead of all at once. */
+#resultOverlay.show :is(#resultRecord,.scoreTitle,#resultScore,#award,.stat .v,#resultShape,.shape-stats .count){animation:resultNumberIn .58s cubic-bezier(.2,.8,.25,1) both}
+@keyframes resultNumberIn{from{opacity:0;transform:translateY(12px) scale(.96)}}
+#resultOverlay.show #resultRecord{animation-delay:0s}
+#resultOverlay.show .scoreTitle{animation-delay:.02s}
+#resultOverlay.show #resultScore{animation-delay:.06s}
+#resultOverlay.show #award{animation-delay:.2s}
+#resultOverlay.show .stat-grid .stat:nth-child(1) .v{animation-delay:.29s}
+#resultOverlay.show .stat-grid .stat:nth-child(2) .v{animation-delay:.37s}
+#resultOverlay.show .stat-grid .stat:nth-child(3) .v{animation-delay:.45s}
+#resultOverlay.show .stat-grid .stat:nth-child(4) .v{animation-delay:.53s}
+#resultOverlay.show .stat-pair .stat:nth-child(1) .v{animation-delay:.62s}
+#resultOverlay.show .stat-pair .stat:nth-child(2) .v{animation-delay:.7s}
+#resultOverlay.show #resultShape{animation-delay:.78s}
+#resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(1) .count,#resultOverlay.show.failed .shape-stats .cell:nth-child(1) .count{animation-delay:.86s}
+#resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(2) .count,#resultOverlay.show.failed .shape-stats .cell:nth-child(2) .count{animation-delay:.93s}
+#resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(3) .count,#resultOverlay.show.failed .shape-stats .cell:nth-child(3) .count{animation-delay:1s}
+#resultOverlay.show:not(.failed) .shape-stats .cell:nth-child(4) .count,#resultOverlay.show.failed .shape-stats .cell:nth-child(4) .count{animation-delay:1.07s}
+/* Game over: the headline lands heavy and stays sunk, evaluation colours dull. */
+#resultOverlay.failed .result-head{color:#d7c2cf;text-shadow:0 7px 0 #472640,0 12px 22px #0009;filter:saturate(.58)}
+#resultOverlay.failed .result-head>span{color:#9d8b74;opacity:.72;transform:translateY(.12em) rotate(18deg)}
+#resultOverlay.failed #outcome .outcome-letter{transform:translateY(.1em) rotate(calc((var(--i) - 4)*.35deg)) scaleY(.96)}
+#resultOverlay.show.failed #outcome .outcome-letter{animation:gameOverSink .95s cubic-bezier(.55,.02,.82,.38) calc(var(--i)*45ms) both,gameOverHeave 5.2s ease-in-out calc(1.15s + var(--i)*-.18s) infinite alternate}
+@keyframes gameOverSink{0%{transform:translateY(-.16em) rotate(calc((var(--i) - 4)*-.5deg)) scaleY(1.02)}72%{transform:translateY(.13em) rotate(calc((var(--i) - 4)*.45deg)) scaleY(.94)}100%{transform:translateY(.1em) rotate(calc((var(--i) - 4)*.35deg)) scaleY(.96)}}
+@keyframes gameOverHeave{from{translate:0 0}to{translate:0 .045em}}
+#resultOverlay.show.failed :is(#resultRecord,.scoreTitle,#resultScore,#award,.stat .v,#resultShape,.shape-stats .count){animation-duration:.78s}
+#resultOverlay.failed #resultRecord{color:#8ea49f}
+#resultOverlay.failed .scoreTitle{color:#a97b90}
+#resultOverlay.failed #resultScore{color:#e3d7e2;text-shadow:0 3px 0 #4b2c49}
+#resultOverlay.failed #award{color:#c58ca2}
+#resultOverlay.failed .stat{background:#1e172d;border-color:#ffffff1c}
+#resultOverlay.failed .stat .k{filter:saturate(.42) brightness(.82)}
+#resultOverlay.failed .stat .v{color:#d9ceda}
+#resultOverlay.failed .result-shape{color:#b9aabd}
+#resultOverlay.failed .result-shape .glyph{color:#a99a83;text-shadow:0 2px 0 #3c2a3a;filter:saturate(.4);transform:translateY(2px) rotate(5deg)}
+#resultOverlay.failed .shape-stats .count{color:#c9b7a4}
+#resultOverlay.failed .shape-stats .shape-figure{transform:translateY(1px)}
+#resultOverlay.show.failed .shape-stats .shape-figure{animation:shapeDroopSway 5.8s ease-in-out calc(var(--sway-delay)*1.7) infinite alternate}
+@keyframes shapeDroopSway{from{transform:translate(-1px,0) rotate(-1.4deg)}to{transform:translate(1px,2px) rotate(1.4deg)}}
+#resultOverlay.failed .shape-mark{filter:saturate(.35) brightness(.78);text-shadow:0 2px 0 #180d34}
+#resultOverlay.failed #lastPose{filter:saturate(.55) brightness(.84) drop-shadow(0 4px #cfc4d6)}
+#resultOverlay.failed .result-comment{background:#d8cedb;color:#33253d;box-shadow:0 4px 0 #68445f;transform:translateY(3px) rotate(-1deg)}
+#resultOverlay.show.failed .result-comment{animation:resultCommentSink 5.6s ease-in-out infinite alternate}
+@keyframes resultCommentSink{from{transform:translateY(3px) rotate(-1deg)}to{transform:translateY(7px) rotate(-.2deg)}}
+@media(prefers-reduced-motion:reduce){
+ #resultOverlay :is(#outcome .outcome-letter,.result-head>span,.rank,.shape-figure,.result-shape .glyph,.result-comment,#resultRecord,.scoreTitle,#resultScore,#award,.stat .v,#resultShape,.shape-stats .count){animation:none!important}
+}
+
+/* Best score (per song / length / difficulty, saved in localStorage). */
+.best{flex:none;display:flex;flex-direction:column;align-items:flex-end;gap:1px;min-width:82px;padding:4px 9px;border-radius:11px;background:#160d2ccc;border:1px solid #ffffff2e;box-shadow:inset 0 1px 0 #ffffff1f}
+.best-top{display:flex;align-items:baseline;gap:6px;line-height:1}
+.best small{font:900 8px var(--num);letter-spacing:.16em;color:var(--dim)}
+.best-rank{font:italic 1000 16px/1 var(--num);color:var(--gold);text-shadow:0 2px 0 #7a2b5e}
+.best-rank.rank-a{color:#ff8fbe}.best-rank.rank-b{color:var(--mint)}.best-rank.rank-c{color:var(--dim)}
+.best-score{font:900 13px/1.15 var(--num);letter-spacing:.04em;color:#fff;font-variant-numeric:tabular-nums}
+.best:not(.has-best) .best-score{color:#8d7fb0}
+#newRecord{justify-self:center;font:italic 1000 clamp(19px,3.4vh,27px)/1.1 var(--num);letter-spacing:.05em;color:var(--gold);text-shadow:0 3px 0 var(--pink),0 0 18px #ffda5580;transform:rotate(-2deg)}
+#resultOverlay.show:not(.failed) #newRecord{animation:newRecordPop .55s cubic-bezier(.2,1.5,.35,1) .5s both,newRecordGlow 1.6s ease-in-out 1.1s infinite alternate}
+@keyframes newRecordPop{0%{opacity:0;transform:rotate(-7deg) scale(.55)}70%{opacity:1;transform:rotate(1deg) scale(1.12)}100%{opacity:1;transform:rotate(-2deg) scale(1)}}
+@keyframes newRecordGlow{from{text-shadow:0 3px 0 var(--pink),0 0 8px #ffda554d}to{text-shadow:0 3px 0 var(--pink),0 0 24px #ffda55cc,0 0 42px #ff549e66}}
+@media(max-width:759px){
+ .choose{gap:5px}
+ .best{min-width:63px;padding:3px 5px;border-radius:9px}
+ .best-rank{font-size:14px}.best-score{font-size:10.5px;letter-spacing:0}
+}
+@media(max-width:360px){
+ .best{min-width:58px;padding:3px 4px}
+ .best small{font-size:7px}.best-rank{font-size:13px}.best-score{font-size:9.5px}
+}
+@media(prefers-reduced-motion:reduce){#newRecord{animation:none!important}}
+#showPose{border-radius:44%;display:flex;align-items:end;justify-content:center}
+#showPose span{display:block;font-size:clamp(11px,1.8vh,16px);padding:.3em .85em;color:white;white-space:nowrap;border-radius:24px;background:#231037f7;border:2px solid #ff81c2;box-shadow:0 3px #130520;transform:translateY(6%)}
+#showPose span b{color:var(--mint);font-size:1.2em;vertical-align:-.04em}
+#showPose:hover span{border-color:white}
+#stage[data-act=day] .keyart .disc{filter:hue-rotate(104deg)}
+#stage[data-act=day] #showPose span{border-color:var(--mint)}
+#cast{box-sizing:border-box;margin:auto;position:fixed;inset:0;width:min(422px,94vw);max-width:96vw;max-height:94dvh;overflow:auto;color:white;scrollbar-width:thin;padding:16px;border-radius:26px;border:2px solid #be91ed;background:radial-gradient(ellipse at 60% -10%,#572b72,transparent 60%),#1e1237;box-shadow:0 7px #100823,0 0 30px #e24c9e36;text-align:center}
+#cast::backdrop{background:#0b051edb}
+#cast h2{margin:1px 0 14px;font-size:21px;letter-spacing:.06em}
+#castBack{position:absolute;right:7px;top:5px;width:44px;height:44px;color:#efdfff;font:900 28px/1 sans-serif}
+#miniStage{position:relative;overflow:hidden;height:clamp(135px,29dvh,223px);border-radius:18px;background:radial-gradient(ellipse 53% 9% at 50% 91%,#ff9bde7d,#ff6fb41a 85%,transparent),radial-gradient(circle at 50% 95%,#772981,transparent 65%),radial-gradient(#e7c2ff2b 1px,transparent 1.4px) 0 0/9px 9px,#160c2b;border:1px solid #855397;isolation:isolate}
+#miniStage:before,#miniStage:after{content:"";position:absolute;inset:0;z-index:-1;background:linear-gradient(transparent,#ff60ac38);clip-path:polygon(0 0,12% 0,82% 100%,20% 100%)}
+#miniStage:after{transform:scaleX(-1);background:linear-gradient(transparent,#36fada40)}
+#castCanvas,#soloArt,#highArt{position:absolute;inset:0;margin:auto;width:100%;height:96%;object-fit:contain}
+#soloArt{width:auto;aspect-ratio:1}
+#highArt{background:var(--duet) center/contain no-repeat}
+#cyclePose{position:absolute;inset:0;text-align:right;display:flex;justify-content:end;align-items:end;padding:10px;gap:5px;font:italic 1000 13px/1.1 var(--num);color:#ffdf81;text-shadow:1px 2px 1px #100024}
+#cyclePose b{font-size:22px;line-height:.77}
+.glint{position:absolute;left:11%;top:20%;color:var(--gold);font-size:26px;transform:rotate(-14deg)}
+.glint+.glint{left:83%;top:45%;font-size:20px;color:var(--mint)}
+.demoModes,#lineup{display:grid;grid-template-columns:.91fr .93fr 1.27fr;gap:5px;margin:9px 0 14px}
+.demoModes button{border-radius:14px;font:900 clamp(10px,3vw,13px) var(--num);min-height:38px;color:#ded1f2;border:1px solid #705090}
+.demoModes button[aria-pressed=true]{background:var(--mint);color:var(--ink);border-color:white}
+#lineup{grid-template-columns:1fr 1fr;gap:10px}
+#lineup button{position:relative;overflow:hidden;text-align:left;border-radius:17px;background:linear-gradient(115deg,#593c82,#25173c);padding:0 0 0 51%;height:clamp(70px,11dvh,96px);border:2px solid #926db6;color:#fff}
+#lineup button[data-act=day]{background:linear-gradient(110deg,#ad3b66,#482142)}
+#lineup button[aria-pressed=true]{border-color:#ffdc64;box-shadow:0 0 0 2px #ffb75252}
+#lineup button[aria-pressed=true]:after{content:"✓";position:absolute;top:0;right:0;background:var(--gold);color:#1d1032;font-size:14px;line-height:19px;padding:0 6px;border-bottom-left-radius:13px}
+#lineup i{position:absolute;top:6%;left:-17%;width:84%}
+#lineup b{position:relative;font:italic 1000 clamp(14px,4.2vw,20px) var(--num);text-shadow:0 2px #190628}
+#lineup small{position:relative;display:block;font-size:11px;color:#faddff}
+#pickAct{width:100%;font-size:18px;min-height:46px;margin:0 0 5px}
+#resultOverlay.duet #lastPose,#sceneFx.duet #fxSinger{background:var(--duet) center/contain no-repeat}
+#resultOverlay.duet #lastPose{width:105%;top:8%;right:-2%;height:80%;aspect-ratio:auto}
+#sceneFx.duet #fxSinger{inset:-9% -20% 1%;aspect-ratio:auto}
+@media(max-width:759px) and (min-height:521px),(max-width:619px){
+ #resultOverlay.duet #lastPose{right:-1%;top:2%;width:57%;height:94%}
+ #resultOverlay.duet .result-comment{left:2%;bottom:0;max-width:42%;font-size:11px}
+ #resultOverlay.duet .rank{bottom:19%;left:13%;font-size:min(16vw,10dvh)}
+ #resultOverlay.duet .result-head{left:1%;font-size:min(7vw,5dvh)}
+ #cover{inset:-3% 3% 9%}
+}
+@media(max-height:510px) and (min-width:540px){
+ #cast{width:min(740px,96vw);padding:12px}
+ #cast[open]{display:grid;grid-template-columns:1fr 1fr;gap:10px}
+ #miniStage{grid-area:1/1/3/2;height:47dvh}
+ #cast h2{margin:4px 0 0;font-size:17px}
+ #lineup,.demoModes{margin:0}
+ #lineup{grid-area:2/2}
+ .demoModes{grid-area:3/1}
+ #pickAct{grid-area:3/2;min-height:38px;padding:4px}
+}
+@media(prefers-reduced-motion:no-preference){
+ #resultOverlay.show.duet #lastPose{animation:fiveJump .55s .32s cubic-bezier(.21,.87,.36,1.4) both,heroBob 3s 1s ease-in-out alternate infinite}
+ @keyframes fiveJump{from{opacity:0;transform:scale(.4) rotate(-11deg)}to{opacity:1;transform:scale(1)}}
+}
+
+#stage{--duet:url(data:image/png;base64,@@duo-highfive@@)}
+.sprite.sun.idle,#stage[data-act=day] :is(#cover,#lastPose,#fxSinger).idle{--pic:url(data:image/png;base64,@@day-idle@@)}
+.sprite.sun.perfect,#stage[data-act=day] :is(#cover,#lastPose,#fxSinger).perfect{--pic:url(data:image/png;base64,@@day-perfect@@)}
+.sprite.sun.great,#stage[data-act=day] :is(#cover,#lastPose,#fxSinger).great{--pic:url(data:image/png;base64,@@day-great@@)}
+.sprite.sun.good,#stage[data-act=day] :is(#cover,#lastPose,#fxSinger).good{--pic:url(data:image/png;base64,@@day-good@@)}
+.sprite.sun.miss,#stage[data-act=day] :is(#cover,#lastPose,#fxSinger).miss{--pic:url(data:image/png;base64,@@day-miss@@)}
+.sprite.sun.fever,#stage[data-act=day] :is(#cover,#lastPose,#fxSinger).fever{--pic:url(data:image/png;base64,@@day-fever@@)}
+#sceneFx.duet #fxWord{font-size:.9em}
 </style>
@@ -401,4 +961,5 @@
     <div class="stars" id="stars"></div>
+    <div id="ambientShapes" aria-hidden="true"><span style="--x:3%;--y:8%;--s:26px;--c:#ff549e;--d:9s;--dl:-2s;--dx:22px;--dy:-30px">●</span><span style="--x:11%;--y:70%;--s:18px;--c:#56f5dd;--d:11s;--dl:-5s;--dx:-16px;--dy:-24px">■</span><span style="--x:6%;--y:38%;--s:20px;--c:#ffda55;--d:8s;--dl:-1s;--dx:18px;--dy:20px">▲</span><span style="--x:16%;--y:16%;--s:30px;--c:#ffda55;--d:12s;--dl:-7s;--dx:-20px;--dy:26px">★</span><span style="--x:24%;--y:86%;--s:16px;--c:#c37bff;--d:10s;--dl:-3s;--dx:24px;--dy:-18px">●</span><span style="--x:88%;--y:10%;--s:24px;--c:#56f5dd;--d:9.5s;--dl:-4s;--dx:-22px;--dy:28px">▲</span><span style="--x:94%;--y:42%;--s:20px;--c:#ff549e;--d:11.5s;--dl:-6s;--dx:-14px;--dy:-26px">★</span><span style="--x:91%;--y:78%;--s:26px;--c:#ffda55;--d:8.5s;--dl:-2.5s;--dx:16px;--dy:-22px">■</span><span style="--x:80%;--y:90%;--s:18px;--c:#fef9ff;--d:12.5s;--dl:-8s;--dx:-24px;--dy:-16px">●</span><span style="--x:70%;--y:5%;--s:16px;--c:#ff549e;--d:10.5s;--dl:-1.5s;--dx:20px;--dy:24px">▲</span><span style="--x:42%;--y:4%;--s:15px;--c:#56f5dd;--d:9s;--dl:-6.5s;--dx:-18px;--dy:20px">■</span><span style="--x:55%;--y:92%;--s:22px;--c:#c37bff;--d:11s;--dl:-3.5s;--dx:18px;--dy:-24px">★</span><span style="--x:96%;--y:64%;--s:15px;--c:#56f5dd;--d:10s;--dl:-9s;--dx:-20px;--dy:18px">●</span><span style="--x:2%;--y:90%;--s:22px;--c:#ff549e;--d:12s;--dl:-5.5s;--dx:22px;--dy:-20px">▲</span></div>
     <div class="dusk" aria-hidden="true"></div><div id="sky" aria-hidden="true"></div>
-    <canvas id="field" aria-label="プレイ画面。ノーツは奥から近づいて大きくなりながら丸から変形し、形によって叩き方が変わります"></canvas>
+    <canvas id="field" aria-label="形がリングの中央に来たらタップ、長押し、横スライド、上フリック"></canvas>
 
@@ -434,6 +995,6 @@
 
-REMOVED_NAME_LINE
+    <aside id="partner" aria-hidden="true">
       <div class="halo"></div><div class="platform"></div>
       <div id="action"><div id="performer"></div></div>
-REMOVED_NAME_LINE
+
     </aside>
@@ -444,2 +1005,31 @@
     <div id="speech" hidden></div>
+<div id="brandMini">SHAPE UP!<em>★</em><span>♪ ぽっぷ☆<i>リズム</i></span></div>
+<div id="runInfo"><b id="bonus"></b><div id="lifeBar" role="meter" aria-label="ライフ" aria-valuemin="0" aria-valuemax="5" aria-valuenow="5"></div></div>
+<div id="miniTrack"></div>
+<div id="cue"><canvas id="cueIcon" width="144" height="144" aria-hidden="true"></canvas><b id="cueMain"></b><small id="cueHelp"></small></div>
+<div id="keysMini"><div><canvas width="100" height="100" data-key="tap"></canvas>タップ</div><div><canvas width="100" height="100" data-key="hold"></canvas>長押し</div><div><canvas width="100" height="100" data-key="slide"></canvas>横スライド</div><div><canvas width="100" height="100" data-key="star"></canvas>上フリック</div></div>
+<dialog id="cast" aria-labelledby="castTitle">
+ <h2 id="castTitle">キャラを選ぼう</h2><button id="castBack" aria-label="閉じる">×</button>
+ <div id="miniStage">
+  <span class="glint">✦</span><span class="glint">★</span>
+  <canvas id="castCanvas" width="720" height="382" hidden></canvas>
+  <div id="soloArt" class="sprite idle"></div>
+  <div id="highArt" hidden></div>
+  <button id="cyclePose"><span id="poseName">READY</span> <b>›</b></button>
+ </div>
+ <div class="demoModes" role="group" aria-label="演出プレビュー">
+  <button data-show="solo">ポーズ</button><button data-show="fever">FEVER</button><button data-show="duet">FULL COMBO</button>
+ </div>
+ <div id="lineup">
+  <button data-act="night"><i class="sprite idle"></i><b>NIGHT</b><small>夜の星</small></button>
+  <button data-act="day"><i class="sprite sun idle"></i><b>DAY</b><small>昼の太陽</small></button>
+ </div>
+ <button class="start-btn" id="pickAct">この子に決定！</button>
+</dialog>
+<dialog id="drill" class="panel panel-light" aria-label="親指の操作練習">
+ <p id="stepCount"></p><canvas id="drillPic" width="230" height="230"></canvas>
+ <h2 id="drillName"></h2><p id="drillMsg"></p>
+ <div id="drillPad"></div>
+ <form method="dialog"><button class="ghost-btn" id="drillExit">選曲にもどる</button></form>
+</dialog>
 <div class="countdown" id="countdown"></div>
@@ -449,3 +1039,12 @@
       <div class="offset"><button id="less">−10</button><button id="resetAdj" aria-label="調整をゼロに戻す"></button><button id="more">＋10</button>
-      <small>音より先に枠に着くなら＋、遅いなら−<br>中央を押すと 0 ms に戻ります</small></div>
+      <small>音より先に形が中央に着くなら＋、遅いなら−<br>中央を押すと 0 ms に戻ります</small></div>
+      <section id="calibration">
+        <button type="button" id="tapTest">♪ タップで音ズレを測る</button>
+        <div id="meterPanel" hidden>
+         <button type="button" id="beatPad"><strong>TAP</strong><span id="tapDots" aria-hidden="true"></span></button>
+         <p id="meterMsg" role="status"></p>
+         <button type="button" id="setMeasured" hidden></button>
+         <button type="button" id="testAgain">もう一度</button>
+        </div>
+      </section>
       <form method="dialog"><button class="start-btn">決定</button></form>
@@ -485,15 +1084,16 @@
     <div id="cover" class="sprite idle"></div>
-REMOVED_NAME_LINE
-REMOVED_NAME_LINE
+
+    <button id="showPose" aria-label="キャラを選ぼう"><span><b>⇄</b> キャラ変更</span></button>
    </div>
-   <div class="tips"><div class="mini"><div><canvas class="mascot-canvas" width="100" height="100" data-type="tap"></canvas>タップ</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="hold"></canvas>長押し</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="slide"></canvas>移動先で</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="star"></canvas>ボーナス</div></div><div class="inputhint">枠に重なったらタップ！ <kbd>D</kbd> <kbd>F</kbd> <kbd>J</kbd> <kbd>K</kbd></div></div>
+   <div class="tips"><div class="mini"><div><canvas class="mascot-canvas" width="100" height="100" data-type="tap"></canvas>タップ</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="hold"></canvas>長押し</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="slide"></canvas>横スライド</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="star"></canvas>上フリック</div></div><div class="inputhint">白い輪のついた形が中央に着いたら、好きな場所で操作！
+</div></div>
   </div>
   <section class="picker">
-   <div class="headline"><h2>MUSIC <i>SELECT</i></h2><button id="openTiming" aria-haspopup="dialog">音ズレ調整 <b id="adjVal"></b></button></div>
+   <div class="headline"><div class="langSwitch" role="group" aria-label="Language"><button type="button" data-lang="ja" lang="ja" aria-label="日本語">日本語</button><button type="button" data-lang="en" lang="en" aria-label="English">EN</button></div><button type="button" class="soundKey">▶ BGM</button><button id="openTiming" aria-haspopup="dialog">音ズレ調整 <b id="adjVal"></b></button></div>
    <div class="albums" role="group" aria-label="曲の種類"><button id="albumV">ボーカル <b>04</b></button><button id="albumO">オリジナル <b>03</b></button></div>
    <div class="tracklist" role="group" aria-label="曲を選ぶ">
-      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div>
-      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div>
-      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div>
-      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div></div>
+      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="best"><span class="best-top"><small>BEST</small><i class="best-rank"></i></span><b class="best-score">---</b></span><span class="tempo"></span></button><button class="listen">▶</button></div>
+      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="best"><span class="best-top"><small>BEST</small><i class="best-rank"></i></span><b class="best-score">---</b></span><span class="tempo"></span></button><button class="listen">▶</button></div>
+      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="best"><span class="best-top"><small>BEST</small><i class="best-rank"></i></span><b class="best-score">---</b></span><span class="tempo"></span></button><button class="listen">▶</button></div>
+      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="best"><span class="best-top"><small>BEST</small><i class="best-rank"></i></span><b class="best-score">---</b></span><span class="tempo"></span></button><button class="listen">▶</button></div></div>
    <div class="prefs">
@@ -503,3 +1103,3 @@
    <p id="playNotice" role="status"></p>
-   <button class="start-btn" id="startBtn">▶ スタート</button>
+   <div class="startPair"><button id="practice">操作練習</button><button class="start-btn" id="startBtn">▶ スタート</button></div>
   </section>
@@ -511,4 +1111,7 @@
       <div class="panel panel-light">
-        <h2>ひとやすみ…</h2>
-        <div class="offset"><b>ノーツのタイミング調整</b><br><button id="earlier">−10</button><button id="timing" aria-label="調整をゼロに戻す">0 ms</button><button id="later">＋10</button><small>音より先に枠に着くなら＋、遅いなら−<br>中央でリセット ／ 再開後から反映</small></div>
+        <div class="menuTools"><h2>ひとやすみ…</h2><div class="langSwitch" role="group" aria-label="Language"><button type="button" data-lang="ja" lang="ja" aria-label="日本語">日本語</button><button type="button" data-lang="en" lang="en" aria-label="English">EN</button></div></div><p id="rules">MISSで♥−1　10コンボごとに♥＋1<br>ライフが0になると演奏終了</p>
+        <div class="offset"><b>判定タイミング調整</b><br><button id="earlier">−10</button><button id="timing" aria-label="調整をゼロに戻す">0 ms</button><button id="later">＋10</button><small>音より先に形が中央に着くなら＋、遅いなら−<br>中央でリセット ／ 再開後から反映</small></div>
+        <div id="leadCtl">ノーツの予告時間
+        <div><button data-lead="3.2">ゆったり<small>3.2 秒</small></button><button data-lead="2.5">標準<small>2.5 秒</small></button><button data-lead="1.8">速め<small>1.8 秒</small></button></div></div>
+        <label id="hitCtl">ヒット音<input id="hitVolume" type="range" min="0" max="100" step="5" value="85"><output id="hitValue">85%</output></label>
         <button class="start-btn" id="resumeBtn">▶ つづける</button>
@@ -523,3 +1126,3 @@
         <div id="endHero">
-           <div class="result-head">RESULT<span>★</span></div>
+           <div class="result-head" role="heading" aria-level="2" aria-label="RESULT"><b id="outcome" aria-hidden="true"><span class="outcome-letter" style="--i:0">R</span><span class="outcome-letter" style="--i:1">E</span><span class="outcome-letter" style="--i:2">S</span><span class="outcome-letter" style="--i:3">U</span><span class="outcome-letter" style="--i:4">L</span><span class="outcome-letter" style="--i:5">T</span></b><span aria-hidden="true">★</span></div>
            <div class="disc"></div><div class="sprite idle" id="lastPose"></div>
@@ -529,4 +1132,4 @@
         <div class="summary">
-          <p id="resultRecord"></p>
-          <div class="scoreTitle">TOTAL SCORE</div><div id="resultScore"></div>
+          <div class="menuTools"><div class="langSwitch" role="group" aria-label="Language"><button type="button" data-lang="ja" lang="ja" aria-label="日本語">日本語</button><button type="button" data-lang="en" lang="en" aria-label="English">EN</button></div><button type="button" class="soundKey">▶ BGM</button></div><p id="resultRecord"></p>
+          <div class="scoreTitle">TOTAL SCORE</div><div id="resultScore"></div><div id="newRecord" hidden>★ NEW RECORD! ★</div>
           <div id="award"></div>
@@ -543,3 +1146,3 @@
         <div class="result-shape" id="resultShape">到達 SHAPE Lv.1 <span class="glyph">●</span> まる</div>
-        <div class="shape-stats" id="shapeStats" aria-label="形ごとの成功数"><div class="cell"><canvas class="result-mascot" data-type="tap" width="128" height="128" role="img" aria-label="●ぽん"></canvas><div class="name">ぽん</div><div class="count">0 / 0</div></div><div class="cell"><canvas class="result-mascot" data-type="hold" width="128" height="128" role="img" aria-label="■とろん"></canvas><div class="name">とろん</div><div class="count">0 / 0</div></div><div class="cell"><canvas class="result-mascot" data-type="slide" width="128" height="128" role="img" aria-label="▲すい"></canvas><div class="name">すい</div><div class="count">0 / 0</div></div><div class="cell"><canvas class="result-mascot" data-type="star" width="128" height="128" role="img" aria-label="★きらり"></canvas><div class="name">きらり</div><div class="count">0 / 0</div></div></div>
+        <div class="shape-stats" id="shapeStats" aria-label="形ごとの成功数"><div class="cell shape-tap"><span class="shape-figure"><canvas class="result-mascot" data-type="tap" width="128" height="128" role="img" aria-label="●ぽん"></canvas><span class="shape-mark" aria-hidden="true">●</span></span><div class="name">ぽん</div><div class="count">0 / 0</div></div><div class="cell shape-hold"><span class="shape-figure"><canvas class="result-mascot" data-type="hold" width="128" height="128" role="img" aria-label="■とろん"></canvas><span class="shape-mark" aria-hidden="true">■</span></span><div class="name">とろん</div><div class="count">0 / 0</div></div><div class="cell shape-slide"><span class="shape-figure"><canvas class="result-mascot" data-type="slide" width="128" height="128" role="img" aria-label="▲すい"></canvas><span class="shape-mark" aria-hidden="true">▲</span></span><div class="name">すい</div><div class="count">0 / 0</div></div><div class="cell shape-star"><span class="shape-figure"><canvas class="result-mascot" data-type="star" width="128" height="128" role="img" aria-label="★きらり"></canvas><span class="shape-mark" aria-hidden="true">★</span></span><div class="name">きらり</div><div class="count">0 / 0</div></div></div>
         <button class="start-btn retry-btn" id="retryBtn">↻ もういっかい</button>
@@ -547,2 +1150,12 @@
       </div>
+      <div id="resultFx" aria-hidden="true"></div>
+    </div>
+    <div id="sceneFx" hidden aria-hidden="true">
+     <div class="curtain"><div class="sugar"></div></div>
+     <div class="spinArt">
+      <div class="grooves"></div>
+      <div class="orbitBits"><span>★</span><span>✦</span><span>✦</span><span>♪</span><span>★</span><span>♪</span></div>
+      <div class="sprite" id="fxSinger"></div>
+      <b id="fxWord"></b>
+     </div>
     </div>
@@ -553,15 +1166,3 @@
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
@@ -599,3 +1200,3 @@
 
-REMOVED_NAME_LINE
+/* ---------------- Partner ---------------- */
 function skyline(){
@@ -622,2 +1223,35 @@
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
@@ -633,3 +1267,3 @@
  const t=songTime(), fever=stage.classList.contains('fever');
- if(fever&&feverStart<0)feverStart=t;
+ if(fever&&feverStart===-20)feverStart=t;
  if(kind!=='miss'&&t-feverStart<.51&&fever&&pose==='fever')return;
@@ -649,9 +1283,63 @@
  }
- if(reducedMotion)return;
- const dt=Math.max(0,t-reactAt);
- const v=Math.min(1,dt/.35), jump=4*v*(1-v);
- const pulse=(1-Math.cos(beat*Math.PI*2))*.5;
- const y=pose==='miss'?jump*2:pose==='perfect'?-2-jump*5:pose==='fever'?-1.6-pulse*4:pose==='great'?-jump*3:-pulse*.95;
- const x=pose==='miss'?Math.sin(v*Math.PI*5)*(1-v)*2:0;
- $('action').style.transform='translate3d('+x.toFixed(2)+'%,'+y.toFixed(2)+'%,0)';
+ castDance(t,beat,fever,mainAct,ctx,geo,pose,feverStart,false);
+}
+function castDance(t,beat,fever,chosen,g,geo,action,entry,demo){
+ // Put the guest behind the lead. Both are drawn below the note layer.
+ if(fever)actor(true,chosen==='day'?'night':'day','fever');
+ actor(false,chosen,action);
+ function actor(guest,who,pose){
+ // Each four-beat phrase starts with a hop, then a crossing and a landing.
+ const b=reducedMotion?0:Math.max(0,beat),phrase=Math.floor(b/4),phase=b-4*phrase;
+ const step=clamp01((phase-1.55)/1.95);
+ const flight=(1-Math.cos(step*Math.PI))*.5;
+ const leadSide=phrase%2===0?flight:1-flight;
+ const side=guest?1-leadSide:leadSide;
+ const arc=4*flight*(1-flight);
+ const sway=Math.sin(Math.PI*b)*.012;
+ 
+ // Keep yaw continuous when fever begins or ends during a crossing.
+ const yaw=540*side;
+ const twirl=fever&&!reducedMotion&&entry>=0?(guest?-360:360)*clamp01((t-entry)/.64):0;
+ const dt=Math.max(0,t-reactAt),v=Math.min(1,dt/.35),jump=demo||guest?0:4*v*(1-v);
+ const kick=pose==='perfect'?jump*6:pose==='great'?jump*3:pose==='miss'?-jump*2:0;
+ const pulse=(1-Math.cos(2*Math.PI*b))*.5;
+ const squash=Math.sin(Math.PI*clamp01((phase-3.5)/.43));
+ const y=-arc*10-kick-pulse*(who==='day'?4:fever?3.3:1.7);
+ const x=pose==='miss'?Math.sin(v*Math.PI*5)*(1-v)*3:0;
+ const lean=(guest?-1:1)*((phrase%2===0?1:-1)*arc*8+Math.sin(Math.PI*b)*1.8);
+ const span=Math.min(geo.w*.57,geo.h*.58);
+ const frame=casts[who].get(pose);
+ if(!frame?.naturalWidth)return;
+ const entryScale=guest&&!reducedMotion?clamp01((t-entry)/.24):1;
+ const size=(demo?246:Math.min(.42*geo.w,geo.h*(geo.w>geo.h?.22:.188)))*(fever?.83:1)*(guest?.94:1)*entryScale;
+ const mid=geo.w*.5+span*(side-.5+sway);
+ const floor=geo.h*.357+(fever?size*arc*(guest?-.49:.22):0);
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
+  if(size>0)g.drawImage(frame,base*j/segments,0,base/segments,frame.naturalHeight,x1,-size*.5*(1+z),x2-x1+.34,size*z);
+ }
+ g.restore();
+ if((pose==='perfect'||pose==='fever')&&scale>.46){
+  const glow=size*(.029+.015*pulse);
+  shine(g,mid-size*.36,floor-size*.59,glow,'#ffea87');
+  shine(g,mid+size*.35,floor-size*.8,glow*.8,'#ffbdde');
+ }
+
+}
 }
@@ -659,5 +1347,3 @@
  const gallery=['idle','perfect','great','good','miss','fever'];
-REMOVED_NAME_LINE
- const cover=document.getElementById('cover');
- let page=0;
+
  for(const kind of gallery){
@@ -667,12 +1353,59 @@
   document.getElementById('performer').append(layer);
+  const picture=new Image();
+  const url=getComputedStyle(layer).getPropertyValue('--pic').trim();
+  picture.src=url.slice(4,-1).replace(/^['"]|['"]$/g,'');
+  poseFrames.set(kind,picture);
  }
- document.getElementById('showPose').onclick=()=>{
-  page=(page+1)%gallery.length;
-  cover.className='sprite '+gallery[page];
-  document.getElementById('poseLabel').textContent=label[page];
-  document.getElementById('poseText').textContent=label[page];
-  if(!reducedMotion&&cover.animate)cover.animate([{translate:'0 0'},{translate:'0 -4%'},{translate:'0 0'}],{duration:240,easing:'ease-out'});
- };
 }
 preparePartner();
+const casts={night:poseFrames,day:new Map()};
+let mainAct='night';
+try{if(localStorage.getItem('shapeup.act')==='day')mainAct='day'}catch{}
+stage.dataset.act=mainAct;
+function installCast(){
+ const poses=['idle','perfect','great','good','miss','fever'];
+ const modal=$('cast'),canvas=$('castCanvas'),pen=canvas.getContext('2d');
+ const modes=[...modal.querySelectorAll('[data-show]')],cards=[...modal.querySelectorAll('[data-act]')];
+ const solo=$('soloArt');
+ for(const kind of poses){
+  solo.className='sprite sun '+kind;
+  const im=new Image();
+  im.src=getComputedStyle(solo).getPropertyValue('--pic').trim().slice(4,-1).replace(/^['"]|['"]$/g,'');
+  casts.day.set(kind,im);
+ }
+ let draft=mainAct,mode='solo',idx=0,raf=0,since=0;
+ function demo(ts){
+  if(!modal.open||mode!=='fever')return;
+  const t=(ts-since)/1000;
+  pen.clearRect(0,0,720,382);
+  castDance(t,t/BEAT,true,draft,pen,{w:720,h:980},'fever',0,true);
+  raf=requestAnimationFrame(demo);
+ }
+ function repaint(){
+  cancelAnimationFrame(raf);
+  for(const b of cards)b.setAttribute('aria-pressed',String(b.dataset.act===draft));
+  for(const b of modes)b.setAttribute('aria-pressed',String(b.dataset.show===mode));
+  solo.hidden=$('cyclePose').hidden=mode!=='solo';
+  canvas.hidden=mode!=='fever';$('highArt').hidden=mode!=='duet';
+  solo.className='sprite '+(draft==='day'?'sun ':'')+poses[idx];
+  $('poseName').textContent=idx?poses[idx].toUpperCase():'READY';
+  const el=mode==='solo'?solo:mode==='duet'?$('highArt'):canvas;
+  if(!reducedMotion)el.animate?.([{opacity:.5,transform:'scale(.87)'},{transform:'scale(1.04)'},{opacity:1,transform:'none'}],{duration:245});
+  if(mode==='fever'){since=performance.now();raf=requestAnimationFrame(demo)}
+ }
+ $('showPose').onclick=()=>{
+  draft=mainAct;idx=0;mode='solo';modal.showModal();modal.scrollTop=0;repaint();switchSound('open')
+ };
+ for(const b of modes)b.onclick=()=>{mode=b.dataset.show;repaint()};
+ for(const b of cards)b.onclick=()=>{draft=b.dataset.act;repaint()};
+ $('cyclePose').onclick=()=>{idx=(idx+1)%poses.length;repaint()};
+ $('pickAct').onclick=()=>{
+  mainAct=draft;stage.dataset.act=mainAct;
+  try{localStorage.setItem('shapeup.act',mainAct)}catch{}
+  $('cover').className='sprite idle';
+  modal.close();
+ };
+ $('castBack').onclick=()=>modal.close();
+ modal.onclose=()=>{cancelAnimationFrame(raf);switchSound('close')};
+}
 
@@ -696,2 +1429,18 @@
 
+// Original interludes. Only the seven playable songs appear in the picker.
+const interludes=[
+ {name:'Confetti Club',bpm:112,swing:.59,base:72,
+  progression:'C Em F G Am Dm G C',
+  score:[
+   'C e g C E - - .','D - b g e - . .','a . C . a g . e','d g b - D - . .',
+   'C - a . e g a .','f . a . C - a f','d . g b D . b .','C - g e c - . g'
+  ]},
+ {name:'One More Scoop',bpm:88,swing:.56,base:60,
+  progression:'Am Em F C Dm Am F E7',
+  score:[
+   'E - C . a - . .','b . g . e - . g','a - C . E . D .','C - - . g . . .',
+   'a . f . d - . f','e . a C E - . .','C - a . g . f .','b . a . #g - . b'
+  ]}
+];
+
 const records = [
@@ -788,4 +1537,4 @@
 function makeRecord(id){
-  const s=records[id], beat=60/s.bpm, R=32000, N=Math.ceil(66*beat*R), tau=2*Math.PI;
-  const swing=id===1, fast=id===2, pop=id===0;
+  const s=id<3?records[id]:interludes[id-4], beat=60/s.bpm, R=32000, N=Math.ceil((s.score.length*4+2)*beat*R), tau=2*Math.PI;
+  const swing=id===1||id===4, fast=id===2, pop=id===0;
   const newBus=()=>[new Float32Array(N),new Float32Array(N)];
@@ -895,2 +1644,51 @@
   }
+  if(id>=4){
+    const win=id===4,soft=id===5;
+    const beats=s.score.length*4,frames=idx(beats);
+    for(const {beat:b,m,len,bar,i} of stepsOf(s)){
+      const dur=Math.min(len*.82,1.4);
+      const vel=(i%2?.82:1)*(bar===0?1.08:1);
+      note(soft?'keys':'mallet',m,b,dur,vel*(soft?.26:.235),-.06,melody);
+      if(!soft&&bar%4!==3)note('keys',m-12,b,dur,.078,.12,melody);
+      if(soft||i===0||i===4)note('bell',m+12,b+.012,dur*.72,soft?.042:.047,.28,melody);
+    }
+    root.forEach((ch,bar)=>{
+      const start=bar*4,bass=ch[0],sw=s.swing,breakbar=bar%8===7;
+      const chord=(t,d,g,voice='keys')=>ch.slice(1).forEach((m,j)=>
+        note(voice,m,start+t+j*.012,d,g,[-.62,.29,-.24,.56][j]));
+      chord(0,3.8,soft?.062:.037,'pad');
+      chord(0,soft?2.6:1.17,soft?.11:.105);
+      if(!soft)chord(1+sw,.31,.082);
+      chord(soft?2.55:2+sw,soft?1.2:.42,.086);
+      if(win&&!breakbar)chord(3+sw,.26,.073);
+      const line=soft?[[0,1.7,0],[2.55,1,7]]:
+        [[0,.8,0],[1,.42,7],[1+sw,.32,12],[2.0,.8,0],[3.0,.55,7]];
+      for(const [t,d,pitch] of line)note('bass',bass+pitch,start+t,d,soft?.20:.28);
+      for(let j=0;j<4;j++){
+        if(breakbar&&j===3)continue;
+        const t=start+j;
+        if(!soft||j===0)drum('h',t,.031,-.35);
+        drum('h',t+sw,soft?.025:.055,.36);
+        if(j%2)drum(soft||win?'r':'s',t,soft?.104:win?.22:.24);
+        else drum('k',t,soft?.19:.405);
+        if(win&&j===3)drum('s',t,.139);
+      }
+      if(breakbar&&!soft)[3,3.25,3.5].forEach((q,i)=>drum('r',start+q,.115+i*.037,.32-i*.31));
+      if(win&&bar%2===1){
+        [1,2,3,4].forEach((k,j)=>note('bell',ch[k]+12,start+2+j*.5,.25,.052,(j-1.5)*.31));
+      }
+      if(win&&bar===0)drum('x',start,.088);
+    });
+    // Fold note releases and stereo echoes back into the start of the loop.
+    const out=[new Float32Array(frames),new Float32Array(frames)],echo1=idx(.75),echo2=idx(1.5);
+    for(let c=0;c<2;c++)for(let i=0;i<N;i++){
+      let j=i%frames;
+      out[c][j]+=backing[c][i]*(.6+.4*duck[i])+rhythm[c][i]+melody[c][i];
+      out[1-c][(j+echo1)%frames]+=.146*melody[c][i];
+      out[c][(j+echo2)%frames]+=.048*melody[c][i];
+      out[1-c][(j+1547)%frames]+=.078*backing[c][i];
+    }
+    for(const channel of out)for(let i=0;i<frames;i++)channel[i]=.88*Math.tanh(1.19*channel[i]);
+    return {channels:out,rate:R};
+  }
   for(const v of stepsOf(s)){
@@ -1000,3 +1798,3 @@
   const promise=new Promise((resolve,reject)=>{
-    const task='const records='+JSON.stringify(records)+',voicings='+JSON.stringify(voicings)+';\n'+
+    const task='const records='+JSON.stringify(records)+',interludes='+JSON.stringify(interludes)+',voicings='+JSON.stringify(voicings)+';\n'+
       stepsOf.toString()+'\n'+makeRecord.toString()+'\nconst r=makeRecord('+id+');postMessage(r,r.channels.map(c=>c.buffer));';
@@ -1029,3 +1827,5 @@
   var Ctx = window.AudioContext || window.webkitAudioContext;
-  AC = new Ctx();
+  AC = new Ctx({latencyHint:'interactive'});
+  AC.addEventListener('statechange',()=>{if(state==='title'||state==='finished')syncTheme()});
+  makeHits();
   var comp = AC.createDynamicsCompressor();
@@ -1097,6 +1897,3 @@
 
-/* カウントダウンの合図＋解禁ジングル。曲本体は音源をそのまま再生する。
-   判定の時計は AudioContext.currentTime ひとつで、音源の再生開始
-   （startAt）を基準にするので、ずれが出ない。一時停止は
-   AudioContext ごと止めるので、再開しても音と判定が一緒に進む。 */
+// Song selection, chart timing and user offset.
 let vocal=true,recordId=0,cut='full',offsetMs=0;
@@ -1108,3 +1905,145 @@
 const modes=['full','short'];
-const labelMode=()=>vocal?(cut==='full'?'フル':'サビ'):'オリジナル';
+let language='ja';
+/* Best scores: one record per song, length (full/chorus/original) and
+   difficulty, kept in localStorage. Every access is guarded so the game
+   still runs where storage is unavailable; the in-memory cache then holds
+   records for the session only. */
+const BEST_STORE_KEY='shapeup.best.v1';
+let bestCache=null,runBestId='',bestCommitted=false,resultIsNewRecord=false;
+function loadBest(){
+ if(bestCache)return bestCache;
+ bestCache={};
+ try{
+  const data=JSON.parse(localStorage.getItem(BEST_STORE_KEY)||'null');
+  if(data&&typeof data==='object')for(const key of Object.keys(data)){
+   const v=data[key];
+   if(v&&Number.isFinite(v.score)&&v.score>=0&&['S','A','B','C'].includes(v.rank))
+    bestCache[key]={score:Math.floor(v.score),rank:v.rank};
+  }
+ }catch(e){}
+ return bestCache;
+}
+function currentBestId(songKey){
+ const diff=typeof difficulty==='string'?difficulty:'normal';
+ return songKey+':'+(vocal?cut:'original')+':'+diff;
+}
+function refreshBest(){
+ const list=vocal?vocals:records,best=loadBest();
+ rows.forEach((row,i)=>{
+  if(!list[i])return;
+  const el=row.querySelector('.best');if(!el)return;
+  const rec=best[currentBestId((vocal?'V':'O')+i)];
+  el.classList.toggle('has-best',!!rec);
+  el.querySelector('.best-score').textContent=rec?String(rec.score).padStart(7,'0'):'---';
+  const rankEl=el.querySelector('.best-rank');
+  rankEl.textContent=rec?rec.rank:'';
+  rankEl.className='best-rank'+(rec?' rank-'+rec.rank.toLowerCase():'');
+ });
+}
+/* Called once per cleared run; repeat renders (e.g. language switch on the
+   result screen) reuse the verdict instead of re-saving. */
+function commitBest(scoreValue,rank){
+ if(bestCommitted)return resultIsNewRecord;
+ bestCommitted=true;
+ if(!runBestId)runBestId=currentBestId(identity());
+ const best=loadBest(),prev=best[runBestId];
+ resultIsNewRecord=!prev||scoreValue>prev.score;
+ if(resultIsNewRecord){
+  best[runBestId]={score:scoreValue,rank:rank};
+  try{localStorage.setItem(BEST_STORE_KEY,JSON.stringify(best))}catch(e){}
+  refreshBest();
+ }
+ return resultIsNewRecord;
+}
+
+try{if(localStorage.getItem('shapeup.language')==='en')language='en'}catch{}
+const strings={
+ 'キャラを選ぼう':'Choose a partner','キャラ変更':'Partner','閉じる':'Close','ポーズ':'Poses','演出プレビュー':'Preview',
+ '夜の星':'Starlight','昼の太陽':'Sunshine','この子に決定！':'Select partner',
+ '最高のハイタッチ！':'High five!','次は一緒に決めよう！':'We’ll get it next time!','やったー！ 大勝利！':'We nailed it!',
+ 'リズムぴったり！':'Right on the beat!','いいね、もうひと踊り！':'One more dance!','おつかれ！ また遊ぼっ！':'Let’s play again!',
+ '♪ タップで音ズレを測る':'♪ Calibrate by tapping','もう一度':'Try again','補正を使う':'Apply offset',
+ '音に合わせて8回タップ':'Tap in time with 8 clicks','音に合わせてもう一度試そう':'Try again with a steady beat',
+ 'おすすめの補正':'Suggested offset','▶ 音を出す':'▶ Listen','音を出して8回タップ':'Enable sound & tap 8 times',
+ 'SHAPE UP! ぽっぷ☆リズム ｜ 親指モード・Duo':'SHAPE UP! Pop ☆ Rhythm | Duo',
+ 'SHAPE UP! ぽっぷ☆リズム':'SHAPE UP! Pop ☆ Rhythm',
+ 'ぽっぷ':'POP','♪ ぽっぷ☆':'♪ POP ☆ ','リズム':'RHYTHM',
+ '形がリングの中央に来たらタップ、長押し、横スライド、上フリック':'Tap, hold, slide or flick as the note reaches the center.',
+ '音を消す':'Mute sound','音を出す':'Enable sound','音 ON/OFF (M)':'Toggle sound (M)','一時停止':'Pause','一時停止 (P)':'Pause (P)',
+ 'ライフ':'Life','親指の操作練習':'Practice gestures','選曲にもどる':'Song select','音ズレ調整':'Timing',
+ '調整をゼロに戻す':'Reset to zero','音より先に形が中央に着くなら＋、遅いなら−':'Note arrives before the beat? Use +. Late? Use −.',
+ '中央を押すと 0 ms に戻ります':'Tap the middle value to reset.','決定':'Done','キャラクターのポーズを切り替え':'Change pose','タップでポーズをチェック':'Tap to change poses',
+ '白い輪のついた形が中央に着いたら、好きな場所で操作！':'When the outlined note reaches the center, play anywhere!',
+ '曲の種類':'Albums','ボーカル':'Vocals','オリジナル':'Originals','曲を選ぶ':'Choose a track',
+ '長さ':'Length','フル':'Full','サビ 約30秒':'Chorus · 30s','難易度':'Level','かんたん':'Easy','ふつう':'Normal','サビ':'Chorus',
+ '操作練習':'Practice','▶ スタート':'▶ START','ひとやすみ…':'Paused','MISSで♥−1　10コンボごとに♥＋1':'Miss −1 ♥ · Every 10 combo +1 ♥',
+ 'ライフが0になると演奏終了':'The song ends at zero hearts.','判定タイミング調整':'Timing offset','中央でリセット ／ 再開後から反映':'Tap the value to reset. Applies on resume.',
+ 'ノーツの予告時間':'Note travel time','ゆったり':'Slow','標準':'Default','速め':'Fast','3.2 秒':'3.2 s','2.5 秒':'2.5 s','1.8 秒':'1.8 s',
+ 'ヒット音':'Hit sound','▶ つづける':'▶ Resume','↻ はじめから':'↻ Restart','タイトルにもどる':'Song select','↻ もういっかい':'↻ Retry','形ごとの成功数':'Hits by shape',
+ 'ぽん':'Pon','とろん':'Toron','すい':'Sui','きらり':'Kirari','まる':'Circle','しかく':'Square','さんかく':'Triangle','ごかく':'Pentagon','ほし':'Star',
+ '最高のコンボを君に':'A Perfect Combo for You','宇宙イチのスピードで':'Cosmic Top Speed','未来のトビラ':'Door to the Future','閃光の彼方へ':'Beyond the Flash',
+ 'せーのっ！SHAPE UP!':'Ready, SHAPE UP!','とろける午前０時':'Melting Midnight','ミント・オーバードライブ':'Mint Overdrive',
+ 'の試聴・停止':' · Play or stop preview',' ノーツ':' notes','よみこみ中…':'Loading…',
+ '音源を開けません。ファイルを保存して、ChromeかSafariで開き直してください。':'Audio could not load. Save this file and reopen it in Chrome or Safari.',
+ 'のこり ':'Left ','になった':'!','あと':'','コンボで ':' combo to ','さいしゅうけいたい ★':'Final shape ★','いくよ〜…':'Ready…',
+ 'いいかんじ〜':'Nice!','その調子、その調子':'Keep it up!','すごいじゃん…！':'Amazing!','ねむ気、とんだ':'Wide awake now!',
+ 'SHAPE UP TIMEだよ〜！':'SHAPE UP TIME!','■は、はなさないで…':'Keep holding the square!','▲は左か右に１回すべらせよう':'Slide either way!','あ…':'Oops…',
+ 'タップ':'Tap','ぽん、とひと押し':'Tap once.','長押し':'Hold','輪が満ちるまで押す':'Hold until the ring fills.',
+ '横スライド':'Slide','左か右に１回すべらせよう':'Slide left or right.','上フリック':'Flick up','上にシュッと打ち上げる':'Flick upward.','SPACE 長押し':'Hold SPACE',
+ '練習   ':'Practice  ','OK！  選曲にもどる':'Done · Song select','4つとも成功！ 本番は形がリングの中央に来た瞬間に。':'All four done! Play when the shape reaches the center.',
+ 'いいかんじ！':'Nice work!','ここで試す':'Try it here','そのまま…':'Keep holding…','ふぅ…':'Whew…','そのまま！':'Hold on!',
+ '左か右に１回すべらせる':'Slide left or right','中央に来たら上へシュッ':'Flick up at the center','中央に来たら１回押す':'Tap once at the center',
+ '中央に来たら押し続けよう':'Start holding at the center','おつかれさま！':'Well played!','輪が満ちたら離す':'Release when full','　次は':' · Then ',
+ 'ライフ 0　・　':'No lives left · ','あと一回、いっしょにやろ？':'One more try?','びっくりして目が覚めた…！':'Wow! Wide awake now!',
+ '形の読み分け、ばっちりだったよ〜':'You nailed those shapes!','いい感じ。横スライド、慣れてきた？':'Nice slides!','おつかれさま…プリン食べよ':'Pudding break?',
+ '到達 SHAPE Lv.':'SHAPE Lv.','やったね〜♪':'You did it!','おつかれさま〜':'Well played!','もう一度押す':'Hold again','ねむいけど、かたち変えるよ…':'Ready to shape up!',
+ 'コンボで形が育つよ':'Build a combo to level up','のこり 2:58':'Left 2:58','到達 SHAPE Lv.1':'SHAPE Lv.1'
+};
+const tr=s=>language==='en'?(strings[s]??s):s;
+const copyNodes=[];
+function setupLanguage(){
+ const walker=document.createTreeWalker(stage,NodeFilter.SHOW_TEXT);
+ for(let node=walker.nextNode();node;node=walker.nextNode()){
+  const original=node.nodeValue,key=original.trim();
+  if(Object.hasOwn(strings,key))copyNodes.push(()=>node.nodeValue=original.replace(key,tr(key)));
+ }
+ for(const el of stage.querySelectorAll('[aria-label],[title]'))for(const key of ['title','aria-label']){
+   const value=el.getAttribute(key);
+   if(value&&Object.hasOwn(strings,value))copyNodes.push(()=>el.setAttribute(key,tr(value)));
+ }
+ const title=document.title;
+ copyNodes.push(()=>{document.title=tr(title);stage.setAttribute('aria-label',tr('SHAPE UP! ぽっぷ☆リズム'))});
+ document.querySelectorAll('[data-lang]').forEach(b=>b.onclick=()=>setLanguage(b.dataset.lang,true));
+ setLanguage(language,false);
+}
+function setLanguage(next,remember){
+ language=next;document.documentElement.lang=next;
+ if(remember)try{localStorage.setItem('shapeup.language',next)}catch{}
+ copyNodes.forEach(f=>f());
+ document.querySelectorAll('[data-lang]').forEach(b=>b.setAttribute('aria-pressed',String(b.dataset.lang===next)));
+ $('muteBtn').setAttribute('aria-label',tr(muted?'音を出す':'音を消す'));
+ refreshSound();
+ lastHint=null;lastTimeLeftSec=-1;
+ if(state==='title'){
+  updatePicker();
+  $('startBtn').textContent=tr(loading&&!rows.some(r=>r.querySelector('.listen').getAttribute('aria-pressed')==='true')?'よみこみ中…':'▶ スタート');
+  if($('playNotice').textContent)$('playNotice').textContent=tr('音源を開けません。ファイルを保存して、ChromeかSafariで開き直してください。');
+ }else{
+  applyTrackText();
+  if(state==='finished')renderResult($('resultOverlay').classList.contains('failed'));
+  if(state==='paused'){
+   updateTimeLeft(songTime());updateShapeBadge(false);
+   if(judgmentEl.textContent==='Hold again'||judgmentEl.textContent==='もう一度押す')judgmentEl.textContent=tr('もう一度押す');
+   ctx.clearRect(0,0,geo.w,geo.h);drawPulse(songTime(),beatNowOf(songTime()));
+  }
+ }
+}
+function applyTrackText(){
+ const name=tr(active().name),diff=tr(difficulty==='easy'?'かんたん':'ふつう');
+ $('resultRecord').textContent=[name,labelMode(),diff].join(language==='en'?' / ':' ／ ');
+ $('chipDiff').textContent=diff;
+ $('miniTrack').textContent=$('chipName').textContent=name;
+}
+
+const labelMode=()=>vocal?(cut==='full'?tr('フル'):tr('サビ')):tr('オリジナル');
 function clock(s){s=Math.round(s);return Math.floor(s/60)+':'+String(s%60).padStart(2,'0')}
@@ -1113,6 +2052,75 @@
 function currentSpan(){return vocal?active()[cut]:{start:0,duration:66000*BEAT}}
+// Fold each simultaneous accent into one gesture, preserve song times, leave thumb recovery.
+// Milliseconds from the start of the decoded song. The short and full
+// versions use the same anchors, including the break before the last chorus.
+const baseShift=[5,3,3,5];
+const accents=[
+ {737:744,1747:1756,2337:2361,3344:3280,3930:3924,4944:4908,5540:5546,6143:6152,6544:6553,44354:44383,121944:121983},
+ {123340:123390},
+ {46955:46918,73584:73206,95330:95522},
+ {49940:49974,139533:139570,140333:140390}
+];
+function tuneVocals(notes,easy){
+ if(!vocal)return notes;
+ const start=currentSpan().start;
+ const local=notes.map(n=>n.beat*BEAT+FIRST_BEAT);
+ if(recordId===0&&cut==='full'){
+  // Start on the first chord, immediately following the four count-in ticks.
+  notes.unshift({...notes[0],type:'tap',durBeats:0,beat:0});
+  local.unshift(.155);
+ }
+ for(let i=0;i<notes.length;i++){
+  const n=notes[i],at=Math.round(local[i]*1000)+start-baseShift[recordId];
+  const mark=accents[recordId][at];
+  if(mark!==undefined){
+   const target=(mark-start)/1000;
+   const min=easy?.36:.33;
+   if((i===0||target-local[i-1]>=min)&&(i+1===notes.length||local[i+1]-target>=min))
+    local[i]=target;
+  }
+  n.beat=(local[i]-FIRST_BEAT)/BEAT;
+  const prev=notes[i-1];
+  if(prev?.type==='hold'){
+   const span=local[i]-local[i-1]-(easy?.32:.235);
+   prev.durBeats=Math.min(prev.durBeats,span/BEAT);
+  }
+ }
+ return notes;
+}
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
+ return tuneVocals(out,easy);
+}
+
+function sourceChart(diff){
   if(!vocal)return trioChart(diff);
   return currentSpan()[diff].map(([t,l,k,h,o])=>({
-    beat:(t/1000-FIRST_BEAT)/BEAT,lane:l,type:({T:'tap',H:'hold',M:'slide',S:'star'})[k],
+    beat:((t+baseShift[recordId])/1000-FIRST_BEAT)/BEAT,lane:l,type:({T:'tap',H:'hold',M:'slide',S:'star'})[k],
     durBeats:h/1000/BEAT,originLane:o,dir:o<0?0:l-o
@@ -1122,3 +2130,3 @@
   const s=active();BPM=s.bpm;BEAT=60/BPM;
-  FIRST_BEAT=vocal?(cut==='full'?s.phase/1000:.2):0;
+  FIRST_BEAT=vocal?((cut==='full'?s.phase:200)+baseShift[recordId])/1000:0;
   SONG_LEN=currentSpan().duration/1000;
@@ -1135,9 +2143,11 @@
     row.querySelector('.art').innerHTML=sleeve(vocal?i:i+4);
-    row.querySelector('.trackname').textContent=item.name;
+    row.querySelector('.trackname').textContent=tr(item.name);
     row.querySelector('.trackinfo').textContent=(vocal?genres[i]:item.genre)+'   /   '+clock(vocal?item[cut].duration/1000:3960/item.bpm);
     row.querySelector('.tempo').innerHTML=item.bpm+'<small>BPM</small>';
-    row.querySelector('.listen').setAttribute('aria-label',item.name+'の試聴・停止');
+    row.querySelector('.listen').setAttribute('aria-label',tr(item.name)+tr('の試聴・停止'));
   });
-  ['normal','easy'].forEach(d=>$('cnt-'+d).textContent=buildChart(d).length+' ノーツ');
-  $('songGlyph').innerHTML=sleeve(vocal?recordId:selected);$('chipName').textContent=s.name;
+  refreshBest();
+  ['normal','easy'].forEach(d=>$('cnt-'+d).textContent=buildChart(d).length+tr(' ノーツ'));
+  $('songGlyph').innerHTML=sleeve(vocal?recordId:selected);$('chipName').textContent=tr(s.name);
+  $('miniTrack').textContent=tr(s.name);
   $('chipTempo').textContent='BPM '+BPM+' ／ '+clock(SONG_LEN);
@@ -1145,5 +2155,190 @@
 }
+// Short menu gestures, independent from chart inputs and their timing.
+const transitions={
+ select:[[659,0,.088],[988,.036,.059]],
+ enter:[[523,0,.11],[784,.056,.105],[1047,.113,.076]],
+ open:[[698,0,.087],[932,.052,.065]],
+ back:[[880,0,.097],[587,.057,.079]],
+ pause:[[784,0,.085],[523,.049,.062]],
+ resume:[[523,0,.077],[784,.046,.058]],
+ clear:[[784,0,.11],[988,.058,.09],[1175,.116,.076],[1568,.172,.058]],
+ fail:[[659,0,.069],[494,.085,.064]]
+};
+let pauseBus=null,pauseTimer=0;
+const splash=$('sceneFx');
+let clearSplash;
+function pageEffect(name){
+ if(document.hidden)return;
+ // Opening, results and return have time for a full wipe. In-play controls
+ // stay visible and responsive, even if the player pauses on the next beat.
+ if(name!=='select'){
+   clearTimeout(clearSplash);
+   splash.hidden=true;splash.classList.remove('live');
+ }
+ if(reducedMotion)return;
+ const major={enter:['READY!','perfect'],clear:['CLEAR!','fever'],fail:['TRY AGAIN','miss'],back:['SELECT','idle']}[name];
+ if(major){
+  const pair=name==='clear'&&$('resultOverlay').classList.contains('duet');
+  splash.classList.toggle('duet',pair);
+  if(pair)major[0]=counts.perfect===chart.length?'ALL PERFECT!':'FULL COMBO!';
+  splash.dataset.page=name;
+  $('fxWord').textContent=major[0];$('fxSinger').className='sprite '+major[1];
+  splash.hidden=false;void splash.offsetWidth;splash.classList.add('live');
+  clearSplash=setTimeout(()=>{splash.hidden=true;splash.classList.remove('live')},620);
+  return;
+ }
+ const el=name==='select'?document.querySelector('.picked .art'):
+   name==='pause'?$('pauseOverlay').firstElementChild:
+   name==='open'?(document.querySelector('dialog[open]')||$('tracklist')||document.querySelector('.tracklist')):null;
+ if(el?.animate){
+   const tiny=name==='select';
+   el.animate([{opacity:.65,transform:tiny?'scale(.86) rotate(-10deg)':'translateY(10px) scale(.96)'},
+     {opacity:1,transform:tiny?'scale(1.08) rotate(6deg)':'translateY(-2px) scale(1.01)'},
+     {transform:'none'}],{duration:tiny?195:240,easing:'ease-out'});
+ }
+ if(name==='resume'||name==='close'){
+   const el=name==='resume'?$('cueIcon'):$('titleOverlay').querySelector('.picked');
+   el?.animate?.([{opacity:.6},{opacity:1}],{duration:150,easing:'ease-out'});
+ }
+}
+function switchSound(name){
+ pageEffect(name);
+ if(name==='close')name='back';
+ if(muted||document.hidden||!AC)return;
+ // Suspending the main clock preserves sample-accurate pause. Only the short
+ // pause sound needs an independent clock, opened on the user's pause gesture.
+ let bus=AC;
+ if(name==='pause'){
+   try{
+    const C=window.AudioContext||window.webkitAudioContext;
+    pauseBus??=new C({latencyHint:'interactive'});
+    bus=pauseBus;clearTimeout(pauseTimer);
+    pauseTimer=setTimeout(()=>bus.suspend().catch(()=>{}),330);
+    if(bus.state!=='running')bus.resume().catch(()=>{});
+   }catch{return}
+ }
+ const dest=bus===AC?sfxGain:bus.destination,t=bus.currentTime+.003;
+ for(const [pitch,offset,amplitude] of transitions[name]){
+  const start=t+offset;
+  for(const partial of [1,2.01]){
+   const o=bus.createOscillator(),g=bus.createGain(),f=pitch*partial;
+   o.frequency.setValueAtTime(f*1.14,start);
+   o.frequency.exponentialRampToValueAtTime(f,start+.023);
+   const peak=partial===1?amplitude:amplitude*.24;
+   const decay=(name==='clear'?.27:name==='select'?.099:.157)/partial;
+   g.gain.setValueAtTime(0,start);g.gain.linearRampToValueAtTime(peak,start+.003);
+   g.gain.exponentialRampToValueAtTime(.0001,start+decay);
+   o.connect(g);g.connect(dest);o.start(start);o.stop(start+decay+.008);
+  }
+ }
+}
+let previewStopped=false;
+let bed=null,bedRequest=0,bedPending=0,previewVolume=null;
+const themes=new Map();
+function themeBuffer(id){
+ if(!themes.has(id)){
+   const p=renderAsync(id).then(pcm=>{
+     prepared.delete(id);
+     const buf=AC.createBuffer(2,pcm.channels[0].length,pcm.rate);
+     pcm.channels.forEach((a,c)=>buf.copyToChannel(a,c));
+     return buf;
+   }).catch(e=>{themes.delete(id);throw e});
+   themes.set(id,p);
+ }
+ return themes.get(id);
+}
+function fadeStop(node,volume,duration=.065){
+ const t=AC.currentTime,a=volume.gain;
+ if(a.cancelAndHoldAtTime)a.cancelAndHoldAtTime(t);
+ else{const v=a.value;a.cancelScheduledValues(t);a.setValueAtTime(v,t)}
+ a.linearRampToValueAtTime(0,t+duration);
+ try{node.stop(t+duration+.01)}catch{}
+}
+function endTheme(){
+ bedRequest++;bedPending=0;
+ if(bed){fadeStop(bed.node,bed.volume,.095);bed=null}
+}
+function desiredTheme(){
+ if(document.hidden||muted)return 0;
+ if(state==='finished'&&$('resultOverlay').classList.contains('show'))return $('resultOverlay').classList.contains('failed')?5:4;
+ return 0;
+}
+function syncTheme(){
+ const id=desiredTheme();
+ refreshSound();
+ if(state==='title'&&!meter&&!document.hidden&&!muted&&!previewStopped&&!previewSrc&&!loading&&!drill.open&&AC?.state==='running'){
+   activate(true);return;
+ }
+ if(!id||!AC||AC.state!=='running'){endTheme();return}
+ if(bed?.id===id||bedPending===id)return;
+ endTheme();const ticket=bedRequest;bedPending=id;
+ themeBuffer(id).then(buf=>{
+  if(ticket!==bedRequest)return;
+  bedPending=0;
+  if(desiredTheme()!==id||AC.state!=='running')return;
+  const node=AC.createBufferSource(),volume=AC.createGain(),t=AC.currentTime;
+  node.buffer=buf;node.loop=true;
+  node.connect(volume);volume.connect(musicGain);
+  volume.gain.setValueAtTime(0,t);volume.gain.linearRampToValueAtTime(.57,t+.21);
+  node.start(t);bed={node,volume,id};
+ }).catch(e=>{if(ticket===bedRequest)bedPending=0;console.error(e)});
+}
+function refreshSound(){
+ const unlocked=AC?.state==='running';
+ for(const b of document.querySelectorAll('.soundKey')){
+   const on=unlocked&&!muted;
+   b.textContent=muted?'♪ OFF':on?'♫ ON':tr('▶ 音を出す');
+   b.classList.toggle('unlock',!muted&&!on);
+   b.setAttribute('aria-pressed',String(on));
+   b.setAttribute('aria-label',on?tr('音を消す'):tr('音を出す'));
+ }
+}
+function wakeMenu(){
+ if(document.hidden||muted||meter||!['title','finished'].includes(state))return;
+ try{
+   initAudio();
+   if(AC.state!=='running')AC.resume().then(syncTheme).catch(refreshSound);
+   else syncTheme();
+ }catch{refreshSound()}
+}
+function connectMenus(){
+ document.querySelectorAll('.soundKey').forEach(b=>b.onclick=()=>{
+   previewStopped=false;
+   if(muted||AC?.state==='running')toggleMute();
+   if(!muted)wakeMenu();
+ });
+ function unlock(e){
+   if(e.target.closest?.('.soundKey,.trackRow,#startBtn,#retryBtn,#practice'))return;
+   if((!AC||AC.state!=='running')&&!meter)wakeMenu();
+ }
+ document.addEventListener('pointerup',unlock,true);
+ document.addEventListener('click',unlock,true);
+ document.addEventListener('keydown',e=>{if(!e.repeat)unlock(e)},true);
+ document.addEventListener('visibilitychange',()=>{
+   if(document.hidden){
+    if(meter)clearMeter(false);
+    if(state==='title')stopPreview();
+    endTheme();
+   }else wakeMenu();
+ });
+ window.addEventListener('pagehide',()=>{if(state==='title')stopPreview();endTheme()});
+ window.addEventListener('pageshow',()=>{if(AC?.state==='running')syncTheme()});
+ // Browsers that require an interaction stay silent until a tap.
+ function ready(){
+   try{
+    initAudio();
+    if(AC.state==='running'){syncTheme();return}
+    // Decode while locked so a single user gesture can play the selection.
+    const key=identity(),ticket=want;
+    serial=serial.then(()=>loadSound(key,ticket)).catch(()=>{});
+    refreshSound();wakeMenu();
+   }catch{refreshSound()}
+ }
+ if(document.readyState==='loading')document.addEventListener('DOMContentLoaded',ready,{once:true});else ready();
+}
+
 function stopPreview(){
   ++want;loading=false;stage.classList.remove('listenOn');
-  if(previewSrc){previewSrc.onended=null;try{previewSrc.stop()}catch(e){}previewSrc.disconnect();previewSrc=null}
+  if(previewSrc){previewSrc.onended=null;fadeStop(previewSrc,previewVolume);previewSrc=null;previewVolume=null}
+  queueMicrotask(syncTheme);
   rows.forEach(row=>{
@@ -1152,3 +2347,3 @@
   });
-  $('playNotice').textContent='';$('startBtn').textContent='▶ スタート';
+  $('playNotice').textContent='';$('startBtn').textContent=tr('▶ スタート');
 }
@@ -1159,4 +2354,4 @@
 async function loadSound(key,ticket){
-  if(key===loadedKey&&songBuffer)return;
   if(ticket!==want)return;
+  if(key===loadedKey&&songBuffer)return;
   releaseTrack();
@@ -1173,3 +2368,3 @@
   }
-  if(ticket===want){songBuffer=buffer;loadedKey=key}
+  if(key===identity()){songBuffer=buffer;loadedKey=key}
 }
@@ -1178,6 +2373,7 @@
   stopPreview();
+  previewStopped=false;
   const ticket=want,key=identity(),row=rows[vocal?recordId:selected],btn=row.querySelector('.listen');
-  loading=true;
+  loading=true;endTheme();
   if(listen){btn.textContent='…';btn.setAttribute('aria-pressed',true)}
-  else $('startBtn').textContent='よみこみ中…';
+  else $('startBtn').textContent=tr('よみこみ中…');
   try{
@@ -1193,15 +2389,15 @@
     const source=AC.createBufferSource(),volume=AC.createGain(),t=AC.currentTime+.035;
-    const offset=vocal?active().chorus/1000-BEAT*2:0;
-    const len=vocal?BEAT*40:Math.min(18,songBuffer.duration);
-    volume.gain.setValueAtTime(0,t);volume.gain.linearRampToValueAtTime(.91,t+.13);
-    volume.gain.setValueAtTime(.91,t+len-.45);volume.gain.linearRampToValueAtTime(0,t+len);
-    source.buffer=songBuffer;source.connect(volume);volume.connect(musicGain);
-    previewSrc=source;source.onended=()=>{if(source===previewSrc)stopPreview()};
-    row.style.setProperty('--playtime',len+'s');row.classList.add('listening');stage.classList.add('listenOn');
-    btn.textContent='■';btn.setAttribute('aria-pressed',true);
-    source.start(t,offset,len);
+    const offset=vocal?Math.max(0,active().chorus/1000-BEAT*2):0;
+    volume.gain.setValueAtTime(0,t);volume.gain.linearRampToValueAtTime(.72,t+.24);
+    source.buffer=songBuffer;source.loop=true;
+    source.connect(volume);volume.connect(musicGain);
+    previewSrc=source;previewVolume=volume;
+    row.style.setProperty('--playtime',songBuffer.duration+'s');row.style.setProperty('--seek',-offset+'s');
+    row.classList.add('listening');stage.classList.add('listenOn');
+    btn.innerHTML='<i></i><i></i><i></i><i></i>';btn.setAttribute('aria-pressed',true);
+    source.start(t,offset);
   }catch(e){
     if(ticket!==want)return;
-    stopPreview();
-    $('playNotice').textContent='音源を開けません。ファイルを保存して、ChromeかSafariで開き直してください。';
+    previewStopped=true;stopPreview();
+    $('playNotice').textContent=tr('音源を開けません。ファイルを保存して、ChromeかSafariで開き直してください。');
     console.error(e);
@@ -1210,14 +2406,20 @@
 function requestStart(){if(state==='title')activate(false);else if(songBuffer)startGame()}
-function chooseTrack(i,listen=false){
-  const follow=!!previewSrc;
-  stopPreview();
-  if(vocal)recordId=i;else selected=i;
-  if(identity()!==loadedKey)releaseTrack();
-  updatePicker();
-  if(listen||follow)activate(true);
+function chooseTrack(i,explicit=false){
+  const same=i===(vocal?recordId:selected);
+  if(same&&previewSrc)return;
+  if(!same){
+   stopPreview();
+   if(vocal)recordId=i;else selected=i;
+   releaseTrack();updatePicker();
+   switchSound('select');
+  }
+  previewStopped=false;
+  if(!muted||explicit)activate(true);
 }
 rows.forEach((row,i)=>{
-  row.querySelector('.choose').onclick=()=>chooseTrack(i);
+  row.onclick=e=>{if(!e.target.closest('.listen'))chooseTrack(i)};
   row.querySelector('.listen').onclick=()=>{
-    if(row.querySelector('.listen').getAttribute('aria-pressed')==='true'){stopPreview();return}
+    if(row.querySelector('.listen').getAttribute('aria-pressed')==='true'){
+     previewStopped=true;stopPreview();return;
+    }
     chooseTrack(i,true);
@@ -1226,7 +2428,7 @@
 for(const id of ['albumV','albumO'])$(id).onclick=()=>{
-  stopPreview();vocal=id==='albumV';if(identity()!==loadedKey)releaseTrack();updatePicker();
+  if(vocal===(id==='albumV')){wakeMenu();return}
+  stopPreview();vocal=id==='albumV';releaseTrack();updatePicker();
+  previewStopped=false;switchSound('open');wakeMenu();
 };
-document.querySelectorAll('[data-cut]').forEach(b=>b.onclick=()=>{stopPreview();cut=b.dataset.cut;updatePicker()});
-document.addEventListener('visibilitychange',()=>{if(document.hidden&&state==='title')stopPreview()});
-addEventListener('pagehide',()=>{if(state==='title')stopPreview()});
+document.querySelectorAll('[data-cut]').forEach(b=>b.onclick=()=>{cut=b.dataset.cut;updatePicker()});
 function playSong(at){
@@ -1239,2 +2441,3 @@
   }
+  runSource={src,fade};
   src.start(at,offset,SONG_LEN);
@@ -1253,13 +2456,158 @@
 try{setTiming(parseInt(localStorage.getItem('shapeup.adjust')??localStorage.getItem('shape-up-timing-offset-ms'),10)||0)}catch(e){setTiming(0)}
-$('openTiming').onclick=()=>{$('timingDialog').showModal()};
+$('openTiming').onclick=()=>{$('tapTest').textContent=tr(muted?'音を出して8回タップ':'♪ タップで音ズレを測る');$('timingDialog').showModal();switchSound('open')};
+$('timingDialog').onclose=()=>{clearMeter();switchSound('close')};
+// Optional ear-to-thumb calibration. Eight distinct clicks, no visual
+// metronome that would bias the listening test, explicit confirmation.
+let meter=null,calRequest=0;
+function clearMeter(resume=true){
+ calRequest++;
+ if(meter){
+  clearTimeout(meter.expiry);
+  for(const node of meter.nodes){try{node.stop()}catch{}}
+ }
+ meter=null;
+ $('tapTest').hidden=false;$('meterPanel').hidden=true;
+ if(resume)syncTheme();
+}
+function calibrationDone(){
+ const m=meter;
+ if(!m||m.done)return;
+ m.done=true;clearTimeout(m.expiry);
+ m.nodes.forEach(src=>{try{src.stop()}catch{}});
+ const sorted=m.offsets.slice().sort((a,b)=>a-b);
+ const mid=(sorted[3]+sorted[4])*.5;
+ const consistent=sorted.filter(x=>Math.abs(x-mid)<54);
+ $('beatPad').hidden=true;
+ if(sorted.length!==8||consistent.length<6||Math.abs(mid)>200){
+  $('meterMsg').textContent=tr('音に合わせてもう一度試そう');
+  return;
+ }
+ const delta=Math.round(mid/10)*10;
+ $('meterMsg').textContent=tr('おすすめの補正')+'  '+(delta>0?'+':'')+delta+' ms';
+ const set=$('setMeasured');set.textContent=tr('補正を使う');set.hidden=false;
+ set.onclick=()=>{setTiming(delta);clearMeter()};
+}
+function calibrationTap(e){
+ if(!meter||meter.done||!Number.isFinite(meter.at))return;
+ const m=meter;
+ const t=heardTime(e.timeStamp)-m.at, index=Math.round(t/m.period);
+ if(index<0||index<=m.last||index>=m.nodes.length)return;
+ const error=(t-index*m.period)*1000;
+ if(Math.abs(error)>245)return;
+ m.last=index;m.offsets.push(error);
+ $('tapDots').children[m.offsets.length-1].className='filled';
+ if(m.offsets.length===8)calibrationDone();
+}
+async function startMeter(){
+ clearMeter(false);
+ const request=calRequest;
+ meter={offsets:[],last:-1,nodes:[],period:.6};
+ const m=meter;
+ $('meterPanel').hidden=false;$('tapTest').hidden=true;$('setMeasured').hidden=true;
+ $('beatPad').hidden=false;
+ $('tapDots').innerHTML='<i></i>'.repeat(8);
+ $('meterMsg').textContent=tr('音に合わせて8回タップ');
+ stopPreview();
+ try{
+  initAudio();
+  if(muted)toggleMute();
+  await AC.resume();
+  if(request!==calRequest||!$('timingDialog').open)return;
+  m.at=AC.currentTime+.48;
+  for(let i=0;i<17;i++){
+   const at=m.at+i*m.period;
+   const osc=AC.createOscillator(),gain=AC.createGain();
+   osc.frequency.setValueAtTime(1070,at);osc.frequency.exponentialRampToValueAtTime(764,at+.024);
+   gain.gain.setValueAtTime(0,at);gain.gain.linearRampToValueAtTime(.26,at+.002);
+   gain.gain.exponentialRampToValueAtTime(.0001,at+.117);
+   osc.connect(gain);gain.connect(sfxGain);osc.start(at);osc.stop(at+.14);m.nodes.push(osc);
+  }
+  m.expiry=setTimeout(calibrationDone,11050);
+ }catch{calibrationDone()}
+}
+$('tapTest').onclick=$('testAgain').onclick=startMeter;
+$('beatPad').addEventListener('pointerdown',e=>{if(e.button===0){e.preventDefault();calibrationTap(e)}});
+$('beatPad').onclick=e=>{if(e.detail===0)calibrationTap(e)};
+$('timingDialog').addEventListener('keydown',e=>{
+ if(meter&&!meter.done&&e.code==='Space'){e.preventDefault();if(!e.repeat)calibrationTap(e)}
+});
+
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
@@ -1279,3 +2627,3 @@
    点同士を補間するだけで ●→■/▲/★ の変形アニメーションになる。 */
-var SHAPE_PTS = 20;
+var SHAPE_PTS = 60;
 function resampleClosed(verts) {
@@ -1370,6 +2718,6 @@
   g.save();
-  g.translate(cx - r * 0.42, cy - r * (type === "slide" ? 0.18 : 0.52));
+  g.translate(cx - r * (type==="slide"?.21:.37), cy - r * (type==="slide"?.13:.51));
   g.rotate(-0.6);
   g.fillStyle = type === "hold" ? hexA(C_GOLD, 0.75) : hexA(C_MILK, 0.85);
-  g.beginPath(); g.ellipse(0, 0, r * 0.20, r * 0.09, 0, 0, Math.PI * 2); g.fill();
+  g.beginPath(); g.ellipse(0, 0, r * (type==="slide"?.115:.16), r * .065, 0, 0, Math.PI * 2); g.fill();
   g.restore();
@@ -1443,6 +2791,6 @@
 var difficulty = "normal";
-var approach = 2.15; // ノーツが奥から近づいてくる秒数（変形と接近を見せるため少し長め）
+
 var chart = [];
 var startAt = 0;
-var score, combo, maxCombo, counts, gauge, feverUntilBeat, lastBeat, missSpeechAt;
+var score, combo, maxCombo, counts, gauge, feverFromBeat, feverUntilBeat, feverVisualUntilBeat, lastBeat, missSpeechAt;
 var shapeHits, shapeTotals, shapeLevel, maxShapeLevel, lastSection;
@@ -1453,8 +2801,2 @@
 
-var SECTIONS = [
-  { at: 0,   type: "tap",   html: '<span class="quote">ぽん「いくよっ！」</span> <span class="g" style="color:' + C_PINK + '">●</span> <b>タップ！</b>', say: "●をタップだよ〜" },
-  { at: 40,  type: "hold",  html: '<span class="quote">とろん「もうちょっと〜」</span> <span class="g">■</span> <b>しっぽまで長押し！</b>', say: "■は長押し！しっぽが届くまで" },
-  { at: 80,  type: "slide", html: '<span class="quote">すい「こっちだよっ」</span> <span class="g" style="color:' + C_MINT + '">▲</span> <b>移動先でタップ！</b>', say: "▲は隣へ動くよ、追って！" },
-  { at: 120, type: "star",  html: '<span class="quote">きらり「おまけっ☆」</span> <span class="g" style="color:' + C_GOLD + '">★</span> <b>判定ひろめ＋ボーナス！</b>', say: "★は判定ひろいよ〜" }
-];
 
@@ -1468,14 +2810,3 @@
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
@@ -1484,22 +2815,47 @@
 
-function laneCenterX(lane) { return geo.x0 + geo.laneW * (lane + 0.5); }
-function clamp01(x) { return Math.max(0, Math.min(1, x)); }
-/* 遠近: p=0 が奥（消失点付近）、p=1 が手前（ターゲット）。
-   位置は後半ほど速く迫り、大きさも後半でぐっと育つ。 */
-function depthT(p) { return Math.pow(clamp01(p), 1.35); }
-function laneXAt(lane, t) {
-  var topX = geo.vpX + (lane - 1.5) * geo.laneW * 0.245;
-  var bottomX = geo.x0 + geo.laneW * (lane + 0.5);
-  return topX + (bottomX - topX) * t;
+function clamp01(x){return Math.max(0,Math.min(1,x))}
+// The audio graph runs ahead of the listener. Map the output position to the
+// same monotonic clock as input events and display frames. The master
+// DynamicsCompressorNode also holds six milliseconds of audio internally.
+const mixAhead=.006;
+let outputGap=NaN,measuredAt=-1e6,lastClock=-1;
+function readGap(ac,wall,rendered){
+ const fallback=(ac.baseLatency||0)+(ac.outputLatency||0);
+ let lag=Number.isFinite(fallback)?Math.min(.55,Math.max(0,fallback)):0;
+ if(typeof ac.getOutputTimestamp==='function'){
+  try{
+   const p=ac.getOutputTimestamp(),age=(wall-p.performanceTime)/1000;
+   const delta=rendered-(p.contextTime+age);
+   if(p.contextTime>0&&p.performanceTime>0&&age>=-.055&&age<.22&&delta>=-.005&&delta<.55)
+     lag=Math.max(0,delta);
+  }catch{}
+ }
+ return lag;
 }
-function posFor(lane, p) {
-  var t = depthT(p);
-  return {
-    x: laneXAt(lane, t),
-    y: geo.vpY + (geo.hitY - geo.vpY) * t,
-    scale: 0.30 + 0.70 * Math.pow(clamp01(p), 1.45),
-    t: t
-  };
+function heardTime(stamp){
+ const wall=performance.now(),raw=AC.currentTime;
+ if(AC.state==='running'&&wall-measuredAt>7){
+  const sample=readGap(AC,wall,raw);
+  // Filter the render quantum jitter without accumulating error over a song.
+  if(!Number.isFinite(outputGap))outputGap=sample;
+  else outputGap+=Math.min(.004,Math.max(-.004,(sample-outputGap)*.16));
+  measuredAt=wall;
+ }
+ const now=Math.max(lastClock,raw-(Number.isFinite(outputGap)?outputGap:0)-mixAhead);
+ lastClock=now;
+ if(stamp>1e12)stamp-=performance.timeOrigin;
+ const age=(wall-stamp)/1000;
+ return now-(stamp>0&&age>=0?age:0);
+}
+function songTime(stamp){
+ return AC?heardTime(stamp)-startAt-offsetMs/1000:-99;
+}
+let prevFrame=0,frameSpan=1000/60;
+function drawAhead(ts){
+ if(!Number.isFinite(ts))return 0;
+ const delta=ts-prevFrame;prevFrame=ts;
+ if(delta>5&&delta<35)frameSpan+=.1*(delta-frameSpan);
+ return Math.min(.018,Math.max(0,(ts+frameSpan-performance.now())/1000));
 }
-function songTime() { return AC ? AC.currentTime - startAt - offsetMs/1000 : -99; }
+
 function beatNowOf(now) { return (now - FIRST_BEAT) / BEAT; }
@@ -1507,2 +2863,3 @@
 function resetStats() {
+  clearTimeout(finishTimer);setLife(lifeMax,true);
   resetPose();
@@ -1510,3 +2867,3 @@
   counts = { perfect: 0, great: 0, good: 0, miss: 0 };
-  gauge = 30; feverUntilBeat = -1; lastBeat = -99; missSpeechAt = -99;
+  gauge = 30; feverFromBeat = -1; feverUntilBeat = -1; feverVisualUntilBeat = -1; lastBeat = -99; missSpeechAt = -99;
   shapeHits = { tap: 0, hold: 0, slide: 0, star: 0 };
@@ -1516,4 +2873,4 @@
   rings = [];
-  lanePressAt = [-9e9, -9e9, -9e9, -9e9];
-  laneMissAt = [-9e9, -9e9, -9e9, -9e9];
+
+  stage.classList.remove("fever");
   updateHud();
@@ -1527,5 +2884,10 @@
 function updateHud() {
+  $("bonus").textContent=stage.classList.contains("fever")?"★ ×2.0":"★ ×1.0";
   for(const k of ["perfect","great","good","miss"])if($("l"+k).textContent!==String(counts[k]))$("l"+k).textContent=counts[k];
   scoreEl.textContent = String(Math.floor(score)).padStart(7, "0");
-  gaugeFill.style.width = Math.max(0, Math.min(100, gauge)) + "%";
+  // 表示だけの計算。ゲージ本体は判定の瞬間に譜面の拍で決まるので、ここでは触らない。
+  var shownGauge = gauge;
+  if (stage.classList.contains("fever")) shownGauge = (feverVisualUntilBeat - beatNowOf(songTime())) / 8 * 100;
+  else if (feverUntilBeat >= 0 && beatNowOf(songTime()) >= feverUntilBeat) shownGauge = 25;
+  gaugeFill.style.width = Math.max(0, Math.min(100, shownGauge)) + "%";
 }
@@ -1536,3 +2898,3 @@
   lastTimeLeftSec = remain;
-  timeLeftEl.textContent = "のこり " + Math.floor(remain / 60) + ":" + String(remain % 60).padStart(2, "0");
+  timeLeftEl.textContent = tr("のこり ") + Math.floor(remain / 60) + ":" + String(remain % 60).padStart(2, "0");
 }
@@ -1540,11 +2902,2 @@
 
-var bannerTimer = null;
-function showBanner(sec) {
-
-  document.getElementById("bannerText").innerHTML = sec.html;
-  drawMascotCanvas(document.getElementById("bannerMascot"), sec.type, false);
-  bannerEl.classList.add("show");
-  clearTimeout(bannerTimer);
-  bannerTimer = setTimeout(function () { bannerEl.classList.remove("show"); }, 1400);
-}
 
@@ -1558,3 +2911,3 @@
   if (lv > shapeLevel && announce) {
-    say("SHAPE UP! " + SHAPE_LEVELS[lv].glyph + " " + SHAPE_LEVELS[lv].name + "になった");
+    say("SHAPE UP! " + SHAPE_LEVELS[lv].glyph + " " + tr(SHAPE_LEVELS[lv].name) + tr("になった"));
     sfxShapeUp();
@@ -1575,3 +2928,3 @@
   document.getElementById("shapeNext").textContent =
-    next ? ("あと" + (next.combo - combo) + "コンボで " + next.glyph) : "さいしゅうけいたい ★";
+    next ? (tr("あと") + (next.combo - combo) + tr("コンボで ") + next.glyph) : tr("さいしゅうけいたい ★");
 }
@@ -1579,2 +2932,3 @@
 function startGame() {
+  endTheme();
   initAudio();
@@ -1584,6 +2938,8 @@
   stopAllSources();
-  approach = difficulty === "easy" ? 2.4 : 2.15;
-  keyDown.fill(false);pointerLanes={};
+
+  finger=null;lastHint=null;feedback=[];ripples=[];lastJudge=-10;
   chart = buildChart(difficulty);
-  $('resultRecord').textContent=active().name+" ／ "+labelMode()+" ／ "+(difficulty==='easy'?'かんたん':'ふつう');
+  runBestId=currentBestId(identity());bestCommitted=false;resultIsNewRecord=false;
+  document.getElementById("newRecord").hidden=true;
+  applyTrackText();
   chart.forEach(function (n) {
@@ -1593,6 +2949,3 @@
   });
-  SECTIONS.forEach((sec,i)=>{
-    const n=chart.find(v=>v.type===sec.type);
-    sec.at=i&&n?Math.max(0,n.time-1.15):0;
-  });
+
   resetStats();
@@ -1603,8 +2956,11 @@
   document.getElementById("resultOverlay").classList.remove("show");
-  document.getElementById("chipDiff").textContent = difficulty === "easy" ? "かんたん" : "ふつう";
+  clearResultFx();
+  document.getElementById("chipDiff").textContent = difficulty === "easy" ? tr("かんたん") : tr("ふつう");
   document.getElementById("chipCount").textContent = chart.length;
-  say("いくよ〜…");
+  say(tr("いくよ〜…"));
   stage.classList.add("ingame");
   state = "playing";
-  startAt = AC.currentTime + 4 * BEAT + 0.08;
+  switchSound('enter');
+  prevFrame=0;
+  startAt = AC.currentTime + Math.max(4 * BEAT + .62, lead - chart[0].time + .23);
   scheduleCues(startAt);
@@ -1642,83 +2998,31 @@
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
 
-function addScore(base) {
-  var fever = stage.classList.contains("fever");
-  score += (base + Math.min(combo, 50) * 10) * (fever ? 2 : 1);
-}
-function addGauge(kind) {
-  if (stage.classList.contains("fever")) return;
-  gauge += kind === "perfect" ? 1.1 : kind === "great" ? 0.75 : 0.45;  // 3分曲用にゆっくり溜まる
+// フィーバーの倍率・ゲージは入力時刻ではなくノーツ本来の拍で判定する。
+// 判定幅の中で早く/遅く叩いても、長押しを離すタイミングがずれても、
+// 同じ判定の並びなら必ず同じスコアになる（オールパーフェクト＝毎回満点）。
+function feverActiveFor(note) {
+  return note.beat > feverFromBeat && note.beat < feverUntilBeat;
+}
+function settleFever(note) {
+  // 終了拍を過ぎた最初のノーツの判定で、ゲージを25に戻してフィーバーを閉じる。
+  if (feverUntilBeat >= 0 && note.beat >= feverUntilBeat) { feverUntilBeat = -1; gauge = 25; }
+}
+function addScore(base, note) {
+  score += (base + Math.min(combo, 50) * 10) * (feverActiveFor(note) ? 2 : 1);
+}
+function addGauge(kind, note) {
+  if (feverActiveFor(note)) return;
+  gauge += Math.max(1,115/chart.length)*(kind === "perfect" ? 1.1 : kind === "great" ? 0.75 : 0.45);
   if (gauge >= 100) {
+    feverStart=songTime();
     gauge = 100;
-    feverUntilBeat = beatNowOf(songTime()) + 8;
+    feverFromBeat = note.beat;
+    feverUntilBeat = note.beat + 8;
+    feverVisualUntilBeat = feverUntilBeat;
     stage.classList.add("fever");
-    say("SHAPE UP TIMEだよ〜！");
+    say(tr("SHAPE UP TIMEだよ〜！"));
     sfxShapeUp();
@@ -1733,9 +3037,11 @@
   if (note.type === "slide") base += 200;                    // ▲追跡ボーナス
-  addScore(base);
-  addGauge(kind);
+  settleFever(note);
+  addScore(base, note);
+  addGauge(kind, note);
   reactTo(kind);
   showJudgment(kind);
-  spawnRing(note.lane, kind);
-  sfxHit(note.lane, kind === "perfect");
-  if (COMBO_LINES[combo]) say(COMBO_LINES[combo]);
+
+  sfxHit(note.type,kind);
+  if(combo%10===0&&lives<lifeMax){setLife(lives+1);sfxHit('restore')}
+  if (COMBO_LINES[combo]) say(tr(COMBO_LINES[combo]));
   updateShapeBadge(true);
@@ -1744,3 +3050,5 @@
 function judgeMiss(note, beatNow, label) {
-  laneMissAt[note.lane] = performance.now(); // バーだけ105ms色を変える
+  if(state!=='playing'||note.judged)return;
+  setLife(lives-1);
+  lastJudge=songTime(); // バーだけ105ms色を変える
   note.judged = true;
@@ -1749,9 +3057,10 @@
   combo = 0;
-  if (!stage.classList.contains("fever")) gauge = Math.max(0, gauge - 4);
+  settleFever(note);
+  if (!feverActiveFor(note)) gauge = Math.max(0, gauge - 4);
   reactTo("miss");
   showJudgment("miss", label || "MISS");
-  sfxMiss();
+  if(lives)sfxMiss();
   if (beatNow - missSpeechAt > 8) {
-    say(note.type === "hold" ? "■は、はなさないで…" :
-        note.type === "slide" ? "▲は移動先で叩くよ" : "あ…");
+    say(note.type === "hold" ? tr("■は、はなさないで…") :
+        note.type === "slide" ? tr("▲は左か右に１回すべらせよう") : tr("あ…"));
     missSpeechAt = beatNow;
@@ -1760,125 +3069,131 @@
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
+const guides={tap:['タップ','ぽん、とひと押し'],hold:['長押し','輪が満ちるまで押す'],slide:['横スライド','左か右に１回すべらせよう'],star:['上フリック','上にシュッと打ち上げる']};
+const hints={tap:'SPACE',hold:'SPACE 長押し',slide:'←  /  →',star:'↑'};
+const drill=$('drill'),steps=Object.keys(guides);
+let finger=null,step=0,stepTimer=0,feedback=[],ripples=[],lastHint=null,stepOK=false,lastJudge=-10;
+function updateStep(){
+ clearTimeout(stepTimer);finger=null;stepOK=false;
+ const type=steps[step];
+ $('stepCount').textContent=type?tr('練習   ')+(step+1)+' / 4':'READY!';
+ $('drillPic').hidden=!type;
+ $('drillPad').hidden=!type;
+ $('drillExit').textContent=type?tr('選曲にもどる'):tr('OK！  選曲にもどる');
+ $('drillMsg').textContent=type?tr(guides[type][1]):tr('4つとも成功！ 本番は形がリングの中央に来た瞬間に。');
+ $('drillName').textContent=type?tr(guides[type][0]):tr('いいかんじ！');
+ if(type){paintIcon($('drillPic'),type);$('drillPad').textContent=tr('ここで試す');drill.style.setProperty('--tint',jewels[type][0])}
+}
+$('practice').onclick=()=>{stopPreview();initAudio();if(AC.state==='suspended')AC.resume();step=0;updateStep();drill.showModal();switchSound('open')};
+drill.onclose=()=>{clearTimeout(stepTimer);finger=null;switchSound('close');syncTheme()};
+function drillHold(start){
+ const f=finger;
+ function frame(t){
+  if(finger!==f||!drill.open||stepOK)return;
+  const el=$('drillPic'),g=el.getContext('2d');
+  paintIcon(el,'hold');g.lineWidth=8;g.lineCap='round';g.strokeStyle='#72ffda';
+  g.beginPath();g.arc(115,115,109,-Math.PI/2,Math.PI*(Math.min(1,(t-start)/600)*2-.5));g.stroke();
+  requestAnimationFrame(frame);
+ }
+ requestAnimationFrame(frame);
 }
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
+function passStep(){
+ if(!drill.open||stepOK)return;
+ clearTimeout(stepTimer);stepOK=true;sfxHit(steps[step],'perfect');finger=null;
+ $('drillPad').textContent='★ OK!';stepTimer=setTimeout(()=>{step++;updateStep()},550);
+}
+function nextNote(){return chart.find(n=>!n.judged)}
+function gestureStart(id,x,y,stamp){
+ if(finger)return;
+ if(drill.open){
+  if(stepOK||step>=4)return;
+  const type=steps[step];finger={id,x,y,type};
+  if(type==='tap')passStep();
+  if(type==='hold'){drillHold( performance.now() );sfxHit('press');$('drillPad').textContent=tr('そのまま…');stepTimer=setTimeout(passStep,600)}
+  return;
+ }
+ if(state!=='playing')return;
+ const t=songTime(stamp);settle(t);if(state!=="playing")return;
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
+function gestureMove(id,x,y,stamp){
+ const f=finger;
+ if(!f||id!==f.id||f.done)return;
+ const dx=x-f.x,dy=y-f.y;
+ const ok=f.type==='slide'?Math.abs(dx)>=18&&Math.abs(dx)>=Math.abs(dy)*.78:f.type==='star'&&dy<=-18&&-dy>=Math.abs(dx)*.78;
+ if(!ok)return;
+ f.done=true;
+ if(drill.open){passStep();return}
+ if(state==='playing'&&!f.n.judged&&songTime(stamp)-f.at<=.21)hitOne(f.n,f.kind,Math.sign(dx));
+}
+function gestureEnd(id,cancel=false,stamp){
+ const f=finger;if(!f||f.id!==id)return;
+ finger=null;
+ if(drill.open){clearTimeout(stepTimer);paintIcon($('drillPic'),f.type);$('drillPad').textContent=tr(guides[f.type][1]);return}
+ if(state!=='playing'||f.n.judged)return;
+ if(f.n.holding){
+  if(songTime(stamp)>=f.n.endTime-.095)hitOne(f.n,f.kind);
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
+ if(n.type==='hold')addScore(500,n);
+ judgeHit(n,kind);
+ const t=songTime();
+ lastJudge=t;feedback.push({t,type:n.type,dx,kind});
+}
+function settle(t,pending=0){
+ const n=nextNote();if(!n)return;
+ if(n.holding){
+  if(t>=n.endTime)hitOne(n,n.headKind);
+  return;
+ }
+ const moving=finger?.n===n&&!finger.done;
+ if(!(n.grace>=t)&&t>n.time+winFor(n).good+pending&&(!moving||t>finger.at+.21+pending))judgeMiss(n,beatNowOf(t),'MISS');
 }
-canvas.addEventListener("pointerdown", function (e) {
+for(const area of [canvas,$('drillPad')]){
+ area.addEventListener('pointerdown',e=>{
+  if(e.button!==0)return;e.preventDefault();
+  try{area.setPointerCapture(e.pointerId)}catch{}
+  gestureStart(e.pointerId,e.clientX,e.clientY,e.timeStamp);
+ });
+ area.addEventListener('pointermove',e=>gestureMove(e.pointerId,e.clientX,e.clientY,e.timeStamp));
+ area.addEventListener('pointerup',e=>{gestureMove(e.pointerId,e.clientX,e.clientY,e.timeStamp);gestureEnd(e.pointerId,false,e.timeStamp)});
+ for(const evt of ['pointercancel','lostpointercapture'])area.addEventListener(evt,e=>gestureEnd(e.pointerId,true,e.timeStamp));
+ area.addEventListener('contextmenu',e=>e.preventDefault());
+}
+document.addEventListener('keydown',e=>{
+ if(e.repeat||$('timingDialog').open||$('cast').open)return;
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
+  gestureStart(k,geo.w/2,geo.h*.84,e.timeStamp);
+  if(k!=='Space')gestureMove(k,geo.w/2+(k==='ArrowLeft'?-32:k==='ArrowRight'?32:0),geo.h*.84-(k==='ArrowUp'?32:0),e.timeStamp);
+  return;
+ }
+ if(drill.open)return;
+ if(e.code==='KeyP'||e.code==='Escape'){if(state==='playing')pauseGame();else if(state==='paused')resumeGame()}
+ if(e.code==='KeyM')toggleMute();
+ if((e.code==='Space'||e.code==='Enter')&&state==='title'&&document.activeElement.tagName!=='BUTTON'){e.preventDefault();requestStart()}
 });
+document.addEventListener('keyup',e=>gestureEnd(e.code,false,e.timeStamp));
+document.addEventListener('visibilitychange',()=>{if(document.hidden&&state==='playing')pauseGame()});
 
 /* ---------------- update ---------------- */
-function update() {
+function update(pending=.023) {
   var now = songTime();
@@ -1886,5 +3201,6 @@
 
-  if (now < FIRST_BEAT) {
-    var c = Math.min(4,Math.ceil((FIRST_BEAT-now) / BEAT));
-    countdownEl.textContent = c >= 1 ? String(c) : "";
+  if (now < Math.min(FIRST_BEAT,chart[0].time-.5*BEAT)) {
+    var c = Math.ceil((FIRST_BEAT-now) / BEAT);
+    countdownEl.classList.toggle("ready",c>4);
+    countdownEl.textContent = c > 4 ? "READY" : String(c);
     countdownEl.classList.add("show");
@@ -1900,14 +3216,6 @@
 
-  /* 形の解禁バナー */
-  SECTIONS.forEach(function (sec, i) {
-    if (now >= sec.at && lastSection < i) {
-      lastSection = i;
-      showBanner(sec);
-      say(sec.say);
-    }
-  });
 
   if (stage.classList.contains("fever")) {
-    gauge = Math.max(0, (feverUntilBeat - beatNow) / 8 * 100);
-    if (beatNow >= feverUntilBeat) { stage.classList.remove("fever"); gauge = 25; say("ふぅ…"); }
+    // 演出の終了だけを画面更新で見る。スコア側のフィーバーは判定時に拍で閉じている。
+    if (beatNow >= feverVisualUntilBeat) { stage.classList.remove("fever"); say(tr("ふぅ…")); }
     updateHud();
@@ -1915,17 +3223,3 @@
 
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
+  settle(now,pending);if(state!=="playing")return;
   progressFill.style.width = Math.max(0, Math.min(100, now / SONG_LEN * 100)) + "%";
@@ -1936,241 +3230,368 @@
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
+ star:['#c699ff','#faf0ff','#ad6bff','#7234b5']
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
+// Each playable silhouette carries the gesture. It stays upright on every approach.
+function gem(k){
+ if(glass.has(k))return glass.get(k);
+ const pic=document.createElement('canvas');pic.width=pic.height=320;
+ const g=pic.getContext('2d'),[a,b,c,d]=jewels[k],ink='#251131';
+ g.translate(160,155);g.lineJoin=g.lineCap='round';
+ const p=new Path2D();
+ if(k==='tap')p.arc(0,0,94,0,tau);
+ if(k==='hold'){
+   p.moveTo(-69,51);p.lineTo(-69,-51);p.arc(0,-51,69,Math.PI,tau);
+   p.lineTo(69,51);p.arc(0,51,69,0,Math.PI);p.closePath();
+ }
+ if(k==='slide'||k==='star'){
+   const pts=k==='slide'?
+   [[-124,0],[-51,-75],[-51,-37],[51,-37],[51,-75],[124,0],[51,75],[51,37],[-51,37],[-51,75]]:
+   [[0,-115],[99,-15],[49,-15],[49,91],[-49,91],[-49,-15],[-99,-15]];
+   pts.forEach(([x,y],i)=>i? p.lineTo(x,y):p.moveTo(x,y));p.closePath();
+ }
+ function line(path,col,w){g.strokeStyle=col;g.lineWidth=w;g.stroke(path)}
+ g.save();g.translate(0,9);g.shadowBlur=21;g.shadowColor=a;
+ line(p,ink,31);line(p,d,19);g.fillStyle=d;g.fill(p);g.restore();
+ line(p,ink,26);line(p,'#fff9f1',15);
+ const fill=g.createLinearGradient(0,-105,0,108);
+ for(const [q,v] of [[0,b],[.24,a],[.5,c],[.8,a],[1,b]])fill.addColorStop(q,v);
+ g.fillStyle=fill;g.fill(p);line(p,a,5);
+ if(k==='tap'){
+   // Raised fingertip surrounded by three little contact rays.
+   const hand=new Path2D('M-28 28 L-28 -32 C-28 -51 -1 -51 -1 -32 L-1 -6 Q11 -14 20 -3 Q32 -7 39 5 Q59 4 59 24 Q60 41 46 60 Q43 66 34 66 L-10 66 Q-18 66 -27 56 L-59 24 C-72 7 -53 -9 -40 4 Z');
+   g.fillStyle='#fffdf4';line(hand,'#550e39',18);g.fill(hand);
+   line(new Path2D('M-14 -62 v-11 M-46 -43 l-13 -7 M17 -43 l12 -9'),'#550e39',11);
+ }else if(k==='hold'){
+   // Long mint key and a bold constant label, with a progress arc during input.
+   for(let y of [-57,57]){
+     line(new Path2D('M-38 '+y+' h76'),'#104651',14);
+     line(new Path2D('M-23 '+y*1.4+' h46'),'#ffffffeb',9);
+   }
+   const band=new Path2D('M-67 -32 H67 Q86 -32 86 -12 V12 Q86 32 67 32 H-67 Q-86 32 -86 12 V-12 Q-86 -32 -67 -32Z');
+   line(band,'#e4fff5',7);g.fillStyle='#103446';g.fill(band);
+   g.fillStyle='#f4fff9';g.textAlign='center';g.font='1000 53px Arial,sans-serif';g.fillText('HOLD',0,19,150);
+ }else{
+   const mark=new Path2D(k==='slide'?'M-85 0 H85 M-56 -29 L-85 0 L-56 29 M56 -29 L85 0 L56 29':'M0 -73 V56 M-44 -29 L0 -73 L44 -29');
+   line(mark,k==='slide'?'#592114':'#371569',23);
+ }
+ glass.set(k,pic);return pic;
+}
+function jelly(g,k,x,y,r,angle=0){
+ g.save();g.translate(x,y);g.rotate(angle);
+ g.drawImage(gem(k),-1.6*r,-1.55*r,r*3.2,r*3.2);g.restore();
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
  }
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
+ }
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
+ jelly(g,k,c.width/2,c.height*.49,c.width*(k==='tap'?.416:.361));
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
+ const width=Math.min(w*.447,h*.384), level=Math.abs(side);
+ const dx=width*s;
+ const dy=level===0?-.353*h:level===1?-(s<0?.103:.178)*h:level===2?-.004*h:.129*h;
+ const length=Math.hypot(dx,dy);
+ // All seven paths meet the bright ellipse exactly one beat before center.
+ // Bend outside the hoop, then travel the last beat at a constant speed.
+ const u=clamp01((delta-BEAT)/(lead-BEAT));
+ const bend=reducedMotion?0:Math.sin(u*Math.PI)*(.061+.013*(i%4))*(i%3===0?-1:1);
+ const angle=Math.atan2(dy,dx)+bend;
+ const rim=r/Math.hypot(Math.cos(angle),Math.sin(angle)*260/218);
+ const d=delta<=BEAT?rim*clamp01(delta/BEAT):rim+(length-rim)*u;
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
+const cursorPath=new Path2D('M20 36V15a5 5 0 0 1 10 0v14c2-5 9-4 9 1 3-4 9-2 9 2 4-3 9-1 9 4v5q0 10-8 17H28L10 38c-4-6 1-11 6-6l4 4Z');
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
+  lastHint=stateKey;paintIcon($('cueIcon'),k);$('cueIcon').style.visibility=n?'visible':'hidden';
+  stage.style.setProperty('--tint',c);
+  $('cueMain').textContent=!n?'FINISH!':held?tr('そのまま！'):tr(guides[k][0])+(language==='en'?'!':'！');
+  const hint=k==='slide'?tr('左か右に１回すべらせる'):k==='star'?tr('中央に来たら上へシュッ'):k==='tap'?tr('中央に来たら１回押す'):tr('中央に来たら押し続けよう');
+  const after=held&&chart[chart.indexOf(n)+1];
+  $('cueHelp').textContent=!n?tr('おつかれさま！'):held?tr('輪が満ちたら離す')+(after?tr('　次は')+tr(guides[after.type][0]):''):hint+(matchMedia('(pointer:coarse)').matches?'':'  ・  '+tr(hints[k]));
+  for(const v of legend)v.parentNode.classList.toggle('lit',!!n&&k===v.dataset.key);
+ }
+ g.save();g.globalAlpha=.97+pulse*.03;
+ g.drawImage(hoop,cx-r0,cy-r0,2*r0,2*r0);g.restore();
+ const accent=1-clamp01(dt/BEAT);
+ if(n){
+  g.save();
+  oval(g,cx,cy,r*.341,r*.341,c+'1a','#ffe3f3a1',r*.013);
+  g.setLineDash([r*.04,r*.055]);
+  oval(g,cx,cy,r*.38,r*.38,null,'#ffc3e578',r*.014);
+  g.restore();
+  shine(g,cx,cy,r*(.055+.025*pulse),'#ffbfdbe6');
+  if(!held&&dt<BEAT){
+   const glow=clamp01(1-Math.abs(dt)/.085);
+   const a=r*(.377+.36*(1-accent));
+   oval(g,cx,cy,a,a,null,hexA('#fffada',.18+.8*accent),r*(.024+glow*.025));
+   if(glow>0)oval(g,cx,cy,r*.445,r*.445,null,hexA(c,glow*.94),r*.028);
+  }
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
+  const size=.245+.054*clamp01((gap-.24)/.39);
+  const radius=r*(.135+(size-.135)*u*u)*(v.holding?.91:1)*(v.type==='tap'?1:.938);
+  const front=i===first||held&&i===first+1;
+  g.save();
+  g.globalAlpha=clamp01(u/.08)*(front?1:Math.max(.53,.87-(i-first)*.057));
+  trail(g,i,v.type,delta,w,h,r,front);
+  // Keep the silhouette distinct where its path crosses the bright hoop.
+  oval(g,x,y,radius*1.07,radius*1.07,'#230922b3');
+  if(front&&!v.holding&&delta>.08){
+   g.save();g.globalAlpha*=clamp01((delta-.08)/.13);
+   const rim=radius*(v.type==='tap'?1.21:1.49);oval(g,x,y,rim,rim,null,'#fff6eddb',Math.max(1.3,r*.016));
+   shine(g,x+rim*.7,y-rim*.71,radius*.305,'#fff8dd');
+   g.restore();
   }
+  jelly(g,v.type,x,y,radius);
+  g.restore();
+ }
+ if(held){
+  const amount=clamp01((now-n.time)/Math.max(.01,n.endTime-n.time));
+  g.save();g.lineCap='round';g.beginPath();g.arc(cx,cy,r*.465,-tau/4,tau*(amount-.25));
+  g.lineWidth=.074*r;g.strokeStyle='#8effe6';g.shadowColor='#19e5a7';g.shadowBlur=10;g.stroke();g.restore();
+ }
+ // Show the same motion on the thumb pad well before the note lands.
+ const padY=h*.844;
+ if(n){
+  const moving=k==='slide'||k==='star',sx=k==='slide',sy=k==='star';
+  // Match the demonstration to the actual note, including pickups.
+  const phase=reducedMotion?.4:clamp01((.125-dt)/.235);
+  const v=phase*phase*(3-2*phase);
+  const reach=sx?(first%2?1:-1)*v*.465:0;
+  const rise=sy?(.09-.29*v):0;
+  g.save();g.translate(cx,padY);
+  g.lineCap=g.lineJoin='round';
+  if(moving){
+   g.save();
+   if(sy)g.rotate(-Math.PI/2);
+   const len=r*(sy?.25:.79);
+   const start=sy?-r*.17:-len;
+   g.strokeStyle='#190c35a6';g.lineWidth=r*.13;
+   g.beginPath();g.moveTo(start,0);g.lineTo(len,0);g.stroke();
+   g.strokeStyle=c;g.lineWidth=r*.021;g.stroke();
+   for(const dir of (sx?[1,-1]:[1])){
+    g.save();g.scale(dir,1);
+    for(let i=0;i<2;i++){
+     const tip=len-i*r*.119;
+     g.beginPath();g.moveTo(tip-.078*r,-r*.088);g.lineTo(tip,0);g.lineTo(tip-.078*r,r*.088);
+     g.strokeStyle='#280e36';g.lineWidth=.09*r;g.stroke();
+     g.strokeStyle=i?c:'#fff6e9';g.lineWidth=.048*r;g.stroke();
+    }
+    g.restore();
+   }
+   g.restore();
+  }
+  if(moving&&!reducedMotion)g.globalAlpha=.78+.22*accent;
+  const press=held||!!finger||(!moving&&!reducedMotion&&Math.abs(dt)<.048);
+  const pr=r*(press?.127:.153);
+  g.translate(reach*r,rise*r);
+  g.shadowColor=c;g.shadowBlur=11+10*accent;
+  if(!moving){
+   oval(g,0,0,r*.33,r*.158,'#180e3f9f',c,2);
+   oval(g,0,0,r*.263,r*.12,c+'84','#ffeef7',1);
+  }
+  oval(g,0,0,pr,pr*.72,c,'#fffbe8',1.8);
+  g.shadowBlur=0;
+  g.scale(r/213,r/213);g.translate(-26,-18);
+  g.strokeStyle='#30143c';g.lineWidth=8;g.stroke(cursorPath);
+  g.fillStyle='#fff7ea';g.fill(cursorPath);
+  g.restore();
+ }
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
+function frame(ts){
+ requestAnimationFrame(frame);
+ if(state!=="playing")return;
+ // A frame stall can leave a valid touch in the input queue. Defer automatic
+ // misses for this frame only. An actual input still uses its own timestamp
+ // and the unchanged judgment windows.
+ const dt=prevFrame?(ts-prevFrame)/1000:0;
+ update(dt>.08?Math.min(.38,dt):.023);
+ const t=songTime()+drawAhead(ts),beat=beatNowOf(t);
+ ctx.clearRect(0,0,geo.w,geo.h);drawPulse(t,beat);
 }
@@ -2179,4 +3600,31 @@
 /* ---------------- finish / pause / title ---------------- */
-function finishGame() {
-  state = "finished";
+function finishGame(failed=false) {
+  if(state!=="playing")return;
+  state="finished";finger=null;
+  if(failed){stopRun();sfxHit('out')}
+  if(!muted)themeBuffer(failed?5:4).catch(()=>{});
+  renderResult(failed);
+  finishTimer=setTimeout(function () {
+    if(state!=='finished')return;
+    stage.classList.remove("ingame");$('resultOverlay').classList.add("show");$('resultOverlay').scrollTop=0;playResultFx(failed);switchSound(failed?'fail':'clear');syncTheme();
+  },500);
+}
+function setOutcomeText(failed){
+  var outcome=$('outcome'),text=failed?'GAME OVER':'RESULT';
+  outcome.parentElement.setAttribute('aria-label',text);
+  outcome.innerHTML=text.split('').map(function(ch,i){
+    return ch===' ' ? '<span class="outcome-space"></span>'
+      : '<span class="outcome-letter" style="--i:'+i+'">'+ch+'</span>';
+  }).join('');
+}
+function renderResult(failed){
+  const result=$('resultOverlay');
+  result.classList.toggle('failed',failed);
+  setOutcomeText(failed);
+  $('rank').hidden=failed;
+  const played=counts.perfect+counts.great+counts.good+counts.miss;
+  const fullCombo=!failed&&counts.miss===0&&played===chart.length&&played>0;
+  result.classList.toggle('duet',fullCombo);
+  const reachedCounts={tap:0,hold:0,slide:0,star:0};
+  if(failed)for(const v of chart)if(v.judged)reachedCounts[v.type]++;
   countdownEl.classList.remove("show");
@@ -2184,20 +3632,24 @@
   stage.classList.remove("fever");
-  var total = chart.length || 1;
+  var total = (failed?played:chart.length) || 1;
   var acc = (counts.perfect + counts.great * 0.7 + counts.good * 0.4) / total * 100;
   var rank = acc >= 95 ? "S" : acc >= 85 ? "A" : acc >= 70 ? "B" : "C";
-  $("lastPose").className="sprite "+(counts.miss===0?"fever":rank==="S"?"perfect":rank==="A"?"great":"good");
-  $("award").textContent=counts.perfect===total?"ALL PERFECT!":counts.miss===0?"FULL COMBO!":"";
+  $("lastPose").className="sprite "+(failed?"miss":counts.miss===0?"fever":rank==="S"?"perfect":rank==="A"?"great":"good");
+  $("award").textContent=failed?tr("ライフ 0　・　")+played+" / "+chart.length+tr(" ノーツ"):counts.perfect===total?"ALL PERFECT!":counts.miss===0?"FULL COMBO!":"";
   var rankEl = document.getElementById("rank");
-  rankEl.textContent = rank;
+  rankEl.textContent = failed?"":rank;
   rankEl.className = "rank " + rank.toLowerCase();
   document.getElementById("resultScore").textContent = String(Math.floor(score)).padStart(7, "0");
+  document.getElementById("newRecord").hidden = failed || !commitBest(Math.floor(score), rank);
   document.getElementById("resultComment").textContent =
-REMOVED_NAME_LINE
-    rank === "A" ? "形の読み分け、ばっちりだったよ〜" :
-    rank === "B" ? "いい感じ。▲の移動先、見えてきた？" :
-                   "おつかれさま…プリン食べよ";
+    fullCombo ? tr("最高のハイタッチ！") :
+    mainAct==='day' ? tr(failed?"次は一緒に決めよう！":rank==="S"?"やったー！ 大勝利！":rank==="A"?"リズムぴったり！":rank==="B"?"いいね、もうひと踊り！":"おつかれ！ また遊ぼっ！") :
+    failed ? tr("あと一回、いっしょにやろ？") :
+    rank === "S" ? tr("びっくりして目が覚めた…！") :
+    rank === "A" ? tr("形の読み分け、ばっちりだったよ〜") :
+    rank === "B" ? tr("いい感じ。横スライド、慣れてきた？") :
+                   tr("おつかれさま…プリン食べよ");
   var reached = SHAPE_LEVELS[maxShapeLevel];
   document.getElementById("resultShape").innerHTML =
-    '到達 SHAPE Lv.' + (maxShapeLevel + 1) + ' <span class="glyph">' + reached.glyph + "</span> " +
-    reached.name;
+    tr('到達 SHAPE Lv.') + (maxShapeLevel + 1) + ' <span class="glyph">' + reached.glyph + "</span> " +
+    tr(reached.name);
   document.getElementById("stPerfect").textContent = counts.perfect;
@@ -2210,14 +3662,85 @@
     ["tap", "hold", "slide", "star"].map(function (type) {
-      return '<div class="cell"><canvas class="result-mascot" data-type="' + type +
-        '" width="128" height="128" role="img" aria-label="' + TYPE_GLYPH[type] + TYPE_MASCOT[type] + '"></canvas>' +
-        '<div class="name">' + TYPE_MASCOT[type] + '</div>' +
-        '<div class="count">' + shapeHits[type] + " / " + shapeTotals[type] + "</div></div>";
+      return '<div class="cell shape-' + type + '"><span class="shape-figure"><canvas class="result-mascot" data-type="' + type +
+        '" width="128" height="128" role="img" aria-label="' + TYPE_GLYPH[type] + tr(TYPE_MASCOT[type]) + '"></canvas>' +
+        '<span class="shape-mark" aria-hidden="true">' + TYPE_GLYPH[type] + '</span></span>' +
+        '<div class="name">' + tr(TYPE_MASCOT[type]) + '</div>' +
+        '<div class="count">' + shapeHits[type] + " / " + (failed?reachedCounts[type]:shapeTotals[type]) + "</div></div>";
     }).join("");
   Array.prototype.forEach.call(document.querySelectorAll(".result-mascot"), function (c) {
-    drawMascotCanvas(c, c.getAttribute("data-type"), true);
+    paintIcon(c,c.dataset.type);
   });
-  say(rank === "S" || rank === "A" ? "やったね〜♪" : "おつかれさま〜");
-  setTimeout(function () {
-    if (state === "finished"){stage.classList.remove("ingame");document.getElementById("resultOverlay").classList.add("show");}
-  }, 500);
+  say(rank === "S" || rank === "A" ? tr("やったね〜♪") : tr("おつかれさま〜"));
+}
+/* Result motion: shape confetti + score count-up on clear, then shapes keep
+   falling gently; on game over shapes sink slowly through the dim instead.
+   Mascot hop/bob / rank stamp / wilt / dim are CSS keyed on .show.
+   The looping shapes live until clearResultFx() on leaving the result. */
+var resultFxTimer=0,resultCountRaf=0;
+function clearResultFx(){
+  clearTimeout(resultFxTimer);
+  cancelAnimationFrame(resultCountRaf);
+  document.getElementById("resultFx").textContent="";
+}
+function playResultFx(failed){
+  var layer=document.getElementById("resultFx");
+  layer.textContent="";
+  clearTimeout(resultFxTimer);
+  cancelAnimationFrame(resultCountRaf);
+  if(reducedMotion)return;
+  var types=["tap","hold","slide","star"];
+  if(failed){
+    for(var i=0;i<15;i++){
+      var type=types[i%4],p=document.createElement("i");
+      p.className="sink";
+      p.textContent=TYPE_GLYPH[type];
+      p.style.left=(Math.random()*98)+"%";
+      p.style.color=TYPE_COLOR[type];
+      p.style.fontSize=(12+Math.random()*15+(type==="star"?4:0))+"px";
+      p.style.setProperty("--sway",((Math.random()*2-1)*5)+"vw");
+      p.style.setProperty("--rot",((Math.random()*2-1)*160)+"deg");
+      var sinkDur=13+Math.random()*9;
+      p.style.animationDuration=sinkDur+"s";
+      p.style.animationDelay=(-Math.random()*sinkDur)+"s";
+      layer.appendChild(p);
+    }
+    return;
+  }
+  for(var i=0;i<46;i++){
+    var type=types[i%4],p=document.createElement("i");
+    p.textContent=TYPE_GLYPH[type];
+    p.style.left=(Math.random()*98)+"%";
+    p.style.color=TYPE_COLOR[type];
+    p.style.fontSize=(13+Math.random()*17+(type==="star"?5:0))+"px";
+    p.style.setProperty("--sway",((Math.random()*2-1)*9)+"vw");
+    p.style.setProperty("--rot",((Math.random()*2-1)*540)+"deg");
+    p.style.animationDuration=(2.5+Math.random()*1.4)+"s";
+    p.style.animationDelay=(Math.random()*.9)+"s";
+    layer.appendChild(p);
+  }
+  for(var j=0;j<16;j++){
+    var dtype=types[j%4],q=document.createElement("i");
+    q.className="drift";
+    q.textContent=TYPE_GLYPH[dtype];
+    q.style.left=(Math.random()*98)+"%";
+    q.style.color=TYPE_COLOR[dtype];
+    q.style.fontSize=(11+Math.random()*13+(dtype==="star"?4:0))+"px";
+    q.style.setProperty("--sway",((Math.random()*2-1)*7)+"vw");
+    q.style.setProperty("--rot",((Math.random()*2-1)*360)+"deg");
+    var driftDur=9+Math.random()*7;
+    q.style.animationDuration=driftDur+"s";
+    q.style.animationDelay=(-Math.random()*driftDur)+"s";
+    layer.appendChild(q);
+  }
+  /* Confetti is one-shot; the drift shapes keep falling. */
+  resultFxTimer=setTimeout(function(){
+    Array.prototype.forEach.call(layer.querySelectorAll("i:not(.drift)"),function(n){n.remove()});
+  },5200);
+  var el=document.getElementById("resultScore"),target=Math.floor(score),t0=performance.now();
+  el.textContent="0000000";
+  var tick=function(now){
+    var u=Math.min(1,(now-t0)/1150),e=1-Math.pow(1-u,3);
+    el.textContent=String(Math.floor(target*e)).padStart(7,"0");
+    if(u<1)resultCountRaf=requestAnimationFrame(tick);
+  };
+  resultCountRaf=requestAnimationFrame(tick);
 }
@@ -2225,4 +3748,6 @@
   if (state !== "playing" || !AC) return;
+  if(finger?.n&&!finger.n.judged)finger.n.suspended=true;
+  finger=null;
   state = "paused";
-  AC.suspend();
+  switchSound('pause');AC.suspend();
   document.getElementById("pauseOverlay").classList.add("show");
@@ -2233,5 +3758,18 @@
   state = "playing";
-  AC.resume();
+  const n=nextNote();
+  if(n?.suspended){
+   delete n.suspended;
+   if(n.holding){
+    n.holding=false;
+    n.grace=songTime()+.28;
+    if(n.endTime<=n.grace)n.endTime=n.grace;
+    showJudgment("hold",tr("もう一度押す"));
+    lastJudge=songTime();
+   }
+   else n.grace=songTime()+.25;
+  }
+  AC.resume();switchSound('resume');
 }
 function toTitle() {
+  endTheme();
   stopPreview();
@@ -2240,3 +3778,3 @@
   stage.classList.remove("ingame");
-  state = "title";
+  state = "title";previewStopped=false;switchSound('back');
   countdownEl.classList.remove("show");
@@ -2246,4 +3784,6 @@
   document.getElementById("resultOverlay").classList.remove("show");
+  clearResultFx();
   document.getElementById("titleOverlay").classList.add("show");
-  say("ねむいけど、かたち変えるよ…");
+  updatePicker();
+  say(tr("ねむいけど、かたち変えるよ…"));
   resetStats();
@@ -2252,3 +3792,3 @@
 function toggleMute() {
-  muted = !muted;
+  muted = !muted;if(!muted)previewStopped=false;
   if (master) master.gain.value = muted ? 0 : 0.9;
@@ -2256,3 +3796,5 @@
   btn.textContent = muted ? "✕" : "♪";
-  btn.setAttribute("aria-label", muted ? "音を出す" : "音を消す");
+  btn.setAttribute("aria-label", muted ? tr("音を出す") : tr("音を消す"));
+  if(muted&&(previewSrc||rows.some(r=>r.querySelector('.listen').getAttribute('aria-pressed')==='true')))stopPreview();
+  syncTheme();
 }
@@ -2279,2 +3821,3 @@
   difficulty = btn.getAttribute("data-diff");
+  refreshBest();
 });
@@ -2282,9 +3825,11 @@
 Array.prototype.forEach.call(document.querySelectorAll(".mascot-canvas"), function (c) {
-  drawMascotCanvas(c, c.getAttribute("data-type"), false);
+  paintIcon(c,c.dataset.type);
 });
 Array.prototype.forEach.call(document.querySelectorAll(".result-mascot"), function (c) {
-  drawMascotCanvas(c, c.getAttribute("data-type"), true);
+  paintIcon(c,c.dataset.type);
 });
-updatePicker();
+installCast();
+setupLanguage();
 resetStats();
+connectMenus();
 </script>
```

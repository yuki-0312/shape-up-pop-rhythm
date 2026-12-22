# 紫藤すみれ版の再現手順

[デザインと判定の対応](sumire.md) ・ [7曲版の譜面仕様](vocal.md)

7曲版のテンプレートに適用する試作用の差分。main の index.html へは直接適用できない。ローカルの一時ディレクトリで前回の試作を組み立て、画面と判定演出を載せ替える。再生には前回と同じ4曲の原音が必要。ファイル名とハッシュは [vocal-source.md](vocal-source.md) に記載。

Git と Python 3 が入った環境で下のコードを /tmp/sumire.py として保存し、リポジトリのルートで `python3 /tmp/sumire.py /path/to/mp3-folder` を実行する。生成先と SHA-256 を表示する。配布用HTMLは1ファイルで、開いた後のネットワーク通信や追加ビルドは不要。

試作版 ShapeUp-Sumire.html の SHA-256 は `118c569d922494cd3efc66c307d62a010af226236f2ece5a3c97695e66f5c2a7`。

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
for src in ["trio-source.md","vocal-source.md","sumire-source.md"]:
    patch = block(src,"diff").encode()
    subprocess.run(["git","apply","--whitespace=nowarn","-"],input=patch,cwd=work,check=True)
h = (work/"index.html").read_text(encoding="utf-8")
songs = json.loads(block("vocal-charts.md","json"))
tags = []
for i,s in enumerate(songs):
    song = (audio/(s["name"]+".mp3")).read_bytes()
    tags.append('<script type="application/octet-stream" id="audio%d">'%i + base64.b64encode(song).decode() + '</script>')
h = h.replace("__CHART_DATA__",json.dumps(songs,ensure_ascii=False,separators=(",",":"))).replace("__SONG_TAGS__","\n".join(tags))
for pose in ["idle","perfect","great","good","miss","fever"]:
    png = (Path("assets/design")/("sumire-"+pose+".png")).read_bytes()
    h = h.replace("__SUMIRE_"+pose+"__",base64.b64encode(png).decode())
out = work/"ShapeUp-Sumire.html"
out.write_bytes(h.encode())
print(out,hashlib.sha256(h.encode()).hexdigest())
```

## ボーカル版からの差分

```diff
--- a/index.html
+++ b/index.html
@@ -8,517 +8,398 @@
 <title>SHAPE UP! ぽっぷ☆リズム</title>
 
 <style>
-  /* よなかのプリンセッション: 夜色 #180F22 / いちごピンク #FF609D / ミルク #FFF5E5 /
-     ソーダミント #5EEAD4 / プリンゴールド #FFD166 の5色＋透明度のみ */
-  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
-  html, body { height: 100%; }
-  body {
-    margin: 0;
-    background: #180F22;
-    color: #FFF5E5;
-    font-family: "M PLUS Rounded 1c", "Hiragino Maru Gothic ProN", sans-serif;
-    font-weight: 500;
-    overflow: hidden;
-    padding-bottom: max(env(safe-area-inset-bottom, 0px), var(--bottom-padding, 0px));
-  }
-  button { font-family: inherit; font-weight: 700; cursor: pointer; min-height: 2.75rem; }
-  button:focus-visible { outline: 3px solid #FFD166; outline-offset: 3px; border-radius: 999px; }
-
-  .app { height: 100dvh; display: grid; place-items: center; background:
-    radial-gradient(900px 520px at 50% -10%, rgba(255,96,157,.16) 0%, transparent 62%),
-    radial-gradient(700px 420px at 50% 110%, rgba(255,209,102,.10), transparent 65%),
-    #180F22; }
-
-  .stage {
-    position: relative;
-    width: min(1120px, 100vw);
-    height: min(100dvh, 860px);
-    overflow: hidden;
-    background:
-      radial-gradient(720px 440px at 50% 37%, rgba(255,96,157,.20) 0%, transparent 66%),
-      radial-gradient(980px 540px at 50% -12%, rgba(255,209,102,.08) 0%, transparent 62%),
-      linear-gradient(180deg, #180F22 0%, rgba(255,96,157,.07) 55%, #180F22 100%),
-      #180F22;
-    touch-action: none;
-    user-select: none;
-    -webkit-user-select: none;
-  }
-  @media (min-width: 760px) {
-    .stage { box-shadow: 0 0 80px rgba(255,96,157,.22); }
-  }
-
-  /* ---------- background ---------- */
-  .stars { position: absolute; inset: 0; pointer-events: none; }
-  .star { position: absolute; border-radius: 50%; background: #FFF5E5; opacity: .8; animation: twinkle 2.6s ease-in-out infinite alternate; }
-  @keyframes twinkle { from { opacity: .22; transform: scale(.8); } to { opacity: .95; transform: scale(1.15); } }
-  .moon {
-    position: absolute; top: 104px; right: 6%; width: 64px; height: 64px; border-radius: 50%;
-    background: radial-gradient(circle at 36% 32%, #FFF5E5 0%, #FFD166 58%, rgba(255,209,102,.75) 100%);
-    box-shadow: 0 0 34px rgba(255,209,102,.45), 0 10px 24px rgba(24,15,34,.5);
-    pointer-events: none;
-  }
-  .moon::after { content: ""; position: absolute; width: 11px; height: 11px; border-radius: 50%;
-    background: rgba(24,15,34,.16); top: 15px; left: 36px;
-    box-shadow: -22px 18px 0 -2px rgba(24,15,34,.14), 2px 32px 0 -4px rgba(24,15,34,.14); }
-  .cloud { position: absolute; width: 116px; height: 30px; border-radius: 999px;
-    background: rgba(255,245,229,.10); filter: blur(1px); pointer-events: none; }
-  .cloud::before, .cloud::after { content: ""; position: absolute; border-radius: 50%; background: inherit; }
-  .cloud::before { width: 52px; height: 52px; left: 16px; top: -24px; }
-  .cloud::after { width: 38px; height: 38px; right: 14px; top: -16px; }
-  .floor {
-    position: absolute; left: 0; right: 0; bottom: 0; height: 150px; pointer-events: none;
-    background: radial-gradient(62% 105% at 50% 0%, rgba(255,96,157,.26) 0%, rgba(94,234,212,.07) 52%, transparent 74%);
-  }
-
-  /* ---------- playfield canvas ---------- */
-  #field { position: absolute; inset: 0; z-index: 10; display: block; }
-
-  /* ---------- HUD ---------- */
-  .hud {
-    position: absolute; top: 0; left: 0; right: 0; z-index: 30;
-    display: flex; align-items: flex-start; gap: 10px;
-    padding: 14px 16px 0;
-    pointer-events: none;
-  }
-  .hud .spacer { flex: 1; }
-  .score-box { background: rgba(24,15,34,.62); border: 1px solid rgba(255,245,229,.22); border-radius: 18px;
-    box-shadow: 0 10px 26px rgba(24,15,34,.45); backdrop-filter: blur(8px); padding: 6px 16px 8px; min-width: 152px; }
-  .score-label { font-family: "Baloo 2", "M PLUS Rounded 1c", sans-serif; font-weight: 700; font-size: 11px; letter-spacing: 2.5px; color: #FF609D; }
-  .score-value { font-family: "Baloo 2", "M PLUS Rounded 1c", sans-serif; font-weight: 800; font-size: 24px; line-height: 1.2; color: #FFF5E5; }
-  .time-left { font-size: 12.5px; font-weight: 700; color: rgba(255,245,229,.66); line-height: 1.35; }
-  .icon-btn {
-    pointer-events: auto;
-    width: 48px; height: 48px; padding: 0; border-radius: 50%;
-    display: grid; place-items: center;
-    background: rgba(24,15,34,.62); color: #FFF5E5; font-size: 19px;
-    border: 1px solid rgba(255,245,229,.24); box-shadow: 0 10px 24px rgba(24,15,34,.45); backdrop-filter: blur(8px);
-    transition: transform .12s ease, background .12s ease;
-  }
-  .icon-btn:hover { background: rgba(255,96,157,.28); }
-  .icon-btn:active { transform: scale(.92); }
-  .progress { position: absolute; top: 0; left: 0; right: 0; height: 6px; background: rgba(255,245,229,.14); z-index: 31; }
-  .progress-fill { height: 100%; width: 0%; border-radius: 0 999px 999px 0;
-    background: linear-gradient(90deg, #FF609D, #FFD166, #5EEAD4, #FFF5E5); }
-
-  .gauge-wrap { position: absolute; top: 92px; left: 16px; z-index: 30; width: 152px; pointer-events: none; }
-  .gauge-label { font-family: "Baloo 2", sans-serif; font-weight: 700; font-size: 10px; color: rgba(255,245,229,.75); letter-spacing: 2px; margin-bottom: 5px; text-shadow: 0 2px 8px rgba(24,15,34,.7); }
-  .gauge { height: 14px; background: rgba(24,15,34,.66); border: 1px solid rgba(255,245,229,.26); border-radius: 999px; overflow: hidden; }
-  .gauge-fill { height: 100%; width: 30%; border-radius: 999px; background: #FF609D; transition: width .18s ease; }
-  .stage.fever .gauge-fill { background: linear-gradient(90deg, #FFD166, #FF609D, #5EEAD4); }
-
-  .shape-badge {
-    position: absolute; z-index: 30; top: 14px; left: 50%; transform: translateX(-50%);
-    background: rgba(24,15,34,.62); border: 1px solid rgba(255,245,229,.22); border-radius: 999px;
-    box-shadow: 0 10px 26px rgba(24,15,34,.45); backdrop-filter: blur(8px);
-    padding: 6px 18px 8px; text-align: center; pointer-events: none; white-space: nowrap;
-  }
-  .shape-badge .glyph { font-size: 22px; line-height: 1; color: #FFD166; vertical-align: -2px; }
-  .shape-badge .lv { font-family: "Baloo 2", sans-serif; font-weight: 800; font-size: 14px; color: #FFF5E5; margin-left: 8px; letter-spacing: 1px; }
-  .shape-badge .next { display: block; font-size: 12.5px; font-weight: 700; color: rgba(255,245,229,.72); margin-top: 1px; }
-
-  /* ---------- combo / judgment / banners ---------- */
-  .judge-zone { position: absolute; z-index: 25; left: 50%; top: 20.5%; transform: translateX(-50%); text-align: center; pointer-events: none; width: min(520px, 94vw); }
-  .judgment { font-family: "Baloo 2", "M PLUS Rounded 1c", sans-serif; font-weight: 800; font-size: clamp(26px, 5.6vw, 38px); letter-spacing: 1px; min-height: 1.25em;
-    text-shadow: 0 3px 0 rgba(24,15,34,.65), 0 10px 26px rgba(24,15,34,.55); }
-  .judgment.perfect { color: #FFD166; font-style: italic; }
-  .judgment.great { color: #5EEAD4; }
-  .judgment.good { color: #FFF5E5; }
-  .judgment.miss { color: #FF609D; }
-  .judgment.hold { color: #5EEAD4; font-size: clamp(19px, 4.2vw, 26px); }
-  .combo { font-family: "Baloo 2", sans-serif; font-weight: 800; font-size: clamp(19px, 4.2vw, 26px); color: #FFF5E5;
-    text-shadow: 0 3px 0 rgba(24,15,34,.6), 0 8px 20px rgba(24,15,34,.5); min-height: 1.35em; margin-top: 2px; }
-  .combo small { font-size: .55em; color: #FF609D; letter-spacing: 3px; }
-  .fever-banner {
-    position: absolute; z-index: 26; left: 50%; top: 15%; transform: translateX(-50%) rotate(-2deg);
-    font-family: "Baloo 2", sans-serif; font-weight: 800; font-size: clamp(16px, 4.2vw, 25px); letter-spacing: 1px; color: #180F22;
-    background: linear-gradient(90deg, #FFD166, #FF609D); border-radius: 999px;
-    box-shadow: 0 14px 34px rgba(255,96,157,.4);
-    padding: 7px 22px; display: none; pointer-events: none; white-space: nowrap;
-  }
-  .stage.fever .fever-banner { display: block; animation: feverWiggle .86s ease-in-out infinite alternate; }
-  @keyframes feverWiggle { from { transform: translateX(-50%) rotate(-2.5deg) scale(1); } to { transform: translateX(-50%) rotate(1.5deg) scale(1.05); } }
-
-  /* 解禁バナー: 形のマスコット顔＋操作説明（約1.4秒） */
-  .section-banner {
-    position: absolute; z-index: 27; left: 50%; top: 104px; transform: translateX(-50%) translateY(-6px) scale(.96);
-    display: flex; align-items: center; gap: 10px;
-    background: #FFF5E5; color: #180F22; border-radius: 999px;
-    box-shadow: 0 16px 38px rgba(24,15,34,.5);
-    padding: 7px 22px 7px 12px; font-size: clamp(16px, 4.4vw, 23px); font-weight: 800; white-space: nowrap;
-    opacity: 0; pointer-events: none; transition: opacity .18s ease, transform .22s cubic-bezier(.2,1.4,.4,1);
-  }
-  .section-banner.show { opacity: 1; transform: translateX(-50%) translateY(0) rotate(-1deg) scale(1); }
-  .section-banner canvas { width: 52px; height: 52px; flex: none; }
-  .section-banner b { color: #FF609D; }
-  .section-banner .g { font-size: 1.1em; }
-  .section-banner .quote { color: rgba(24,15,34,.62); font-size: .78em; margin-right: 2px; }
-
-  .countdown {
-    position: absolute; z-index: 40; inset: 0; display: none; place-items: center; pointer-events: none;
-    font-family: "Baloo 2", sans-serif; font-weight: 800; font-size: clamp(72px, 18vw, 128px); color: #FFF5E5;
-    text-shadow: 0 6px 0 #FF609D, 0 18px 44px rgba(24,15,34,.6);
-  }
-  .countdown.show { display: grid; }
-
-  /* ---------- mascot (すみれ) ---------- */
-  .mascot-wrap { position: absolute; z-index: 22; left: 3.5%; bottom: 108px; width: 172px; pointer-events: none; text-align: center; }
-  .mascot { width: 100%; height: auto; filter: drop-shadow(0 14px 18px rgba(24,15,34,.5)); }
-  .mascot .wing-l { transform-box: fill-box; transform-origin: 92% 32%; animation: flapL .86s ease-in-out infinite alternate; }
-  .mascot .wing-r { transform-box: fill-box; transform-origin: 8% 32%; animation: flapR .86s ease-in-out infinite alternate; }
-  @keyframes flapL { from { transform: rotate(2deg); } to { transform: rotate(-6deg); } }
-  @keyframes flapR { from { transform: rotate(-2deg); } to { transform: rotate(6deg); } }
-  .speech {
-    position: relative; display: inline-block; max-width: 196px;
-    background: #FFF5E5; color: #180F22; border-radius: 18px;
-    box-shadow: 0 12px 28px rgba(24,15,34,.45);
-    padding: 7px 13px; font-size: 16px; font-weight: 700; line-height: 1.4; margin-bottom: 10px;
-  }
-  .speech::after { content: ""; position: absolute; left: 50%; bottom: -6px; width: 14px; height: 14px;
-    background: #FFF5E5; border-radius: 3px; transform: translateX(-50%) rotate(45deg); }
-  .song-chip { position: absolute; z-index: 22; right: 3.5%; bottom: 118px; width: 186px; pointer-events: none;
-    background: rgba(24,15,34,.58); border: 1px solid rgba(255,245,229,.2); border-radius: 20px;
-    box-shadow: 0 12px 28px rgba(24,15,34,.45); backdrop-filter: blur(8px); padding: 12px 15px; }
-  .song-chip .t { font-size: 19px; font-weight: 800; line-height: 1.3; color: #FFF5E5; }
-  .song-chip .s { font-size: 14px; color: rgba(255,245,229,.72); line-height: 1.55; }
-  @media (max-width: 900px) { .song-chip { display: none; } }
-
-  /* ---------- overlays / panels ---------- */
-  .overlay {
-    position: absolute; inset: 0; z-index: 50; display: none;
-    place-items: center; padding: 18px 14px calc(18px + max(env(safe-area-inset-bottom, 0px), var(--bottom-padding, 0px)));
-    background: rgba(24,15,34,.52);
-    overflow-y: auto;
-  }
-  .overlay.show { display: grid; }
-  .panel {
-    width: min(520px, 100%);
-    background: rgba(24,15,34,.94); color: #FFF5E5;
-    border: 1px solid rgba(255,245,229,.16);
-    border-radius: 30px; box-shadow: 0 28px 70px rgba(24,15,34,.65);
-    padding: 22px 24px 18px; text-align: center;
-    margin: auto;
-  }
-  .panel-light { background: #FFF5E5; color: #180F22; border: none; }
-  .panel h2 { margin: 0; font-size: 30px; font-weight: 800; }
-  .game-sub { margin: 6px 0 0; font-size: 16.5px; font-weight: 700; line-height: 1.6; color: rgba(24,15,34,.62); }
-
-  /* ---------- title ---------- */
-  .title-meta { margin: 0; font-family: "Baloo 2", sans-serif; font-weight: 700; font-size: 13px; letter-spacing: 3px; color: rgba(255,245,229,.66); }
-  .game-title {
-    margin: 2px 0 0; font-family: "Baloo 2", sans-serif; font-weight: 800;
-    font-size: clamp(44px, 11.5vw, 64px); line-height: 1.08; letter-spacing: .5px; color: #FFF5E5;
-    text-shadow: 0 5px 0 #FF609D;
-    transform: rotate(-3deg);
-    animation: titleBounce .86s ease-in-out infinite alternate;
-  }
-  @keyframes titleBounce {
-    from { transform: rotate(-3.5deg) translateY(2px); }
-    to { transform: rotate(-2deg) translateY(-5px); }
-  }
-  .game-title .up { color: #FFD166; }
-  .game-title .bang { color: #FF609D; text-shadow: 0 5px 0 rgba(255,245,229,.85); }
-  .game-subtitle { margin: 4px 0 0; font-size: clamp(19px, 5vw, 24px); font-weight: 800; letter-spacing: 2px; color: #FF609D; }
-
-  /* ピンクの帯: 4体を解禁順に、真下に操作をひと言（ピンク地には夜色の文字） */
-  .mascot-band {
-    margin: 16px -24px 0; background: #FF609D; color: #180F22;
-    padding: 12px 18px 11px;
-    display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px;
-  }
-  .mascot-band .cell { text-align: center; min-width: 0; }
-  .mascot-band canvas { width: 64px; height: 64px; display: block; margin: 0 auto; animation: glyphBounce 1.72s ease-in-out infinite alternate; }
-  .mascot-band .cell:nth-child(2) canvas { animation-delay: .43s; }
-  .mascot-band .cell:nth-child(3) canvas { animation-delay: .86s; }
-  .mascot-band .cell:nth-child(4) canvas { animation-delay: 1.29s; }
-  @keyframes glyphBounce { from { transform: translateY(1px) rotate(-3deg); } to { transform: translateY(-4px) rotate(3deg); } }
-  .mascot-band .name { font-size: 15px; font-weight: 800; line-height: 1.25; }
-  .mascot-band .how { font-size: 13px; font-weight: 700; line-height: 1.3; color: rgba(24,15,34,.78); }
-  .title-how { margin: 13px 0 0; font-size: clamp(15px, 4.2vw, 17.5px); font-weight: 800; color: #FFF5E5; }
-  .title-how b { color: #FFD166; }
-
-  /* 下段ミルク面: 曲名・難易度・スタートを縦に */
-  .milk-sheet { margin-top: 14px; background: #FFF5E5; color: #180F22; border-radius: 22px; padding: 14px 16px 16px; }
-  .song-name { margin: 0; font-size: 21px; font-weight: 800; line-height: 1.3; }
-  .song-name .note { color: #FF609D; }
-  .song-meta { margin: 2px 0 0; font-size: 14px; font-weight: 700; color: rgba(24,15,34,.58); }
-  .opt-label { margin: 13px 0 7px; font-size: 14px; font-weight: 700; color: rgba(24,15,34,.58); text-align: left; }
-  .seg { display: grid; grid-auto-flow: column; grid-auto-columns: 1fr; gap: 9px; }
-  .seg button {
-    background: rgba(24,15,34,.05); color: #180F22; border: 2px solid rgba(24,15,34,.16); border-radius: 18px;
-    padding: 8px 4px 7px; font-size: 18px; line-height: 1.25;
-    transition: transform .12s ease, background .12s ease, border-color .12s ease;
-  }
-  .seg button small { display: block; font-size: 12px; color: rgba(24,15,34,.52); }
-  .seg button:hover { border-color: #FF609D; }
-  .seg button[aria-pressed="true"] { background: #FFD166; border-color: #180F22; transform: scale(1.02); box-shadow: 0 5px 0 rgba(24,15,34,.85); }
-  .seg button[aria-pressed="true"] small { color: rgba(24,15,34,.68); }
-
-  /* 大きなピンクボタン: 夜色の文字＋黒い厚み、押すと沈む */
-  .start-btn {
-    margin-top: 16px; width: 100%; padding: 15px; border: none; border-radius: 999px;
-    background: #FF609D; color: #180F22;
-    box-shadow: 0 8px 0 #180F22;
-    font-size: 25px; font-weight: 800; letter-spacing: 2px;
-    transition: transform .1s ease, box-shadow .1s ease;
-  }
-  .start-btn:hover { transform: translateY(-1px); box-shadow: 0 9px 0 #180F22; }
-  .start-btn:active { transform: translateY(5px); box-shadow: 0 3px 0 #180F22; }
-  .howto { margin: 13px 0 0; font-size: 13.5px; font-weight: 700; color: rgba(255,245,229,.66); line-height: 1.7; }
-  .howto kbd { font-family: "Baloo 2", sans-serif; font-weight: 800; font-size: 12px; background: rgba(255,245,229,.14); color: #FFF5E5; padding: 2px 8px; border-radius: 8px; box-shadow: 0 3px 0 rgba(255,245,229,.3); }
-  .ghost-btn { margin-top: 12px; width: 100%; padding: 11px; background: transparent; color: #FFF5E5; border: 2px solid rgba(255,245,229,.4); border-radius: 999px; font-size: 18px; transition: transform .1s ease, border-color .1s ease; }
-  .ghost-btn:hover { border-color: #FF609D; }
-  .ghost-btn:active { transform: scale(.98); }
-  .panel-light .ghost-btn { color: #180F22; border-color: rgba(24,15,34,.28); }
-  .panel-light .ghost-btn:hover { border-color: #FF609D; }
-  .panel-light .start-btn { box-shadow: 0 8px 0 rgba(24,15,34,.9); }
-  .preview-btn {
-    margin-top: 10px; padding: 7px 20px; background: transparent; color: #180F22;
-    border: 2px solid rgba(24,15,34,.28); border-radius: 999px; font-size: 15px;
-    transition: transform .1s ease, border-color .1s ease;
-  }
-  .preview-btn:hover { border-color: #FF609D; }
-  .preview-btn:active { transform: scale(.97); }
-  .start-btn:disabled, .preview-btn:disabled { opacity: .55; cursor: wait; }
-
-  /* ---------- result ---------- */
-  .result-head { margin: 0; font-size: 15px; font-weight: 800; letter-spacing: 4px; color: rgba(255,245,229,.66); }
-  .rank { font-family: "Baloo 2", sans-serif; font-weight: 800; font-size: 96px; line-height: 1.02; color: #FFD166; text-shadow: 0 6px 0 #FF609D; margin: 0; transform: rotate(-3deg); }
-  .rank.a { color: #FF609D; text-shadow: 0 6px 0 rgba(255,245,229,.8); }
-  .rank.b { color: #5EEAD4; text-shadow: 0 6px 0 rgba(255,96,157,.75); }
-  .rank.c { color: #FFF5E5; text-shadow: 0 6px 0 rgba(94,234,212,.7); }
-  .result-score { font-family: "Baloo 2", sans-serif; font-weight: 800; font-size: clamp(32px, 9vw, 42px); letter-spacing: 3px; color: #FFF5E5; line-height: 1.15; }
-  .result-comment { font-size: 17px; font-weight: 700; color: rgba(255,245,229,.78); margin: 6px 0 0; }
-  .stat-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 9px; margin-top: 14px; }
-  .stat-pair { display: grid; grid-template-columns: 1fr 1fr; gap: 9px; margin-top: 9px; }
-  .stat { background: rgba(255,245,229,.08); border: 1px solid rgba(255,245,229,.12); border-radius: 16px; padding: 8px 4px; }
-  .stat .k { font-family: "Baloo 2", sans-serif; font-weight: 700; font-size: 11px; letter-spacing: 1.5px; }
-  .stat .k.perfect { color: #FFD166; } .stat .k.great { color: #5EEAD4; }
-  .stat .k.good { color: #FFF5E5; } .stat .k.miss { color: #FF609D; }
-  .stat .k.plain { color: rgba(255,245,229,.62); }
-  .stat .v { font-family: "Baloo 2", sans-serif; font-weight: 800; font-size: 21px; margin-top: 2px; color: #FFF5E5; }
-  .result-shape { margin-top: 13px; font-size: 16.5px; font-weight: 800; color: #FFF5E5; }
-  .result-shape .glyph { font-size: 24px; color: #FFD166; vertical-align: -3px; }
-  .shape-stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; margin-top: 8px; }
-  .shape-stats .cell { text-align: center; min-width: 0; }
-  .shape-stats canvas { width: 58px; height: 58px; display: block; margin: 0 auto; }
-  .shape-stats .name { font-size: 13px; font-weight: 800; color: rgba(255,245,229,.78); line-height: 1.3; }
-  .shape-stats .count { font-family: "Baloo 2", sans-serif; font-weight: 800; font-size: 16px; color: #FFF5E5; line-height: 1.3; }
-  .retry-btn { margin-top: 16px; padding: 17px; font-size: 27px; }
-
-  @media (max-width: 640px) {
-    .mascot-wrap { width: 82px; left: 8px; bottom: auto; top: 176px; }
-    .speech { font-size: 12.5px; padding: 5px 9px; width: max-content; max-width: 136px; margin-bottom: 7px; border-radius: 14px; }
-    .gauge-wrap { top: auto; bottom: 14px; left: 12px; width: 106px; }
-    .score-box { min-width: 114px; padding: 5px 12px 7px; border-radius: 15px; }
-    .score-value { font-size: 19px; }
-    .shape-badge { top: 74px; padding: 4px 14px 6px; }
-    .shape-badge .glyph { font-size: 17px; }
-    .shape-badge .next { display: none; }
-    .section-banner { top: 122px; padding: 5px 14px 5px 8px; gap: 6px; max-width: 97vw; font-size: 14.5px; }
-    .section-banner canvas { width: 38px; height: 38px; }
-    .moon { width: 44px; height: 44px; top: 126px; right: 16px; }
-    .judge-zone { top: 24%; }
-    .cloud { width: 78px; height: 22px; }
-    .overlay { padding: 10px 12px calc(10px + max(env(safe-area-inset-bottom, 0px), var(--bottom-padding, 0px))); }
-    .panel { padding: 16px 16px 14px; border-radius: 24px; }
-    .game-title { font-size: 44px; }
-    .mascot-band { margin: 13px -16px 0; padding: 10px 10px 9px; }
-    .mascot-band canvas { width: 52px; height: 52px; }
-    .mascot-band .name { font-size: 13.5px; }
-    .mascot-band .how { font-size: 11px; white-space: nowrap; }
-    .title-how { margin-top: 11px; }
-    .milk-sheet { margin-top: 11px; padding: 11px 13px 13px; }
-    .song-name { font-size: 18.5px; }
-    .opt-label { margin: 10px 0 6px; font-size: 13px; }
-    .seg button { padding: 6px 4px 5px; font-size: 16px; border-radius: 14px; }
-    .start-btn { margin-top: 13px; padding: 12px; font-size: 22px; }
-    .howto { margin-top: 10px; font-size: 12.5px; line-height: 1.65; }
-    .rank { font-size: 74px; }
-    .shape-stats canvas { width: 48px; height: 48px; }
-    .retry-btn { padding: 14px; font-size: 24px; }
-  }
-  @media (prefers-reduced-motion: reduce) {
-    .star, .mascot .wing-l, .mascot .wing-r, .stage.fever .fever-banner,
-    .mascot-band canvas, .game-title { animation: none !important; }
-  }
-.stage{touch-action:auto}
-#field{touch-action:none}
-.overlay{touch-action:pan-y;overflow-x:hidden;overscroll-behavior:contain}
-#titleOverlay .panel{background:#180f22f7;padding:15px 18px 17px;width:min(488px,100%);min-width:0}
-.title-meta{font-size:11px;letter-spacing:2px;color:#FFD166}
-.game-title{font-family:"Arial Black",Arial,sans-serif;font-weight:1000;font-size:clamp(38px,11vw,57px);-webkit-text-stroke:1.5px}
-.game-subtitle{font-size:19px;margin-top:1px}
-.mascot-band{margin:12px -18px 0;padding:7px 6px;align-items:center}
-.mascot-band canvas{width:52px;height:52px}
-.mascot-band .how{font-size:12px}.mascot-band .name{font-size:14px}
-.title-how{font-size:14px;margin-top:8px}
-.milk-sheet{padding:12px 14px 20px;margin-top:10px}
-.albumLabel,.diffLine{display:flex;align-items:center;justify-content:space-between;gap:6px;font-size:14px;font-weight:800}
-.albumLabel span{font-size:12px;letter-spacing:.04em}
-.albumLabel{margin:0 2px 7px}
-.trackRow{display:flex;align-items:center;border:2px solid #180F2228;border-radius:16px;position:relative;overflow:hidden;margin-top:5px;padding-right:5px;background:#180F2207}
-.trackRow.picked{background:#180F22;color:#FFF5E5;border-color:#180F22}
-.trackRow button{min-height:0;cursor:pointer;border:none;background:none;color:inherit}
-.trackRow button:focus-visible{outline-offset:-3px;border-radius:12px;outline:2px solid #FF609D}
-.trackRow .choose{display:flex;align-items:center;text-align:left;flex:1;padding:6px;gap:10px;min-width:0;min-height:54px}
-.vinyl{font:900 11px/36px Arial;text-align:center;width:36px;height:36px;border-radius:50%;color:#180F22;flex:none;
- background:radial-gradient(circle,var(--hue) 0 43%,#180F22 44% 54%,transparent 55% 59%,#180F22 60%),conic-gradient(#180F22,#FFF5E5,#180F22,#FFF5E5,#180F22);box-shadow:0 0 0 1px #fff5e566}
-.trackname{font-size:clamp(14px,3.85vw,18px);line-height:1.28;font-weight:900;display:block;letter-spacing:-.025em}
-.trackinfo{display:block;font:800 10px/1.4 Arial;letter-spacing:.07em;opacity:.75;margin-top:2px}
-.picked .trackinfo,.picked .tempo{color:var(--hue);opacity:1}
-.tempo{margin-left:auto;text-align:center;font:900 16px/1.05 Arial}.tempo small{font-size:9px;display:block;letter-spacing:.07em}
-.trackRow .listen{background:#180f2214;font-size:16px;border-radius:50%;height:40px;width:40px;flex:none;color:#180F22}
-.trackRow.picked .listen{background:var(--hue)}
-.trackRow.listening:after{content:'';height:3px;position:absolute;bottom:0;left:0;background:var(--hue);width:100%;transform-origin:left;animation:listenProgress var(--playtime) linear both}
-@keyframes listenProgress{from{transform:scaleX(0)}to{transform:scaleX(1)}}
-@media(prefers-reduced-motion:no-preference){.listening .vinyl{animation:turn 3s linear infinite}}
-@keyframes turn{to{transform:rotate(360deg)}}
-.diffLine{margin-top:12px;gap:10px}
-.diffLine .seg{flex:1;gap:8px}
-.diffLine .seg button{font-size:15px;line-height:1.3;padding:4px 0;border-radius:12px;min-height:46px}
-.diffLine .seg button small{font-size:11px}
-.start-btn{font-size:22px;padding:10px 4px;margin-top:15px}
-#playNotice:empty{display:none}#playNotice{margin:10px 0 0;font-size:14px}
-.howto{font-size:12px;margin-top:10px;line-height:1.45}
-#resultRecord{font-weight:800;font-size:15px;color:#5EEAD4;margin:5px 0 0}
-#call{position:absolute;left:50%;transform:translateX(-50%) rotate(-4deg);top:16%;z-index:28;color:#FFD166;pointer-events:none;font:1000 clamp(20px,5vw,36px) Arial,sans-serif;text-shadow:0 3px #180F22;white-space:nowrap}
-.stage:has(#call:not(:empty)) .fever-banner{display:none}
-.stage:has(.overlay.show) .hud{visibility:hidden}
-@media(max-width:440px){
-  #titleOverlay{padding:6px}
-  #titleOverlay .panel{padding:12px 9px 10px}
-  .mascot-band{margin:8px -9px 0}.mascot-band .how{font-size:10.5px}
-  .milk-sheet{padding:10px 8px 15px}
-  .trackRow .choose{gap:6px}.trackRow .listen{width:38px;height:38px}
-  .trackname{font-size:clamp(12px,3.59vw,15.5px)}
-  .trackinfo{font-size:9px}.diffLine{font-size:13px}
-}
-@media(max-height:740px){
-  .mascot-band canvas{width:38px;height:38px}.mascot-band .name{display:none}
-  .game-title{font-size:38px}.game-subtitle{font-size:16px}.mascot-band{margin-top:7px;padding-block:4px}.title-how{margin-top:5px;font-size:13px}
-  .trackRow .choose{min-height:45px;padding-block:4px}.milk-sheet{margin-top:6px}
-  #titleOverlay .howto{margin-top:9px;font-size:11px}.start-btn{margin-top:11px;padding:7px 4px}
-  .diffLine{margin-top:7px}.rank{font-size:54px}.stat{padding:4px}.result-comment{font-size:14px}.shape-stats canvas{width:35px;height:35px}
-}
-@media(max-height:615px){.title-meta{display:none}.howto{display:none}.section-banner{top:17%}.shape-badge{display:none}
- #titleOverlay .panel{padding-block:7px}.game-title{font-size:32px}.title-how{font-size:12px}
- .trackRow{margin-top:3px}.trackRow .choose{min-height:42px}.vinyl{width:30px;height:30px;line-height:30px}
-}
-@media(max-width:350px){.vinyl{display:none}.trackRow .choose{gap:2px}.mascot-band .how{font-size:9px}}
-@media(min-width:720px) and (max-height:550px){
- #titleOverlay .panel{width:min(970px,100%);display:grid;grid-template-columns:.85fr 1fr;column-gap:18px;align-items:center;padding:6px 10px}
- .milk-sheet{grid-column:2;grid-row:1/7;margin-top:0;padding:6px 8px 13px}.mascot-band{margin:8px 0}
- .title-meta{display:block}.trackname{font-size:14px}.trackinfo{font-size:9px}.diffLine{font-size:12px}
- .trackRow .choose{gap:4px}.mascot-band .how{font-size:10px}
-}
-.stage:has(#titleOverlay.show,#resultOverlay.show) :is(.gauge-wrap,.shape-badge,.mascot-wrap,.song-chip,.judge-zone,.progress,.fever-banner,#field){visibility:hidden}
-#titleOverlay,#resultOverlay{background:radial-gradient(#fff5e509 1px,transparent 1.5px) 0 0 / 12px 12px,rgba(24,15,34,.24)}
-.stage:has(.section-banner.show) .fever-banner{display:none}
-#call{top:14%;font-size:clamp(21px,4dvh,31px)}
-@media(max-width:640px){#call{top:16%}.mascot-wrap{display:none}.section-banner{top:14%;max-width:95vw}.shape-badge{top:69px}}
-@media(max-height:735px){.shape-badge{display:none}.section-banner{top:12%}.section-banner canvas{width:28px;height:28px}.section-banner{font-size:14px}.judge-zone{top:22%}.judgment{font-size:25px}.combo{font-size:19px}}
-@media(max-width:370px){.section-banner .quote{display:none}}
-@media(max-height:520px){.section-banner,.fever-banner,#call{top:3%}.section-banner .quote{display:none}.judge-zone{top:18%}.judgment{font-size:22px}.combo{font-size:16px}.gauge-wrap,.mascot-wrap{display:none}}
-@media(min-width:641px) and (max-height:850px){.section-banner{top:12%;padding-block:4px}.section-banner canvas{width:37px;height:37px}}
+*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
+:root{--pink:#ff549e;--mint:#56f5dd;--gold:#ffda55;--ink:#110b25;--pale:#fef9ff;--dim:#c0b5db;--line:#ffffff26;--num:'Arial Black',Arial,sans-serif;--jp:'Hiragino Maru Gothic ProN','Yu Gothic','Noto Sans CJK JP',sans-serif}
+html,body{height:100%;margin:0;overflow:hidden;color:var(--pale);font:700 16px/1.35 var(--jp);background:#110a24}
+button{color:inherit;font:inherit;border:0;cursor:pointer;padding:0;background:transparent;touch-action:manipulation}
+button:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
+button:active{transform:translateY(2px)}
 [hidden]{display:none!important}
-#titleOverlay{overscroll-behavior:contain}
-#titleOverlay .panel{max-width:496px}
-#titleOverlay .mascot-band{margin-top:8px;padding-block:4px}
-.mascot-band canvas{width:43px;height:43px}
-#titleOverlay .game-title{font-size:clamp(33px,10vw,48px)}
-#titleOverlay .game-subtitle{font-size:16px}
-#titleOverlay .milk-sheet{margin-top:7px}
-.albums,.lengths{display:flex;gap:4px;align-items:center;padding:3px;background:#180F2211;border-radius:14px}
-.albums{margin-bottom:7px}
-.albums button,.lengths button{flex:1;background:transparent;border:none;color:#180f22;font-size:14px;font-weight:800;border-radius:11px;min-height:36px}
-.albums button[aria-pressed=true]{background:#180f22;color:#FFF5E5}
-.albums button[aria-pressed=true] b{color:#ff609d}
-.albums b{margin-left:7px}
-.lengths{margin-top:8px}
-.lengths button[aria-pressed=true]{background:#5eead4;box-shadow:0 0 0 1.5px #180f22}
-.lengths button{min-height:34px;font-size:13px}
-.trackRow .choose{min-height:48px;padding-block:3px}
-.trackRow{margin-top:4px}
-.trackinfo{white-space:pre;font-size:10px}
-#titleOverlay .start-btn{margin-top:13px;font-size:20px;padding:8px}
-#titleOverlay .title-how{margin-top:6px;font-size:13px}
-#titleOverlay .albumLabel{font-size:12px;margin-bottom:5px}
-#titleOverlay .diffLine{margin-top:8px}
-#titleOverlay .howto{font-size:11px}
-#titleOverlay button:focus-visible{outline:3px solid #FF609D;outline-offset:-3px}
-.offset{margin:12px 0;padding:9px;background:#180f2212;border-radius:15px;font-size:13px}
-.offset button{min-width:60px;padding:8px;border:0;border-radius:12px;color:#180f22;background:#ffd166;font-size:15px;margin:5px 2px}
-.offset #timing{background:#180f22;color:#fff5e5;min-width:85px}
-.offset small{display:block;line-height:1.5}
-#resultRecord{font-size:14px}
-.stage:has(.overlay.show) .time-left{visibility:hidden}
-@media(max-height:740px){
-#titleOverlay .panel{padding-block:6px}
-#titleOverlay .trackRow .choose{min-height:42px}
-#titleOverlay .mascot-band canvas{width:35px;height:35px}
-#titleOverlay .game-title{font-size:32px}
-#titleOverlay .milk-sheet{padding-block:6px 12px}
-#titleOverlay .mascot-band{margin-top:4px}
-#titleOverlay .title-meta{display:none}
-#titleOverlay .game-subtitle{font-size:13px}
-.albums button,.lengths button{min-height:30px;font-size:13px}
-.trackRow .listen{height:36px;width:36px}
-#titleOverlay .albumLabel{margin:0 2px 3px;font-size:11px}
-#titleOverlay .howto{display:none}
-}
-@media(max-height:620px) and (max-width:719px){
-#titleOverlay .game-title{font-size:24px}
-#titleOverlay .game-subtitle{display:none}
-#titleOverlay .title-how{font-size:11px;margin:3px auto}
-#titleOverlay .mascot-band canvas{width:26px;height:26px}
-#titleOverlay .mascot-band{padding-block:2px}
-#titleOverlay .milk-sheet{margin-top:4px}
-#titleOverlay .trackRow .choose{min-height:38px}
-#titleOverlay .albumLabel{display:none}
-#titleOverlay .albums{margin-bottom:4px}
-#titleOverlay .trackRow{margin-top:3px}
-#titleOverlay .lengths{margin-top:5px}
-}
-@media(min-width:720px) and (max-height:560px){
-#titleOverlay .panel{max-width:990px;grid-template-columns:.85fr 1.15fr;gap:5px 13px}
-#titleOverlay .lengths,#titleOverlay .albums{grid-column:1}
-#titleOverlay .milk-sheet{display:contents}#titleOverlay .albumLabel{display:none}
-#titleOverlay .tracklist{grid-column:2;grid-row:1/5}#titleOverlay .diffLine{grid-column:2;grid-row:5}
-#titleOverlay .start-btn{grid-column:2;grid-row:6;margin-top:0;padding:4px}
-#titleOverlay .trackRow:not(.picked),#titleOverlay .albums,#titleOverlay .lengths{background:#FFF5E5}
-#titleOverlay .diffLine button:not([aria-pressed=true]){color:#180F22;background:#FFF5E5}
-#titleOverlay .diffLine button[aria-pressed=true]{color:#180F22}
-#titleOverlay .trackRow .choose{min-height:42px}
-#titleOverlay .howto{display:none}
-}
-#openTiming{font-size:11px;line-height:1.5;border-radius:12px;padding:3px 6px;min-height:44px;background:#180f2210;color:#180f22;border:1px solid #180f2233;font-weight:800}
-#adjVal{display:block;font-size:12px}
-#timingDialog{width:min(360px,95vw);margin:auto}
-#timingDialog::backdrop{background:#180f22ce}
-#resetAdj{background:#180f22;color:#fff5e5;min-width:85px}
-@media(min-width:641px) and (min-height:616px) and (max-height:800px){
- #titleOverlay{padding:5px}
- #titleOverlay .panel{padding:9px 14px}
- #titleOverlay .howto{display:block;margin-top:8px}
- #titleOverlay .game-title{font-size:38px}
-}
-@media(min-width:720px) and (max-height:560px){
- #openTiming{background:#fff5e5}
- #titleOverlay .panel{width:min(970px,100%);display:grid;align-items:center;padding:6px 10px}
+h1,h2,p{margin:0}
+.stage{position:relative;width:100%;height:100vh;height:100dvh;overflow:hidden;isolation:isolate;user-select:none;-webkit-user-select:none;background:radial-gradient(ellipse 70% 52% at 45% 55%,#7f2b88 0%,#3c1963 45%,transparent 96%),linear-gradient(145deg,#110a23,#21113f 47%,#0c081e)}
+.dusk,.stars,#sky{position:absolute;inset:0;pointer-events:none}
+.dusk{background:radial-gradient(circle,#c37bff28 1px,transparent 1.6px) 0 0/9px 9px;mask-image:linear-gradient(145deg,black,transparent 65%,black)}
+.dusk:after,.dusk:before{content:'';position:absolute;top:-30%;left:7%;width:8%;height:170%;transform:skew(-32deg);background:#ff73cf0a;box-shadow:-18px 0 #c867ff13,16px 0 #fb8cff11,27px 0 #fb8cff0b,55vw 0 #fb8cff09,60vw 0 #fb8cff09}
+.star{position:absolute;border-radius:50%;opacity:.6}
+.star:nth-child(8n){border-radius:0;transform:scale(3);clip-path:polygon(50% 0,61% 39%,100% 50%,62% 60%,50% 100%,37% 60%,0 50%,38% 39%)}
+#sky{display:flex;align-items:flex-end;top:42%;bottom:0;opacity:.8;mask-image:linear-gradient(to bottom,transparent,black 50%,black)}
+#sky i{position:relative;flex:1;background:#150e2a;border-top:2px solid var(--neon);border-inline:1px solid #30114f}
+#sky i:after{content:'';position:absolute;inset:6px 3px 0;background:repeating-linear-gradient(0deg,var(--neon) 0 3px,transparent 3px 9px);mask-image:repeating-linear-gradient(90deg,black 0 4px,transparent 4px 8px);opacity:.18}
+#sky:after{content:'';position:absolute;inset:40% 0 0;background:linear-gradient(transparent,#0c081e)}
+.overlay{position:absolute;z-index:50;inset:0;display:none;overflow-y:auto;overflow-x:hidden;overscroll-behavior:contain;touch-action:pan-y;padding:12px max(15px,env(safe-area-inset-right)) max(12px,env(safe-area-inset-bottom)) max(15px,env(safe-area-inset-left))}
+.overlay.show{display:flex}
+.sprite{aspect-ratio:1;background:var(--pic) center/contain no-repeat;pointer-events:none}
+.sprite.idle{--pic:url(data:image/png;base64,__SUMIRE_idle__)}
+.sprite.perfect{--pic:url(data:image/png;base64,__SUMIRE_perfect__)}
+.sprite.great{--pic:url(data:image/png;base64,__SUMIRE_great__)}
+.sprite.good{--pic:url(data:image/png;base64,__SUMIRE_good__)}
+.sprite.miss{--pic:url(data:image/png;base64,__SUMIRE_miss__)}
+.sprite.fever{--pic:url(data:image/png;base64,__SUMIRE_fever__)}
+/* Record sleeves */
+.lobby,#resultOverlay>.panel{margin:auto;width:min(1120px,96vw);display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.07fr);gap:clamp(18px,4.4vw,80px);align-items:center}
+.bill{display:grid;justify-items:center;position:relative}
+.brand{position:relative;width:min(98%,54vh);transform:rotate(-5deg);z-index:3;text-align:center}
+.brand h1 svg{width:100%;display:block;overflow:visible}
+.kana{margin:-9% auto 0;color:white;letter-spacing:.12em;font-size:clamp(16px,min(2.4vw,3vh),28px);font-weight:1000;paint-order:stroke fill;-webkit-text-stroke:6px var(--ink);text-shadow:1px 4px 0 var(--pink)}
+.kana span{color:var(--gold)}
+.keyart{position:relative;width:min(100%,54vh);aspect-ratio:1;margin:2vh auto}
+.disc,.spin{position:absolute;inset:6.5%;border-radius:50%}
+.disc{background:radial-gradient(circle,#120929 0 5%,#fd489d 5% 38%,transparent 38%),repeating-radial-gradient(circle,#a890ff33 0 1px,#0000 2px 6px),conic-gradient(#160d32,#311757 14%,#6f418d 20%,#150e2c 35% 60%,#634787 70%,#261349 80%,#140929);border:5px solid #180c32;box-shadow:0 0 0 3px var(--pink),0 0 46px #ff59bd80,0 10px 0 4px #170927}
+.spin{inset:2%;background:conic-gradient(var(--pink) 0 9%,transparent 9% 11%,#fff 11% 13%,transparent 13% 24%,var(--mint) 24% 42%,transparent 42% 55%,var(--gold) 55% 64%,transparent 64% 79%,#fff 79% 81%,transparent 81% 84%,var(--pink) 84% 99%,transparent 99%);mask-image:radial-gradient(circle,transparent 68%,#000 68.5%);transform:rotate(12deg)}
+.listenOn .spin{animation:spin 6s linear infinite}
+@keyframes spin{to{transform:rotate(372deg)}}
+#cover{position:absolute;inset:-2%;filter:drop-shadow(1px 4px 0 #ffedff) drop-shadow(-2px -2px 0 #ffedff) drop-shadow(0 12px 0 #160c2a88)}
+.pop{position:absolute;font:1000 clamp(32px,5vw,74px)/1 var(--num);-webkit-text-stroke:3px #211030;z-index:2;text-shadow:0 4px 0 #200c36}
+.p1{left:1%;top:15%;color:var(--gold);transform:rotate(-21deg)}
+.p2{right:1%;top:2%;color:var(--mint)}
+.p3{right:3%;bottom:15%;color:var(--pink);transform:rotate(14deg)}
+.p4{left:9%;bottom:8%;color:white;font-size:40px}
+.sign{position:absolute;bottom:7%;right:1%;transform:rotate(-9deg);font:italic 1000 clamp(16px,2vw,26px)/1 var(--num);letter-spacing:-1px;padding:5px 10px 4px;background:#180a33;border:2px solid white;box-shadow:4px 4px var(--pink);border-radius:7px;color:white}
+.sign span{color:var(--gold)}.sign small{display:block;font:900 11px/1.45 var(--jp);text-align:center;letter-spacing:2px;color:#ffaacf}
+.tips{width:100%;text-align:center;font-size:12px;color:#d3c7eb}
+.mini{display:flex;align-items:center;justify-content:center;gap:3%;margin-bottom:9px}
+.mini div{display:flex;align-items:center;gap:3px;white-space:nowrap}
+.mini canvas{width:clamp(25px,2.6vw,40px)}
+kbd{font:900 12px var(--num);background:#f4ecff;color:#2b1b44;padding:2px 6px;border-radius:5px;box-shadow:0 2px #a688b9}
+.picker,.summary{display:flex;flex-direction:column;gap:clamp(9px,1.7vh,18px);min-width:0}
+.headline,.trackRow,.choose,.song-chip,.songmeta,.hud,.stat{display:flex;align-items:center}
+.headline{justify-content:space-between;gap:5px;white-space:nowrap}
+.headline h2,.result-head{font:italic 1000 clamp(23px,3vw,38px)/1 var(--num);letter-spacing:-1px;text-shadow:0 3px 0 #622466;-webkit-text-stroke:1px currentColor}
+.headline i{color:var(--pink)}
+#openTiming{font-size:12px;padding:8px 12px;color:#e7dafb;border:1px solid #b89bdf61;border-radius:30px;background:#1b1232}
+#adjVal{color:var(--mint);margin-left:4px}
+.albums{display:flex;border-bottom:2px solid #c9aef335}
+.albums button{flex:1;padding:9px 4px;color:var(--dim);font-weight:900;letter-spacing:.06em}
+.albums b{font:900 11px var(--num);padding:2px 5px;background:#ffffff17;border-radius:5px}
+.albums [aria-pressed=true]{color:#fff;box-shadow:0 3px var(--pink);background:linear-gradient(transparent,#ff56982b)}
+.albums [aria-pressed=true] b{color:#ff9fca}
+.tracklist{display:grid;gap:clamp(7px,1.2vh,12px);margin-block:4px}
+.trackRow{height:clamp(59px,9.4vh,86px);position:relative;background:linear-gradient(115deg,#2b2047,#1d1536);border:2px solid #614978;border-radius:16px;box-shadow:0 4px #100820;padding:0 12px 0 7px;gap:12px;isolation:isolate}
+.trackRow.picked{color:var(--ink);background:linear-gradient(105deg,#fff 35%,#fff 55%,color-mix(in srgb,var(--hue) 24%,white));border-color:var(--hue);box-shadow:0 0 0 2px var(--hue),0 6px #170d2a,0 0 25px color-mix(in srgb,var(--hue) 28%,transparent)}
+.trackRow.picked:before{content:'';position:absolute;left:-24px;border-left:14px solid var(--hue);border-block:11px solid transparent;filter:drop-shadow(0 3px 0 #100820)}
+.choose{height:100%;flex:1;text-align:left;gap:clamp(8px,1vw,16px);min-width:0}
+.art{height:82%;aspect-ratio:1;border-radius:10px;overflow:hidden;flex:none;box-shadow:inset 0 0 0 1px #ffffff57}
+.art svg{width:100%;height:100%;display:block}
+.trackcopy{min-width:0;flex:1}
+.trackname,.trackinfo,.tempo small{display:block}
+.trackname{font-size:clamp(16px,1.54vw,21px);font-weight:900;line-height:1.2;overflow-wrap:anywhere}
+.trackinfo,.tempo small{color:var(--dim);font:800 11px/1.3 var(--num);margin-top:5px;letter-spacing:.07em;white-space:pre}
+.tempo{text-align:center;font:italic 900 21px/1 var(--num);color:var(--hue)}
+.tempo small{margin-top:1px}
+.picked :is(.trackinfo,.tempo,.tempo small){color:#493457}
+.listen{width:41px;height:41px;font-size:17px;flex:none;background:#ffffff14;border-radius:50%;color:var(--hue);transition:transform .16s}
+.picked .listen{color:var(--ink);background:var(--hue)}
+.listen:hover{transform:scale(1.07)}
+.listening:after{content:'';position:absolute;bottom:0;left:3%;width:94%;height:4px;background:var(--hue);border-radius:4px;animation:listen var(--playtime) linear both;transform-origin:left}
+@keyframes listen{from{transform:scaleX(0)}to{transform:scaleX(1)}}
+.prefs{display:grid;gap:9px}
+.prefs>div{display:grid;grid-template-columns:56px 1fr 1fr;gap:10px;align-items:center;font-size:14px}
+.prefs span{font-size:13px;color:var(--dim)}
+.prefs button{min-height:38px;padding:6px 0;border-radius:12px;background:#211637;border:1px solid #59486e;white-space:nowrap}
+.prefs button[aria-pressed=true]{color:var(--ink);background:var(--mint);border-color:var(--mint)}
+#diffSeg [aria-pressed=true]{background:var(--gold);border-color:var(--gold)}
+.prefs small{display:block;opacity:.78;font-size:11px}
+.start-btn,.ghost-btn{position:relative;width:100%;border-radius:16px;min-height:48px;color:white;font-size:18px;font-weight:1000}
+.start-btn{background:linear-gradient(170deg,#ff68ac,#ff3683);box-shadow:inset 0 2px 0 #ffb4da,0 5px 0 #ae1a61,0 8px 0 #140a21;color:white;text-shadow:0 2px 0 #9c205e}
+.start-btn:hover{filter:brightness(1.08)}
+#startBtn{font-size:clamp(21px,3vh,29px);letter-spacing:.1em;height:clamp(48px,7.5vh,70px);margin:2px 0 8px}
+#startBtn:after,#startBtn:before{content:'❯❯';position:absolute;right:6%;color:#ffc6e3;font:900 20px var(--num);top:50%;transform:translateY(-50%)}
+#startBtn:before{left:6%;right:auto;transform:translateY(-50%) rotate(180deg)}
+#playNotice:empty{display:none}
+/* Stage */
+#field{position:absolute;inset:0;z-index:2;touch-action:none}
+.stage:not(.ingame)>:is(#field,.progress,.hud,.metrics,.shape-badge,.gauge-wrap,.judge-zone,.fever-banner,.section-banner,#partner,.countdown){display:none}
+.ingame{--side:calc((100% - var(--road)) / 2);background:radial-gradient(ellipse at 50% 43%,#55226d 0,#211040 51%,#100921 84%)}
+.ingame #sky{top:20%;opacity:.64}
+.ingame .dusk{opacity:.55}
+.ingame.fever{background:radial-gradient(ellipse at 50% 45%,#813062,#371440 55%,#1a0928)}
+.ingame.fever #sky{opacity:1}
+.progress,.hud,.metrics,.shape-badge,.gauge-wrap,.judge-zone,.fever-banner,.section-banner,#partner,.countdown{position:absolute;pointer-events:none;z-index:5}
+.progress{inset:0 0 auto;height:5px;background:#ffffff20}
+.progress-fill{height:100%;background:linear-gradient(90deg,var(--pink),var(--gold));border-radius:0 6px 6px 0;box-shadow:0 0 9px var(--pink)}
+.hud{inset:0 0 auto;padding:clamp(14px,3vh,32px) 3vw 0;align-items:flex-start;gap:10px}
+.spacer{flex:1}.score-label,.gauge-label{font:900 12px var(--num);color:var(--pink);letter-spacing:.18em}
+.score-value{font:italic 1000 clamp(24px,3.2vw,46px)/1.18 var(--num);letter-spacing:.03em}
+.time-left{font-size:13px;color:var(--dim)}
+.icon-btn{pointer-events:auto;border-radius:50%;background:#30204f;border:2px solid #785699;color:white;box-shadow:0 3px #0c081a;width:46px;height:46px;font:900 18px var(--num)}
+#pauseBtn{color:var(--ink);background:var(--pale);border:0}
+.metrics,.gauge-wrap{left:3vw;width:min(295px,calc(var(--side) - 4vw))}
+.metrics{top:28%;border-block:1px solid #e2a0ff52;padding:18px 0;max-height:53%}
+.song-chip{gap:10px}
+.song-chip .art{height:auto;width:23%;max-width:64px}
+#chipName{font-size:clamp(14px,1.35vw,19px);font-weight:900}
+#chipTempo,.songmeta{font-size:12px;color:var(--dim);margin-top:6px}
+.songmeta{justify-content:space-between;margin-top:13px;letter-spacing:.06em}
+.songmeta b{border-radius:6px;background:var(--gold);color:var(--ink);padding:3px 8px}
+#liveStats{margin-top:2.4vh;display:grid;gap:1.4vh}
+#liveStats div{display:flex;align-items:center;justify-content:space-between;font:900 clamp(11px,1.02vw,15px) var(--num);letter-spacing:.06em}
+#liveStats b{font-size:1.55em;color:white}
+.gauge-wrap{bottom:10%}
+.gauge{margin-top:7px;height:12px;border-radius:40px;background:#0d051d;box-shadow:0 0 0 2px #634678;overflow:hidden}
+.gauge-fill{height:100%;border-radius:40px;background:linear-gradient(90deg,var(--pink),#ffa29c);transition:width .16s}
+.fever .gauge-fill{background:var(--gold)}
+.shape-badge,.section-banner,.fever-banner{top:4.5%;left:50%;transform:translateX(-50%);text-align:center}
+.shape-badge{font:900 14px var(--num);letter-spacing:.12em;color:#ebdbff}
+.shape-badge .glyph{margin-right:6px;color:var(--gold)}
+.next{display:none}
+.section-banner,.fever-banner{white-space:nowrap;border-radius:50px;padding:4px 18px;align-items:center;gap:6px;background:white;color:var(--ink);font-size:clamp(14px,1.45vw,20px);font-weight:900;display:none;z-index:8;box-shadow:0 3px 0 var(--pink)}
+.section-banner .g{display:none}
+.section-banner canvas{width:34px;height:34px}
+.section-banner.show,.fever .fever-banner{display:flex}
+.stage:has(.section-banner.show) :is(.shape-badge,.fever-banner),.fever .shape-badge{display:none}
+.fever-banner{background:var(--gold);font:italic 1000 21px var(--num);padding:7px 18px}
+.judge-zone{width:51%;top:13.5%;left:24.5%;text-align:center}
+.judgment,.combo{font:italic 1000 min(5.1vw,6.4vh)/1.06 var(--num);letter-spacing:.04em;text-shadow:0 4px #210d3c,0 0 24px #fe79ec85;-webkit-text-stroke:1.3px currentColor}
+.perfect{color:var(--gold)}.great,.hold{color:var(--mint)}.miss{color:var(--pink)}.good{color:white}
+.combo{font-size:min(4.7vh,3.8vw);margin-top:3px}
+.combo small{color:#ff92be;font-size:.46em;letter-spacing:.13em;-webkit-text-stroke:0}
+.countdown.show{display:grid;place-items:center;inset:0;font:italic 1000 12vh var(--num);text-shadow:0 5px var(--pink),0 0 30px #371439}
+#partner{width:min(calc(var(--side) * 1.18),50vh);right:calc(var(--side) * .5);transform:translateX(50%);bottom:19%;aspect-ratio:1;z-index:3}
+#action,#performer{width:100%;position:relative}
+#performer{filter:drop-shadow(0 0 2px #fff) drop-shadow(0 6px 0 #1c0b37)}
+.platform{position:absolute;bottom:-3%;left:16%;width:68%;height:14%;background:radial-gradient(ellipse,#a457f5 5%,#60288d 55%,#ee92ff 58%,#3a184e 65%);border-radius:50%;box-shadow:0 0 0 3px #ffc8fa,0 6px 0 var(--pink),0 14px 0 #3b134b,0 18px 25px #eb43e57a}
+.halo{position:absolute;inset:9% 13% 17%;border-radius:50%;border:2px dashed #eb81ff91;outline:1px solid #c978ef88;outline-offset:6px;background:radial-gradient(circle,#da5bff88,transparent 70%)}
+#partner strong{position:absolute;top:113%;width:100%;text-align:center;font:italic 1000 min(2.1vw,28px) var(--num);letter-spacing:.08em;transform:rotate(-4deg);color:#f7d7ff;text-shadow:0 3px #b1348c}
+#partner em{color:var(--gold)}
+#partner[data-fx=perfect] .halo,#partner[data-fx=fever] .halo{box-shadow:0 0 40px #ffca5e4d;border-color:#ffda55}
+#partner[data-fx=great] .halo{border-color:var(--mint)}
+/* Results and pause */
+#pauseOverlay{background:#0d071dbd;backdrop-filter:blur(7px)}
+.panel-light{margin:auto;text-align:center;background:#221539;color:white;padding:26px;border-radius:24px;border:2px solid #885699;width:min(400px,96%);box-shadow:0 8px 0 var(--ink)}
+#timingDialog::backdrop{background:#0b051ecf}
+.offset{padding:14px 0;font-size:14px}
+.offset button{min-width:64px;min-height:40px;border-radius:13px;background:var(--gold);color:var(--ink);margin:7px 2px}
+.offset #timing,.offset #resetAdj{background:#140921;color:white;min-width:80px}
+.offset small{display:block;color:var(--dim);line-height:1.6;font-weight:700}
+.ghost-btn{border:2px solid #9076ad;font-size:16px;margin-top:14px;background:#160d2c}
+#endHero{position:relative;aspect-ratio:.84;display:grid;justify-items:center;width:min(100%,66vh);margin:auto}
+.result-head{position:absolute;top:0;transform:rotate(-6deg);font-size:clamp(36px,min(7vw,9vh),85px);text-shadow:0 5px 0 var(--pink);z-index:2}
+.result-head span,#award{color:var(--gold)}
+#endHero .disc{inset:14% 6% auto;aspect-ratio:1}
+#lastPose{position:absolute;top:12%;width:90%;filter:drop-shadow(0 4px white)}
+.rank{position:absolute;right:0;bottom:14%;font:italic 1000 min(12vw,17vh)/1 var(--num);transform:rotate(-10deg);color:var(--gold);-webkit-text-stroke:12px var(--ink);paint-order:stroke fill;text-shadow:0 8px 0 var(--pink)}
+.result-comment{position:absolute;top:95%;z-index:2;background:white;color:var(--ink);border-radius:20px;padding:10px 20px;text-align:center;box-shadow:0 4px 0 var(--pink)}
+.summary{text-align:center;gap:clamp(6px,1.5vh,15px)}
+#resultRecord{font-size:clamp(14px,1.4vw,20px);color:var(--mint)}
+.scoreTitle{font:900 13px var(--num);letter-spacing:.2em;color:var(--pink)}
+#resultScore{font:italic 1000 clamp(44px,7vh,75px)/1 var(--num);letter-spacing:.06em}
+#award{font:italic 900 21px var(--num)}
+#award:empty{display:none}
+.stat-grid,.stat-pair,.shape-stats{display:grid;grid-template-columns:1fr 1fr;gap:9px}
+.stat{padding:11px 13px;justify-content:space-between;background:#241637dc;border:1px solid #ffffff29;border-radius:12px;font:900 13px var(--num)}
+.stat .v{font-size:22px}
+.plain{color:var(--dim)}
+.shape-stats{grid-template-columns:repeat(4,1fr);font-size:13px}
+.shape-stats canvas{width:clamp(34px,6vh,58px)}
+.shape-stats .count{font-size:16px;color:var(--gold)}
+.summary .ghost-btn{margin-top:3px}
+@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
+.countdown:not(.show){display:none}
+#titleOverlay .trackRow:not(.picked):hover{border-color:var(--hue)}
+@media(min-width:760px) and (max-width:1000px){
+ .lobby,#resultOverlay>.panel{gap:32px}
+ .trackname{font-size:14px}.trackinfo{font-size:9px}
+ .mini{gap:5px;font-size:10px}.mini canvas{width:22px}
+ .trackRow{gap:6px;padding-right:7px;max-height:64px}
+ .tempo{font-size:17px}.listen{width:34px;height:34px}
+ .sign{font-size:16px}.stat .v{font-size:16px}.stat{font-size:11px;padding:10px 7px}
+ .prefs>div{grid-template-columns:44px 1fr 1fr}
+ .metrics{top:25%}.song-chip{flex-wrap:wrap}.song-chip .art{display:none}
+ .result-comment{font-size:13px}
+ #partner{bottom:28%}
+ .headline h2{font-size:21px}
+ #openTiming{padding:8px 7px;font-size:11px}
+}
+@media(max-height:680px) and (min-width:760px){
+ .keyart{width:min(85%,51vh);margin:1.2vh 0}
+ .brand{width:min(93%,53vh)}
+ .kana{font-size:16px}
+ .sign{font-size:16px}
+ .picker{gap:8px}.tracklist{gap:7px}.trackRow{height:clamp(48px,9vh,62px)}
+ .prefs{gap:6px}.prefs button{padding:4px 0;min-height:33px;font-size:13px}
+ .headline h2{font-size:23px}
+ .albums button{padding:6px 2px;font-size:14px}
+ .summary{gap:7px}.summary button{min-height:40px}
+ .judge-zone{top:14%}.section-banner,.shape-badge,.fever-banner{top:3.5%}
+ .section-banner,.fever-banner{font-size:14px}.section-banner canvas{width:24px;height:24px}
+ .metrics{top:24%;padding:11px 0}
+ #liveStats{gap:6px;margin-top:10px}
+ .songmeta{margin-top:6px}
+ .song-chip .art{height:38px;width:38px}
+ .stat{padding-block:7px}
+ .score-value{font-size:25px}
+ .gauge-wrap{bottom:9%}
+ #partner{bottom:21%}
+}
+@media(max-width:759px){
+ .overlay{padding:10px max(12px,env(safe-area-inset-right)) max(12px,env(safe-area-inset-bottom)) max(12px,env(safe-area-inset-left))}
+ .lobby,#resultOverlay>.panel{display:block;width:min(100%,505px)}
+ .bill{display:grid;grid-template-columns:1.55fr 1fr;position:relative;grid-template-rows:auto auto;margin-bottom:10px}
+ .brand{width:100%;align-self:end;margin-top:8px}
+ .keyart{grid-area:1/2/3/3;width:min(100%,20vh);margin:0}
+ .sign,.p4,.inputhint{display:none}
+ .pop{font-size:24px;-webkit-text-stroke:1px var(--ink)}
+ .kana{font-size:14px;letter-spacing:.04em;-webkit-text-stroke:4px #130928}
+ .tips{align-self:start}.mini{gap:5px;margin:12px auto 0}
+ .mini div{flex:1;flex-direction:column;font-size:10px;gap:1px}.mini canvas{width:25px}
+ .picker{gap:clamp(7px,1.35vh,13px)}
+ .headline h2{font-size:23px}.albums button{font-size:14px;padding:5px 1px}
+ #openTiming{font-size:11px;padding:7px 11px}
+ .trackRow{height:clamp(52px,7.65vh,74px);border-radius:13px;padding:0 8px 0 5px;gap:8px}
+ .tracklist{gap:8px;margin-block:3px}
+ .choose{gap:8px}
+ .trackname{font-size:clamp(13px,3.75vw,17px)}
+ .trackinfo,.tempo small{font-size:9px;margin-top:3px}
+ .tempo{font-size:17px}
+ .trackRow.picked:before{display:none}
+ .listen{width:36px;height:36px;font-size:15px}
+ .prefs>div{grid-template-columns:45px 1fr 1fr;gap:7px}
+ .prefs{gap:7px}.prefs button{padding:4px 0;min-height:36px}
+ #startBtn{height:clamp(46px,6.8vh,62px);margin-top:0}
+ .metrics{display:none}
+ .hud{padding:16px 14px 0;gap:7px}
+ .score-value{font-size:clamp(20px,6vw,27px)}
+ .score-label{font-size:10px}.time-left{font-size:11px}
+ .icon-btn{width:41px;height:41px;font-size:17px}
+ .gauge-wrap{top:auto;bottom:max(13px,env(safe-area-inset-bottom));width:54%;left:23%}
+ .gauge-label{display:none}.gauge{height:7px}
+ #partner{width:min(39vw,20.3vh);right:13.8%;bottom:auto;top:11%}
+ .halo{inset:8% 17% 19%;outline:none}
+ .platform{width:60%;left:20%;bottom:0;box-shadow:0 0 0 1px #ffd8fc,0 2px 0 var(--pink),0 6px #421556}
+ #partner strong{display:none}
+ .judge-zone{top:19%;width:66%;left:5%}
+ .judgment{font-size:clamp(20px,6vw,32px);-webkit-text-stroke:.7px currentColor}
+ .combo{font-size:clamp(21px,5.6vw,30px);-webkit-text-stroke:.5px currentColor}
+ .combo small{font-size:12px}
+ .section-banner,.fever-banner,.shape-badge{top:11.5%;left:38%;padding:3px 8px;font-size:12px}
+ .section-banner .quote{display:none}.section-banner canvas{width:23px;height:23px}
+ .fever-banner{font-size:14px}.shape-badge{font-size:11px}
+ #endHero{width:100%;height:clamp(130px,23vh,235px);aspect-ratio:auto;display:block}
+ #endHero .disc{inset:auto 4% 7% auto;height:85%}
+ #lastPose{top:0;right:-3%;width:auto;height:96%}
+ .result-head{top:6%;left:4%;font-size:clamp(24px,9vw,42px)}
+ .rank{left:4%;right:auto;bottom:5%;font-size:min(22vw,13vh);-webkit-text-stroke-width:8px}
+ .result-comment{top:auto;bottom:16%;left:27%;max-width:36%;border-radius:12px;font-size:12px;padding:6px 8px}
+ .summary{gap:clamp(7px,1.3vh,13px);margin-top:7px}
+ #resultRecord{font-size:13px}
+ .stat{font-size:11px;padding:8px 10px}.stat .v{font-size:18px}
+ #resultScore{font-size:clamp(35px,5.5vh,48px)}
+ .summary .ghost-btn{min-height:43px}
+ #award{font-size:17px}
+ .shape-stats .name{font-size:12px}
+}
+@media(max-width:759px) and (max-height:745px){
+ .keyart{width:min(17vh,100%)}
+ .mini canvas{width:20px}.mini{margin-top:6px}
+ .bill{margin-bottom:5px}.brand{max-width:26vh}
+ .picker{gap:7px}.headline h2{font-size:20px}
+ .trackRow{height:clamp(44px,7.9vh,54px)}
+ .prefs button{min-height:31px;font-size:13px}
+ .section-banner,.fever-banner,.shape-badge{top:13.7%}
+ .judge-zone{top:20.5%}
+ .hud{padding-top:12px}
+ #partner{top:12%}
+ #endHero{height:20vh}.stat{padding-block:5px}.summary{gap:6px}
+ .result-comment{font-size:10px}.summary button{min-height:40px}
+ .shape-stats .name{display:none}
+}
+@media(max-width:360px){
+ .mini div{font-size:9px}.mini{gap:0}
+ .trackRow{gap:5px;padding-right:4px}
+ .listen{width:33px;height:33px}
+ .choose{gap:6px}.trackname{font-size:12.5px}
+ .prefs>div{grid-template-columns:38px 1fr 1fr}.prefs span{font-size:11px}
+ .trackinfo{font-size:8px}.stat{padding:6px;font-size:10px}
+ .section-banner{font-size:10px}
+}
+@media(max-height:605px) and (max-width:759px){
+ .overlay{padding-block:7px 10px}
+ .picker,.prefs{gap:5px}.tracklist{gap:6px}
+ .brand{margin-top:0}.mini{margin-top:5px}
+ .headline h2{font-size:18px}
+ #openTiming{padding:5px 9px}
+ .trackRow{height:45px}
+ .bill{margin-bottom:4px}
+ .prefs button{min-height:29px;padding:3px 0}
+ .albums button{padding:3px}
+ #startBtn{min-height:40px;height:40px;font-size:18px}
+ .stat-grid,.stat-pair{gap:5px}
+ .shape-stats canvas{width:30px}
+ .summary{gap:4px}
+ .summary .ghost-btn{min-height:35px;margin-top:6px}
+}
+@media(min-width:620px) and (max-height:520px){
+ .overlay{padding:7px 12px 10px}
+ .lobby{display:grid;width:min(930px,99%);grid-template-columns:.85fr 1.2fr;gap:24px}
+ .bill{display:grid;grid-template-columns:1fr;grid-template-rows:auto auto auto;gap:5px;margin:0 0 80px;position:static}
+ .brand{margin:0;width:48vh;max-width:100%}.kana{font-size:12px}
+ .keyart{width:44vh;grid-area:auto;margin:0}
+ .mini{margin:0}.mini div{font-size:10px;flex-direction:row}.mini canvas{width:20px}
+ .sign,.inputhint{display:none}.pop{font-size:25px}
+ .lobby{position:relative}
+ .prefs{position:absolute;bottom:10px;left:0;width:38%;gap:5px}
+ .prefs>div{grid-template-columns:35px 1fr 1fr;gap:4px}
+ .prefs button{font-size:11px;min-height:29px;padding:3px}
+ .prefs small,.prefs span{font-size:10px}
+ .picker{gap:6px}.albums button{font-size:12px;padding:4px}
+ .headline h2{font-size:19px}.trackRow{height:clamp(40px,12.3vh,53px)}
+ #openTiming{padding-block:6px}
+ .tracklist{gap:6px}#startBtn{min-height:36px;height:10vh;font-size:17px}
+ .trackname{font-size:13px}.listen{width:32px;height:32px}
+ .metrics{top:38%;border:0;padding:0}
+ #liveStats,.song-chip .art,.songmeta,.metrics #chipTempo{display:none}
+ .gauge-wrap{bottom:14%}#partner{bottom:17%;top:auto}
+ .judge-zone{top:13%;left:25%;width:50%}.judgment{font-size:5.3vh}
+ .combo{font-size:4.6vh}
+ .section-banner,.shape-badge,.fever-banner{top:2%;left:50%;font-size:12px;padding:2px 10px}
+ .section-banner canvas{width:22px}
+ .section-banner .quote,.shape-stats .name,#resultShape{display:none}
+ #resultOverlay>.panel{display:grid;grid-template-columns:1fr 1.3fr;gap:28px}
+ #endHero{width:60vh;height:75vh}
+ #endHero .disc{inset:14% 6% auto;height:auto}
+ #lastPose{height:auto;width:90%;top:14%;right:5%}
+ .rank{bottom:15%;left:auto;right:0;font-size:17vh}
+ .result-head{font-size:10vh}.result-comment{top:92%;bottom:auto;left:auto;max-width:none;font-size:11px;padding:5px 9px}
+ .summary{gap:5px;margin:0}.summary button,.summary .ghost-btn{min-height:33px;font-size:14px}
+ .stat{padding:3px 8px;font-size:10px}.stat .v{font-size:15px}.stat-grid,.stat-pair{gap:5px}
+ .scoreTitle{display:none}#resultScore{font-size:29px}.shape-stats canvas{width:25px}.shape-stats .count{font-size:11px}
+ #award{font-size:13px}
+}
+#performer{aspect-ratio:1}#performer .sprite{position:absolute;inset:0}
+#showPose{position:absolute;inset:0;z-index:4;border-radius:40%}
+#poseText{display:none}
+#partner{pointer-events:none}
+#partner:is([data-fx=perfect],[data-fx=fever]) #action:before,#partner:is([data-fx=perfect],[data-fx=fever]) #action:after{position:absolute;font-size:min(3.2vw,5.6vh);content:'✦';color:#ffed82;text-shadow:0 0 12px #ff6b9f;left:12%;top:44%}
+#partner:is([data-fx=perfect],[data-fx=fever]) #action:after{top:20%;left:80%;font-size:min(2.3vw,4vh)}
+@media(max-width:759px),(max-height:520px){
+ #poseText:not(:empty){display:block;position:absolute;right:0;bottom:0;padding:3px 7px;z-index:4;background:var(--ink);pointer-events:none;border-radius:10px;border:1px solid var(--pink);font:900 10px var(--num)}
+}
+@media(max-width:759px){
+ #partner{right:15%}
+ #partner:is([data-fx=perfect],[data-fx=fever]) #action:before{left:15%}
+}
+@media(min-width:760px){
+ .metrics,.gauge-wrap{width:min(295px,calc(var(--side) - 6.7vw))}
+ .ingame #partner{width:min(calc(var(--side) * 1.12),49vh)}
+}
+@media(min-width:620px) and (max-width:759px) and (max-height:520px){
+ #partner{width:min(27vw,43vh);bottom:17%}
+ .judge-zone{top:14%}.shape-badge{top:3%}
+}
+@media(max-height:580px) and (min-width:760px){
+ .stat-grid,.stat-pair{gap:5px}
+ .stat{padding-block:4px}
+ .shape-stats .name{display:none}
+ .gauge-wrap{bottom:7%}
 }
-@media(max-width:370px){.diffLine{gap:6px}.diffLine .seg button{font-size:13px}.diffLine .seg{gap:5px}}
+
 </style>
 </head>
 <body>
 <main class="app">
   <section class="stage" id="stage" aria-label="SHAPE UP! ぽっぷ☆リズム">
     <div class="stars" id="stars"></div>
-    <div class="moon"></div>
-    <div class="cloud" style="top:16%;left:8%"></div>
-    <div class="cloud" style="top:26%;right:10%"></div>
-    <div class="cloud" style="top:10%;left:38%"></div>
-    <div class="floor"></div>
-
+    <div class="dusk" aria-hidden="true"></div><div id="sky" aria-hidden="true"></div>
     <canvas id="field" aria-label="プレイ画面。ノーツは奥から近づいて大きくなりながら丸から変形し、形によって叩き方が変わります"></canvas>
 
     <div class="progress"><div class="progress-fill" id="progressFill"></div></div>
@@ -551,17 +432,16 @@
       <div class="combo" id="combo"></div>
     </div>
 
-    <div class="mascot-wrap" aria-hidden="true">
-      <div class="speech" id="speech">ねむいけど、かたち変えるよ…</div>
-      <canvas id="mascot" class="mascot" width="200" height="200"></canvas>
-    </div>
-
-    <div class="song-chip" aria-hidden="true">
-      <div class="t" id="chipName"></div>
-      <div class="s"><span id="chipTempo"></span><br><span id="chipDiff">ふつう</span>・<span id="chipCount"></span>ノーツ</div>
+    <aside id="partner" aria-label="紫藤すみれ">
+      <div class="halo"></div><div class="platform"></div>
+      <div id="action"><div id="performer"></div></div>
+      <strong>SUMIRE <em>★</em></strong>
+    </aside>
+    <div class="metrics"><div class="song-chip"><span id="songGlyph" class="art"></span><div class="songtext"><div id="chipName"></div><div id="chipTempo"></div></div></div>
+     <div class="songmeta"><b id="chipDiff"></b> <span><span id="chipCount"></span> NOTES</span></div>
+     <div id="liveStats"><div class="perfect">PERFECT<b id="lperfect">0</b></div><div class="great">GREAT<b id="lgreat">0</b></div><div class="good">GOOD<b id="lgood">0</b></div><div class="miss">MISS<b id="lmiss">0</b></div></div>
     </div>
-
-    
+    <div id="speech" hidden></div>
 <div class="countdown" id="countdown"></div>
 
     <dialog id="timingDialog" class="panel panel-light" aria-labelledby="adjTitle">
@@ -570,57 +450,61 @@
       <small>音より先に枠に着くなら＋、遅いなら−<br>中央を押すと 0 ms に戻ります</small></div>
       <form method="dialog"><button class="start-btn">決定</button></form>
     </dialog>
-    <!-- title -->
-    <div class="overlay show" id="titleOverlay">
-      <div class="panel">
-        <p class="title-meta" id="titleMeta"></p>
-        <h1 class="game-title">SHAPE <span class="up">UP</span><span class="bang">!</span></h1>
-        <p class="game-subtitle">ぽっぷ☆リズム</p>
-
-        <div class="mascot-band" aria-label="形ごとの叩き方">
-          <div class="cell"><canvas class="mascot-canvas" data-type="tap" width="144" height="144" role="img" aria-label="●ぽん"></canvas><div class="name">ぽん</div><div class="how">タップ！</div></div>
-          <div class="cell"><canvas class="mascot-canvas" data-type="hold" width="144" height="144" role="img" aria-label="■とろん"></canvas><div class="name">とろん</div><div class="how">長押し！</div></div>
-          <div class="cell"><canvas class="mascot-canvas" data-type="slide" width="144" height="144" role="img" aria-label="▲すい"></canvas><div class="name">すい</div><div class="how">追ってタップ！</div></div>
-          <div class="cell"><canvas class="mascot-canvas" data-type="star" width="144" height="144" role="img" aria-label="★きらり"></canvas><div class="name">きらり</div><div class="how">ボーナス！</div></div>
-        </div>
-        <p class="title-how">奥からくる形が、<b>枠に重なったらタップ！</b></p>
-
-        <div class="milk-sheet">
-          <div class="albums" role="group" aria-label="曲の種類"><button id="albumV">ボーカル<b>4</b></button><button id="albumO">オリジナル<b>3</b></button></div>
-          <div class="albumLabel">曲を選ぶ <span>▶ 試聴　■ 停止</span></div>
-          <div class="tracklist" role="group" aria-label="選曲">
-          <div class="trackRow">
-            <button type="button" class="choose"><span class="vinyl">01</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
-            <button type="button" class="listen">▶</button>
-          </div>
-          <div class="trackRow">
-            <button type="button" class="choose"><span class="vinyl">02</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
-            <button type="button" class="listen">▶</button>
-          </div>
-          <div class="trackRow">
-            <button type="button" class="choose"><span class="vinyl">03</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
-            <button type="button" class="listen">▶</button>
-          </div>
-          <div class="trackRow">
-            <button type="button" class="choose"><span class="vinyl">04</span><span><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button>
-            <button type="button" class="listen">▶</button>
-          </div>
-          </div>
-          <div id="lengths" class="lengths" role="group" aria-label="演奏時間"><button data-cut="full">フル</button><button data-cut="short">サビ 約30秒</button></div>
-          <div class="diffLine"><button id="openTiming" aria-haspopup="dialog">音ズレ調整<small id="adjVal"></small></button>
-<div class="seg" id="diffSeg" role="group" aria-label="むずかしさ">
-            <button type="button" data-diff="easy" aria-pressed="false">かんたん<small id="cnt-easy"></small></button>
-            <button type="button" data-diff="normal" aria-pressed="true">ふつう<small id="cnt-normal"></small></button>
-          </div>
-          </div>
-          <p id="playNotice" role="status"></p><button class="start-btn" id="startBtn">▶ スタート</button>
-        </div>
-        
-<p class="howto">
-          PC は <kbd>D</kbd> <kbd>F</kbd> <kbd>J</kbd> <kbd>K</kbd> ／ スマホは枠をタップ・長押し
-        </p>
-      </div>
-    </div>
+<div class="overlay show" id="titleOverlay">
+ <div class="lobby">
+  <div class="bill">
+   <div class="brand"><h1><svg viewBox="-15 -15 464 136" role="img" aria-label="SHAPE UP!" xmlns="http://www.w3.org/2000/svg">
+ <defs>
+ <linearGradient id="shine" x2="0" y2="1"><stop stop-color="white"/><stop offset=".56" stop-color="white"/><stop offset=".57" stop-color="#ffdfef"/><stop offset="1" stop-color="#ffb7df"/></linearGradient>
+ <linearGradient id="up" x2="0" y2="1"><stop stop-color="#fff499"/><stop offset=".54" stop-color="#ffe666"/><stop offset=".55" stop-color="#ffcc36"/><stop offset="1" stop-color="#ffae32"/></linearGradient>
+ <path id="p" fill-rule="evenodd" d="M0 0H26Q54 0 54 27Q54 54 28 54H21V78H0Z M21 18V36H25Q34 36 34 27Q34 18 25 18Z"/>
+ <g id="word" stroke-linecap="round" stroke-linejoin="round" transform="translate(12 0) skewX(-8)">
+ <path d="M50 6Q41 0 26 0Q0 0 0 24Q0 39 19 46Q32 50 30 56Q29 64 6 55L0 73Q8 79 24 79Q52 79 52 54Q52 37 30 30Q18 26 22 21Q25 16 44 23Z"/>
+ <path transform="translate(57)" d="M0 0H20V29H34V0H54V78H34V48H20V78H0Z"/>
+ <path transform="translate(113)" fill-rule="evenodd" d="M0 78L17 0H46L64 78H42L40 65H23L21 78Z M26 48H37L31.5 17Z"/>
+ <use href="#p" x="181"/>
+ <path transform="translate(239)" d="M0 0H46V18H20V30H42V47H20V60H46V78H0Z"/>
+ <g transform="translate(298 -4)">
+ <path d="M0 0H21V49Q21 61 28 61Q36 61 36 49V0H56V51Q56 80 28 80Q0 80 0 51Z"/>
+ <use href="#p" x="61"/>
+ <path transform="translate(119)" d="M0 0H25L20 48H4Z M12 50L17 59L27 60L20 68L21 79L12 74L2 79L4 68L-4 60L7 59Z"/>
+ </g></g></defs>
+ <g stroke-linejoin="round">
+ <use href="#word" y="9" stroke="#1a0730" stroke-width="21"/>
+ <use href="#word" y="7" stroke="#ff338a" stroke-width="14"/>
+ <use href="#word" stroke="#1a0730" stroke-width="8"/>
+ <use href="#word" fill="url(#shine)"/>
+ <clipPath id="end"><path d="M306 -7H460V86H294Z"/></clipPath>
+ <use href="#word" fill="url(#up)" clip-path="url(#end)"/>
+ </g>
+</svg>
+</h1><div class="kana">ぽっぷ<span>★</span>リズム</div></div>
+   <div class="keyart">
+    <div class="disc"></div><div class="spin"></div>
+    <span class="pop p1">★</span><span class="pop p2">✦</span><span class="pop p3">♪</span><span class="pop p4">✦</span>
+    <div id="cover" class="sprite idle"></div>
+    <div class="sign">SUMIRE<span>★</span><small id="poseLabel">紫藤すみれ</small></div>
+    <button id="showPose" aria-label="すみれのポーズを切り替え" title="タップでポーズをチェック"></button><b id="poseText" aria-live="polite"></b>
+   </div>
+   <div class="tips"><div class="mini"><div><canvas class="mascot-canvas" width="100" height="100" data-type="tap"></canvas>タップ</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="hold"></canvas>長押し</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="slide"></canvas>移動先で</div><div><canvas class="mascot-canvas" width="100" height="100" data-type="star"></canvas>ボーナス</div></div><div class="inputhint">枠に重なったらタップ！ <kbd>D</kbd> <kbd>F</kbd> <kbd>J</kbd> <kbd>K</kbd></div></div>
+  </div>
+  <section class="picker">
+   <div class="headline"><h2>MUSIC <i>SELECT</i></h2><button id="openTiming" aria-haspopup="dialog">音ズレ調整 <b id="adjVal"></b></button></div>
+   <div class="albums" role="group" aria-label="曲の種類"><button id="albumV">ボーカル <b>04</b></button><button id="albumO">オリジナル <b>03</b></button></div>
+   <div class="tracklist" role="group" aria-label="曲を選ぶ">
+      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div>
+      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div>
+      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div>
+      <div class="trackRow"><button class="choose"><span class="art"></span><span class="trackcopy"><span class="trackname"></span><span class="trackinfo"></span></span><span class="tempo"></span></button><button class="listen">▶</button></div></div>
+   <div class="prefs">
+    <div class="lengths" id="lengths"><span>長さ</span><button data-cut="full">フル</button><button data-cut="short">サビ 約30秒</button></div>
+    <div id="diffSeg"><span>難易度</span><button data-diff="easy" aria-pressed="false">かんたん<small id="cnt-easy"></small></button><button data-diff="normal" aria-pressed="true">ふつう<small id="cnt-normal"></small></button></div>
+   </div>
+   <p id="playNotice" role="status"></p>
+   <button class="start-btn" id="startBtn">▶ スタート</button>
+  </section>
+ </div>
+</div>
 
     <!-- pause -->
     <div class="overlay" id="pauseOverlay">
@@ -636,10 +520,16 @@
     <!-- result -->
     <div class="overlay" id="resultOverlay">
       <div class="panel">
-        <p class="result-head">けっかはっぴょう</p>
-        <p id="resultRecord"></p><div class="rank" id="rank">S</div>
-        <div class="result-score" id="resultScore">0000000</div>
-        <p class="result-comment" id="resultComment">おつかれさま〜</p>
+        <div id="endHero">
+           <div class="result-head">RESULT<span>★</span></div>
+           <div class="disc"></div><div class="sprite idle" id="lastPose"></div>
+           <div id="rank" class="rank">S</div>
+           <div class="result-comment" id="resultComment"></div>
+        </div>
+        <div class="summary">
+          <p id="resultRecord"></p>
+          <div class="scoreTitle">TOTAL SCORE</div><div id="resultScore"></div>
+          <div id="award"></div>
         <div class="stat-grid">
           <div class="stat"><div class="k perfect">PERFECT</div><div class="v" id="stPerfect">0</div></div>
           <div class="stat"><div class="k great">GREAT</div><div class="v" id="stGreat">0</div></div>
@@ -653,7 +543,7 @@
         <div class="result-shape" id="resultShape">到達 SHAPE Lv.1 <span class="glyph">●</span> まる</div>
         <div class="shape-stats" id="shapeStats" aria-label="形ごとの成功数"><div class="cell"><canvas class="result-mascot" data-type="tap" width="128" height="128" role="img" aria-label="●ぽん"></canvas><div class="name">ぽん</div><div class="count">0 / 0</div></div><div class="cell"><canvas class="result-mascot" data-type="hold" width="128" height="128" role="img" aria-label="■とろん"></canvas><div class="name">とろん</div><div class="count">0 / 0</div></div><div class="cell"><canvas class="result-mascot" data-type="slide" width="128" height="128" role="img" aria-label="▲すい"></canvas><div class="name">すい</div><div class="count">0 / 0</div></div><div class="cell"><canvas class="result-mascot" data-type="star" width="128" height="128" role="img" aria-label="★きらり"></canvas><div class="name">きらり</div><div class="count">0 / 0</div></div></div>
         <button class="start-btn retry-btn" id="retryBtn">↻ もういっかい</button>
-        <button class="ghost-btn" id="toTitleBtn">曲を選びなおす</button>
+        <button class="ghost-btn" id="toTitleBtn">選曲にもどる</button></div>
       </div>
     </div>
   </section>
@@ -690,8 +580,8 @@
 var countdownEl = document.getElementById("countdown");
 var speechEl = document.getElementById("speech");
 var bannerEl = document.getElementById("sectionBanner");
-/* よなかのプリンセッション 5色 */
-var C_NIGHT = "#180F22", C_PINK = "#FF609D", C_MILK = "#FFF5E5", C_MINT = "#5EEAD4", C_GOLD = "#FFD166";
+/* Shape Up! stage palette */
+var C_NIGHT="#120c29",C_PINK="#ff539d",C_MILK="#f9f5ff",C_MINT="#52f4e2",C_GOLD="#ffdb55";
 var LANE_COLORS = [C_PINK, C_MINT, C_MILK, C_GOLD]; // D / F / J / K
 var TYPE_COLOR = { tap: C_PINK, hold: C_MILK, slide: C_MINT, star: C_GOLD }; // マスコット固有色
 var TYPE_MASCOT = { tap: "ぽん", hold: "とろん", slide: "すい", star: "きらり" };
@@ -707,9 +597,89 @@
   { combo: 70, glyph: "★", name: "ほし" }
 ];
 
+/* ---------------- Sumire ---------------- */
+function skyline(){
+ let s=243;const rand=()=>((s=s*16807%2147483647)/2147483647);
+ const blocks=[];
+ for(let i=0;i<52;i++){
+   let h=12+rand()*63;
+   blocks.push('<i style="height:'+h+'%;--neon:'+(i%3?'#a576fe':'#ff64c5')+';opacity:'+(0.48+rand()*.48)+'"></i>');
+ }
+ document.getElementById('sky').innerHTML=blocks.join('');
+}
+function sleeve(i){
+ const inks=[['#ff2981','#7428cd'],['#0dceec','#3534b9'],['#7458ff','#ffc6fb'],['#ffcb35','#ff3356'],['#ff75bd','#7c3efb'],['#664eee','#191751'],['#44ffbe','#0b86bd']][i];
+ const icons=[
+ '<path d="M32 53L9 31V18L15 12H26L32 18L38 12H49L55 18V31Z" fill="#fff5fc"/><path d="M4 31H22L26 24L32 39L38 28L42 32H60" fill="none" stroke="#ff2784" stroke-width="4"/>',
+ '<circle cx="32" cy="33" r="18" fill="#afffff"/><path d="M15 35Q32 24 48 23A18 18 0 0135 50Z" fill="#5b68ff"/><ellipse cx="32" cy="33" rx="30" ry="7.5" fill="none" stroke="#fff" stroke-width="3" transform="rotate(-26 32 33)"/>',
+ '<path d="M15 52V28A17 17 0 0149 28V52Z" fill="#4233a4" stroke="#fff" stroke-width="3"/><path d="M25 51V32A7 7 0 0139 32V51L58 64H6Z" fill="#ffdcfe"/><path d="M17 57H48M23 52H41M12 61H54" stroke="#a165ff" stroke-width="2"/>',
+ '<path d="M34 4L9 37H29L21 60L56 25H36L51 4Z" fill="#fff7c0" stroke="#cf3063" stroke-width="3"/>',
+ '<path d="M30 5L39 21L58 24L45 38L47 56L30 48L14 56L17 38L4 24L22 21Z" fill="#ffdf46" stroke="#fff" stroke-width="3"/>',
+ '<path d="M39 9A23 23 0 1039 55Q7 32 39 9" fill="#ffd264"/><path d="M40 14L43 24L53 27L43 31L39 44L36 31L25 27L36 24Z" fill="#fff"/>',
+ '<path d="M7 12L27 32L7 52M30 12L50 32L30 52" stroke="white" stroke-width="10" fill="none"/>'
+ ];
+ return '<svg viewBox="0 0 64 64" aria-hidden="true"><rect width="64" height="64" fill="'+inks[1]+'"/><path fill="'+inks[0]+'" d="M0 0H64V7L0 55ZM64 17L0 64H10L64 25ZM64 34L22 64H64Z"/><g fill="white"><path d="M6 8H16M11 3V13M51 48H61M56 43V53" stroke="#fff" stroke-width="2"/><circle cx="53" cy="8" r="2"/><circle cx="6" cy="43" r="1.6"/></g>'+icons[i]+'</svg>';
+}
+let pose='idle',reactAt=-10,holdUntil=-10,feverStart=-20;
+function changePose(k){
+ if(k===pose)return;
+ pose=k;$('performer').dataset.pose=k;for(const el of $('performer').children)el.style.opacity=el.classList.contains(k)?1:0;
+}
+function resetPose(){
+ pose='';changePose('idle');reactAt=holdUntil=feverStart=-10;
+ $('action').style.transform='';$('partner').dataset.fx='';
+}
+function reactTo(kind){
+ const t=songTime(), fever=stage.classList.contains('fever');
+ if(fever&&feverStart<0)feverStart=t;
+ if(kind!=='miss'&&t-feverStart<.51&&fever&&pose==='fever')return;
+ if(t-reactAt<.095&&pose==='miss')return;
+ const k=kind==='miss'?'miss':fever&&t-feverStart<.56?'fever':kind;
+ const again=pose===k&&t-reactAt<.29;changePose(k);
+ if(!again)reactAt=t;
+ holdUntil=t+(k==='miss'?.61:k==='fever'?.68:Math.max(.38,BEAT*1.08));
+ $('partner').dataset.fx=k;
+}
+function dance(t,beat){
+ const fever=stage.classList.contains('fever');
+ if(!fever)feverStart=-20;
+ if(t>holdUntil){
+   changePose(fever?'fever':'idle');
+   if($('partner').dataset.fx)$('partner').dataset.fx='';
+ }
+ if(reducedMotion)return;
+ const dt=Math.max(0,t-reactAt);
+ const v=Math.min(1,dt/.35), jump=4*v*(1-v);
+ const pulse=(1-Math.cos(beat*Math.PI*2))*.5;
+ const y=pose==='miss'?jump*2:pose==='perfect'?-2-jump*5:pose==='fever'?-1.6-pulse*4:pose==='great'?-jump*3:-pulse*.95;
+ const x=pose==='miss'?Math.sin(v*Math.PI*5)*(1-v)*2:0;
+ $('action').style.transform='translate3d('+x.toFixed(2)+'%,'+y.toFixed(2)+'%,0)';
+}
+function preparePartner(){
+ const gallery=['idle','perfect','great','good','miss','fever'];
+ const label=['紫藤すみれ','PERFECT','GREAT','GOOD','MISS','FEVER'];
+ const cover=document.getElementById('cover');
+ let page=0;
+ for(const kind of gallery){
+  const layer=document.createElement('span');
+  layer.className='sprite '+kind;
+  layer.style.opacity=kind==='idle'?1:0;
+  document.getElementById('performer').append(layer);
+ }
+ document.getElementById('showPose').onclick=()=>{
+  page=(page+1)%gallery.length;
+  cover.className='sprite '+gallery[page];
+  document.getElementById('poseLabel').textContent=label[page];
+  document.getElementById('poseText').textContent=label[page];
+  if(!reducedMotion&&cover.animate)cover.animate([{translate:'0 0'},{translate:'0 -4%'},{translate:'0 0'}],{duration:240,easing:'ease-out'});
+ };
+}
+preparePartner();
+
 /* ---------------- background stars ---------------- */
 (function makeStars() {
   var box = document.getElementById("stars");
+  skyline();
   var colors = [C_MILK, C_PINK, C_GOLD, C_MINT];
   for (var i = 0; i < 90; i++) {
     var s = document.createElement("div");
@@ -1133,7 +1103,7 @@
 let songBuffer=null,loadedKey='',want=0,previewSrc=null,loading=false,serial=Promise.resolve();
 const $=id=>document.getElementById(id);
 const rows=Array.from(document.querySelectorAll('.trackRow'));
-const sounds=['#FF609D','#5EEAD4','#FFD166','#FFF5E5'];
+const sounds=['#ff5ca8','#51f4ed','#cf9aff','#ffcf49'];
 const genres=['ARCADE POP','SPEED POP','DANCE POP','ELECTRO ROCK'];
 const modes=['full','short'];
 const labelMode=()=>vocal?(cut==='full'?'フル':'サビ'):'オリジナル';
@@ -1162,19 +1132,19 @@
     row.classList.toggle('picked',sel);
     row.querySelector('.choose').setAttribute('aria-pressed',sel);
     row.style.setProperty('--hue',vocal?sounds[i]:item.color);
+    row.querySelector('.art').innerHTML=sleeve(vocal?i:i+4);
     row.querySelector('.trackname').textContent=item.name;
     row.querySelector('.trackinfo').textContent=(vocal?genres[i]:item.genre)+'   /   '+clock(vocal?item[cut].duration/1000:3960/item.bpm);
     row.querySelector('.tempo').innerHTML=item.bpm+'<small>BPM</small>';
     row.querySelector('.listen').setAttribute('aria-label',item.name+'の試聴・停止');
   });
   ['normal','easy'].forEach(d=>$('cnt-'+d).textContent=buildChart(d).length+' ノーツ');
-  $('chipName').textContent='♪ '+s.name;
+  $('songGlyph').innerHTML=sleeve(vocal?recordId:selected);$('chipName').textContent=s.name;
   $('chipTempo').textContent='BPM '+BPM+' ／ '+clock(SONG_LEN);
-  $('titleMeta').textContent=(vocal?'VOCAL':'ORIGINAL')+'  /  0'+((vocal?recordId:selected)+1)+'    ✦    '+clock(SONG_LEN);
   updateTimeLeft(0);
 }
 function stopPreview(){
-  ++want;loading=false;
+  ++want;loading=false;stage.classList.remove('listenOn');
   if(previewSrc){previewSrc.onended=null;try{previewSrc.stop()}catch(e){}previewSrc.disconnect();previewSrc=null}
   rows.forEach(row=>{
     row.classList.remove('listening');let button=row.querySelector('.listen');
@@ -1227,7 +1197,7 @@
     volume.gain.setValueAtTime(.91,t+len-.45);volume.gain.linearRampToValueAtTime(0,t+len);
     source.buffer=songBuffer;source.connect(volume);volume.connect(musicGain);
     previewSrc=source;source.onended=()=>{if(source===previewSrc)stopPreview()};
-    row.style.setProperty('--playtime',len+'s');row.classList.add('listening');
+    row.style.setProperty('--playtime',len+'s');row.classList.add('listening');stage.classList.add('listenOn');
     btn.textContent='■';btn.setAttribute('aria-pressed',true);
     source.start(t,offset,len);
   }catch(e){
@@ -1496,15 +1466,17 @@
   canvas.style.width = w + "px";
   canvas.style.height = h + "px";
   ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
-  var lanesW = Math.min(560, w * 0.96);
+  var lanesW = w>=760||w>=620&&h<=520?Math.min(690,w*.51,h*1.04):Math.min(550,w*.97);
+  HIT_RATIO=h<530?.79:.835;
+  stage.style.setProperty("--road",lanesW+"px");
   geo = {
     w: w, h: h,
     x0: (w - lanesW) / 2,
     laneW: lanesW / 4,
     hitY: h * HIT_RATIO,
-    radius: Math.max(24, Math.min(36, lanesW / 4 * 0.34)),
+    radius: Math.max(18,Math.min(40,h*.064,lanesW*.083)),
     vpX: w / 2,          /* 消失点: ノーツはここら辺から生まれて手前に迫る */
-    vpY: h * 0.37
+    vpY: h * (w>=760||w>=620&&h<=520?.308:.355)
   };
 }
 window.addEventListener("resize", resize);
@@ -1516,7 +1488,7 @@
    位置は後半ほど速く迫り、大きさも後半でぐっと育つ。 */
 function depthT(p) { return Math.pow(clamp01(p), 1.35); }
 function laneXAt(lane, t) {
-  var topX = geo.vpX + (lane - 1.5) * geo.laneW * 0.17;
+  var topX = geo.vpX + (lane - 1.5) * geo.laneW * 0.245;
   var bottomX = geo.x0 + geo.laneW * (lane + 0.5);
   return topX + (bottomX - topX) * t;
 }
@@ -1533,6 +1505,7 @@
 function beatNowOf(now) { return (now - FIRST_BEAT) / BEAT; }
 
 function resetStats() {
+  resetPose();
   score = 0; combo = 0; maxCombo = 0;
   counts = { perfect: 0, great: 0, good: 0, miss: 0 };
   gauge = 30; feverUntilBeat = -1; lastBeat = -99; missSpeechAt = -99;
@@ -1552,6 +1525,7 @@
   updateTimeLeft(0);
 }
 function updateHud() {
+  for(const k of ["perfect","great","good","miss"])if($("l"+k).textContent!==String(counts[k]))$("l"+k).textContent=counts[k];
   scoreEl.textContent = String(Math.floor(score)).padStart(7, "0");
   gaugeFill.style.width = Math.max(0, Math.min(100, gauge)) + "%";
 }
@@ -1566,7 +1540,7 @@
 
 var bannerTimer = null;
 function showBanner(sec) {
-  drawMascotCanvas($("mascot"), sec.type, true);
+
   document.getElementById("bannerText").innerHTML = sec.html;
   drawMascotCanvas(document.getElementById("bannerMascot"), sec.type, false);
   bannerEl.classList.add("show");
@@ -1624,11 +1598,13 @@
   resetStats();
   resize();
   document.getElementById("titleOverlay").classList.remove("show");
+  document.activeElement?.blur();
   document.getElementById("pauseOverlay").classList.remove("show");
   document.getElementById("resultOverlay").classList.remove("show");
   document.getElementById("chipDiff").textContent = difficulty === "easy" ? "かんたん" : "ふつう";
   document.getElementById("chipCount").textContent = chart.length;
   say("いくよ〜…");
+  stage.classList.add("ingame");
   state = "playing";
   startAt = AC.currentTime + 4 * BEAT + 0.08;
   scheduleCues(startAt);
@@ -1757,6 +1733,7 @@
   if (note.type === "slide") base += 200;                    // ▲追跡ボーナス
   addScore(base);
   addGauge(kind);
+  reactTo(kind);
   showJudgment(kind);
   spawnRing(note.lane, kind);
   sfxHit(note.lane, kind === "perfect");
@@ -1771,6 +1748,7 @@
   counts.miss++;
   combo = 0;
   if (!stage.classList.contains("fever")) gauge = Math.max(0, gauge - 4);
+  reactTo("miss");
   showJudgment("miss", label || "MISS");
   sfxMiss();
   if (beatNow - missSpeechAt > 8) {
@@ -1786,6 +1764,7 @@
   note.holding = false;
   shapeHits.hold++;
   addScore(500);
+  reactTo("great");
   showJudgment("hold", "HOLD OK!");
   spawnRing(note.lane, "hold");
   sfxHit(note.lane, true);
@@ -1916,16 +1895,7 @@
   var b = Math.floor(beatNow);
   if (b !== lastBeat && now >= -4 * BEAT) {
     lastBeat = b;
-    var mascot = document.querySelector(".mascot");
-    if (mascot && mascot.animate && !reducedMotion) {
-      mascot.animate(
-        [{ transform: "translateY(0) scale(1,1)" },
-         { transform: "translateY(-7px) scale(.97,1.04)", offset: 0.35 },
-         { transform: "translateY(0) scale(1.03,.96)", offset: 0.7 },
-         { transform: "translateY(0) scale(1,1)" }],
-        { duration: BEAT * 1000, easing: "ease-in-out" }
-      );
-    }
+    
   }
 
   /* 形の解禁バナー */
@@ -1964,132 +1934,66 @@
 }
 
 /* ---------------- rendering ---------------- */
-var bgShapes = [];
-(function makeBgShapes() {
-  var types = ["tap", "hold", "slide", "star"];
-  var seed = 7;
-  function rand() { seed = (seed * 16807) % 2147483647; return seed / 2147483647; }
-  for (var i = 0; i < 16; i++) {
-    bgShapes.push({
-      x: rand(), y: rand() * 0.85,
-      r: 14 + rand() * 34,
-      type: types[i % 4], next: types[(i + 1) % 4],
-      phase: rand() * Math.PI * 2,
-      color: LANE_COLORS[i % 4]
-    });
-  }
-})();
-
-function drawBackground(t) {
-  bgShapes.forEach(function (s) {
-    var morph = reducedMotion ? 1 : 0.5 + 0.5 * Math.sin(t * 0.7 + s.phase);
-    var rot = reducedMotion ? 0 : t * 0.15 + s.phase;
-    ctx.globalAlpha = 0.10;
-    /* 次の形へモーフィングし続ける背景（テーマの常時表示） */
-    var from = SHAPES[s.type], to = SHAPES[s.next];
-    var cos = Math.cos(rot), sin = Math.sin(rot);
-    ctx.beginPath();
-    for (var i = 0; i < SHAPE_PTS; i++) {
-      var x = from[i][0] + (to[i][0] - from[i][0]) * morph;
-      var y = from[i][1] + (to[i][1] - from[i][1]) * morph;
-      var rx = (x * cos - y * sin) * s.r + s.x * geo.w;
-      var ry = (x * sin + y * cos) * s.r + s.y * geo.h;
-      if (i === 0) ctx.moveTo(rx, ry); else ctx.lineTo(rx, ry);
-    }
-    ctx.closePath();
-    ctx.fillStyle = s.color;
-    ctx.fill();
-    ctx.globalAlpha = 1;
-  });
+function drawLanes(beatNow){
+ const {vpY:y,hitY:bottom,laneW:w,w:width,h}=geo;
+ const fever=stage.classList.contains('fever');
+ const x=(i,t)=>width*.5+(i-2)*w*(.245+.755*t);
+ const Y=t=>y+(bottom-y)*t;
+ const edge=(h-y)/(bottom-y);
+ const path=(i,j,a,b)=>{
+   ctx.beginPath();ctx.moveTo(x(i,a),Y(a));ctx.lineTo(x(j,a),Y(a));ctx.lineTo(x(j,b),Y(b));ctx.lineTo(x(i,b),Y(b));ctx.closePath();
+ };
+ const line=(x1,y1,x2,y2,c,l)=>{
+  ctx.strokeStyle=c;ctx.lineWidth=l;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.stroke();
+ };
+ ctx.save();
+ let halo=ctx.createRadialGradient(geo.vpX,y,0,geo.vpX,y,w*1.65);
+ halo.addColorStop(0,fever?'#ffcb6488':'#ff53ac77');halo.addColorStop(1,'#46209100');
+ ctx.fillStyle=halo;ctx.fillRect(0,0,width,h);
+ path(0,4,0,edge);ctx.fillStyle='#0c0922ec';ctx.fill();
+ for(let i=0;i<4;i++){
+  const c=LANE_COLORS[i];path(i,i+1,0,edge);
+  const g=ctx.createLinearGradient(0,y,0,bottom);
+  g.addColorStop(0,hexA(c,.045));g.addColorStop(1,hexA(c,lanePressed(i)?.35:.11));
+  ctx.fillStyle=g;ctx.fill();
+  const lapse=performance.now()-lanePressAt[i];
+  if(lapse<150&&!reducedMotion){
+   const t=1-lapse/150;path(i,i+1,.66,1);
+   const flash=ctx.createLinearGradient(0,Y(.66),0,bottom);
+   flash.addColorStop(0,hexA(c,0));flash.addColorStop(1,hexA(c,t*.44));ctx.fillStyle=flash;ctx.fill();
+  }
+ }
+ for(let i=0;i<=4;i++){
+  const outer=i===0||i===4;
+  if(outer){ctx.shadowColor=fever?C_GOLD:C_PINK;ctx.shadowBlur=10}
+  line(x(i,0),y,x(i,edge),h,outer?(fever?'#ffcf71':'#c78dff'):'#eedbff45',outer?2.6:1.4);
+  ctx.shadowBlur=0;
+  if(outer){
+   const j=i===0?-.085:4.085;
+   line(x(j,0),y,x(j,edge),h,fever?'#ffe57c99':'#ff65c993',1.6);
+  }
+ }
+ for(let j=0;j<5;j++){
+  const t=depthT((j+(reducedMotion?0:beatNow-Math.floor(beatNow)))/5);
+  line(x(0,t),Y(t),x(4,t),Y(t),'#ebdeff20',1+t);
+ }
+ ctx.shadowBlur=14;ctx.shadowColor=C_PINK;
+ line(x(0,1)-5,bottom,x(4,1)+5,bottom,'white',3);
+ line(x(0,0)-3,y,x(4,0)+3,y,'#ffc1f8',2);
+ ctx.restore();
+}
+function drawFootBars(){
+ const now=performance.now();
+ for(let l=0;l<4;l++){
+  const down=lanePressed(l),c=LANE_COLORS[l],w=geo.laneW*.63,h=down?11:7;
+  const x=laneCenterX(l)-w/2,y=geo.hitY+geo.radius+12+(now-lanePressAt[l]<95?3:0);
+  ctx.save();
+  ctx.fillStyle=now-laneMissAt[l]<105?C_PINK:c;ctx.shadowColor=c;ctx.shadowBlur=down?14:4;
+  ctx.beginPath();if(ctx.roundRect)ctx.roundRect(x,y,w,h,h/2);else ctx.rect(x,y,w,h);ctx.fill();
+  ctx.restore();
+ }
 }
 
-/* 奥から手前へ広がるリングで「近づいてくる」奥行きを出す */
-function drawTunnel(phase) {
-  var glow = ctx.createRadialGradient(geo.vpX, geo.vpY, 0, geo.vpX, geo.vpY, 150);
-  glow.addColorStop(0, hexA(C_PINK, 0.28));
-  glow.addColorStop(1, hexA(C_PINK, 0));
-  ctx.fillStyle = glow;
-  ctx.beginPath();
-  ctx.ellipse(geo.vpX, geo.vpY, 150, 105, 0, 0, Math.PI * 2);
-  ctx.fill();
-  if (reducedMotion) return;
-  for (var i = 0; i < 4; i++) {
-    var t = ((phase + i / 4) % 1 + 1) % 1;
-    if (t < 0.02) continue;
-    var alpha = (1 - t) * 0.14;
-    ctx.strokeStyle = i % 2 ? hexA(C_PINK, alpha) : hexA(C_MINT, alpha * 0.8);
-    ctx.lineWidth = 1.5 + t * 5;
-    ctx.beginPath();
-    ctx.ellipse(geo.vpX, geo.vpY, 44 + t * geo.w * 0.58, 30 + t * geo.h * 0.54, 0, 0, Math.PI * 2);
-    ctx.stroke();
-  }
-}
-
-function drawLanes(beatNow) {
-  /* ターゲット下のステージの光 */
-  var stageGlow = ctx.createRadialGradient(geo.w / 2, geo.hitY + 26, 0, geo.w / 2, geo.hitY + 26, geo.laneW * 2.6);
-  stageGlow.addColorStop(0, hexA(C_PINK, 0.20));
-  stageGlow.addColorStop(1, hexA(C_PINK, 0));
-  ctx.fillStyle = stageGlow;
-  ctx.beginPath();
-  ctx.ellipse(geo.w / 2, geo.hitY + 26, geo.laneW * 2.6, 52, 0, 0, Math.PI * 2);
-  ctx.fill();
-
-  /* 遠近の台形レーン: 奥は各色1.5%、手前で約10%、押下時だけ29% */
-  for (var lane = 0; lane < 4; lane++) {
-    var pressed = lanePressed(lane);
-    var topCx = laneXAt(lane, 0), botCx = laneCenterX(lane);
-    var topHalf = geo.laneW * 0.085, botHalf = geo.laneW / 2;
-    var topY = geo.vpY - 8;
-    var grad = ctx.createLinearGradient(0, topY, 0, geo.h);
-    grad.addColorStop(0, hexA(LANE_COLORS[lane], 0.015));
-    grad.addColorStop(1, hexA(LANE_COLORS[lane], pressed ? 0.29 : 0.10));
-    ctx.fillStyle = grad;
-    ctx.beginPath();
-    ctx.moveTo(topCx - topHalf, topY);
-    ctx.lineTo(topCx + topHalf, topY);
-    ctx.lineTo(botCx + botHalf, geo.h);
-    ctx.lineTo(botCx - botHalf, geo.h);
-    ctx.closePath();
-    ctx.fill();
-    ctx.strokeStyle = hexA(C_MILK, 0.13);
-    ctx.lineWidth = 1.5;
-    ctx.beginPath();
-    ctx.moveTo(topCx - topHalf, topY);
-    ctx.lineTo(botCx - botHalf, geo.h);
-    if (lane === 3) { ctx.moveTo(topCx + topHalf, topY); ctx.lineTo(botCx + botHalf, geo.h); }
-    ctx.stroke();
-  }
-  /* ミルク色4pxの判定ライン（枠の間を通る。枠はこの後、ノーツより先に描く） */
-  ctx.fillStyle = C_MILK;
-  ctx.fillRect(geo.x0 - 8, geo.hitY - 2, geo.laneW * 4 + 16, 4);
-}
-
-/* 枠の下の足元バー（レーン幅の約2/3）。
-   押した瞬間に3px沈んで95msで戻り、押下中は太く光る。空打ちでも反応する。
-   MISS時はバーだけ105msピンクに変わる（画面は揺らさない）。 */
-function drawFootBars() {
-  var nowMs = performance.now();
-  for (var lane = 0; lane < 4; lane++) {
-    var pressed = lanePressed(lane);
-    var sincePress = nowMs - lanePressAt[lane];
-    var sink = sincePress < 95 ? 3 * (1 - sincePress / 95) : 0;
-    var missFlash = nowMs - laneMissAt[lane] < 105;
-    var w = geo.laneW * 2 / 3;
-    var h = pressed ? 12 : 8;
-    var x = laneCenterX(lane) - w / 2;
-    var y = geo.hitY + geo.radius + 12 + sink;
-    ctx.save();
-    if (pressed) { ctx.shadowColor = LANE_COLORS[lane]; ctx.shadowBlur = 18; }
-    ctx.fillStyle = missFlash ? C_PINK : LANE_COLORS[lane];
-    ctx.globalAlpha = pressed || missFlash ? 1 : 0.75;
-    ctx.beginPath();
-    if (ctx.roundRect) ctx.roundRect(x, y, w, h, h / 2);
-    else ctx.rect(x, y, w, h);
-    ctx.fill();
-    ctx.restore();
-  }
-}
 function hexA(hex, alpha) {
   var r = parseInt(hex.slice(1, 3), 16), g = parseInt(hex.slice(3, 5), 16), b = parseInt(hex.slice(5, 7), 16);
   return "rgba(" + r + "," + g + "," + b + "," + alpha + ")";
@@ -2130,7 +2034,7 @@
     }
     ctx.closePath();
     ctx.save();
-    if (pressed || holdingHere) { ctx.shadowColor = LANE_COLORS[lane]; ctx.shadowBlur = holdingHere ? 22 : 16; }
+    ctx.shadowColor=LANE_COLORS[lane];ctx.shadowBlur=pressed||holdingHere?22:9;
     ctx.fillStyle = pressed ? hexA(LANE_COLORS[lane], 0.29) : hexA(C_NIGHT, 0.55);
     ctx.fill();
     ctx.restore();
@@ -2144,7 +2048,7 @@
       ctx.fillStyle = hexA(C_MILK, 0.8);
       ctx.font = "800 14px 'Baloo 2', sans-serif";
       ctx.textAlign = "center";
-      ctx.fillText(KEY_LABELS[lane], cx, geo.hitY + geo.radius + 46);
+      ctx.fillText(KEY_LABELS[lane], cx, geo.hitY + geo.radius + (geo.h<520?35:46));
     }
   }
 }
@@ -2257,14 +2161,13 @@
   var dtSec = Math.min(0.05, (ms - lastFrameMs) / 1000 || 0.016);
   lastFrameMs = ms;
   lastDtSec = state === "paused" ? 0 : dtSec;
-  if (state === "title" || state === "finished") return;
+  if (state !== "playing") return;
   if (state === "playing") update();
   var now = (state === "playing" || state === "paused" || state === "finished") ? songTime() : -99;
   var beatNow = beatNowOf(now);
   ctx.clearRect(0, 0, geo.w, geo.h);
-  drawBackground(ms / 1000);
-  var tunnelPhase = (state === "title") ? (ms / 1000) / (BEAT * 4) : beatNow / 4;
-  drawTunnel(tunnelPhase);
+  dance(now,beatNow);
+
   drawLanes(beatNow);
   drawFootBars();
   drawReceptors(now, beatNow); // 判定枠はノーツより先に描く
@@ -2282,6 +2185,8 @@
   var total = chart.length || 1;
   var acc = (counts.perfect + counts.great * 0.7 + counts.good * 0.4) / total * 100;
   var rank = acc >= 95 ? "S" : acc >= 85 ? "A" : acc >= 70 ? "B" : "C";
+  $("lastPose").className="sprite "+(counts.miss===0?"fever":rank==="S"?"perfect":rank==="A"?"great":"good");
+  $("award").textContent=counts.perfect===total?"ALL PERFECT!":counts.miss===0?"FULL COMBO!":"";
   var rankEl = document.getElementById("rank");
   rankEl.textContent = rank;
   rankEl.className = "rank " + rank.toLowerCase();
@@ -2313,7 +2218,7 @@
   });
   say(rank === "S" || rank === "A" ? "やったね〜♪" : "おつかれさま〜");
   setTimeout(function () {
-    if (state === "finished") document.getElementById("resultOverlay").classList.add("show");
+    if (state === "finished"){stage.classList.remove("ingame");document.getElementById("resultOverlay").classList.add("show");}
   }, 500);
 }
 function pauseGame() {
@@ -2332,6 +2237,7 @@
   stopPreview();
   stopAllSources();
   if (AC && AC.state === "suspended") AC.resume();
+  stage.classList.remove("ingame");
   state = "title";
   countdownEl.classList.remove("show");
   bannerEl.classList.remove("show");
```

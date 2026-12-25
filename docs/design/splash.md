# Splash　夏の衣装

[衣装差分と組み立て手順](splash-source.md) ｜ [FEVER の登場・退場](puff.md)

<img src="../../assets/design/splash/night-idle.png" width="152" alt="紫の星柄の水着"><img src="../../assets/design/splash/day-idle.png" width="152" alt="ミントの波柄の水着">

- すみれは紫とピンク。ヘッドホンの星を胸元と裾に繰り返す。
- あかりはミントとコーラル。髪飾りと同じ太陽の下に白い波を描く。

選曲画面の「キャラ・衣装」で、キャラを選んでから「水着」を押す。もう片方の衣装も同じ画面で変更できる。最後に選んだ子が主役。「これで決定！」で2人分の衣装と主役を保存する。×や Esc で閉じた場合は変更を破棄する。英語版は Dress up → Swimwear → Confirm。

<img src="../../assets/design/splash/pair-night.png" width="222" alt="すみれだけ水着"><img src="../../assets/design/splash/pair-day.png" width="222" alt="あかりだけ水着"><img src="../../assets/design/splash/pair-both.png" width="222" alt="2人とも水着">

## 統合メモ

- 画像は [assets/design/splash](../../assets/design/splash/) の透過 PNG 17枚。night、day の各6ポーズと尻もち用 land が2枚。ハイタッチは水着を着た側に合わせて pair-night、pair-day、pair-both を使う。普段着同士は従来の画像を使う。
- 主役は従来の shapeup.act、衣装は shapeup.outfits.v1 に保存する。初期値は両方 usual。保存が使えないときも、そのセッションでは切り替えられる。
- 試着のプレビューと本番は同じ描画処理を使う。タイトル、判定、16拍の FEVER、画面遷移とリザルトまで反映する。
- Chromium で日英の表示、スマホ相当の縦横画面、選択の保存と取り消し、再読み込み、FEVER、リザルトを確認。添付版の4曲16譜面、計2,656ノーツの正解入力を自動テストした。スマホ実機では未確認。

# CubicDock｜位置・時刻を固定し、ベジェ軌道の接続速度を整える

[配布ZIPをダウンロード](./CubicDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 比較PDF（配布ZIP内: `examples/harbor/review.pdf`） · 編集用SVG（配布ZIP内: `examples/harbor/paths.svg`） · Blender軌道（配布ZIP内: `examples/harbor/motion.blend`） · モデル・検証（配布ZIP内: `METHODS.md`） · [MIT](LICENSE)

2本の移動曲線でベジェハンドルを共用。片方は12フレームの区間から24フレームの区間へ続くため、左右のハンドルが同じ長さでも接続速度が揃いません。共用ハンドルだけ直すと別の軌道が崩れます。CubicDockは指定候補のハンドルを連携して選び、固定キーの位置・時刻を変えず、必須の時間当たり速度条件を満たす最少変更を求めます。合成例では2ハンドル変更。Aは流入・流出とも(1,0)、Bは(12/5,0)。任意条件Cのみ不一致、費用5。必要なBの候補を固定した別例では不可能となります。

## 使い方
ZIPを展開し、比較PDFかBlender 4.3.2のmotion.blendを開く。各軌道に静的ベジェガイドとアニメーションするEmptyを生成、Graph Editorやタイムラインで確認できます。
```sh
python3 cubic_dock.py examples/harbor.json my-motion
blender -b --python-exit-code 8 --python build_blender.py -- examples/harbor.json my-motion/report.json my-motion.blend
```
計画はPython 3.10以降の標準ライブラリのみ。BLEND作成は別バックグラウンドBlenderで実行し、報告と入力も再照合。未作成の出力先・BLEND名を指定。report.jsonに流入・流出速度の有理数表示（位置単位/フレーム）、ハンドル、制御点を記録。paths.svgは空間軌道のみ。成立しない場合は報告・図のみ（終了値2、入力エラー1）。

## 入力
handlesに共有IDとcurrent・allowedの符号付きXYオフセット（±200、1〜6候補）を指定。オフセットは接続キーからの相対値、同じIDを複数キー・曲線で使うと同一変更が反映されます。候補1個で固定。pathsは1〜6本、各2〜8キー、frameは0〜300で厳密昇順、posは整数±1000。segmentsは各区間にout/inのID、joint_costsは内部キー順にnullなら必須、正整数なら不一致費用、0なら不一致を許容。IDは1〜14、すべて使用、候補組合せ50万以下。

区間長で割った端点速度を比較し、軟条件費用、変更したハンドルID数、オフセット移動二乗和、辞書順で最適化。共有変更は1回と数えます。限定的なC1連続条件です。C2加速度、速度一定、イージング、曲線の交差・障害物・はみ出し、回転、3D、既存リグ、カメラ、芸術的見た目の評価には非対応。位置・時刻は固定、Blenderの浮動小数点評価残差は検証資料に記載。

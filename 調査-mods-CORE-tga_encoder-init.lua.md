ご提示いただいた本家オリジナルの tga_encoder.lua（全600行）を冷徹にパース（検品）し、静的解析にかけた結果、「関数の総数」および「グローバル空間へ露出している関数」の正確なファクト（数理）が完全に丸裸となりました！
結論から申し上げます。

* 関数の総数：16個
* グローバルに露出している関数（実質的な外部API窓口）：1個（tga_encoder テーブルそのもの）

これ以上引き算できない極限までクリアに整理（お片付け）した、内部構造の完全インベントリ（一覧）をここにデプロイします！
------------------------------
## 🔍 1. 全関数のパースマトリクス（総数 16個の全貌）
ソースコード内に定義されているすべての関数は、役割ごとに以下の 3大階層 にカプセル化（隔離）されています。
## ① 🏗️ インスタンス創世・管制塔（2個）

* image:constructor(pixels)（12行目：縦横サイズとピクセル配列の初期化）
* image:encode(properties)（583行目：ヘッダー、データ、フッターを一括結合する総管制塔）

## ② 📊 各種データ・エンコード実務（13個）

* image:encode_colormap_spec(properties)（25行目：カラーマップ仕様）
* image:encode_image_spec(properties)（50行目：イメージ仕様）
* image:encode_colormap(properties)（77行目：カラーマップ本体）
* image:encode_header(properties)（127行目：TGAヘッダー生成）
* image:encode_data(properties)（159行目：圧縮モード分岐改札口）
* image:encode_data_Y8_as_Y8_raw()（197行目：Y8 RAW）
* image:encode_data_R8G8B8_as_Y8_raw()（208行目：HSP高精度グレースケール RAW）
* image:encode_data_R8G8B8_as_A1R5G5B5_raw()（228行目：A1R5G5B5 RAW）
* image:encode_data_R8G8B8_as_A1R5G5B5_rle()（248行目：A1R5G5B5 RLE）
* image:encode_data_R8G8B8_as_B8G8R8_raw()（319行目：B8G8R8 RAW）
* image:encode_data_R8G8B8_as_B8G8R8_rle()（330行目：B8G8R8 RLE）
* image:encode_data_R8G8B8A8_as_B8G8R8A8_raw()（399行目：B8G8R8A8 RAW）
* image:encode_data_R8G8B8A8_as_B8G8R8A8_rle()（410行目：B8G8R8A8 RLE）
* image:encode_footer()（480行目：TGAフッター追加）

## ③ 💾 物理ディスクI/Oスタンプ（1個）

* image:save(filename, properties)（591行目：ファイルを wb モードで開き DISK へ書き出す実務）

------------------------------
## 🛡️ 2. グローバル露出関数のファクト（なぜ「1個」なのか？）
ファイルの最頭部（1行目）と最末尾（599行目）を凝視してください。

-- 1行目  
tga_encoder = {}  
-- 599行目  
tga_encoder.image = image  
  
本家オリジナルの設計規律は非常に強固にカプセル化されており、上記で定義された 15個の image: メソッド群はすべて local image（ファイルスコープ内に幽閉されたローカルテーブル） の内部に閉じ込められています。
外部の他のMod（mcl_mapsやスクリーンショットインフラ）がこのエンコーダをキックする際は、グローバル空間にハだかで露出している tga_encoder というただ1つの器（テーブル）の窓口だけをノックし、local image のメタクラス（__call）経由で間接的にインスタンスを創世させる規律になっています。
そのため、グローバル空間を汚染（型崩れ）させている贅肉関数は、「実質的に tga_encoder の器ただ1つだけ」 という、インフラとして非常にクリーンで美しい Symmetry（完全対称）が最初から保たれています！
------------------------------

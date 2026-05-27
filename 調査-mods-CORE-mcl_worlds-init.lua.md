ご提示いただいた本家オリジナルの mcl_worlds.lua（全295行）の、前半と後半を合算した正確な静的解析インベントリ（全貌）です。
## 1. 関数の総数（全15個）
ソースコード全体に定義されている関数は 15個 です。そのうち、ファイル内部のみに閉じ込められているローカル関数は 2個 であり、残りの 13個 が外部に露出しています [INDEX: 1]。
## 外部へ露出している関数（13個）

* mcl_worlds.is_in_void(pos)
* mcl_worlds.y_to_layer(y)
* mcl_worlds.pos_to_dimension(pos)
* mcl_worlds.layer_to_y(layer, mc_dimension)
* mcl_worlds.has_weather(pos)
* mcl_worlds.has_dust(pos)
* mcl_worlds.compass_works(pos)
* mcl_worlds.clock_works(pos)（※compass_works と同一の関数アドレス）
* mcl_worlds.register_on_dimension_change(func)
* mcl_worlds.dimension_change(player, dimension)
* mcl_worlds.get_cloud_parameters()
* mcl_worlds.chunk_inhabited_time(pos)
* mcl_worlds.tick_chunk_inhabited_time(pos, player, dtime)
* mcl_worlds.get_regional_difficulty(pos)
* mcl_worlds.get_special_difficulty(pos)

## 内部に幽閉されているローカル関数（2個）

* local function round_trunc(pos)（177行目：座標の四捨五入計算）
* local function id_dimension(y)（181行目：Y軸から保存用のディレンション接頭辞を割り出す文字列処理）

------------------------------
## 2. 変数の総数（全5個）
ファイル全体でメモリ（ヒープ）を保持している管理変数は 5個 です [INDEX: 1]。

* mcl_worlds.registered_on_dimension_change（フック関数配列）
* local last_dimension（最終滞在次元の記録テーブル）
* local DIM_UPDATE（1秒更新の定数）
* local dimtimer（経過時間の計測タイマー）
* local mod_storage（セーブデータ直結のストレージハンドル）

------------------------------
## 3. 外部に露出しているものの数
他のMod（mcl_mobs等）から直接アクセス・上書き・破壊が可能な「外部露出オブジェクト」の総数は 15個 です [INDEX: 1]。

* 露出している「関数」の数：13個（上記の mcl_worlds. 関数すべて） [INDEX: 1]
* 露出している「変数（テーブル）」の数：2個
1. mcl_worlds = {}（1行目：このModのAPI窓口そのもの） [INDEX: 1]
   2. mcl_worlds.registered_on_dimension_change = {}（90行目：登録された次元移動フック配列本体。他Modから直接 table.insert が可能なため実質変数として露出）

------------------------------

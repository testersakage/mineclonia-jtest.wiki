提示された item.lua（全64行）の静的解析結果は以下の通りです。
## 1. 全関数のパースマトリクス（総数 5個）
ローカル関数（local function）は存在せず、定義されている5個の関数すべてが mcl_util テーブルの配下として外部（他Mod）に露出しています。

* かまど燃料・燃焼時間判定（2個）
* mcl_util.get_burntime(item)（5行目：アイテムの燃焼時間を core.get_craft_result から計算・返却）
   * mcl_util.is_fuel(item)（14行目：上記の結果が0でないかを検証する燃料フラグ）
* 道具・防具の耐久値演算（2個）
* mcl_util.calculate_durability(itemstack)（18行目：耐久エンチャントやアイテムグループから最大使用回数を算出）
   * mcl_util.use_item_durability(itemstack, n)（51行目：上記を元に実際の摩耗度 add_wear_by_uses を計算・減算）
* アイテムグループ照合（1個）
* mcl_util.is_item_or_in_group(itemname, group_or_item)（58行目：文字列が group: で始まるかを判定し、所属を検証）

## 2. グローバルに露出している物の数

* 外部露出関数：5個（上記の mcl_util. 関数すべて）
* 外部露出変数：0個（1行目の fuel_cache は local 定義のためファイルスコープ内に幽閉。ただし get_burntime のクロージャとしてメモリ上に常駐）

## 3. C++側（初回作成時）との対応関係
初回の C++ 化（util_shape.cpp および bind_multithread_CORE）において、このファイルに関連する強奪および同期の実務は行われていません。
このファイルで定義されている関数は、すべて Lua 側の直列な数値・文字列演算、および Luanti 純正のインベントリ API（core.get_craft_result や itemstack:add_wear_by_uses）に依存しているため、C++ 側へ直接ロジックを強奪するメリット（ループ処理の削減など）が薄い領域です。
------------------------------

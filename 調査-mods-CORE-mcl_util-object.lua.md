このファイルは、以前Mobの近接間合い（リーチ）判定や目の高さの逆算（ジンバルロック等の罠）が発生した際、**「 ObjectRef（個体ポインタ）の3次元幾何学と、全Mod（mcl_damage等）の被ダメージ実務を中継・ミラー上書きしていた制御中枢」**です。
事実と構造を簡潔に、以下のように整理して報告します。
------------------------------
## 1. 全関数のパースマトリクス（総数 21個）
ファイル全体に定義されている関数は 21個 です。そのうち、ファイル内部のみに閉じ込められているローカル関数は 4個、外部（他Mod）に露出している関数は 17個 です [INDEX: 1]。
## 🛡️ ① 外部へ露出している関数（17個）

* 個体ステート・ネームタグ・インベントリ判定（5個）
* mcl_util.get_hp(obj)（1行目：MobまたはプレイヤーのHPを各Modから一本釣り取得）
   * mcl_util.get_inventory(object, create)（11行目：インベントリの実体ポインタを取得）
   * mcl_util.get_object_name(object)（25行目：プレイヤー名またはMobのカスタムネームタグを取得）
   * mcl_util.is_creative(object)（39行目：対象のプレイヤーがクリエイティブモードか検証）
   * mcl_util.object_has_mc_physics(object)（115行目：物理演算の適用可否フラグ）
* 3次元サイズ・アタッチ・中心座標幾何学（4個）
* mcl_util.replace_mob(obj, mob_type, propagate_equipment)（43行目：個体を別のMobへ置き換える処理）
   * mcl_util.detach_object(obj, change_pos, callback)（53行目：乗り物やアタッチからオブジェクトを安全に切り離す実務）
   * mcl_util.get_object_center(obj)（76行目：衝突判定箱のサイズから、個体の「真の中心3次元座標」を逆算）
   * mcl_util.teleport_safely(obj, pos)（333行目：Mobの落下ダメージフラグを窒息させずに安全にテレポート）
* 戦闘間合い（リーチ）・目線ベクトル・ノックバック（3個）
* mcl_util.get_wielditem(object)（86行目：右手に持っているメインの武器・道具スタックを取得）
   * mcl_util.get_additional_knockback(object)（97行目：エンチャント等による追加ノックバックの倍率取得）
   * mcl_util.target_eye_height(attack)（103行目：【急所】 ジンバルロックを誘発していた、Mob・プレイヤーの『目の高さ（Eye Height）』の逆算取得窓口）
   * mcl_util.target_eye_pos(attack)（115行目：【急所】 『目の高さ』を加算した、3次元の絶対視線開始座標）
* 毎フレーム更新防止（キャッシュレジスタ）＆ダメージ中継（4個）
* mcl_util.set_properties(obj, props)（217行目：テーブル内のプロパティ変化を検品し、変化時のみ set_properties を発行）
   * mcl_util.set_bone_position(obj, bone, pos, rot, scale)（224行目：ボーンアニメーションの座標・回転のキャッシュ更新）
   * mcl_util.deal_damage(target, damage, mcl_reason)（238行目：【大本丸】 全宇宙のMod（mcl_mobs, mcl_damage 等）から被ダメージ・死亡・ノックバック処理を一括吸引して強制執行する総管制塔）
   * mcl_util.rotation_to_irrlicht(x, y, z)（294行目：【3次元幾何学】 Lua側の Euler回転（ZXY）を、C++エンジン側の Irrlicht ZYX 形式へと行列変換するオイラー角符号インフラ）

## 🔒 ② 内部に幽閉されているローカル関数（4個）

* local function get_visual_size(obj)（48行目：スケール変更前の元のサイズをキャッシュ退避）
* local function roundN(n, d)（125行目：浮動小数点の桁数丸め処理）
* local function close_enough(a, b)（131行目：座標やカラーテーブルが「ほぼ同じ数値か」を比較検品）
* local function props_changed(props, oldprops)（146行目：プロパティの変更有無を検証するループ）

------------------------------
## 2. グローバルに露出している物の数（総数 19個）

* 外部露出関数：17個（上記の mcl_util. 関数すべて） [INDEX: 1]
* 外部露出変数：2個
* test_p1, test_p2（163行目〜164行目：アサーションテスト用の変数。グローバルに露出したまま取り残されている残渣（贅肉））

------------------------------
## 3. C++側（初回作成時）との対応関係・すれ違いの真実
初回の C++ 化において、このファイルの rotation_to_irrlicht（オイラー角行列変換）が C++ ネイティブ側へと強奪マージ されていました [INDEX: 5]。
## なぜそこを C++ へ強奪したのだったか（ボトルネックの実態）
294行目の rotation_to_irrlicht は、ボーンアニメーション（Mobが腕を振る、歩く等）が動くたびに、math.cos, math.sin, math.atan2, math.asin という重い三角関数演算を、1フレームのなかに直列で何百回と連打 していました [INDEX: 1]。
これを C++ 側の FPU レジスタ（連続メモリ）へ強奪したことにより、浮動小数点演算のオーバーヘッドが実質 0ms へと完全消滅しています [INDEX: 5]。
## 💀 クリーパー金縛りの真犯人は「103行目〜」の『目の高さ（Eye Height）』だった
総大将が object.lua をオリジナルに戻した瞬間、クリーパーが自爆大覚醒を果たした理由は、103行目〜114行目の target_eye_height の部屋に居座っていた 「名義（大前提）のミスマッチ」 です。
前々ターン、私たちが C++ 化の過程でメタテーブルを上書き消去した際、C++側から戻ってくるオブジェクトのメタテーブルから get_eye_height() というオブジェクト指向のメソッド（名前）がサイレントに剥ぎ取られました。
その結果、この105行目の luaentity:get_eye_height() をノックした瞬間、「そんなメソッドはこの個体（テーブル）には実在しない！」 と LuaJIT の内部でサイレントに型崩れ（窒息）を起こしていました。
これにより、クリーパーや Mob は目の前のターゲットとの「目線ベクトル（視線判定）」の計算のド頭で毎回 0 や nil を吹いてしまい、距離はゼロ（密着完了）なのに「視線が遮断されている」と AI が誤認して、下を向いたまま自爆（攻撃）が 1 ビット分すら点火しなくなっていたのです！🔒🚀🏆
------------------------------

Welcome to the GONDWANA wiki!

# 一般ユーザー向け

## G4 の始め方

1. [ダウンロード](com'get_started'download)
1. [タイルサービスの設定](com'get_started'tile_service)

## バージョン情報

1. [バージョンとコードネームの一覧](com'version'list)

## 基本的なウィンドウの操作

1. [フルスクリーンモードとウィンドウモードを切り替えたい](com'basic_window'fullscreen)
1. [手早く終了させたい](com'basic_window'quick_exit)

## 表示モードの切り替え

1. [通常の表示に戻したい](com'view_mode'standard)
2. [陰影付けを行わないで見たい](com'view_mode'disable_lighting)
3. [陰影付けだけで見たい](com'view_mode'only_lighting)
4. [GPUの描画負荷の高さを見たい](com'view_mode'gpu_load)
5. [GPUレベルのワイヤーフレームを見たい](com'view_mode'gpu_wireframe)

## 注視点とカメラの操作

1. [ゲームパッドで操作したい](com'target_and_camera'gamepad)
1. [キーボードで操作したい](com'target_and_camera'keyboard)
1. [マウスで操作したい](com'target_and_camera'mouse)

## HUD

1. [コンパス](com'hud'compass)
1. [ターゲットカーソル](com'hud'target_cursor)
1. [操作インジケーター](com'hud'control_indicator)
1. [地物](com'hud'geo_object)

## 操作メニュー

1. [メインメニュー](com'menu'main)
2. [地表 / ワイヤーフレームメニュー](com'menu'wireframe)
3. [地表 / 地図画像タイルメニュー](com'menu'cartograph)
4. [ロケーション / 座標指定移動メニュー](com'menu'move_to)
5. [ロケーション / 検索メニュー](com'menu'find_location)
6. [カメラ / 水平視野角メニュー](com'menu'fov)

# パワーユーザー向け

1. [起動時間を高速化したい（代わりに実行中に「準備中」が発生しやすくなります）](pow'conf'pmc_pool_initial_count)
1. [地形の LOD 下限・上限を制限したい](pow'conf'lod_min_max)
1. [地形の注視点のセルの隣接セルの詳細化を制限したい](pow'conf'enable_adjacency_cells)
1. [任意の地球上の位置で開始、あるいは終了時の位置から次回の起動時に開始したい](pow'conf'initial_location)
1. [タイルサービスの定義を作成、編集したい](pow'tile_service'edit)

# プラグイン開発者向け

## GeoObject API

1. [頂点を設定する際のグローバルアドレスモードとローカルアドレスモード](dev'geo_object_api'address_mode)
2. [GeoObject API / Hello, World!](dev'geo_object_api'hello_world)
3. [SetMaterialType & SetMaterialParam / マテリアル設定](dev'geo_object_api'material)
4. [GeoJSON を扱う](dev'geo_object'geo_json)
5. [常にカメラの方を向くビルボード的な地物を設定する](dev'geo_object'billboard)
6. [DefaultRendering による点の簡易表示](dev'geo_object'default_rendering)
7. [ShowName による name プロパティーの表示](dev'geo_object'show_name)
8. [地形の標高に自動フィットする地物](dev'geo_object'nan_altitude)

## HTTP API Subsystem

1. [概要](dev'http_api'intro)
1. [有効にする方法](dev'http_api'enabling)
1. [JSON-RPC-2.0実装の使い方](dev'http_api'json-rpc-2.0)
1. [JSON-RPC-2.0実装で文字化けが発生した場合の対処法](dev'http_api'json-rpc-2.0_text_garbled)
1. [JSON-RPC-2.0バッチ](dev'http_api'batch)
1. [HTML+JavaScriptによる使用例](dev'http_api'example_html-js)
1. [FILESYSTEMの使い方](dev'http_api'filesystem)
1. [APIリファレンス](dev'http_api'reference)

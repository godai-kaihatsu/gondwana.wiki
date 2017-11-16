# GeoObject API / Hello, World!

初めて GeoObject API に触れる方のための "Hello, World!" です。

# 1. 3点の経緯度ので囲まれたエリアを可視化する

最も基礎的な「さんかく」は低レベルの GeoObject API でもたったの 3 ステップだけで作成できます。

```sh
# Step 1. GeoObject.New
curl -Ss -i http://127.0.0.1:50080/api/json-rpc-2.0/ -X POST --data '{ "jsonrpc": "2.0", "id": null, "method": "GeoObject.New" }'
````

```sh
# Step 2. SetVertexGlobal
curl -Ss -i http://127.0.0.1:50080/api/json-rpc-2.0/ -X POST --data '{ "jsonrpc": "2.0", "id": null, "method": "GeoObject.SetVertexGlobal", "params": { "id": 0, "vertices": [ 200.0, 43.062096, 141.354376, 200.0, 43.067096, 141.349376 , 200.0, 43.067096, 141.359376 ] } }'
```

```sh
# Step 3. SetIndex
curl -Ss -i http://127.0.0.1:50080/api/json-rpc-2.0/ -X POST --data '{ "jsonrpc": "2.0", "id": null, "method": "GeoObject.SetIndex", "params": { "id": 0, "indices": [ 0, 1, 2, 0, 2, 1 ] } }'
```

## 期待される結果

Step.2 で与えた 3 点の経緯度を囲う三角形1枚のメッシュを表示する GeoObject を生成できる。

![image](https://user-images.githubusercontent.com/115972/32876289-78bb63ac-cadf-11e7-8129-8250318a3bc9.png)

## 解説

1. 
    1. GeoObject は ID （ `int32`, `>=0` ）により管理さる
    1. `GeoObject.New` で新しい GeoObject の生成に成功すると、その GeoObject の ID を取得できる。
1.
    1. ほとんどの GeoObject API は ID で対象の GeoObject を明示的に指示する。
    1. `GeoObject.SetVertexGlobal` は [グローバルアドレスモード](dev'geo_object_api'address_mode) でメッシュを構成する頂点を設定する API 。
    1. 3つの点の情報だけではまだ目に見えるメッシュは生成できない。
1. 
    1. `GeoObject.SetIndex` は頂点群の頂点を定義順序のインデックス値を使い 3 頂点ずつのトポロジーを与えて結び、三角の面を作れるよう設定する API 。
    1. 点が 3 つだけの場合でも、表 `[0,1,2]` と裏 `[0,2,1]` の 2 つの三角面を 3 つの頂点群の結び順を与えるだけで生成できる。
    1. もし矩形領域を作りたければ、 4 つの点と 2 つの三角面だけで片面を生成できる。
    1. ｛頂点群＋トポロジーを定義した上での頂点のインデックス群｝＝｛必要最小限のメッシュの構成要素｝を GeoObject へ与えると自動的にメッシュを生成して表示してくれる。

# 2. マテリアルを設定、見た目を変える

Note: 2017-11-16 以下は執筆途中です。

## 2.1. 固定色で塗り潰す

## 2.2. 頂点ごとに色を設定する

## 2.3. G4 にプリセットされているマテリアルを使う

- [GeoObject.SetMaterialType](dev'http_api'reference'GeoObject.SetMaterialType) を使用するとメッシュに適用するマテリアルを変更し、見た目を変えられる。
- ユーザー定義のテクスチャーまたはシステム内蔵のテクスチャーを使用するマテリアルを意図通りに表示するためには [GeoObject.SetUV]((dev'http_api'reference'GeoObject.SetUV) で頂点ごとの UV 座標も設定する。

草っぽくしてみる:

```sh
curl -Ss -i http://127.0.0.1:50080/api/json-rpc-2.0/ -X POST --data '{ "jsonrpc": "2.0", "id": null, "method": "GeoObject.SetMaterialType", "params": { "id": 0, "material_type": "Grass" } }'
```

岩っぽくしてみる:

```sh
curl -Ss -i http://127.0.0.1:50080/api/json-rpc-2.0/ -X POST --data '{ "jsonrpc": "2.0", "id": null, "method": "GeoObject.SetMaterialType", "params": { "id": 0, "material_type": "Rock" } }'
```

何も設定しない状態に戻す:

```sh
curl -Ss -i http://127.0.0.1:50080/api/json-rpc-2.0/ -X POST --data '{ "jsonrpc": "2.0", "id": null, "method": "GeoObject.SetMaterialType", "params": { "id": 0, "material_type": "None" } }'
```

Note: マテリアルの設定はメッシュの生成前でも生成後でも、既にマテリアルを設定した後に異なるマテリアルにしたい場合でも ID が有効な GeoObject に対してはいつでも可能です。他の APIs も同様です。

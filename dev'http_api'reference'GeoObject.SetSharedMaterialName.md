# GeoObject.SetSharedMaterialName

- GeoObject のマテリアルに共有マテリアル名を設定します。
- 名前を空にした場合は共有マテリアルの設定も対象の GeoObject については解除されます。
- 共有マテリアルを設定した場合、同じ名前の共有マテリアルを参照する複数の GeoObject で共有されるマテリアルを設定できます。
    - 同じマテリアルパラメーターを同時に設定したい場合や大量に同じマテリアルのオブジェクトを生成する際のメモリー消費量を抑えたい場合に使用します。

# Params

```
{ "id": <number>
, "shared_material_name": <string>
```

# Result 

なし

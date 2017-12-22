# GeoObject.SetAutoUpdate

- GeoObject の自動アップデートを設定します。（ 標準で `true` ）
- 自動アップデートが有効な場合は、頂点やテクスチャーなどデータが更新された場合に自動的にそれらの適用処理が行われます。
- 更新タイミングを手動で制御したい場合に `false` に設定します。

# Params

```js
{ "id": <number>
, "is_auto_update": <bool> // 有効にする場合 true, それ以外は false
}
```
# Result

なし
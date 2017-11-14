# GeoObject.New

地物を生成します。

## Params

なし

## Result

```js
<number;id>
```

## Error

| Code | Message                                      | Situation and Factors |
|------|----------------------------------------------|-----------------------------|
| 1    | `EGeoObjectError::FailedToNewObject`         | メモリー確保に失敗した場合など |
| 2    | `EGeoObjectError::FailedToAttachComponentTo` | 地物管理オブジェクトに対してツリー関係の構築に失敗した場合（発生時はご報告下さい） |
| 3    | `EGeoObjectError::ContainerIsFull`           | 2,147,483,647 個を超える地物を管理しようとした場合 |



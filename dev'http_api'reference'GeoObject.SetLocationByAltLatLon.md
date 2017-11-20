# GeoObject.SetLocationByAltLatLon

GeoObject の地球上での位置を設定します。

# Params

```js
{ "id": <number>
, "location":
    [ <number;altitude_in_m>, <number;latitude_in_deg>, <number;longitude_in_deg> ]
    // or { "altitude": <number;m>, "latitude": <number;deg>, "longitude": <number;deg> }
}
```

# Result

なし

# Error

| Code | Message                                                    | Situation and Factors                                    |
|------|------------------------------------------------------------|----------------------------------------------------------|
| 5    | `EGeoObjectError::IDIsNotFound`                            | 存在しないIDを指示した                                   |
| 16   | `EGeoObjectError::VertexIsGlobalAddressButVerticesIsEmpty` | 頂点がグローバルアドレスモードに設定されているが頂点が空 |

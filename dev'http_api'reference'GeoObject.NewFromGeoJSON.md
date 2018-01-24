# GeoObject.NewFromGeoJSON

GeoJSON 形式のデータから GeoObject 群を生成します。

# Params

## 直接 GeoJSON を記述する場合

```js
{ "GeoJSON": <object:geo_json_object>
}
```

## URL から間接的に GeoJSON を扱う場合

- 4.0.0.15 以降 URL による間接的な扱いに対応しました。

```js
{ "url": <string:URL> // 例: "g4fs://tmp/my_something.geojson"
}
```

# Result

GeoJSON に含まれる `Feature` から問題なく生成できた GeoObject の ID のリスト、何らかの問題が生じた場合には `Feature` 単位としてのインデックス番号を伴うエラーメッセージのリストを同時に返します。

```js
{ "ids": [ <number:geo_object_id> ]
, "errors": [ <string:error_message> ]
}
```

# Example

- [GeoJSON を扱う](https://github.com/godai-kaihatsu/gondwana/wiki/dev'geo_object'geo_json)
# GeoObject.NewFromGeoJSON

GeoJSON 形式のデータから GeoObject 群を生成します。

# Params

```js
{ "GeoJSON": <object:geo_json_object>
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
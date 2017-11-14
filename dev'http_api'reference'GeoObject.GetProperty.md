# GeoObject.GetProperty

GeoObject からプロパティーを取得します。

# Params

```js
{ "id": <number>      // optional-A
, "ids": [ <number> ] // optional-A
, "property: <string>       // optional-B
, "properties: [ <string> ] // optional-B
, "invalid_key_is_not_an_error": <bool> // optional
}
```

- optional-A の何れかは必須。両方の定義がある場合は `id` のみ対象とする。
- optional-B の何れかは必須。両方の定義がある場合は `tag` のみ対象とする。
- 複数のプロパティーを対象とする場合は `invalid_key_is_not_an_error` は必須となり、 `true` の場合には存在しないプロパティーをエラー扱いしません。

# Result

ID が 1 件のみの場合:

```js
<string> // or { "code": <number>, "message": <string> }
```

ID が複数の場合:

```js
{ <string;id>: <string;value> // or { "code": <number>, "message": <string> }
}
```


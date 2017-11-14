# GeoObject.HasProperty

GeoObject にプロパティーが存在するか判定します。

# Params

```js
{ "id": <number>      // optional-A
, "ids": [ <number> ] // optional-A
, "property: <string>       // optional-B
, "properties: [ <string> ] // optional-B
}
```

- optional-A の何れかは必須。両方の定義がある場合は `id` のみ対象とする。
- optional-B の何れかは必須。両方の定義がある場合は `tag` のみ対象とする。

# Result

ID が 1 件のみの場合:

```js
<bool>
```

ID が複数の場合:

```js
{ <string;id>: <bool>
}
```

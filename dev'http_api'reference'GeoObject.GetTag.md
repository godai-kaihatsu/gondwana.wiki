# GeoObject.GetTag

GeoObject に設定された Tag を取得します。

# Params

```js
{ "id": <number>      // optional-A
, "ids": [ <number> ] // optional-A
}
```

- optional-A の何れかは必須。両方の定義がある場合は `id` のみ対象とする。

# Result

ID が 1 件のみの場合:

```js
[ <string;tag>
]
```

ID が複数の場合:

```js
{ <string;id>: [ <string;tag> ] // or { "code": <number>, "message": <string> }
}
```

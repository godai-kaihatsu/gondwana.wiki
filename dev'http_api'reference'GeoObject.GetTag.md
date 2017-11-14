# GeoObject.SetTag

GeoObject に設定された Tag を取得します。

# Params

```js
{ "id": <number>      // optional-A
, "ids": [ <number> ] // optional-A
}
```

- optional-A の何れかは必須。両方の定義がある場合は `id` のみ対象とする。

# Result

Params で `id` が有効な場合:

```js
[ <string;tag>
]
```

Params で `ids` が有効な場合:

```js
{ <string;id>: [ <string;tag> ] // or { "code": <number>, "message": <string> }
}
```

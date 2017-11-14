# GeoObject.SetProperty

GeoObject にプロパティーを設定します。

# Params

```js
{ "id": <number>      // optional-A
, "ids": [ <number> ] // optional-A
, "property: { <string;key>: <string;value> }   // optional-B
, "properties: { <string;key>: <string;value> } // optional-B
}
```

- optional-A の何れかは必須。両方の定義がある場合は `id` のみ対象とする。
- optional-B の何れかは必須。両方の定義がある場合は `tag` のみ対象とする。
- "property" に複数の key-value をセットした場合は先頭の 1 つのみを対象とする。

# Result

ID が 1 件のみの場合:

```js
null // or { "code": <number>, "message": <string> }
```

ID が複数の場合:

```js
{ <string;id>: null // or { "code": <number>, "message": <string> }
}
```

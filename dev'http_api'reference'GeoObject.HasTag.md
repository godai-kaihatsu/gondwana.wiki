# GeoObject.HasTag

GeoObject が Tag を含むか判定します。

# Params

```js
{ "id": <number>      // optional-A
, "ids": [ <number> ] // optional-A
, "tag: <string>      // optional-B
, "tags: [ <string> ] // optional-B
}
```

- optional-A の何れかは必須。両方の定義がある場合は `id` のみ対象とする。
- optional-B の何れかは必須。両方の定義がある場合は `tag` のみ対象とする。

# Result

Params で `id` が有効な場合:

```js
<bool>
```

Params で `ids` が有効な場合:

```js
{ <string;id>: <bool>
}
```

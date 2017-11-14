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

ID が 1 件のみの場合:

```js
<bool>
```

ID が複数の場合:

```js
{ <string;id>: <bool>
}
```

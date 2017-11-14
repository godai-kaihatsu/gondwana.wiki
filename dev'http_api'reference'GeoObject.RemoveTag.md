# GeoObject.RemoveTag

GeoObject に設定された Tag を削除します。

# Params

```js
{ "id": <number>      // optional-A
, "ids": [ <number> ] // optional-A
, "tag: <string>      // optional-B
, "tags: [ <string> ] // optional-B
, "invalid_tag_is_not_an_error": <bool>
}
```

- optional-A の何れかは必須。両方の定義がある場合は `id` のみ対象とする。
- optional-B の何れかは必須。両方の定義がある場合は `tag` のみ対象とする。
- `invalid_tag_is_not_an_error` が `true` の場合は存在しないタグを削除しようとしてもエラーとしない。

# Result

成功した場合は `null` 、失敗した場合はエラーオブジェクトが帰る。

Params で `id` が有効な場合:

```js
null // or { "code": <number>, "message": <string> }
```

Params で `ids` が有効な場合:

```js
{ <string;id>: null // or { "code": <number>, "message": <string> }
}
```

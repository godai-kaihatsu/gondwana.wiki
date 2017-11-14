# GeoObject.Remove

地物を削除します。

# Params

pattern 1:

```js
<number;id>
```

pattern 2:

```js
[ <number;id> ]
```

# Result

pattern 1:

```js
null
```

pattern 2:

```js
[ { <string;id> : null // or { "code": <number:error_code", "message": <string:error_message>
  }
]
```

# Error

pattern 1:

| Code   | Message                         | Situation and Factors          |
|--------|---------------------------------|--------------------------------|
| -32602 | Invalid Parameter               | 不正な引数でリクエストした     |
| 5      | `EGeoObjectError::IDIsNotFound` | 存在しないIDを削除しようとした |

pattern 2:

| Code   | Message                         | Situation and Factors          |
|--------|---------------------------------|--------------------------------|
| -32602 | Invalid Parameter               | 不正な引数でリクエストした     |

但し、個々の結果ごとにエラーが発生した場合に `null` ではないエラーオブジェクトが含まれる場合がある。


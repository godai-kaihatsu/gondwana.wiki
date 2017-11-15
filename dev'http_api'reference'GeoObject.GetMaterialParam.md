# GeoObject.GetMaterialParam

GeoObject のマテリアルパラメーターを取得します。

# Params

Pattern 1: すべて取得

```js
<number;id>
```

Pattern 2: 一部のキーのみ取得

```js
{ "id": <number>
, "keys": [ <string;key> ]
, "invalid_key_is_not_an_error": <bool>
}
```

- invalid_key_is_not_an_error が `true` の場合は存在しないキーの値は取得しないだけの動作となります。 `false` の場合は存在しないキーを取得しようとした場合にエラーを返します。

Pattern 3: 単一のキーの値を取得

```js
{ "id": <number>
, "key": <string>
}
```

# Result

Pattern 1, Pattern 2: オブジェクトとして key-value を取得

```js
{ <string;key>:
    <number;scalar_value> // or [ <number;vector_value_0>, <number;vector_value_1>, <number;vector_value_2>, <number;vector_value_3> ]
}
```

Pattern 3: 値を取得

```js
<number;scalar_value> // or [ <number;vector_value_0>, <number;vector_value_1>, <number;vector_value_2>, <number;vector_value_3> ]
```

# Error
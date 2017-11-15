# GeoObject.GetIndex

インデックスを取得します。

# Params

Pattern 1: 全てのインデックスを取得

```js
<number;id>
```

Pattern 2: 始点と取得数を指定して一部のインデックスを取得

```js
{ "id"; <number;id>
, "begin_index": <number>
, "quantity": <number>
}
```

Pattern 3: 任意のインデックスのインデックスを取得

```js
{ "id"; <number;id>
, "indices": [ <number;index> ]
}
```

Pattern 4: 1つのインデックスを取得

```js
{ "id"; <number;id>
, "index": <number;index>
}
```

# Result

Pattern 1, Pattern 2: 配列で結果が得られる

```js
[ <number;index_value_0>
]
```

Pattern 1, Pattern 2 の場合は複数、 Pattern 4 の場合は1つ分のインデックスの構成要素の値が単一の配列に展開されて得られる。

Pattern 3: オブジェクトで結果が得られる

```js
{ <string;id>: <number;index_value>
}
```

Pattern 4: 値が直接得られる

```js
<number;index_value>
```

# Error

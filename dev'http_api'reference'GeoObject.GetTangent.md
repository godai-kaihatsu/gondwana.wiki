# GeoObject.GetTangent

X正接を取得します。

# Params

Pattern 1: 全てのX正接を取得

```js
<number;id>
```

Pattern 2: 始点と取得数を指定して一部のX正接を取得

```js
{ "id"; <number;id>
, "begin_index": <number>
, "quantity": <number>
}
```

Pattern 3: 任意のインデックスのX正接を取得

```js
{ "id"; <number;id>
, "indices": [ <number;index> ]
}
```

Pattern 4: 1つのX正接を取得

```js
{ "id"; <number;id>
, "index": <number;index>
}
```

# Result

Pattern 1, Pattern 2, Pattern 4: 配列で結果が得られる

```js
[ <number;tangent_0_x>, <number;tangent_0_y>, <number;tangent_0_z>
]
```

Pattern 1, Pattern 2 の場合は複数、 Pattern 4 の場合は1つ分のX正接の構成要素の値が単一の配列に展開されて得られる。

Pattern 3: オブジェクトで結果が得られる

```js
{ <string;id>:
  [ <number;tangent_0_x>, <number;tangent_0_y>, <number;tangent_0_z>
  ]
}
```

# Error

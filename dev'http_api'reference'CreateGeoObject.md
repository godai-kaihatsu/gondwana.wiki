# CreateGeoObject

地物を生成します。

## result

- 成功した場合は `0` 以上の値が返ります。この値は生成した地物を一意に特定するIDです。
- 失敗した場合は `0` 未満の負の値が返ります。この値は失敗原因を特定するために有用な一意のエラーコードです。

```js
<id_or_error_code:number>
```

### エラーコード

- -1 : 開発環境での高度なデバッグを要する原因の特定が困難なエラーが発生

## params

- このメソッドは低レベルAPIであり、汎用的な多くのパラメーターはオプショナルです。
- 必要最小限のパラメーター構成は `vertices` `indices` です。
- `vertex_is_global_address` を `false` に設定する場合は `vertices` をオブジェクトのローカル座標として扱うのでオブジェクトのワールド座標は `location` で与えます。
- `material_type` を `"vertex_color"` に設定する場合は `vertex_colors` で頂点ごとの色付けを定義します。
- `material_type` を `"texture"` に設定する場合は `uvs` で頂点ごとのテクスチャー座標、 `texture` でテクスチャー画像データを定義します。

```js
{ "name": <string>         // optional
, "tags": [ <tag:string> ] // optional
, "vertex_is_global_address": <boolean> // optional(default=false)
, "location":
  [ <alt:number>
  , <lat:number>
  , <lon:number>
  ] // optional; if vertex_is_global_address=false then required.
, "vertices":
  [ [ <alt:number> // [m]
    , <lat:number> // [deg]
    , <lon:number> // [deg]
    ]
  ]
, "indices":
  [ <number>
  , ...
  ]
, "normals":
  [ [ <x:number>
    , <y:number>
    , <z:number>
    ]
  ] //optional
, "vertex_colors":
  [ [ <r-unorm:number>
    , <g-unorm:numebr>
    , <b-unorm:number>
    , <a-unorm:number>
    ]
  ] //optional
, "uvs":
  [ [ <u-unorm:number>
    , <v-unorm:numebr>
    ]
  ] //optional
, "material_type": <string> // optional(default=vertex_color); vertex_color, solid_color, rock, glass, grass, steel, texture, etc.
, "material_params":
  { <key:string>: <number>
  , ...
  } // optional
, "texture":
  { "width": <number>
  , "height": <number>
  , "data":
    [ <element:value> // [ <r-unorm:number>, <g-unorm:number>, ... ] or <grayscale-unorm:number>
    , ...
    ]
  } // optional
}
```

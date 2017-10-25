# CreateGeoObject

地物を生成します。

## result

成功した場合は `error_code` に `0` が与えられ、生成した地物を一意に特定する `id` も返されます。失敗した場合は `error_code` に `0` ではない値が返ります。

```js
{ "error_code": <number>
, "id": <geo_object_id:number>
}
```

## params

- このメソッドは低レベルAPIであり、汎用的な多くのパラメーターはオプショナルです。
- 必要最小限のパラメーター構成は `vertices` `indices` です。
- `unit.vertex` を `"local"` に設定する場合は `vertices` をオブジェクトのローカル座標として扱うのでオブジェクトのワールド座標は `location` で与えます。
- `material_type` を `"vertex_color"` に設定する場合は `vertex_colors` で頂点ごとの色付けを定義します。
- `material_type` を `"texture"` に設定する場合は `uvs` で頂点ごとのテクスチャー座標、 `texture` でテクスチャー画像データを定義します。

```js
{ "name": <string>         // optional
, "tags": [ <tag:string> ] // optional
, "unit":
  { "vertex": <string> // optional(default=global); global (={altitude,latitude,longitude}), local
  , "length": <string> // optional(default=m); mm, cm, m, km
  , "angle": <string> // optional(default=deg); deg, rad
  } // optional
, "location":
  { "latitude": <number> // optional
  , "longitude": <number> // optional
  , "altitude": <number> // optional
  } // optional
, "vertices":
  [ [ <x-or-alt:number>
    , <y-or-lat:number>
    , <z-or-lon:number>
    ] // note: these params are local coordinates. defaut unit is [m]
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
, "material_type": <string> // optional(default=vertex_colored); vertex_color, solid_color, rock, glass, grass, steel, texture, etc.
, "material_params":
  { <key:string>: <number>
  , ...
  } // optional
, "texture":
  { "width": <number>
  , "height": <number>
  , "element_type": <string> // optional(default=rgba); rgba, rgb, rg, glayscale
  , "data":
    [ <element:value> // element_type = { rgba, rgb, rg } -> [ <r-unorm:number>, ... ], element_type = { glayscale } -> <v-unorm:number>
    , ...
    ]
  } // optional
}
```

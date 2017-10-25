# CreateGeoObject

地物を生成します。

## result

生成した地物を一意に特定する id が返されます。

```json
<geo_object_id:number>
```

## params

- このメソッドは低レベルAPIであり、汎用的な多くのパラメーターはオプショナルです。
- 必要最小限のパラメーター構成は `vertices` `indices` です。
- `unit.vertex` を `"local"` に設定する場合は `vertices` をオブジェクトのローカル座標として扱うのでオブジェクトのワールド座標は `location` で与えます。

```json
{ "name": <string>         // optional
, "tags": [ <tag:string> ] // optional
, "unit":
  { "vertex": <string> // global (={altitude,latitude,longitude}), local
  , "length": <string> // mm, cm, m, km
  , "angle": <string> // deg, rad
  }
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
, "material_type": <string> // optional; vertex_colored, solid_color, rock, glass, grass, steel, etc.
, "material_params":
  { <key:string>: <number>
  , ...
  } // optional
}
```

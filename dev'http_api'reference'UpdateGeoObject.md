# UpdateGeoObject

生成済みの地物を更新します。

## result

- 成功した場合は `error_code` に `0` が与えられ、更新した地物を一意に特定する `id` も返されます。失敗した場合は `error_code` に `0` ではない値が返ります。
- `vertices` に含まれる定義の総数（＝頂点数）を変更する場合、 `indices` を変更する場合は地物の `id` も更新されます。更新前の `id` は無効となります。

```js
{ "error_code": <number>
, "id": <geo_object_id:number>
}
```

## params

- パラメーターは [CreateGeoObject](dev'http_api'reference'CreateGeoObject) の仕様に準じ、更新したいパラメーター群を定義します。

```js
{ "id": <geo_object_id:number>
, "name": <string>         // optional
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
  ] // optional
, "indices":
  [ <number>
  , ...
  ] // optional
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
, "material_type": <string> // optional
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

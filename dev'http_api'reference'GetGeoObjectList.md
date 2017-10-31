# GetGeoObjectList

地物の一覧を取得します。

## result

- params で `filter` を与えた場合は返り値に列挙される地物が制限されます。
- params で `columns` を与えた場合は返り値に含まれる地物の情報が定義されたカラムのみに制限されます。

```js
[ { "id": <geo_object_id:number>
  , "name": <string>
  , "tags": [ <string> ]
  , "vertex_is_global_address": <boolean>
  , "location":
    { "latitude": <number>
    , "longitude": <number>
    , "altitude": <number>
    } // optional; vertex_is_global_address が true の場合には定義されます。
  , "vertices":
    [ [ <local-x:number>
      , <local-y:number>
      , <local-z:number>
      ]
    , ...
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
    , ...
    ]
  , "vertex_colors":
    [ [ <r-unorm:number>
      , <g-unorm:numebr>
      , <b-unorm:number>
      , <a-unorm:number>
      ]
    , ...
    ]
  , "uvs":
    [ [ <u-unorm:number>
      , <v-unorm:numebr>
      ]
    ]
  , "material_type": <string>
  , "material_params":
    { <key:string>: <number>
    , ...
    }
  , "texture":
    { "width": <number>
    , "height": <number>
    , "data":
      [ <element:value> // [ <r-unorm:number>, <g-unorm:number>, ... ] or <grayscale-unorm:number>
      , ...
      ]
    }
  }
]
```

## params

- `columns` に与える文字列は `id` `name` `tags` など result で与えられる地物の情報のオブジェクトのキー値の群を定義する
- `filter` は全て AND で動作する。
- `filter` の `area` の `rectangular` `circle` は地物の altitude を無視する。

```js
{ "columns": [ <column_name:string> ]
, "ids": [ <geo_object_id:number>, ... ] // optional
, "unit":
  { "vertex": <string> // optional(default=global); global (={altitude,latitude,longitude}), local
  , "length": <string> // optional(default=m); mm, cm, m, km
  , "angle": <string> // optional(default=deg); deg, rad
  } // optional
, "filter":
  { "name": <regex:string> // optional
  , "tag": <regex:string> // optional
  , "area":
    { "rectangler":
      { "range":
        { "latitude":
          [ <min-closed:number> // [deg]
          , <max-open:number>  // [deg]
          ] // note: range is [min-closed..max-open)
        , "longitude":
          [ <min-closed:number> // [deg]
          , <max-open:number> // [deg]
          ] // note: range is [min-closed..max-open)
        } // optional
      , "center":
        { "latitude": <number> // [deg]
        , "longitude": <number> // [deg
        } // optional
      , "delta":
        { "latitude": <number> // [deg]
        , "longitude": <number> // [deg
        } // optional
      , "inclusion_pattern": <string> // optional(default=any) any or all
      } // optional; if use rectangular filter then required definition of any of range or ( center and delta )
    , "circle":
      { "center":
        { "latitude": <number> // [deg]
        , "longitude": <number> // [deg]
        }
      , "radius": <number> // [m]
      , "inclusion_pattern": <string> // optional(default=any) any or all
      } // optional
    , "altitude":
      { "range":
        [ <min-closed:number> // [m]
        , <max-closed:number> // [m]
        ] // optional; note: range is [min-closed..max-open), unit is [m]
      , "inclusion_pattern": <string> // optional(default=any) any or all
      }
    } // optional
  } // optional
} // optional
```

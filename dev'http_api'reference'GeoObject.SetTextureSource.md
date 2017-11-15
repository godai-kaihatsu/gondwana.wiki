# GeoObject.SetTextureSource

GeoObject にテクスチャーソースを設定します。

# Params

Pattern 1: テクスチャーソース群を完全なリストとして設定する場合

```js
{ "id": <number>
, "texturesources":
  [ { "data": [ <number> ]
    , "width": <number>
    , "height": <number>
    , "type": <string> // "R-UINT8", "RG-UINT8", "RGB-UINT8", "RGBA-UINT8", "R-FLOAT", "RG-FLOAT", "RGB-FLOAT", "RGBA-FLOAT"
    , "no_tiling": <bool> // optional; default = false
    , "preserve_border": <bool> // optional; default = false
    , "material_textre_id": <string> // optiona; default = "texture_0"
    , "shared_texture_name": <string> // optional; default = ""
    }
  ]
}
```

Pattern 2: 既存のテクスチャーソース1つを再定義する場合

```js
{ "id": <number>
, "index": <number>
, "auto_resize: <bool>
, "texturesource":
  [ { "data": [ <number> ]
    , "width": <number>
    , "height": <number>
    , "type": <string> // "R-UINT8", "RG-UINT8", "RGB-UINT8", "RGBA-UINT8", "R-FLOAT", "RG-FLOAT", "RGB-FLOAT", "RGBA-FLOAT"
    , "no_tiling": <bool> // optional; default = false
    , "preserve_border": <bool> // optional; default = false
    , "material_textre_id": <string> // optiona; default = "texture_0"
    , "shared_texture_name": <string> // optional; default = ""
    }
  ]
}
```

# Result

なし

# Error


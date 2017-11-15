# GeoObject.SetTextureSource

GeoObject のテクスチャーソースを取得します。

# Params

Pattern 1: テクスチャーソース群を完全なリストとして設定する場合

```js
<number;id>
```

Pattern 2: 既存のテクスチャーソース1つを取得する場合

```js
{ "id": <number>
, "index": <number>
}
```

# Result

Pattern 1:

```js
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
```

Pattern 1:

```js
{ "data": [ <number> ]
, "width": <number>
, "height": <number>
, "type": <string> // "R-UINT8", "RG-UINT8", "RGB-UINT8", "RGBA-UINT8", "R-FLOAT", "RG-FLOAT", "RGB-FLOAT", "RGBA-FLOAT"
, "no_tiling": <bool>
, "preserve_border": <bool>
, "material_textre_id": <string>
, "shared_texture_name": <string>
}
```

# Error


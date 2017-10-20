# GetLocation

注視点の位置を取得。

## params

```
{ "unit:
  { "length": <string> // optional; "ft" を定義した場合は結果を ft 単位で返す。その他の場合は m 単位。
  , "angle": <string> // optional; "rad" を定義した場合は結果を rad 単位で返す。その他の場合は deg 単位。
  } // optional 
} // optional
```

## result

```cpp
{ "altitude": <number> // 注視点の高度
, "latitude": <number> // 注視点の緯度
, "longitude": <number> // 注視点の経度
, "unit":
  { "length": <string> // 長さの単位を表す文字列。 "m" または "ft"
  , "angle": <string> // 角度の単位を表す文字列。 "deg" または "rad"
  }
}
```

## 例

### Response

#### params なし

```json
{ "altitude": 1000.9599609375
, "latitude": 43.04821111666358
, "longitude": 141.31677391961097
, "unit":
  { "length": "m"
  , "angle": "deg"
  }
}
```

#### params あり

params:

```json
{ "unit":
  { "length": "ft"
  , "angle": "rad"
  }
}
```

result:

```json
{ "altitude": 305.09259033203125
, "latitude": 0.75133304198715034
, "longitude": 2.4664430618286928
, "unit":
  { "length": "ft"
  , "angle": "rad"
  }
}
```
# ProceduralPlanet.SetDateTime

日付と時刻を設定する。

# params

- (1) ISO8601 形式の文字列、 (2) `year`, `month`, `day`, `hour`, `minute`, `second`, `delta_minutes` をキーとしたオブジェクトの2通りの与え方に対応する。
- `delta_minutes` 省略時は +540 （JST相当）が標準値として採用される。

(1)

```json
"2018-03-06T02:48:14Z"
```

(2)

```json
{
    "year": 2018,
    "month": 3,
    "day": 6,
    "hour": 2,
    "minute": 48,
    "second": 14,
    "delta_minutes": 540
}
```

# result

なし
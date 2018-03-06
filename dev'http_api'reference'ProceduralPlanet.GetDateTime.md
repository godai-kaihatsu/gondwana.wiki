# ProceduralPlanet.GetDateTime

日付と時刻を取得する。

# params

- (1) なし、 (2) `delta_minutes` でタイムゾーンの時差を与える、 (3) `iso8601` 形式を指定する3つのパターンが有効。
- `delta_minutes` 省略時は `+540` （JST相当）が標準の値として採用される。
- `iso8601` 省略時は `false` が標準の値として採用される。 `false` の場合は `year`, `month`, `day`, `hour`, `minute`, `second` をキーとしたオブジェクトが return され、 `true` の場合は ISO8601 形式の文字列が return される。

```json
[ { "jsonrpc": "2.0", "id": 1, "method": "ProceduralPlanet.GetDateTime" }
, { "jsonrpc": "2.0", "id": 2, "method": "ProceduralPlanet.GetDateTime", "params": { "delta_minutes": 540 } }
, { "jsonrpc": "2.0", "id": 3, "method": "ProceduralPlanet.GetDateTime", "params": { "delta_minutes": 0 } }
, { "jsonrpc": "2.0", "id": 3, "method": "ProceduralPlanet.GetDateTime", "params": { "iso8601": true } }
]
```

# result

params の例のバッチを実行すると次のような result が得られる。

```json
[
        {
                "jsonrpc": "2.0",
                "id": 1,
                "result":
                {
                        "year": 2018,
                        "month": 3,
                        "day": 6,
                        "hour": 2,
                        "minute": 48,
                        "second": 14
                }
        },
        {
                "jsonrpc": "2.0",
                "id": 2,
                "result":
                {
                        "year": 2018,
                        "month": 3,
                        "day": 6,
                        "hour": 2,
                        "minute": 48,
                        "second": 14
                }
        },
        {
                "jsonrpc": "2.0",
                "id": 3,
                "result":
                {
                        "year": 2018,
                        "month": 3,
                        "day": 5,
                        "hour": 17,
                        "minute": 48,
                        "second": 14
                }
        },
        {
                "jsonrpc": "2.0",
                "id": 3,
                "result": "2018-03-06T02:48:14.928Z"
        }
]
```

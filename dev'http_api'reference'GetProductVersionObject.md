# GetProductVersionObject

製品のバージョン情報オブジェクトを取得。

## params

n/a

## result

```cpp
{ "major": <number> // メジャーバージョン番号
, "minor": <number> // マイナーバージョン番号
, "revision": <number> // リビジョン番号
, "build": <number> // ビルド番号
, "code_name": <string> // コードネーム
}
```

## 例

#### Response

```json
{ "major": 4
, "minor": 0
, "revision": 0
, "build": 4
, "code_name": "preview-2"
}
```

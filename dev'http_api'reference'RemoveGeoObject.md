# RemoveGeoObject

地物を削除します。

## result

params の定義方法によらず常にリスト形式で返ります。

```js
[ "error_code": <number> // 0 is succeeded, else are error.
, ...
]
```

### エラーコード

- -1 : 指定された id は存在しません

## params

```js
[ <id:number>
, ...
]
```

または

```js
<id:number>
```
# RemoveGeoObject

地物を削除します。

## result

params の定義方法によらず常にリスト形式で返ります。

```js
[ { "id": <number>
  , "error_code": <number> // 0 is succeeded, else are error.
  }
]
```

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
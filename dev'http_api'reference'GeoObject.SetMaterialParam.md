# GeoObject.SetMaterialParam

GeoObject のマテリアルパラメーターを設定します。

# Params

```js
{ "id": <number>
, "material_params": // or "material_param"
  { <string;key>:
      <number;scalar_value> // or [ <number;vector_value_0>, <number;vector_value_1>, <number;vector_value_2>, <number;vector_value_3> ]
  }
}
```

- "material_param" が設定された場合は最初の1件のみ設定します。
- "material_params" が設定された場合は全てのマテリアルパラメーターを設定します。
- マテリアルパラメーターは key-value の組みからなり、 key は文字列、 value は scalar （単一の数値）または vector （4個1組の数値）の何れかを設定できます。

# Result

なし

# Error


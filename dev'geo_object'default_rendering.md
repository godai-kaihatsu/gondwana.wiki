# DefaultRendering による点の簡易表示

4.0.0.11 以降 GeoObject には DefaultRendering 機能が実装され、点を簡単に描画できるようになりました。この機能は標準で有効で、次の条件の場合に自動的に簡易的な点の表示が行われます。

1. Indices が設定されていない状態で、
2. Vertices が1つだけ設定されている状態

4.0.0.11 時点では暫定的な仕様として赤い点（矩形）が表示されるようになります。この点の色は、 VertexColors に1つ以上の色が与えられている場合は、 `VertexColors[0]` の色が採用され、任意の色を設定できるようになっています。

![image](https://user-images.githubusercontent.com/115972/34286750-2117fdd2-e726-11e7-9cbe-05dbac0cfc36.png)

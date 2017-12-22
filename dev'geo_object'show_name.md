# ShowName による name プロパティーの表示

4.0.0.11 以降 GeoObject には ShowName 機能が実装され、プロパティーに `name` が与えられている場合にはその値の文字列を画面上に表示できるようになりました。この機能は標準で有効です。

4.0.0.11 時点では暫定的な仕様として赤い文字で表示されるようになります。この色は、 VertexColors に1つの色が与えられている場合は、 `VertexColors[0]` の色が採用され、 VertexColors に2つ以上の色が与えられている場合には `VertexColors[1]`が採用され、任意の色を設定できるようになっています。

VertexColors の `[0]` と `[1]` を設定することで、 DefaultRendering 機能と個別の色を設定できます。

![image](https://user-images.githubusercontent.com/115972/34286750-2117fdd2-e726-11e7-9cbe-05dbac0cfc36.png)

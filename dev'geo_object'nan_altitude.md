# 地形の標高に自動フィットする地物

GeoObject の Global Address では altitude 成分を `NaN` とすると 地形システムから標高を取得し、自動的に地表を altitude に設定します。

この機能を用いると、山の頂上の点や、地図タイルでは直接扱いにくい変形した領域の経緯度領の地面に画像を表示できます。 GeoJSON の読み込み機能でも altitude は `NaN` で Vertices が生成され、この機能によって適当な地表上へ配置、表示されています。

![image](https://user-images.githubusercontent.com/115972/34277540-92ae276a-e6e9-11e7-87ee-6c62f4e497f0.png)

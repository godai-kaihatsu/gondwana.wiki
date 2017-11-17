# 地形の注視点のセルの隣接セルの詳細化を制限したい

## 設定

- G4/Saved/Config/WindowsNoEditor/Game.ini

```ini
[/Script/G4.ProceduralPlanet]
enable_adjacency_cells=False
```

## 解説

- `enable_adjacency_cells` 注視点のセルの離接セルについても注視点と同等の LOD まで詳細化するか否かの設定です。デフォルト値は `True` です。
- この値を `False` にすると、カメラの向きによっては残念な描画結果となる場合が生じますが、実行時の負荷はおおよそ1/2程度に低減されます。

## 注意

- この設定項目はパワーユーザーを対象としています。
- 一般ユーザー向けには将来的に実行中のGUIから設定可能となる可能性があります。

# 任意の地球上の位置で開始、あるいは終了時の位置から次回の起動時に開始したい

## コンフィグレーション記述例

- G4/Saved/Config/WindowsNoEditor/Game.ini

```ini
[/Script/G4.PlanetCharacter]
# 経度、緯度を度数法単位で定義
initial_lonlat=(X=141.637,Y=43.941)
# 高度をメートル単位で定義
initial_altitude_in_meters=1000
# 終了時の位置情報を保存したい場合は True, 保存したくない場合は False
save_final_location=False
```

## 注意

- この設定項目はパワーユーザーを対象としています。
- 一般ユーザー向けには将来的に実行中のGUIから設定可能となる可能性があります。


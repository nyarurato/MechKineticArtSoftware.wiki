# 大きな流れ
1. Duet制御基板の電源配線、動作確認
2. Duet制御基板の設定
3. 各種配線
4. MKAソフトの設定
5. MKAソフトを使ったモーションの作成

# 1. Duet制御基板の電源配線、動作確認


## 1.1 電源配線
電源を準備します。  
以下は24V直流電源の例です。L、Nにコンセント側、+V、-Vは制御基板側に接続する部分です。  
![wiring4](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/0268a98a-9850-41ab-b79e-0166cf024420)  
(from: https://docs.avalontech.jp/CNC/Electrical_Manual/PowerSupply by AvalonTech)

Duet基板の端子台にVIN,GNDと書いてある箇所にそれぞれ電源の+、-を接続します。

|Duet基板側|電源|備考|
|---|---|--|
|VIN|V+（プラス）|直流11V～32Vまで|
|GND|V-（マイナス）||

![wiring_d3_power_02](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/a9774635-4f6e-42f1-8ce7-6e45bae7c363)  
(from: https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3 by Duet3D)
![wiring_d3_power_01](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/a3f6c14f-452f-4eba-9cc1-b3ce1eb1e440)  

(from: https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3 by Duet3D)

参考：
- https://docs.avalontech.jp/CNC/Electrical_Manual/PowerSupply
- https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3

# 2. Duet制御基板の設定
https://bbs.avalontech.jp/t/topic/1411/3?u=nyaru

# 3. 各種配線
https://docs.avalontech.jp/CNC/Electrical_Manual/Motor_Wiring
https://docs.avalontech.jp/CNC/Electrical_Manual/LimitSwitch

# 4. MKAソフトの設定


# 5. MKAソフトを使ったモーションの作成


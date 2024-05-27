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
Duet基板の端子台のネジを緩め、ケーブルを差し込みネジを締め込んでしっかり固定します。
> [!WARNING]  
> +、-の逆接続に注意します。

|Duet基板側|電源|備考|
|---|---|--|
|VIN|V+（プラス）|直流11V～32Vまで|
|GND|V-（マイナス）||

- Duet3 MB 6HCの場合   
![wiring_d3_power_02](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/a9774635-4f6e-42f1-8ce7-6e45bae7c363)  
(from: https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3 by Duet3D)

- Duet3 Mini 5+の場合  
![wiring_d3_power_01](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/a3f6c14f-452f-4eba-9cc1-b3ce1eb1e440)  
(from: https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3 by Duet3D)

再度接続を確認し、直流電源のコンセントをつなぎ制御基板へ電源供給を試します。  
無事電源が供給されていれば下図赤枠で囲まれた部分の各種LEDが点灯します。  
- Duet3 MB 6HCの場合   
![wiring_d3_led_02](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/18d75ed6-fdd1-4227-8c48-d6d21b1edab5)  
(from: https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3 by Duet3D)

- Duet3 Mini 5+の場合  
![wiring_d3_led_01](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/3af332c5-7d79-4ec0-85d8-bd6fea62dea4)  
(from: https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3 by Duet3D)

LEDの点灯確認が終われば一度電源を切っておきましょう。

参考：
- https://docs.avalontech.jp/CNC/Electrical_Manual/PowerSupply
- https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3

## 1.2 ネットワーク設定
configファイルをこちらからダウンロードします。
https://bbs.avalontech.jp/t/topic/1411/3

Duet制御基板に付属するmicroSDを取り出し、PCで開きsys/config.gをダウンロードしたconfigファイルで上書きします。
![image](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/b47b28be-ce03-4a3e-97d8-6d21bd82fabe)
![image](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/e214016d-4738-4f6b-b320-2a163e4e5931)


この後にconfig.gをテキストエディタで開いて、ネットワークの設定を行います。

IPアドレスの設定 M552の行を編集します。
KASソフトでは192.168.0.56がデフォルト設定ですが、ネットワーク環境によっては動作しないことがあります。その場合はM552 P0.0.0.0 S1としてIPアドレス自動設定にします。 
![image](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/b66b1c00-ab14-476d-b76c-e44676ed3e0b)

編集が終わったら保存し、microSDカードをDuet基板に戻します。

## 1.3 WEBUI動作確認
Duet制御基板のLAN端子にLANケーブルを挿し、ハブやルーター、PCに接続します。
![image](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/c342d910-37b7-495f-bfee-8d03fdb68753)

> [!NOTE] 
> ネットワーク経由ではなく、USB-LANアダプタ経由やPCにLANケーブル挿す場合は別途設定が必要となります。  
> https://bbs.avalontech.jp/t/duet3-usb-lan/611



# 2. Duet制御基板の設定
https://bbs.avalontech.jp/t/topic/1411/3

configファイルにて以下の設定が最低限必要です。

- IPアドレスの設定 M552
（KASソフトでは192.168.0.56がデフォルト設定ですが、環境によっては動作しないことがあります。その場合はM552 P0.0.0.0 S1としてIPアドレス自動設定にします。 ）
- 軸の設定M569、M584
- モーターの移動量関連 M92, M350
- モーターの駆動関連 M203, M201
- モーターの移動制限関連 M203
- モーターの電流値関連 M906

トリガーを使用する場合は以下のように設定する必要があります。

- ピン定義 M950 J◯ C”io◯.in”
- トリガー定義 M581 P◯ T◯
リミットスイッチにてホーミングを有効化する場合はリミットスイッチの定義を行います。
（上記configでは;にてコメントアウトされているので、行頭の;を削除します。）

M574 ◯1 S1 P"!^io◯.in"
なお、Tパラメータは2以上にしてください（T0,T1は非常停止系で既に定義されています）


# 3. 各種配線
モーター配線について  
https://docs.avalontech.jp/CNC/Electrical_Manual/Motor_Wiring  

スイッチを使う場合の配線について  
https://docs.avalontech.jp/CNC/Electrical_Manual/LimitSwitch  

# 4. MKAソフトの設定


# 5. MKAソフトを使ったモーションの作成


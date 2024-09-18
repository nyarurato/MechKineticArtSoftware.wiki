# 大きな流れ

1. Duet 制御基板の電源配線、動作確認
2. Duet 制御基板の設定
3. 各種配線
4. MKA ソフトの準備
5. MKA ソフトを使ったモーションの作成

1.~3.についてはDuet制御基板におけるCNCの準備の同項目部分と同じです。

# 1. Duet 制御基板の電源配線、動作確認

## 1.1 電源配線

電源を準備します。  
以下は 24V 直流電源の例です。L、N にコンセント側、+V、-V は制御基板側に接続する部分です。  
![wiring4](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/0268a98a-9850-41ab-b79e-0166cf024420)  
(from: https://docs.avalontech.jp/CNC/Electrical_Manual/PowerSupply by AvalonTech)

Duet 基板の端子台に VIN,GND と書いてある箇所にそれぞれ電源の+、-を接続します。  
Duet 基板の端子台のネジを緩め、ケーブルを差し込みネジを締め込んでしっかり固定します。

> [!WARNING]  
> +、-の逆接続に注意してください。

| Duet 基板側 | 電源           | 備考                 |
| ----------- | -------------- | -------------------- |
| VIN         | V+（プラス）   | 直流 11V ～ 32V まで |
| GND         | V-（マイナス） |                      |

- Duet3 MB 6HC の場合  
  ![wiring_d3_power_02](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/a9774635-4f6e-42f1-8ce7-6e45bae7c363)  
  (from: https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3 by Duet3D)

再度接続を確認し、直流電源のコンセントをつなぎ制御基板へ電源供給を試します。  
無事電源が供給されていれば下図赤枠で囲まれた部分の各種 LED が点灯します。

- Duet3 MB 6HC の場合  
  ![wiring_d3_led_02](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/18d75ed6-fdd1-4227-8c48-d6d21b1edab5)  
  (from: https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3 by Duet3D)

LED の点灯確認が終われば一度電源を切っておきましょう。

参考：

- https://docs.avalontech.jp/CNC/Electrical_Manual/PowerSupply
- https://docs.duet3d.com/en/How_to_guides/Wiring_your_Duet_3

## 1.2 ネットワーク設定

config ファイルをこちらからダウンロードします。
https://bbs.avalontech.jp/t/topic/1411/3

Duet 制御基板に付属する microSD を取り出し、PC で開き sys/config.g をダウンロードした config ファイルで上書きします。
![image](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/b47b28be-ce03-4a3e-97d8-6d21bd82fabe)
![image](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/e214016d-4738-4f6b-b320-2a163e4e5931)

Duet 制御基板は基本的にネットワーク経由でアクセスします。下記を参考にして使用する接続方法を決定してください。
ただし、接続のわかりやすさの観点から現状は有線LANでの接続を推奨します。
https://docs.avalontech.jp/CNC/How_to_guides/duet_connect_way

この後に config.g をテキストエディタで開いて、ネットワークの設定を行います。

有線 LAN 接続の場合、IP アドレスの設定をしておきます。
これは先ほど SD カードに入れた sys/config.g の`M552` の行を編集します。
KAS ソフトでは 192.168.0.56 がデフォルト設定ですが、ネットワーク環境によっては動作しないことがあります。その場合は M552 P0.0.0.0 S1 として IP アドレス自動設定にします。
![image](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/b66b1c00-ab14-476d-b76c-e44676ed3e0b)

編集が終わったら保存し、microSD カードを Duet 基板に戻します。

## 1.3 WEBUI 動作確認

Duet 制御基板の LAN 端子に LAN ケーブルを挿し、ハブやルーター、PC に接続します。
![image](https://github.com/nyarurato/MechKineticArtSoftware/assets/8384007/c342d910-37b7-495f-bfee-8d03fdb68753)

> [!NOTE]
> ネットワーク経由ではなく、USB-LAN アダプタ経由や PC に LAN ケーブル挿す場合は別途設定が必要となります。  
> https://bbs.avalontech.jp/t/duet3-usb-lan/611

下図のようなUI画面が見えれば制御基板のネットワーク設定は正常に行われているのでOKです。
![dwc_dashboard](https://github.com/user-attachments/assets/68d28f9e-18e8-4149-8f0b-c5e04562b0b1)

# 2. Duet 制御基板の設定
WEBUIのメニューからファイル管理→システムを選びます。
config.gのファイルを選択すると編集画面に入ることができます。

ネットワーク設定以外はデフォルト設定でも構いませんが、環境に応じて以下の設定を変更します。

- IP アドレスの設定 M552
  （KAS ソフトでは 192.168.0.56 がデフォルト設定ですが、環境によっては動作しないことがあります。その場合は M552 P0.0.0.0 S1 として IP アドレス自動設定にします。 ）
- 軸の設定 M569、M584
- モーターの移動量関連 M92, M350
- モーターの駆動関連 M203, M201
- モーターの移動制限関連 M203
- モーターの電流値関連 M906

トリガーを使用する場合は以下のように設定する必要があります。

- ピン定義 M950 J◯ C”io◯.in”
- トリガー定義 M581 P◯ T◯
  リミットスイッチにてホーミングを有効化する場合はリミットスイッチの定義を行います。
  （上記 config では;にてコメントアウトされているので、行頭の;を削除します。）

M574 ◯1 S1 P"!^io◯.in"
なお、T パラメータは 2 以上にしてください（T0,T1 は非常停止系で既に定義されています）

参考：
https://bbs.avalontech.jp/t/topic/1411/3
# 3. 各種配線

モーター配線について  
https://docs.avalontech.jp/CNC/Electrical_Manual/Motor_Wiring  
各モーターをDuet制御基板のモーター接続口に接続します。  

スイッチを使う場合の配線について  
https://docs.avalontech.jp/CNC/Electrical_Manual/LimitSwitch
スイッチなど入力関係は制御基板のIOピンに接続します。

# 4. MKAソフトの準備
1. [Releaseページ](https://github.com/nyarurato/MechKineticArtSoftware/releases)からソフトをダウンロードしてきます。
2. zipファイルを解凍し、中にあるMechKineticsArtSoftware.exeを実行します。起動に少し時間がかかります。
3. Home画面のステータス部に「接続済」と表示されていればOKです。  
![image](https://github.com/user-attachments/assets/0ab75537-a625-4a2f-875a-51eec4afd536)
4. 制御基板のIPアドレスがデフォルト（192.168.0.56）と異なる場合は、設定パネルのIPアドレスの項目を変更し、デフォルト設定として保存します。その上でソフトを再起動してください。  
![image](https://github.com/user-attachments/assets/f255181c-9463-41df-b272-e7279404a04a)
![image](https://github.com/user-attachments/assets/ced65887-1837-4af8-b749-b9b00af138ab)

# 5. MKA ソフトを使ったモーションの作成
## 5.1 動作確認
1. Controllerパネルにて各モーターの+、-を押してみて動作することを確認します。
![image](https://github.com/user-attachments/assets/b8677ab0-e395-450b-b723-5e6af5e28a12)
2. Animatorパネルにて各モーターに値を入れてみて動くことを確認します。
![image](https://github.com/user-attachments/assets/b5a3df13-e64a-4489-adc4-fe7348857e89)
## 5.2 モーション作成
Animatorパネルにてモーション作成を行います。
手順としては以下の通りです。
1. モーションとして動かしたい行き先へAnimatorパネル下の位置入力ボックスと移動ボタンを使い移動する
![image](https://github.com/user-attachments/assets/f4d88d36-31ae-42c3-bd38-57322c6bc6bb)
2. 位置が決まったらキーフレームをセットする
![image](https://github.com/user-attachments/assets/53c4f10c-3384-432a-875a-7c9c97a81e18)
なおキーフレームは以下の種類があります。

|キーフレーム|内容|
|---|---|
|線形移動|全てのモーターを同時に動かし、同じタイミングで移動終了するように移動する。移動速度は指定の移動速度を参照する|
|高速移動|指定の位置に最速で移動する。全てのモーターが同じタイミングで移動終了するとは限らない。開始位置への移動などに使う。|
|一時停止|指定された秒数停止する|
|モーション終了|終了|

3. 1.2.を繰り返し、移動して位置を決め登録するを希望の動きに沿って実施します。
4. 一通り登録を終えたら、キーフレームデータを保存しておきます。
![image](https://github.com/user-attachments/assets/16215fac-cfa3-4ee9-a96e-e7c1daeaaab4)
5. 送信先を指定し、モーションデータを制御基板へと送ります。
![image](https://github.com/user-attachments/assets/85a46afc-e5b4-43f1-adcf-cea3d4fc9d88)

6. 実際にモーションを実行してみて動きを確認します。  
![image](https://github.com/user-attachments/assets/db568cc7-bb8c-4b73-be33-c87eef59bf84)

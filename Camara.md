# Camera Module

RasPi の基盤にはカメラと接続する専用のI/Fが備わっており、RasPi専用カメラモジュール(別売)を接続することができます。

> このカメラ専用I/Fは、カメラモジュールと MIPI CSI-2 と呼ばれるバス規格で接続されており、
> カメラモジュールとの通信処理は GPU (VideoCore) が直接行っています。
>
> カメラ専用I/Fを使用せず、市販のUSBカメラも接続することができます。

専用カメラモジュールにはいくつか種類があり、
RasPi公式からリリースされているカメラモジュールは純正カメラモジュールと呼ばれています。
公式以外からリリースされている非純正のカメラモジュールも多数存在します。

純正カメラモジュールには第一世代(Rev1)と第二世代(Rev2)があり、2018年現在は第二世代品が latest となっています。

- 第一世代カメラモジュール
  - 2010/02 発売
  - Omnivision 5647 Camera Module
  - 15-pin MIPI Camera Serial Interface
  - Still Picture Resolution: 2592 x 1944 pixel, 503万画素
  - Video:
    - 1080p @ 30fps
    - 720p @ 60fps
    - 640x480p 60/90 Recording
  - Size: 25 x 24 x 9mm

- 第二世代カメラモジュール
  - 2016/04 発売
  - Sony IMX219PQ Camera Module
  - 15-pin MIPI Camera Serial Interface
  - Still Picture Resolution: ??? x ??? pixel, 808万画素
  - [Spec sheet](https://www.sony-semicon.co.jp/products_en/IS/sensor1/img/products/ProductBrief_IMX219PQ_20160425.pdf)

## CSI Cable

カメラモジュールとRaspiとの接続はCSI ケーブルで行います。
> Raspberry Pi Zero は専用のケーブルが必要です。

標準でついてくるCSIケーブルは短く取り回しが難しいため、必要に応じて[延長ケーブル](https://amzn.to/2zwNK38)を用意します。

HDMI ケーブルを使用して、最大5M程度まで距離を延長するエクステンダーも存在します
> https://www.amazon.co.jp/Raspberry-HDMI%E3%82%B1%E3%83%BC%E3%83%96%E3%83%AB-%E6%8B%A1%E5%BC%B5%E3%82%BB%E3%83%83%E3%83%88-Camera-Extension/dp/B00XTAJU0E/ref=sr_1_23?s=electronics&ie=UTF8&qid=1538002037&sr=1-23&keywords=Raspberry+Pi+%E3%82%AB%E3%83%A1%E3%83%A9

## 専用カメラモジュールの設定

カメラ専用I/Fに接続したカメラモジュールの設定方法について説明します。USBで接続するカメラについてはここでは説明しません。

GUI で設定する場合は `sudo raspi-config` コマンドを実行し以下の設定を行います。設定を変更した場合は再起動が必要です。

- `Interface Options` - `Camera` - `Would you like the camera interface to be enabled?` で `<Yes>` を選択します
- raspi-config コマンドを終わらせます。設定変更に伴い再起動するかどうか聞かれるため、`<Yes>` を選択し再起動を行います

CUI で設定する場合は `sudo raspi-config nonint do_camera 0` で専用カメラ有効 `sudo raspi-config nonint do_camera 1` で専用カメラ無効にできます。

```sh
$ sudo raspi-config nonint do_camera 0  #専用カメラ有効化
$ sudo raspi-config nonint do_camera 1  #専用カメラ無効化
```

専用カメラを有効にすると、起動時の設定(gpu_mem) の値が書き換わります。以下のコマンドで確認できます。

```sh
$ cat /boot/config.txt | grep gpu_mem

gpu_mem=128
```

起動時に専用カメラが利用可能かどうかは以下のコマンドで確認できます。supported=1 detected=1 ならカメラが利用可能です。

```sh
$ vcgencmd get_camera
supported=1 detected=1
```

### 専用カメラモジュールの操作

`raspistill` コマンドで静止画を取得できます。`raspivid` コマンドで動画を取得できます。
それ以外の利用方法については `--help` で確認してください。

```sh
$ raspistill -o cam.jpg
$ raspivid -t 5000 -o video.h264

$ raspistill --help
$ raspivid --help
```

`$ sudo bash -c "echo disable_camera_led=1 >> /boot/config.txt" で撮影中の赤色LEDを非点灯にする事が可能です。

エラー `mmal: No data received from sensor. Check all connections, including the Sunny one on the camera board` がでる場合は、
以下の対処を行ってください。

- コア動作周波数を 250MHz に設定し再起動する
  - `$sudo bash -c "echo core_freq=250 >> /boot/config.txt"
- 電流/電圧不足
  - 電源を交換してみる




## Link

- http://www.neko.ne.jp/~freewing/raspberry_pi/raspberry_pi_3_camera_setup/


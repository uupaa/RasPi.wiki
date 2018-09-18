## Raspberry Pi Models

source: https://en.wikipedia.org/wiki/Raspberry_Pi

- SoC は BCM2835 と BCM2837 の2種類を考慮すれば良い
  - CPU は BCM2835 が ARM1176JZF-S, BCM2837 が Cortex-A53
    - BCM2836 も一瞬存在したが既に在庫限りとなっている
    - ARMv8 は 64 bit CPU
  - GPU は VideoCore IV で各モデル共通
    - クロックアップしていない状態で 200MHz (Zero) から 400MHz (3 Model B+)
- CSI はRaspiカメラ接続専用のコネクタ
  - CSI が付いていないRaspi Zero(Rev 1.2)はUSBカメラのみ接続が可能

| Raspberry Pi Model  | Price   | SoC       | ARM | RAM    | WiFi | CSI | 待機電力  | 電源     |
|---------------------|---------|-----------|-----|--------|------|-----|-----------|----------|
| 1 Model A/A+        | $20-25  | BCM2835   | v6  | 256MB  |      | :o: | 200-330mA | 0.7-1.8A |
| 1 Model B/B+        | $35     | BCM2835   | v6  | 512MB  |      | :o: | 200-330mA | 0.7-1.8A |
| 2 Model B           | $35     | BCM2836   | v7  | 1024MB |      | :o: | 350mA     | 1.8A     |
| 2 Model B Rev 1.2+  | $35     | BCM2837   | v8  | 1024MB |      | :o: | 350mA     | 2.5A     |
| 3 Model B           | $35     | BCM2837   | v8  | 1024MB | :o:  | :o: | 400mA     | 2.5A     |
| 3 Model B+          | $35     | BCM2837B0 | v8  | 1024MB | :o:  | :o: | 460mA     | 2.5A     |
| Zero (Rev 1.2)      | $5      | BCM2835   | v6  | 512MB  | :o:  |     | 100-150mA | 1.2A     |
| Zero (Rev 1.3)      | $5      | BCM2835   | v6  | 512MB  | :o:  | :o: | 100-150mA | 1.2A     |
| Zero W/WH           | $10/14  | BCM2835   | v6  | 512MB  | :o:  | :o: | 100-150mA | 1.2A     |

## Video resolutions

| Video resolutions |
|-------------------|
| 640 x 350         |
| 640 x 480         |
| 800 x 600         |
| 1024 x 768        |
| 1280 x 720        |
| 1280 x 768        |
| 1280 x 800        |
| 1280 x 1024       |
| 1366 x 768        |
| 1400 x 1050       |
| 1600 x 1200       |
| 1680 x 1050       |
| 1920 x 1080       |
| 1920 x 1200       |

### SoC

BCM2835

## Raspberry Pi Compute Module

DDR2 SODIMM 規格のI/Oを持たせた組み込み用の特殊な Raspi です。

https://gigazine.net/news/20170117-raspberry-pi-compute-module-3/


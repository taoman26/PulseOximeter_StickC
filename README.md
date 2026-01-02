# PulseOximeter_StickC

M5StickCとMAX30100センサーを使用したパルスオキシメーター（脈拍・酸素飽和度測定）プロジェクトです。

## 概要

このプロジェクトは、MAX30100統合脈拍酸素濃度・心拍数センサーを使用して、以下の情報をリアルタイムで測定・表示します：
- **心拍数（HR）**: ビート毎分（bpm）
- **血液酸素飽和度（SpO2）**: パーセンテージ（%）

## 機能

- リアルタイムの脈拍検出
- 心拍数の計算
- 血液酸素飽和度（SpO2）の計算
- M5StickC液晶画面へのライブデータ表示
- ビート検出時のシリアル出力とLCD表示

## 必要な部品

- **M5StickC**
- **MAX30100センサー**
- **ジャンパーワイヤー**（I2C接続用）

## ピン接続

MAX30100とM5StickCのI2C接続：
- SDA → GPIO21
- SCL → GPIO22
- VCC → 3.3V
- GND → GND

## ライブラリ

このプロジェクトは以下のライブラリを使用しています：
- `Wire.h` - Arduino I2C通信
- `MAX30100_PulseOximeter.h` - MAX30100センサーライブラリ
- `M5StickC.h` - M5StickC用ライブラリ

## セットアップ

1. Arduino IDEで以下のライブラリをインストール：
   - M5StickC
   - MAX30100 PulseOximeter Library

2. コードをM5StickCにアップロード

3. シリアルモニター（115200 baud）でデバッグ情報を確認

## 使用方法

1. M5StickCの電源を入れる
2. セットアップが完了するとLCDに初期化メッセージが表示されます
3. MAX30100センサーに指を置く
4. 心拍数とSpO2がLCD画面にリアルタイムで表示されます

## 仕様

- **レポート間隔**: 1000ms（1秒）
- **IR LED電流**: デフォルト50mA
- **通信速度**: 115200 baud

## ライセンス

GNU General Public License v3.0

## 参照

- [Arduino-MAX30100 Library](https://github.com/oxullo/Arduino-MAX30100)
- [M5StickC Documentation](https://docs.m5stack.com/en/core/m5stickc)
- [MAX30100 Datasheet](https://datasheets.maximintegrated.com/en/ds/MAX30100.pdf)

## 注記

- センサーの初期化に失敗する場合は、I2C配線を確認してください
- 正確な測定のため、センサーと皮膚の接触を確保してください
- 心拍数が0の場合は無効な値です

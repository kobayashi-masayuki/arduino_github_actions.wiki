# workflow
- CI: `ci.yml`がPRオープンのたびに自動起動
- バージョンバンプアップ: `version-bump.yml`のワークフローを手動でディスパッチ。メジャーorマイナーのどちらをインクリメントするか選択する。ブランチ`release/vxx.yy`のPRが作成される。これは手動マージが必要
- リリース作成: `release.yml`がブランチ`release/vxx.yy`がクローズされるたびに自動起動

# arduino-cli

```
arduino-cli upload -p /dev/cu.usbserial-110 --fqbn esp32:esp32:esp32  ./release
```

Arduino CLIの upload コマンドは、ESP32用にビルドされた複数のバイナリ（ブートローダー、パーティションテーブル、アプリケーション本体）をまとめて書き込むよう内部で esptool.py write_flash を呼び出します。その際、
•firmware.bin（アプリ本体）
•firmware.bootloader.bin（ブートローダー）
•firmware.partitions.bin（パーティションテーブル）

など、同じベース名のファイル群を自動的に探して順番にフラッシュしようとします。
したがって、--input-file release/build/firmware.bin のみを指定すると、対応する release/build/firmware.bootloader.bin が見つからず、このエラーが発生します。

# esptool
メインアプリケーションにバイナリを焼く時。パーティションテーブルとブートローダーは別アドレス。
```
esptool.py --chip esp32 --port /dev/cu.usbserial-110 --baud 921600 write_flash 0x10000  release/build/release.ino.bin
esptool.py --chip esp32 write_flash \
  0x1000 release/build/firmware.bootloader.bin \
  0x8000 release/build/firmware.partitions.bin \
  0x10000 release/build/firmware.bin
```

# OTAについて
ArduinoOTA ライブラリは、ブートローダーやパーティションテーブルではなくアプリケーション領域（OTA 用に確保されたアプリケーションパーティション）にのみ新しいファームウェアを書き込む仕組みになっています。
•ブートローダーパーティションは OTA では更新されません。
ブートローダーはデバイス起動時に最初に実行されるコードで、OTA 更新の対象外です（ESP-IDF ドキュメントにも「OTA でパーティションテーブル／ブートローダーを更新する公式手段はない」と明記されています） ￼
•パーティションテーブル自体も OTA 更新の対象ではありません。
パーティションレイアウトを定義するこの領域を書き換えるとデバイスが起動しなくなるため、ArduinoOTA/Update ライブラリはここを触りません ￼
•**メインアプリケーション領域（OTA スロット）**に対してのみ更新を行います。
ArduinoOTA は内部で Update.begin(...) → Update.write(...) → Update.end() を呼び出し、現在のアプリケーションパーティション（factory または OTA スロット）に新しい ELF 形式のスケッチを書き込む仕組みです

# 今後のタスク
- スラック通知: "wf-lint.yml"ワークフローを呼び出します。

---
title: "Wio BG770AのユーザーアプリにLTE OTAを組み込む"
emoji: "📲"
type: "tech"
topics: ["soracom", "iot", "platformio", "nrf52", "ota"]
published: false
---

:::message
「[一般消費者が事業者の表示であることを判別することが困難である表示](https://www.caa.go.jp/policies/policy/representation/fair_labeling/guideline/assets/representation_cms216_230328_03.pdf)」の運用基準に基づく開示: この記事は記載の日付時点で[株式会社ソラコム](https://soracom.jp/)に所属する社員が執筆しました。個人の検証・学習の記録として執筆したものです（記事の内容は公式な製品仕様やサポート対象を示すものではありません）。
:::

:::message alert
この記事では仕組みを追いやすくするため、manifestの署名検証を無効にします。CRC16とSHA-256でデータの破損は検出できますが、ファームウェアの発行者は確認できません。署名なしの構成は、テスト用のSIMグループと端末でだけ使ってください。本番環境では使わないでください。

ライブラリはEd25519署名付きmanifestにも対応しています。署名については記事の後半で簡単に触れます。
:::

## はじめに

すでにLTE通信が動いているWio BG770Aのユーザーアプリへ、LTE経由でアプリケーションを更新する機能を追加します。既存のメインループやセンサー処理を置き換える必要はありません。LTE接続後の安全なタイミングで、OTAライブラリを呼び出します。

更新情報を表すmanifestはSORACOM Metadata、更新するアプリケーションのバイナリはSORACOM Harvest Filesに配置します。端末側では、今回作成した`WioOtaAgent`がmanifestの取得、ファームウェアのダウンロード、Bank 1への書き込み、検証、bootloaderへの引き渡しを担当します。

実装は[SeeedJP/wio_cellularのPR #64](https://github.com/SeeedJP/wio_cellular/pull/64)で公開しています。記事で参照するソースは、内容が変わらないようforkのコミットへ固定しています。

- [WioOtaAgentのソースとサンプル](https://github.com/takao2704/wio_cellular/tree/e8946f83867ccd951a61ee7cb7052b08cc74f1fe/extras/lte-ota)
- [テストコードと実機検証の記録](https://github.com/takao2704/wio_cellular/tree/3ba27170f6aea24827b5798a7fbef9f112bd8142/extras/lte-ota)
- [Wio BG770A HW v1.0のブートローダーをUSB DFUで更新する](/articles/wio-bg770a-v1-bootloader-update)

## OTAの仕組み

```mermaid
sequenceDiagram
    participant App as ユーザーアプリ
    participant Agent as WioOtaAgent
    participant Modem as BG770A / UFS
    participant SORACOM as SORACOM services
    participant Bank1 as nRF52840 Bank 1
    participant Bootloader as bootloader

    App->>Agent: Agent::check()
    Agent->>Modem: manifest取得を依頼
    Modem->>SORACOM: Metadata GET /v1/userdata
    SORACOM-->>Modem: manifest
    Modem-->>Agent: UFSからmanifestを読み出す
    Agent->>Agent: hardware・size・URLを検証
    Agent->>App: 更新判定コールバック
    App-->>Agent: Decisionを返す

    alt kApply
        Agent->>Modem: firmware.bin取得を依頼
        Modem->>SORACOM: Harvest Files GET firmware.bin
        SORACOM-->>Modem: Content-Length付きバイナリ
        Agent->>Bank1: Bank 1を消去
        Modem->>Modem: HTTP応答本体をUFSへ保存
        loop 512 bytesずつ
            Agent->>Modem: UFSから読み出す
            Modem-->>Agent: firmware chunk
            Agent->>Bank1: 書き込む
        end
        Agent->>Bank1: size・CRC16・SHA-256・vector tableを検証
        Agent->>Modem: モデムを停止
        Agent->>Bootloader: Bank 1を登録してMCUを再起動
        Bootloader->>Bank1: 更新アプリを読み出す
        Bootloader-->>App: Bank 0へ反映し、新アプリを起動
    else kNoUpdate / kReject / kDefer
        Agent-->>App: ダウンロードせず現在のアプリを継続
    end
```

更新時は次の順序で処理します。

1. ユーザーアプリがLTEとPDPコンテキストを準備し、`Agent::check()`を呼び出す
2. AgentがMetadataからmanifestを取得する
3. 対象ハードウェア、最大サイズ、HTTP URL、許可するホストとポートを確認する
4. ユーザーアプリの判定コールバックが、適用、更新なし、拒否、延期、検証のみのいずれかを返す
5. Harvest Filesから`firmware.bin`をBG770A内のUFSへ保存し、分割してnRF52840のBank 1へ書き込む
6. サイズ、CRC16、SHA-256、vector tableを検証する
7. 適用する場合はモデムを停止し、bootloader settingsへBank 1を登録してnRF52840を再起動する
8. dual-bank bootloaderがBank 1のアプリケーションをBank 0へ反映する

### BG770AのUFSを一時バッファにする

この実装のポイントの一つが、セルラーモジュール内のUFSを使うことです。HTTPステータスと`Content-Length`を確認してBank 1を消去した後、`QHTTPREADFILE`でHarvest Filesの応答本体をBG770AのUFSへ保存します。保存が完了すると、`QFREAD`で512 bytesずつ読み出してBank 1へ書き込みます。

この方法を採用した理由は、最大397,312 bytesの更新イメージ全体を、動作中のユーザーアプリと同時にnRF52840のRAMへ置けないためです。LTEから届くデータをそのまま内蔵フラッシュへ流す方式では、受信タイミングの揺らぎ、モデムの応答待ち、フラッシュ書き込みを同時に扱う必要もあります。

実装初期には、HTTPの応答をUART経由で直接受信する方法も試しました。`QHTTPREAD`で本文を一括出力した実機試験では、32 KiBまで受信した後に本文待ちがタイムアウトしました。

WioCellularがBG770AとのUART受信に使うリングバッファは64 bytesです。連続して届くHTTP本文を読みながらnRF52840の内蔵Flashへ書き込み、read-back確認まで行うと、その間はUARTからデータを取り出せません。リングバッファが満杯になるとRTS/CTSフロー制御でBG770A側の送信を待たせるため、ただちにデータが欠落するわけではありません。実機では、このバックプレッシャーとFlash処理が重なったことで連続本文の読み出しがタイムアウトした可能性が高いと判断しました。

直接TCPソケットを使う経路も検証しました。`QIOPEN`はコマンド直後の`OK`と、その後の完了通知`+QIOPEN: <connectID>,<err>`が分かれた非同期コマンドで、[仕様上の最大応答時間は150秒](https://quectel.com/content/uploads/2024/02/Quectel_BG95BG77BG600L_Series_TCPIP_Application_Note_V1.1-1-4.pdf)です。検証ではPDPコンテキストが有効でSORACOM Pingが成功している状態でも、この完了通知を受け取れませんでした。本文転送前の別問題であり、UART受信バッファと同じ原因とは断定できません。直接ストリーミングと直接ソケットの両方で安定した経路を作れなかったため、BG770A内蔵のHTTPクライアントとUFSを使う方式へ切り替えました。

BG770AはHTTPの応答本体を自身のUFSへ保存できるため、まずセルラーモジュール側でネットワーク受信を完了させ、その後は固定サイズのデータとしてnRF52840へ渡せます。外付けフラッシュを追加せず、基板にあるBG770Aのストレージを一時バッファとして利用できることも、この方式を選んだ理由です。

この構成なら、アプリケーション全体をnRF52840のRAMへ保持する必要がなく、LTEでの受信とBank 1への分割書き込みを分けられます。UFSへの保存やBank 1への転送に失敗した場合は更新イメージを破棄し、実行中のBank 0は変更しません。サイズ、CRC16、SHA-256、vector tableの検証に合格したイメージだけをbootloaderへ登録します。

### ユーザーアプリとライブラリの責任分担

| ユーザーアプリが担当すること | ライブラリが担当すること |
|---|---|
| LTE/PDPの起動と復旧 | Metadata／Harvest FilesへのHTTPリクエスト |
| OTAを確認する時期と再試行間隔 | UFSへの保存と分割転送 |
| バージョンやリリースの判定 | manifestの解析とホスト・サイズの制限 |
| バッテリー低下や処理中の延期判断 | Bank 1の消去・書き込みとイメージ検証 |
| 更新後の状態通知やPSMへの復帰 | bootloaderへの登録と再起動 |

Metadataにmanifestを設定しても、SORACOM側から端末が起動されるわけではありません。端末が`Agent::check()`を呼び出したときに更新を確認します。

## 事前準備

- Wio BG770A HW v1.0
- Wio BG770A向けdual-bank bootloaderとSoftDevice S140 7.3.0
- テスト用SIMグループに所属するSORACOM IoT SIM
- PlatformIO、またはArduino IDE／CLI
- SeeedJP nRF52 Arduino Core 1.5.1
- WioCellular 0.3.15
- ArduinoJson 7.0.4

この構成で扱えるアプリケーションの上限は397,312 bytesです。HW v1.1は今回の検証対象に含めていません。

### bootloaderを確認する

Wio BG770AのRESETボタンを素早く2回押してDFUモードへ入り、USBドライブ`BOOT`にある`INFO_UF2.TXT`を開きます。

- ModelがWio BG770Aである
- bootloaderが0.9.1系である
- SoftDeviceがS140 7.3.0である

条件を満たしていない場合は、先に別記事「[Wio BG770A HW v1.0のブートローダーをUSB DFUで更新する](/articles/wio-bg770a-v1-bootloader-update)」の手順を実施します。bootloaderとSoftDeviceの移行では既存アプリが消去されるため、完了後に最初のOTA対応アプリをUSBで書き込みます。

ボードパッケージをPCへインストールしただけでは、実機のbootloaderは更新されません。

## ライブラリを既存プロジェクトへ追加する

PR #64は記事作成時点では未マージです。ここでは再現性を保つため、forkの固定コミットを使います。

### PlatformIO

```bash
git clone https://github.com/takao2704/wio_cellular.git
cd wio_cellular
git checkout e8946f83867ccd951a61ee7cb7052b08cc74f1fe

your_project_dir="/path/to/your-project"
cp -R extras/lte-ota "$your_project_dir/lib/WioOtaAgent"
```

ライブラリ本体は`src/`、`scripts/`、`library.json`、`library.properties`、`LICENSE.txt`です。チュートリアルでは、サンプルや配布ツールも参照できるよう`extras/lte-ota`をまとめてコピーします。

既存プロジェクトの`platformio.ini`には、少なくとも次の設定を反映します。

```ini
board_upload.maximum_size = 397312
lib_archive = no
build_flags =
    -DBOARD_VERSION_1_0
    -DCFG_LOGGER=0
lib_deps =
    seeedjp/WioCellular@0.3.15
    bblanchon/ArduinoJson@7.0.4
```

署名なしで試すため、ここでは`-DWIO_OTA_SECURE`を追加しません。

PRに含まれる`CellularStatusOta`サンプルは署名必須が既定値です。サンプルを直接使う場合は、元の設定を変更せずに作業用コピーを作り、`-DWIO_OTA_SECURE`を外した検証用環境を用意してください。

### Arduino IDE

`extras/lte-ota`でArduino用ライブラリZIPを作成します。

```bash
python3 tools/package_arduino_library.py
```

Arduino IDEの「スケッチ」→「ライブラリをインクルード」→「.ZIP形式のライブラリをインストール」で、`dist/arduino/WioOtaAgent.zip`を選択します。

![Arduino IDEでWioOtaAgent.zipを選択してライブラリをインストールする画面](/images/wio-bg770a-lte-ota/arduino-install-zip.png)
*ファイル選択画面で`WioOtaAgent.zip`を選び、「開く」を押します。*

サンプルをコピーして使う場合は、`ota_sketch_config.h`の`WIO_OTA_ARDUINO_SECURE`を`0`にします。ボード設定は次のとおりです。

| Arduino IDEの項目 | 設定 |
|---|---|
| ボード | Wio BG770A |
| Board Version | 1.0 |
| SoftDevice | S140 7.3.0 |

## ユーザーアプリへOTA処理を組み込む

既存アプリへ追加するのは、ヘッダの読み込み、更新判定コールバック、進捗コールバック、`Agent::check()`の呼び出しです。

```cpp
#include <WioOtaAgent.h>

// 現在動作しているユーザーアプリのバージョンです。
// ビルドフラグでAPP_VERSIONを指定した場合は、その値を優先します。
#ifndef APP_VERSION
#define APP_VERSION 1
#endif

// manifestのバージョンが新しい場合だけ更新を適用します。
wio_ota_agent::Decision decideUpdate(
    const wio_ota_agent::Manifest& manifest) {
  return manifest.version > APP_VERSION
             ? wio_ota_agent::Decision::kApply
             : wio_ota_agent::Decision::kNoUpdate;
}

// ダウンロード中のログを16 KiBごとと完了時に出力します。
void reportProgress(size_t received, size_t total) {
  if ((received % (16 * 1024)) == 0 || received == total) {
    Serial.printf("[OTA] progress %u/%u\n",
                  static_cast<unsigned>(received),
                  static_cast<unsigned>(total));
  }
}

wio_ota_agent::Result checkOta() {
  wio_ota_agent::Config config;
  config.target_hardware = "wio-bg770a-v1.0";

  // manifestはSORACOM Metadataから取得します。
  config.manifest_host = "metadata.soracom.io";
  config.manifest_port = 80;
  config.manifest_path = "/v1/userdata";

  // ファームウェアの取得先をSORACOM Harvest Filesだけに制限します。
  config.allowed_firmware_host = "harvest-files.soracom.io";
  config.allowed_firmware_port = 80;

  // ユーザーアプリが接続済みのPDPコンテキストをOTAでも使います。
  config.pdp_context_id = WioNetwork.config.pdpContextId;

  // Agentは内部バッファと設定を保持するため、staticで生成します。
  static wio_ota_agent::Agent agent{WioCellular, config, &Serial};
  return agent.check(decideUpdate, reportProgress);
}
```

`WioCellular.powerOn()`が成功し、`WioNetwork.waitUntilCommunicationAvailable()`で通信可能になった後に呼び出します。

```cpp
const auto result = checkOta();
Serial.printf("[OTA] result=%s\n",
              wio_ota_agent::resultString(result));
```

`APP_VERSION`は、このサンプルで更新の有無を決めるための値です。ライブラリの必須項目ではありません。現在の数値バージョンを設定ファイルや不揮発メモリから取得する実装にもできます。署名付きformat 2では、manifestのリリースIDも判定に利用できます。

`allowed_firmware_host`は、manifestに誤ったURLが設定された場合でも、許可していないホストからダウンロードしないための制限です。署名なしの場合でも有効です。ただし、manifestを発行した人を確認する機能ではありません。

`Agent`は大きなmanifestバッファを持ち、生成時に設定をコピーします。このため、ローカル変数ではなく`static`で保持します。`check()`は同期・非再入APIです。同じモデムを別の処理から同時に操作せず、時間制約のある処理を先に止めてから呼び出してください。

`kApply`を選ぶと、検証後にnRF52840を再起動するため、通常は`checkOta()`から戻りません。

### 更新判定コールバック

| 戻り値 | 動作 |
|---|---|
| `kNoUpdate` | ダウンロードせず、現在のアプリを継続する |
| `kReject` | アプリ側の条件で拒否する |
| `kDefer` | 更新を延期し、現在のアプリを継続する |
| `kDownloadAndVerify` | Bank 1へ保存・検証するが、更新は適用しない |
| `kApply` | 保存・検証後にbootloaderへ登録して再起動する |

例えば、バッテリー電圧が低い場合やセンサー処理を中断できない場合は`kDefer`を返します。更新する時期と条件は、ユーザーアプリが決めます。

## 初回用と更新用のアプリをビルドする

### PlatformIO

PRのサンプルでは、同じ`.ino`を`initial`と`update`の2つの環境でビルドします。署名なしで試す場合は、共通の`build_flags`から`-DWIO_OTA_SECURE`を外した検証用コピーを使います。

```ini
[env:initial]
build_flags =
    ${env.build_flags}
    -DAPP_VERSION=1

[env:update]
build_flags =
    ${env.build_flags}
    -DAPP_VERSION=2
```

```bash
pio run -d examples/CellularStatusOta -e initial
pio run -d examples/CellularStatusOta -e update
```

2026年9月1日に署名なしの設定で両方をビルドし、Flash 138,740 bytes、RAM 21,200 bytesで成功しました。397,312 bytesの上限内です。この時点で確認できるのはビルドと成果物の生成までで、署名なし構成の実機E2Eではありません。

最初のOTA対応アプリだけはUSBで書き込みます。

```bash
wio_port="/dev/cu.usbmodemXXXX"
pio run -d examples/CellularStatusOta -e initial \
  -t upload --upload-port "$wio_port"
```

`update`環境はUSBで書き込まず、生成された`firmware.zip`を配布ファイルの入力にします。

### Arduino IDE

Arduino IDEでは、インストールしたWioOtaAgentライブラリの「ファイル」→「スケッチ例」→「WioOtaAgent」→「CellularStatusOta」を開き、編集できる場所へ保存します。ボードはWio BG770A、Board Versionは1.0、SoftDeviceはS140 7.3.0を選びます。

署名なしで試すため、`ota_sketch_config.h`を次のように設定します。

```cpp
#define APP_VERSION 1
#define WIO_OTA_ARDUINO_SECURE 0
```

まず`APP_VERSION`を`1`にして「検証・コンパイル」を実行し、最初のOTA対応アプリをUSBで書き込みます。実機がDFUモードへ入らない場合は、RESETボタンを素早く2回押してからポートを選び直します。ここで「ブートローダを書き込む」は実行しません。

次に`APP_VERSION`だけを`2`へ変更し、再び「検証・コンパイル」を実行します。更新用アプリはUSBへ書き込まず、「スケッチ」→「コンパイル済みのバイナリをエクスポート」を選びます。

![Arduino IDEで更新用のAPP_VERSIONと署名なし設定を指定した画面](/images/wio-bg770a-lte-ota/arduino-build-config.png)
*Arduino IDEで`ota_sketch_config.h`を開いた画面。更新用ビルドでは`APP_VERSION`を`2`に変更します。画面上部でWio BG770Aが選択されていることも確認します。*

```text
<スケッチの保存先>/build/SeeedJP.nrf52.wio_bg770a/CellularStatusOta.ino.zip
```

この`CellularStatusOta.ino.zip`が、更新配信用のapplication-only DFU ZIPです。後続の`firmware_manifest.py`へ渡します。

## 署名なしmanifestとfirmware.binを生成する

`extras/lte-ota`で次のコマンドを実行します。ここではPlatformIOの成果物を使います。Arduino IDEでビルドした場合は、先頭の入力パスを、エクスポートした`CellularStatusOta.ino.zip`のパスへ置き換えます。

```bash
python3 tools/firmware_manifest.py \
  examples/CellularStatusOta/.pio/build/update/firmware.zip \
  --version 2 \
  --url http://harvest-files.soracom.io/wio-bg770a/ota-tutorial/v2/firmware.bin \
  --output dist/ota-tutorial/v2/manifest.json \
  --firmware-output dist/ota-tutorial/v2/firmware.bin
```

`--signing-key`、`--key-id`、`--release-id`、`--rollout`を指定しなければ、format 1の署名なしmanifestが生成されます。

```json
{
  "format": 1,
  "hardware": "wio-bg770a-v1.0",
  "version": 2,
  "url": "http://harvest-files.soracom.io/wio-bg770a/ota-tutorial/v2/firmware.bin",
  "size": 138740,
  "crc16": "<generated CRC16>",
  "sha256": "<generated SHA-256>"
}
```

`size`、`crc16`、`sha256`はツールが入力バイナリから計算します。上の値を手作業でmanifestへ転記するのではなく、生成されたファイルをそのまま使います。`--version`はバイナリから自動取得されないため、更新用アプリをビルドしたときの値と合わせてください。

入力に使えるのは、application raw binaryまたはapplication-only DFU ZIPです。HEX、ELF、SoftDeviceやbootloaderを含むDFU ZIPは拒否されます。アプリケーション専用のOTA経路へ、基盤全体の更新パッケージを誤って配布しないためです。

## SORACOMを設定する

MetadataとHarvest FilesはSIMグループに対して設定します。テスト専用のSIMグループを用意してください。

### Metadata

1. SORACOMユーザーコンソールの「SIM 管理」で対象SIMを確認する
2. 「グループ」列に表示されたグループを開く
3. 「SORACOM Air for セルラー設定」で「メタデータサービス」を有効にする
4. 「読み取り専用」を有効にする
5. 「ユーザーデータ」に`manifest.json`を貼り付け、JSONとして保存する
6. 「許可するオリジン」は空欄にする

![メタデータサービスを有効にし、読み取り専用を選択した画面](/images/wio-bg770a-lte-ota/soracom-air-metadata.png)

アプリは`GET /v1/userdata`だけを使うため、読み取り専用のままで動作します。

公式ドキュメント:

https://users.soracom.io/ja-jp/docs/air/use-metadata/

### PSM

同じ「SORACOM Air for セルラー設定」で「PSMタイマー設定」を無効にします。このチュートリアルでは起動直後にOTAを確認するため、検証中にBG770AがPSMへ移行しない設定にします。

![PSMタイマーを無効にしたSORACOM Air for セルラー設定画面](/images/wio-bg770a-lte-ota/soracom-air-psm.png)

製品でPSMを使う場合は、OTA確認前にLTE/PDP通信が可能な状態へ戻し、処理後に通常の省電力運用へ復帰させます。

### Harvest Files

1. 同じグループで「SORACOM Harvest Files 設定」を開く
2. サービスを有効にして保存する
3. デフォルトパスは空欄にする
4. `dist/ota-tutorial/v2/firmware.bin`を`/wio-bg770a/ota-tutorial/v2/firmware.bin`へアップロードする
5. Metadataを新しいmanifestへ切り替える前に、ファイルのサイズと内容を確認する

![SORACOM Harvest Filesを有効にした画面](/images/wio-bg770a-lte-ota/harvest-files.png)

:::message alert
SORACOM Harvest Filesからファイルを読み出すと料金が発生します。セルラー通信の料金も含め、最新の料金は公式ページで確認してください。また、HTTPセッションは途中で切断されることがあります。
:::

https://users.soracom.io/ja-jp/docs/harvest/enable-files/

https://users.soracom.io/ja-jp/docs/harvest/files-download/

https://users.soracom.io/ja-jp/docs/harvest/feature-of-files/

同じパスへアップロードするとファイルは上書きされます。リリースごとに新しいパスを作り、バイナリをアップロードして確認してからMetadataを新しいmanifestへ切り替えます。

## OTAを実行して確認する

1. 最初はversion 1のmanifestをMetadataへ設定するか、初回起動の確認が終わるまでメタデータサービスを無効にしておく
2. USBで`initial`アプリを書き込み、起動とLTE接続を確認する
3. version 2の`firmware.bin`をHarvest Filesへアップロードし、ファイルを確認する
4. Metadataのユーザーデータをversion 2のmanifestへ差し替える
5. Wio BG770A全体の電源を入れ直す
6. 115200 bpsのシリアルログを確認する

PRのサンプルは起動時に1回だけ更新を確認します。RESETボタンではnRF52840だけがリセットされ、BG770Aの状態が残る場合があるため、再現試験ではUSB電源を一度抜いて基板全体の電源を入れ直します。

署名なし構成で期待するログの形です。これは実機から取得した逐語ログではなく、確認する項目を示した例です。

```text
[HTTP] manifest status=200 length=<manifest bytes>
[OTA] downloading version=2 size=<firmware bytes>
[HTTP] firmware status=200 length=<firmware bytes>
[OTA] progress <firmware bytes>/<firmware bytes>
[OTA] image verified
[OTA] activated; rebooting
```

再起動後は、version 2で起動し、同じmanifestを更新なしと判断することを確認します。

```text
cellular-status + OTA, app-version=2
[OTA] application reports no update
[OTA] result=no update
```

この記事の手順では、署名なしの`initial`／`update`ビルドとformat 1の成果物生成までを確認しました。

PR #64の実機E2Eでは署名付きmanifestを使い、ダウンロード、イメージ検証、bootloaderへの登録、再起動、新しいアプリの起動、更新なし判定をWio BG770A HW v1.0で確認しています。通信、Bank 1への書き込み、bootloaderへの引き渡しは、署名の有無にかかわらず共通する経路です。詳細なログや障害試験は[検証用スナップショット](https://github.com/takao2704/wio_cellular/tree/3ba27170f6aea24827b5798a7fbef9f112bd8142/extras/lte-ota)に残しています。

## 実際の製品アプリで決めること

ライブラリには更新スケジューラを含めていません。ユーザーアプリ側で、例えば次のように決めます。

- 起動時に1回だけ確認する
- 常時稼働中は24時間ごとに確認する
- RTCやネットワーク時刻と、永続化した最終確認日を使って毎日決まった時間に確認する
- `kFailed`や`kDeferred`の場合だけ、通常より短い間隔で再試行する
- `check()`の前に、止められないセンサー処理やアクチュエーター操作がないか確認する
- 更新しなかった場合は、PSMやモデムを通常の状態へ戻す

最小限の呼び出し部分は次の形になります。

```cpp
if (otaCheckIsDue() && applicationCanPause()) {
  const auto result = checkOta();
  scheduleNextCheck(result);
}
```

`otaCheckIsDue()`と`scheduleNextCheck()`はユーザーアプリ側で実装します。ライブラリが毎日決まった時刻を管理するわけではありません。

HTTPやUFSのタイムアウト後にLTE接続を復旧できない場合は、モデム、LTE、PDPコンテキストを起動し直します。WioのRESETだけではBG770Aがリセットされないため、それでも戻らない場合は基板全体の電源を入れ直してください。

## 署名付きmanifestにも対応している

`WioOtaAgent`は、format 2のEd25519署名、key IDの確認、アンチロールバック、リリース単位の段階配信にも対応しています。

PlatformIOでは`-DWIO_OTA_SECURE`、公開鍵ヘッダ、署名付きmanifestを使います。秘密鍵は端末にもHarvest Filesにも置きません。手順は[PR #64のREADME](https://github.com/takao2704/wio_cellular/blob/e8946f83867ccd951a61ee7cb7052b08cc74f1fe/extras/lte-ota/README.md)を参照してください。

署名検証はmanifestと配布物の真正性を確認しますが、HTTP通信を暗号化しません。また、bootloaderのsecure bootではありません。

## 制約とトラブルシュート

### `image too large`

アプリケーションを397,312 bytes以下にします。`board_upload.maximum_size = 397312`も確認してください。

### `firmware host rejected`

manifestのURLが、`allowed_firmware_host`と許可ポートに一致していません。

### HTTPまたはUFSのタイムアウト

不完全なイメージは適用されません。再試行前にモデム、LTE、PDPコンテキストを起動し直します。RESETだけで復旧しない場合は、基板全体の電源を入れ直してください。

### ダウンロードの中断

途中再開には対応していません。次回は先頭からダウンロードします。

### 新しいアプリが起動しない

新しいアプリの正常起動を確認して自動ロールバックする機能はありません。USB DFUやBLE DFUなど、あらかじめ決めた保守経路で復旧します。

通信はHTTPと固定`Content-Length`が前提です。HTTPS、chunked transfer、途中再開には対応していません。署名なしの構成では、配布物の発行者も確認できません。

## まとめ

既存アプリへ追加するのは、`WioOtaAgent`の導入、manifest取得先とファームウェアの許可ホスト、更新判定コールバック、安全なタイミングでの`Agent::check()`呼び出しです。

Metadataには小さなmanifest、Harvest Filesには更新するアプリケーション本体を置きます。ダウンロード、検証、Bank 1への書き込み、bootloaderへの引き渡しはライブラリが担当し、確認時期や適用条件はユーザーアプリが決めます。本番で使う場合は署名付きmanifestを利用してください。

---
title: "ソラカメPro の ズームを使ってみた"
emoji: "🔎"
type: "tech"
topics: ["SORACOM", "ソラカメ", "Python", "macOS"]
published: true
---

:::message
「[一般消費者が事業者の表示であることを判別することが困難である表示](https://www.caa.go.jp/policies/policy/representation/fair_labeling/guideline/assets/representation_cms216_230328_03.pdf)」の運用基準に基づく開示: この記事は記載の日付時点で[株式会社ソラコム](https://soracom.jp/)に所属する社員が執筆しました。個人の検証・学習の記録として執筆したものです（記事の内容は公式な製品仕様やサポート対象を示すものではありません）。
:::

## はじめに

この記事は [SORACOM Advent Calendar 2026](https://qiita.com/advent-calendar/2026/soracom) **シリーズ2の19日目** の記事です。

:::details 本当はシリーズ1の19日目に書くはずだったのですが……（経緯に興味がある方はこちら）
今日のソラコム社内Slack、`#_takao` より。

![シリーズ1の19日目が埋まり、シリーズ2の19日目に「用地確保」をしたtaka○。「これはみんな取らないでくださいね！フリじゃないよ！！」](/images/soracam-pro-zoom/advent-calendar-chat.png)
*実際のやり取りをもとに、名前や発言の一部を変えて生成AIで再現しました。*
:::

ソラカメProが発売されました。

ソラカメProにはズームの機能がついているという噂なので、早速やってみました。

## 準備

まずは箱を開けます。

[ソラカメPro 開封の儀！！](https://blog.soracom.com/ja-jp/2026/12/14/soracam-pro-open/)を見ながら、同梱の専用SIMを挿し、カメラを取り付けてから、最後に電源を入れます。2〜3分待ってランプが黄色から青色の点灯に変わったら、ソラカメビューワーで録画が再生できることを確認します。

https://blog.soracom.com/ja-jp/2026/12/14/soracam-pro-open/

次に、ターミナルを開きます。

### 1. Pythonスクリプトを用意する

今回書いたスクリプトをGitHubで公開しました。中身はあとで説明します。

https://github.com/takao2704/soracam-pro-virtual-camera

今回はMac（macOS 13以降）で試します。GitとPython 3.11以降を用意してください。私が使ったのはPython 3.12.4です。

ターミナルで次の4行を順に実行します。最初の2行でプログラムをダウンロードしてそのフォルダに移動し、残りの2行でこのプログラム専用のPython環境（`.venv`）を作って必要なライブラリを入れます。

```sh
git clone https://github.com/takao2704/soracam-pro-virtual-camera.git
cd soracam-pro-virtual-camera
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

### 2. OBS Studioと仮想カメラを設定する

Macのアプリから、Pythonが送る映像をカメラとして選べるようにします。ここで使うのがOBS Studioに付属する「仮想カメラ」です。

[pyvirtualcam 0.14以降の対応条件](https://github.com/letmaik/pyvirtualcam#macos-obs)に合わせて、OBS Studio 30以降を使います。

[OBS公式サイト](https://obsproject.com/download)からMac用のインストーラをダウンロードして、OBS Studioをインストールします。

https://obsproject.com/download

1. OBSを起動して「仮想カメラ開始」をクリックします。
2. カメラ機能拡張の許可を求められたら、システム設定でOBSを許可します。macOS 15以降では「一般」→「ログイン項目と機能拡張」→「カメラ機能拡張」にあります。再起動の案内が出たら従ってください。
3. 仮想カメラが起動したら「仮想カメラ停止」をクリックし、OBSを終了します。

起動したばかりですが、もう終了です。ここからはPythonが仮想カメラに映像を送ります。

### 3. SORACOM APIを使えるようにする

今回はクラウドに常時録画しているソラカメProを使います。ソラカメビューワーで録画のタイムラインが現在時刻の近くまで伸びていることを確認し、カメラの表示名を控えてください。

次に、PythonからSORACOM APIを使って録画を取り出せるようにします。初めての方はSORACOMでこのプログラム用のユーザー（SAMユーザー）を作り、Macにその認証キーを登録します。

すでにSORACOM CLIに認証キーを登録していて、カメラの一覧取得と録画の再生ができる方は、手順4「Zoomをインストールする」に進んでください。

#### SAMユーザーを作成する

1. [SORACOMユーザーコンソール](https://console.soracom.io/)の右上でユーザー名をクリックし、「セキュリティ」を開きます。
2. 「SAMユーザー作成」で名前（例：`soracam-demo`）を入力し、「作成」をクリックします。
3. 作成したユーザーの「権限設定」で「直接指定」を選び、次の権限を設定して保存します。デバイスの一覧取得とクラウド録画の再生に使います。

```json
{
  "statements": [
    {
      "effect": "allow",
      "api": [
        "SoraCamV2:listSoraCamDevicesV2",
        "SoraCamV2:getSoraCamProDeviceRecordingStreamV2"
      ]
    }
  ]
}
```

4. 「認証設定」タブの「認証キーを生成」をクリックします。表示された認証キーIDと認証キーシークレットは、次の手順で使います。シークレットはあとから再表示できないので、安全な場所に保管してください。

各画面の操作は[SAMユーザーの作成と認証キーの生成](https://users.soracom.io/ja-jp/docs/sam/create-sam-user/)と[権限の設定](https://users.soracom.io/ja-jp/docs/sam/set-permissions/)を参照してください。

#### Macに認証キーを登録する

ターミナルからSORACOMを利用するためのツールがSORACOM CLIです。今回は認証キーの登録に使います。

Homebrewを使っている方は次の2行を実行します。すでにSORACOM CLIが入っていれば2行目だけで大丈夫です。[Homebrewを使わないインストール方法](https://users.soracom.io/ja-jp/tools/cli/getting-started/)もあります。

```sh
brew install soracom-cli
soracom configure --profile soracam-demo
```

1. カバレッジは `2. Japan` を選びます。
2. 認証方式は `1. AuthKeyId と AuthKey を入力する` を選びます。
3. `authKeyId:` に認証キーID、`authKey:` に認証キーシークレットを入力します。シークレットは入力中も画面に表示されません。

これでMacに `soracam-demo` という名前で設定を保存できました。この設定を「プロファイル」と呼びます。プロファイル名はSAMユーザー名とは別に決められます。認証キーや再生URLはコードや記事に貼らないでください。

### 4. Zoomをインストールする

[Zoom Workplace for Mac](https://zoom.us/download)をダウンロードし、[インストール手順](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0062643)に沿ってインストールします。

もう入っている方はそのまま次へ。起動はもうちょっとお待ちください。

### 5. 仮想カメラに映像を送る

:::message alert
[クラウド録画のエクスポート可能時間](https://users.soracom.io/ja-jp/docs/soracom-cloud-camera-services/pro-overview/)は標準でカメラ1台あたり月72時間です。上限の引き上げには追加費用がかかります。

今回はクラウド録画の最新部分を順に再生します。APIの仕様ではこれを[ライブ再生](https://users.soracom.io/ja-jp/tools/api/reference/#/SoraCamV2/getSoraCamProDeviceRecordingStreamV2)と呼びます。

下の例で仮想カメラに映像を送るのは2分間（`--seconds 120`）です。2分で止めても、再生URLの発行に成功するたびにエクスポート可能時間を5分ぶん消費します。
:::

手順1で移動した `soracam-pro-virtual-camera` フォルダで実行します。例の `soracam-demo` はプロファイル名、`デモ用カメラ` はビューワーに表示されているカメラ名に置き換えてください。

```sh
.venv/bin/python scripts/recording-camera.py \
  --profile soracam-demo \
  --camera 'デモ用カメラ' \
  --seconds 120
```

ターミナルに `virtual camera open` と表示され、`Frames` の数字が増えていけば、仮想カメラに映像が届いています。

```text
Recording playlist ready
Recording 1280x720, virtual camera open
Frames: 100, recording age: 5.61s
Frames: 200, recording age: 5.41s
Frames: 300, recording age: 5.12s
```

## いざ、ズーム

青い「Zoom」のアイコンをクリックして、Zoom Workplaceを起動します。

![Macのアプリ一覧にある青いZoomのアイコン](/images/soracam-pro-zoom/zoom-launch.png)

今回はZoomの設定画面にあるプレビューで試します。「設定」から「ビデオとエフェクト」を開き、今使っているカメラの名前を控えてから「OBS Virtual Camera」を選びます。

おお、ソラカメProで撮っている部屋が映りました。

![Zoomの設定ウィンドウ全体。ビデオとエフェクトでOBS Virtual Cameraを選び、ソラカメProの映像を表示したところ](/images/soracam-pro-zoom/local-window-1x.png)

せっかくなので「ビデオとエフェクト」の「背景」で、登録してあった画像を選んでみました。

![Zoomの背景設定で、ソラカメProに映った人物の後ろを青緑の画像に差し替えたところ](/images/soracam-pro-zoom/local-window-background.png)

グリーンバックなしでも、ちゃんと部屋が消えました。私だけ残りました。

背景を「なし」に戻して、と。

**ズームできましたね。**

……
……
……
……
……
……
……
……
……
……

ちょっとちょっと。

**Web会議のZoomかい！**

## 光学ズームを試す

光学ズームはソラカメビューワーの[スマホアプリ](https://users.soracom.io/ja-jp/docs/soracom-cloud-camera-services/sora-cam-viewer-mobile-app-live/)でも[Webアプリ](https://users.soracom.io/ja-jp/docs/soracom-cloud-camera-services/pro-settings-device/)でも操作できます。APIでも倍率を変えられるので、今回はPythonで倍率を選べるボタンを作りました。

:::message alert
ボタンを押すとカメラのレンズが動き、クラウド録画やほかの人が見ているライブ映像にも反映されます。デモ用カメラで元の倍率を控えてから試してください。
:::

手順3のプロファイルに対応するSAMユーザーの「権限設定」→「直接指定」を開きます。今の設定に、倍率を読み取る権限と変更する権限を追加して保存します。下の例で追加したのは末尾の2つです。既存の設定を使う方はほかの権限を残してください。

```text
"api": [
  "SoraCamV2:listSoraCamDevicesV2",
  "SoraCamV2:getSoraCamProDeviceRecordingStreamV2",
  "SoraCamV2:getSoraCamProDeviceSettingsDeviceV2",
  "SoraCamV2:updateSoraCamProDeviceSettingsDeviceV2"
]
```

最後の権限があると倍率以外の設定も変更できます。映像を見るだけのユーザーには追加しないでください。[ソラカメ Pro のSAMパーミッション](https://users.soracom.io/ja-jp/docs/soracom-cloud-camera-services/pro-sam-permission/)

Zoomの設定画面は開いたままにしておきます。

もう1つターミナルを開きます。手順1で `git clone` を実行した場所にいる場合は、次のコマンドを上から順に実行します。すでに `soracam-pro-virtual-camera` フォルダにいる場合は `cd` の行を飛ばしてください。`--profile` と `--camera` には手順5と同じ名前を指定します。

```sh
cd soracam-pro-virtual-camera
.venv/bin/python scripts/optical-zoom.py \
  --profile soracam-demo \
  --camera 'デモ用カメラ'
```

画面に「1倍」から「4倍」までのボタンが並びます。

![Pythonの光学ズーム操作画面。デモ用カメラの現在の倍率は1倍。1倍から4倍のボタンと「元の倍率に戻す」ボタンが並ぶ](/images/soracam-pro-zoom/local-python-panel.png)

ウィンドウの表示にはTkinterを使っています。起動しないときは `.venv/bin/python -m tkinter` で確認用のウィンドウが開くか試してください。

最初のターミナルで `Frames` の数字が止まっていたら、手順5のコマンドでもう一度再生します。

まずは「1倍」をポチッ。プレビューには私の肩から上と、後ろの部屋が映っています。

1倍の映像でピントが合うのを待ってから、「4倍」を押してみてください。Pythonの画面に「現在 4 倍」と出てから、少し待つと……。

![Zoomの設定ウィンドウ全体。光学ズームを4倍にするとプレビューいっぱいに眼鏡が映った](/images/soracam-pro-zoom/local-window-4x.png)

近い。眼鏡だけで画面が埋まりそうです。

よく見ると、少し白っぽくぼやけています。もともと薄暗い場所で撮っていたうえに、4倍にズームしたことでレンズを通る光の量も減ったのだと思います。

[ソラカメProのデバイス設定項目](https://users.soracom.io/ja-jp/docs/soracom-cloud-camera-services/pro-settings-device/#ソラカメproデバイス設定項目)によると、オートフォーカスは画面の中央でピントを合わせるそうです。ガラスや金属など、光を強く反射するものは中央を避けるのがおすすめだとか。

……眼鏡、ど真ん中ですね。

今度こそ、Zoomでズームです。

1倍から4倍に切り替える間も、録画は再生したまま。Zoomではずっと仮想カメラの「OBS Virtual Camera」を選んでいました。

試し終わったら、次の順で元に戻します。

1. 「元の倍率に戻す」を押し、ソラカメビューワーで倍率を確認します。操作画面を閉じるときにもスクリプトが元の倍率に戻そうとしますが、通信が切れて戻らなかった場合はビューワーで戻してください。
2. Zoomで、最初に控えたカメラを選び直します。
3. 最初のターミナルで映像の出力が続いていれば、`Ctrl+C` で止めます。

## Pythonでの実装

ここからはPythonのコードを追いながら、光学ズームを操作する仕組みと、クラウド録画の映像を仮想カメラに送る仕組みを解説します。

ソラカメProのAPIを使って録画を取得し、動画を処理するプログラムを書くときの参考になればうれしいです。

![ソラカメProのクラウド録画をMacの仮想カメラからZoomに渡す経路と、Pythonで倍率を操作する経路](/images/soracam-pro-zoom/architecture-sis.png)

ターミナルを2つ開いたのは、倍率の変更と録画の再生を別々に動かすためです。図の下半分を左から順に見てみます。

| 図の項目 | 担当 | 何をする？ |
|---|---|---|
| 光学ズーム | `optical-zoom.py` | ボタンで選んだ倍率をSORACOM APIでカメラに設定します。 |
| クラウド録画の再生 | `recording-camera.py` | 最新の動画を取得し、画像を1枚ずつ取り出します。 |
| 仮想カメラ | `recording-camera.py` | 取得した映像をOBS Virtual Cameraに送ります。 |
| Zoom | Zoomアプリ | 仮想カメラの映像を設定画面に表示します。 |

「4倍」を押すと、オレンジの矢印に沿ってカメラに指示が届きます。4倍で撮った映像はいったんクラウドに録画されてから、青い矢印に沿ってZoomに届きます。

:::details 2つのスクリプトはどうやって同じカメラを見つけるの？

どちらも `scripts/camera_api.py` を使います。たとえば `--profile soracam-demo` を指定すると、`~/.soracom/soracam-demo.json` から `authKeyId` と `authKey` を読み取ります。

日本カバレッジの `api.soracom.io` に接続し、`auth` API（`POST /v1/auth`）でAPIキーとトークンを取得します。続いて `listSoraCamDevicesV2` でカメラの一覧を取得し、表示名が `--camera` と一致する1台を選びます。別のカメラを映したり操作したりしないように、同じ名前が複数あれば処理を中止します。

:::

### 光学ズームの制御

`scripts/optical-zoom.py` は起動時に [getSoraCamProDeviceSettingsDeviceV2](https://users.soracom.io/ja-jp/tools/api/reference/#/SoraCamV2/getSoraCamProDeviceSettingsDeviceV2) で元の倍率を読み取ります。「元の倍率に戻す」ボタンで使うのがこの値です。

「4倍」を押すと、[updateSoraCamProDeviceSettingsDeviceV2](https://users.soracom.io/ja-jp/tools/api/reference/#/SoraCamV2/updateSoraCamProDeviceSettingsDeviceV2) で `zoom` だけを変更します。1倍なら `100`、4倍なら `400` です。

```http
PATCH /v1/sora_cam_2/sora_cam_pro/devices/{device_id}/settings/device
Content-Type: application/json

{"zoom": 400}
```

成功すると `204 No Content` が返ってきます。変更後の倍率を確認するため、もう一度設定を読み取ります。`zoom` が `400` になっていたら、ボタンの上に「現在 4 倍」と表示します。

Pythonの画面に出る「現在 4 倍」はAPIで読み取った設定値です。一方、Macのプレビューに映るのは少し前にクラウドに録画された映像です。

## ソラカメProの映像を仮想カメラに送る

ここからは、もう一方のスクリプト [`recording-camera.py`](https://github.com/takao2704/soracam-pro-virtual-camera/blob/main/scripts/recording-camera.py) の出番です。

### HLSとは

今回、ソラカメProのクラウド録画は **HLS（HTTP Live Streaming）** という方式で配信されていました。HLSでは配信側が動画を短く区切り、再生する側が順番にダウンロードしてつなげます。

この短い動画の一つひとつを「セグメント」と呼びます。長さは配信側で決まり、今回の録画では**1本あたり約2秒**でした。

どの動画をどの順番で再生するかは「プレイリスト」を見れば分かります。音楽のプレイリストに曲が並ぶように、ここには短い動画のURLと再生時間が並びます。

### HLSの映像をOBSの仮想カメラに送るには

ソラカメProの録画再生APIから受け取るのはプレイリストのURL。ところが、仮想カメラに映像を送る [pyvirtualcamの `send()`](https://letmaik.github.io/pyvirtualcam/#pyvirtualcam.Camera.send) が受け取るのは画像1枚です。そこでPythonでURLをたどって動画を取得し、画像を1枚ずつ取り出して送ります。

最初に取得するのはズームの途中を撮った `041.ts` です。次の図では2本目の `042.ts` を追います。ここに4倍で撮った最初の2秒分が入っています。

①〜④で `042.ts` を取得し、⑤で画像に戻し、⑥で仮想カメラに送ります。デバイスID、URL、ファイル名、時刻は説明用の例です。

![録画再生APIのJSONからmaster.m3u8、index.m3u8をたどり、最新の042.tsを取得。PyAVで約40フレームに分け、pyvirtualcam経由でZoomに送る流れ](/images/soracam-pro-zoom/hls-steps.png)

### ① APIから再生URLを取得する

[getSoraCamProDeviceRecordingStreamV2](https://users.soracom.io/ja-jp/tools/api/reference/#/SoraCamV2/getSoraCamProDeviceRecordingStreamV2) を呼ぶと、こんなJSONが返ってきます。

```json
{
  "deviceId": "demo-camera",
  "expiryTime": 1797649500000,
  "playList": [
    {
      "url": "https://media.example.invalid/demo/master.m3u8?signature=example"
    }
  ]
}
```

- `playList` の最後の項目にある `url` が最初に開くファイル `master.m3u8` の場所です。
- `expiryTime` はURLの有効期限です。この例では日本時間の2026年12月19日12時05分です。

このURLには署名が付いています。SORACOMの認証ヘッダーを付けずに動画を取得できるので、有効期限内はURLを知っている人が映像を見られます。実際のURLはログやスクリーンショットに残さないでください。

:::details 最新の録画を指定する方法

```http
GET /v1/sora_cam_2/sora_cam_pro/devices/{device_id}/recording/stream
```

最新の映像を見るため、開始時刻の `from` と終了時刻の `to` は両方とも省きました。APIの仕様ではこれを「ライブ再生」と呼びます。`from` だけを指定する「追っかけ再生」とは指定方法が違います。

:::

### ② master.m3u8を取得する

`.m3u8` はHLSのプレイリストに使われる拡張子です。中身はUTF-8で書かれたテキストです。

①のURLを開くと、いよいよ動画の一覧が……と思いきや、出てきたのはもう1つのプレイリストの場所です。

```text
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=1500000
video/index.m3u8
```

この1つ目のファイルを「マスタープレイリスト」と呼びます。先頭の `#EXTM3U` は[HLSの仕様（RFC 8216 第4章）](https://www.rfc-editor.org/rfc/rfc8216.html#section-4)で決まっているプレイリストの目印です。

`playlist()` で空行と `#` で始まる行を読み飛ばすと、残るのは `video/index.m3u8` の1行。①の `master.m3u8` と同じ場所にある `video` フォルダの中に、もう1つのプレイリストがあります。

### ③ index.m3u8を取得する

2つ目の一覧（メディアプレイリスト）には動画のファイル名が再生する順に並んでいます。今回の録画では各動画の開始時刻も分かりました。

```text
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:2
#EXT-X-MEDIA-SEQUENCE:41
#EXT-X-PROGRAM-DATE-TIME:2026-12-19T12:00:00.000+09:00
#EXTINF:2.000,
041.ts
#EXT-X-PROGRAM-DATE-TIME:2026-12-19T12:00:02.000+09:00
#EXTINF:2.000,
042.ts
```

先ほどの「約2秒」はどこで分かるのでしょうか。ファイル名のすぐ上にある [`#EXTINF`](https://www.rfc-editor.org/rfc/rfc8216.html#section-4.3.2.1) を見てください。`#EXTINF:2.000,` は次の行にある動画の再生時間が2秒という意味です。

`segments()` は `#EXT-X-PROGRAM-DATE-TIME` に書かれた録画開始時刻と、そのあとに出てくる動画のURLを組にします。上の例を表にすると、こんな感じになります。

| 録画開始時刻 | 動画 | 長さ |
|---|---|---|
| 12:00:00 | `041.ts` | 2秒 |
| 12:00:02 | `042.ts` | 2秒 |

動画をダウンロードする関数 `follow()` は一覧の最後にある最新の動画を選びます。前回、一覧を開いたときは `041.ts` が最後にあったので、そのときに取得しました。今回は新しく末尾に加わった `042.ts` を取得します。

:::details Pythonで一覧の最後の1件を取り出す

```python
items = list(segments(url, await fetch(http, url)))
start, part = items[-1]
```

Pythonで `[-1]` は末尾の要素を指します。この例では `start` に12時00分02秒をUNIX時間に変換した値が、`part` に `042.ts` の絶対URLが入ります。

:::

### ④ .tsファイルを取得する

ここでようやく映像が届きます。③で選んだ `042.ts` のURLを `part` に入れて、動画をダウンロードします。

```python
payload = await fetch(http, part)
```

`payload` に入ったのが、約2秒分の動画データです。

`.ts` は映像や音声をまとめて格納できる [MPEG-2 Transport Stream（MPEG-TS）](https://www.rfc-editor.org/rfc/rfc8216.html#section-3.2) という形式のファイルに使われる拡張子です。

#### 次の2秒分はどうやって取得する？

次の `043.ts` を探すには**図の④から③に戻ります。**

録画が進むと、配信側がメディアプレイリストの末尾に新しい動画のURLを追加します。そこでPythonは**同じURLから `index.m3u8` を繰り返し取得します**。[HLSの仕様（RFC 8216 第6.3.4節）](https://www.rfc-editor.org/rfc/rfc8216.html#section-6.3.4)にも、この読み直しの手順が書かれています。

下の図の真ん中が③で見た一覧です。左から順に、同じURLを開いたときの様子を並べました。上の時刻は一覧を取得した時刻、緑の行はその時点で最新の動画です。

![同じindex.m3u8を12時00分02秒、04秒、06秒に取得すると、末尾の動画が041.ts、042.ts、043.tsと変わる例](/images/soracam-pro-zoom/hls-refresh.png)

一覧を読み直しても末尾が `042.ts` のままなら、少し待ちます。`043.ts` が追加されたら、そのURLから動画を取得します。一度に何本も追加されていたら、途中の動画は飛ばして最新の1本を取得します。

:::message
**再生URLの有効期限が近づいたらどうする？**

期限の20秒前を目安に①の録画再生APIを呼び直し、新しいURLから②、③とたどります。取得エラーが起きたときも再発行を試みます。

たとえば、最後に取得した `043.ts` の録画開始時刻は12時00分04秒です。`follow()` がこの時刻を記録しておくので、新しい一覧に切り替わっても、それより後に始まる動画だけを取得できます。

:::

ダウンロードを担当する `follow()` と、再生を担当する `play()` の間には、動画を1本だけ置ける「キュー」があります。再生待ちの動画があるところに次の動画が届いたら、新しいほうに入れ替えます。

### ⑤ PyAVで動画を画像に戻す

`play()` がキューから取り出した `042.ts` を、[PyAVの `decode()`](https://pyav.org/docs/stable/api/container.html#av.container.InputContainer.decode) で1枚ずつの画像に戻します。この処理を「デコード」、取り出した画像の一枚一枚を「フレーム」と呼びます。

今回の実機では約2秒分の動画から約40枚の画像を取り出せました。画像はすべてMacのメモリ上で扱います。録画に音声が含まれていても、今回は映像だけを取り出します。

:::details 動画から画像を取り出すのにかかった時間

Apple M2のMacで、Python 3.12.4とPyAV 19.0.2を使いました。ソラカメProのクラウド録画から取得した動画10本（H.264、1280×720、20fps）は、1本2秒で各40枚。合計400枚です。

動画をMacのメモリに読み込んでから、PyAVの `decode()` で次の画像を1枚取り出すたびに、かかった時間を測りました。平均は1枚あたり1.34ミリ秒。40枚分を動画ごとに合計すると、1本あたり平均53.45ミリ秒でした。

ダウンロード、ファイルを開く処理、RGB変換、仮想カメラへの送信は計測の対象外です。

:::

:::details 042.tsからフレームを取り出すコード

`play()` がキューから取り出した `payload` をPyAVに渡す部分です。

```python
with av.open(io.BytesIO(payload), format="mpegts") as media:
    first = None
    for frame in media.decode(video=0):
        if first is None:
            first = frame.time
        recorded = start + frame.time - first
```

`for` 文を1回繰り返すごとに、`frame` に画像が1枚入ります。

:::

### ⑥ pyvirtualcamで仮想カメラに送る

ズームの途中を撮った `041.ts`、4倍で撮った `042.ts`、その次の `043.ts`。④の図で順に取得した3本を、今度は仮想カメラに送るところまで追ってみます。

40枚を一気に送ったら、あっという間に上映終了です。今回は20fpsなので、`play()` は **50ミリ秒に1枚ずつ**、pyvirtualcamの `camera.send()` で「OBS Virtual Camera」に送ります。下のアニメでは画像を1枚送るたびに「仮想カメラ」の行に目盛りが1つ増えます。

![00.00秒からズーム途中の041.tsを録画し、03.15秒から仮想カメラに送信。05.15秒に4倍で撮った042.ts、07.15秒に043.tsへ切り替わる。](/images/soracam-pro-zoom/normal-timeline.gif)

`041.ts` を再生している間に、`follow()` が次の `042.ts` を取ってきます。05.10秒に `041.ts` の40枚目、05.15秒に `042.ts` の1枚目。ファイルが切り替わっても、画像を送る間隔は50ミリ秒です。

## 結局、ディレイはどのぐらいだったのか

録画からMacの画面に映るまで、**約5秒**でした。

ターミナルに出る `recording age` は、録画からPythonが仮想カメラに画像を渡すまでの秒数です。今回は録画時刻を起点に、Macの画面にあるZoomのプレビューに映るまでの時間を測りました。

初版では録画から仮想カメラに送るまでの目標時間（`delay`）を最初の動画で決めて、そのまま使っていました。調整後は次の動画が届くたびにこの値を見直しています。

初版と調整後で時間帯を変えて、短時間ずつ測りました。測定中は録画時刻と仮想カメラへの送信時刻を0.1秒単位で表す白黒のマーカーを映像に重ねました。Zoomのプレビューの左右反転を補正してマーカーを読み取り、録画時刻とMacの時計を見比べました。

| 実装 | 測定回数 | 録画からZoomに映るまで |
|---|---:|---|
| 初版 | 6回 | 5.58〜5.70秒 |
| 調整後 | 11回 | 4.47〜5.55秒（中央値5.09秒） |

この約5秒に、レンズが動く時間を足してみます。たとえば「4倍」を押してからズーム倍率が4倍になるまでに2秒かかったとしましょう。

![操作から2秒後にカメラのズーム倍率が4倍になり、その映像が約5秒後、操作から約7秒後にMacに映る例](/images/soracam-pro-zoom/mac-overview.png)

図の2秒のところを下にたどると、カメラはもう4倍。Macの画面はまだ1倍です。画面の中でもようやく4倍になるのは、この例だと**ボタンを押してから約7秒後**。もう一度押したくなる気持ちをぐっとこらえます。

## 次の動画が再生に間に合わなかったら？

今度は再生の途中で次の動画ファイルのダウンロードが遅れた場合を考えてみます。

⑥のアニメでは07.00秒に届いた `043.ts` が、今回は **07.47秒** に届いたとします。切り替え予定の07.15秒から動画が届くまで、画面は `042.ts` の最後の1枚で止まります。

アニメの「仮想カメラ」の下を流れる数字は送る予定のフレーム番号です。画面が止まっている間も、予定だけはどんどん進みます。

![043.tsの到着時に時計を止めて送信予定を確認。1枚目は120ミリ秒、2枚目は70ミリ秒遅れで飛ばす。20ミリ秒遅れの3枚目から仮想カメラへの送信を再開する。](/images/soracam-pro-zoom/late-timeline.gif)

この例では、`043.ts` が届いた時点で [`play()`](https://github.com/takao2704/soracam-pro-virtual-camera/blob/main/scripts/recording-camera.py#L101-L143) が `delay` を0.20秒延ばします。これで1枚目の送信予定は07.15秒から07.35秒に変わります。`play()` は画像を1枚ずつ確認し、**送信予定からの遅れが50ミリ秒を超えたら、その1枚を飛ばします。**

斜線が入った1枚目と2枚目は時間切れ。3枚目は20ミリ秒遅れなので、すぐに送ります。30ミリ秒待つと、もう4枚目の出番です。

:::details 送信予定を調整すると、何枚多く送れる？

![07.47秒に届いた場合、送信予定を固定すると7枚目から、0.20秒後ろにずらすと3枚目から送れる。](/images/soracam-pro-zoom/frame-four-cases.png)

③と④を比べると、送信予定を0.20秒遅らせたぶん、飛ばす画像が6枚から2枚に減っています。動画が早く届くようになったら、少しずつ `delay` を縮めます。

:::

## まとめ

MacからソラカメProの光学ズームを1倍から4倍に切り替えると、少し遅れてZoomのプレビューでも映像がぐっと大きくなりました。

クラウド録画をPythonで再生しているので、画面に映るのは約5秒前の私です。

ちなみに、光学ズームがしたいだけなら、ターミナルでPythonを実行する必要も、OBS Studioを立ち上げる必要もありません。

[ソラカメビューワー（Web）で倍率を変えられます。](https://users.soracom.io/ja-jp/docs/soracom-cloud-camera-services/pro-settings-device/)

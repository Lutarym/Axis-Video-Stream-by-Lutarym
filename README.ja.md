# Axis Zipstream by Lutarym

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **日本語**

Axis カメラ用の Home Assistant 統合です。既存のカメラ設定を変更せず、専用の
ストリームプロファイルを通じて Zipstream とフレームレートを制御します。

## 動作確認済み

- AXIS P3225-LVE Mk II、AXIS OS 9.80.121

VAPIX に対応した他の Axis カメラでもおそらく動作しますが、確認はしていません。

## この統合が行うこと

- セットアップ時に、機種、シリアル番号、`Image.I0.MPEG`、すべてのストリーム
  プロファイル、インストール済みの ACAP アプリケーションをカメラから読み取ります。
  エンティティはその後に作成されます。
- `HomeAssistant` という名前の専用ストリームプロファイルを作成します。
- パラメーターの変更はこのプロファイルにだけ書き込みます。
- ライブ表示するストリームプロファイルを選択できます。

## この統合が行わないこと

- カメラ全体のパラメーター（`Image.I0.MPEG.*`）は書き込みません。
- 他のストリームプロファイルは変更しません。

そのため、Synology Surveillance Station など、並行して動作するレコーダーには影響しません。

## インストール

1. フォルダー `custom_components/axis_zipstream` を
   `<config>/custom_components/` にコピーします。
2. Home Assistant を再起動します。
3. 設定、デバイスとサービス、統合を追加、「Axis Zipstream by Lutarym」の順に選びます。

## 設定

セットアップ時: ホスト、ユーザー名、パスワード、必要に応じてポート。

後から統合の「設定」で変更できる項目:
解像度、フレームレート、圧縮率、Zipstream の強度、FPS モード、GOP モード。

Zipstream の強度の選択肢は、実行時にカメラから読み取ります
（`param.cgi?action=listdefinitions`）。カメラが何も返さない場合は、代わりの一覧を使います。

画面表示はドイツ語、英語、フランス語、日本語に対応しています。

## エンティティ

エンティティ名は、Home Assistant に設定された言語から作られます。表は英語の名前です。

| エンティティ | 種類 | 意味 |
| --- | --- | --- |
| `camera.<device>` | Camera | 選択したプロファイルのライブ映像 |
| `select.<device>_stream_profile` | Select | ライブ映像に使うプロファイルの選択 |
| `sensor.<device>_<app>` | Sensor | インストール済み ACAP アプリケーションの状態 |
| `select.<device>_resolution` | Select | 解像度（一覧はカメラから取得） |
| `select.<device>_video_codec` | Select | コーデック（`Properties.Image.Format` から取得） |
| `select.<device>_zipstream_strength` | Select | Zipstream の強度 |
| `select.<device>_zipstream_fps_mode` | Select | `fixed` または `dynamic` |
| `select.<device>_zipstream_gop_mode` | Select | `fixed` または `dynamic` |
| `number.<device>_frame_rate` | Number | フレームレート 1～30 |
| `number.<device>_compression` | Number | 圧縮率 0～100 |

Zipstream は H.264 の技術です。別のコーデックを選ぶと、3つの Zipstream エンティティは
利用不可になり、`videoz*` の引数はプロファイルに書き込まれません。

設定用のエンティティはすべて、ストリームプロファイル `HomeAssistant` にだけ書き込みます。
解像度の一覧は `Properties.Image.Resolution`、Zipstream の強度の一覧は
`param.cgi?action=listdefinitions` から取得します。

インストール済みの ACAP アプリケーションごとに診断センサーが作成されます。状態は
カメラが返す値（例: `Running`）です。属性として、メーカー、バージョン、ApplicationID、
ライセンスの状態、設定ページの URL を確認できます。

この問い合わせは、カメラが `Properties.EmbeddedDevelopment.Version` 1.20 以降を返す場合にだけ行われます。

## 伝送方式の選択

ライブ映像の配信方法は、2つのエンティティで決まります。

**伝送方式** (`select`)

| 値 | 経路 | コーデック | Zipstream | ストリームプロファイル |
| --- | --- | --- | --- | --- |
| `rtsp` | `/axis-media/media.amp` | 選択可能 | あり（H.264 の場合） | あり |
| `http` | `/axis-cgi/mjpg/video.cgi` | 常に Motion JPEG | なし | なし |

**ビデオコーデック** (`select`)

`rtsp` のときだけ操作でき、それ以外では利用不可になります。値は
`Properties.Image.Format` から取得します。Zipstream は `h264` でのみ有効なため、
他のコーデックでは3つの Zipstream エンティティも利用不可になります。

HTTP の経路にはストリームプロファイルがありません。解像度、フレームレート、
圧縮率はアドレスに直接付け加えられます。

## 複数のカメラを使う場合

- HTTP セッションはリクエストごとではなく、カメラごとに1つ開いて再利用します。
- 同じカメラへの同時リクエストは2件までに制限されます。
- カメラの機能（解像度、形式、Zipstream の値）は、更新のたびではなく一度だけ読み取ります。
- 静止画はキャッシュしません。
- プレビューには、静止画の繰り返し取得ではなく、カメラの連続した MJPEG ストリーム
  （`/axis-cgi/mjpg/video.cgi`）を使います。
- カメラごとに専用のセッション、専用の制限、専用の coordinator を持ちます。
  複数のカメラは順番ではなく同時に問い合わせます。

## 補足

- `videozgopmode=dynamic` ではキーフレームの間隔が長くなることがあり、プレーヤーに
  よってはうまく再生できません。そのため初期値は `fixed` です。
- `videozfpsmode=dynamic` では、動きが少ないときにフレームレートが下がります。
  クライアントによっては映像が止まって見えることがあります。
- Digest 認証には aiohttp 3.12 以降が必要です。

## ライセンス

GNU General Public License v3.0 (GPL-3.0)。LICENSE を参照してください。

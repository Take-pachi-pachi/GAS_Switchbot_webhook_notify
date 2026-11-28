# SwitchBot Webhook 受信 GAS の使い方

このガイドでは [switchbot_webhook_receiver.gs](./switchbot_webhook_receiver.gs) を Google Apps Script (GAS) に登録し、notificationRules に一致する SwitchBot Webhook だけをスプレッドシートへ保存し、メール通知する方法を説明します。

## できること

- SwitchBot から届く POST Webhook を最初に解析し、`notificationRules` に該当するイベントだけを処理
- 該当イベントのみ、`WebhookLog` シートの最終行の次へA列に受信日時、B列に受信本文を追記
- 指定したデバイス MAC と Status 項目・値が一致した場合だけメール送信
- Status項目・値がどのルールにも一致しないイベントは、スクリプト プロパティやスプレッドシートにアクセスせず即時終了
- メール本文は空で、件名にデバイス名と一致した Status を記載
- ロックで同時書き込みによる行の競合を抑止
- シートが存在しない場合は自動作成

メールの対象条件は、GAS ファイル先頭の `CONFIG` で設定します。

## 1. Google スプレッドシートを準備

1. 保存先にしたい Google スプレッドシートを作成または開きます。
2. ブラウザーの URL からスプレッドシート ID をコピーします。

   URL は通常、次の形式です。

   ```text
   https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit
   ```

   `/d/` と `/edit` の間がスプレッドシート ID です。
3. シート名は初期値では `WebhookLog` です。シートがなければ受信時に自動作成します。

## 2. 通知条件に使う値を決める

SwitchBot の Webhook イベントは、機器によって `context` 内の項目が異なります。たとえば Lock のイベントは、概ね次の形です。

```json
{
  "eventType": "changeReport",
  "eventVersion": "1",
  "context": {
    "deviceType": "WoLock",
    "deviceMac": "AA:BB:CC:DD:EE:FF",
    "lockState": "UNLOCKED",
    "battery": 100,
    "timeOfSample": 123456789
  }
}
```

この例の識別子と状態は以下です。

- デバイス識別子: `context.deviceMac`
- 状態項目: `context.lockState`
- 状態値: `LOCKED` または `UNLOCKED`

Webhook のデバイス識別子は `context.deviceMac` です。API のデバイス一覧にある `deviceId` と値が同じ形式とは限りません。通知条件に一致したイベントだけがシートに記録されるため、実際の `deviceMac` を別の方法で確認してスクリプト プロパティに設定してください。

## 3. GAS プロジェクトを作成してコードを設定

1. [Google Apps Script](https://script.google.com/) を開き、新しいプロジェクトを作成します。
2. エディターの初期コードを削除します。
3. [switchbot_webhook_receiver.gs](./switchbot_webhook_receiver.gs) の内容をコピーして貼り付けます。
4. ファイル上部の `CONFIG` はシート名や通知条件の項目名など、秘密ではない設定だけを記述します。スプレッドシートID、メールアドレス、デバイスMACはコードに書かず、次の「スクリプト プロパティ」に登録します。

```javascript
const CONFIG = {
  sheetName: 'WebhookLog',
  notificationRules: [
    {
      deviceName: '玄関開閉センサー',
      deviceMacProperty: 'CONTACT_SENSOR_MAC',
      statusField: 'openState',
      statusValue: 'open',
    },
    {
      deviceName: '玄関ロック',
      deviceMacProperty: 'LOCK_28_MAC',
      statusField: 'lockState',
      statusValue: 'LOCKED',
    },
  ],
};
```

各設定項目:

| 項目 | 説明 | 例 |
|---|---|---|
| `sheetName` | 受信データを書き込むシート名 | `WebhookLog` |
| `notificationRules` | メール通知条件の配列。各ルールはデバイスとStatusの組み合わせ | センサー開 / ロック施錠 |
| `deviceName` | メール件名に表示するデバイス名 | `玄関ロック` |
| `deviceMacProperty` | MACを保管したスクリプト プロパティのキー名 | `LOCK_28_MAC` |
| `statusField` | `context` 内の Status 項目名 | `lockState` |
| `statusValue` | 通知する Status 値 | `LOCKED` |

### スクリプト プロパティを設定

1. GAS エディター左側の **プロジェクトの設定**（歯車アイコン）を開きます。
2. **スクリプト プロパティ**までスクロールし、**スクリプト プロパティを追加**を選びます。
3. 以下の4項目をキーと値のペアで登録します。値は各自の環境に合わせ、チャットやソースコードには貼り付けないでください。`SPREADSHEET_ID` と `NOTIFICATION_EMAIL` は通知条件に一致した場合に使い、各 MAC プロパティは対応するStatus条件に一致した場合に照合します。

| プロパティ名（キー） | 値 |
|---|---|
| `SPREADSHEET_ID` | 保存先スプレッドシートURLの `/d/` と `/edit` の間のID |
| `NOTIFICATION_EMAIL` | 通知先メールアドレス |
| `CONTACT_SENSOR_MAC` | 玄関開閉センサーの Webhook `context.deviceMac` |
| `LOCK_28_MAC` | ロック 28 の Webhook `context.deviceMac` |

通知先を複数にする場合は、`NOTIFICATION_EMAIL` の値にメールアドレスをカンマ区切りで設定します。

```text
alice@example.com,bob@example.com
```

この値はスクリプト プロパティにのみ設定し、Readme やソースコードには実際のメールアドレスを書かないでください。

API ツールで管理している Device ID と同じ値を初期値として使える場合がありますが、Webhook 仕様上の照合値は `context.deviceMac` です。Device ID と異なる可能性があるため、Webhook イベントの `context.deviceMac` を確認して設定してください。条件に一致しないイベントはシートに記録されません。実際の MAC 値はソースコードや Readme に記載せず、スクリプト プロパティにだけ保存してください。

スクリプト プロパティはソースコードに値を埋め込まないための保管場所ですが、GAS プロジェクトの編集者はプロジェクト設定やスクリプト実行を通じて値を扱える可能性があります。信頼できるユーザーだけを編集者にしてください。

Webhook 受信処理は SwitchBot API を呼び出さないため、SwitchBot の Open Token / Secret Key はこの GAS には不要です。Webhook URL の登録を行うPythonツール用の認証情報は、APIツール側の `.env` に保管し、公開しないでください。

デバイス識別子の比較では大文字・小文字と `:` / `-` を無視します。Status 値も大文字・小文字を無視しますが、Status 項目名は `context` 内の正確なキー名を指定してください。以下の2条件はAPIツール側で管理しているデバイス情報と SwitchBot API のイベント仕様をもとに設定しています。初回受信後、シートの `context.deviceMac` が登録値と一致していることを確認してください。

### 今回設定した通知条件

| デバイス | MAC の保存先プロパティ | Status 項目 | 通知する値 |
|---|---|---|---|
| 玄関開閉センサー | `CONTACT_SENSOR_MAC` | `openState` | `open` |
| 玄関ロック | `LOCK_28_MAC` | `lockState` | `LOCKED` |

いずれか一方の条件に一致した場合だけ、`NOTIFICATION_EMAIL` に設定した宛先へメールを送信し、Webhook 本文をシートのB列に記録します。件名は「デバイス名 + Status 値」（例: `玄関ロック LOCKED`）で、メール本文は空です。センサーが `close` になったときや、ロックが `UNLOCKED` になったときはメール送信もシートへの記録もしません。

### 通知条件を追加・変更する例

Bot の `power` が `on` のとき:

```javascript
{
  deviceName: '照明',
  deviceMacProperty: 'LIGHT_MAC',
  statusField: 'power',
  statusValue: 'on',
},
```

`LIGHT_MAC` はスクリプト プロパティに追加し、その値に対象機器の `context.deviceMac` を設定します。機器・イベントによってキー名や値の表記は異なるため、SwitchBot側のイベント情報でキー名や値を確認してから `notificationRules` にルールを追加してください。

## 4. ウェブアプリとしてデプロイ

1. GAS エディター右上の **デプロイ** → **新しいデプロイ** を選択します。
2. 種類の選択（歯車アイコン）から **ウェブアプリ** を選びます。
3. 次のように設定します。
   - **次のユーザーとして実行**: 自分
   - **アクセスできるユーザー**: 全員
4. **デプロイ** を押します。
5. 初回は Google の権限確認が表示されます。スプレッドシートへの書き込みとメール送信に必要な権限を確認し、許可します。
6. 表示されたウェブアプリ URL をコピーします。

SwitchBot から外部アクセスできるようにするため、Webhook の宛先はデプロイで発行された `/exec` URL を使用します。テスト用 `/dev` URL ではなく、デプロイ済みの URL を設定してください。

コードや `CONFIG` を変更した場合は、**デプロイを管理**から新しいバージョンをデプロイしてください。

## 5. SwitchBot に Webhook URL を登録

取得したウェブアプリ URL を SwitchBot の Webhook 宛先として登録します。[Switchbot API Tools リポジトリ](https://github.com/Take-pachi-pachi/Python_Switchbot_API_tools) の `Switchbot_API_Tools.py` を使う場合は、そのリポジトリをクローンしたフォルダーで次のコマンドを実行します。

```powershell
.\.venv\Scripts\python.exe .\Switchbot_API_Tools.py setup-webhook --url "GASで発行したウェブアプリURL"
```

登録済み URL の確認:

```powershell
.\.venv\Scripts\python.exe .\Switchbot_API_Tools.py query-webhook
```

この Python スクリプトを使う場合は、APIツール側の `.env` に `SWITCHBOT_TOKEN` と `SWITCHBOT_SECRET` が設定されている必要があります。

## 6. 受信内容の確認

Webhook が届いても、`notificationRules` に一致しないイベントはシートに記録されません。一致したイベントのみ、`WebhookLog` シートの最終行の次に1行ずつ追加されます。

| 列 | 内容 |
|---|---|
| A列 | GAS が Webhook を受信した日時 |
| B列 | 受信した本文の文字列（JSON は1セルにそのまま保存） |

行1が見出しや既存データの場合は、その次の行から追記されます。

受信後は、次の条件を順に確認します。

1. `context` のStatus項目・値がルールに一致するか確認します。一致するルールがなければ、ここで終了し、時刻取得・スプレッドシート・メール処理は行いません。
2. Status条件に一致したルールについてのみ、スクリプト プロパティからMACを取得し、`context.deviceMac` と照合します。
3. MACも一致した場合だけ、現在時刻とWebhook本文をシートに記録し、メールを送信します。

現在は「玄関開閉センサーの `openState=open`」または「玄関ロックの `lockState=LOCKED`」が対象です。メール件名にルールのデバイス名と Status 値が入り、メール本文は空です。シートへの書き込みはメール送信より先に行います。JSONとして解析できない本文も記録せず、通知をスキップします。

## 7. トラブルシューティング

### スプレッドシートに行が追加されない

- イベントが `notificationRules` のStatus条件とMACの両方に一致しているか確認します。一致しないイベントは仕様どおり記録されません。
- `SPREADSHEET_ID` がスクリプト プロパティに登録されているか確認します。
- GAS を実行するユーザーに対象シートへのアクセス権があるか確認します。
- デプロイ設定が **次のユーザーとして実行: 自分** になっているか確認します。
- GAS の **実行数** で失敗ログを確認します。
- コードを変更した場合、新しいデプロイバージョンを発行したか確認します。
- 条件に一致しないイベントや不正なJSONはシートに残らないため、受信内容の確認にはSwitchBot側のイベント情報などを使用してください。

### メールが届かない

- `NOTIFICATION_EMAIL` がスクリプト プロパティに登録されているか確認します。
- `CONTACT_SENSOR_MAC` / `LOCK_28_MAC` がスクリプト プロパティに登録されているか確認します。
- シートに記録されている場合は、JSON の `context.deviceMac`、Status 項目名、値を確認します。記録がないイベントは、通知条件に一致していない可能性があります。
- いずれかの `notificationRules` のデバイス識別子と Status 条件がイベントに一致するか確認します。識別子は大文字・小文字と `:` / `-`、値は大文字・小文字を無視します。Status の項目名は正確に一致する必要があります。
- GAS の実行ログで MailApp の権限や送信エラーを確認します。

### Webhook の送信元でエラーになる

- SwitchBot に登録した URL が現在のデプロイ URL と一致するか確認します。
- ウェブアプリのアクセス設定が **全員** になっているか確認します。
- GAS の実行数で `doPost` のエラーを確認します。

### 初回認証

Webhook は外部から `doPost` を呼び出すため、エディターの **実行** ボタンで `doPost` を直接テストするのではなく、ウェブアプリへの POST で確認してください。必要な権限を承認する画面が表示された場合は、デプロイ所有者のアカウントで許可します。

## 8. セキュリティと運用上の注意

- ウェブアプリを「全員」に公開すると、URLを知る第三者もリクエストを送れる可能性があります。Webhook URL は公開しないでください。
- このスクリプトは受信 JSON をそのまま記録します。記録されるデータに応じて、スプレッドシートの共有範囲を制限してください。
- 現在の実装は SwitchBot からのリクエスト署名検証をしていません。Webhook URL を秘密として扱い、必要に応じて追加の認証・検証方法を設計してください。
- メール送信は Google アカウントの送信上限や GAS のクォータに従います。
- 同一イベントが複数回届いた場合の重複排除は行いません。受信ごとに1行追加し、条件に一致するごとにメールを送ります。
- A列には JavaScript の `Date` 値として受信日時を記録します。シート上で日付だけに見える場合は、A列の表示形式を `yyyy/MM/dd HH:mm:ss` など日時を含む形式に変更してください。

## 9. 変更履歴

| 日付 | 変更内容 |
|---|---|
| 2026-11-28 | `notificationRules` に一致するイベントだけをシートに記録・メール通知するよう処理を更新。Status条件を先に確認し、該当ルールがなければスクリプト プロパティ・現在時刻・スプレッドシートにアクセスせず終了。MACも一致した場合だけ記録・通知し、不正なJSONは記録しない仕様を説明に反映。 |
| 2026-11-28 | APIツールを別リポジトリとして案内し、Switchbot API Tools のリンクを追加。Device ID情報はAPIツール側で説明する前提に変更し、`deviceList.json` へのリンクを削除。 |

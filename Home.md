- [スポンサーロゴ更新](https://github.com/wbawakate/wbawakate.jp/wiki/sponsor-logo)
- [イベント報告と写真の追加](https://github.com/wbawakate/wbawakate.jp/wiki/event)

### 一般的な更新方法
* GitHubアカウントを用意
* https://github.com/wbawakate/wbawakate.jp のcollaboratorに入れてもらう（連絡先：若手の会Slackの#webチャンネル)
* 必要なファイルを (Github上で) 編集してプルリクエストを作る (Create pull request)
* 複数のファイルを一度に変更する場合はmasterからブランチを作成して、その上でファイルを複数コミット→pull request
* Circle CIによる自動テストが走るので、テスト終了を待つ (3分程度、失敗の場合は管理者に連絡)
* masterブランチへマージ (Merge pull requestをクリック)
* 本番反映を待つ(3分ぐらい)
* 反映されない場合、CloudFrontのキャッシュを削除 (作業は管理者に連絡 - [キャッシュクリア](https://github.com/wbawakate/wbawakate.jp/wiki/cache))

### 注意
* スプレッドシート (member, event) において指定すべきキーワードはid, indexの2つのみで、image, linkなどの要素はセル数式 (CONCAT) を使って自動的に埋めること

### ビルドが失敗した場合に確認すべきこと
* ファイル名が正しいかどうか
* idと対応するmarkdownファイルのidが整合しているか
* どのmdからも参照されていない画像がないかどうか
* あるmdから参照されている画像を実際にアップロードしたか
* mdファイルをプレビューしたときに、idその他の欄が表で表示されていること (ヘッダが正しくパースされていること)

以上全てを確認しても失敗する場合は管理者に連絡してください。

### Webサイト構成
AWS S3 + CloudFront + Route 53
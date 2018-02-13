- [スポンサーロゴ更新](https://github.com/wbawakate/wbawakate.jp/wiki/sponsor-logo)
- [イベント報告と写真の追加](https://github.com/wbawakate/wbawakate.jp/wiki/event)
- [メンバーのプロフィールの書き換え](https://github.com/wbawakate/wbawakate.jp/wiki/member)

### 一般的な更新方法
* GitHubアカウントを用意
* https://github.com/wbawakate/wbawakate.jp のcollaboratorに入れてもらう（連絡先：若手の会Slackの#webチャンネル)
* 必要なファイルを (Github上で) 編集してプルリクエストを作る (Create pull request)
* Circle CIによる自動テストが走るので、テスト終了を待つ (3分程度、失敗の場合は管理者に連絡)
* masterブランチへマージ (Merge pull requestをクリック)
* 本番反映を待つ(3分ぐらい)
* 反映されない場合、CloudFrontのキャッシュを削除 (作業は管理者に連絡 - [キャッシュクリア](https://github.com/wbawakate/wbawakate.jp/wiki/cache))

### Webサイト構成
AWS S3 + CloudFront + Route 53
# イベント報告と写真の追加
行うべき作業一覧：
* スプレッドシートの編集 (Google Drive)
* event.jsonの更新 (src/config/event.json)
* イベント内容 (markdown) の作成 (src/config/_events/xxx.md)
* サムネイル画像の追加 (src/images/event/thumb/xxx.jpg)
* (任意) ギャラリーの追加 (src/images/event/gallery/xxx/x.jpg)

## スプレッドシートの編集/event.jsonの更新
https://github.com/wbawakate/wbawakate.jp/tree/master/src/config/_events

ここのMarkdownファイルを

https://docs.google.com/spreadsheets/d/16p2y3qAaKl4brVhXx3kT-ktE9sFJ1FTQCktL0DsH_U0/edit#gid=0
( wbawakate@gmail.com )

のlink名に従って追加

スプレッドシートを更新したら [アドオン] → [Export Sheet Data] → [Open Sidebar]

設定を変更せず [Visualize] して内容を https://github.com/wbawakate/wbawakate.jp/blob/master/src/config/event.json にコピペして更新

## イベント内容の更新
id (必要ならgallery) を指定

最低限の内容：
* イベントページ (connpassまたはFB)
* (あれば) 開催報告ページ
* (あれば) 公開資料へのリンク

を記入。

## サムネイル画像の追加
イベントの写真を手元に用意、505x420にリサイズ & 白黒化

src/images/event/thumb/xxx.jpgとしてアップロード

## ギャラリーの追加
イベント時の写真 (複数枚) を手元に用意、src/images/event/gallery/xxx/x.jpgにアップロード (フォルダも作成する)

markdownファイルにフォルダと同じidをgallery要素に記入する

各ファイルの追加についてはトップページの更新方法を参照のこと

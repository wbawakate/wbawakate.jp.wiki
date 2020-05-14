## Formで作成されたデータをとってくる方法
1. [エクセルシート](https://docs.google.com/spreadsheets/d/16V76X-G6x0jueJD10eorepsGIKnn_pkiUMv3HGsjlOg/edit#gid=1727926107)に行く。
2. wbaのアカウントでログインする(admin@wbawakate.jp)。
3. ダウンロードしたい行のステースを「0: フォーム入力済」に変更。
4. 画面右上のスクリプト実行から「md書き出し&画像ダウンロード」選択 (画像とmdのデータが両方ダウンロードされます)。
5. 画面右上のスクリプト実行から「json反映用データ抽出」選択 (同一スプレッドシートファイル内の別シートに必要データが書き出されます)。

## jsonファイルの中身コピー方法
以下の通りにしないとgithubのコンパイル時にエラーが起きる可能性が大きいので要チェック。
1. スプレッドシートを更新したら，[アドオン] → [Export Sheet Data] → [Open Sidebar]
> * Format項目：基本デフォルト
> * General項目：チェックなし
> * Advanced項目：「Include first column」項目にチェック
> * JSON項目：チェックなし
> * Advanced Jason項目：「Empty value format」を「Empty String ("")」にする
2. 以上のことを確認したら，「Visualize」をクリック
3. jsonファイルの中身をコピー
4. "wbawakate.jp/src/config/member.json"を編集して新規ブランチにコミット。

## 画像のアップロード
Membersと個人紹介ページに搭載される画像のアップ。
1. 上記でコミットしたブランチに切り替える。
2. 上記でダウンロードされた画像を"wbawakate.jp/src/images/member/"に置く。
* 正方形の形に編集する
* ファイル名は，"名字-名前"(例：yagi-takuma.jpg)
3. コミット。

## mdファイルの作成
個人紹介ページの中身の作成。
1.　コミットしてあるブランチのままで編集。
2. 上記でダウンロードされたmdファイルを”wbawakate.jp/src/config/_members/”に置く。
3. コミットしてpull requestをしてmergeする。
4. 時間がかかるがmergeが完了したら終わり！（[スプレットシート](https://docs.google.com/spreadsheets/d/16V76X-G6x0jueJD10eorepsGIKnn_pkiUMv3HGsjlOg/edit#gid=1727926107)のステータスを「1:反映済み」に変更する。）

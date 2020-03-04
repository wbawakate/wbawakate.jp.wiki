# メンバーページ編集(管理者用)
変更したい項目種：
* Membersページの変更([webのここ](https://wbawakate.jp/member/))
* 個人の紹介ページの変更([webのここ](https://wbawakate.jp/member/yagi-takuma/))

# [ Membersの変更 ]
すること：
1. Google Drive内にある[スプレッドシート](https://docs.google.com/spreadsheets/d/1f87RTXZ7l8lQPcNOf8C3F9TtezmVbetsgyZE6-1rVnc/edit#gid=1162578325)の編集 ([記入内容の詳細は以下](#スプレットシートの記入内容詳細))
2. スプレットシート上でjsonファイルの中身をコピー(→ [コピー方法詳細は以下](#jsonファイルの中身コピー方法))
3. [GitHub](https://github.com/wbawakate/wbawakate.jp)に移行し，"_src/config/_"内にある"_member.json_"をクリック．
4. "_member.json_"を開いたら，右上にある鉛筆アイコン(_Edit this file_)をクリック
5. コピーした内容をペーストし，下の「_Commit changes_」をクリック．
6. 「_Create pull request_」をクリック．
7. 「_All checks have passed_」になるまで待ち(3分くらい)，「_Merge pull request_」をクリック．
8. 「_Confirm merge_」をクリックし，終了．Webが更新されるまで待つ(3分くらい)．
9. 「_Delete branch_」をクリックし，なるべくブランチを作らないように?(任意)

## スプレットシートの記入内容詳細
**Google Formatで簡単入力可能になるかも！**

スプレットシートに入力することで，jsonファイルを誰でも作れるようにしてあります．
> * 下のシートで自身の所属の支部を選択
> * id: ローマ字で"苗字-名前"(例:yagi-takuma)
> * index: 上から順番で．
> * name: 漢字で「苗字(半角スペース)名前」(例:八木 拓真)
> * nameSub: ローマ字で"苗字(半角スペース)名前"(例:Yagi Takuma), 頭文字は大文字．
> * position: なければ空白
> * status: 大学と学年，会社名
> * iamge: ローマ字で"苗字-名前.jpg"(例:yagi-takuma.jpg)
> * link: ローマ字で"苗字-名前/"(例:yagi-takuma/)

## jsonファイルの中身コピー方法
以下の通りにしないとgithubのコンパイル時にエラーが起きる可能性が大きいので，しっかりチェックしてください．
1. スプレッドシートを更新したら，[アドオン] → [Export Sheet Data] → [Open Sidebar]
> * Format項目：基本デフォルト
> * General項目：チェックなし
> * Advanced項目：「Include first column」項目にチェック．
> * JSON項目：チェックなし
> * Advanced Jason項目：「Empty value format」を「Empty String ("")」にする．
2. 以上のことを確認したら，「Visualize」をクリック．
3. jsonファイルの中身をコピー．

# [ 個人の紹介部分 ]
すること：
* 画像をアップロード
* mdファイルの作成

## 画像のアップロード
自分らしい写真を選択しましょう！Membersと個人紹介ページに搭載されます．
* 正方形の形に編集する．
* ファイルのタイプは，".jpg"型．
* ファイル名は，"名字-名前"(例：yagi-takuma.jpg)．

## mdファイルの作成
**Google Formatで簡単入力可能になるかも！**

個人紹介ページの中身を作成します．

記述項目: 
> * (必須) 漢字名前とローマ字名前: 苗字，名前の順番．
> * (必須) message: 夢，やりたいこと，興味を書きましょう．
> * 学歴，職歴
> * 業績，受賞歴: 研究分野や頑張りがわかるので，ぜひ書いてください！WBA内でも知らないことが多いので書いて欲しい．
> * 書籍，学会以外のpublication: 共著でも書いてくれると嬉しい！
> * SNSリンク: 自分の個人webサイト， twitter, Facebook, etc．

アップロード時に気をつけること：
* ファイル名は，"苗字-名前"(例：yagi-takuma.md)
* マークダウン式なのでなるべくテンプレートを崩さないように注意する．



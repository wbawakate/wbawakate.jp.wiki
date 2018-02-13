1. AWSで `CloudFront` を選ぶ https://console.aws.amazon.com/cloudfront/home
2. Distributionsから該当IDを選ぶ
3. `Invalidations` のタブを選ぶ
4. `Create Invalidation` の青いボタンをクリックする
5.  Object Pathsに `/*` を入れて `Invalidate` の青いボタンをクリックする
6. Statusが `Completed` になればキャッシュクリア完了
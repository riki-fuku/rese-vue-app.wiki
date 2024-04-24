# CSV記述方法
以下の形式でCSV作成

| name | area | genre | description | image_url |
| ---------- | -------------- | ---------- | ---------- | ---------- |
| 店舗名 | 都道府県名 | ジャンル名 | 店舗概要 | 画像URL |

※1 複数行にすると複数店舗の登録が可能
※2 すでに登録されているかのチェックは行っていないため正常系でアップロードされたCSVの内容は全て登録されます。

詳しくは下のサンプルファイルを参考にしてください

## 正常系系サンプルファイル

[正常_1店舗CSV](https://github.com/riki-fuku/rese-vue-app/files/15095624/success_single_shop.csv)

[正常_複数店舗CSV](https://github.com/riki-fuku/rese-vue-app/files/15095623/success_few_shop.csv)


## 異常系サンプルファイル

[異常系_1店舗_パラメータ不足CSV](https://github.com/riki-fuku/rese-vue-app/files/15095602/exception_single_shop_missing_parameter.csv)

[異常系_1店舗_画像URL不足CSV](https://github.com/riki-fuku/rese-vue-app/files/15095611/exception_single_shop_missing_image_url.csv)

[異常系_複数店舗 _想定外地域CSV](https://github.com/riki-fuku/rese-vue-app/files/15095615/exception_few_shop_unexcepted_area.csv)

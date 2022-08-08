完全別環境での動作確認はしていませんが、参考のために手順を記載します。

```shell
# Node.jsとRailsの環境をproductionにする
export NODE_ENV=production
export RAILS_ENV=production

# production環境でWebpackを実行する
yarn webpack --config webpack.config.js

# アセットプリコンパイルを実行する
bin/rails assets:precompile

# プリコンパイルしたアセットを読むための設定
export RAILS_SERVE_STATIC_FILES=true

# Raisのサーバーを起動する
bin/rails server -p 3001
```
再びdevelopment環境で実行する場合は設定を戻す必要があります。
```shell
# プリコンパイルしたアセットを消去する
setopt localoptions rmstarsilent
rm -rf public/assets/.*
rm -rf public/assets/*
rm -rf tmp/cache/assets/sprockets

# Node.jsとRailsの環境をdevelopmentにする
export NODE_ENV=development
export RAILS_ENV=development

# サーバー起動する
yarn
bin/dev
```

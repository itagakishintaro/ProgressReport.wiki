# model作成

```
rails g model User name:string email:string
bundle exec rake db:migrate
```

# DB初期化

`rake db:migrate:reset`

# 初期データ投入

`db/seeds.rb`にcreateとか書いて、`rake db:seed`で実行。

# テストデータ投入

test/fixtures 配下。
※rspecにして、test配下けしちゃった。。。

```
rake db:fixtures:load [FIXTURES=フィクスチャファイル名 RAILS_ENV=環境]
```

# 定義変更

## フィールド変更

```
rails g migration AddFieldToTable field
rails g migration RemoveFieldToTable field
```

## テーブル定義変更

```
change_table tname do |t|
  definitions
end
```

# Postgresqlの設定
# http://tkm9.hateblo.jp/entry/2015/02/17/210353

```postgresql.conf
bytea_output = 'escape'
```
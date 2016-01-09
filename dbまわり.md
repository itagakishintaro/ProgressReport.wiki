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
rails g migration ChangeColumnToTable
```

## テーブル定義変更

```
change_table tname do |t|
  definitions
end
```

## その他（defaultの追加など）

http://qiita.com/zaru/items/cde2c46b6126867a1a64

```
class ChangeColumnToTable < ActiveRecord::Migration
  def change
    change_column :テーブル, :カラム, :型, default: "デフォルト値"
  end
end
```

# Postgresqlの設定
# http://tkm9.hateblo.jp/entry/2015/02/17/210353

```postgresql.conf
bytea_output = 'escape'
```
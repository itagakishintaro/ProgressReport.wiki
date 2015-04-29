# model作成

```
rails g model User name:string email:string
bundle exec rake db:migrate
```

# テストデータ投入

test/fixtures 配下。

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

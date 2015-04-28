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

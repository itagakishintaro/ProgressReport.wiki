# コンテナの削除

```
docker rm `docker ps -a -q`
```

# イメージの削除

```
docker rmi $(docker images | awk '/^<none>/ { print $3 }')
```

# Dockerfileをビルド

```
docker build -t itagakishintaro/pr ~/pr-on-docker
```

# bashでコンテナにアクセス

参考：http://qiita.com/yunano/items/9637ee21a71eba197345

```
docker run --privileged -d -p 80:80 --name pr itagakishintaro/pr /sbin/init
docker exec -it pr /bin/bash
docker start/stop/attach pr
```



#! /bin/bash

# backup
cp -rf ProgressReport ProgressReport`date +%Y%m%d_%H%M%S`
cd /home/pr-admin/ProgressReport

# git
git reset --hard
git pull
cp /home/pr-admin/database.yml /home/pr-admin/ProgressReport/config/database.yml

# bundle
bundle install
bundle update
bundle exec rake db:migrate

# httpd
su -c "service httpd restart"

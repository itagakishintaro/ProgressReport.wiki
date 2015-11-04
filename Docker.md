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

# 8000ポートを80にフォワード

```
docker run -itd -p 8000:80 --name pr itagakishintaro/pr
```

# bashでコンテナにアクセス

```
docker run -it --name pr itagakishintaro/pr /bin/bash
docker start/stop/attach pr
```




http://qiita.com/yunano/items/9637ee21a71eba197345
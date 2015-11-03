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

### 参考资料

### Docker基础命令
```
docker create
docker run
docker stop
docker start
docker restart
docker rm
docker attach

docker ps
docker inspect
docker logs
docker events
docker port
docker top
docker diff

docker cp
docker export
docker exec
docker add

docker images
docker import
docker build
docker commit
docker rmi
docker load
docker save
docker history
docker tag

docker login
docker logout
docker search
docker pull
docker push
```

### 常用操作

#### 获取容器IP
`docker inspect id | grep IPAddress | cut -d '"' -f 4`

#### 获取环境变量
`docker exec container_id env`

#### 杀掉所有正在运行的容器
`docker kill $(docker ps -q)`

#### 删除已经停止的容器
`docker rm $(docker ps -a -q)`

#### 删除所有镜像
`docker rmi $(docker images -q)`

### Dockerfile

```
FROM
MAINTAINER
ENV
RUN
ADD
WORKDIR
USER
VULUME
EXPOSE
ENTRYPOINT
CMD
```
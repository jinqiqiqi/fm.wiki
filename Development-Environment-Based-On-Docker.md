### 参考资料
* [Docker运维之最佳实践](http://geek.csdn.net/news/detail/191112)
* [Docker多容器连接-以Nginx+PHP为例](http://www.ituring.com.cn/article/199033?utm_source=tuicool)
* [对PHP项目在Docker上运行的一些探索](https://segmentfault.com/a/1190000004464865)
* [Docker在PHP项目开发环境中的应用](http://www.lmyw.net.cn/?p=1037)
* [Docker部署WordPress LNMP(Nginx PHP MySQL)环境实践](https://yq.aliyun.com/articles/69584)
* [Docker搭建可一键部署的多域名LNMP环境](https://www.awaimai.com/2120.html)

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

### Docker常用操作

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

#### 以交互模式启动一个容器
`docker run -it <image> /bin/bash`

#### 登录一个已经运行的容器
[How to Use Docker on OS X: The Missing Guide](https://www.viget.com/articles/how-to-use-docker-on-os-x-the-missing-guide)
* Docker 1.3+
    ```
    docker exec -it CONTAINER_NAME /bin/bash
    ```
* Linux
    ```
    $PID=$(docker inspect --format '{{ .State.Pid }}' <container-id>)
    nsenter --mount --uts --ipc --net --pid --target $PID
    ```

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

### 需要解决的问题
* 简化开发和测试环境的部署
* 隔离网站环境
    * Web服务器 - Nginx/Apache
    * 应用环境 - PHP/NodeJS
    * 数据库 - MySQL/Redis
    * 缓存 - Memcache
    * 索引 - Sphinx
    * 存储 - NFS

### 构建第一个镜像
#### 参考
* [PHP image in Docker Store](https://store.docker.com/images/php?tab=description)
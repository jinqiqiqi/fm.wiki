# 基础知识

## 什么是Docker

> Docker 是一个开源的应用容器引擎，让开发者可以打包他们的应用以及依赖包到一个可移植的容器中，然后发布到任何流行的Linux机器上，也可以实现虚拟化，容器是完全使用沙箱机制，相互之间不会有任何接口。

> [认识Docker](https://www.docker-cn.com/what-docker)

## [术语表](https://docs.docker.com/glossary/)

* [container](https://docs.docker.com/glossary/?term=container)
* [image](https://docs.docker.com/glossary/?term=image)
* [Dockerfile](https://docs.docker.com/glossary/?term=Dockerfile)
* [Docker Hub](https://docs.docker.com/glossary/?term=Docker%20Hub)

## 基础命令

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

## 常用操作

#### 获取容器IP
`docker inspect <container-id> | grep IPAddress | cut -d '"' -f 4`

#### 获取环境变量
`docker exec <container-id> env`

#### 杀掉所有正在运行的容器
`docker kill $(docker ps -q)`

#### 删除已经停止的容器
`docker rm $(docker ps -a -q)`

#### 删除所有镜像
`docker rmi $(docker images -q)`

#### 以交互模式启动一个容器
`docker run -it <image> /bin/bash`

#### 登录一个已经运行的容器
* Docker 1.3+
    ```
    docker exec -it <container-id> /bin/bash
    ```
* Linux
    ```
    $PID=$(docker inspect --format '{{ .State.Pid }}' <container-id>)
    nsenter --mount --uts --ipc --net --pid --target $PID
    ```

> [How to Use Docker on OS X: The Missing Guide](https://www.viget.com/articles/how-to-use-docker-on-os-x-the-missing-guide)

## 文件格式

* [Dockerfile](https://docs.docker.com/engine/reference/builder/)
* [docker-compose.yml](https://docs.docker.com/compose/compose-file/)

## 安装

* Windows
    * Microsoft Windows 10 Professional or Enterprise 64-bit
        * [Docker Community Edition for Windows](https://store.docker.com/editions/community/docker-ce-desktop-windows)
    * Other Windows
        * [DOCKER TOOLBOX](https://download.docker.com/win/stable/DockerToolbox.exe)
* Mac
    * OS X El Capitan 10.11 and newer macOS
        * [Docker Community Edition for Mac](https://store.docker.com/editions/community/docker-ce-desktop-mac)
    * Other Mac
        * [DOCKER TOOLBOX](https://download.docker.com/mac/stable/DockerToolbox.pkg)

# 参考资料

* [只要一小时，零基础入门Docker](https://zhuanlan.zhihu.com/p/23599229)
* [Docker 学习资源整理](https://zhuanlan.zhihu.com/p/23508637)
* [Docker Compose 整合发布应用相关服务](https://zhuanlan.zhihu.com/p/25066018)

# 应用案例

* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
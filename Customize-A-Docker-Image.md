### 目的
基于官方镜像，构建一个适用于与非网站的定制镜像，以验证整个构建流程。

### 样本
`sso.eefocus.com`，其他网站都要依赖的单点登录系统，代码也较单纯，可以作为实验对象。

### 镜像选择
* [Docker Store PHP](https://store.docker.com/images/php?tab=description)
* [GitHub Docker Library PHP](https://github.com/docker-library/php)

结合生产环境情况，考虑到兼容性，选择`php:5.6-fpm`较为理想。

### 定制化过程
#### 启动测试容器
```
docker run -d -p 9000:9000 -v /Users/donglijun/www/git/eefocus/sso/:/var/www/app/sso-eefocus-com/ --name php-fpm  php:5.6-fpm
```

#### 代码路径

#### 额外PHP扩展

#### 配置文件

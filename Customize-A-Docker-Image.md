# 目的
基于官方镜像，构建一个适用于与非网站的定制镜像，以验证整个构建流程。

# 样本
`sso.eefocus.com`，其他网站都要依赖的单点登录系统，代码也较单纯，可以作为实验对象。

# 镜像选择
* [Docker Store PHP](https://store.docker.com/images/php?tab=description)
* [GitHub Docker Library PHP](https://github.com/docker-library/php)

结合生产环境情况，考虑到兼容性，选择`php:5.6-fpm`较为理想。

# 定制化过程

## 收集基本信息

### 代码路径

单点登录系统基于`SimpleSAMLphp`定制，以下路径包含动态数据或配置文件：
* `cert/`
* `config/`
* `data/`
* `log/`
* `metadata/`
* `tmp/`

### 额外PHP扩展

可能使用/依赖的PHP扩展包括：
* `gd`
* `iconv`
* `mcrypt`
* `memcache`
* `memcached`
* `mysqli`
* `pdo_mysql`
* `redis`

### 配置文件

#### 项目代码配置文件

可能包含定制参数的配置文件有：
* `config/authsources.php`
* `config/config.php`

修改点包括路径和网络链接参数（MySQL、Memcache等）

#### Nginx配置文件

* `/etc/nginx/fastcgi_params`
* `/etc/nginx/fastcgi_params.sso`
* `/etc/nginx/cert/cert/eefocus_com.crt`
* `/etc/nginx/cert/cert/eefocus_com.key`
* `/etc/nginx/sites-enabled/sso-eefocus-com.conf`
* `/etc/nginx/sites-enabled/ssp-idp`

## 总结规划结构

考虑到架构的扩展性，Web Server会独立于PHP运行环境，以宿主机服务或者单独一个容器实例的形式存在，方便接驳其他网站镜像；

而代码在开发状态下频繁修改，打包到镜像中的部署方式会非常不便于测试，因此适合作为宿主机目录挂载到容器中。

因此，镜像只需要确保PHP代码能完美运行即可。

## 实施步骤

官方提供的PHP镜像已经提供了良好的运行环境和辅助工具。

### 安装PHP扩展

#### 核心扩展

可以直接使用镜像自带的脚本工具安装，例如：
```dockerfile
FROM php:5.6-fpm
RUN apt-get update && apt-get install -y \
		libfreetype6-dev \
		libjpeg62-turbo-dev \
		libmcrypt-dev \
		libpng-dev \
	&& docker-php-ext-install -j$(nproc) iconv mcrypt \
	&& docker-php-ext-configure gd --with-freetype-dir=/usr/include/ --with-jpeg-dir=/usr/include/ \
	&& docker-php-ext-install -j$(nproc) gd
```

#### PECL扩展

```dockerfile
FROM php:5.6-fpm
pecl install memcache-3.0.8 \
    && docker-php-ext-enable memcache
```

#### 其他扩展

可以通过源代码编译安装，这里没有用到，不做举例，可以参考[PHP镜像文档](https://github.com/docker-library/docs/blob/master/php/README.md#other-extensions)。

### 定制环境配置

主要包括PHP和PHP-FPM的配置文件。

原始文件可以从镜像中获取，然后在此基础上修改、增加自己的定制参数。

最后，构建镜像的时候，用本地定制过的配置文件覆盖基础镜像上的即可。

```dockerfile
FROM php:5.6-fpm
COPY php/php.ini /usr/local/etc/php/
COPY php-fpm/zz-docker.conf /usr/local/etc/php-fpm.d/
```

### 最终完整的构建脚本

```dockerfile
# Version: 0.1

FROM php:5.6-fpm
LABEL maintainer "donglijun@eefocus.com"

WORKDIR /opt/vhosts/sso-eefocus-com/www

COPY php/php.ini /usr/local/etc/php/
COPY php-fpm/zz-docker.conf /usr/local/etc/php-fpm.d/

# Accelerate apt using aliyun mirrors
RUN sed -i "s/archive.ubuntu./mirrors.aliyun./g" /etc/apt/sources.list \
    && sed -i "s/deb.debian.org/mirrors.aliyun.com/g" /etc/apt/sources.list \
    && sed -i "s/security.debian.org/mirrors.aliyun.com\/debian-security/g" /etc/apt/sources.list \
    && apt-get update && apt-get install -y --no-install-recommends \
        libfreetype6-dev \
        libjpeg62-turbo-dev \
        libmcrypt-dev \
        libpng12-dev \
        libmemcached-dev zlib1g-dev \
    && rm -rf /var/lib/apt/lists/* \
    && docker-php-ext-install -j$(nproc) iconv mcrypt \
    && docker-php-ext-configure gd --with-freetype-dir=/usr/include/ --with-jpeg-dir=/usr/include/ \
    && docker-php-ext-install -j$(nproc) gd \
    && docker-php-ext-install mysqli pdo_mysql \
    && pecl install redis-3.1.4 \
    && pecl install memcached-2.2.0 \
    && pecl install memcache-3.0.8 \
    && docker-php-ext-enable opcache redis memcache memcached \

# ENTRYPOINT ["docker-php-entrypoint"]
# CMD ["php-fpm"]
```


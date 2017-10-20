### 参考资料
* [Docker运维之最佳实践](http://geek.csdn.net/news/detail/191112)
* [Docker多容器连接-以Nginx+PHP为例](http://www.ituring.com.cn/article/199033?utm_source=tuicool)
* [对PHP项目在Docker上运行的一些探索](https://segmentfault.com/a/1190000004464865)
* [Docker在PHP项目开发环境中的应用](http://www.lmyw.net.cn/?p=1037)
* [Docker部署WordPress LNMP(Nginx PHP MySQL)环境实践](https://yq.aliyun.com/articles/69584)
* [Docker搭建可一键部署的多域名LNMP环境](https://www.awaimai.com/2120.html)

### 目录结构

```
.
├── account-eefocus-com         # 项目目录
│   ├── php                     # 有定制需求的依赖服务/工具
│   │   └── php.ini             # 定制化的配置文件
│   ├── php-fpm
│   │   └── zz-docker.conf
│   ├── Dockerfile              # 镜像构建指令文件
│   └── deploy-local.sh         # 网站代码部署脚本
├── aio                         # 用于构建个人开发环境的目录，简化版的架构
├── nginx                       # Web服务目录
│   ├── cert                    # 定制化的配置目录和文件
│   ├── conf.d
│   ├── fastcgi_params
│   ├── fastcgi_params_sso
│   └── nginx.conf
├── sso-eefocus-com
├── ssp-client
├── www-eeboard-com
├── .env                        # 路径变量文件：compose默认调用；其他脚本按需引用；不通过git管理
├── .env-sample                 # 路径变量文件样例
├── docker-compose.yml          # compose配置文件，用于构建和管理所有的镜像
├── init-local-env.sh           # 初始化脚本，预创建必要目录结构
└── list-container-ips.sh       # 获取容器IP的脚本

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
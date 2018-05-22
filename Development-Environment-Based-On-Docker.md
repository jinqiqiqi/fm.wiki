### 当前环境存在的问题
* 运行环境较复杂
    * 开发语言：PHP（5.2, 5.4）、NodeJS
    * Web服务器：Apache、Nginx
    * 其它一些用到的服务：MySQL, Memcache, Redis等
* Github使用不当
    * branch被当做repository用，多套代码混在一个仓库里
* 多数人基于Windows工作，部分内容不便运行

### 预期目标
* 降低开发/测试环境维护的难度
    * 在测试环境实现初步的自动化更新
* 减少开发/测试环境依赖实体机的数量
* 简化个人电脑开发环境搭建
* 隔离网站环境
    * Web服务器 - Nginx/Apache
    * 应用环境 - PHP/NodeJS
    * 数据库 - MySQL/Redis
    * 缓存 - Memcache
    * 索引 - Sphinx
    * 存储 - NFS

### 规划及思路

* 目录结构
    * 本地Git仓库目录
    * 本地部署代码目录（用于挂载到容器）
    * 本地业务数据目录（用于挂载到容器）
    * 本地日志目录（用于挂载到容器）
    * 部署工具本身，包含部分配置文件，也是Git中一个项目
* 使用脚本更新和部署代码，并重启容器
* 本地只需要安装Git和Docker

### [构建第一个镜像](Customize-A-Docker-Image)


### 最终目录结构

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

### 后续任务

* 适配所有网站
    * 精简单个镜像，只安装必要的依赖
    * 基于PHP的网站，尽可能适配5.6版本
    * 在适配过程中，解决碰到的代码bug，完善数据和配置文件
* 重构部署工具，支持自动化部署
* 探索更多的应用场景
    * 自动化测试
    * 日志收集
    * 集群编排

### 网站适配列表

域名 | 基础镜像 | 适配人 | 时间 | 能否正常访问 
---- | ---- | ---- | ---- | ----
sso.eefocus.com | php:5.6-fpm | 董利军 | 2017/10/09 | 正常访问
account.eefocus.com | php:5.6-fpm | 董利军 | 2017/10/11 | 正常访问
www.eeboard.com<br />jingyan.eeboard.com | php:5.6-apache | 董利军 | 2017/10/13 | 正常访问
search.eefocus.com | php:5.6-fpm | 徐晓诗 |  2017/11/06 | 正常访问
www.eehub.cn | node:carbon | 卢朋 | 2017/12/01 | 
www.cirmall.com | node:carbon | 刘雷 | 2017/11/16 | 配置文件换行符在windows下可能有问题
bbs.cirmall.com | php:5.6-fpm | 卢朋 | 2017/11/15 | 正常访问
comm.eefocus.com (pi) | php:5.6-fpm | 董利军 | 2017/11/08 | 
eefocus-community (pi) | php:5.6-fpm | 董利军 | 2017/11/10 | 正常访问
www.openhw.org | php:5.6-fpm | 卢朋 | 2017/11/22 | 正常访问
www.eefocus.com (main) | php:5.6-fpm | 徐晓诗 | 2017/11/22 | 正常访问
www.eefocus.com (article) | php:5.6-fpm | 徐晓诗 | 2017/11/22| 正常访问
www.eefocus.com (legacy) | php:5.6-fpm | 徐晓诗 |   | 
www.moore8.com | php:5.6-fpm | 徐晓诗 | 2017/11/07 | 可以访问，无法上传图片跟视频
www.datasheet5.com | php:5.6-fpm | 董利军 | 2017/11/13 | 可以访问，有部分页面打开错误
\- | - | - | - | -

### 参考资料
* [Docker运维之最佳实践](http://geek.csdn.net/news/detail/191112)
* [Docker多容器连接-以Nginx+PHP为例](http://www.ituring.com.cn/article/199033?utm_source=tuicool)
* [对PHP项目在Docker上运行的一些探索](https://segmentfault.com/a/1190000004464865)
* [Docker在PHP项目开发环境中的应用](http://www.lmyw.net.cn/?p=1037)
* [Docker部署WordPress LNMP(Nginx PHP MySQL)环境实践](https://yq.aliyun.com/articles/69584)
* [Docker搭建可一键部署的多域名LNMP环境](https://www.awaimai.com/2120.html)

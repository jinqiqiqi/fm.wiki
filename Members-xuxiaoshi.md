### 日志
#### 2017/09/01
* 在阿里云上弄一个压力测试的环境
    * ECS 400RMB + RDS 400RMB
    * 感觉没有必要
    * 先在测试环境看看能不能抠出差不多的配置来
* 全站搜索修复
    * 社区垃圾帖删除之后需要从搜索中也删除，不然垃圾帖标题内容还是会在搜索中出现
        * 但是搜索内容已经提交到阿里云
        * 加一个接口，用cron定时调用删除。
        * 想了下这种情况，如果删帖会发出一个rtu，搜索可以接收，用rabbitmq这种监听着
            * 有点overkill了
* 新闻自动抓取
    * 编辑反应最近抓取的文章少了
    * 检查发现有些抓取页面的文章不按时间排序了
        * 将普通抓取模式改成hard模式，不比对时间，只剔除重复的其他都抓。
        * 新增几个站点，ofweek的前5页。

#### 2017/08/30
* 阿里云降配
    * 尝试镜像导入功能, 发现镜像导入后不能删除，保留镜像要收费，一个月15左右，可以接受。
    * 重新开了三个实例，附上原来的ip。
    * 新实例无法ssh
        * 重启无效
        * systemctl无效
        * 所有进程都没有启动
        * 发现克隆的时候在/etc/fstab里配置了挂载硬盘 但是新服务器没有这块硬盘
        * 在/etc/fstab 删除 解决
    * mysql无法启动
        * pid路径权限
* 给同事Mac装打印机驱动
    * 发现自己装mac的经验不适用于同事的mac
    * 重新摸索，发现解决办法
    * 修改wiki [[Mac安装打印机]]
    


#### 2017/08/29
* cirmall间歇性502排查
    * 发现是数据库连接失败
        * 将数据库最大连接数调至10000
        * 等待时间从120s降低到60s
    * 发现cirmall的访问量莫名地大，每分钟约2000个请求，看了下单个页面的请求数比较多，没什么问题。
* bom2buy证书续费
    * 发现不知道为什么他们去年6月买的证书没有给美国那边部署，所以一直没派上用场。
    * 联系美国那边看看bom2buy的证书怎么操作
        * 回复说可以用他们的证书，加一个域名，或者我们把证书发给他们部署。
        * 大家讨论决定最后方案。
* 尝试给阿里云服务器降配，现有配置对于一个作为未被使用的试验田来说，价格太高。
    * 发现选择的类型无法降配
    * 可能需要重新购买重新部署（DNS,HAPROXY,各种服务。。。头大。。。）

#### 2017/08/28
* 周末eeboard白屏复盘排查 [[2017-08-26-爱板网无法访问]]
* 老主站后台厂商无法更新，经检查是3306没有开主从备份。但是发现数据一直到8月9号都是在从库上有的，所以怀疑是3306修改配置禁用了某些数据库的主从复制，但是没有重启生效，直到上次数据库服务器硬盘问题重启过后生效了。
* 压力测试。

#### 2017/08/25
* 阿里云QA
    * 测试环境主站和文章页数据库迁移到阿里云
    * 由于阿里云主机配置问题迁移遇到一些麻烦
    	*  遇到mysql错误无法启动 可在my.cnf里添加innodb\_force\_recovery = 1然后重启，然后改回0再重启，不然无法update/insert。
    	*  sql文件太大
        * 通过给主机加swap区解决

```
set global net_buffer_length=1000000; --Set network buffer length to a large byte number 
set global max_allowed_packet=1000000000; --Set maximum allowed packet size to a large byte number
set global wait_timeout=60000;  
SET foreign_key_checks = 0; --Disable foreign key checking to avoid delays,errors and unwanted behaviour
source file.sql --Import your sql dump file
SET foreign_key_checks = 1; --Remember to enable foreign key checks when procedure is complete!
```

* 测试环境跳转客户网站
* puppet继续学习
* 所有站点拦路虎调整至13秒

### TODO
#### 用puppet配置新站
* Apache
* Nginx + php-fpm    